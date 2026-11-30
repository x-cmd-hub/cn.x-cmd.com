---
url: /mod/claw/workspace.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> workspace

手动检查并更新 workspace 模板


::: tip 当 workspace 的 AGENTS.md 过期且不支持 RUNONCE.md 机制时，可通过此命令触发 manager 处理更新。
新机制生效后，后续模板更新会自动通过 RUNONCE.md 处理。
:::


## 例子

示例: 检查所有 workspace 模板是否需要更新

```sh
x claw workspace check
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x claw workspace check](#x-claw-workspace-check) | 检查所有 workspace 的 AGENTS.md 是否比模板旧，并通知 manager 处理 |


### x claw workspace check

检查所有 workspace 的 AGENTS.md 是否比模板旧，并通知 manager 处理


- **例子**:

示例: 检查 workspace 模板更新

```sh
x claw workspace check
```

- **使用**:

```sh
x claw workspace check
```