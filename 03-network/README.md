# 第三步：虚拟网卡与网络转发

本版本在 [第二步](../02-cgroup/README.md) 基础上创建网络 namespace 和 veth，通过宿主机 IPv4 转发及 nftables 源地址伪装连接外网。实现详见 [代码阅读指南](CODE.md)，命令用法见 [nftables 命令参考](NFTABLES-REF.md)。

需要前两步的环境和 rootfs，以及宿主机上的 `ip`（iproute2）、`nft` 和 `flock`。仅在可控实验主机运行可信代码。容器内验证网络需要提前在 rootfs 中安装相应工具。

## 运行前准备

以下操作在 **Linux 宿主机终端**执行。先按[第一步](../01-namespace/README.md#准备环境)准备 rootfs，并满足[第二步](../02-cgroup/README.md)的 systemd、cgroup v2 和控制器要求。检查环境：

```bash
ps -p 1 -o comm=
stat -fc %T /sys/fs/cgroup
cat /sys/fs/cgroup/cgroup.controllers
command -v ip nft flock systemd-run
```

PID 1 应为 `systemd`，文件系统类型应为 `cgroup2fs`；使用资源限制时还需要相应的 `memory`、`cpu`、`pids` 控制器及 systemd 支持。缺少宿主机工具时，例如在 Ubuntu 上安装：

```bash
sudo apt update
sudo apt install iproute2 nftables util-linux
```

容器内的网络验证工具也需要提前放入 rootfs。对于第一步用 debootstrap 创建的 Ubuntu rootfs，可以在宿主机上执行：

```bash
sudo chroot "$HOME/tbox/rootfs" apt update
sudo chroot "$HOME/tbox/rootfs" apt install -y iproute2 iputils-ping
```

这一步需要宿主机已有网络和 rootfs 可用的 DNS。如果 rootfs 内 `/etc/resolv.conf` 指向宿主机的本地回环地址（例如 `127.0.0.53`），该地址在容器的网络 namespace 中不可用。需要域名解析时，检查并编辑 rootfs 中的 `/etc/resolv.conf`，填入容器可以访问的 DNS 服务器，例如 `nameserver 1.1.1.1`；若它是符号链接，先确认链接目标，避免误改宿主机文件。实际服务器应根据网络环境选择。脚本不会配置 DNS，也不会自动安装工具。

检查宿主机路由与防火墙，确保固定网段 `10.231.0.0/30` 不与现有网络或 VPN 重叠，并允许容器与出口接口之间的转发及返回流量：

```bash
ip -4 addr
ip -4 route show table all
ip rule show
sudo nft list ruleset
```

还应检查宿主机使用的其他防火墙规则。脚本只检查主路由表中完全相同的 `10.231.0.0/30` 路由，不能发现所有重叠网段；它创建的规则也不能覆盖其他链的拒绝规则。确认防火墙允许转发后再运行。

## 启动

在仓库根目录的**宿主机终端**先给内部脚本添加执行权限：

```bash
chmod +x 03-network/namespace
```

`unshare` 会直接执行该脚本；缺少执行权限会报 `Permission denied`。下面通过 `bash` 启动入口，入口及其 `cgroup` 脚本不需要执行权限。

**在宿主机第一个终端**检查 IPv4 转发原值和出口接口：

```bash
sysctl net.ipv4.ip_forward
ip route get 1.1.1.1
```

如果转发未启用，需要在宿主机执行 `sudo sysctl -w net.ipv4.ip_forward=1`。这是全局设置，可能影响其他网络；记住原值，实验后按需恢复。脚本只检查，不修改或恢复该设置。

在仓库根目录运行；示例使用宿主机出口接口 `enp0s3`，其他环境请替换为实际出口接口：

```bash
sudo bash 03-network/tbox run --name demo --memory 256M --cpus 50 --pids 128 --interface enp0s3 "$HOME/tbox/rootfs" -- /bin/bash
```

```text
sudo bash 03-network/tbox run [--name NAME] [--memory SIZE] [--cpus PERCENT] [--pids COUNT] --interface IFACE ROOTFS -- COMMAND [ARG...]
```

`--interface` 必填，其余选项与[第二步](../02-cgroup/README.md#启动)相同，均须放在 rootfs 之前。脚本使用容器地址 `10.231.0.2/30` 和宿主机 veth 地址 `10.231.0.1/30`，同一时间只允许一个第三步实例。请确保子网不与主机、VPN 或其他网络重叠。

## 从宿主机和容器两侧验证

保持第一个终端的容器 shell 运行，在宿主机另开第二个终端。下面依次检查链路、Netfilter 和路由；每一部分都区分宿主机和容器。

### 1. 链路

#### 宿主机

在**宿主机第二个终端**查看网络 namespace、网卡和地址：

```bash
sudo ip netns list
ip -br link
ip -br addr
```

找到本次的 `tbox-<PID>` 和地址为 `10.231.0.1/30` 的 `tb<PID>h`。将名称替换为实际值，从宿主机查看容器端：

```bash
NS=tbox-21216  # 替换为本次实际名称，后续命令沿用
sudo ip -n "$NS" -br link
sudo ip -n "$NS" -br addr
```

#### 容器

在**第一个终端的容器 shell 内**执行；rootfs 需要提供 `ip` 和 `ping`：

```bash
ip -br link
ip -br addr
ping -c 2 10.231.0.1
```

容器 `eth0` 应有 `10.231.0.2/30`，`lo` 和 `eth0` 应已启用。ping 通 `10.231.0.1` 说明容器与宿主机 veth 之间的链路可达，不代表转发或 NAT 已验证。

### 2. 内核 Netfilter

#### 宿主机

路由决定数据包从哪个接口发出，Netfilter 则在内核中处理转发过滤和 NAT。保持容器运行，在**宿主机第二个终端**使用 `nft` 查看当前网络 namespace 中内核保存的 nftables 表、链和规则：

```bash
sudo nft list tables
sudo nft list chains
sudo nft -a list ruleset
TABLE=tbox_21216  # 替换为本次实际表名；后缀与网络 namespace、veth 对应
sudo nft -a list table ip "$TABLE"
```

前三条命令分别列出表、链和完整规则集；最后一条只查看本次的 IPv4 表。表名、网卡名中的数字以实际输出为准；例如 `tbox_21216` 对应宿主机网卡 `tb21216h`。`-a` 还会显示规则句柄，便于识别规则。表中应有类似以下内容（格式和句柄可能不同）：

```text
table ip tbox_21216 {
    chain forward {
        type filter hook forward priority filter; policy accept;
        iifname "tb21216h" oifname "enp0s3" accept
        iifname "enp0s3" oifname "tb21216h" ct state established,related accept
    }
    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;
        ip saddr 10.231.0.2 oifname "enp0s3" masquerade
    }
}
```

- `forward` 是接入内核转发路径的过滤链。第一条规则匹配容器从宿主机 veth 进入、经 `enp0s3` 发出的流量；第二条匹配反向的已建立或相关连接流量。`iifname` 和 `oifname` 分别是宿主机视角的入接口和出接口。
- `postrouting` 是接入路由之后、发出之前处理点的 NAT 链。`ip saddr 10.231.0.2` 匹配容器源地址，`masquerade` 使用出口接口地址进行源地址伪装；连接跟踪负责对响应执行反向转换。
- 两条链的 `policy accept` 是各自链末尾的默认策略。它们不会覆盖其他 Netfilter 链中的丢弃规则，也不构成完整的宿主机防火墙策略。

通过上面的 `nft -a list ruleset` 检查宿主机其他 nftables 链，确认没有阻止容器到出口接口或返回方向的转发。其他链即使位于不同表，也可能丢弃流量。如果系统使用 `iptables-legacy`、firewalld、UFW 等，还需检查实际启用的后端和管理策略；`nft` 不显示 legacy 后端的规则。另外，按运行前准备检查宿主机 `net.ipv4.ip_forward` 是否为 `1`；它是 sysctl 设置，不能通过 `nft` 查询。

先在链路检查中 ping 网关，再在容器侧测试外网 IP；同时可重复查看规则，或查看其他防火墙规则已有的计数器。脚本创建的规则没有启用 `counter`，因此仅靠 `nft list table` 不能判断包是否命中；NAT 链也主要在连接的首包选择映射时被遍历，不能把 NAT 规则计数直接当作所有数据包数。网关 ping 成功只验证到宿主机的链路，不验证转发或 NAT；外网 ping 失败还可能由上游网络或目标不响应 ICMP 引起。

#### 容器

Netfilter 规则按网络 namespace 隔离。脚本把上述转发和 NAT 规则写入**宿主机**网络 namespace，不会在容器网络 namespace 创建对应的 `tbox_...` 表。在**宿主机第二个终端**利用前面设置的 `NS` 检查容器侧规则，无需在 rootfs 安装 `nft`：

```bash
sudo ip netns exec "$NS" nft list ruleset
sudo ip netns exec "$NS" nft list tables
```

输出为空表示该容器网络 namespace 中没有 nftables 表；若有输出，检查其中可能影响容器流量的规则。如果环境另有 iptables legacy 规则，还需要在相同 namespace 中检查对应后端。容器和宿主机共享内核，但各自的网络 namespace 有独立规则。

在**容器 shell**测试外网 IP：

```bash
ping -c 2 1.1.1.1
```

这可以测试实际路径，但失败也可能由路由、上游网络或目标不响应 ICMP 引起；能 ping 通 IP 也不代表 DNS 正常。

### 3. 路由

#### 宿主机路由

容器运行时，在**宿主机第二个终端**执行 `ip route`，查看宿主机的 IPv4 主路由表。下面以实际输出为例，逐条解释每个字段；接口名、地址和网关以本机输出为准。

```bash
ip route
```

**第 1 行：默认路由**

```text
default via 192.168.1.254 dev enp0s3 proto dhcp src 192.168.1.224 metric 100
```

- `default`：默认目的网段，即 `0.0.0.0/0`。
- `via 192.168.1.254`：下一跳网关地址。
- `dev enp0s3`：从宿主机接口 `enp0s3` 发出。
- `proto dhcp`：路由由 DHCP 配置。
- `src 192.168.1.224`：宿主机本地发包时的首选源地址。
- `metric 100`：路由度量值；比较同等前缀路由时，较小值优先。

**第 2 行：容器网段路由**

```text
10.231.0.0/30 dev tb21216h proto kernel scope link src 10.231.0.1
```

- `10.231.0.0/30`：目的网段，前 30 位是网络前缀。
- `dev tb21216h`：经宿主机 veth 接口到达该网段。
- `proto kernel`：内核添加的路由。
- `scope link`：目的地址位于该接口的直连链路。
- `src 10.231.0.1`：宿主机本地发包时的首选源地址。

该网段的宿主机端地址是 `10.231.0.1`，容器端地址是 `10.231.0.2`。`tb21216h` 中的数字随实例变化；容器退出并完成清理后，这条路由通常也会消失。

**第 3 行：局域网路由**

```text
192.168.1.0/24 dev enp0s3 proto kernel scope link src 192.168.1.224 metric 100
```

- `192.168.1.0/24`：目的局域网网段，前 24 位是网络前缀。
- `dev enp0s3`：经宿主机接口 `enp0s3` 到达。
- `proto kernel`：内核添加的路由。
- `scope link`：该网段在接口的直连链路上。
- `src 192.168.1.224`：宿主机本地发包时的首选源地址。
- `metric 100`：该路由的度量值。

**第 4 行：网关主机路由**

```text
192.168.1.254 dev enp0s3 proto dhcp scope link src 192.168.1.224 metric 100
```

- `192.168.1.254`：单个目的地址，等同于 `192.168.1.254/32`。
- `dev enp0s3`：经宿主机接口 `enp0s3` 到达。
- `proto dhcp`：路由由 DHCP 配置。
- `scope link`：该地址在接口的直连链路上。
- `src 192.168.1.224`：宿主机本地发包时的首选源地址。
- `metric 100`：该路由的度量值。

路由优先匹配更具体的目的地址：例如发往容器的 `10.231.0.2` 走 veth，发往没有更具体路由的外网地址则走默认网关。网关 `192.168.1.254` 的 `/32` 路由比局域网的 `/24` 路由更具体。上述 `src` 是宿主机本地发包时的首选源地址；容器转发流量的源地址伪装由 nftables 规则处理。

#### 容器路由

在**容器 shell**执行 `ip route`，或在宿主机执行 `sudo ip -n "$NS" route` 查看同一网络 namespace 的路由。

容器内的 `ip route` 输出例如：

```text
default via 10.231.0.1 dev eth0
10.231.0.0/30 dev eth0 proto kernel scope link src 10.231.0.2
```

第二行表示容器通过 `eth0` 直连 `10.231.0.0/30` 网段，首选源地址为容器地址 `10.231.0.2`；`proto kernel` 表示内核添加的路由，`scope link` 表示目标在该链路上。第一行是默认路由：目的地址没有更具体的匹配路由时，容器通过 `eth0` 将数据包交给网关 `10.231.0.1`，也就是宿主机 veth 的地址。

容器输出的每个字段如下：

| 行 | 字段 | 含义 |
| --- | --- | --- |
| 1 | `default` | 默认目的网段，即 `0.0.0.0/0`。 |
| 1 | `via 10.231.0.1` | 下一跳网关，也就是宿主机 veth 地址。 |
| 1 | `dev eth0` | 从容器内的 `eth0` 发出。 |
| 2 | `10.231.0.0/30` | 目的网段，前 30 位是网络前缀。 |
| 2 | `dev eth0` | 经容器内的 `eth0` 到达该网段。 |
| 2 | `proto kernel` | 内核添加的路由。 |
| 2 | `scope link` | 目的地址位于该接口的直连链路。 |
| 2 | `src 10.231.0.2` | 容器本地发包时的首选源地址。 |

容器默认路由没有显示 `src`、`proto` 或 `metric`，不能仅凭这行输出推断它们的具体值。可以用 `ip route get 1.1.1.1` 查看内核对指定目的地址选出的路由和源地址。

结合上面的宿主机路由，以容器访问 `1.1.1.1` 为例：

1. 容器路由表选择默认路由，数据包从容器 `eth0` 发给 `10.231.0.1`，通过 veth 到达宿主机的 `tb21216h`。
2. 宿主机查自己的路由表，选择经 `192.168.1.254`、从 `enp0s3` 发出的默认路由。IPv4 转发和防火墙允许时，nftables 的 `masquerade` 规则将容器的源地址伪装为出口地址。
3. 响应到达宿主机后，连接跟踪将目标地址恢复为 `10.231.0.2`；宿主机根据 `10.231.0.0/30` 直连路由，经 `tb21216h` 将响应送回容器。

容器和宿主机有各自的网络 namespace 和路由表；容器内的 `eth0` 与宿主机出口 `enp0s3` 是不同接口。这个过程还依赖上游网络和目标可达。

网关可达只证明容器与宿主机之间的链路；外网测试还依赖转发、防火墙、上游网络和目标是否响应 ICMP。DNS 需自行配置和测试。namespace 和 cgroup 检查分别见[第一步](../01-namespace/README.md#从宿主机和容器两侧对照)和[第二步](../02-cgroup/README.md#从宿主机和容器两侧验证)；本版本加入脚本预先创建的网络 namespace。

检查完成后在**容器 shell**输入 `exit`，再在**宿主机第二个终端**重新查看 namespace、网卡和规则表是否已清理。

## 清理

正常情况下，在**容器 shell**输入 `exit` 后，脚本会尝试删除本次创建的 nftables 表、宿主机 veth 和命名网络 namespace；cgroup 由 systemd 管理。在**宿主机终端**检查：

```bash
sudo ip netns list
ip -br link
sudo nft list tables
sudo systemd-cgls
```

若异常中断留下资源，先确认本次运行的实际名称和 PID 后缀。停止仍在运行的对应 scope（参见[第二步清理](../02-cgroup/README.md#清理)），然后在**宿主机终端**按需删除残留资源：

```bash
sudo nft delete table ip tbox_12345  # 替换为实际表名
sudo ip link delete tb12345h        # 替换为实际宿主机 veth 名称
sudo ip netns delete tbox-12345     # 替换为实际 namespace 名称
```

只删除确认属于本次实例的资源；已不存在的资源会提示错误。删除命名网络 namespace 不会强制结束仍在使用它的进程，其网络资源可能要等这些进程退出后才释放。若实验前修改过 IPv4 转发，在确认不影响其他服务后将 `net.ipv4.ip_forward` 恢复为记录的原值。rootfs 的清理方法见[第一步](../01-namespace/README.md#清理)。

## 限制

现有防火墙规则可能阻止转发；临时链默认策略为 accept，不负责宿主机整体转发策略。脚本不配置入站端口映射或 DNS。退出时尝试清理创建的网络资源；被 SIGKILL 或宿主机崩溃中断时可能残留。本步骤会修改宿主机网络和防火墙，尚未在 Linux 上完成端到端验证。
