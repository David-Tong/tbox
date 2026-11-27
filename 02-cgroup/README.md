# 第二步：cgroup 资源限制

在第一步的 namespace 基础上，使用 systemd 管理的 cgroup v2 scope 限制内存、CPU 和任务数。前台运行，仅用于可信代码。

需要 Linux、以 systemd 为 PID 1 的系统、cgroup v2、root 权限及第一步所需工具和 rootfs。systemd 和内核必须提供相应控制器。参见 [第一步的 rootfs 准备](../01-namespace/README.md) 和 [代码阅读指南](CODE.md)。

在仓库根目录执行：

```bash
sudo bash 02-cgroup/tbox run --name demo --memory 256M --cpus 50 --pids 128 "$HOME/tbox/rootfs" -- /bin/sh
```

命令格式：

```text
sudo bash 02-cgroup/tbox run [--name NAME] [--memory SIZE] [--cpus PERCENT] [--pids COUNT] ROOTFS -- COMMAND [ARG...]
```

各参数的含义：

- `run`：创建并在前台运行容器。
- `--name NAME`：可选，设置容器内的 hostname；默认是 `tbox`。名称长度为 1–63 个字符，仅允许 ASCII 字母、数字和连字符，首尾须为字母或数字。它不会创建持久容器记录。
- `--memory SIZE`：可选，设置整个 cgroup 的内存上限。例如 `256M`；接受正整数及可选的 `K`、`M`、`G` 后缀。此选项不单独禁止使用 swap。
- `--cpus PERCENT`：可选，设置 CPU 时间配额的百分比。例如 `50` 表示约半个 CPU 的计算时间配额，`100` 表示一个 CPU 的配额。它不是 CPU 核心数量，也不是指定 CPU 亲和性；目前只接受正整数。
- `--pids COUNT`：可选，设置 cgroup 的任务数上限，包含进程和线程；例如 `128`。
- `ROOTFS`：准备好的根文件系统目录。
- `--`：分隔 rootfs 和容器内命令。
- `COMMAND [ARG...]`：在 rootfs 内执行的程序及其参数，例如 `/bin/sh`。

选项须放在 `ROOTFS` 之前，可调整顺序。未指定的资源限制仍受 systemd 配置及祖先 cgroup 限制。


## 检查 cgroup 设置

容器运行期间，可以在**另一个宿主机终端**检查实际生效的 cgroup 文件。以下步骤使用上面的 `demo` 示例。

1. 在容器内的 shell 中运行：

   ```sh
   echo $$
   ```

   这显示的是容器 PID namespace 中的 PID，通常为 `1`，**不是宿主机 PID**。保持容器运行。

2. 在宿主机的另一个终端，查看 systemd 管理的 cgroup 和进程：

   ```bash
   sudo systemd-cgls
   ```

   在输出中找到本次运行对应的临时 `run-….scope`，再找到其下的 `/bin/sh` 或其他用户命令，将显示的宿主机 PID 填入下面的 `HOST_PID`。如果有多个 scope 或相同命令，需要结合启动时间等信息辨认。不要直接把容器内的 PID 1 当作宿主机 PID。

   ```bash
   HOST_PID=<宿主机上的容器进程PID>
   ```

3. 查看该进程所属的 cgroup v2 路径：

   ```bash
   cat "/proc/$HOST_PID/cgroup"
   ```

   输出通常类似 `0::/system.slice/run-....scope`，实际路径和名称由 systemd 决定。提取路径并查看设置：

   ```bash
   CGROUP_PATH=$(awk -F: '$1 == "0" {print $3}' "/proc/$HOST_PID/cgroup")
   printf 'cgroup: %s\n' "$CGROUP_PATH"
   sudo cat "/sys/fs/cgroup$CGROUP_PATH/memory.max"
   sudo cat "/sys/fs/cgroup$CGROUP_PATH/cpu.max"
   sudo cat "/sys/fs/cgroup$CGROUP_PATH/pids.max"
   ```

   对于示例参数，预期分别看到 `268435456`（256 MiB）、通常为 `50000 100000`（CPU 配额与周期，比例为 50%）和 `128`。CPU 的具体周期可能不同；判断时将第一项除以第二项。若值为 `max`，表示该 cgroup 的对应项没有设置上限。祖先 cgroup 仍可能施加更严格的限制，因此这些文件显示的是本级配置，不一定是完整的有效上限。

4. 检查完毕后，在容器终端输入 `exit`。scope 结束后，相关 cgroup 可能被 systemd 清理，届时上述路径不再存在。

以上方法适用于标准 cgroup v2 挂载位置；如果进程太快退出或 PID 选择错误，就无法检查到预期结果。

## 为什么使用 systemd 管理 cgroup？

cgroup 是 Linux 内核功能，**并不要求必须使用 systemd**。当前实现调用 `systemd-run --scope`，是把创建 scope、设置资源属性和管理其生命周期交给 systemd，脚本可以更专注于参数和容器启动。在 systemd 管理的主机上，这也避免脚本随意修改由 systemd 管理的其他 cgroup。

### 不使用 systemd 的接口可以吗？

可以。程序可以直接操作 cgroup v2 在 `/sys/fs/cgroup` 下提供的接口文件。假设已经有一个允许当前程序管理的容器 cgroup，并且控制器可用，就可以写入：

```bash
echo 268435456 > "$container_cgroup/memory.max"   # 256 MiB
echo "50000 100000" > "$container_cgroup/cpu.max" # 50% CPU 配额
echo 128 > "$container_cgroup/pids.max"
echo "$pid" > "$container_cgroup/cgroup.procs"
```

这里的 `$container_cgroup` 和 `$pid` 是说明用的变量，**不是可以直接复制运行的完整脚本**。写入 `cgroup.procs` 会把对应进程加入该 cgroup；随后创建的子进程通常会继承它。

写入文件本身并不复杂，需要额外处理的是完整流程：

1. **取得可管理的子树**：在 systemd 主机上，通常先获取委托的 cgroup 子树，再在其中管理自己的容器；不随意修改 systemd 管理的其他子树。
2. **检查并启用控制器**：确认 memory、cpu、pids 等控制器可用，并遵守 cgroup v2 的层级规则。
3. **同步启动顺序**：先设置限制，再把启动进程加入 cgroup，最后才让用户命令运行，避免命令在限制生效前执行。
4. **处理退出和失败**：等待或终止剩余进程，并在合适的时候删除容器的 cgroup；部分初始化失败时也要清理。

Bash 可以实现这些步骤，代码会比当前版本长。直接操作接口更适合学习 cgroup 的底层细节；当前版本选择 systemd，主要是简化管理流程。

参考：[Linux cgroup v2 文档](https://docs.kernel.org/admin-guide/cgroup-v2.html)、[systemd 的 cgroup 委托说明](https://systemd.io/CGROUP_DELEGATION/)。

systemd 负责创建和清理 scope。资源限制受控制器、systemd 配置和祖先 cgroup 限制；内存限制不单独禁用 swap。程序直接作为 PID 1，仍没有完整的信号转发和进程管理。脚本不提供 Docker 式状态管理或生产安全隔离。

目前只进行了语法和参数检查，尚未在 Linux systemd 环境中验证实际限制。
