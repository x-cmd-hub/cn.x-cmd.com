---
url: /mod/mistral.md
---
# x mistral

使用 Mistral 提供的 AI 服务


::: tip
- mistral 私人令牌获取: mistral: https://console.mistral.ai/api-keys/
- 交互环境中可使用 `x mistral init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x mistral --cfg apikey=<apikey>` 添加私人令牌
:::


## 例子

把文件内容翻译为中文

```sh
x mistral chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

把文件内容翻译为中文 （使用 alias 的方式）

```sh
@mistral --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

列出所有模型

```sh
x mistral model ls
```
## 介绍

mistral 模块是 Mistral 大模型的命令行客户端工具，由 x-cmd 驱动，主要使用 posix shell, awk 和 curl 来实现。

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mistral init](/mod/mistral/init.md) | 使用交互模式初始化配置 |
| [x mistral --cur](/mod/mistral/--cur.md) | 当前会话默认值管理 |
| [x mistral --cfg](/mod/mistral/--cfg.md) | 配置管理，可管理 apikey、请求默认代理等配置 |
| [x mistral chat](/mod/mistral/chat.md) | 与 mistral 对话 |
| [x mistral model](/mod/mistral/model.md) | 模型查看与管理 |
