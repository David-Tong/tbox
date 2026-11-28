# 第三步代码阅读指南：网卡与网络转发

本步骤的 [tbox](tbox) 在宿主机上配置网络，再启动 [namespace](namespace) 和用户命令。先了解 [第二步代码](../02-cgroup/CODE.md) 中的资源参数和 systemd scope，会更容易理解本节。运行前提与示例见 [README](README.md)。

示例：

```bash
sudo bash 03-network/tbox run --name demo --memory 256M --cpus 50 --pids 128 --interface eth0 "$HOME/tbox/rootfs" -- /bin/sh
```

假设宿主机连接外网的接口叫 `eth0`。脚本会创建一对虚拟网卡（veth），把其中一端放进容器的网络 namespace，另一端留在宿主机。容器通过这对网卡把数据交给宿主机，再由宿主机转发到外网：

```text
容器网络 namespace                            宿主机网络 namespace

  容器网卡 eth0         veth 网卡对             宿主机网卡 tb...h
  10.231.0.2/30  <------------------------->  10.231.0.1/30
  默认网关 10.231.0.1                                  |
                                                       v
                                                IPv4 转发 + NAT
                                                       |
                                                       v
                                              外网接口 eth0
                                                       |
                                                       v
                                                      外网
```

数据从容器发往外网时，依次经过：

1. 容器使用默认网关 `10.231.0.1`，从容器内的 `eth0` 发出数据包。
2. 数据包通过 veth 到达宿主机端 `tb...h`；这个名字中的 `...` 代表脚本使用的进程 ID。
3. 宿主机转发数据包，并通过 NAT 伪装源地址，再从宿主机的外网接口 `eth0` 发出。
4. 返回的数据包沿相反方向经过宿主机和 veth，回到容器。

图中的 `tb...h` 是宿主机这一端的网卡名称示意，三个点不是实际名称的一部分。脚本用当前进程 ID 生成 veth 两端的名字：假设进程 ID 是 `1234`，宿主机端叫 `tb1234h`（`h` 表示 host），容器端最初叫 `tb1234c`（`c` 表示 container）。容器端移入网络 namespace 后会改名为 `eth0`。这两个接口是一对，数据从一端发出，会从另一端收到。

图中有两个叫 `eth0` 的接口：左边是容器内的虚拟网卡，右边是宿主机连接外网的接口。它们位于不同的网络 namespace，因此可以同名；`--interface eth0` 指的是右边的宿主机接口。

### 1. 解析参数和资源限制

脚本开头与第二步类似，解析 `--name`、`--memory`、`--cpus`、`--pids`，并额外解析：

```bash
--interface)
                    interface=$2
                    ;;
```

`--interface` 必填，表示**宿主机的出口接口**，不是容器中的 `eth0`。`shift 2` 去掉选项和值；遇到 rootfs 后，剩余用户命令通过 `"$@"` 原样传递。选项、正则验证、`props` 数组和 systemd 属性详见[第二步第 3–7 节](../02-cgroup/CODE.md)。

```bash
[[ -n $interface && $interface =~ ^[a-zA-Z0-9_.-]+$ && ${#interface} -le 15 ]] || {
    echo "A valid --interface is required" >&2
    exit 2
}
```

这里检查接口名不为空、字符符合脚本允许的范围、长度不超过 15。之后还会用 `ip link show` 检查它在宿主机是否存在。

### 2. 检查运行环境

```bash
for tool in ip nft flock; do
    command -v "$tool" >/dev/null || {
        echo "Missing command: $tool" >&2
        exit 1
    }
done

ip link show dev "$interface" >/dev/null || {
    echo "Interface does not exist: $interface" >&2
    exit 1
}

[[ $(cat /proc/sys/net/ipv4/ip_forward) == 1 ]] || {
    echo "Enable IPv4 forwarding before running tbox" >&2
    exit 1
}
```

- `command -v` 检查需要的命令能否找到；`>/dev/null` 隐藏正常输出。
- `ip link show` 检查用户填写的出口接口存在，但不保证它一定可以访问外网。
- `ip_forward` 是宿主机是否转发 IPv4 数据包的开关。脚本要求它已是 `1`，**不会帮用户修改这个全局设置**。

