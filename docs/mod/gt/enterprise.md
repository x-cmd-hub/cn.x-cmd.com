---
url: /mod/gt/enterprise.md
---
# x gt enterprise

企业管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt enterprise ls](#x-gt-enterprise-ls) | 列出所有授权用户所属的企业 |
| [x gt enterprise info](#x-gt-enterprise-info) | 显示企业详情信息 |
| [x gt enterprise repo](#x-gt-enterprise-repo) | 企业仓库管理 |
| [x gt enterprise member](#x-gt-enterprise-member) | 企业成员管理 |
| [x gt enterprise issue](#x-gt-enterprise-issue) | 企业 issue 管理 |


### x gt enterprise ls

列出所有授权用户所属的企业


- **使用**:

```sh
x gt enterprise|ent ls
```

### x gt enterprise info

显示企业详情信息


- **使用**:

```sh
x gt enterprise|ent info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 企业空间地址 |


### x gt enterprise repo

企业仓库管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt enterprise repo ls](#x-gt-enterprise-repo-ls) | 列出企业仓库 |
| [x gt enterprise repo ll](#x-gt-enterprise-repo-ll) | 交互式表格显示企业仓库 |
| [x gt enterprise repo create](#x-gt-enterprise-repo-create) | 创建企业仓库 |


### x gt enterprise repo ls

列出企业仓库


- **使用**:

```sh
x gt enterprise|ent repo ls [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 企业空间地址 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--type` &lt;all,public,internal,private&gt; | 仓库类型过滤 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--direct` | 仅获取直接关联的仓库 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x gt enterprise repo ll

交互式表格显示企业仓库


- **使用**:

```sh
x gt enterprise|ent repo ll [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 企业空间地址 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo_type` &lt;all&#124;public&#124;internal&#124;private&gt; | 仓库类型过滤 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--direct` | 仅获取直接关联的仓库 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x gt enterprise repo create

创建企业仓库


- **例子**:

在 &lt;enterprise&gt; 企业中创建 &lt;repo_name&gt; 仓库

```sh
x gt enterprise repo create <enterprise>/<repo_name>
```

在 &lt;enterprise&gt; 企业中创建 &lt;repo_name&gt; 仓库

```sh
x gt enterprise repo create --enterprise <enterprise> <repo_name>
```

- **使用**:

```sh
x gt enterprise|ent repo create [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;enterprise_address&gt; | 企业空间地址 |
| `-p`, `--path` &lt;repo_path&gt; | 仓库路径 |
| `--access` &lt;private,public,innerSource&gt; | 仓库访问权限 |
| `--description` &lt;desc&gt; | 仓库描述 |
| `--homepage` &lt;url&gt; | 仓库主页 |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore模版 |
| `--license_template` &lt;license_name&gt; | License 模版 |
| `--project_creator` &lt;username&gt; | 仓库负责人 |
| `--members` &lt;login or email(separator ,)&gt; | 添加成员(用户空间地址或电子邮件) |
| `--no_issue` | 不允许提 issue |
| `--no_wiki` | 不提供 Wiki |
| `--no_comment` | 不允许用户对仓库进行评论 |
| `--auto_init` | 用 README 初始化仓库 |
| `--outsourced` | 指定仓库为外包仓库 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt enterprise member

企业成员管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt enterprise member ls](#x-gt-enterprise-member-ls) | 开启交互式表格查看企业成员 |
| [x gt enterprise member ll](#x-gt-enterprise-member-ll) | 罗列企业成员 |
| [x gt enterprise member add](#x-gt-enterprise-member-add) | 添加企业成员 |
| [x gt enterprise member edit](#x-gt-enterprise-member-edit) | 修改成员信息 |
| [x gt enterprise member info](#x-gt-enterprise-member-info) | 显示企业成员信息 |
| [x gt enterprise member rm](#x-gt-enterprise-member-rm) | 删除成员 |


### x gt enterprise member ls

开启交互式表格查看企业成员


- **使用**:

```sh
x gt enterprise|ent member ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | 企业空间地址 |
| `--role` &lt;all&#124;member&#124;admin&gt; | 角色类型过滤 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x gt enterprise member ll

罗列企业成员


- **使用**:

```sh
x gt enterprise|ent member ll [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | 企业空间地址 |
| `--role` &lt;all&#124;member&#124;admin&gt; | 角色类型过滤 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x gt enterprise member add

添加企业成员


- **使用**:

```sh
x gt enterprise|ent member add [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | 企业空间地址 |
| `--role` &lt;member&#124;admin&#124;outsourced&gt; | 成员角色 |
| `--email` &lt;email&gt; | 成员电子邮件 |
| `--name` &lt;mark_name&gt; | 会员真实姓名(备注名称) |


### x gt enterprise member edit

修改成员信息


- **使用**:

```sh
x gt enterprise|ent member edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x gt enterprise member info

显示企业成员信息


- **使用**:

```sh
x gt enterprise|ent member info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x gt enterprise member rm

删除成员


- **使用**:

```sh
x gt enterprise|ent member rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x gt enterprise issue

企业 issue 管理


- **例子**:

罗列出 &lt;enterprise&gt; 企业中 &lt;username&gt; 作为负责人的待办状态 issue

```sh
x gt enterprise issue ls --enterprise <enterprise> --assignee <username>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt enterprise issue ls](#x-gt-enterprise-issue-ls) | 罗列企业 issue |
| [x gt enterprise issue info](#x-gt-enterprise-issue-info) | 获取企业 issue 详细信息 |


### x gt enterprise issue ls

罗列企业 issue


- **使用**:

```sh
x gt enterprise|ent issue ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | 企业空间地址 |
| `--direction` &lt;asc,desc&gt; | 排序方向 |
| `--sort` &lt;created,updated&gt; | 排序方式 |
| `--state` &lt;open,progressing,closed,rejected&gt; | issue 状态 |
| `--labels` &lt;label(separator ,)&gt; | 标签过滤 |
| `--milestone` &lt;id&gt; | 里程碑 ID |
| `--assignee` &lt;username&gt; | 负责人 |
| `--creator` &lt;username&gt; | 创建者 |
| `--program` &lt;project_name&gt; | 所属项目名称 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt enterprise issue info

获取企业 issue 详细信息


- **使用**:

```sh
x gt enterprise|ent issue info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 编号(区分大小写，无需添加 # 号) |
