---
url: /mod/claude/statusline.md
---
# x claude statusline

管理 Claude Code 的状态栏组件（等同于 x theme statusline）

## 例子

设定 Claude Code 状态栏使用 el 主题（默认主题）

```sh
x claude stl setup
```

设定 Claude Code 状态栏使用 "ice" 主题

```sh
x claude stl setup --theme ice
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x claude statusline setup](#x-claude-statusline-setup) | 设定 Claude Code 状态栏使用指定主题 |


### x claude statusline setup

设定 Claude Code 状态栏使用指定主题


- **使用**:

```sh
x claude statusline|stl setup [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--theme` |  | 指定状态栏主题 |
