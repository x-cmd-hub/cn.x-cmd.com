---
url: /mod/gl/repo-member.md
---
# x gl repo member

仓库成员管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl repo member ls](#x-gl-repo-member-ls) | 列出仓库成员 |
| [x gl repo member info](#x-gl-repo-member-info) | 显示仓库成员用户信息 |
| [x gl repo member add](#x-gl-repo-member-add) | 添加仓库成员 |
| [x gl repo member edit](#x-gl-repo-member-edit) | 更新仓库成员 |
| [x gl repo member rm](#x-gl-repo-member-rm) | 删除仓库成员 |


### x gl repo member ls

列出仓库成员


- **使用**:

```sh
x gl repo member|collaborator ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--query` | 搜索特定用户 |
| `--skip_users` | 筛选出具有指定 ID 的用户 |
| `--show_seat_info` | 显示用户的座位信息 |
| `--page` | 目标页码 |
| `--per_page` | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo member info

显示仓库成员用户信息


- **使用**:

```sh
x gl repo member|collaborator info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;用户地址&gt; 或 .id=&lt;用户_id&gt; |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo member add

添加仓库成员


- **例子**:

为 &lt;owner/repo&gt; 项目添加 &lt;user_path&gt; 用户为项目成员, 并赋予 developer(30) 权限等级

```sh
x gl repo member add --repo <owner/repo> --access_level developer <user_path>
```

- **使用**:

```sh
x gl repo member|collaborator add [OPTIONS] [FLAGS] <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;用户ID&gt; |
| `#n` |  |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | 项目权限等级设置 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--expires_at` | 格式为“年-月-日”的日期字符串 |
| `--invite_source` | 启动成员创建过程的邀请源 |
| `--tasks_to_be_done` | 邀请者希望成员关注的任务 |
| `--tasks_repo_id` | 用于在其中创建任务事务的项目 ID |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo member edit

更新仓库成员


- **使用**:

```sh
x gl repo member|collaborator edit|ed [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;用户ID&gt; |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | 项目权限等级设置 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--expires_at` | 格式为“年-月-日”的日期字符串 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo member rm

删除仓库成员


- **使用**:

```sh
x gl repo member|collaborator rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;用户ID&gt; |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--unassign_issuables` | 取消分配可颁发对象 |
| `--yes`, `-y` | 忽略删除提示拦截 |
