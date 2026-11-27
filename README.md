# tbox

用 Bash 分三步学习容器运行原理。每一步都在仓库根目录下独立存放：

1. [01-namespace](01-namespace/README.md)：namespace、rootfs 和自定义名称（已实现）。
2. [02-cgroup](02-cgroup/README.md)：使用 cgroup v2 设置资源上限（已实现，待 Linux 验证）。
3. [03-network](03-network/README.md)：配置虚拟网卡和网络转发（已实现，待 Linux 验证）。

每一步的实现状态以各目录的说明为准；这是一项教学项目，只运行可信代码。
