---
url: /mod/telegram/send.md
---
# x telegram send

使用 Telegram 群机器人发送消息（等同于 x telegram bot send）

## 例子

发送文本消息到 Telegram 群

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

发送文本消息到 Telegram 频道

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

发送文本消息并保存到数据文件

```sh
x telegram send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

发送 a.png 图片到 Telegram 群

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x telegram send --text](#x-telegram-send-text) | 发送文本消息 |
| [x telegram send --raw](#x-telegram-send-raw) | 发送原始的 JSON 数据 |
| [x telegram send --contact](#x-telegram-send-contact) | 发送电话联系人 |
| [x telegram send --dice](#x-telegram-send-dice) | 发送一个显示随机值的动态表情 |
| [x telegram send --location](#x-telegram-send-location) | 发送地图位置 |
| [x telegram send --venue](#x-telegram-send-venue) | 发送带有地点描述的地图位置 |
| [x telegram send --poll](#x-telegram-send-poll) | 发送投票消息 |
| [x telegram send --stop_poll](#x-telegram-send-stop-poll) | 停止已发起的投票 |
| [x telegram send --image](#x-telegram-send-image) | 发送图片消息 |
| [x telegram send --file](#x-telegram-send-file) | 发送常规文件 |
| [x telegram send --video_note](#x-telegram-send-video-note) | 发送视频笔记消息 |
| [x telegram send --video](#x-telegram-send-video) | 发送视频消息 |
| [x telegram send --audio](#x-telegram-send-audio) | 发送音频消息 |
| [x telegram send --voice](#x-telegram-send-voice) | 发送语音消息 |
| [x telegram send --animation](#x-telegram-send-animation) | 发送动画消息（无声音的 GIF 或 H.264/MPEG-4 AVC 视频） |


### x telegram send --text

发送文本消息


- **例子**:

发送文本消息到 Telegram 群

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

发送文本消息到 Telegram 群

```sh
x telegram send --text --chatid "-967810017" "x-cmd v1.0 released successfully"
```

发送文本消息到 Telegram 频道

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

发送文本消息并保存到数据文件

```sh
x telegram send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

- **使用**:

```sh
x telegram send --text [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文本消息内容 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--pipe`, `-p` | 指定获取 pipe 进来的内容 |
| `--token` | 指定群机器人发送消息所用的 token |
| `--fp` | 将发送的消息内容记录到数据文件 |


### x telegram send --raw

发送原始的 JSON 数据


- **例子**:

发送文本消息到 Telegram 群

```sh
x telegram send raw - <<A
  {
      "chat_id": "-790401234",
      "text": "hello"
  }
  A
```

- **使用**:

```sh
x telegram send --raw [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发送的原始 JSON 消息内容，可以使用 "-" 从标准输入读取 JSON 数据 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--msg_type` | 消息类型 |
| `--token` | 指定群机器人发送消息所用的 token |


### x telegram send --contact

发送电话联系人


- **例子**:

发送电话联系人到 Telegram 群

```sh
x telegram send --contact --chatid "-967810017" --phone_number "123456789" --first_name "x-cmd"
```

- **使用**:

