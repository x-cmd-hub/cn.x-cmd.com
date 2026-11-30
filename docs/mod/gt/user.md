---
url: /mod/gt/user.md
---
# x gt user

用户管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt user info](#x-gt-user-info) | 输出用户信息 |
| [x gt user email](#x-gt-user-email) | 罗列当前用户邮件列表 |
| [x gt user issue](#x-gt-user-issue) | 罗列当前用户 issue |
| [x gt user ssh](#x-gt-user-ssh) | 用户公钥管理 |
| [x gt user repo](#x-gt-user-repo) | 用户仓库管理 |


### x gt user info

输出用户信息


- **例子**:

输出当前用户的信息

```sh
x gt user info
```

输出 &lt;username&gt; 用户公开的信息

```sh
x gt user info <username>
```

- **使用**:

```sh
x gt user info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt user email

罗列当前用户邮件列表


- **使用**:

```sh
x gt user email [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt user issue

罗列当前用户 issue


- **使用**:

```sh
x gt user issue [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--filter` &lt;assigned,created,all&gt; | issue 筛选 |
| `--state` &lt;state&gt; | issue 状态 |
| `--direction` &lt;desc,asc&gt; | 排序方向 |
| `--labels` &lt;labels(separator ,)&gt; | 标签过滤 |
| `--since` &lt;ISO 8601&gt; | 起始的更新时间 |
| `--schedule` &lt;ISO 8601&gt; | 计划开始日期 |
| `--deadline` &lt;ISO 8601&gt; | 计划截止日期 |
| `--created_at` &lt;ISO 8601&gt; | issue 创建时间 |
| `--finished_at` &lt;ISO 8601&gt; | issue 完成时间 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt user ssh

用户公钥管理


- **例子**:

罗列当前用户 SSH 公钥

```sh
x gt user ssh ls
```

使用标准输入流创建 Gitee SSH 公钥

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt user ssh ls](#x-gt-user-ssh-ls) | 罗列用户 SSH 公钥 |
| [x gt user ssh create](#x-gt-user-ssh-create) | 创建 SSH 公钥给当前用户 |
| [x gt user ssh info](#x-gt-user-ssh-info) | 输出当前用户公钥详细信息 |
| [x gt user ssh rm](#x-gt-user-ssh-rm) | 移除 SSH 公钥 |


### x gt user ssh ls

罗列用户 SSH 公钥


- **使用**:

```sh
x gt user ssh ls [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 指定用户名. 默认为当前用户 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x gt user ssh create

创建 SSH 公钥给当前用户


- **例子**:

为当前用户创建 &lt;title&gt; 描述信息的 SSH 公钥

```sh
x gt user ssh create --title <title> "ssh-rsa ..."
```

使用标准输入流创建 Gitee SSH 公钥

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **使用**:

```sh
x gt user ssh create [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 公钥, stdin '-' |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--title` &lt;title&gt; | 公钥描述名称. 默认为当前公钥前缀 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt user ssh info

输出当前用户公钥详细信息


- **使用**:

```sh
x gt user ssh info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 公钥ID (可通过 `x gt user ssh ls` 获取) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt user ssh rm

移除 SSH 公钥


- **使用**:

```sh
x gt user ssh rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 公钥ID (可通过 `x gt user ssh ls` 获取) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--yes`, `-y` | 忽略命令行删除拦截提示 |


### x gt user repo

用户仓库管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt user repo ll](#x-gt-user-repo-ll) | 罗列用户仓库 |
| [x gt user repo ls](#x-gt-user-repo-ls) | 开启交互式表格查看用户仓库 |
| [x gt user repo create](#x-gt-user-repo-create) | 创建当前用户仓库 |


### x gt user repo ll

罗列用户仓库


- **例子**:

罗列当前用户授权仓库

```sh
x gt user repo ls
```

罗列 &lt;username&gt; 用户仓库

```sh
x gt user repo ls <username>
```

- **使用**:

```sh
x gt user repo ll [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | 仓库类型过滤 |
| `--affiliation` &lt;owner,organization_member...&gt; | 用户仓库关系过滤 |
| `--direction` &lt;direction_way&gt; | 排序方向 |
| `--sort` &lt;sort_way&gt; | 排序方式 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x gt user repo ls

开启交互式表格查看用户仓库


- **例子**:

开启交互式表格查看当前用户仓库

```sh
x gt user repo ls
```

开启交互式表格查看 &lt;username&gt; 用户仓库

```sh
x gt user repo ls <username>
```

- **使用**:

```sh
x gt user repo ls [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | 仓库类型过滤 |
| `--affiliation` &lt;owner,organization_member...&gt; | 用户仓库关系过滤 |
| `--direction` &lt;direction_way&gt; | 排序方向 |
| `--sort` &lt;sort_way&gt; | 排序方式 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |


### x gt user repo create

创建当前用户仓库


- **使用**:

```sh
x gt user repo create [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--access` &lt;private,public&gt; | 仓库访问权限 |
| `-p`, `--path` &lt;path&gt; | 仓库路径 |
| `--description` &lt;desc&gt; | 仓库描述 |
| `--homepage` &lt;url&gt; | 仓库主页 |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore 模版 |
| `--license_template` &lt;license_name&gt; | License 模版 |
| `--no_issue` | 不允许提 issue |
| `--no_wiki` | 不提供 Wiki |
| `--no_comment` | 不允许用户对仓库进行评论 |
| `--auto_init` | 用 README 初始化仓库 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
