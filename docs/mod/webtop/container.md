---
url: /mod/webtop/container.md
---
# x webtop container

管理 webtop 容器

## 例子

从 webtop 镜像中创建一个 ubuntu-kde 桌面系统容器

```sh
x webtop container run ubuntu-kde
```

列出所有 webtop 容器

```sh
x webtop container ps
```

登录 x-webtop-40000 容器并打开 bash 会话

```sh
x webtop container bash x-webtop-40000
```

停止 x-webtop-40000 容器

```sh
x webtop container stop x-webtop-40000
```

强制删除所有 webtop 容器

```sh
x webtop container rmfa
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x webtop container rmfa](#x-webtop-container-rmfa) | 强制删除所有 webtop 容器 |
| [x webtop container run](#x-webtop-container-run) | 从 webtop 镜像创建并运行新容器 |
| [x webtop container ps](#x-webtop-container-ps) | 列出所有 webtop 容器 |
| [x webtop container stop](#x-webtop-container-stop) | 停止 webtop 容器 |
| [x webtop container restart](#x-webtop-container-restart) | 重启 webtop 容器 |
| [x webtop container start](#x-webtop-container-start) | 启动已停止的 webtop 容器 |
| [x webtop container rm](#x-webtop-container-rm) | 删除 webtop 容器 |
| [x webtop container pause](#x-webtop-container-pause) | 暂停 webtop 容器内的所有进程 |
| [x webtop container unpause](#x-webtop-container-unpause) | 取消暂停 webtop 容器内的进程 |
| [x webtop container bash](#x-webtop-container-bash) | 登录 webtop 容器并打开 bash 会话 |
| [x webtop container all](#x-webtop-container-all) | 一键处理所有 webtop 容器 |


### x webtop container rmfa

强制删除所有 webtop 容器


- **使用**:

```sh
x webtop container|c rmfa
```

### x webtop container run

从 webtop 镜像创建并运行新容器


- **例子**:

从 webtop 镜像中创建一个 ubuntu-kde 桌面系统容器

```sh
x webtop container run ubuntu-kde
```

创建一个 ubuntu-kde 容器并设定 007 为容器的后缀名

```sh
x webtop container run --name 007 ubuntu-kde
```

创建一个 ubuntu-kde 容器并设定使用 40001 端口

```sh
x webtop container run -p 40001 ubuntu-kde
```

- **使用**:

```sh
x webtop container|c run <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | webtop 镜像 |


### x webtop container ps

列出所有 webtop 容器


- **使用**:

```sh
x webtop container|c ps [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--csv` | 以 CSV 格式输出 |


### x webtop container stop

停止 webtop 容器


- **例子**:

停止容器名为 x-webtop-40000 的容器

```sh
x webtop container stop x-webtop-40000
```

停止容器后缀名为 40000 的容器

```sh
x webtop container stop 40000
```

停止容器 ID 为 1c574bbf68f1 的容器

```sh
x webtop container stop --id 1c574bbf68f1
```

停止所有 webtop 容器

```sh
x webtop container stop --all
```

- **使用**:

```sh
x webtop container|c stop [SUB_COMMAND] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器 |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x webtop container stop --all](#x-webtop-container-stop-all) | 停止所有 webtop 容器 |


### x webtop container stop --all

停止所有 webtop 容器


- **使用**:

```sh
x webtop container|c stop --all|-a
```

### x webtop container restart

重启 webtop 容器


- **例子**:

重启容器名为 x-webtop-40000 的容器

```sh
x webtop container restart x-webtop-40000
```

重启容器后缀名为 40000 的容器

```sh
x webtop container restart 40000
```

重启容器 ID 为 1c574bbf68f1 的容器

```sh
x webtop container restart --id 1c574bbf68f1
```

- **使用**:

```sh
x webtop container|c restart <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器 |


### x webtop container start

启动已停止的 webtop 容器


- **例子**:

