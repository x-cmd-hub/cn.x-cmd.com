---
url: /mod/gh/repo.md
---
# x gh repo

仓库管理

## 例子

罗列输出当前用户仓库

```sh
x gh repo ls
```

开启交互式表格查看当前用户仓库

```sh
x gh repo app
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh repo ls](#x-gh-repo-ls) | 交互式表格显示所属地址仓库 |
| [x gh repo ll](#x-gh-repo-ll) | 罗列仓库 |
| [x gh repo info](#x-gh-repo-info) | 显示仓库信息 |
| [x gh repo create](#x-gh-repo-create) | 创建仓库 |
| [x gh repo edit](#x-gh-repo-edit) | 修改仓库信息 |
| [x gh repo rename](#x-gh-repo-rename) | 重命名仓库 |
| [x gh repo rm](#x-gh-repo-rm) | 删除仓库 |
| [x gh repo browse](#x-gh-repo-browse) | 使用浏览器打开仓库 |
| [x gh repo cl](#x-gh-repo-cl) | 克隆 GitHub 仓库 |
| [x gh repo fork](#x-gh-repo-fork) | 复刻 GitHub 仓库 |
| [x gh repo download](#x-gh-repo-download) | 下载 GitHub 仓库源码快照 |
| [x gh repo apply](#x-gh-repo-apply) | 通过声明配置管理仓库 |
| [x gh repo team](#x-gh-repo-team) | 罗列仓库的团队列表 |
| [x gh repo collaborator](/mod/gh/repo-collaborator.md) | 仓库成员管理 |
| [x gh repo file](/mod/gh/repo-file.md) | 仓库文件管理 |
| [x gh repo pr](/mod/gh/repo-pr.md) | 仓库 pull request 管理 |
| [x gh repo hook](/mod/gh/repo-hook.md) | 仓库钩子管理 |
| [x gh repo branch](/mod/gh/repo-branch.md) | 仓库分支管理 |
| [x gh repo tag](/mod/gh/repo-tag.md) | 仓库标签管理 |
| [x gh repo release](/mod/gh/repo-release.md) | 仓库发布管理 |
| [x gh repo label](/mod/gh/repo-label.md) | 仓库 issue 标签管理 |
| [x gh repo topic](/mod/gh/repo-topic.md) | 仓库的主题分类管理 |


### x gh repo ls

交互式表格显示所属地址仓库



`x gh repo ls` 是一个多命令复合命令, 旨在方便快速使用
* `x gh user repo ls`
* `x gh org repo ls`



如果你需要更多控制指令, 请使用他们


- **例子**:

开启交互式表格查看当前用户仓库

```sh
x gh repo ls
```

开启交互式表格查看组织仓库

```sh
x gh repo ls <org_path>
```

用交互式 UI 列出当前所有公开仓库

```sh
x gh repo ls --type public
```

用交互式 UI, 根据创建时间，列出当前所有公开仓库

```sh
x gh repo ls --type public --sort created
```

- **使用**:

```sh
x gh repo ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 所属地址 |


### x gh repo ll

罗列仓库



`x gh repo ll` 是一个多命令复合命令, 旨在方便快速使用
* `x gh user repo ll`
* `x gh org  repo ll`

如果你需要更多控制指令或者编写脚本, 请使用他们


- **例子**:

以列表的形式输出当前用户仓库

```sh
x gh repo ll
```

以列表的形式输出组织仓库

```sh
x gh repo ll <org_path>
```

用终端表格, 列出当前所有公开仓库

```sh
x gh repo ll --type public
```

用终端表格, 根据创建时间，列出当前所有公开仓库

```sh
x gh repo ll --type public --sort created
```

- **使用**:

```sh
x gh repo ll <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 所属地址 |


### x gh repo info

显示仓库信息


- **例子**:

查看 x-cmd 仓库的信息

```sh
x gh repo info x-cmd/x-cmd
```

- **使用**:

```sh
x gh repo info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


### x gh repo create

创建仓库



