# 第三步：虚拟网卡与网络转发

本版本在 [第二步](../02-cgroup/README.md) 基础上创建网络 namespace 和 veth，通过宿主机 IPv4 转发及 nftables 源地址伪装连接外网。实现详见 [代码阅读指南](CODE.md)，命令用法见 [nftables 命令参考](NFTABLES-REF.md)。

需要前两步的环境和 rootfs，以及宿主机上的 `ip`（iproute2）、`nft` 和 `flock`。仅在可控实验主机运行可信代码。容器内验证网络需要提前在 rootfs 中安装相应工具。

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

在仓库根目录运行，将 `eth0` 替换为实际出口接口：

```bash
sudo bash 03-network/tbox run --name demo --memory 256M --cpus 50 --pids 128 --interface eth0 "$HOME/tbox/rootfs" -- /bin/bash
```

```text
sudo bash 03-network/tbox run [--name NAME] [--memory SIZE] [--cpus PERCENT] [--pids COUNT] --interface IFACE ROOTFS -- COMMAND [ARG...]
```

`--interface` 必填，其余选项与[第二步](../02-cgroup/README.md#启动)相同，均须放在 rootfs 之前。脚本使用容器地址 `10.231.0.2/30` 和宿主机 veth 地址 `10.231.0.1/30`，同一时间只允许一个第三步实例。请确保子网不与主机、VPN 或其他网络重叠。

## 从宿主机和容器两侧验证

保持第一个终端的容器 shell 运行。**在宿主机第二个终端**执行：

```bash
sudo ip netns list
ip -br addr
sudo nft list ruleset
```

找到本次的 `tbox-<PID>` 网络 namespace、地址为 `10.231.0.1/30` 的 `tb<PID>h` 网卡，以及 `ip tbox_<PID>` nftables 表；后者包含转发和 `masquerade` 规则。后缀由脚本生成。继续在**宿主机第二个终端**查看该网络 namespace，将名称替换为实际值：

```bash
NS=tbox-12345  # 替换为实际名称
sudo ip -n "$NS" addr
sudo ip -n "$NS" route
```

**在第一个终端的容器 shell 内**执行；rootfs 需要提供 `ip` 和 `ping`：

```bash
ip -br addr                # eth0 应有 10.231.0.2/30，lo 已启用
ip route                   # 默认路由经 10.231.0.1
ping -c 2 10.231.0.1      # 测试到宿主机 veth
ping -c 2 1.1.1.1         # 测试外网 IP，不依赖 DNS
```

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
