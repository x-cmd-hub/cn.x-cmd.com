---
url: /mod/gt/org.md
---
# x gt org

组织管理

## 例子

罗列当前用户参与的所有组织

```sh
x gt org ls
```

添加 &lt;user&gt; 成员到 &lt;org&gt; 中，并赋予管理员权限

```sh
x gt org membership add --org <org> --role admin <user>
```

用交互式 UI 列出 x-cmd 组织下所有公开的仓库

```sh
x gt org repo ls --type public x-cmd
```

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x gt org repo create <org_path>/<repo_name>
```

查看 x-cmd 组织中标签是 bug, 并且已经关闭的 issue

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt org ls](#x-gt-org-ls) | 罗列所有组织 |
| [x gt org info](#x-gt-org-info) | 显示组织信息 |
| [x gt org create](#x-gt-org-create) | 创建组织 |
| [x gt org membership](#x-gt-org-membership) | 组织成员管理 |
| [x gt org repo](#x-gt-org-repo) | 组织仓库管理 |
| [x gt org issue](#x-gt-org-issue) | 罗列组织 issue |
| [x gt org apply](#x-gt-org-apply) | 通过声明配置来管理组织 |


### x gt org ls

罗列所有组织


- **例子**:

罗列当前用户参与的所有组织

```sh
x gt org ls
```

- **使用**:

```sh
x gt org ls
```

### x gt org info

显示组织信息


- **例子**:

查看 x-cmd 组织的信息

```sh
x gt org info x-cmd
```

- **使用**:

```sh
x gt org info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


### x gt org create

创建组织


- **例子**:

创建一个名为 &lt;org&gt; 的组织

```sh
x gt org create <org>
```

- **使用**:

