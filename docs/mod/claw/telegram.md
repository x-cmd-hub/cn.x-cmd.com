---
url: /mod/claw/telegram.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> telegram

Telegram 消息查询工具

## 例子

场景: 向 chatid 为 mychatid 的 Telegram 对话发送文本消息

```sh
x claw telegram send --chatid mychatid --text 'hello'
```

场景: 批量回顾 chatid 为 mychatid 的第 100 到 200 行消息

```sh
x claw telegram get-msg mychatid 100:200
```

场景: 处理完前 100 条后，更新该 chatid 的已读位置避免重复

```sh
x claw telegram update-offset mychatid 100
```

场景: 获取指定 chatid 的未读数量，用于决定是否启动 Agent

```sh
x claw telegram unread-count mychatid
```

场景: 条件读取——检测到有未读时才获取内容（has-unread 靠 exit code 0/1 判断）

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x claw telegram get-msg](#x-claw-telegram-get-msg) | 按行号范围获取消息 |
| [x claw telegram unread-count](#x-claw-telegram-unread-count) | 显示未读消息数量（stdout 输出数字） |
| [x claw telegram recent-msg](#x-claw-telegram-recent-msg) | 显示最新所有未读的消息 |
| [x claw telegram has-unread](#x-claw-telegram-has-unread) | 检查是否有未读消息。返回退出码 0 表示有未读，1 表示无未读。不输出任何内容到 stdout，需在脚本中用 if 或 &&/&#124;&#124; 消费 exit code。 |
| [x claw telegram send](#x-claw-telegram-send) | 发送文本/图片/文件/视频消息 |
| [x claw telegram update-offset](#x-claw-telegram-update-offset) | 更新已读位置到指定行号，标记该行及之前的消息为已读 |


### x claw telegram get-msg

按行号范围获取消息


- **使用**:

```sh
x claw telegram get-msg <#1> <#2> <#3>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Telegram chatid |
| `#2` | 行号范围（如 100:200）或起始行号 |
| `#3` | 结束行号（可选，与起始行号一起使用） |


### x claw telegram unread-count

显示未读消息数量（stdout 输出数字）


- **使用**:

```sh
x claw telegram unread-count <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Telegram chatid |


### x claw telegram recent-msg

显示最新所有未读的消息


- **使用**:

```sh
x claw telegram recent-msg <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Telegram chatid |


### x claw telegram has-unread

检查是否有未读消息。返回退出码 0 表示有未读，1 表示无未读。不输出任何内容到 stdout，需在脚本中用 if 或 &&/&#124;&#124; 消费 exit code。


- **例子**:

场景: 轮询检测到有未读时才读取，避免空跑

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

- **使用**:

```sh
x claw telegram has-unread <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Telegram chatid |


### x claw telegram send

发送文本/图片/文件/视频消息


- **例子**:

发送文本消息到指定会话

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

发送图片消息到指定会话

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

发送文件到指定会话

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

发送视频消息到指定会话

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x claw telegram send --text](#x-claw-telegram-send-text) | 发送文本消息到指定会话 |
| [x claw telegram send --image](#x-claw-telegram-send-image) | 发送图片消息到指定会话 |
| [x claw telegram send --file](#x-claw-telegram-send-file) | 发送文件到指定会话 |
| [x claw telegram send --video](#x-claw-telegram-send-video) | 发送视频消息到指定会话 |


### x claw telegram send --text

发送文本消息到指定会话


- **例子**:

发送文本消息到指定会话

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

- **使用**:

```sh
x claw telegram send --text [OPTIONS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文本消息内容 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram chatid |


### x claw telegram send --image

发送图片消息到指定会话


- **例子**:

发送图片消息到指定会话

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

- **使用**:

```sh
x claw telegram send --image [OPTIONS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 图片文件路径 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram chatid |


### x claw telegram send --file

发送文件到指定会话


- **例子**:

发送文件到指定会话

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

- **使用**:

```sh
x claw telegram send --file [OPTIONS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文件路径 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram chatid |


### x claw telegram send --video

发送视频消息到指定会话


- **例子**:

发送视频消息到指定会话

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **使用**:

```sh
x claw telegram send --video [OPTIONS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 视频文件路径 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram chatid |


### x claw telegram update-offset

更新已读位置到指定行号，标记该行及之前的消息为已读


- **例子**:

场景: 标记该 chatid 前 100 条为已读，下次从 101 开始

```sh
x claw telegram update-offset mychatid 100
```

- **使用**:

```sh
x claw telegram update-offset <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Telegram chatid |
| `#2` | 要更新到的行号 |
