---
url: /mod/claude/usage.md
---
# x claude usage

分析 token 的使用情况和成本

## 例子

统计最近 7 天的 token 使用情况和成本

```sh
x claude usage
```

统计 2025-12-25 至今的 token 使用情况和成本

```sh
x claude usage daily --start 2025-12-25
```

统计所有项目的 token 使用情况和成本

```sh
x claude usage projects
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x claude usage daily](#x-claude-usage-daily) | 按日期统计 token 使用情况和成本 |
| [x claude usage monthly](#x-claude-usage-monthly) | 按月份统计 token 使用情况和成本 |
| [x claude usage projects](#x-claude-usage-projects) | 按项目统计 token 使用情况和成本 |


### x claude usage daily

按日期统计 token 使用情况和成本


- **使用**:

```sh
x claude usage daily [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--start` |  | 起始日期 |
| `--end` |  | 结束日期 |


### x claude usage monthly

按月份统计 token 使用情况和成本


- **使用**:

```sh
x claude usage monthly [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--start` |  | 起始月份 |
| `--end` |  | 结束月份 |


### x claude usage projects

按项目统计 token 使用情况和成本


- **使用**:

```sh
x claude usage projects
```