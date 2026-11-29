# 第二步：Cgroup 资源限制

本版本在 [第一步](../01-namespace/README.md) 基础上，通过 systemd scope 和 cgroup v2 限制内存、CPU 时间和任务数。实现详见 [代码阅读指南](CODE.md)。

需要第一步的环境和 rootfs，以及以 systemd 为 PID 1、启用 cgroup v2 和相应控制器的 Linux 主机。第一步的安全和 rootfs 注意事项同样适用。

## 启动

在仓库根目录的**宿主机终端**先给内部脚本添加执行权限：

```bash
chmod +x 02-cgroup/namespace
```

虽然入口通过 `bash` 调用，`unshare` 随后会直接执行 `namespace`；缺少执行权限时会报 `unshare: failed to execute ... Permission denied`。入口 `02-cgroup/tbox` 在下面用 `bash` 启动，不需要执行权限。

在仓库根目录的**宿主机第一个终端**运行：

```bash
sudo bash 02-cgroup/tbox run --name demo --memory 256M --cpus 50 --pids 128 "$HOME/tbox/rootfs" -- /bin/bash
```

```text
sudo bash 02-cgroup/tbox run [--name NAME] [--memory SIZE] [--cpus PERCENT] [--pids COUNT] ROOTFS -- COMMAND [ARG...]
```

选项须放在 rootfs 之前：

- `--name`：容器 hostname，格式与第一步相同。
- `--memory`：内存上限，例如 `256M`；接受正整数及可选的 `K`、`M`、`G` 后缀，不单独禁用 swap。
- `--cpus`：CPU 时间配额的正整数百分比；`50` 表示约半个 CPU 的计算时间，不是 CPU 亲和性。
- `--pids`：整个 cgroup 的任务数上限，包括进程和线程。

未指定的资源限制仍可能受 systemd 配置及祖先 cgroup 约束。命令前台运行，退出后 scope 可能被清理。

## 从宿主机和容器两侧验证

保持第一个终端的容器 shell 运行。下面所有宿主机命令均在**第二个宿主机终端**执行。

### 1. 查找容器的宿主机 PID

```bash
sudo ps -eo pid,ppid,args --forest
```

找到本次运行的 `unshare` 和它的直接子进程。例如：

```text
18457  sudo bash 02-cgroup/tbox run ...
18458  └─ unshare ... --fork ... /bin/bash
18464      └─ /bin/bash
```

