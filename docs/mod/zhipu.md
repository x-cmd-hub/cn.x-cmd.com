---
url: /mod/zhipu.md
---
# x zhipu

使用智谱 AI 模型


::: tip
- 智谱官网: https://bigmodel.cn
- 获取智谱 API Key: https://bigmodel.cn/usercenter/proj-mgmt/apikeys
- 交互环境中可使用 `x zhipu init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x zhipu --cfg apikey=<apikey>` 添加私人令牌
:::


## 例子

测试使用智谱 AI 的模型

```sh
@glm "What is the history of the Great Wall?"
@glm --model glm-4.7 "How many Rs are there in the word strawberry?"'

```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x zhipu init](/mod/zhipu/init.md) | 使用交互模式初始化配置 |
| [x zhipu --cfg](/mod/zhipu/--cfg.md) | 配置管理，可管理 apikey、请求模型等配置 |
| [x zhipu --cur](/mod/zhipu/--cur.md) | 当前会话默认值管理 |
