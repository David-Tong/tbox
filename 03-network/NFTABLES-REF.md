# nftables 命令参考

`nft` 是管理 Linux 内核 nftables 规则的命令。本文介绍常用操作，以及本项目如何用它配置容器的 IPv4 转发和地址伪装。命令通常需要 root 或相应的网络管理权限；规则作用于执行命令所在的 network namespace。

## Netfilter 与 nftables

Netfilter 是 Linux 内核中的网络包处理框架，在数据包经过网络协议栈的不同时机提供 hook（处理点）。nftables 利用这些 hook 执行规则；`nft` 则是用户空间的管理工具，用来向内核添加、查看和删除规则。

例如，容器访问外网时，数据包进入宿主机后经过 `prerouting`，路由决定将它转发，然后经过 `forward` 和 `postrouting`，最后从出口网卡发出。本项目在 `forward` 处理转发流量，在 `postrouting` 做源地址伪装。

## 基本概念

规则按 `table → chain → rule` 组织：table 是容器；chain 包含按顺序检查的规则；rule 包含匹配条件和处理动作。table 的 family 决定处理的协议，例如 `ip` 是 IPv4，`ip6` 是 IPv6，`inet` 可同时处理两者。

基础链通过 hook 接入数据包处理路径；普通链没有 hook，需要由其他链跳转进入。常见 hook：

| hook | 数据包路径 |
| --- | --- |
| `prerouting` | 进入主机后、路由决定之前 |
| `input` | 发往本机的包 |
| `forward` | 经过本机转发的包 |
| `output` | 本机产生的包 |
| `postrouting` | 路由决定之后、离开之前 |

基础链的 `priority` 决定同一 hook 上的处理顺序，数值较小的先执行。`policy` 是到达链末尾时的默认裁决。一个链中 `accept` 不保证其他基础链或防火墙不会再丢弃该包。

## 查看规则

```bash
sudo nft list ruleset                 # 当前 namespace 中的全部规则
sudo nft list tables                  # 列出表
sudo nft list table ip mytable        # 查看指定表
sudo nft -a list chain ip mytable forward  # 同时显示规则 handle
```

`handle` 是内核分配的对象标识，可用于指定要删除或插入位置附近的规则。执行修改前应重新查询，不要假定 handle 固定不变。

## 用 strace 查看系统调用

`strace` 可以观察 `nft` 与内核交互时发出的系统调用。完整跟踪会包含 `openat`、`mmap`、`read` 等程序启动和文件访问调用；如果只想看与内核的网络通信，可以先筛选：

```bash
sudo strace -f -s 256 -e trace=network nft list ruleset
```

`-f` 跟踪子进程，`-s 256` 增加显示的字符串长度，`-e trace=network` 只显示网络相关的系统调用。还可以进一步指定调用名称：

```bash
sudo strace -f -s 256 -e trace=socket,bind,sendto,sendmsg,recvfrom,recvmsg nft list ruleset
```

重点查看 `socket(AF_NETLINK, ..., NETLINK_NETFILTER)` 以及后续的发送、接收调用：`nft` 通过 Netlink 向内核发送请求并接收响应。实际调用和输出会因版本及操作而异，指定调用名称可能遗漏其他相关调用。需要完整记录时，去掉 `-e trace=...`，并可加 `-o /tmp/nft.strace` 保存跟踪结果。`strace` 展示的是用户态发起的系统调用，并不直接展示内核内部函数；执行 `add`、`delete` 等命令时仍会实际修改规则。

## 表、链和规则

下面创建独立的示例表和转发基础链：

```bash
sudo nft add table ip mytable
sudo nft add chain ip mytable forward '{ type filter hook forward priority 0; policy accept; }'
sudo nft add rule ip mytable forward iifname "veth-host" oifname "eth0" counter accept
```

链定义中的大括号和分号需要传给 `nft`；上面的单引号防止 shell 将它们解释为自己的语法。`filter` 表示过滤链，`hook forward` 指定转发路径，`priority 0` 是过滤链常用优先级。最后一条规则匹配入口接口 `veth-host` 和出口接口 `eth0`，`counter` 记录匹配的包数和字节数，`accept` 接受匹配的包。接口名称应替换为实际值。

常见规则操作：

```bash
sudo nft add rule ip mytable forward ip saddr 192.0.2.1 counter accept
sudo nft insert rule ip mytable forward ip saddr 192.0.2.2 counter drop
sudo nft -a list chain ip mytable forward
sudo nft delete rule ip mytable forward handle 5
```

`add rule` 追加规则，`insert rule` 默认插到链首。示例中的 `5` 只是占位 handle，删除前须以实际查询结果替换。规则顺序会影响结果；`drop` 丢弃数据包。

删除示例表及其内容：

```bash
sudo nft delete table ip mytable
```

`flush chain ip mytable forward` 会清空链中的规则，但保留链；删除表会同时删除表内对象。避免对共享主机使用 `flush ruleset`，它会清除当前网络 namespace 的整个规则集。

## 本项目的转发与 NAT

`03-network/tbox` 在宿主机网络 namespace 中创建临时 `ip` 表，以下用示意名称展开脚本变量：

```bash
sudo nft add table ip tbox_example
sudo nft add chain ip tbox_example forward '{ type filter hook forward priority 0; policy accept; }'
sudo nft add rule ip tbox_example forward iifname "veth-host" oifname "eth0" accept
sudo nft add rule ip tbox_example forward iifname "eth0" oifname "veth-host" ct state established,related accept
sudo nft add chain ip tbox_example postrouting '{ type nat hook postrouting priority srcnat; policy accept; }'
sudo nft add rule ip tbox_example postrouting ip saddr 10.231.0.2 oifname "eth0" masquerade
```

第一条规则接受从容器 veth 向外网接口转发的流量；第二条接受反方向连接跟踪状态为 `established` 或 `related` 的流量。`ct state` 是连接跟踪状态。`postrouting` NAT 链中的 `srcnat` 是源 NAT 常用优先级；`masquerade` 将匹配流量的源地址伪装为出口接口的地址，连接跟踪负责响应流量的反向转换。

这不是完整防火墙配置：主机仍须启用 IPv4 转发，其他链也可能阻止流量；伪装本身不提供 DNS 或入站端口映射。脚本实际使用动态表名和接口名，并在退出时尝试删除该表。完整上下文见 [代码阅读指南](CODE.md)。

## 文件与诊断

```bash
sudo nft -c -f rules.nft   # 检查文件中的命令，不应用更改
sudo nft -f rules.nft      # 加载并执行文件中的命令
sudo nft monitor ruleset   # 观察规则集变化，Ctrl+C 结束
```

`nft -f` 会执行文件里的实际命令，加载前应检查内容；规则是否持久化取决于系统服务配置。`nft monitor trace` 可查看已启用 `meta nftrace` 的包的跟踪事件，它本身不会为数据包开启跟踪。

更多语法见 [nftables 官方手册](https://netfilter.org/projects/nftables/manpage.html)和 [nftables 快速参考](https://wiki.nftables.org/wiki-nftables/index.php/Quick_reference-nftables_in_10_minutes)。
