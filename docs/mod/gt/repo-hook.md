---
url: /mod/gt/repo-hook.md
---
# x gt repo hook

仓库钩子管理

## 例子

为&lt;owner/repo&gt;仓库设置默认推送钩子

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

仅设置&lt;owner/repo&gt;仓库issue钩子

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt repo hook ls](#x-gt-repo-hook-ls) | 罗列仓库钩子 |
| [x gt repo hook create](#x-gt-repo-hook-create) | 创建仓库钩子 |
| [x gt repo hook info](#x-gt-repo-hook-info) | 输出仓库钩子信息 |
| [x gt repo hook edit](#x-gt-repo-hook-edit) | 修改仓库钩子 |
| [x gt repo hook rm](#x-gt-repo-hook-rm) | 删除仓库钩子 |
| [x gt repo hook test](#x-gt-repo-hook-test) | 测试连接仓库定义URL路径 |


### x gt repo hook ls

罗列仓库钩子


- **使用**:

```sh
x gt repo hook ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x gt repo hook create

创建仓库钩子


- **例子**:

为&lt;owner/repo&gt;仓库设置默认推送钩子

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

仅设置&lt;owner/repo&gt;仓库issue钩子

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

- **使用**:

```sh
x gt repo hook create [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--url` &lt;url&gt; | 远程HTTP URL |
| `--encryption_type` &lt;password,signkey&gt; | 加密类型 |
| `--password` &lt;password&gt; | 请求URL携带密码, 防止恶意请求 |
| `--no_push_events` | 关闭推送钩子事件(默认设置为推送钩子) |
| `--tag_push_events` | 开启提交Tag到仓库钩子事件 |
| `--issues_events` | 开启创建/关闭Issue钩子事件 |
| `--note_events` | 开启评论了Issue/代码等钩子事件 |
| `--merge_requests_events` | 开启合并请求和合并后钩子事件 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo hook info

输出仓库钩子信息


- **使用**:

```sh
x gt repo hook info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库钩子ID (可通过 `x gt repo hook ls` 获取) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo hook edit

修改仓库钩子


- **使用**:

```sh
x gt repo hook edit|ed [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库钩子ID (可通过 `x gt repo hook ls` 获取) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--url` &lt;url&gt; | 远程HTTP URL |
| `--encryption_type` &lt;password,signkey&gt; | 加密类型 |
| `--password` &lt;password&gt; | 请求URL携带密码, 防止恶意请求 |
| `--no_push_events` | 关闭推送钩子事件(默认设置为推送钩子) |
| `--tag_push_events` | 开启提交Tag到仓库钩子事件 |
| `--issues_events` | 开启创建/关闭Issue钩子事件 |
| `--note_events` | 开启评论了Issue/代码等钩子事件 |
| `--merge_requests_events` | 开启合并请求和合并后钩子事件 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo hook rm

删除仓库钩子


- **使用**:

```sh
x gt repo hook rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库钩子ID (可通过 `x gt repo hook ls` 获取) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--yes`, `-y` | 忽略命令行删除拦截提示 |


### x gt repo hook test

测试连接仓库定义URL路径


- **使用**:

```sh
x gt repo hook test [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库钩子ID (可通过 `x gt repo hook ls` 获取) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