```sh
x gt org create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织名称 |


### x gt org membership

组织成员管理


- **例子**:

用交互式 UI 列出所有组织成员

```sh
x gt org membership ls --org x-cmd
```

添加 &lt;user&gt; 成员到 &lt;org&gt; 中，并赋予管理员权限

```sh
x gt org membership add --org <org> --role admin <user>
```

删除 &lt;org&gt; 组织中的 &lt;user&gt; 成员

```sh
x gt org membership rm --org <org> <user>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt org membership ls](#x-gt-org-membership-ls) | 开启交互式表格查看组织成员 |
| [x gt org membership ll](#x-gt-org-membership-ll) | 罗列组织成员 |
| [x gt org membership info](#x-gt-org-membership-info) | 显示团队成员信息 |
| [x gt org membership add](#x-gt-org-membership-add) | 添加组织成员 |
| [x gt org membership edit](#x-gt-org-membership-edit) | 更新组织成员身份角色 |
| [x gt org membership rm](#x-gt-org-membership-rm) | 删除组织成员 |


### x gt org membership ls

开启交互式表格查看组织成员


- **例子**:

用交互式 UI 列出 x-cmd 组织的所有成员

```sh
x gt org membership ls --org x-cmd
```

- **使用**:

```sh
x gt org membership|member ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 组织空间地址 |
| `--role` &lt;all,member,admin"&gt; | 成员角色过滤 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x gt org membership ll

罗列组织成员


- **例子**:

用终端表格列出 x-cmd 组织的所有成员

```sh
x gt org membership ll --org x-cmd
```

- **使用**:

```sh
x gt org membership|member ll [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 组织空间地址 |
| `--role` &lt;all,member,admin"&gt; | 成员角色过滤 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x gt org membership info

显示团队成员信息


- **例子**:

查看 &lt;org&gt; 组织中的 &lt;user&gt; 成员信息

```sh
x gt org membership info --org <org> <user>
```

- **使用**:

```sh
x gt org membership|member info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x gt org membership add

添加组织成员


- **例子**:

添加 &lt;user&gt; 成员到 &lt;org&gt; 中

```sh
x gt org membership add --org <org> <user>
```

添加 &lt;user&gt; 成员到 &lt;org&gt; 中，并赋予管理员权限

```sh
x gt org membership add --org <org> --role admin <user>
```

- **使用**:

```sh
x gt org membership|member add <#n> <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` |  |
| `#1` | 用户空间地址 |


### x gt org membership edit

更新组织成员身份角色


- **例子**:

修改 &lt;org&gt; 组织中的 &lt;user&gt; 成员为管理员权限

```sh
x gt org membership edit --org <org> --role admin <user>
```

- **使用**:

```sh
x gt org membership|member edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x gt org membership rm

删除组织成员


- **例子**:

删除 &lt;org&gt; 组织中的 &lt;user&gt; 成员

```sh
x gt org membership rm --org <org> <user>
```

- **使用**:

```sh
x gt org membership|member rm <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |
| `#n` |  |


### x gt org repo

组织仓库管理


- **例子**:

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x gt org repo create <org_path>/<repo_name>
```

把 x-cmd 仓库改为私人仓库

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt org repo ls](#x-gt-org-repo-ls) | 交互式表格显示组织仓库 |
| [x gt org repo ll](#x-gt-org-repo-ll) | 列出组织仓库 |
| [x gt org repo create](#x-gt-org-repo-create) | 创建组织仓库 |
| [x gt org repo edit](#x-gt-org-repo-edit) | 修改组织仓库信息 |


### x gt org repo ls

交互式表格显示组织仓库


- **例子**:

用交互式 UI 列出 x-cmd 组织下所有公开的仓库

```sh
x gt org repo ls --type public x-cmd
```

- **使用**:

```sh
x gt org repo ls [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | 仓库类型过滤 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt org repo ll

列出组织仓库


- **例子**:

用终端表格列出 x-cmd 组织下所有公开的仓库

```sh
x gt org repo ll --type public x-cmd
```

- **使用**:

```sh
x gt org repo ll [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | 仓库类型过滤 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt org repo create

创建组织仓库


- **例子**:

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x gt org repo create <org_path>/<repo_name>
```

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x gt org repo create --org <org_path> <repo_name>
```

- **使用**:

```sh
x gt org repo create [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 组织空间路径 |
| `-p`, `--path` &lt;path&gt; | 仓库路径 |
| `--description` &lt;desc&gt; | 仓库描述 |
| `--homepage` &lt;url&gt; | 仓库主页 |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore模版 |
| `--license_template` &lt;license_name&gt; | License 模版 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--no_issue` | 不允许提 issue |
| `--no_wiki` | 不提供 Wiki |
| `--no_comment` | 不允许用户对仓库进行评论 |
| `--auto_init` | 用 README 初始化仓库 |


### x gt org repo edit

修改组织仓库信息


- **例子**:

把 x-cmd 仓库改为私人仓库

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

把 x-cmd 仓库重命名为 myrepo

```sh
x gt org repo edit --name myrepo x-cmd/x-cmd
```

- **使用**:

```sh
x gt org repo edit|ed [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--name` &lt;rename&gt; | 仓库重命名 |
| `--access` &lt;private,public&gt; | 仓库访问权限 |
| `-p`, `--path` &lt;path&gt; | 仓库路径 |
| `--description` &lt;desc&gt; | 仓库描述 |
| `--homepage` &lt;url&gt; | 仓库主页 |
| `--default_branch` &lt;branch_name&gt; | 仓库默认分支 |
| `--default_merge_method` &lt;way&gt; | 默认合并 Pull Request 的方式 |
| `--no_issue` | 不允许提 issue |
| `--no_wiki` | 不提供 Wiki |
| `--no_comment` | 不允许用户对仓库进行评论 |
| `--no_security_hole` | 不公开 issue(可见仓库成员, 企业成员) |
| `--no_pull_requests` | 不接受合并请求 |
| `--no_online_edit` | 不允许在线编辑 |
| `--no_lightweight_pr` | 不接受轻量级 pull request |
| `--yes`, `-y` | 忽略命令行更换私有访问拦截提示 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt org issue

罗列组织 issue


- **例子**:

列出 x-cmd 组织下的 issue

```sh
x gt org issue --org x-cmd
```

查看 x-cmd 组织中标签是 bug, 并且已经关闭的 issue

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

- **使用**:

```sh
x gt org issue [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 组织路径 |
| `--direction` &lt;asc,desc&gt; | 排序方向 |
| `--sort` &lt;created,updated&gt; | 排序方式 |
| `--state` &lt;open,progressing,closed,rejected&gt; | issue 状态 |
| `--filter` &lt;assigned,created,all&gt; | issue 筛选 |
| `--labels` &lt;label(separator ,)&gt; | 标签过滤 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt org apply

通过声明配置来管理组织


- **例子**:

使用 org.yml 声明配置管理组织

```sh
x gt org apply ./org.yml
```

使用 org.yml 声明配置管理组织, 并将配置中的用户 'bot' 别名为 'x-cmd-bot'

```sh
x gt org apply ./org.yml bot=x-cmd-bot
```

使用标准输入流配置数据管理组织

```sh
cat ./org.yml | x gt org apply -
```

- **使用**:

```sh
x gt org apply <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 声明式配置文件路径(yml, json), stdin '-' |
| `#n` | 别名列表 |
