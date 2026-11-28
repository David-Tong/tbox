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

第二行创建一对 veth。可以把 veth 想成一根两端都是网卡的虚拟网线：一端发出的数据从另一端收到。第三行把 `$peer` 端移入新 namespace；`$host` 端留在宿主机。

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

没有 `-n` 的前两行配置宿主机侧：设置 `10.231.0.1/30` 并启用网卡。后面 `ip -n "$ns"` 在新 network namespace 中执行操作：

1. 启用 loopback（`lo`）。
2. 把移入的 veth 改名为 `eth0`。
3. 给它设置 `10.231.0.2/30` 并启用。
4. 设置默认路由，经由宿主机侧地址 `10.231.0.1` 发送非本地流量。

路由负责决定下一跳；它本身不会打开宿主机转发、配置防火墙或 DNS。

### 8. 添加转发和 NAT 规则

```bash
nft add table ip "$table"
created_table=1
nft add chain ip "$table" forward '{ type filter hook forward priority 0; policy accept; }'
nft add rule ip "$table" forward iifname "$host" oifname "$interface" accept
nft add rule ip "$table" forward iifname "$interface" oifname "$host" ct state established,related accept

nft add chain ip "$table" postrouting '{ type nat hook postrouting priority srcnat; policy accept; }'
nft add rule ip "$table" postrouting ip saddr 10.231.0.2 oifname "$interface" masquerade
```

`nft add table ip` 为本次运行新建独立的 IPv4 表；成功后记录标记，供退出时删除。

`forward` 链处理经过宿主机转发的数据包。两条规则分别匹配从容器侧到外网接口的流量，以及从外网接口回到容器侧、属于已建立或相关连接的流量。

这个链的默认策略是 `accept`，并不会限制其他转发流量。其他 nftables/iptables 链和宿主机防火墙仍可能拒绝流量；此脚本不是完整的宿主机防火墙策略。

`postrouting` 是数据包离开前的处理位置。`masquerade` 对匹配的容器源地址做源地址伪装，使外部看到的来源通常是出口接口地址。它不创建从外网主动访问容器的端口映射；DNS 也不由此配置。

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
