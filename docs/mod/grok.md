---
url: /mod/grok.md
---
# x grok

使用 xAI grok 模型


::: tip
- 获取 xAI API Key: https://console.x.ai/team/default/api-keys
- 交互环境中可使用 `x grok init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x grok --cfg apikey=<apikey>` 添加私人令牌
- 该模块功能还处于公开实验阶段，有问题欢迎提 issue 反馈
:::


## 例子

测试使用 xAI 的 grok 模型

```sh
@grok "What is the history of the Great Wall?"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x grok init](/mod/grok/init.md) | 使用交互模式初始化配置 |
| [x grok --cfg](/mod/grok/--cfg.md) | 配置管理，可管理 apikey、请求模型等配置 |
| [x grok --cur](/mod/grok/--cur.md) | 当前会话默认值管理 |
| [x grok model](/mod/grok/model.md) | 模型查看与管理 |
