---
url: /mod/agent/--cur.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cur

临时配置（仅当前 shell 会话生效，不写入文件）


::: info `--cur` 仅临时切换当前终端会话的默认 AI 工具，不影响已保存的默认配置。
它会覆盖当前会话的 --cfg 配置。

示例: `x agent --cur set zero_harness=codex` 然后 `x agent request "test"` —— 临时用 codex，不改动默认设置
:::


## 例子

示例: 临时切换到 kimi-cli（仅当前终端）

```sh
x agent --cur set zero_harness=kimi-cli
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x agent --cur set](#x-agent-cur-set) | 设置临时配置值 |


### x agent --cur set

设置临时配置值


- **使用**:

```sh
x agent --cur set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `zero_harness=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x agent --cur set zero_harness=](#x-agent-cur-set-zero-harness) | 临时默认 AI 工具 |


### x agent --cur set zero_harness=

临时默认 AI 工具


- **使用**:

```sh
x agent --cur set zero_harness=
```