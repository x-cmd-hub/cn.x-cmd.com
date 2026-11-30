---
url: /mod/skill/suggest.md
---
# x skill suggest

根据项目上下文推荐合适的 skills


::: tip 读取项目上下文文件 → 获取已启用 skill 列表 →
获取全部可用 skill 列表 → AI 推荐匹配的 skill。

需要对应 agent 已安装。
:::


## 使用

```sh
x skill suggest [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--agent` |  | 指定 AI Agent 类型 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--app` | 交互式选择并应用 |
| `--print` | 仅打印推荐列表 |
| `--auto` | 自动应用所有推荐 |
| `--fit` | 获取当前 Agent 的配置文件路径 |