前面还检查了 root 权限和 cgroup v2。检查通过不等于现有防火墙一定允许流量。

### 3. 加锁并检查实验网段

```bash
exec 9>/run/lock/tbox-network.lock
flock -n 9 || {
    echo "Another tbox network session is active" >&2
    exit 1
}

[[ -z $(ip -4 route show exact 10.231.0.0/30) ]] || {
    echo "Subnet 10.231.0.0/30 is already routed" >&2
    exit 1
}
```

本实现固定使用 `10.231.0.0/30`，不能让多个实例同时使用同一个子网：

1. `exec 9>...` 打开锁文件，并把文件描述符 9 保持在当前 shell 中。
2. `flock -n 9` 尝试获取锁；`-n` 表示拿不到就立即失败，不等待。
3. `ip -4 route show exact ...` 查询宿主机是否已有**完全相同的路由**。输出非空就退出。

为什么检查宿主机的路由？实验会用一对 veth 连接宿主机和新的 network namespace：宿主机端配置 `10.231.0.1/30`，namespace 端配置 `10.231.0.2/30`。宿主机端的地址作为 namespace 的默认网关，让发往其他网络的数据包先到达宿主机，再由宿主机转发。配置宿主机端地址时，内核通常还会自动添加 `10.231.0.0/30` 的直连路由，使宿主机知道通过这条 veth 到达 namespace，包括将外部返回的数据包送回去。

因此，实验开始前要检查宿主机是否已有相同网段的路由，避免与现有网络发生路由冲突。这里是检查已有路由，并不是要求用户事先手动配置这条路由；实验稍后配置地址时会生成它。

路由检查这行可以从里向外读：

- `ip -4 route show exact 10.231.0.0/30` 查询 IPv4 路由表中目标**恰好为**该网段的路由；`-4` 指 IPv4，`exact` 表示精确匹配。
- `$(...)` 执行查询，并将命令的输出放到当前位置。
- `[[ -z ... ]]` 判断输出是否为空：没有匹配的路由时条件为真；有输出时条件为假。
- `|| { ...; }` 表示条件为假时执行后面的代码块：打印提示，并以退出码 1 结束脚本。

例如，查询返回 `10.231.0.0/30 dev eth0` 时，输出非空，脚本就会退出。这里判断的是查询的**输出**；脚本并未单独检查 `ip` 查询是否执行成功。

锁用于协调遵循同一锁文件的脚本实例，不能阻止其他程序使用该网段。精确查询也不能发现所有重叠网段；运行前仍要检查 VPN 和其他主机路由。

### 4. 生成本次资源名称

```bash
id=$$
ns="tbox-$id"
host="tb${id}h"
peer="tb${id}c"
table="tbox_${id}"
created_ns=0
created_link=0
created_table=0
```

`$$` 是当前 shell 的进程 ID。脚本用它拼出 network namespace、veth 两端和 nftables 表的名称，减少与其他资源重名的机会。

三个 `created_...` 变量是清理标记：只有相应资源创建成功后才设为 1，这样中途失败也能知道哪些资源需要清理。PID 命名并不能保证遇到异常残留时绝不冲突；创建命令失败会使脚本退出。

### 5. 注册清理逻辑

```bash
cleanup() {
    local status=$?
    trap - EXIT

    (( created_table == 0 )) || nft delete table ip "$table" || echo "Failed to remove nft table $table" >&2
    (( created_link == 0 )) || ip link delete "$host" 2>/dev/null || echo "Failed to remove link $host" >&2
    (( created_ns == 0 )) || ip netns delete "$ns" || echo "Failed to remove namespace $ns" >&2

    exit "$status"
}

trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
```

`trap cleanup EXIT` 安排 shell 退出时运行清理函数。`local status=$?` 先保存退出前的状态；`trap - EXIT` 取消 EXIT trap，避免函数里的 `exit` 再次触发自己。

每一行都先看标记：如果资源未创建则跳过；已创建就尝试删除。删除失败会输出提示，但函数最终仍返回原来的状态，清理失败本身不会改变退出码。

INT 和 TERM 分别安排以 130、143 退出，随后触发 EXIT 清理。Bash 在等待前台命令时处理信号的时机取决于进程和 shell 状态；SIGKILL、系统崩溃等情况无法执行 trap，所以不能保证所有异常都自动清理。

