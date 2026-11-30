---
url: /mod/umami.md
---
# x umami

umami 的 CLI


::: tip Umami Cloud 私人令牌获取: https://umami.is/docs/cloud/api-key
- 交互环境中可使用 `x umami init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x umami --cfg token=<token>` 添加私人令牌
- V2 API 端点: https://api.umami.is (云端) 或 http://&lt;自托管&gt;/api (自托管 v2)
:::


## 例子

列出所有网站（默认交互表格）

```sh
x umami site ls
```

以 CSV格式列出网站

```sh
x umami site ls --csv
```

以 TSV格式列出网站

```sh
x umami site ls --tsv
```

以 JSON格式列出网站

```sh
x umami site ls --json
```

以 YAML格式列出网站

```sh
x umami site ls --yml
```

创建网站

```sh
x umami site create mysite example.com
```

获取网站统计（浏览量、访客等）

```sh
x umami site stat x-cmd
```

获取网站统计（JSON格式）

```sh
x umami site stat x-cmd --json
```

获取页面浏览量

```sh
x umami site pv x-cmd
```

按天查看页面浏览量

```sh
x umami site pv x-cmd --unit day
```

获取当前活跃用户数

```sh
x umami site active x-cmd
```

获取URL访问排行

```sh
x umami site metric x-cmd --type url
```

获取国家分布

```sh
x umami site metric x-cmd --type country
```

获取浏览器统计

```sh
x umami site metric x-cmd --type browser
```

获取操作系统统计

```sh
x umami site metric x-cmd --type os
```

获取设备统计

```sh
x umami site metric x-cmd --type device
```

获取来源统计

```sh
x umami site metric x-cmd --type referrer
```

获取网站事件列表

```sh
x umami site event x-cmd
```

重置网站（删除所有数据）

```sh
x umami site reset x-cmd
```

获取事件数据

```sh
x umami event ls x-cmd
```

获取事件字段统计

```sh
x umami event field x-cmd
```

获取事件汇总统计

```sh
x umami event stat x-cmd
```

获取会话统计

```sh
x umami session stat x-cmd
```

获取当前用户信息

```sh
x umami me ls --me
```

获取用户团队列表

```sh
x umami me ls --teams
```

获取用户网站列表

```sh
x umami me ls --websites
```

配置 token 和 endpoint

```sh
x umami --cfg set token=<your-token> endpoint=<endpoint>
```

查看当前配置

```sh
x umami --cur
```

交互式初始化配置

```sh
x umami init
```

在团队下创建网站

```sh
x umami site create mysite example.com --teamId <team-id>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x umami cfg](/mod/umami/cfg.md) | 管理 umami 模块配置 |
| [x umami cur](/mod/umami/cur.md) | 管理当前会话的 umami 模块配置 |
| [x umami init](/mod/umami/init.md) | 使用交互式表单初始化配置 |
| [x umami site](/mod/umami/site.md) | 进行管理和统计网站的操作 |
| [x umami event](/mod/umami/event.md) | 获取 event 数据 |
| [x umami me](/mod/umami/me.md) | 获取当前用户相关信息 |
| [x umami session](/mod/umami/session.md) | 会话相关操作 |
