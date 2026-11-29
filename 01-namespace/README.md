# 第一步：Namespace 与根文件系统

本版本使用 Linux namespace 和 `chroot`，为前台命令提供独立的进程、主机名、挂载、IPC 和网络视图。实现详见 [代码阅读指南](CODE.md)。

这是教学示例，只运行可信代码：它没有 user namespace，容器内 root 仍是宿主机 root，不是安全沙箱。rootfs 不会被复制，容器对文件的修改会保留在宿主机上。

## 准备环境

需要 Linux、root 权限、Bash、`unshare`、`mount`、`chroot`、`hostname`、`realpath`，以及允许创建 namespace 和挂载的内核及安全策略。Windows 需要 Linux 环境，Git Bash 本身不提供这些功能。

在**宿主机终端**准备与宿主机架构兼容的 rootfs。以 Ubuntu 为例：

```bash
sudo apt update
sudo apt install debootstrap
mkdir -p "$HOME/tbox"
sudo debootstrap jammy "$HOME/tbox/rootfs"
sudo test -d "$HOME/tbox/rootfs/proc" && echo "proc 目录存在"
sudo test -x "$HOME/tbox/rootfs/bin/bash" && echo "bash 存在"
```

rootfs 必须是除宿主机 `/` 以外的目录，并包含真实的 `proc` 目录、目标程序和依赖。文件存在不保证解释器或动态库齐全。建议使用专门的实验目录；第一、二步不配置联网，所需软件需提前准备。

## 启动

在仓库根目录的**宿主机终端**先给脚本添加执行权限。即使用 `bash` 启动，脚本也会通过 `unshare` 再次直接执行自身：

```bash
chmod +x 01-namespace/tbox
```

在仓库根目录的**宿主机第一个终端**运行：

```bash
sudo bash 01-namespace/tbox run --name demo "$HOME/tbox/rootfs" -- /bin/bash
```

格式为 `sudo bash 01-namespace/tbox run [--name NAME] ROOTFS -- COMMAND [ARG...]`。名称只设置 hostname，不创建持久记录；默认 `tbox`，长度 1–63，仅允许 ASCII 字母、数字和连字符，首尾必须是字母或数字。命令以前台方式运行。

## 从宿主机和容器两侧对照

保持第一个终端的容器 shell 运行。**在宿主机第二个终端**查找容器 shell 的宿主机 PID：

```bash
sudo ps -eo pid,ppid,args --forest
```

找到带有 `--fork` 和 `--inside` 的 `unshare` 进程，记下它的 PID。例如以下输出中，`17802` 是启动器的 PID：

```text
root  17802  17801 ... unshare --mount --uts --ipc --net --pid --fork --kill-child ... --inside ... demo /bin/sh
```

**在宿主机第二个终端**查看该 `unshare` 的直接子进程，把 `17802` 换成实际 PID：

```bash
sudo ps -o pid,ppid,args --ppid 17802
```

输出中 `/bin/bash`（或启动时指定的 `/bin/sh`）对应的 `PID` 列就是容器 shell 的宿主机 PID，`PPID` 应为上述 `unshare` PID。`grep demo` 可能找不到 shell：shell 的命令行通常不包含 `demo`。如果容器已退出，就无法再查找该进程。

将查到的 shell PID 填入下方变量，继续在**宿主机第二个终端**执行：

```bash
HOST_PID=12345  # 替换为实际的宿主机 PID
sudo readlink /proc/1/ns/{pid,uts,mnt,net,ipc}
sudo readlink /proc/$HOST_PID/ns/{pid,uts,mnt,net,ipc}
sudo grep '^NSpid:' /proc/$HOST_PID/status
hostname
sudo readlink /proc/$HOST_PID/root
```

两组 namespace 编号应不同；`NSpid` 显示各层 PID，最后一项通常是容器内的 1。不要把容器内 PID 1 当成宿主机 PID。宿主机 hostname 不变，进程的根目录指向 rootfs。

`sudo grep '^NSpid:' /proc/$HOST_PID/status` 从进程状态文件中筛选 `NSpid` 行；`^` 表示匹配行首。例如，宿主机上 PID 为 `17805` 的容器初始 shell 可能显示：

```text
NSpid:  17805  1
```

