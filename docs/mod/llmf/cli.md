---
url: /mod/llmf/cli.md
---
# x llmf cli

命令行交互模式，快速执行单次文本生成任务

## 例子

示例: 命令行快速生成文本

```sh
x llmf cli -p 'Write a story about llamafile'
```

## 使用

```sh
x llmf cli [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | 指定模型文件路径（GGUF 格式） |
| `--mmproj` &lt;FPATH&gt; |  | 指定多模态投影模型路径（LLaVA 视觉模型） |
| `-p`, `--prompt` &lt;STRING&gt; |  | 设置文本生成的提示词 |
| `-t`, `--temp` &lt;N&gt; |  | 设置生成温度（随机性程度） |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--stdin` | 从标准输入读取内容追加到 prompt |
| `-`, `--edit` | 使用交互式编辑器编辑 prompt |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x llmf cli --](#x-llmf-cli) | 传递原生 llamafile CLI 参数 |


### x llmf cli --

传递原生 llamafile CLI 参数


- **使用**:

```sh
x llmf cli -- <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | llamafile --cli 的额外参数 |
