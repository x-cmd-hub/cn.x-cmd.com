---
url: /mod/weixin.md
---
# x weixin

使用 x weixin 向微信 clawbot 机器人发送消息。首次使用需要扫码登录。


::: tip
- 交互环境中可使用 `x weixin login` 进行扫码登录，凭证将保存到本地
- 亦可运行命令 `x weixin --cfg bot_token=<bot_token>` 直接设置机器人 token
:::


## 例子

扫码登录微信

```sh
x weixin login
```

启动消息监听

```sh
x weixin listen poll
```

发送文本消息到微信机器人

```sh
x weixin send --text "Hello from WeChat bot"
```

发送图片到微信机器人

```sh
x weixin send --image /path/to/image.jpg
```

发送文件到微信机器人

```sh
x weixin send --file /path/to/file.pdf
```

启动交互式指令模式，将收到的消息作为命令执行并返回结果

```sh
x weixin react --runner repl
```

解析最近 10 条消息记录（含媒体下载解密）

```sh
x weixin parse 1:10
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x weixin bot](/mod/weixin/bot.md) | 微信机器人功能 |
| [x weixin send](/mod/weixin/send.md) | 发送消息到微信机器人 ('x weixin bot send' 的短名) |
| [x weixin login](/mod/weixin/login.md) | 扫码登录微信 |
| [x weixin listen](/mod/weixin/listen.md) | 长轮询监听微信消息 |
| [x weixin parse](/mod/weixin/parse.md) | 解析微信消息数据，自动下载并解密媒体文件 |
| [x weixin react](/mod/weixin/react.md) | 监听微信消息，根据指定模式自动回复消息 |
| [x weixin --cur](/mod/weixin/--cur.md) | 当前会话默认值管理 |
| [x weixin --cfg](/mod/weixin/--cfg.md) | 微信配置管理 |
