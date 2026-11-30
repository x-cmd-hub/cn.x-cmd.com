---
url: /mod/openai/audio.md
---
# x openai audio

语音和文字互相转换

## 例子

将文本转为语音

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```

使用 whisper-1 模型识别语音，并翻译成英文

```sh
x openai audio translate --model whisper-1 test.mp3
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x openai audio generate](#x-openai-audio-generate) | 将文本转换为语音 |
| [x openai audio transcribe](#x-openai-audio-transcribe) | 将音频转录为输入语言 |
| [x openai audio translate](#x-openai-audio-translate) | 将音频翻译成英文 |


### x openai audio generate

将文本转换为语音


- **使用**:

```sh
x openai audio generate
```

### x openai audio transcribe

将音频转录为输入语言


- **使用**:

```sh
x openai audio transcribe <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要转录的音频文件路径 |


### x openai audio translate

将音频翻译成英文


- **使用**:

```sh
x openai audio translate <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要翻译的音频文件路径 |