### 6. 创建 network namespace 和 veth

```bash
ip netns add "$ns"
created_ns=1

ip link add "$host" type veth peer name "$peer"
created_link=1
ip link set "$peer" netns "$ns"
```

第一行创建名为 `$ns` 的 network namespace，并在成功后设置清理标记。

`ip link add "$host" type veth peer name "$peer"` 创建一对相连的虚拟网卡，分别命名为 `$host` 和 `$peer`。可以把它们想成一根虚拟网线的两端：从一端发出的数据会从另一端收到。刚创建时，两端都在宿主机的网络命名空间中。`created_link=1` 记录创建成功，以便退出时清理。

`ip link set "$peer" netns "$ns"` 把 `$peer` 移入新 namespace，`$host` 留在宿主机；移动后两端仍然相连：

```text
宿主机                         新 namespace
$host  <---- 虚拟连接 ---->  $peer
```

后续脚本会把 `$peer` 重命名为 `eth0`，并给两端配置地址。这样 namespace 内的程序可以通过 `eth0` 把数据发送给宿主机，再由宿主机转发到外部网络。

### 7. 配置地址、网卡和路由

```bash
ip addr add 10.231.0.1/30 dev "$host"
ip link set "$host" up
ip -n "$ns" link set lo up
ip -n "$ns" link set "$peer" name eth0
ip -n "$ns" addr add 10.231.0.2/30 dev eth0
ip -n "$ns" link set eth0 up
ip -n "$ns" route add default via 10.231.0.1
```

逐条来看：

1. `ip addr add 10.231.0.1/30 dev "$host"`：给宿主机侧的 veth 网卡 `$host` 添加 IPv4 地址 `10.231.0.1`，`/30` 指定子网前缀长度。内核通常会同时添加通往 `10.231.0.0/30` 的直连路由。
2. `ip link set "$host" up`：启用宿主机侧网卡，使它能够收发数据。
3. `ip -n "$ns" link set lo up`：在 `$ns` 指定的 network namespace 中启用回环接口 `lo`。创建 network namespace 时，内核会自动创建属于它的 `lo`，但该接口默认处于关闭状态，所以需要在这里启用。namespace 内的程序访问 `127.0.0.1` 时，流量留在该 namespace 内，不经过 veth；启用它也不会影响宿主机的 `lo`。后续命令中的 `-n "$ns"` 也表示在这个 namespace 中操作。
4. `ip -n "$ns" link set "$peer" name eth0`：把已移入 namespace 的 veth 端 `$peer` 重命名为 `eth0`，方便在 namespace 内使用。
5. `ip -n "$ns" addr add 10.231.0.2/30 dev eth0`：给 namespace 内的 `eth0` 添加地址 `10.231.0.2/30`。它与宿主机端的 `10.231.0.1/30` 处于同一子网，因此可以通过 veth 直接通信。
6. `ip -n "$ns" link set eth0 up`：启用 namespace 内的 `eth0`，使这一端能够收发数据。
7. `ip -n "$ns" route add default via 10.231.0.1`：在 namespace 中添加默认路由。当目标没有匹配到更具体的路由时，将数据包交给下一跳 `10.231.0.1`，也就是宿主机的 veth 端。

veth 把 namespace 的 `eth0` 和宿主机侧网卡连接起来。两端都已启用并配置了同一子网的地址，因此 namespace 可以通过这条链路到达宿主机的 `10.231.0.1`。为 `eth0` 配置 `10.231.0.2/30` 时，内核通常会自动添加通往 `10.231.0.0/30` 的直连路由，指向 `eth0`。

两个网卡分别属于不同的 network namespace，各自的 IP 地址配置在对应 namespace 的网卡上。虽然网络环境隔离，veth 两端仍然相连，可以像用网线连接的两台机器一样通信：

```text
新 namespace                         宿主机的网络 namespace
eth0                                $host
10.231.0.2/30  <---- veth 连接 --->  10.231.0.1/30
```

每个 veth 网卡本身只属于一个 namespace；跨越 namespace 的是这对网卡之间的连接关系。内核知道它们互为对端，会将一端发出的帧交给另一端。

