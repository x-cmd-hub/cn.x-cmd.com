---
url: /mod/skill/add.md
---
# x skill add

添加 skill 到当前项目（默认安装到 .agents/skills/ 和 .claude/skills/）


::: tip 默认同时安装到 .agents/skills/ 和 .claude/skills/ 两个目录。
使用 --agent 指定 agent 类型可限定只安装到该 agent 的目录。
:::

::: tip 使用 clawhub/ 前缀添加 skill 时，系统会根据网络环境自动选择数据源。
中国用户使用 ByteDance/Volcano Engine 镜像站 (cn.clawhub-mirror.com) 以提升访问速度；

国际用户使用 OpenCLAW 官方平台 (clawhub.ai)。

详情参阅：https://cn.clawhub-mirror.com/about 或 https://clawhub.ai/about
:::


## 例子

示例: 添加 pptx skill（默认安装到 .agents/skills/ 和 .claude/skills/）

```sh
x skill add anthropics/pptx
```

示例: 仅为 claude-code agent 添加 pptx skill

```sh
x skill add anthropics/pptx --agent claude
```

示例: 从 Clawhub 添加 self-improving-agent skill

```sh
x skill add clawhub/self-improving-agent
```

示例: 从 GitHub 仓库添加多个 skills

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

示例: 从 GitHub 添加 skill，跳过缓存强制重新下载

```sh
x skill add https://github.com/google-gemini/gemini-skills --no-cache
```

## 使用

```sh
x skill add [OPTIONS] [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | Skill 来源（skills 或 GitHub URL） |


## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--skill-dir` |  | 指定 skills 存放目录 |
| `--agent`, `-a` |  | 指定 AI Agent 类型（限定只安装到该 agent 的 skill 目录） |
| `--skill`, `-s` |  | 指定要添加的 skill 名称 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--project`, `-p` | 安装到项目作用域 |
| `--global`, `-g` | 安装到全局作用域 |
| `--no-cache` | 跳过缓存，强制重新下载 |
