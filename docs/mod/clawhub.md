---
url: /mod/clawhub.md
---
# x clawhub

ClawHub 是 OpenClaw 团队提供的技能市场，汇聚各类优质技能包，方便用户发现和使用。

clawhub 模块是 x-cmd 对 ClawHub 平台 API 的轻量级 CLI 封装，用于搜索、查看、下载、发布和管理技能包。


::: tip 中国区用户默认通过火上引擎提供的镜像站（cn.clawhub-mirror.com）加速访问。
镜像站与主站存在同步延迟，部分最新上架的 skill 可能暂时无法下载。

如遇此情况，可执行 `x clawhub --cfg endpoint="https://clawhub.ai"` 切换回主站。
:::

::: tip
先运行 `x clawhub login` 设置 token 才能使用发布等需认证的功能
:::

::: tip
ClawHub API - https://clawhub.ai/api/v1/openapi.json
:::


## 例子

浏览最新技能列表

```sh
x clawhub explore
```

查看热门技能 Top 10

```sh
x clawhub explore --sort trending --limit 10
```

搜索包含 http 的技能

```sh
x clawhub search "http"
```

查看技能详情

```sh
x clawhub skill get ontology
```

下载技能到指定文件

```sh
x clawhub download ontology -o ./ontology.zip
```

使用 token 登录

```sh
x clawhub login clh_xxxx
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x clawhub --cfg](/mod/clawhub/--cfg.md) | 管理配置项（查看/设置/删除） |
| [x clawhub --cur](/mod/clawhub/--cur.md) | 查看当前生效的配置值 |
| [x clawhub login](/mod/clawhub/login.md) | 登录 ClawHub 账户 |
| [x clawhub logout](/mod/clawhub/logout.md) | 登出 ClawHub 账户 |
| [x clawhub whoami](/mod/clawhub/whoami.md) | 查看当前登录账户信息 |
| [x clawhub account](/mod/clawhub/account.md) | 账户管理（whoami/login/logout） |
| [x clawhub explore](/mod/clawhub/explore.md) | 浏览最新技能列表 |
| [x clawhub search](/mod/clawhub/search.md) | 搜索 ClawHub 技能市场 |
| [x clawhub skill](/mod/clawhub/skill.md) | 技能管理（搜索/查看/发布/删除/转移） |
| [x clawhub download](/mod/clawhub/download.md) | 下载技能包 |
| [x clawhub check](/mod/clawhub/check.md) | 检查本地技能目录的发布前问题 |
| [x clawhub preview](/mod/clawhub/preview.md) | 创建技能发布预览到 /tmp |
| [x clawhub publish](/mod/clawhub/publish.md) | 完整的发布流程（check -&gt; preview -&gt; upload） |