每个 namespace 只使用自己的网卡和路由表，不需要知道对方 namespace 的存在。例如，tbox 通过 `eth0` 发出询问谁拥有 `10.231.0.1` 的 ARP 请求，宿主机侧的 `$host` 收到后，由宿主机网络协议栈识别并回复。tbox 收到回复后，就可以向宿主机侧的 MAC 地址发送数据帧。

默认路由选中 `10.231.0.1` 作为下一跳后，内核通过直连路由确定从 `eth0` 发出，并通过 ARP 获取宿主机 veth 端的 MAC 地址。数据帧从 `eth0` 发出后，由相连的宿主机 veth 端收到。下一跳是 `10.231.0.1`，但 IP 数据包的目标地址仍是原来的地址。

### 8. 添加转发和 NAT 规则

`nft` 是配置 Linux 内核中 nftables 的命令行工具，可以用来匹配和处理网络数据包，例如过滤流量或进行网络地址转换（NAT）。本实验用它配置宿主机的转发和源地址伪装规则。

**nftables 和 iptables 的关系：**两者都是配置 Linux 网络包过滤和 NAT 的工具体系，都通过内核的 Netfilter 机制处理数据包。iptables 是较早的体系；nftables 是后来的替代方案，使用 `nft` 命令管理规则。系统中的 `iptables` 命令可能使用传统的 `iptables-legacy` 后端，也可能使用基于 nftables 的 `iptables-nft` 兼容后端；可以用 `iptables --version` 查看。两者的规则都可能影响实验流量：本脚本的链接受数据包，并不保证宿主机其他链也会接受它。

nftables 将配置组织为三个层次：**表（table）**包含链，**链（chain）**包含规则，**规则（rule）**指定匹配条件和处理动作。基础链通过 hook 连接到数据包处理过程中的位置；例如 `forward` 对应宿主机转发数据包的位置，`postrouting` 对应路由之后、数据包离开之前的位置。

下面的命令依次创建表、链和规则：

```bash
nft add table ip "$table"
created_table=1
nft add chain ip "$table" forward '{ type filter hook forward priority 0; policy accept; }'
nft add rule ip "$table" forward iifname "$host" oifname "$interface" accept
nft add rule ip "$table" forward iifname "$interface" oifname "$host" ct state established,related accept

nft add chain ip "$table" postrouting '{ type nat hook postrouting priority srcnat; policy accept; }'
nft add rule ip "$table" postrouting ip saddr 10.231.0.2 oifname "$interface" masquerade
```

下面按创建顺序拆解。这里的 `ip` 是 nftables 的地址族，表示 IPv4，并不是 `ip` 命令；`"$table"` 等是 shell 变量，双引号保证变量值作为一个参数传递。

#### 创建表和转发链

结果：创建一个 IPv4 规则表和接入宿主机转发路径的基础链，后续转发规则放在这个链里。

```bash
nft add table ip "$table"
created_table=1
nft add chain ip "$table" forward '{ type filter hook forward priority 0; policy accept; }'
```

| 部分 | 含义 |
| --- | --- |
| `nft add table` | 创建表，作为链和规则的容器。 |
| `ip "$table"` | 指定 IPv4 地址族和脚本生成的表名。 |
| `created_table=1` | shell 赋值，记录表已创建，供退出时清理使用；不是 nft 命令。 |
| `nft add chain ip "$table" forward` | 在该 IPv4 表中创建名为 `forward` 的链。 |
| `type filter` | 指定过滤类型的基础链。 |
| `hook forward` | 将链接入宿主机转发数据包的处理点。 |
| `priority 0` | 设置本链在 `forward` hook 上的优先级为 `0`，也可写作 `filter`。同一 hook 上数值越小的链越先执行；相同优先级的链不应依赖执行顺序。 |
| `policy accept` | 包到达链末尾时默认接受。 |

单引号让 shell 将花括号和分号作为链定义传给 `nft`。

#### 容器到外网的转发规则

结果：接受从容器 veth 进入宿主机、并从指定外网接口发出的转发流量。

```bash
nft add rule ip "$table" forward iifname "$host" oifname "$interface" accept
```

