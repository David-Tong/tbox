# 第二步代码阅读指南：cgroup 资源限制

本步骤有两个脚本：[tbox](tbox) 解析参数并向 systemd 申请资源限制；[namespace](namespace) 是第一步运行器的副本，负责创建 namespace 和启动命令。使用示例见 [README](README.md)。

以这条命令为例：

```bash
sudo bash 02-cgroup/tbox run --name demo --memory 256M --cpus 50 --pids 128 "$HOME/tbox/rootfs" -- /bin/sh
```

整体过程：

```text
tbox：解析并检查参数
  → systemd-run：请求创建设置了资源限制的 scope
    → namespace：创建隔离环境
      → chroot：运行 /bin/sh
```

### 1. 什么是 cgroup 和 scope？

cgroup 是内核用来组织进程并控制资源的机制。可以把它想成一个“进程分组”：给组设置内存或 CPU 限制后，组内进程共同受这些限制约束。子进程通常继承父进程所在的 cgroup。

systemd 管理宿主机上的 cgroup。这里脚本不直接在 `/sys/fs/cgroup` 下创建目录，而是通过 `systemd-run --scope` 请求 systemd 创建临时 scope，并指定资源属性。

例如本例将请求的设置交给 systemd：

| 参数 | systemd 属性 | 含义 |
| --- | --- | --- |
| `--memory 256M` | `MemoryMax=256M` | 整组的内存上限 |
| `--cpus 50` | `CPUQuota=50%` | 相当于 半个 CPU 的总计算时间配额 |
| `--pids 128` | `TasksMax=128` | 组内任务数上限，包含线程 |

限制能否使用，以及实际效果，还取决于 systemd、控制器和祖先 cgroup 的配置。脚本不单独禁止 swap。

### 2. 脚本入口

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
usage() { echo "Usage: ..." >&2; exit 2; }
[[ ${1-} == run ]] || usage
shift
```

第一行使用 Bash；`set` 启用严格模式，具体说明见[第一步指南](../01-namespace/CODE.md)。`usage` 是输出用法并退出的函数；此处为便于阅读省略了提示正文，完整内容在脚本中。

`${1-}` 安全读取第一个参数。若不是 `run`，`|| usage` 会执行错误提示；通过检查后，`shift` 去掉 `run`。

### 3. 逐个读取选项

```bash
name=tbox
memory=
cpus=
pids=

while (( $# )); do
    case $1 in
        --name|--memory|--cpus|--pids)
            (( $# >= 2 )) || usage
            case $1 in
                --name)
                    name=$2
                    ;;
                --memory)
                    memory=$2
                    ;;
                --cpus)
                    cpus=$2
                    ;;
                --pids)
                    pids=$2
                    ;;
            esac
            shift 2
            ;;
        --*)
            usage
            ;;
        *)
            break
            ;;
    esac
done
```

开始时名称默认为 `tbox`，其他变量为空。`$#` 是剩余参数数量；只要还有参数，循环就检查第一个参数 `$1`。

以 `--memory 256M` 为例：

1. 外层 `case` 匹配到支持的选项。
2. `(( $# >= 2 )) || usage` 要求选项后还有一个参数。
3. 内层 `case` 将 `$2` 的值 `256M` 保存到 `memory`。
4. `shift 2` 去掉选项和值，继续处理下一项。

遇到不认识的 `--...` 就显示用法；遇到普通参数时 `break`，把它当作 rootfs。因此所有选项须放在 rootfs 之前。相同选项重复出现时，后一次赋值覆盖前一次。

### 4. 取出 rootfs 和容器命令

```bash
(( $# >= 3 )) || usage
rootfs=$1
shift
[[ $1 == -- && $# -ge 2 ]] || usage
shift
```

至少要剩下 `ROOTFS -- COMMAND` 三项。保存 rootfs 后移除它，检查下一个参数是 `--`，并且后面有命令；再移除 `--`。

例如：

```text
处理前：/path/rootfs  --  /bin/sh  -c  echo hello
处理后：                  /bin/sh  -c  echo hello
```

图中 `echo hello` 如果原本是一个带引号的参数，仍是一个参数。剩余参数会用 `"$@"` 逐个传递，不会由外层脚本重新拼成 shell 命令。

### 5. 检查名称和限制值

```bash
[[ $name =~ ^[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?$ && ${#name} -le 63 ]] || {
    echo "Invalid name" >&2
    exit 2
}

[[ -z $memory || $memory =~ ^[1-9][0-9]*[KMG]?$ ]] || {
    echo "Invalid --memory (example: 256M)" >&2
    exit 2
}

[[ -z $cpus || $cpus =~ ^[1-9][0-9]*$ ]] || {
    echo "Invalid --cpus (positive integer percentage)" >&2
    exit 2
}

[[ -z $pids || $pids =~ ^[1-9][0-9]*$ ]] || {
    echo "Invalid --pids" >&2
    exit 2
}
```

`=~` 用正则表达式检查字符串；`${#name}` 是名称长度。`-z` 表示字符串为空，空值被视为未设置限制。

- 名称为 1–63 个 ASCII 字母、数字或连字符，首尾为字母或数字。
- 内存为正整数，可带大写 `K`、`M`、`G`，例如 `256M`。
- CPU 和任务数为正整数；CPU 单位是百分比，例如 `50`。

检查失败时 `|| { ...; }` 输出错误并退出。当前实现中，显式传入空字符串与省略该限制效果相同。

