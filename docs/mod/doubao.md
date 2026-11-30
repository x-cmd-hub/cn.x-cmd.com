---
url: /mod/doubao.md
---
# x doubao

通过火山方舟平台，接入豆包大模型


::: tip
- 官网：https://www.volcengine.com/product/doubao
- 获取 Doubao API Key： https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey
- 交互环境中可使用 `x doubao init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x doubao --cfg apikey=<apikey>` 添加私人令牌
:::


## 例子

测试使用 Doubao 大模型

```sh
@doubao "What is the history of the Great Wall?"
```

测试使用 Doubao 的 doubao-seed-1-8-251228 模型

```sh
@doubao --model doubao-seed-1-8-251228 "How many Rs are there in the word strawberry?"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x doubao init](/mod/doubao/init.md) | 使用交互模式初始化配置 |
| [x doubao --cfg](/mod/doubao/--cfg.md) | 配置管理，可管理 apikey、请求模型等配置 |
| [x doubao --cur](/mod/doubao/--cur.md) | 当前会话默认值管理 |
