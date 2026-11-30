---
url: /mod/gt/repo.md
---
# x gt repo

仓库管理

## 例子

罗列输出当前用户仓库

```sh
x gt repo ll
```

开启交互式表格查看当前用户仓库

```sh
x gt repo ls
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt repo ls](#x-gt-repo-ls) | 交互式表格显示所属地址仓库 |
| [x gt repo browse](#x-gt-repo-browse) | 使用浏览器打开仓库 |
| [x gt repo ll](#x-gt-repo-ll) | 罗列仓库 |
| [x gt repo create](#x-gt-repo-create) | 创建仓库 |
| [x gt repo edit](#x-gt-repo-edit) | 修改仓库信息 |
| [x gt repo rename](#x-gt-repo-rename) | 重命名仓库 |
| [x gt repo info](#x-gt-repo-info) | 显示仓库信息 |
| [x gt repo rm](#x-gt-repo-rm) | 删除仓库 |
| [x gt repo clear](#x-gt-repo-clear) | 清空仓库 |
| [x gt repo cl](#x-gt-repo-cl) | 克隆 Gitee 仓库 |
| [x gt repo fork](#x-gt-repo-fork) | 复刻 Gitee 仓库 |
| [x gt repo apply](#x-gt-repo-apply) | 通过声明配置管理仓库 |
| [x gt repo collaborator](/mod/gt/repo-collaborator.md) | 仓库成员管理 |
| [x gt repo pr](/mod/gt/repo-pr.md) | 仓库 pull request 管理 |
| [x gt repo issue](/mod/gt/repo-issue.md) | 仓库 issue 管理 |
| [x gt repo tag](/mod/gt/repo-tag.md) | 仓库标签管理 |
| [x gt repo push](/mod/gt/repo-push.md) | 仓库推送规则管理 |
| [x gt repo hook](/mod/gt/repo-hook.md) | 仓库钩子管理 |
| [x gt repo page](/mod/gt/repo-page.md) | 仓库 pages 服务管理 |
| [x gt repo commit](/mod/gt/repo-commit.md) | 仓库提交管理 |
| [x gt repo branch](/mod/gt/repo-branch.md) | 仓库分支管理 |
| [x gt repo release](/mod/gt/repo-release.md) | 仓库发布管理 |


### x gt repo ls

交互式表格显示所属地址仓库



`x gt repo ls` 是一个多命令复合命令, 旨在方便快速使用
    * `x gt user repo ls`
    * `x gt org repo ls`
    * `x gt enterprise repo ls`



如果你需要更多控制指令, 请使用他们


- **例子**:

开启交互式表格查看当前用户仓库

```sh
x gt repo ls
```

开启交互式表格查看组织仓库

```sh
x gt repo ls <org_path>
```

- **使用**:

```sh
x gt repo ls [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 所属空间地址 (默认所属空间地址: 当前用户空间地址) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |


### x gt repo browse

使用浏览器打开仓库



::: tip 设置环境变量 `BROWSER` 可以指定使用浏览器打开
`BROWSER="open -a '/Applications/Google Chrome.app'"`
:::


- **使用**:

```sh
x gt repo browse|b <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


### x gt repo ll

罗列仓库



`x gt repo ls` 是一个多命令复合命令, 旨在方便快速使用
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`

如果你需要更多控制指令或者编写脚本, 请使用他们


- **例子**:

罗列输出当前用户仓库

```sh
x gt repo ls
```

以列表的形式输出组织仓库

```sh
x gt repo ls <org_path>
```

- **使用**:

```sh
x gt repo ll [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 所属空间地址 (默认所属空间地址: 当前用户空间地址) |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo create

创建仓库



`x gt repo create` 是一个多命令复合命令, 旨在方便快速使用
* `x gt user repo create`
* `x gt org repo create`
* `x gt enterprise repo create`

如果你需要更多控制指令或者编写脚本, 请使用他们


- **例子**:

为当前用户创建 &lt;repo_name&gt; 的仓库

```sh
x gt repo create <repo_name>
```

为&lt;org_path&gt;组织创建 &lt;repo_name&gt; 的仓库

```sh
x gt repo create <org_path>/<repo_name>
```

- **使用**:

```sh
x gt repo create [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--access` &lt;private,public&gt; | 仓库访问权 |
| `-p`, `--path` &lt;path&gt; | 仓库路径 |
| `--description` &lt;desc&gt; | 仓库描述 |
| `--homepage` &lt;url&gt; | 仓库主页 |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore 模版 |
| `--license_template` &lt;license_name&gt; | License 模版 |
| `--no_issue` | 不允许提 issue |
| `--no_wiki` | 不提供 Wiki |
| `--no_comment` | 不允许用户对仓库进行评论 |
| `--auto_init` | 用 README 初始化仓库 |


### x gt repo edit

修改仓库信息


- **例子**:

把 x-cmd 仓库改为私人仓库

```sh
x gt repo edit --access private user/x-cmd
```

把 x-cmd 仓库重命名为 myrepo

```sh
x gt repo edit --name myrepo user/x-cmd
```

把 x-cmd 仓库的默认分支切换成 main， 并关闭仓库的issue 提交功能

```sh
x gt repo edit --default_branch main --no_issues user/x-cmd
```

- **使用**:

```sh
x gt repo edit|ed [FLAGS] <#1>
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


### x gt repo rename

重命名仓库


- **使用**:

```sh
x gt repo rename [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库重命名 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--yes`, `-y` | 忽略命令行重命名拦截提示 |


### x gt repo info

显示仓库信息


- **使用**:

```sh
x gt repo info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo rm

删除仓库


- **使用**:

```sh
x gt repo rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--yes`, `-y` | 忽略命令行删除拦截提示 |


### x gt repo clear

清空仓库


- **使用**:

```sh
x gt repo clear [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--yes`, `-y` | 忽略命令行删除拦截提示 |


### x gt repo cl

克隆 Gitee 仓库


- **使用**:

```sh
x gt repo cl|clone <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `#2` | 目录 |


### x gt repo fork

复刻 Gitee 仓库


- **例子**:

复制 &lt;owner/repo&gt; 仓库到当前用户仓库中

```sh
x gt repo fork <owner/repo>
```

- **使用**:

```sh
x gt repo fork [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标仓库 &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 复制仓库到组织 |
| `-p`, `--path` &lt;path&gt; | fork 后仓库地址. (默认 源仓库地址) |
| `--name` &lt;name&gt; | fork 后仓库名称. (默认 源仓库名称) |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo apply

通过声明配置管理仓库


- **例子**:

使用 repo.yml 声明配置管理仓库

```sh
x gt repo apply ./repo.yml
```

使用 repo.yml 声明配置管理仓库, 并将配置中的用户 'bot' 别名为 'x-cmd-bot'

```sh
x gt repo apply ./repo.yml bot=x-cmd-bot
```

使用标准输入流配置数据管理仓库

```sh
cat ./repo.yml | x gt repo apply -
```

- **使用**:

```sh
x gt repo apply <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 声明式配置文件路径(yml, json), stdin '-' |
| `#n` | 别名列表 |
