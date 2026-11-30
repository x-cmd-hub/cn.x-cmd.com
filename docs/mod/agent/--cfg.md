---
url: /mod/agent/--cfg.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cfg

持久化配置（写入文件，跨 shell 会话生效）


::: info 关键配置项：
- zero_harness: 默认 AI 工具（内部有时也称为 harness）



Claude 系列: claude, claude-openrouter, claude-deepseek, claude-kimi, claude-moonshot, claude-zhipu, claude-siliconflow, claude-doubao, claude-mthreads, claude-minimax, claude-ali, claude-baidu, claude-tencent

其他: codex, codex-ds, cursor, gemini-cli, opencode, kimi-cli, x-chat
:::


## 例子

示例: 设置 Claude 为默认 AI 工具

```sh
x agent --cfg zero_harness=claude
```

示例: 查看当前配置

```sh
x agent --cfg cat
```

示例: 重置所有配置

```sh
x agent --cfg clear
```

## 使用

```sh
x agent --cfg [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `zero_harness=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x agent --cfg clear](#x-agent-cfg-clear) | 清除所有配置，恢复默认 |
| [x agent --cfg cat](#x-agent-cfg-cat) | 查看当前保存的配置值 |


### x agent --cfg clear

清除所有配置，恢复默认


- **使用**:

```sh
x agent --cfg clear
```

### x agent --cfg cat

查看当前保存的配置值


- **使用**:

```sh
x agent --cfg cat
```