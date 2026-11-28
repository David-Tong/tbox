# 第三步：虚拟网卡与网络转发

在第二步基础上，通过 veth 连接容器和宿主机，用临时 nftables 规则为容器配置 IPv4 转发和源地址伪装。详细流程见 [代码阅读指南](CODE.md)，命令用法见 [nftables 命令参考](NFTABLES-REF.md)。

需要 systemd、cgroup v2、root、`ip`（iproute2）、`nft`、`flock`、第一步所需工具和已准备的 rootfs。容器命令和所需动态库必须在 rootfs 中。仅用于可信代码及可控的实验主机。

宿主机必须事先启用 IPv4 转发；脚本只检查，不修改该全局设置：

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

这是宿主机全局设置，可能影响其他网络；实验后由管理员按原值恢复。先用 `ip route get 1.1.1.1` 查找实际外网接口，然后在仓库根目录运行（将 `eth0` 改为该接口）：

```bash
sudo bash 03-network/tbox run --name demo --memory 256M --cpus 50 --pids 128 --interface eth0 "$HOME/tbox/rootfs" -- /bin/sh
```

```text
sudo bash 03-network/tbox run [--name NAME] [--memory SIZE] [--cpus PERCENT] [--pids COUNT] --interface IFACE ROOTFS -- COMMAND [ARG...]
```

各参数的含义：

- `run`：创建并在前台运行容器。
- `--name NAME`：可选，设置容器内的 hostname；默认是 `tbox`。名称长度为 1–63 个字符，仅允许 ASCII 字母、数字和连字符，首尾须为字母或数字。名称不会创建持久容器记录。
- `--memory SIZE`：可选，设置整个 cgroup 的内存上限，例如 `256M`；接受正整数及可选的 `K`、`M`、`G` 后缀，不单独禁止使用 swap。
- `--cpus PERCENT`：可选，设置 CPU 时间配额的百分比；`50` 表示约半个 CPU 的计算时间配额，`100` 表示一个 CPU 的配额。它不是核心数量，也不是 CPU 亲和性；目前只接受正整数。
- `--pids COUNT`：可选，设置 cgroup 的任务数上限，包含进程和线程，例如 `128`。
- `--interface IFACE`：必填，指定宿主机的出口网卡，例如 `eth0`；实际名称请根据宿主机路由填写。
- `ROOTFS`：准备好的根文件系统目录。
- `--`：分隔 rootfs 和容器内命令。
- `COMMAND [ARG...]`：在 rootfs 内执行的程序及其参数，例如 `/bin/sh`。

选项须放在 `ROOTFS` 之前，可调整顺序。未指定的资源限制仍受 systemd 配置及祖先 cgroup 限制。

容器使用 `10.231.0.2/30`，宿主机 veth 使用 `10.231.0.1/30`；脚本只允许同一时间运行一个第三步实例，并拒绝已存在的同一子网路由。请确保该子网不与主机、VPN 或其他网络重叠。

容器内可使用已有网络工具测试外网 IP；rootfs 的 DNS 配置和工具需要自行准备。现有宿主机防火墙或其他 nftables/iptables 规则仍可能阻止转发。临时链的默认策略是 accept，不会限制其他转发流量；现有防火墙仍需负责宿主机的整体转发策略。脚本不配置入站端口映射。退出时脚本尝试删除它创建的规则表、veth 和命名网络 namespace；被 SIGKILL、宿主机崩溃等情况中断时可能残留。

本步骤会修改宿主机网络和防火墙，尚未在 Linux 上完成端到端验证。
