---
url: /mod/abox/start.md
---
# x abox start

启动一个新的 abox 容器


::: tip 如果不指定容器名称，默认使用 "abox-0"。
使用 --pass 或 --key 时必须指定 --port。
:::


## 例子

使用 SSH 公钥启动容器并映射端口

```sh
x abox start --key <ssh-pubkey-file> --port 2222
```

删除默认容器

```sh
x abox rm
```

启动默认容器（无 SSH）

```sh
x abox start
```

使用随机密码启动容器，然后通过 SSH 连接（密码见启动输出）

```sh
x abox start --pass - --port 2222 && ssh -p 2222 ai@localhost
```

使用 SSH 公钥启动名为 mybox 的容器，然后使用对应私钥连接

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2223 -n mybox && ssh -p 2223 -i ~/.ssh/id_rsa ai@localhost
```

启动容器并共享宿主机 Docker（容器内可直接使用 docker 命令）

```sh
x abox start --dind
```

## 使用

```sh
x abox start [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--key` |  | SSH 公钥文件路径（需要 --port） |
| `--pass` |  | SSH 密码（需要 --port，使用 "-" 自动生成随机密码） |
| `--port`, `-p` |  | SSH 端口映射（主机端口） |
| `--name`, `-n` |  | 容器名称 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--dind` | 挂载宿主机的 Docker socket，使容器内可使用宿主机的 Docker（与 x docker run --dind 一致） |
