---
url: /mod/umami/site.md
---
# x umami site

进行管理和统计网站的操作

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x umami site ls](#x-umami-site-ls) | 列出所有跟踪的网站 |
| [x umami site create](#x-umami-site-create) | 创建网站 |
| [x umami site active](#x-umami-site-active) | 获取网站上的活跃用户数 |
| [x umami site event](#x-umami-site-event) | 获取给定时间范围内的事件 |
| [x umami site pv](#x-umami-site-pv) | 获取给定时间范围内的浏览量 |
| [x umami site stats](#x-umami-site-stats) | 获取汇总的网站统计数据 |
| [x umami site metric](#x-umami-site-metric) | 获取给定时间范围内的指标 |
| [x umami site reset](#x-umami-site-reset) | 通过删除与网站相关的所有数据来重置网站 |


### x umami site ls

列出所有跟踪的网站


- **例子**:

列出网站（默认交互表格）

```sh
x umami site ls
```

CSV格式

```sh
x umami site ls --csv
```

TSV格式

```sh
x umami site ls --tsv
```

JSON格式

```sh
x umami site ls --json
```

- **使用**:

```sh
x umami site ls
```

### x umami site create

创建网站


- **例子**:

创建网站

```sh
x umami site create mysite example.com
```

在团队下创建网站

```sh
x umami site create mysite example.com --teamId <team-id>
```

创建网站并设置分享 ID

```sh
x umami site create mysite example.com --shareId <share-id>
```

- **使用**:

```sh
x umami site create <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Umami 中的网站名称 |
| `#2` | 被跟踪网站的完整域名 |


### x umami site active

获取网站上的活跃用户数


- **例子**:

获取网站活跃用户数（默认交互表格）

```sh
x umami site active x-cmd
```

获取活跃用户数（原始数据）

```sh
x umami site active x-cmd --raw
```

获取活跃用户数（JSON格式）

```sh
x umami site active x-cmd --json
```

通过 ID 获取活跃用户

```sh
x umami site active .id=abc123
```

- **使用**:

```sh
x umami site active <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 网站名称 或 .id=&lt;websiteId&gt; |


### x umami site event

获取给定时间范围内的事件


- **例子**:

获取网站事件列表（默认交互表格）

```sh
x umami site event x-cmd
```

获取网站事件列表（原始数据）

```sh
x umami site event x-cmd --raw
```

获取网站事件列表（JSON格式）

```sh
x umami site event x-cmd --json
```

按天查看事件

```sh
x umami site event x-cmd --unit day
```

指定时间范围查看事件

```sh
x umami site event x-cmd --startAt 0 --endAt 9999999999999
```

指定时区查看事件

```sh
x umami site event x-cmd --timezone America/New_York
```

- **使用**:

```sh
x umami site event <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 网站名称 或 .id=&lt;websiteId&gt; |


### x umami site pv

获取给定时间范围内的浏览量


- **例子**:

获取页面浏览量（默认交互表格）

```sh
x umami site pv x-cmd
```

获取页面浏览量（原始数据）

```sh
x umami site pv x-cmd --raw
```

获取页面浏览量（JSON格式）

```sh
x umami site pv x-cmd --json
```

按天查看浏览量

```sh
x umami site pv x-cmd --unit day
```

按月查看浏览量

```sh
x umami site pv x-cmd --unit month
```

指定时间范围查看浏览量

```sh
x umami site pv x-cmd --startAt 0 --endAt 9999999999999
```

指定时区查看浏览量

```sh
x umami site pv x-cmd --timezone America/New_York
```

- **使用**:

```sh
x umami site pv <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 网站名称 或 .id=&lt;websiteId&gt; |


### x umami site stats

获取汇总的网站统计数据


- **例子**:

获取网站统计（默认交互表格）

```sh
x umami site stat x-cmd
```

获取原始格式输出

```sh
x umami site stat x-cmd --raw
```

以 JSON 格式获取统计

```sh
x umami site stat x-cmd --json
```

按国家筛选统计

```sh
x umami site stat x-cmd --country CN
```

按操作系统筛选统计

```sh
x umami site stat x-cmd --os linux
```

- **使用**:

```sh
x umami site stats <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 网站名称 或 .id=&lt;websiteId&gt; |


### x umami site metric

获取给定时间范围内的指标


- **例子**:

获取 URL 访问排行（默认交互表格）

```sh
x umami site metric x-cmd --type url
```

获取 URL 访问排行（原始数据）

```sh
x umami site metric x-cmd --type url --raw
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

获取事件统计

```sh
x umami site metric x-cmd --type event
```

获取前 10 个 URL

```sh
x umami site metric x-cmd --type url --limit 10
```

指定时间范围获取国家分布

```sh
x umami site metric x-cmd --type country --startAt 0 --endAt 9999999999999
```

- **使用**:

```sh
x umami site metric <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 网站名称 或 .id=&lt;websiteId&gt; |


### x umami site reset

通过删除与网站相关的所有数据来重置网站


- **例子**:

重置网站（删除所有数据）

```sh
x umami site reset x-cmd
```

通过 ID 重置网站

```sh
x umami site reset .id=abc123
```

- **使用**:

```sh
x umami site reset <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 网站名称 或 .id=&lt;websiteId&gt; |
