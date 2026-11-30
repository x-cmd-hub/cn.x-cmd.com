---
url: /mod/deepseek.md
---
# x deepseek

使用 DeepSeek AI 模型


::: tip
- 获取 DeepSeek API Key: https://platform.deepseek.com/api-keys
- 交互环境中可使用 `x deepseek init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x deepseek --cfg apikey=<apikey>` 添加私人令牌
:::


## 例子

测试使用 DeepSeek 的 V3 模型

```sh
@ds "What is the history of the Great Wall?"
```

测试使用 DeepSeek 的推理模型

```sh
@ds --model deepseek-reasoner "How many Rs are there in the word strawberry?"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x deepseek init](/mod/deepseek/init.md) | 使用交互模式初始化配置 |
| [x deepseek --cfg](/mod/deepseek/--cfg.md) | 配置管理，可管理 apikey、请求模型等配置 |
| [x deepseek --cur](/mod/deepseek/--cur.md) | 当前会话默认值管理 |
| [x deepseek b](/mod/deepseek/b.md) | 获取用户当前余额 |
