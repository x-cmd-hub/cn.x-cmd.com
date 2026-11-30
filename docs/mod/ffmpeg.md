---
url: /mod/ffmpeg.md
---
# x ffmpeg

本模块优先使用环境中的 ffmpeg 命令。

若当前环境没有 ffmpeg 命令，将使用 pixi 模块快速安装并以不影响当前环境的方式调用 ffmpeg。

## 例子

将视频从 mp4 格式转换为 avi 格式

```sh
x ffmpeg -i test.mp4 test.avi
```

提取视频的音频并保存为 MP3 格式

```sh
x ffmpeg -i test.mp4 -vn test.mp3
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ffmpeg --](/mod/ffmpeg/--.md) | 直接运行 ffmpeg 命令 |
