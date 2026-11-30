---
url: /mod/whisper/livekit.md
---
# x whisper livekit

使用 WhisperLiveKit 进行实时语音转写

## 例子

启动 WhisperLiveKit 服务器（默认 base 模型）

```sh
x whisper livekit
```

自动拉取模型并启动服务器（默认：base）

```sh
x whisper livekit run
```

使用 medium 模型自动拉取，开启说话人识别，识别中文

```sh
x whisper livekit run --model medium --diarization --language zh
```

转录音频文件（无需启动服务器）

```sh
x whisper livekit transcribe meeting.wav
```

转录音频并生成 srt 字幕文件

```sh
x whisper livekit transcribe --format srt podcast.mp3 -o podcast.srt
```

## 使用

```sh
x whisper livekit|lk [OPTIONS] [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 音频文件（可选） |


## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--with` |  | 额外的依赖项，比如 mlx-whisper,voxtral-mlx,translation |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-m`, `--model` | 使用的 Whisper 模型 |
| `--diarization` | 启用说话人识别 |
| `-l`, `--language` | 语言代码 |
| `--backend` | 使用的后端 |
| `--port` | 服务器端口 |
