---
url: /mod/qywx/abot.md
---
# x qywx abot

使用企业微信智能机器人发送消息和管理监听服务

## 例子

使用智能机器人发送文本消息

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

启动智能机器人监听服务

```sh
x qywx abot service start
```

查看指定会话的数据文件路径

```sh
x qywx abot data which <chat_id>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x qywx abot send](#x-qywx-abot-send) | 使用企业微信智能机器人发送消息 |
| [x qywx abot service](#x-qywx-abot-service) | 管理智能机器人监听服务 |
| [x qywx abot data](#x-qywx-abot-data) | 管理智能机器人数据文件 |


### x qywx abot send

使用企业微信智能机器人发送消息


- **例子**:

发送文本消息到指定会话

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

发送图片消息到指定会话

```sh
x qywx abot send --image --chatid <chat_id> /path/to/image.png
```

发送文件到指定会话

```sh
x qywx abot send --file --chatid <chat_id> /path/to/file.pdf
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x qywx abot send --text](#x-qywx-abot-send-text) | 发送文本消息 |
| [x qywx abot send --image](#x-qywx-abot-send-image) | 发送图片消息 |
| [x qywx abot send --file](#x-qywx-abot-send-file) | 发送文件 |


### x qywx abot send --text

发送文本消息


- **使用**:

```sh
x qywx abot send --text [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | 会话 ID |
| `--chat_type` 0&#124;1&#124;2 | 会话类型。1：单聊；2：群聊；0或不填：兼容 |


### x qywx abot send --image

发送图片消息


- **使用**:

```sh
x qywx abot send --image [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | 会话 ID |
| `--chat_type` 0&#124;1&#124;2 | 会话类型。1：单聊；2：群聊；0或不填：兼容 |


### x qywx abot send --file

发送文件


- **使用**:

```sh
x qywx abot send --file [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | 会话 ID |
| `--chat_type` 0&#124;1&#124;2 | 会话类型。1：单聊；2：群聊；0或不填：兼容 |


### x qywx abot service

管理智能机器人监听服务


- **例子**:

启动监听服务

```sh
x qywx abot service start
```

停止监听服务

```sh
x qywx abot service stop
```

查看服务状态

```sh
x qywx abot service status
```

查看服务日志

```sh
x qywx abot service log <chat_id>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x qywx abot service start](#x-qywx-abot-service-start) | 启动智能机器人监听服务 |
| [x qywx abot service stop](#x-qywx-abot-service-stop) | 停止智能机器人监听服务 |
| [x qywx abot service restart](#x-qywx-abot-service-restart) | 重启智能机器人监听服务 |
| [x qywx abot service status](#x-qywx-abot-service-status) | 查看智能机器人监听服务状态 |
| [x qywx abot service log](#x-qywx-abot-service-log) | 查看智能机器人监听服务日志 |


### x qywx abot service start

启动智能机器人监听服务


- **使用**:

```sh
x qywx abot service start
```

### x qywx abot service stop

停止智能机器人监听服务


- **使用**:

```sh
x qywx abot service stop
```

### x qywx abot service restart

重启智能机器人监听服务


- **使用**:

```sh
x qywx abot service restart
```

### x qywx abot service status

查看智能机器人监听服务状态


- **使用**:

```sh
x qywx abot service status
```

### x qywx abot service log

查看智能机器人监听服务日志


- **使用**:

```sh
x qywx abot service log
```

### x qywx abot data

管理智能机器人数据文件


- **例子**:

查看指定会话的数据文件路径

```sh
x qywx abot data which <chat_id>
```

- **使用**:

```sh
x qywx abot data
```