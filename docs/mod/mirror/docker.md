---
url: /mod/mirror/docker.md
---
# x mirror docker

设置 docker 的镜像源

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mirror docker pull](#x-mirror-docker-pull) | 提供无需修改 Docker Daemon 即可从镜像源下载镜像的方法 |
| [x mirror docker set](#x-mirror-docker-set) | 设置拉取镜像的默认镜像源 |
| [x mirror docker unset](#x-mirror-docker-unset) | 取消设置镜像源 |
| [x mirror docker get](#x-mirror-docker-get) | 查看当前设置的默认镜像源 |


### x mirror docker pull

提供无需修改 Docker Daemon 即可从镜像源下载镜像的方法



::: info 原理：首先从镜像网站下载镜像，然后修改标签（例如，下载 codeberg.org/x-cmd/alpine:latest，接着修改至 alpine:latest）。
如果需要修改 Docker 代理及镜像源的, 可使用 `x docker daemon proxy` 或者 `x docker daemon mirror`
:::


- **例子**:

从指定的 codeberg.org/x-cmd 拉取镜像 kali-rolling:latest

```sh
x docker mirror pull -m codeberg.org/x-cmd kali-rolling:latest
```

设置 docker 镜像源为 https://docker.m.daocloud.io

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

设置 "docker.m.daocloud.io" 为拉取镜像的默认镜像, 该设置仅影响 `x docker mirror pull` 指令

```sh
x docker mirror set "docker.m.daocloud.io"
```

- **使用**:

```sh
x mirror docker pull [OPTIONS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像路径 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | 镜像源 |


### x mirror docker set

设置拉取镜像的默认镜像源


- **使用**:

```sh
x mirror docker set
```

### x mirror docker unset

取消设置镜像源


- **使用**:

```sh
x mirror docker unset
```

### x mirror docker get

查看当前设置的默认镜像源


- **使用**:

```sh
x mirror docker get
```