这两个数字是**同一个进程**在不同层级 PID namespace 中的 PID：宿主机看到 `17805`，容器内看到 `1`。如果还有更深层的嵌套 PID namespace，后面会继续列出对应 PID。具体数字以实际运行结果为准。

### 为什么 unshare 和容器 shell 的 PID namespace 不同？

以一次运行 `/bin/sh` 后又在容器内启动 `bash` 为例，宿主机看到的进程树可以是：

```text
17802  unshare ... --fork ... --inside ... /bin/sh
17805  └─ /bin/sh
17811      └─ bash
```

`17802` 是 `unshare` 启动器，`17805` 是它创建的子进程，最终通过 `exec chroot` 运行 `/bin/sh`；`17811` 是该 shell 启动的 Bash。`exec` 替换进程中的程序，不创建新进程，因此初始 shell 保留宿主机 PID `17805`。

例如，**在宿主机终端**查看这两个进程：

```bash
sudo readlink /proc/17802/ns/{pid,uts,mnt,net,ipc}
sudo readlink /proc/17805/ns/{pid,uts,mnt,net,ipc}
```

可能看到 `uts`、`mnt`、`net`、`ipc` 的编号相同，而 `pid` 不同。这是因为 `unshare --pid` 创建的 PID namespace 用于**之后创建的子进程**，调用 `unshare` 的进程自身仍留在原 PID namespace；`--fork` 随后创建的子进程才进入新 PID namespace，成为其中的 PID 1。相比之下，此处创建的 UTS、mount、network 和 IPC namespace 会供 `unshare` 进程自身使用，并由子进程继承。因此 `17802` 的 PID namespace 可以与宿主机 PID 1 相同，但其他四项已经是新的。

可以在**宿主机终端**对照 `sudo readlink /proc/1/ns/pid`，以及 `sudo readlink /proc/17802/ns/pid_for_children`：后者通常与 `17805` 的 `ns/pid` 相同。示例 PID 和 namespace 编号每次运行都可能不同，实际检查时请替换。进程可以同时在宿主机 PID namespace 和嵌套的 PID namespace 中拥有不同 PID；宿主机看到的 `17805` 在容器内通常是 `1`。

**在第一个终端的容器 shell 内**执行：

```bash
hostname                # demo
echo $$                 # 直接启动的 shell 通常为 1
ls /proc                # 容器的 PID 视图
cat /proc/self/mountinfo # 容器的挂载视图
cat /proc/net/dev       # 容器的网络接口
```

本版本不配置网卡和路由，也不启用 loopback。**在宿主机第二个终端**对照挂载视图：

```bash
sudo cat "/proc/$HOST_PID/mountinfo"
sudo cat /proc/1/mountinfo
```

检查完成后，在容器 shell 输入 `exit`。

## 清理

在**容器 shell**中输入 `exit`，前台命令结束；当相关进程全部退出后，脚本创建的 namespace 和其中的挂载随之释放。可以在**宿主机终端**用 `ps -eo pid,ppid,args --forest` 确认对应的 `unshare` 和容器进程已退出。

如果会话异常中断，先在宿主机查找该实例的进程；确认 PID 后，可用 `sudo kill <PID>` 结束对应的 `unshare` 进程。脚本使用 `--kill-child`，会在 `unshare` 退出时向其子进程发送信号；再检查是否仍有属于该实例的进程。不要对未确认的 PID 操作。

rootfs 是持久目录，不会自动删除。如果不再需要，确认其中没有要保留的数据且没有进程或挂载仍在使用后，在**宿主机终端**删除实验目录，例如 `sudo rm -rf -- "$HOME/tbox/rootfs"`。该操作会永久删除 rootfs 内的文件；第二、三步也可能使用它。

## 限制与排查

- `Operation not permitted`：检查 root 权限以及内核、宿主机或外层容器对 namespace 和挂载的限制。
- `unshare: failed to execute ... Permission denied`：检查上面的执行权限，以及仓库所在文件系统是否以 `noexec` 挂载。
- 程序存在但无法执行：检查 rootfs 架构、解释器和动态库；缺少工具时需提前安装。
- 不设置 cgroup 限制、网络连接或持久状态。用户命令直接作为 PID 1，没有专门的 init 转发信号和回收孤儿进程。
- 当前仅做过语法检查，尚未在 Linux 验证实际 namespace 和挂载行为。