直接子进程 `/bin/bash` 是容器初始 shell。记下它的 **PID 列**作为宿主机 PID；上例为 `18464`，不是其父进程 `unshare` 的 `18458`。多个实例时，结合启动命令和父子关系辨认。更多说明见[第一步](../01-namespace/README.md#从宿主机和容器两侧对照)。

本例中，`systemd-run --scope` 将启动的命令放入临时 scope：最终执行 `unshare` 的进程 `18458` 已在该 scope 中，其子进程 `18464` 继承了所属 cgroup。父进程 `18457` 则仍在登录会话的 scope 中。**进程树展示父子关系，cgroup 树展示资源管理归属**，两棵树不必相同；实际归属以 `/proc/<PID>/cgroup` 为准。

`systemd-cgls` 中的登录会话 `session-….scope` 可能只显示 sudo 等会话进程；容器 shell 位于另一个 scope，不一定出现在该片段中。不要把登录会话中的 sudo PID 当作容器 PID。下面直接用 shell PID 查询其所属 cgroup，记下实际 scope 名称，清理时可能用到。

### 2. 检查 cgroup 配置

在**宿主机第二个终端**执行，将 PID 替换为上一步查到的值：

```bash
HOST_PID=12345  # 替换为容器 shell 的宿主机 PID
sudo cat "/proc/$HOST_PID/cgroup"
CGROUP_PATH=$(sudo awk -F: '$1 == "0" {print $3}' "/proc/$HOST_PID/cgroup")
printf 'cgroup: %s\n' "$CGROUP_PATH"
sudo systemd-cgls "/sys/fs/cgroup$CGROUP_PATH"
sudo cat "/sys/fs/cgroup$CGROUP_PATH/memory.max"
sudo cat "/sys/fs/cgroup$CGROUP_PATH/cpu.max"
sudo cat "/sys/fs/cgroup$CGROUP_PATH/pids.max"
```

`/proc/$HOST_PID/cgroup` 的输出通常类似 `0::/system.slice/run-….scope`；路径和 scope 名称以实际输出为准。示例限制预期分别为 `268435456`、配额与周期之比 0.5（例如 `50000 100000`）、`128`。`max` 表示本级未设置上限，祖先仍可能更严格。以上假设 cgroup v2 挂载在标准位置，scope 退出后路径可能消失。

例如，在上面的实例中，**宿主机终端**执行：

```bash
sudo cat /proc/18458/cgroup  # unshare
sudo cat /proc/18464/cgroup  # 容器初始 shell
```

两者可以都输出 `0::/system.slice/run-p18458-i18458.scope`，表明它们属于同一个 scope。`0::` 是 cgroup v2 统一层级的标识，后面是 cgroup 路径；不应假定 scope 名称总遵循这个具体格式。可同时检查 `sudo cat /proc/18457/cgroup`，对照 sudo 父进程的归属。所有 PID 和路径都应换成当前实例的实际值。

### 3. 在容器内对照并观察事件

**在第一个终端的容器 shell 内**执行 `echo $$` 和 `hostname`，对照 PID 和 hostname；更多 namespace 检查见[第一步](../01-namespace/README.md#从宿主机和容器两侧对照)。rootfs 不一定挂载 cgroup 文件系统，限制值以上述宿主机检查为准。

实际触发限制后，可在**宿主机第二个终端**查看事件：

```bash
sudo cat "/sys/fs/cgroup$CGROUP_PATH/pids.current"
sudo cat "/sys/fs/cgroup$CGROUP_PATH/pids.events"
sudo cat "/sys/fs/cgroup$CGROUP_PATH/memory.events"
sudo cat "/sys/fs/cgroup$CGROUP_PATH/cpu.stat"
```

对比负载前后的计数：`pids.events` 的 `max` 增加表示触及任务数限制；`cpu.stat` 的 `nr_throttled` 增加表示发生 CPU 配额节流；`memory.events` 记录内存限制相关事件。仅看到配置值不代表限制已触发。检查完成后在容器 shell 输入 `exit`。

### 为什么看到两个 sudo 进程？

登录会话的 `session-….scope` 中可能出现两行相同的 sudo 命令。可在**宿主机终端**查看父子关系，PID 需替换为实际值：

```bash
sudo ps -o pid,ppid,args -p 18455,18457
```

例如：

```text
  PID  PPID COMMAND
18455  1477 sudo bash 02-cgroup/tbox run ...
18457 18455 sudo bash 02-cgroup/tbox run ...
```

`18457` 的 `PPID` 是 `18455`，因此它是第一个 sudo 进程的子进程；`18455` 由 PID 为 `1477` 的 shell 启动。sudo 启用伪终端时可能产生这样的进程结构，具体职责取决于 sudo 版本和配置。这是一次 sudo 调用，不代表两个容器。脚本通过 `systemd-run --scope` 在另一个临时 scope 中运行容器命令。

## 清理

在**容器 shell**输入 `exit`。命令退出后 systemd 会结束临时 scope，并在适当时清理 cgroup；在**宿主机终端**用 `sudo systemd-cgls` 检查本次 `run-….scope` 是否已消失。scope 名称以运行期间查到的实际名称为准。

若进程仍在运行，先确认 scope 名称，再在宿主机执行 `sudo systemctl stop 'run-实际名称.scope'` 停止该 scope；这会结束其中的进程。可再次使用 `systemd-cgls` 检查。不要手动删除 systemd 管理的 cgroup 目录。rootfs 的清理方法见[第一步](../01-namespace/README.md#清理)。

## 实现与限制

脚本使用 `systemd-run --scope` 创建临时 scope，由 systemd 管理生命周期。cgroup 本身不依赖 systemd，也可以直接使用 [Linux cgroup v2 接口](https://docs.kernel.org/admin-guide/cgroup-v2.html)。用户命令直接作为 PID 1，没有完整 init 功能。目前仅做过语法和参数检查，尚未在 Linux systemd 环境验证实际限制。
