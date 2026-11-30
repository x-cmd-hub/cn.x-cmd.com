---
url: /mod/gemini.md
---
# x gemini

使用 Gemini AI 模型


::: tip
- Gemini 私人令牌获取: https://aistudio.google.com/app/api-keys
- 交互环境中可使用 `x gemini init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x gemini --cfg apikey=<apikey>` 添加私人令牌
- 可通过 @gemini 命令来快速使用
- 注意：x-cmd gemini 模块（含 @gemini）基于 Gemini API 实现，非 Google 官方 gemini-cli。如需官方 CLI，执行 `x env use gemini-cli` 后使用 `gemini` 命令
:::


## 例子

生成 Git 提交信息

```sh
git diff | @gemini generate a suitable Git commit message that follows the Conventional Commits format
```

把文件内容翻译为中文 （使用 alias 的方式）

```sh
@gemini --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

上传图片给 AI, 并生产内容 (使用 alias)

```sh
@gemini --file pic.jpg  what is it
```

把文件内容翻译为中文

```sh
x gemini chat request --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

计算消耗的 tokens 数目

```sh
x gemini chat request --count --file ./abstract.en.md Translate to chinese
```

列出所有模型

```sh
x gemini model ls
```

基于 CentOS 的维基百科内容进行多轮聊天

```sh
x wkp extract CentOS | @gemini
```
## 介绍

x gemini 模块是谷歌大模型 Gemini 的命令行客户端工具，由 x-cmd 驱动，主要使用 posix shell, awk 和 curl 来实现。

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gemini init](/mod/gemini/init.md) | 使用交互模式初始化配置 |
| [x gemini --cfg](/mod/gemini/--cfg.md) | 配置管理，可管理 apikey、请求默认代理等配置 |
| [x gemini --cur](/mod/gemini/--cur.md) | 当前会话默认值管理 |
| [x gemini model](/mod/gemini/model.md) | 获取模型的信息 |
| [x gemini chat](/mod/gemini/chat.md) | 与 gemini 对话 |
| [x gemini gg](/mod/gemini/gg.md) | 调用 Gemini AI 中的 Google Search 工具，默认不输出搜索结果来源的网络链接 |
| [x gemini cli](/mod/gemini/cli.md) | 调用 Google 官方推出的 Gemini CLI |
