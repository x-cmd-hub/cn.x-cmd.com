---
url: /mod/feishu/--cfg.md
---
# x feishu --cfg

飞书配置管理


::: info
飞书群机器人 webhook url 获取指引: https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot#7a28964d
:::


## 例子

添加 webhook url, 进行默认初始化

```sh
x feishu --cfg webhook=<webhook_url>
```

## 使用

```sh
x feishu --cfg [SUB_COMMAND] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | `webhook=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x feishu --cfg set](#x-feishu-cfg-set) | 设置飞书配置 |
| [x feishu --cfg get](#x-feishu-cfg-get) | 输出飞书配置 |


### x feishu --cfg set

设置飞书配置


- **使用**:

```sh
x feishu --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | `webhook=` |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x feishu --cfg set webhook=](#x-feishu-cfg-set-webhook) | webhook url |


### x feishu --cfg set webhook=

webhook url


- **使用**:

```sh
x feishu --cfg set webhook=
```

### x feishu --cfg get

输出飞书配置


- **使用**:

```sh
x feishu --cfg get [OPTIONS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 配置名. 空输出所有<br>`webhook` |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