```sh
x telegram send --contact [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--phone_number` | 联系人的电话号码 |
| `--first_name` | 联系人的姓氏 |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--token` | 指定群机器人发送消息所用的 token |
| `--fp` | 将发送的消息内容记录到数据文件 |


### x telegram send --dice

发送一个显示随机值的动态表情


- **例子**:

发送一个显示随机值的动态表情

```sh
x telegram send --dice --chatid "-967810017"
```

- **使用**:

```sh
x telegram send --dice [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--token` | 指定群机器人发送消息所用的 token |


### x telegram send --location

发送地图位置


- **例子**:

发送纬度坐标为 52，经度坐标为 53 的地图位置信息到 Telegram 群

```sh
x telegram send --location --chatid "-967810017" --latitude "52" --longitude "53"
```

- **使用**:

```sh
x telegram send --location [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--latitude` | 该位置所处的纬度 |
| `--longitude` | 该位置所处的经度 |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--token` | 指定群机器人发送消息所用的 token |
| `--fp` | 将发送的消息内容记录到数据文件 |


### x telegram send --venue

发送带有地点描述的地图位置


- **例子**:

发送带有场所描述信息的位置到 Telegram 群

```sh
x telegram send --venue --chatid "-967810017" --title "Starbucks" --address "123 Main Street" --latitude "52" --longitude "53"
```

- **使用**:

```sh
x telegram send --venue [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--title` | 该位置的名称 |
| `--address` | 该位置的详细地址 |
| `--latitude` | 该位置所处的纬度 |
| `--longitude` | 该位置所处的经度 |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--token` | 指定群机器人发送消息所用的 token |


### x telegram send --poll

发送投票消息


- **例子**:

发送投票消息到 Telegram 群

```sh
x telegram send --poll --chatid "-967810017" --question "A Test" --options test1,test2
```

- **使用**:

```sh
x telegram send --poll [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--question` | 投票的问题（1-300字） |
| `--options` | 一个包含 2 到 10 个答案选项的列表 |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--token` | 指定群机器人发送消息所用的 token |
| `--fp` | 将发送的消息内容记录到数据文件 |


### x telegram send --stop_poll

停止已发起的投票


- **使用**:

```sh
x telegram send --stop_poll [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--message_id` | 带有投票消息的 ID |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--token` | 指定群机器人发送消息所用的 token |


### x telegram send --image

发送图片消息


- **例子**:

发送 a.png 图片到 Telegram 群

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

- **使用**:

```sh
x telegram send --image [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--file_path` | 文件路径 |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--token` | 指定群机器人发送消息所用的 token |
| `--fp` | 保存文件副本，并记录路径到数据文件 |


### x telegram send --file

发送常规文件


- **例子**:

发送 a.txt 文件到 Telegram 群

```sh
x telegram send --file --chatid "-967810017" --file_path ./a.txt
```

发送文件并保存到数据文件

```sh
x telegram send --file --chatid "-967810017" --fp --file_path ./a.txt
```

- **使用**:

```sh
x telegram send --file [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--file_path` | 文件路径 |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--token` | 指定群机器人发送消息所用的 token |
| `--fp` | 保存文件副本，并记录路径到数据文件 |


### x telegram send --video_note

发送视频笔记消息


- **例子**:

发送 a.mp4 视频笔记到 Telegram group

```sh
x telegram send --video_note --chatid "-967810017" --file_path ./a.mp4
```

发送视频笔记并保存到数据文件

```sh
x telegram send --video_note --chatid "-967810017" --fp --file_path ./a.mp4
```

- **使用**:

```sh
x telegram send --video_note [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--file_path` | 文件路径 |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--token` | 指定群机器人发送消息所用的 token |
| `--fp` | 保存文件副本，并记录路径到数据文件 |


### x telegram send --video

发送视频消息


- **例子**:

发送 a.mp4 视频到 Telegram 群

```sh
x telegram send --video --chatid "-967810017" --file_path ./a.mp4
```

发送视频并保存到数据文件

```sh
x telegram send --video --chatid "-967810017" --fp --file_path ./a.mp4
```

- **使用**:

```sh
x telegram send --video [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--file_path` | 文件路径 |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--token` | 指定群机器人发送消息所用的 token |
| `--fp` | 保存文件副本，并记录路径到数据文件 |


### x telegram send --audio

发送音频消息


- **例子**:

发送 a.mp4 音频到 Telegram 群

```sh
x telegram send --audio --chatid "-967810017" --file_path ./a.mp4
```

发送音频并保存到数据文件

```sh
x telegram send --audio --chatid "-967810017" --fp --file_path ./a.mp4
```

- **使用**:

```sh
x telegram send --audio [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--file_path` | 文件路径 |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--token` | 指定群机器人发送消息所用的 token |
| `--fp` | 保存文件副本，并记录路径到数据文件 |


### x telegram send --voice

发送语音消息


- **例子**:

发送 a.mp4 语音到 Telegram 群

```sh
x telegram send voice --chatid "-967810017" --file_path ./a.mp4
```

发送语音并保存到数据文件

```sh
x telegram send --voice --chatid "-967810017" --fp --file_path ./a.mp4
```

- **使用**:

```sh
x telegram send --voice [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--file_path` | 文件路径 |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--token` | 指定群机器人发送消息所用的 token |
| `--fp` | 保存文件副本，并记录路径到数据文件 |


### x telegram send --animation

发送动画消息（无声音的 GIF 或 H.264/MPEG-4 AVC 视频）


- **例子**:

发送 a.gif 动画文件到 Telegram 群

```sh
x telegram send --animation --chatid "-967810017" --file_path ./a.gif
```

发送动画并保存到数据文件

```sh
x telegram send --animation --chatid "-967810017" --fp --file_path ./a.gif
```

- **使用**:

```sh
x telegram send --animation [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--file_path` | 文件路径 |
| `--chatid` | 群 ID 或频道用户名（格式为 @频道用户名） |
| `--token` | 指定群机器人发送消息所用的 token |
| `--fp` | 保存文件副本，并记录路径到数据文件 |
