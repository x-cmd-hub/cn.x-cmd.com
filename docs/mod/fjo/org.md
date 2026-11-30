---
url: /mod/fjo/org.md
---
# x fjo org

组织管理

## 例子

罗列当前用户参与的所有组织

```sh
x fjo org ls
```

用交互式 UI 列出所有组织成员

```sh
x fjo org membership ls --org x-cmd
```

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x fjo org repo create <org_path>/<repo_name>
```

用交互式 UI 列出 x-cmd 组织下所有的仓库

```sh
x fjo org repo ls x-cmd
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x fjo org ls](#x-fjo-org-ls) | 罗列所有组织 |
| [x fjo org info](#x-fjo-org-info) | 显示组织信息 |
| [x fjo org member](#x-fjo-org-member) | 组织成员管理 |
| [x fjo org repo](#x-fjo-org-repo) | 组织仓库管理 |


### x fjo org ls

罗列所有组织


- **例子**:

罗列当前用户参与的所有组织

```sh
x fjo org ls
```

罗列 &lt;user&gt; 用户参与的所有组织

```sh
x fjo org ls --user <user>
```

- **使用**:

```sh
x fjo org ls
```

### x fjo org info

显示组织信息


- **例子**:

列出 x-cmd 组织的详细信息

```sh
x fjo org info x-cmd
```

- **使用**:

```sh
x fjo org info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


### x fjo org member

组织成员管理


- **例子**:

用交互式 UI 列出所有组织成员

```sh
x fjo org membership ls --org x-cmd
```

删除 &lt;org&gt; 组织中的 &lt;user&gt; 成员

```sh
x fjo org membership rm --org <org> <user>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x fjo org member ls](#x-fjo-org-member-ls) | 交互式表格显示组织成员关系 |
| [x fjo org member ll](#x-fjo-org-member-ll) | 罗列组织成员 |
| [x fjo org member rm](#x-fjo-org-member-rm) | 删除组织成员 |


### x fjo org member ls

交互式表格显示组织成员关系


- **例子**:

用交互式 UI 列出 x-cmd 组织的所有成员

```sh
x fjo org membership ls --org x-cmd
```

- **使用**:

```sh
x fjo org member|membership ls
```

### x fjo org member ll

罗列组织成员


- **例子**:

用终端表格列出 x-cmd 组织的所有成员

```sh
x fjo org membership ll --org x-cmd
```

- **使用**:

```sh
x fjo org member|membership ll
```

### x fjo org member rm

删除组织成员


- **例子**:

删除 &lt;org&gt; 组织中的 &lt;user&gt; 成员

```sh
x fjo org membership rm --org <org> <user>
```

- **使用**:

```sh
x fjo org member|membership rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x fjo org repo

组织仓库管理


- **例子**:

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x fjo org repo create <org_path>/<repo_name>
```

把 x-cmd 仓库改为私人仓库

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x fjo org repo ls](#x-fjo-org-repo-ls) | 交互式表格显示组织仓库 |
| [x fjo org repo ll](#x-fjo-org-repo-ll) | 罗列组织仓库列表 |
| [x fjo org repo create](#x-fjo-org-repo-create) | 创建组织仓库 |
| [x fjo org repo edit](#x-fjo-org-repo-edit) | 修改组织仓库信息 |


### x fjo org repo ls

交互式表格显示组织仓库


- **例子**:

用交互式 UI 列出 x-cmd 组织下所有的仓库

```sh
x fjo org repo ls x-cmd
```

- **使用**:

```sh
x fjo org repo ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


### x fjo org repo ll

罗列组织仓库列表


- **例子**:

用终端表格列出 x-cmd 组织下所有的仓库

```sh
x fjo org repo ll x-cmd
```

- **使用**:

```sh
x fjo org repo ll <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


### x fjo org repo create

创建组织仓库


- **例子**:

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x fjo org repo create <org_path>/<repo_name>
```

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x fjo org repo create --org <org_path> <repo_name>
```

- **使用**:

```sh
x fjo org repo create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名称 |


### x fjo org repo edit

修改组织仓库信息


- **例子**:

把 x-cmd 仓库改为私人仓库

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

把 x-cmd 仓库重命名为 myrepo

```sh
x fjo org repo edit --name myrepo x-cmd/x-cmd
```

- **使用**:

```sh
x fjo org repo edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
