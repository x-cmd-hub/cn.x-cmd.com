---
url: /mod/lsio.md
---
# x lsio

LinuxServer.io 是一个专注于提供高质量 Docker 容器映像的社区项目。它提供的镜像涵盖了多种常见的服务器应用程序和工具，如 nginx,ffmpeg 等。

本模块是为让用户能更好的使用 linuxserver.io 提供的镜像而设计的。

## 例子

列出 linuxserver.io 团队提供的所有 docker 镜像

```sh
x lsio ls
```

获取 linuxserver/code-server 镜像的 README.md

```sh
x lsio readme code-server
```

生成配置 linuxserver/nginx 镜像的 compose 模版文件

```sh
x lsio init nginx
```

根据 linuxserver/ffmpeg 镜像的 README.md 文件内容开启 AI 聊天

```sh
x lsio chat ffmpeg
```

在 linuxserver.io 网站中搜索指定内容

```sh
x lsio : ffmpeg
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x lsio ls](/mod/lsio/ls.md) | 列出 linuxserver.io 提供的所有 docker 镜像 |
| [x lsio readme](/mod/lsio/readme.md) | 获取指定 linuxserver docker 镜像的 README.md |
| [x lsio init](/mod/lsio/init.md) | 生成配置镜像的 compose 模版文件 |
| [x lsio chat](/mod/lsio/chat.md) | 根据镜像的 README.md 文件内容开启 AI 聊天 |
| [x lsio ddgo](/mod/lsio/ddgo.md) | 在 linuxserver.io 网站中搜索指定内容 |
