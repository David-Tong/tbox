# Bash 版 tbox

想了解脚本的实现过程，请阅读 [tbox 代码阅读指南](CODE.md)。


这是一个用于学习 Linux namespace 和 `chroot` 的最小容器运行器。它以前台方式启动一条命令，通过几个 Linux namespace 改变该命令看到的进程、主机名、网络和挂载视图。

它是教学示例，不是生产容器运行时或安全沙箱。**仅使用可信的 rootfs 和命令**：容器内的 root 仍然是宿主机的 root，没有 user namespace 或其他完整的安全防护。

## 运行环境

- Linux 主机；示例以 Ubuntu 为参考。Windows 上需要使用 Linux 环境，单独的 Git Bash 不能提供 Linux namespace。
- Bash 和 root 权限。
- `unshare`、`mount`、`chroot`、`hostname`、`realpath` 等命令。Ubuntu 上通常由 util-linux、coreutils 和 hostname 等软件包提供。
- 内核和宿主机安全策略允许创建所需 namespace 和执行挂载。在受限的容器或虚拟环境中，即使是 root 也可能没有足够权限。
- 一个与宿主机架构兼容的 Linux rootfs，包含真实的 `proc` 目录、要运行的程序，以及程序依赖的解释器和动态库。

## 准备 rootfs

rootfs 是作为容器根目录使用的目录，不是 Docker 镜像。在 Ubuntu 主机上，可以使用 `debootstrap` 下载并安装一个最小的 Ubuntu 文件系统。以下示例使用 Ubuntu 22.04（代号 `jammy`）。

1. 安装 `debootstrap`：

   ```bash
   sudo apt update
   sudo apt install debootstrap
   ```

2. 创建 rootfs。该过程需要联网，并需要足够的磁盘空间：

   ```bash
   mkdir -p "$HOME/tbox"
   sudo debootstrap jammy "$HOME/tbox/rootfs"
   ```

   其中 `jammy` 是发行版代号，`$HOME/tbox/rootfs` 是当前用户主目录下的目标目录。`$HOME` 在调用 `sudo` 前由当前 shell 展开；默认使用宿主机架构。这里的实验目录与代码仓库分开。

3. 检查基本目录和 shell：

   ```bash
   sudo test -d "$HOME/tbox/rootfs/proc" && echo "proc 目录存在"
   sudo test -x "$HOME/tbox/rootfs/bin/sh" && echo "shell 存在"
   ```

   `/proc` 必须是 rootfs 内已有的真实目录，不能是符号链接。检查 shell 存在并不能保证其依赖完整；如果动态加载器或库缺失，启动仍会失败。

请将这个目录专门用于实验：**容器中对 rootfs 的修改会直接保留在宿主机上**。运行器拒绝将宿主机的 `/` 作为 rootfs。准备或更新软件包需要在容器外进行；本示例启动的容器没有配置联网。

仓库中已有这个最小脚本，但目前只做过 Bash 语法检查，尚未在 Linux 上验证实际的 namespace 和挂载行为。

## 如何观察隔离

在容器内执行 `hostname` 和 `echo $$`，可以观察新的主机名和 PID 视图。`/proc` 是在新 PID namespace 内挂载的，因此提供该 namespace 的进程视图。如果 rootfs 内有 `ps`，可以运行 `ps -ef` 查看进程。

network namespace 独立，但脚本不会配置网卡、路由或启用 loopback，因此不应期待网络连接。mount namespace 的挂载表独立，但这不意味着 rootfs 的文件内容是副本。

## 常见问题

- **提示 `Operation not permitted`**：检查是否以 root 运行，以及宿主机或外层容器是否允许 `unshare` 和挂载。
- **提示 rootfs 或 `proc` 目录无效**：确认路径存在、不是 `/`，并且 rootfs 中的 `proc` 是目录而非符号链接。
- **命令存在却提示无法执行或找不到文件**：检查 rootfs 架构、程序解释器、动态加载器和依赖库是否完整。
- **容器内缺少 `ps` 等命令**：运行器不会安装软件；需要在准备 rootfs 时自行提供。

## 范围和限制

- 不创建 user namespace，容器内 root 与宿主机 root 使用相同的身份；也不提供 capability、seccomp 或 AppArmor 等隔离配置。
- 不设置 cgroup 资源限制，不支持镜像、联网配置、后台运行、状态管理、日志管理或容器恢复。
- 不复制 rootfs，也不提供写时复制；容器内的文件修改会保留。
- 没有专门的 init 进程来统一转发信号和回收孤儿进程；由用户命令直接承担 PID 1 的特殊行为。需要复杂进程管理的程序可能无法按预期运行。
- `chroot` 和 namespace 的组合不是安全边界；不要将宿主机敏感目录或不可信程序用于本示例。

## 使用方法

在仓库根目录执行。下面指定容器名称为 `demo`：

```bash
chmod +x 01-namespace/tbox
sudo 01-namespace/tbox run --name demo "$HOME/tbox/rootfs" -- /bin/sh
```

`01-namespace/tbox` 是仓库中的脚本路径；`"$HOME/tbox/rootfs"` 是宿主机上的 rootfs 目录；`/bin/sh` 是 rootfs 内要运行的 shell。

命令格式：

```text
sudo 01-namespace/tbox run [--name NAME] ROOTFS -- COMMAND [ARG...]
```

- `--name NAME`：可选，必须放在 `ROOTFS` 之前，设置容器的 hostname；省略时默认为 `tbox`。名称为 1–63 个 ASCII 字母、数字或连字符，首尾必须是字母或数字。
- `ROOTFS`：已准备好的根文件系统目录。
- `--`：分隔 rootfs 路径和容器内要运行的命令。
- `COMMAND [ARG...]`：容器内的可执行文件及其参数，路径从容器根目录解析。

名称只用来设置 UTS hostname，不会创建 Docker 式持久记录，也不检查是否与其他运行中的容器重名。

进入上面的 shell 后，可以执行：

```sh
hostname              # 显示 demo
echo $$               # 直接启动的 shell 通常是 PID 1
ls /proc
exit
```

也可以不指定名称，直接运行一条命令：

```bash
sudo 01-namespace/tbox run "$HOME/tbox/rootfs" -- /bin/sh -c 'hostname; echo "PID: $$"'
```

此时 hostname 默认为 `tbox`。命令和参数直接传给 `chroot`；上例中的 `-c` 字符串由容器内的 shell 解释。运行器在前台等待命令结束，通常返回命令的退出状态；如果准备阶段失败，则返回非零状态。
