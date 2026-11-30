---
url: /mod/docker.md
---
# x docker

基于 x-cmd 封装原生 Docker 命令，提供更友好的交互式操作界面与快捷命令，简化容器与镜像管理流程，提升日常开发与运维效率。


::: tip
交互式环境默认设置了一个别名 `alias xd='x docker'`
:::


## 例子

从 ECR 拉取 ubuntu 镜像

```sh
x docker ecpull ubuntu
```

启动一个新的容器并安装 x-cmd，但不会更改 rc 文件，默认不启动 x-cmd，需要手动执行 `x-cmd`

```sh
x docker run -x [OPTIONS] <IMAGE>
```

在正在运行的容器中安装 x-cmd，并执行命令，会尝试更改rc文件

```sh
x docker exec -x [OPTIONS] <CONTAINER> <COMMAND>
```

基于 fzf 的交互式 Docker 管理界面，支持容器与镜像的快速选择与操作

```sh
xd fz
```

从 ECR 拉取 alpine 镜像

```sh
x docker ecpull alpine
```

运行 typeinc，测试你的打字速度和准确率

```sh
xd alp typeinc
```

查询 bing.com 的 ASN 和 IP 路由信息

```sh
xd alp asn -n bing.com
```

将 ascii 输出以 YAML 流形式传给容器中的 yq 处理

```sh
x ascii --yml | xd alp yq
```

## 使用

```sh
x docker [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `docker` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x docker lz](/mod/docker/lz.md) | 通过 lazydocker 图形界面管理 Docker 容器、镜像、网络等资源 |
| [x docker fz](/mod/docker/fz.md) | 基于 fzf 的交互式 Docker 管理界面，支持容器与镜像的快速选择与操作 |
| [x docker alpine](/mod/docker/alpine.md) | 基于 alpine 镜像的软件沙盒 |
| [x docker ubuntu](/mod/docker/ubuntu.md) | 基于 ubuntu 镜像的软件沙盒 |
| [x docker kali](/mod/docker/kali.md) | 基于 kali 镜像的软件沙盒 |
| [x docker debian](/mod/docker/debian.md) | 基于 debian 镜像的软件沙盒 |
| [x docker fedora](/mod/docker/fedora.md) | 基于 fedora 镜像的软件沙盒 |
| [x docker daemon](/mod/docker/daemon.md) | 管理 Docker 守护进程，可配置代理、镜像源以及重启。 |
| [x docker mirror](/mod/docker/mirror.md) | 配置默认镜像源，并从该镜像源或者指定的镜像源中拉取镜像 |
| [x docker setup](/mod/docker/setup.md) | 向 docker 容器中注入 x-cmd |
| [x docker refit](/mod/docker/refit.md) | 重构指定的 Docker 镜像 |
| [x docker snap](/mod/docker/snap.md) | 运行指定的软件包，如果本地没有该镜像，会自动构建 |
| [x docker snapx](/mod/docker/snapx.md) | 以交互方式进入指定的容器，并执行命令 |
| [x docker image](/mod/docker/image.md) | 管理镜像 |
| [x docker images](/mod/docker/images.md) | 列出镜像 |
| [x docker ecpull](/mod/docker/ecpull.md) | 通过 Amazon ECR 拉取 Docker 基础镜像 |
| [x docker container](/mod/docker/container.md) | 管理容器 |
| [x docker ps](/mod/docker/ps.md) | 列出容器 |
| [x docker run](/mod/docker/run.md) | 从镜像创建并运行一个新容器 |
| [x docker exec](/mod/docker/exec.md) | 在运行中的容器中执行命令 |
| [x docker network](/mod/docker/network.md) | 管理网络 |
| [x docker info](/mod/docker/info.md) | 显示系统范围的信息 |
| [x docker init](/mod/docker/init.md) | 使用交互模式初始化 docker 模块配置 |
| [x docker cfg](/mod/docker/cfg.md) | 管理与 docker 模块相关的配置文件和偏好设置 |
| [x docker cur](/mod/docker/cur.md) | 管理 docker 模块的当前会话默认值 |
