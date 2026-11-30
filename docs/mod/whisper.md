---
url: /mod/whisper.md
---
# x whisper

使用 whisper.cpp 进行本地 AI 语音识别. 关于 whisper.cpp，请访问 https://github.com/ggerganov/whisper.cpp


::: tip
- 第一次使用的用户会自动下载 whisper.cpp
:::


## 例子

交互式选择模型，并将音频文件识别成文字

```sh
x whisper <audio file>
```

使用 medium 模型进行音频识别

```sh
x whisper -m medium -f <audio file>
```

将结果保存到 test.srt 字幕文件

```sh
x whisper dictate --srt -o test <audio file>
```

将 srt 字幕嵌入到视频中

```sh
x whisper merge <srt file> <video file>
```

启动 WhisperLiveKit 服务器（默认 base 模型）

```sh
x whisper livekit
```

使用 medium 模型自动拉取，开启说话人识别，识别中文

```sh
x whisper livekit run --model medium --diarization --language zh
```

转录音频文件（无需启动服务器）

```sh
x whisper livekit transcribe meeting.wav
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x whisper dictate](/mod/whisper/dictate.md) | 音频识别成文字 |
| [x whisper model](/mod/whisper/model.md) | 管理本地模型 |
| [x whisper merge](/mod/whisper/merge.md) | 将字幕嵌入到视频中 |
| [x whisper livekit](/mod/whisper/livekit.md) | 使用 WhisperLiveKit 进行实时语音转写 |
