---
url: /mod/docker/daemon.md
---
# x docker daemon

管理 Docker 守护进程，可配置代理、镜像源以及重启。


::: info
该命令修改 /etc/docker/daemon.json 文件来配置 docker daemo，因此使用了 sudo 模块来运行命令。
:::


## 例子

设置 docker 镜像源为 "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

查看设置的镜像源

```sh
x docker daemon mirror info
```

设置 daemon 代理为 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

取消设置 daemon 代理

```sh
x docker daemon proxy unset
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x docker daemon mirror](#x-docker-daemon-mirror) | 修改 /etc/docker/daemon.json 文件配置注册表源，需重启生效。 |
| [x docker daemon proxy](#x-docker-daemon-proxy) | 管理 docker daemon 代理配置 |
| [x docker daemon restart](#x-docker-daemon-restart) | 重新启动 docker 和 daemon. 这是一个高风险操作, 处于运行或暂停状态的容器会被停止. |


### x docker daemon mirror

修改 /etc/docker/daemon.json 文件配置注册表源，需重启生效。


- **例子**:

设置 docker 镜像源为 "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

取消设置镜像源

```sh
x docker daemon mirror unset
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x docker daemon mirror set](#x-docker-daemon-mirror-set) | 设置镜像源 |
| [x docker daemon mirror unset](#x-docker-daemon-mirror-unset) | 取消设置镜像源 |
| [x docker daemon mirror info](#x-docker-daemon-mirror-info) | 查看设置的镜像源 |


### x docker daemon mirror set

设置镜像源


- **例子**:

设置 docker 镜像源为 "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

- **使用**:

```sh
x docker daemon|d mirror set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 镜像源地址 |


### x docker daemon mirror unset

取消设置镜像源


- **使用**:

```sh
x docker daemon|d mirror unset
```

### x docker daemon mirror info

查看设置的镜像源


- **使用**:

```sh
x docker daemon|d mirror info
```

### x docker daemon proxy

管理 docker daemon 代理配置


- **例子**:

设置 daemon 代理为 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

取消设置 daemon 代理

```sh
x docker daemon proxy unset
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x docker daemon proxy set](#x-docker-daemon-proxy-set) | 设置 daemon 代理 |
| [x docker daemon proxy unset](#x-docker-daemon-proxy-unset) | 取消 daemon 进程代理 |
| [x docker daemon proxy info](#x-docker-daemon-proxy-info) | 查看 daemon 代理配置 |


### x docker daemon proxy set

设置 daemon 代理


- **例子**:

设置 daemon 代理为 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

- **使用**:

```sh
x docker daemon|d proxy set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 代理地址 |


### x docker daemon proxy unset

取消 daemon 进程代理


- **使用**:

```sh
x docker daemon|d proxy unset
```

### x docker daemon proxy info

查看 daemon 代理配置


- **使用**:

```sh
x docker daemon|d proxy info
```

### x docker daemon restart

重新启动 docker 和 daemon. 这是一个高风险操作, 处于运行或暂停状态的容器会被停止.


- **使用**:

```sh
x docker daemon|d restart
```