启动容器名为 x-webtop-40000 的容器

```sh
x webtop container start x-webtop-40000
```

启动容器后缀名为 40000 的容器

```sh
x webtop container start 40000
```

启动容器 ID 为 1c574bbf68f1 的容器

```sh
x webtop container start --id 1c574bbf68f1
```

- **使用**:

```sh
x webtop container|c start <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器 |


### x webtop container rm

删除 webtop 容器


- **例子**:

删除容器名为 x-webtop-40000 的容器

```sh
x webtop container rm x-webtop-40000
```

删除容器后缀名为 40000 的容器

```sh
x webtop container rm 40000
```

删除容器 ID 为 1c574bbf68f1 的容器

```sh
x webtop container rm --id 1c574bbf68f1
```

- **使用**:

```sh
x webtop container|c rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器 |


### x webtop container pause

暂停 webtop 容器内的所有进程


- **例子**:

暂停 x-webtop-40000 容器内的所有进程

```sh
x webtop container pause x-webtop-40000
```

暂停容器 ID 为 1c574bbf68f1 容器内的进程

```sh
x webtop container pause --id 1c574bbf68f1
```

暂停所有 webtop 容器内的进程

```sh
x webtop container pause --all
```

- **使用**:

```sh
x webtop container|c pause [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | 容器 |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x webtop container pause --all](#x-webtop-container-pause-all) | 所有 webtop 容器 |


### x webtop container pause --all

所有 webtop 容器


- **使用**:

```sh
x webtop container|c pause --all|-a
```

### x webtop container unpause

取消暂停 webtop 容器内的进程


- **例子**:

取消暂停 x-webtop-40000 容器内的所有进程

```sh
x webtop container unpause x-webtop-40000
```

取消暂停容器 ID 为 1c574bbf68f1 容器内的进程

```sh
x webtop container unpause --id 1c574bbf68f1
```

取消暂停所有 webtop 容器内的进程

```sh
x webtop container unpause --all
```

- **使用**:

```sh
x webtop container|c unpause [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | 容器 |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x webtop container unpause --all](#x-webtop-container-unpause-all) | 所有 webtop 容器 |


### x webtop container unpause --all

所有 webtop 容器


- **使用**:

```sh
x webtop container|c unpause --all|-a
```

### x webtop container bash

登录 webtop 容器并打开 bash 会话


- **例子**:

登录 x-webtop-40000 容器并打开 bash 会话

```sh
x webtop container bash x-webtop-40000
```

- **使用**:

```sh
x webtop container|c bash <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器 |


### x webtop container all

一键处理所有 webtop 容器


- **例子**:

停止所有 webtop 容器

```sh
x webtop container all stop
```

重启所有 webtop 容器

```sh
x webtop container all restart
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x webtop container all pause](#x-webtop-container-all-pause) | 暂停所有 webtop 容器内的进程 |
| [x webtop container all unpause](#x-webtop-container-all-unpause) | 取消暂停所有 webtop 容器内的进程 |
| [x webtop container all start](#x-webtop-container-all-start) | 启动所有 webtop 容器 |
| [x webtop container all restart](#x-webtop-container-all-restart) | 重启所有 webtop 容器 |
| [x webtop container all stop](#x-webtop-container-all-stop) | 停止所有 webtop 容器 |


### x webtop container all pause

暂停所有 webtop 容器内的进程


- **使用**:

```sh
x webtop container|c all pause
```

### x webtop container all unpause

取消暂停所有 webtop 容器内的进程


- **使用**:

```sh
x webtop container|c all unpause
```

### x webtop container all start

启动所有 webtop 容器


- **使用**:

```sh
x webtop container|c all start
```

### x webtop container all restart

重启所有 webtop 容器


- **使用**:

```sh
x webtop container|c all restart
```

### x webtop container all stop

停止所有 webtop 容器


- **使用**:

```sh
x webtop container|c all stop
```