`x gh repo create` 是一个多命令复合命令, 旨在方便快速使用
* `x gh user repo create`
* `x gh org repo create`

如果你需要更多控制指令或者编写脚本, 请使用他们


- **例子**:

创建一个名为 x-cmd 的公开仓库

```sh
x gh repo create --access public x-cmd
```

创建一个 license 为 BSD-2-Clause, 仓库描述为 "it is my repo" 的, 仓库名为 x-cmd 的仓库

```sh
x gh repo create --license_template BSD-2-Clause --description "it is my repo" x-cmd
```

- **使用**:

```sh
x gh repo create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


### x gh repo edit

修改仓库信息


- **例子**:

把 x-cmd 仓库改为私人仓库

```sh
x gh repo edit --access private user/x-cmd
```

把 x-cmd 仓库重命名为 myrepo

```sh
x gh repo edit --name myrepo user/x-cmd
```

把 x-cmd 仓库的默认分支切换成 main， 并关闭仓库的issue 提交功能

```sh
x gh repo edit --default_branch main --no_issues user/x-cmd
```

- **使用**:

```sh
x gh repo edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


### x gh repo rename

重命名仓库


- **例子**:

重命名仓库 &lt;owner&gt;/&lt;old_name&gt; =&gt; &lt;new_name&gt;

```sh
x gh repo rename -r <owner>/<old_name> <new_name>
```

- **使用**:

```sh
x gh repo rename <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库重命名 |


### x gh repo rm

删除仓库


- **例子**:

删除 &lt;owner&gt;/&lt;repo&gt; 仓库

```sh
x gh repo rm <owner>/<repo>
```

- **使用**:

```sh
x gh repo rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


### x gh repo browse

使用浏览器打开仓库


- **使用**:

```sh
x gh repo browse|b <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


### x gh repo cl

克隆 GitHub 仓库


- **使用**:

```sh
x gh repo cl|clone <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `#2` | 目录 |


### x gh repo fork

复刻 GitHub 仓库


- **例子**:

复制 &lt;owner/repo&gt; 仓库到当前用户仓库中

```sh
x gh repo fork <owner/repo>
```

- **使用**:

```sh
x gh repo fork <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标仓库 &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


### x gh repo download

下载 GitHub 仓库源码快照


- **例子**:

下载 &lt;owner&gt;/&lt;repo&gt; 仓库默认分支的 tar 压缩包快照于当前目录

```sh
x gh repo download <owner>/<repo>
```

下载 &lt;owner&gt;/&lt;repo&gt; 仓库并指定的提交指针 &lt;commit SHA&#124;branch&#124;tag&gt; 的 zip 压缩包快照于当前目录

```sh
x gh repo download <owner>/<repo>@<git_ref> ./<repo>.zip
```

下载 &lt;owner&gt;/&lt;repo&gt; 仓库并解压仓库文件到 &lt;dir&gt; 目录路径

```sh
x gh repo download <owner>/<repo> ./<dir>
```

- **使用**:

```sh
x gh repo download <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; (默认分支) 或 &lt;所属空间地址&gt;/&lt;仓库地址&gt;@&lt;提交对象的指针&gt; |
| `#2` | .tar.gz 或 .zip 压缩包文件路径 或 解压仓库文件到指定目录路径 |


### x gh repo apply

通过声明配置管理仓库


- **例子**:

使用 repo.yml 声明配置管理仓库

```sh
x gh repo apply ./repo.yml
```

使用 repo.yml 声明配置管理仓库, 并将配置中的别名用户 'bot' 替换为 'x-cmd-bot'

```sh
x gh repo apply ./repo.yml bot=x-cmd-bot
```

使用标准输入流配置数据管理仓库

```sh
cat ./repo.yml | x gh repo apply -
```

- **使用**:

```sh
x gh repo apply <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 声明式配置文件路径(yml, json), stdin '-' |
| `#n` | 别名替换列表 |


### x gh repo team

罗列仓库的团队列表


- **使用**:

```sh
x gh repo team
```