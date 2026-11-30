---
url: /mod/feishu/abot.md
---
# x feishu abot

使用飞书智能机器人发送消息和管理监听服务

## 例子

使用智能机器人发送文本消息

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

使用智能机器人回复指定消息

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

给指定消息添加表情回复

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

删除指定消息的表情回复

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

启动智能机器人监听服务

```sh
x feishu abot service start
```

查看指定会话的数据文件路径

```sh
x feishu abot data which <chat_id>
```

获取当前应用的基础信息

```sh
x feishu abot info
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x feishu abot info](#x-feishu-abot-info) | 获取飞书应用的基础信息 |
| [x feishu abot send](#x-feishu-abot-send) | 使用飞书智能机器人发送消息 |
| [x feishu abot reply](#x-feishu-abot-reply) | 使用飞书智能机器人回复指定消息 |
| [x feishu abot reaction](#x-feishu-abot-reaction) | 管理消息的表情回复（reaction） |
| [x feishu abot service](#x-feishu-abot-service) | 管理智能机器人监听服务 |
| [x feishu abot data](#x-feishu-abot-data) | 管理智能机器人数据文件 |


### x feishu abot info

获取飞书应用的基础信息



::: tip app_id 是飞书应用的唯一标识（形如 cli_xxxxx），在飞书开放平台创建应用时获得
省略 --appid 时使用 me，等同于查询当前已配置的应用

查询其他应用的信息需额外申请「获取应用信息」权限（admin:app.info:readonly）
:::

::: tip open_id（默认）— 标识用户在当前应用中的身份，同一用户在不同应用中 open_id 不同
--id_type 用于指定返回信息中用户字段（creator_id、owner_id 等）的 ID 类型


union_id — 标识用户在应用开发商下的身份，可跨同一开发商的多个应用关联同一用户

user_id — 标识用户在租户内的身份，同一租户内所有应用共享，需额外申请 contact:user.employee_id:readonly 权限

一般情况下保持默认 open_id 即可；需要跨应用或跨租户打通用户数据时才需要切换
:::


- **例子**:

获取当前应用的信息（等同于 --appid me）

```sh
x feishu abot info
```

获取指定应用的信息

```sh
x feishu abot info --appid <app_id>
```

- **使用**:

```sh
x feishu abot info [OPTIONS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--appid` &lt;app_id&gt; |  | 应用的 app id（省略则使用 me 查询当前应用） |
| `--lang` &lt;lang&gt; |  | 指定获取应用在该语言下的信息（zh_cn / en_us / ja_jp，默认 zh_cn） |
| `--id_type` &lt;id_type&gt; |  | 用户 ID 类型（open_id / union_id / user_id，默认 open_id） |


### x feishu abot send

使用飞书智能机器人发送消息


- **例子**:

发送文本消息到指定会话

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

发送图片消息到指定会话

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

发送文件到指定会话

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

发送 Markdown 卡片消息（支持代码块、表格等完整渲染）

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x feishu abot send --text](#x-feishu-abot-send-text) | 发送文本消息到指定会话 |
| [x feishu abot send --image](#x-feishu-abot-send-image) | 发送图片消息到指定会话 |
| [x feishu abot send --file](#x-feishu-abot-send-file) | 发送文件到指定会话 |
| [x feishu abot send --card](#x-feishu-abot-send-card) | 发送 Markdown 卡片消息（基于飞书 Schema 2.0 interactive 卡片，支持代码块、表格等完整 Markdown 渲染） |


### x feishu abot send --text

发送文本消息到指定会话


- **例子**:

发送文本消息到指定会话

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

指定 --messageid 时改为回复该消息

```sh
x feishu abot send --text --messageid <message_id> "Hello"
```

发送文本消息并保存到数据文件

```sh
x feishu abot send --text --chatid <chat_id> --fp "Hello"
```

- **使用**:

```sh
x feishu abot send --text [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 会话 ID |
| `--messageid` &lt;message_id&gt; |  | 目标消息 ID；指定后将以回复该消息的形式发送（走回复接口，此时可省略 --chatid） |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--fp` | 将发送的消息内容记录到数据文件 |


### x feishu abot send --image

发送图片消息到指定会话


- **例子**:

发送图片消息到指定会话

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

发送图片并保存到数据文件

```sh
x feishu abot send --image --chatid <chat_id> --fp /path/to/image.png
```

- **使用**:

```sh
x feishu abot send --image [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 会话 ID |
| `--messageid` &lt;message_id&gt; |  | 目标消息 ID；指定后将以回复该消息的形式发送（走回复接口，此时可省略 --chatid） |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--fp` | 保存图片副本，并记录图片路径到数据文件 |


### x feishu abot send --file

发送文件到指定会话


- **例子**:

发送文件到指定会话

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

发送文件并保存到数据文件

```sh
x feishu abot send --file --chatid <chat_id> --fp /path/to/file.pdf
```

- **使用**:

```sh
x feishu abot send --file [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 会话 ID |
| `--messageid` &lt;message_id&gt; |  | 目标消息 ID；指定后将以回复该消息的形式发送（走回复接口，此时可省略 --chatid） |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--fp` | 保存文件副本，并记录路径到数据文件 |


### x feishu abot send --card

发送 Markdown 卡片消息（基于飞书 Schema 2.0 interactive 卡片，支持代码块、表格等完整 Markdown 渲染）


- **例子**:

把 Markdown 文件作为卡片发送（最常用）

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

单行 Markdown 直接传字符串（支持加粗、链接、emoji）

```sh
x feishu abot send --card --chatid <chat_id> '**任务完成** ✅ 详见 [构建报告](https://github.com/x-cmd/x-cmd)'
```

通过管道从 stdin 读取命令输出作为卡片正文

```sh
git log --oneline -10 | x feishu abot send --card --chatid <chat_id> -
```

- **使用**:

```sh
x feishu abot send --card [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 会话 ID |
| `--messageid` &lt;message_id&gt; |  | 目标消息 ID；指定后将以回复该消息的形式发送（走回复接口，此时可省略 --chatid） |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-f`, `--file` &lt;path&gt; | 从指定文件读取 Markdown 内容 |
| `--fp` | 将发送的卡片内容记录到数据文件 |
| `-j`, `--json` | 输出飞书 API 原始 JSON 响应 |


### x feishu abot reply

使用飞书智能机器人回复指定消息


- **例子**:

回复指定消息

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

以话题形式回复指定消息

```sh
x feishu abot reply --msgid <message_id> --thread "Hello"
```

- **使用**:

```sh
x feishu abot reply [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 回复的文本内容（支持 Markdown） |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | 待回复的消息 ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--thread` | 以话题形式回复 |
| `-j`, `--json` | 输出飞书 API 原始 JSON 响应 |


### x feishu abot reaction

管理消息的表情回复（reaction）



::: tip emoji_type 的取值参见飞书表情文案说明：
https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message-reaction/emojis-introduce

常用值：SMILE、THUMBSUP、DONE、OK、HEART 等

add 成功后会返回 reaction_id，rm 时需要用到；只能删除由自己添加的表情回复
:::


- **例子**:

给指定消息添加一个「点赞」表情回复

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

删除指定消息的某一表情回复

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x feishu abot reaction add](#x-feishu-abot-reaction-add) | 给指定消息添加表情回复 |
| [x feishu abot reaction rm](#x-feishu-abot-reaction-rm) | 删除指定消息的某一表情回复 |


### x feishu abot reaction add

给指定消息添加表情回复


- **例子**:

给指定消息添加一个「点赞」表情回复

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

给指定消息添加一个「微笑」表情回复

```sh
x feishu abot reaction add --msgid <message_id> SMILE
```

- **使用**:

```sh
x feishu abot reaction add [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | emoji 类型（如 SMILE、THUMBSUP、DONE） |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | 目标消息 ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-j`, `--json` | 输出飞书 API 原始 JSON 响应 |


### x feishu abot reaction rm

删除指定消息的某一表情回复


- **例子**:

删除指定消息的某一表情回复

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **使用**:

```sh
x feishu abot reaction rm [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 待删除的表情回复 ID（由 reaction add 返回） |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | 目标消息 ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-j`, `--json` | 输出飞书 API 原始 JSON 响应 |


### x feishu abot service

管理智能机器人监听服务



::: tip 监听模式有两种：
1. --admin — 单聊模式（默认），监听机器人创建者与机器人的单聊，作为私人 AI 助手

   首次启动需要配置 owner chat_id，服务名：x-feishu-admin-listener

   配置命令：x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — 群聊模式

   不指定 chat_id：自动获取所有群列表并监听每个群，服务名：x-feishu-group-listener

   指定 chat_id：监听指定群，服务名：x-feishu-group-&lt;chat_id&gt;-listener
:::

::: tip
chat_id 获取方式：聊天页面 -&gt; 右上角设置 -&gt; 底部获取
:::


- **例子**:

启动监听服务（单聊模式）

```sh
x feishu abot service start
```

以单聊模式启动

```sh
x feishu abot service start --admin
```

以群聊模式启动，监听所有群

```sh
x feishu abot service start --group
```

以群聊模式启动，监听指定群的消息

```sh
x feishu abot service start --group <chat_id>
```

停止监听服务（单聊模式）

```sh
x feishu abot service stop
```

停止群聊模式监听服务

```sh
x feishu abot service stop --group
```

查看监听服务状态（单聊模式）

```sh
x feishu abot service status
```

查看群聊模式服务状态

```sh
x feishu abot service status --group
```

重启监听服务（单聊模式）

```sh
x feishu abot service restart
```

查看指定会话的服务日志

```sh
x feishu abot service log <chat_id>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x feishu abot service start](#x-feishu-abot-service-start) | 启动智能机器人监听服务 |
| [x feishu abot service stop](#x-feishu-abot-service-stop) | 停止智能机器人监听服务 |
| [x feishu abot service restart](#x-feishu-abot-service-restart) | 重启智能机器人监听服务 |
| [x feishu abot service status](#x-feishu-abot-service-status) | 查看智能机器人监听服务状态 |
| [x feishu abot service log](#x-feishu-abot-service-log) | 查看智能机器人监听服务日志 |


### x feishu abot service start

启动智能机器人监听服务


- **例子**:

启动智能机器人监听服务（单聊模式）

```sh
x feishu abot service start
```

以单聊模式启动

```sh
x feishu abot service start --admin
```

以群聊模式启动，监听所有群

```sh
x feishu abot service start --group
```

以群聊模式启动，监听指定群的消息

```sh
x feishu abot service start --group <chat_id>
```

- **使用**:

```sh
x feishu abot service start [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--group` |  | 以群聊模式启动，不提供 chat_id 则监听所有群 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--admin` | 以单聊模式启动 |


### x feishu abot service stop

停止智能机器人监听服务


- **例子**:

停止监听服务（单聊模式）

```sh
x feishu abot service stop
```

停止单聊模式监听服务

```sh
x feishu abot service stop --admin
```

停止群聊模式监听服务

```sh
x feishu abot service stop --group
```

停止指定群的监听服务

```sh
x feishu abot service stop --group <chat_id>
```

- **使用**:

```sh
x feishu abot service stop [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--group` |  | 停止群聊模式监听服务 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--admin` | 停止单聊模式监听服务 |


### x feishu abot service restart

重启智能机器人监听服务


- **例子**:

重启监听服务（单聊模式）

```sh
x feishu abot service restart
```

以单聊模式重启

```sh
x feishu abot service restart --admin
```

以群聊模式重启

```sh
x feishu abot service restart --group
```

以群聊模式重启，指定群

```sh
x feishu abot service restart --group <chat_id>
```

- **使用**:

```sh
x feishu abot service restart [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--group` |  | 以群聊模式重启 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--admin` | 以单聊模式重启 |


### x feishu abot service status

查看智能机器人监听服务状态


- **例子**:

查看监听服务状态（单聊模式）

```sh
x feishu abot service status
```

查看单聊模式服务状态

```sh
x feishu abot service status --admin
```

查看群聊模式服务状态

```sh
x feishu abot service status --group
```

查看指定群的监听服务状态

```sh
x feishu abot service status --group <chat_id>
```

- **使用**:

```sh
x feishu abot service status [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--group` |  | 查看群聊模式服务状态 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--admin` | 查看单聊模式服务状态 |


### x feishu abot service log

查看智能机器人监听服务日志


- **使用**:

```sh
x feishu abot service log [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 会话 ID，使用 `x feishu group ls` 获取 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-n` | 显示最后 n 行 |
| `-f` | 实时跟踪日志 |


### x feishu abot data

管理智能机器人数据文件


- **例子**:

查看指定会话的数据文件路径

```sh
x feishu abot data which <chat_id>
```

输出已发送的消息记录

```sh
x feishu abot data get <chat_id>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x feishu abot data get](#x-feishu-abot-data-get) | 输出已发送的消息记录 |


### x feishu abot data get

输出已发送的消息记录


- **例子**:

输出该会话已发送的消息记录

```sh
x feishu abot data get <chat_id>
```

- **使用**:

```sh
x feishu abot data get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 会话 ID |
