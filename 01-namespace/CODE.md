# tbox 代码阅读指南

本文按执行顺序解释 [tbox 脚本](tbox)；环境准备和运行示例见 [使用文档](README.md)。

### 1. 脚本入口与错误处理

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
```

第一行指定用 Bash 执行。第二行启用严格模式：`-e` 在许多未处理的命令失败时退出，`-u` 禁止引用未设置的变量，`pipefail` 使管道中任一命令失败可反映到管道退出状态；`-E` 让 ERR trap 在函数等上下文中继承，本脚本目前没有设置 ERR trap。`-e` 有条件判断等例外，不能理解为所有非零状态都会立即退出。

### 2. 内部入口：容器环境如何准备

tbox 脚本会运行两次：

1. 第一次由用户通过 `tbox run ...` 启动，检查参数，然后调用 `unshare`。
2. `unshare` 创建 namespace 后，再次运行这个脚本，并传入 `--inside`。第二次才会执行本节的代码。

例如，用户运行 `tbox run /home/alice/tbox/rootfs -- /bin/sh` 后，第二次启动脚本时，参数相当于：

```text
--inside  /home/alice/tbox/rootfs  tbox  /bin/sh
   $1              $2               $3      $4
```

这时脚本已经在新的 mount、UTS、IPC、network 和 PID namespace 中，但还没有切换到 rootfs。

#### 2.1 判断是否进入内部入口

```bash
if [[ ${1-} == --inside ]]; then
```

`$1` 是第一个参数。`${1-}` 表示：如果第一个参数不存在，就用空字符串。这样没有参数时也不会因为脚本开启了 `set -u` 而报错。

第一次运行时，第一个参数是 `run`，所以跳过这个分支；第二次是 `--inside`，所以进入分支。

#### 2.2 检查并整理参数

内部入口依次接收 `--inside ROOTFS NAME COMMAND [ARG...]`，至少需要四个参数。脚本保存 `$2` 为 rootfs、`$3` 为名称，接着执行 `shift 3`，移除前三个参数，剩下的 `"$@"` 是用户命令及参数，包含空格的参数仍保持完整。

```bash
if (( $# < 4 )); then
    echo "Internal error: missing rootfs or command" >&2
    exit 2
fi
rootfs=$2
container_name=$3
shift 3
```

#### 2.3 将挂载传播设为私有

理解这条命令，先区分两种不同的操作：

1. **修改文件内容**：例如在目录里创建文件、修改配置。
2. **修改挂载关系**：例如在某个目录上挂载或卸载一个文件系统，让该目录显示另一个文件系统的内容。

`mount --make-rprivate /` 控制的是第二种：**挂载和卸载事件是否向其他关联的挂载点传播**。它不会隔离普通文件的修改。

##### 先看文件修改

假设同一目录被绑定到两个路径：

```text
/data       ─┐
             ├─ 访问同一批文件
/container  ─┘
```

即使挂载传播设为私有，向 `/container/a.txt` 写入内容后，通过 `/data/a.txt` 仍能看到修改，因为两条路径访问的是同一份文件。私有传播不会撤销或隐藏文件写入。

##### 再看挂载操作

假设两个挂载点原本处于可以相互传播挂载事件的关系中。如果在其中一个挂载点下面挂载新文件系统，这个挂载事件可能自动传播到另一个关联挂载点。

将传播属性设为 private 后，新的挂载和卸载事件不会向其他挂载点传播，也不会接收传播。例如，在私有挂载下的 `/container/proc` 挂载 proc，不会仅因为挂载传播而使关联挂载点下也出现这次挂载。这与两个路径是否能访问同一份普通文件是不同的问题。

##### 对应 tbox 的代码

```bash
mount --make-rprivate /
```

这条命令在新的 mount namespace 中，把 `/` 及其已有子挂载点的传播属性递归地设为 private：`r` 表示递归，`private` 表示不传播挂载和卸载事件。

它为后面的操作做准备：

```bash
mount -t proc proc "$rootfs/proc"
```

这样在新 namespace 中挂载 proc 时，这次挂载不会通过共享传播机制传到其他挂载视图。

**它不会复制 rootfs，也不会保护 rootfs 的文件内容。** 容器里修改 rootfs 中的文件，修改仍会保留在宿主机的原目录中；私有传播也不构成安全沙箱。

#### 2.4 把 rootfs 绑定挂载到自身

```bash
mount --bind "$rootfs" "$rootfs"
```

普通 bind mount 是把已有目录显示到另一个位置。例如，将 `/data` 绑定到 `/view` 后，两处看到的是同一批文件，不是两份副本。

这里来源和目标都是 `"$rootfs"`，所以操作前后路径和文件看起来一样：

```text
操作前：rootfs 是一个目录
操作后：rootfs 仍是同一目录，同时成为一个挂载点
```

这样做是为了演示如何把 rootfs 准备成独立挂载点；**对本脚本随后执行的 `chroot` 和挂载 `proc` 来说，这一步不是必须的**。它不会复制 rootfs、隔离文件修改或提升安全性。运行结束且 mount namespace 不再被持有时，该绑定挂载会随 namespace 释放。

#### 2.5 挂载 proc 文件系统

```bash
mount -t proc proc "$rootfs/proc"
```

三个关键部分分别是：

- `-t proc`：文件系统类型是 proc。
- 第二个 `proc`：传给 mount 的来源名称；proc 是虚拟文件系统，不是磁盘上的来源目录。
- `"$rootfs/proc"`：挂载点，例如 `/home/alice/tbox/rootfs/proc`。

挂载之前，这里通常只是 rootfs 中的空目录。挂载之后，它显示内核提供的进程和系统信息；因为此操作在新的 PID namespace 中执行，proc 的进程视图对应这个 namespace。

挂载会暂时遮住该目录原有的内容。它属于新 mount namespace；当 namespace 不再被任何进程或其他引用持有时，挂载会释放，原来的目录仍然存在。

#### 2.6 设置容器 hostname

```bash
hostname "$container_name"
```

在新的 UTS namespace 中设置名称；省略 `--name` 时默认为 `tbox`。该设置不影响宿主机的 hostname。

#### 2.7 切换根目录并启动用户命令

```bash
exec chroot "$rootfs" "$@"
```

`chroot` 将用户命令看到的根目录切换到 rootfs。例如，命令是 `/bin/sh` 时，它指向 rootfs 内的 `/bin/sh`，也就是示例中的 `/home/alice/tbox/rootfs/bin/sh`。

`exec` 用 `chroot` 替换当前 Bash，`chroot` 随后执行用户命令；用户命令因而占据这个 PID namespace 的 PID 1。这里没有独立的 init 进程负责转发信号或回收孤儿进程。

`--inside` 是脚本自身使用的内部入口，不应手工调用：它不重复外层检查。如果准备过程中的命令失败，严格模式会使脚本退出；挂载是否能成功也取决于内核权限和系统策略。

#### 为什么使用 exec？

`exec` 会让当前进程运行另一个程序，替换当前的 Bash；它本身不创建新的子进程。这里的执行过程是：

```text
内部 Bash（PID 1） → exec chroot → 用户命令（仍是 PID 1）
```

如果不写 `exec`，Bash 通常会启动 `chroot` 并等待它，Bash 自己仍作为 PID 1 留在前面。使用 `exec` 让用户命令直接成为 PID 1，进程关系更简单，退出状态也直接来自该命令。

这也有代价：PID 1 有特殊的信号和子进程回收职责；本脚本没有专门的 init 来承担这些职责，因此并非所有程序都适合直接作为 PID 1。

脚本末尾的 `exec unshare ...` 同样用 `unshare` 替换外层 Bash，避免额外保留一个等待的 shell。之后创建新子进程的是 `unshare --fork`，不是 `exec`。

### 3. 外层入口：解析用户命令

脚本先检查 `run`，再读取可选的 `--name NAME`；未指定时名称为 `tbox`。名称仅允许 1–63 个 ASCII 字母、数字和连字符，首尾须为字母或数字。然后读取 rootfs，要求后面有 `--` 和至少一个命令。

```bash
container_name=tbox
if [[ ${1-} == --name ]]; then
    if (( $# < 2 )); then
        echo "Expected a value after --name" >&2
        exit 2
    fi
    container_name=$2
    shift 2
fi
if [[ ! $container_name =~ ^[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?$ || ${#container_name} -gt 63 ]]; then
    echo "Invalid name: use 1-63 letters, digits or hyphens, starting and ending with a letter or digit" >&2
    exit 2
fi
```

`shift 2` 移除选项和名称。剩余的命令参数通过 `"$@"` 原样传递。名称只是 UTS hostname，不会创建可查询的容器记录或检查重复名称。

### 4. 权限和路径检查

这一步要回答三个问题：**是不是 root 用户？rootfs 路径存不存在？路径里的 `proc` 是不是一个可用的目录？**

假设用户传入的 rootfs 是 `./rootfs`，当前目录为 `/home/alice/tbox`。

#### 第一步：检查权限

```bash
if (( EUID != 0 )); then
    echo "tbox must run as root" >&2
    exit 1
fi
```

`EUID` 是当前进程的有效用户 ID，root 的 ID 是 `0`。`EUID != 0` 表示当前不是 root：脚本会把错误信息输出到标准错误（`>&2`），然后以失败状态退出（`exit 1`）。

因此通常需要使用 `sudo` 启动。即使是 root，系统策略也可能不允许创建 namespace 或挂载。

#### 第二步：确认路径存在，并转换为绝对路径

```bash
if ! rootfs=$(realpath -e -- "$rootfs"); then
    echo "Cannot resolve ROOTFS" >&2
    exit 1
fi
```

先看等号右侧：

```bash
realpath -e -- "$rootfs"
```

它检查路径是否存在，并输出解析后的绝对路径。`-e` 要求路径存在；`--` 表示后面是路径而不是选项；双引号确保带空格的路径仍作为一个参数。

假如 `./rootfs` 存在且不是符号链接，命令可能输出：

```text
/home/alice/tbox/rootfs
```

`$(...)` 把这个输出取回来，`rootfs=...` 再把它保存到变量中。路径中的符号链接也会被解析。

如果路径不存在，`realpath` 会失败。`if ! ...; then` 中的 `!` 表示“如果命令失败”，于是脚本输出 `Cannot resolve ROOTFS` 并退出；`realpath` 也可能输出自己的错误信息。

#### 第三步：检查目录结构

```bash
if [[ $rootfs == / || ! -d $rootfs || ! -d $rootfs/proc || -L $rootfs/proc ]]; then
    echo "ROOTFS must be a directory other than / containing a real proc directory" >&2
    exit 1
fi
```

`[[ ... ]]` 是条件判断，`||` 表示“或者”。下面四个条件**只要有一个成立**，脚本就报错退出：

| 条件 | 什么时候成立 | 为什么要检查 |
| --- | --- | --- |
| `$rootfs == /` | rootfs 是宿主机的根目录 `/` | 避免把整个宿主机根目录用作 rootfs |
| `! -d $rootfs` | rootfs 不是目录 | 容器的根文件系统必须是目录 |
| `! -d $rootfs/proc` | rootfs 下的 `proc` 不存在或不是目录 | 后面需要在这里挂载 proc 文件系统 |
| `-L $rootfs/proc` | rootfs 下的 `proc` 是符号链接 | 要求挂载点是真实目录 |

例如，下面的结构可以通过这一步：

```text
/home/alice/tbox/rootfs/
├── bin/
│   └── sh
└── proc/        # 真实目录，稍后用作挂载点
```

为什么已经检查 `-d`，还要检查 `-L`？因为 `-d` 会跟随符号链接：如果 `proc` 是一个指向目录的链接，`-d` 仍可能认为它是目录。`-L` 则专门识别并拒绝符号链接。

这些检查只验证路径和目录结构，不会检查 `/bin/sh` 能否运行，也不能保证 rootfs 完整或安全。

#### 为什么不检查 `/bin/sh`？

tbox 运行的是用户在 `--` 后指定的命令，不一定是 `/bin/sh`。例如，用户可以直接运行 `/usr/bin/env`；这时即使没有 `/bin/sh`，也不应该仅因此拒绝启动。

当用户选择 `/bin/sh` 时，rootfs 必须有可用的 shell，以及它需要的动态加载器和库。README 前面的 `test -x` 是针对该示例的初步检查；它不能保证依赖齐全。实际运行时由 `chroot` 尝试执行用户命令，命令或解释器缺失、架构不兼容等情况会导致启动失败。

#### 为什么这里只检查 `/proc` 目录？

因为脚本明确要执行 `mount -t proc proc "$rootfs/proc"`，这个挂载操作需要一个已有的目录作为**挂载点**。检查目录存在且不是符号链接，只是该操作的前置检查，并不保证挂载一定成功，也不代表 rootfs 的其他内容已经完整。程序、动态库、`/dev` 等是否足够，要看用户运行的命令；当前最小实现没有逐项检查或准备它们。

#### debootstrap 创建的 `/proc` 里有什么？

通常，完成 debootstrap 后，在没有其他挂载的情况下，rootfs 中的 `proc` 是一个空目录，作用是预留挂载点；实际内容可以在自己的环境中检查：

```bash
sudo ls -la "$HOME/tbox/rootfs/proc"
findmnt --target "$HOME/tbox/rootfs/proc"
```

`findmnt --target` 显示包含该路径的文件系统，查看输出中的 `TARGET`：如果它不是 rootfs 的 `proc` 目录本身，不能据此认为该目录单独挂载了文件系统。实际结果也可能受已有挂载或 rootfs 修改影响。

tbox 进入新的 mount 和 PID namespace 后，在这个目录上挂载 proc 虚拟文件系统。此时容器内看到的 `/proc/1`、`/proc/self` 等是内核动态提供的接口，不是 debootstrap 事先下载的普通文件。新挂载会暂时遮住挂载点原有的内容，卸载或 mount namespace 释放后，原有目录仍在；运行器不会把这些虚拟文件复制进 rootfs。关于 proc 与 PID namespace 的关系，可参考 [Linux PID namespace 手册](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html)。

### 5. 创建 namespace 并重新进入脚本

这一段是 tbox 的核心：它调用 `unshare` 创建隔离环境，然后**再次运行 tbox 脚本**，让脚本在新环境里完成挂载并启动用户程序。

```bash
script=$(realpath -e -- "$0")
exec unshare --mount --uts --ipc --net --pid --fork --kill-child \
    "$script" --inside "$rootfs" "$container_name" "$@"
```

#### 先看一遍执行顺序

以 `sudo 01-namespace/tbox run "$HOME/tbox/rootfs" -- /bin/sh` 为例：

```text
第一次运行 tbox
  ├─ 检查参数、权限和 rootfs
  └─ exec unshare ...
       ├─ 创建 namespace
       └─ fork 子进程，再次运行 tbox --inside ROOTFS tbox /bin/sh
            ├─ 设置挂载和 hostname
            └─ exec chroot ROOTFS /bin/sh
                 └─ 在 rootfs 中执行 /bin/sh，成为容器内 PID 1
```

图中的缩进表示执行关系；`exec` 表示当前进程被新程序替换，并不额外创建一个子进程。`unshare --fork` 创建的子进程才进入新的 PID namespace。

#### 保存脚本自己的路径

```bash
script=$(realpath -e -- "$0")
```

`$0` 是当前脚本的调用路径，例如 `01-namespace/tbox`。`realpath -e` 把它解析成存在的绝对路径，例如 `/home/alice/project/01-namespace/tbox`，并保存到 `script`。这样 `unshare` 可以根据这个路径再次启动脚本。

#### 用 unshare 创建隔离视图

```bash
unshare --mount --uts --ipc --net --pid --fork --kill-child ...
```

`unshare` 是宿主机上的系统工具。这里的选项告诉它创建哪些 namespace：

| 选项 | 创建的 namespace | 在本示例中可以观察到什么 |
| --- | --- | --- |
| `--mount` | Mount | 容器的挂载表独立，脚本在其中挂载新的 `/proc` |
| `--uts` | UTS | 脚本可以把容器 hostname 设为 `tbox` |
| `--ipc` | IPC | System V IPC 等对象拥有独立视图 |
| `--net` | Network | 网络栈独立；脚本不配置网卡或启用 loopback |
| `--pid` | PID | 容器中的进程拥有独立 PID 视图 |

这些选项创建隔离视图，并不会复制 rootfs，也不会自动设置 cgroup 资源限制。用户进程仍与宿主机共享内核。

#### 为什么需要 --fork？

`--pid` 设立新的 PID namespace，但调用 `unshare` 的进程不会因此移动到新的 PID namespace；**随后创建的子进程**才会进入。这里的 `--fork` 让 `unshare` 创建子进程并在其中执行后面的脚本。

这个子进程是新 PID namespace 的第一个进程，PID 为 1。它运行内部版 tbox 后，内部脚本通过 `exec chroot ...` 被用户程序替换；因此用户程序仍占据 PID 1。

#### 再次启动脚本时传了什么？

```bash
"$script" --inside "$rootfs" "$container_name" "$@"
```

假设 rootfs 是 `/home/alice/tbox/rootfs`，可以把这部分理解为：

```bash
/home/alice/project/01-namespace/tbox --inside /home/alice/tbox/rootfs tbox /bin/sh
```

- `"$script"`：刚保存的 tbox 脚本路径。
- `--inside`：告诉脚本进入顶部的内部入口，而不是再次解析 `run`。
- `"$rootfs"`：传入已经解析的 rootfs 路径。
- `"$container_name"`：传入名称，供内部入口设置 hostname。
- `"$@"`：逐个传入外层入口保留下来的用户命令和参数；双引号保证每个参数保持原样。

再次运行时，第 2 节的内部入口负责设置挂载、hostname，并执行 `chroot`。它不会再调用这一段 `unshare`，因此不会无限重复。

#### exec、--kill-child 与退出

外层的 `exec unshare ...` 用 `unshare` 替换第一次运行的 Bash；内部的 `exec chroot ...` 最终用用户程序替换内部 Bash。两处 `exec` 都不是在创建新进程。

`--kill-child` 让等待子进程的 `unshare` 在收到相应终止信号时向子进程发送信号。它不等于完整的信号转发或 init：用户程序直接担任 PID 1，必须自行处理相关行为。用户程序退出后，`unshare` 结束等待并返回状态。

### 6. 退出与清理

用户命令退出后，`unshare` 结束等待并返回状态。PID namespace 的 PID 1 退出时，内核会终止该 namespace 内剩余的进程；当 mount namespace 不再被进程或其他引用持有时，其中的挂载随之释放。脚本不删除 rootfs，也不保存容器状态。

