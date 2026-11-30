---
url: /mod/ddgo.md
---
# x ddgo

互联网搜索引擎 DuckDuckGo 的 CLI 工具

## 例子

示例: 搜索 bash 相关信息

```sh
x ddgo bash
```

示例: 获取前 10 条 bash 搜索结果

```sh
x ddgo --top 10 bash
```

示例: 使用 AI 总结 bash 搜索结果

```sh
x ddgo --ai bash
```

示例: 搜索 x-cmd.com 中 jq 内容并输出 JSON

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

示例: 获取 5 条 python tutorial 结果

```sh
x ddgo dump --top 5 python tutorial
```

示例: 使用交互式 UI 查看搜索结果

```sh
x ddgo dump --app linux commands
```
## 介绍

ddgo 模块是互联网搜索引擎 DuckDuckGo 的 Cli 工具

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ddgo dump](/mod/ddgo/dump.md) | 搜索并查看内容 |
| [x ddgo --ai](/mod/ddgo/--ai.md) | 使用 AI 选出最相关的答案， 并总结对应的内容 |
| [x ddgo init](/mod/ddgo/init.md) | 使用交互模式初始化代理配置 |
| [x ddgo --cfg](/mod/ddgo/--cfg.md) | 配置 proxy 代理 |
