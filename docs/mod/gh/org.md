---
url: /mod/gh/org.md
---
# x gh org

组织管理

## 例子

罗列当前用户参与的所有组织

```sh
x gh org ls
```

添加 &lt;user&gt; 成员到 &lt;org&gt; 中，并赋予管理员权限

```sh
x gh org membership add --org <org> --role admin <user>
```

用交互式 UI 列出 x-cmd 组织下所有公开的仓库

```sh
x gh org repo ls --type public x-cmd
```

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x gh org repo create <org_path>/<repo_name>
```

查看 x-cmd 组织中标签是 bug, 并且已经关闭的 issue

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh org ls](#x-gh-org-ls) | 罗列所有组织 |
| [x gh org info](#x-gh-org-info) | 显示组织信息 |
| [x gh org membership](#x-gh-org-membership) | 组织成员管理 |
| [x gh org repo](#x-gh-org-repo) | 组织仓库管理 |
| [x gh org issue](#x-gh-org-issue) | 罗列组织 issue |
| [x gh org apply](#x-gh-org-apply) | 通过声明配置来管理组织 |


### x gh org ls

罗列所有组织


- **例子**:

罗列当前用户参与的所有组织

```sh
x gh org ls
```

罗列 &lt;user&gt; 用户参与的所有组织

```sh
x gh org ls --user <user>
```

- **使用**:

```sh
x gh org ls
```

### x gh org info

显示组织信息


- **例子**:

查看 x-cmd 组织的信息

```sh
x gh org info x-cmd
```

- **使用**:

```sh
x gh org info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


### x gh org membership

组织成员管理


- **例子**:

用交互式 UI 列出所有组织成员

```sh
x gh org membership ls --org x-cmd
```

添加 &lt;user&gt; 成员到 &lt;org&gt; 中，并赋予管理员权限

```sh
x gh org membership add --org <org> --role admin <user>
```

删除 &lt;org&gt; 组织中的 &lt;user&gt; 成员

```sh
x gh org membership rm --org <org> <user>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gh org membership ls](#x-gh-org-membership-ls) | 开启交互式表格查看组织成员 |
| [x gh org membership ll](#x-gh-org-membership-ll) | 罗列组织成员 |
| [x gh org membership add](#x-gh-org-membership-add) | 添加组织成员 |
| [x gh org membership edit](#x-gh-org-membership-edit) | 更新组织成员身份角色 |
| [x gh org membership info](#x-gh-org-membership-info) | 显示团队成员信息 |
| [x gh org membership rm](#x-gh-org-membership-rm) | 删除组织成员 |


### x gh org membership ls

开启交互式表格查看组织成员


- **例子**:

用交互式 UI 列出 x-cmd 组织的所有成员

```sh
x gh org membership ls --org x-cmd
```

- **使用**:

```sh
x gh org membership|member ls
```

### x gh org membership ll

罗列组织成员


- **例子**:

用终端表格列出 x-cmd 组织的所有成员

```sh
x gh org membership ll --org x-cmd
```

- **使用**:

```sh
x gh org membership|member ll
```

### x gh org membership add

添加组织成员


- **例子**:

添加 &lt;user&gt; 成员到 &lt;org&gt; 中

```sh
x gh org membership add --org <org> <user>
```

添加 &lt;user&gt; 成员到 &lt;org&gt; 中，并赋予管理员权限

```sh
x gh org membership add --org <org> --role admin <user>
```

- **使用**:

```sh
x gh org membership|member add <#n> <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | 用户空间地址 |
| `#1` | 用户空间地址 |


### x gh org membership edit

更新组织成员身份角色


- **例子**:

修改 &lt;org&gt; 组织中的 &lt;user&gt; 成员为管理员权限

```sh
x gh org membership edit --org <org> --role admin <user>
```

- **使用**:

```sh
x gh org membership|member edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x gh org membership info

显示团队成员信息


- **例子**:

查看 &lt;org&gt; 组织中的 &lt;user&gt; 成员信息

```sh
x gh org membership info --org <org> <user>
```

- **使用**:

```sh
x gh org membership|member info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x gh org membership rm

删除组织成员


- **例子**:

删除 &lt;org&gt; 组织中的 &lt;user&gt; 成员

```sh
x gh org membership rm --org <org> <user>
```

- **使用**:

```sh
x gh org membership|member rm <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |
| `#n` | 用户空间地址 |


### x gh org repo

组织仓库管理


- **例子**:

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x gh org repo create <org_path>/<repo_name>
```

把 x-cmd 仓库改为私人仓库

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gh org repo ls](#x-gh-org-repo-ls) | 交互式表格显示组织仓库 |
| [x gh org repo ll](#x-gh-org-repo-ll) | 列出组织仓库 |
| [x gh org repo create](#x-gh-org-repo-create) | 创建组织仓库 |
| [x gh org repo edit](#x-gh-org-repo-edit) | 修改组织仓库信息 |


### x gh org repo ls

交互式表格显示组织仓库



::: tip `--type` 过滤返回指定存储库的类型:
* forks: 返回拷贝类型仓库
* sources: 返回除拷贝类型的自建源仓库
* member: 返回作为成员的仓库
:::


- **例子**:

用交互式 UI 列出 x-cmd 组织下所有公开的仓库

```sh
x gh org repo ls --type public x-cmd
```

- **使用**:

```sh
x gh org repo ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


### x gh org repo ll

列出组织仓库



::: tip `--type` 过滤返回指定存储库的类型:
* forks: 返回拷贝类型仓库
* sources: 返回除拷贝类型的自建源仓库
* member: 返回作为成员的仓库
:::


- **例子**:

用终端表格列出 x-cmd 组织下所有公开的仓库

```sh
x gh org repo ll --type public x-cmd
```

- **使用**:

```sh
x gh org repo ll <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


### x gh org repo create

创建组织仓库


- **例子**:

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x gh org repo create <org_path>/<repo_name>
```

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x gh org repo create --org <org_path> <repo_name>
```

- **使用**:

```sh
x gh org repo create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名称 |


### x gh org repo edit

修改组织仓库信息


- **例子**:

把 x-cmd 仓库改为私人仓库

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

把 x-cmd 仓库重命名为 myrepo

```sh
x gh org repo edit --name myrepo x-cmd/x-cmd
```

- **使用**:

```sh
x gh org repo edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |


### x gh org issue

罗列组织 issue


- **例子**:

列出 x-cmd 组织下的 issue

```sh
x gh org issue --org x-cmd
```

查看 x-cmd 组织中标签是 bug, 并且已经关闭的 issue

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

- **使用**:

```sh
x gh org issue
```

### x gh org apply

通过声明配置来管理组织


- **例子**:

使用 org.yml 声明配置管理组织

```sh
x gh org apply ./org.yml
```

使用 org.yml 声明配置管理组织, 并将配置中的别名用户 'bot' 替换为 'x-cmd-bot'

```sh
x gh org apply ./org.yml bot=x-cmd-bot
```

使用标准输入流配置数据管理组织

```sh
cat ./org.yml | x gh org apply -
```

- **使用**:

```sh
x gh org apply <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 声明式配置文件路径(yml, json), stdin '-' |
| `#n` | 别名替换列表 |
