---
url: /mod/docker/alpine.md
---
# x docker alpine

基于 alpine 镜像的软件沙盒


::: info 主要目标：
- 快速运行应用: 快速运行 alpine apk 包管理器中的近 3 万个应用，以及 go, rust, node/deno/bun, pip 等生态中的大量应用。首次运行时，会按需构建本地镜像，后续运行将直接使用缓存，提高效率。
- 应用沙盒: 提供一个隔离的运行环境，确保应用运行的安全性，避免对主机系统造成影响。



未来计划:
- 适配 podman 等容器运行时。
- 以合适的方式集成 x-cmd, pixi, adsf, pkgx 等工具，扩展功能。
:::

::: tip
该功能处于实验测试阶段，可能不稳定，未来版本中可能会发生重大变更。
:::


## 例子

运行 typeinc，测试你的打字速度和准确率

```sh
xd alp typeinc
```

使用 Google 官方的 gemini-cli 工具，体验 Gemini 模型的命令行交互

```sh
xd alp --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

查询 bing.com 的 ASN 和 IP 路由信息

```sh
xd alp asn -n bing.com
```

分析多个域名的注册状态和可用性

```sh
xd alp tldx x-cmd.com github.com xcmd-test.com
```

运行 firework，在终端中欣赏美丽的烟花（在容器中使用 cargo 从 firework-rs 项目获取源码并编译）

```sh
xd alp cargo/firework-rs:firework
```

将 ASCII 字符信息以 YAML 格式传入 yq 进行处理

```sh
x ascii --yml | xd alp yq
```

## 使用

```sh
x docker alpine|alp [SUB_COMMAND] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件的可用命令 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x docker alpine image](#x-docker-alpine-image) | 管理由 "x docker alpine" 创建的镜像（以 xal- 为前缀的镜像） |
| [x docker alpine ps](#x-docker-alpine-ps) | 查看由 "x docker alpine" 创建的容器（以 xal- 为前缀的容器） |
| [x docker alpine fz](#x-docker-alpine-fz) | 基于 fzf 的交互式 Docker 管理界面，支持容器与镜像的快速选择与操作 |
| [x docker alpine snap](#x-docker-alpine-snap) | 运行指定的软件包，如果本地没有该镜像，会自动构建 |


### x docker alpine image

管理由 "x docker alpine" 创建的镜像（以 xal- 为前缀的镜像）


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x docker alpine image ls](#x-docker-alpine-image-ls) | 列出镜像 |
| [x docker alpine image exist](#x-docker-alpine-image-exist) | 判断指定的镜像是否存在 |
| [x docker alpine image id](#x-docker-alpine-image-id) | 获取指定镜像的镜像 ID |
| [x docker alpine image lsid](#x-docker-alpine-image-lsid) | 列出本地所有镜像的镜像 ID |


### x docker alpine image ls

列出镜像


- **使用**:

```sh
x docker alpine|alp image|img ls
```

### x docker alpine image exist

判断指定的镜像是否存在


- **例子**:

判断是否存在名为 alpine 且标签为 latest 的镜像

```sh
x docker image exist alpine:latest
```

- **使用**:

```sh
x docker alpine|alp image|img exist <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像名称（如 alpine:latest）。若未指定标签，默认为 latest。 |


### x docker alpine image id

获取指定镜像的镜像 ID


- **例子**:

获取镜像 alpine:latest 的 ID

```sh
x docker image id alpine:latest
```

- **使用**:

```sh
x docker alpine|alp image|img id <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像名称（如 alpine:latest）。若未指定标签，默认为 latest。 |


### x docker alpine image lsid

列出本地所有镜像的镜像 ID


- **使用**:

```sh
x docker alpine|alp image|img lsid
```

### x docker alpine ps

查看由 "x docker alpine" 创建的容器（以 xal- 为前缀的容器）


- **使用**:

```sh
x docker alpine|alp ps
```

### x docker alpine fz

基于 fzf 的交互式 Docker 管理界面，支持容器与镜像的快速选择与操作



::: tip
- ctrl-w：切换预览窗口是否换行
- ctrl-r：切换预览窗口大小或隐藏
- ctrl-s/tab：切换视图（镜像/容器）
- enter：打开操作菜单
:::


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x docker alpine fz img](#x-docker-alpine-fz-img) | 交互式浏览和选择本地 Docker 镜像，可用于后续操作如运行或删除 |
| [x docker alpine fz ps](#x-docker-alpine-fz-ps) | 交互式列出正在运行的容器，可执行常见操作如进入、停止、查看详情等 |


### x docker alpine fz img

交互式浏览和选择本地 Docker 镜像，可用于后续操作如运行或删除


- **使用**:

```sh
x docker alpine|alp fz img
```

### x docker alpine fz ps

交互式列出正在运行的容器，可执行常见操作如进入、停止、查看详情等


- **使用**:

```sh
x docker alpine|alp fz ps
```

### x docker alpine snap

运行指定的软件包，如果本地没有该镜像，会自动构建


- **使用**:

```sh
x docker alpine|alp snap <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件的可用命令 |
