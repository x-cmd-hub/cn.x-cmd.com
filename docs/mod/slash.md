---
url: /mod/slash.md
---
# x slash

自动扫描多个 Agent 工具目录的命令和技能，注册为 shell 可直接运行的 /command。

扫描目录: .claude, .agents, .codex, .config/opencode, .openclaw

支持 commands/*.md 和 skills/*/SKILL.md 两种格式。

通过 x agent request 执行，不限于特定 Agent 平台。

## 例子

加载已编译的 slash command

```sh
x slash init
```

列出所有已注册的 slash command

```sh
x slash ls
```

查看 review 命令的注册配置

```sh
x slash get review
```

启用 review 命令

```sh
x slash enable review
```

禁用 review 命令

```sh
x slash disable review
```

检查并自动恢复配置

```sh
x slash check
```

通过 x slash run 运行 slash command

```sh
x slash run review "Check the changes in this PR"
```

示例: 审查当前代码改动

```sh
/review "Check the changes in this PR"
```

示例: 简化并重构复杂代码

```sh
/simplify "This logic is too complex"
```

示例: 进行安全审计

```sh
/security-review "Audit the authentication module"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x slash init](/mod/slash/init.md) | 在 shell 启动时加载已编译的 slash command |
| [x slash ls](/mod/slash/ls.md) | 列出所有已注册的 slash command |
| [x slash compile](/mod/slash/compile.md) | 编译生成 shell 函数代码 |
| [x slash cat](/mod/slash/cat.md) | 查看当前配置文件内容 |
| [x slash check](/mod/slash/check.md) | 检查并自动恢复配置 |
| [x slash get](/mod/slash/get.md) | 获取指定 slash command 的配置 |
| [x slash enable](/mod/slash/enable.md) | 启用指定的 slash command |
| [x slash disable](/mod/slash/disable.md) | 禁用指定的 slash command |
| [x slash run](/mod/slash/run.md) | 通过 x agent request 运行指定的 slash command |
