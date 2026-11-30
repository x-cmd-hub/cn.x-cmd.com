---
url: /mod/weixin/--cfg.md
---
# x weixin --cfg

微信配置管理


::: info
微信 iLink 机器人配置。QR 码登录后需要保存 bot_token、bot_id 和 user_id。
:::


## 例子

设置机器人配置

```sh
x weixin --cfg bot_token=<bot_token> bot_id=<bot_id> user_id=<user_id>
```

## 使用

```sh
x weixin --cfg [SUB_COMMAND] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x weixin --cfg set](#x-weixin-cfg-set) | 设置微信配置 |
| [x weixin --cfg get](#x-weixin-cfg-get) | 输出微信配置 |


### x weixin --cfg set

设置微信配置


- **使用**:

```sh
x weixin --cfg set [OPTIONS] [SUB_COMMAND] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | `bot_token=` &#124; `bot_id=` &#124; `user_id=` |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x weixin --cfg set bot_token=](#x-weixin-cfg-set-bot-token) | 机器人 token（QR 登录获取） |
| [x weixin --cfg set bot_id=](#x-weixin-cfg-set-bot-id) | 机器人 ID（QR 登录获取） |
| [x weixin --cfg set user_id=](#x-weixin-cfg-set-user-id) | 用户 ID（QR 登录获取） |


### x weixin --cfg set bot_token=

机器人 token（QR 登录获取）


- **使用**:

```sh
x weixin --cfg set bot_token=
```

### x weixin --cfg set bot_id=

机器人 ID（QR 登录获取）


- **使用**:

```sh
x weixin --cfg set bot_id=
```

### x weixin --cfg set user_id=

用户 ID（QR 登录获取）


- **使用**:

```sh
x weixin --cfg set user_id=
```

### x weixin --cfg get

输出微信配置


- **使用**:

```sh
x weixin --cfg get [OPTIONS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 配置名. 空输出所有<br>`bot_token` &#124; `bot_id` &#124; `user_id` |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  |  |
| `--profile` &lt;name&gt; |  |  |