| 部分 | 含义 |
| --- | --- |
| `nft` | 调用 nftables 管理工具。 |
| `add rule` | 向链的末尾添加一条规则。 |
| `ip` | 指定 IPv4 地址族；`ip6` 用于 IPv6，`inet` 可用于两者。 |
| `"$table"` | 表名，由脚本生成。 |
| `forward` | 要添加规则的链名。 |
| `iifname "$host"` | 匹配宿主机的入接口名，即宿主机一侧的 veth。 |
| `oifname "$interface"` | 匹配路由选出的出口接口名。 |
| `accept` | 两个条件都匹配时接受该包。 |

接口方向从宿主机角度看：容器发出的包从 `$host` 进入宿主机，再由路由选中的 `$interface` 发出。

`$interface` 是脚本变量，不是 shell 的默认变量；它的值由运行 `tbox` 时的 `--interface` 参数指定。例如传入 `--interface eth0`，这里就匹配 `oifname "eth0"`。该参数只指定规则要匹配的接口，实际出口由宿主机路由表决定；只有路由选出的出口与指定接口一致，才满足这个条件。

#### 外网到容器的响应规则

结果：接受从外网接口进入、发往容器 veth 且属于已有连接或相关连接的响应流量。

```bash
nft add rule ip "$table" forward iifname "$interface" oifname "$host" ct state established,related accept
```

| 部分 | 含义 |
| --- | --- |
| `nft add rule` | 添加规则。 |
| `ip "$table" forward` | 指定 IPv4 地址族、表名和链名。 |
| `iifname "$interface"` | 入接口是宿主机的外网接口。 |
| `oifname "$host"` | 出接口是宿主机一侧的 veth。 |
| `ct state` | 按连接跟踪状态匹配。 |
| `established,related` | 匹配已有连接的流量或与已有连接相关的流量。 |
| `accept` | 所有匹配条件成立时接受该包。 |

例如，容器请求外部服务器后，服务器的响应可以匹配 `established`；`related` 包括与连接相关的某些 ICMP 错误。外部主动发起的新连接通常是 `new`，不会匹配这条规则，但本链默认策略仍为 `accept`，因此不能仅凭此规则认为新连接会被阻止。

#### 创建源 NAT 链

结果：创建一个接入数据包出口前处理点的 NAT 基础链，后续源地址转换规则放在这个链里。

可以把这个 NAT 链想成**快递出门前的寄件地址修改处**：创建链只是设立处理位置，下一步添加 `masquerade` 规则才规定如何修改地址。

假设容器要访问外部服务器：

- 容器地址：`10.231.0.2`
- 宿主机出口地址：`192.168.1.10`
- 外部服务器地址：`203.0.113.20`

容器发出的包，刚到宿主机时像一封信：

```text
寄件地址：10.231.0.2
收件地址：203.0.113.20
```

宿主机查路由后，数据包在离开前经过 `postrouting`。下一步的 `masquerade` 规则会把匹配数据包的寄件地址改成出口接口的地址，发出去时变成：

```text
寄件地址：192.168.1.10
收件地址：203.0.113.20
```

服务器回复 `192.168.1.10` 时，宿主机的连接跟踪记录会帮助它把回复的目标地址转换回 `10.231.0.2`，再送给容器。

```bash
nft add chain ip "$table" postrouting '{ type nat hook postrouting priority srcnat; policy accept; }'
```

| 部分 | 含义 |
| --- | --- |
| `nft add chain` | 创建链。 |
| `ip "$table"` | 指定 IPv4 地址族和表名。 |
| `postrouting` | 新链的名称；这个名称由脚本选择。 |
| `'{ ... }'` | 花括号包围链定义；外层单引号使 shell 原样传递其中的分号等字符。 |
| `type nat` | 指定 NAT 类型的基础链。 |
| `hook postrouting` | 将链接入路由决定之后、包离开之前的处理点。 |
| `priority srcnat` | 设置本链在 `postrouting` hook 上的优先级；`srcnat` 对应数值 `100`。同一 hook 上数值越小的链越先执行；相同优先级的链不应依赖执行顺序。 |
| `policy accept` | 包到达链末尾时默认接受。 |

#### 添加地址伪装规则

结果：容器通过指定出口访问外网时，源地址被转换为宿主机出口接口的地址，响应可通过连接跟踪转换回来。

```bash
nft add rule ip "$table" postrouting ip saddr 10.231.0.2 oifname "$interface" masquerade
```

