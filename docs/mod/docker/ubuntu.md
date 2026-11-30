---
url: /mod/docker/ubuntu.md
---
# x docker ubuntu

基于 ubuntu 镜像的软件沙盒


::: tip
该功能处于实验测试阶段，可能不稳定，未来版本中可能会发生重大变更。
:::


## 例子

运行 typeinc，测试你的打字速度和准确率

```sh
xd ubu typeinc
```

使用 Google 官方的 gemini-cli 工具，体验 Gemini 模型的命令行交互

```sh
xd ubu --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

查询 bing.com 的 ASN 和 IP 路由信息

```sh
xd ubu asn -n bing.com
```

分析多个域名的注册状态和可用性

```sh
xd ubu tldx x-cmd.com github.com xcmd-test.com
```

运行 firework，在终端中欣赏美丽的烟花（在容器中使用 cargo 从 firework-rs 项目获取源码并编译）

```sh
xd ubu cargo/firework-rs:firework
```

将 ASCII 字符信息以 YAML 格式传入 yq 进行处理

```sh
x ascii --yml | xd ubu yq
```

## 使用

```sh
x docker ubuntu|ubu [SUB_COMMAND] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件的可用命令 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x docker ubuntu image](#x-docker-ubuntu-image) | 管理由 "x docker ubuntu" 创建的镜像（以 xub- 为前缀的镜像） |
| [x docker ubuntu ps](#x-docker-ubuntu-ps) | 查看由 "x docker ubuntu" 创建的容器（以 xub- 为前缀的容器） |
| [x docker ubuntu fz](#x-docker-ubuntu-fz) | 基于 fzf 的交互式 Docker 管理界面，支持容器与镜像的快速选择与操作 |
| [x docker ubuntu snap](#x-docker-ubuntu-snap) | 运行指定的软件包，如果本地没有该镜像，会自动构建 |


### x docker ubuntu image

管理由 "x docker ubuntu" 创建的镜像（以 xub- 为前缀的镜像）


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x docker ubuntu image ls](#x-docker-ubuntu-image-ls) | 列出镜像 |
| [x docker ubuntu image exist](#x-docker-ubuntu-image-exist) | 判断指定的镜像是否存在 |
| [x docker ubuntu image id](#x-docker-ubuntu-image-id) | 获取指定镜像的镜像 ID |
| [x docker ubuntu image lsid](#x-docker-ubuntu-image-lsid) | 列出本地所有镜像的镜像 ID |


### x docker ubuntu image ls

列出镜像


- **使用**:

```sh
x docker ubuntu|ubu image|img ls
```

### x docker ubuntu image exist

判断指定的镜像是否存在


- **例子**:

判断是否存在名为 alpine 且标签为 latest 的镜像

```sh
x docker image exist alpine:latest
```

- **使用**:

```sh
x docker ubuntu|ubu image|img exist <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像名称（如 alpine:latest）。若未指定标签，默认为 latest。 |


### x docker ubuntu image id

获取指定镜像的镜像 ID


- **例子**:

获取镜像 alpine:latest 的 ID

```sh
x docker image id alpine:latest
```

- **使用**:

```sh
x docker ubuntu|ubu image|img id <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像名称（如 alpine:latest）。若未指定标签，默认为 latest。 |


### x docker ubuntu image lsid

列出本地所有镜像的镜像 ID


- **使用**:

```sh
x docker ubuntu|ubu image|img lsid
```

### x docker ubuntu ps

查看由 "x docker ubuntu" 创建的容器（以 xub- 为前缀的容器）


- **使用**:

```sh
x docker ubuntu|ubu ps
```

### x docker ubuntu fz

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
| [x docker ubuntu fz img](#x-docker-ubuntu-fz-img) | 交互式浏览和选择本地 Docker 镜像，可用于后续操作如运行或删除 |
| [x docker ubuntu fz ps](#x-docker-ubuntu-fz-ps) | 交互式列出正在运行的容器，可执行常见操作如进入、停止、查看详情等 |


### x docker ubuntu fz img

交互式浏览和选择本地 Docker 镜像，可用于后续操作如运行或删除


- **使用**:

```sh
x docker ubuntu|ubu fz img
```

### x docker ubuntu fz ps

交互式列出正在运行的容器，可执行常见操作如进入、停止、查看详情等


- **使用**:

```sh
x docker ubuntu|ubu fz ps
```

### x docker ubuntu snap

运行指定的软件包，如果本地没有该镜像，会自动构建


- **使用**:

```sh
x docker ubuntu|ubu snap <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 软件的可用命令 |
