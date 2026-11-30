---
url: /mod/weixin/bot.md
---
# x weixin bot

微信机器人功能

## 例子

发送文本消息给微信机器人

```sh
x weixin bot send --text "Hello from WeChat bot"
```

发送图片给微信机器人

```sh
x weixin bot send --image /path/to/image.jpg
```

发送文件给微信机器人

```sh
x weixin bot send --file /path/to/file.pdf
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x weixin bot send](#x-weixin-bot-send) | 发送消息到微信机器人 |
| [x weixin bot service](#x-weixin-bot-service) | 管理消息监听服务 |
| [x weixin bot data](#x-weixin-bot-data) | 获取微信机器人聊天数据 |


### x weixin bot send

发送消息到微信机器人


- **例子**:

发送文本消息给微信机器人

```sh
x weixin send --text "Hello from WeChat bot"
```

发送图片给微信机器人

```sh
x weixin send --image /path/to/image.jpg
```

发送文件给微信机器人

```sh
x weixin send --file /path/to/file.pdf
```

- **使用**:

```sh
x weixin bot send
```

### x weixin bot service

管理消息监听服务


- **例子**:

示例: 启动消息监听服务

```sh
x weixin service start
```

示例: 停止消息监听服务

```sh
x weixin service stop
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x weixin bot service start](#x-weixin-bot-service-start) | 启动消息监听服务 |
| [x weixin bot service stop](#x-weixin-bot-service-stop) | 停止消息监听服务 |
| [x weixin bot service restart](#x-weixin-bot-service-restart) | 重启消息监听服务 |
| [x weixin bot service status](#x-weixin-bot-service-status) | 查看消息监听服务 |
| [x weixin bot service log](#x-weixin-bot-service-log) | 查看消息监听服务日志 |


### x weixin bot service start

启动消息监听服务


- **使用**:

```sh
x weixin bot service start
```

### x weixin bot service stop

停止消息监听服务


- **使用**:

```sh
x weixin bot service stop
```

### x weixin bot service restart

重启消息监听服务


- **使用**:

```sh
x weixin bot service restart
```

### x weixin bot service status

查看消息监听服务


- **使用**:

```sh
x weixin bot service status
```

### x weixin bot service log

查看消息监听服务日志


- **使用**:

```sh
x weixin bot service log
```

### x weixin bot data

获取微信机器人聊天数据


- **例子**:

查看数据文件路径

```sh
x weixin bot data which
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x weixin bot data which](#x-weixin-bot-data-which) | 查看数据文件路径 |


### x weixin bot data which

查看数据文件路径


- **使用**:

```sh
x weixin bot data which
```