| 部分 | 含义 |
| --- | --- |
| `nft add rule` | 添加规则。 |
| 第一个 `ip` | 指定包含目标表的 IPv4 地址族。 |
| `"$table" postrouting` | 指定表名和链名。 |
| 第二个 `ip saddr 10.231.0.2` | 匹配 IPv4 包的源地址为容器地址 `10.231.0.2`。 |
| `oifname "$interface"` | 匹配指定的出口接口。 |
| `masquerade` | 对匹配的连接进行源地址伪装，使用出口接口的地址。 |

连接的第一个包用于选择 NAT 映射，后续包使用连接跟踪保存的映射。外部服务器看到的源地址是宿主机出口地址；响应到达时，连接跟踪执行反向转换，使包能够被路由回容器。必要时 NAT 也会转换传输层端口。

响应为什么能回到容器？虽然只配置了 `postrouting` 源 NAT 规则，内核会利用连接跟踪保存的映射自动进行反向转换。例如前面的地址对应关系如下：

```text
请求转换前：10.231.0.2   → 203.0.113.20
请求转换后：192.168.1.10 → 203.0.113.20

响应转换前：203.0.113.20 → 192.168.1.10
响应转换后：203.0.113.20 → 10.231.0.2
```

响应从宿主机外网接口进入后，在 `prerouting` 阶段、路由查找之前，NAT 根据连接跟踪记录将目标地址恢复为 `10.231.0.2`，不需要另写一条 `prerouting` NAT 规则。接着宿主机查路由：给宿主机 veth 配置 `10.231.0.1/30` 时，内核通常会添加 `10.231.0.0/30` 的直连路由，因此目标 `10.231.0.2` 对应的出口是宿主机 veth。响应再经过 `forward` 链，由 veth 送回容器；上面的反方向规则匹配 `established,related` 状态的流量。

```text
外部服务器 → 外网接口 → prerouting（反向 NAT）→ 路由查找
           → forward → 宿主机 veth → 容器
```

**配置完成后的效果：**当宿主机已启用 IPv4 转发、路由选中的出口与 `$interface` 一致，且其他防火墙规则允许时，容器可以通过宿主机访问外部 IPv4 网络。容器发出的包从 veth 到达宿主机，经 `forward` 链后由 `postrouting` 链做源地址伪装；外部服务器看到的是宿主机出口地址。响应到达后，连接跟踪恢复容器地址，宿主机再通过 veth 将响应转发回容器。

转发链的默认策略是 `accept`，并不会限制其他转发流量。其他 nftables/iptables 链和宿主机防火墙仍可能拒绝流量；此脚本不是完整的宿主机防火墙策略。

`masquerade` 不创建从外网主动访问容器的端口映射；DNS 也不由此配置。

### 9. 带资源限制启动容器

```bash
bash "$script_dir/cgroup" run --netns "$ns" "${cgroup_args[@]}" "$@"

# cgroup ??
exec systemd-run --quiet --scope "${props[@]}" -- \
    ip netns exec "$netns" bash "$script_dir/namespace" run --name "$name" "$rootfs" -- "$@"
```

从左到右看：

1. `systemd-run --scope` 请求带资源属性的 systemd scope，属性由 `props` 提供。
2. `ip netns exec "$ns"` 在刚配置好的 network namespace 中执行后面的命令。
3. `namespace` 脚本创建其他隔离环境、挂载 proc、设置 hostname，并通过 `chroot` 启动用户命令。

第三步的 `namespace` 副本有一处关键差异：`unshare` **没有 `--net`**。因为第 2 步已进入配置好的网络环境，再创建一个新的 network namespace 会让用户命令看不到刚配置的 veth。

这里的 `systemd-run` 前没有 `exec`：外层 Bash 需要在命令结束后继续运行 EXIT trap，清理网络资源。

### 10. 如何确认效果？

在 Linux 实验环境中，需要分别检查容器 IP、默认路由、宿主机转发、防火墙、NAT 和 DNS。建议先测试 IP 连通性，再测试域名；能访问 IP 但不能解析域名时，应检查 rootfs 的 DNS 配置。

本实现尚未完成 Linux 端到端验证。固定网段、宿主机防火墙、scope 控制器和异常中断都可能影响实际结果或清理，具体限制见 [README](README.md)。