### 6. 检查运行环境

```bash
(( EUID == 0 )) || {
    echo "Run as root" >&2
    exit 1
}

[[ -f /sys/fs/cgroup/cgroup.controllers ]] || {
    echo "cgroup v2 is required" >&2
    exit 1
}
```

第一行检查有效用户 ID 是否为 root；第二行检查 cgroup v2 的标志文件是否存在。这只是基本检查，不代表 systemd 一定可用、所需控制器一定可用，或请求的限制一定能成功设置。

rootfs 的路径及 `proc` 检查由后续的 `namespace` 脚本完成。

### 7. 把参数变成 systemd 属性

```bash
props=()
[[ -z $memory ]] || props+=(--property="MemoryMax=$memory")
[[ -z $cpus ]] || props+=(--property="CPUQuota=$cpus%")
[[ -z $pids ]] || props+=(--property="TasksMax=$pids")
```

`props` 是 Bash 数组。`[[ -z $memory ]] || ...` 的意思是：如果内存值**不是空的**，就把一个属性追加到数组。其他两项同理。

示例参数会产生三个独立数组元素：

```text
--property=MemoryMax=256M
--property=CPUQuota=50%
--property=TasksMax=128
```

省略某个选项时不会追加相应属性；该项仍可能受到 systemd 默认配置或祖先 cgroup 的限制。

### 8. 通过 systemd 启动容器

```bash
script_dir=$(cd -- "$(dirname -- "$0")" && pwd -P)
exec systemd-run --quiet --scope "${props[@]}" -- \
    bash "$script_dir/namespace" run --name "$name" "$rootfs" -- "$@"
```

第一行找到当前脚本所在的目录，因此不依赖用户从哪个目录调用脚本。第二行的组成部分：

- `exec`：用 `systemd-run` 替换当前 Bash。
- `--scope`：请求 systemd 创建 scope；`--quiet` 减少提示输出。
- `"${props[@]}"`：将数组中的属性逐个作为参数传入；空数组不传入属性。
- `--` 之后：scope 中要执行的命令，即 `namespace` 脚本及其参数。

#### systemd-run 的选项是什么意思？

先看一个不涉及容器的例子：

```bash
systemd-run --quiet --scope \
  --property=MemoryMax=256M \
  --property=CPUQuota=50% \
  --property=TasksMax=128 \
  -- /bin/sleep 60
```

这条命令请求 systemd 创建一个带资源限制的临时 scope，并在其中运行 `sleep 60`。scope 中的进程组成一个由 systemd 管理的资源控制范围，限制通过 cgroup 实施。

- `systemd-run`：请求 systemd 创建临时单元并运行后面的命令。
- `--quiet`：减少提示输出，不改变资源限制。
- `--scope`：使用临时 scope 来管理进程和资源。
- `--property=MemoryMax=256M`：限制 scope 的内存用量为 256 MiB；此属性不单独禁止 swap。
- `--property=CPUQuota=50%`：限制整个 scope 的 CPU 时间配额，约相当于半个 CPU 的计算时间。组内进程共同使用这份配额，并非每个进程各有一份。
- `--property=TasksMax=128`：最多允许 128 个任务，任务包括进程和线程。
- `-- /bin/sleep 60`：`--` 标记 systemd-run 选项结束，后面是要执行的命令。

每行末尾的反斜杠 `\` 表示命令在下一行继续。在 tbox 中，`/bin/sleep 60` 的位置换成了 `namespace` 脚本；随后启动的用户命令及其后代继承 scope 的限制。实际限制还受 systemd、控制器和祖先 cgroup 的约束。

#### 用具体参数展开

假设用户执行：

```bash
sudo bash 02-cgroup/tbox run \
  --name demo --memory 256M --cpus 50 --pids 128 \
  /home/alice/tbox/rootfs -- /bin/sh -c 'echo hello'
```

脚本解析后，假设脚本目录是 `/home/alice/project/02-cgroup`，主要变量为：

```bash
name=demo
rootfs=/home/alice/tbox/rootfs
script_dir=/home/alice/project/02-cgroup
props=(
  --property=MemoryMax=256M
  --property=CPUQuota=50%
  --property=TasksMax=128
)
```

剩余的 `"$@"` 包含三个参数：`/bin/sh`、`-c` 和 `echo hello`。因此启动命令相当于：

```bash
exec systemd-run --quiet --scope \
  --property=MemoryMax=256M \
  --property=CPUQuota=50% \
  --property=TasksMax=128 \
  -- \
  bash /home/alice/project/02-cgroup/namespace \
    run --name demo /home/alice/tbox/rootfs \
    -- /bin/sh -c 'echo hello'
```

这里有两个用途不同的 `--`：

1. 第一个属于 `systemd-run`，后面是 scope 中要运行的命令。
2. 第二个传给 `namespace` 脚本，分隔 rootfs 和容器内的命令。

`"${props[@]}"` 将数组元素逐个作为独立参数传递；`"$@"` 同样保留原有命令参数的边界，因此 `'echo hello'` 不会被拆成两个参数。

`namespace` 创建隔离环境后再执行用户命令。scope 建立与资源属性设置由 systemd 负责；如果调用失败，不能认为容器成功获得限制。namespace 内的详细步骤见[第一步代码指南](../01-namespace/CODE.md)。

这份实现仍需在实际 Linux/systemd 环境中验证；不能仅根据参数解析成功判断资源限制已生效。
