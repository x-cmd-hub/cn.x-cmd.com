---
url: /mod/whisper/dictate.md
---
# x whisper dictate

音频识别成文字

## 使用

```sh
x whisper dictate [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;file dir&gt; |  | 需要识别的音频文件路径 |
| `-m`, `--model` &lt;name&gt; |  | 显式指定模型进行识别 |
| `-o`, `-of`, `--output-file` &lt;name&gt; |  | 将结果输出到文件中 |
| `-t`, `--threads` &lt;N&gt; |  | 计算期间要使用的线程数 |
| `-p`, `--processors` &lt;N&gt; |  | 计算期间要使用的处理器数 |
| `-ot`, `--offset-t` &lt;N&gt; |  | 时间偏移（毫秒） |
| `-on`, `--offset-n` &lt;N&gt; |  | 段索引偏移 |
| `-d`, `--duration` &lt;N&gt; |  | 要处理的音频持续时间（毫秒） |
| `-mc`, `--max-context` &lt;N&gt; |  | 要存储的文本上下文 tokens 的最大数量 |
| `-ml`, `--max-len` &lt;N&gt; |  | 字符段的最大长度 |
| `-bo`, `--best-of` &lt;N&gt; |  | 要保留的最佳候选人数 |
| `-bs`, `--beam-size` &lt;N&gt; |  | 用于光束搜索的光束尺寸 |
| `-wt`, `--word-thold` &lt;N&gt; |  | 单词时间戳概率阈值 |
| `-et`, `--entropy-thold` &lt;N&gt; |  | 用于解码器失败的熵阈值 |
| `-lpt`, `--logprob-thold` &lt;N&gt; |  | 用于解码器失败的对数概率阈值 |
| `-l`, `--language` &lt;LANG&gt; |  | 口语语言 |
| `--prompt` &lt;PROMPT&gt; |  | 初始提示 |
| `-oved`, `--ov-e-device` &lt;DNAME&gt; |  | 用于编码推理的 OpenVINO 设备 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--csv` | 在 CSV 文件中输出结果 |
| `--json` | 在 JSON 文件中输出结果 |
| `--txt` | 在文本文件中输出结果 |
| `--srt` | 在 srt(字幕) 文件中输出结果 |
| `--karaok` | 输出用于生成卡拉OK视频的脚本 |
| `-fp`, `--font-path` | 卡拉 OK 视频的等宽字体路径 |
| `-ovtt`, `--output-vtt` | 在 vtt 文件中输出结果 |
| `-sow`, `--split-on-word` | 拆分为单词而不是 token |
| `-debug`, `--debug-mode` | 启用调试模式 |
| `-tr`, `--translate` | 从源语言翻译为英语 |
| `-di`, `--diarize` | 立体声音频分谱 |
| `-tdrz`, `--tinydiarize` | 启用 tinydiarize（需要 tdrz 模型） |
| `-nf`, `--no-fallback` | 在解码时不使用温度回退 |
| `-ojf`, `--output-json-full` | 在 JSON 文件中包含更多信息 |
| `-ps`, `--print-special` | 打印特殊 tokens |
| `-pc`, `--print-colors` | 打印颜色 |
| `-pp`, `--print-progress` | 打印进度 |
| `-nt`, `--no-timestamps` | 不打印时间戳 |
| `-dl`, `--detect-language` | 在自动检测语言后退出 |
| `-ls`, `--log-score` | 记录 tokens 的最佳解码器分数 |
| `-ng`, `--no-gpu` | 禁用 GPU |
