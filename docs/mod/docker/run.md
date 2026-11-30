---
url: /mod/docker/run.md
---
# x docker run

从镜像创建并运行一个新容器

## 使用

```sh
x docker run [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--dind` | 往容器内挂载 /var/run/docker.sock, 从而容器可控制 docker daemon |
| `--pwd` | 当前目录挂载到容器内的 /p 目录 |
| `--home` | 当前用户的 home 目录挂载到容器内的 /h 目录 |
| `-x` | 在容器里面安装 x-cmd |
