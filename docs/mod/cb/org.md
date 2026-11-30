---
url: /mod/cb/org.md
---
# x cb org

组织管理

## 例子

罗列当前用户参与的所有组织

```sh
x cb org ls
```

用交互式 UI 列出所有组织成员

```sh
x cb org membership ls --org x-cmd
```

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x cb org repo create <org_path>/<repo_name>
```

用交互式 UI 列出 x-cmd 组织下所有的仓库

```sh
x cb org repo ls x-cmd
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cb org ls](#x-cb-org-ls) | 罗列所有组织 |
| [x cb org info](#x-cb-org-info) | 显示组织信息 |
| [x cb org member](#x-cb-org-member) | 组织成员管理 |
| [x cb org repo](#x-cb-org-repo) | 组织仓库管理 |


### x cb org ls

罗列所有组织


- **例子**:

罗列当前用户参与的所有组织

```sh
x cb org ls
```

罗列 &lt;user&gt; 用户参与的所有组织

```sh
x cb org ls --user <user>
```

- **使用**:

```sh
x cb org ls
```

### x cb org info

显示组织信息


- **例子**:

列出 x-cmd 组织的详细信息

```sh
x cb org info x-cmd
```

- **使用**:

```sh
x cb org info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


### x cb org member

组织成员管理


- **例子**:

用交互式 UI 列出所有组织成员

```sh
x cb org membership ls --org x-cmd
```

删除 &lt;org&gt; 组织中的 &lt;user&gt; 成员

```sh
x cb org membership rm --org <org> <user>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x cb org member ls](#x-cb-org-member-ls) | 交互式表格显示组织成员关系 |
| [x cb org member ll](#x-cb-org-member-ll) | 罗列组织成员 |
| [x cb org member rm](#x-cb-org-member-rm) | 删除组织成员 |


### x cb org member ls

交互式表格显示组织成员关系


- **例子**:

用交互式 UI 列出 x-cmd 组织的所有成员

```sh
x cb org membership ls --org x-cmd
```

- **使用**:

```sh
x cb org member|membership ls
```

### x cb org member ll

罗列组织成员


- **例子**:

用终端表格列出 x-cmd 组织的所有成员

```sh
x fjo org membership ll --org x-cmd
```

- **使用**:

```sh
x cb org member|membership ll
```

### x cb org member rm

删除组织成员


- **例子**:

删除 &lt;org&gt; 组织中的 &lt;user&gt; 成员

```sh
x cb org membership rm --org <org> <user>
```

- **使用**:

```sh
x cb org member|membership rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x cb org repo

组织仓库管理


- **例子**:

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x cb org repo create <org_path>/<repo_name>
```

把 x-cmd 仓库改为私人仓库

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x cb org repo ls](#x-cb-org-repo-ls) | 交互式表格显示组织仓库 |
| [x cb org repo ll](#x-cb-org-repo-ll) | 罗列组织仓库列表 |
| [x cb org repo create](#x-cb-org-repo-create) | 创建组织仓库 |
| [x cb org repo edit](#x-cb-org-repo-edit) | 修改组织仓库信息 |


### x cb org repo ls

交互式表格显示组织仓库


- **例子**:

用交互式 UI 列出 x-cmd 组织下所有的仓库

```sh
x cb org repo ls x-cmd
```

- **使用**:

```sh
x cb org repo ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


### x cb org repo ll

罗列组织仓库列表


- **例子**:

用终端表格列出 x-cmd 组织下所有的仓库

```sh
x cb org repo ll x-cmd
```

- **使用**:

```sh
x cb org repo ll <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


### x cb org repo create

创建组织仓库


- **例子**:

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x cb org repo create <org_path>/<repo_name>
```

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x cb org repo create --org <org_path> <repo_name>
```

- **使用**:

```sh
x cb org repo create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名称 |


### x cb org repo edit

修改组织仓库信息


- **例子**:

把 x-cmd 仓库改为私人仓库

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

把 x-cmd 仓库重命名为 myrepo

```sh
x cb org repo edit --name myrepo x-cmd/x-cmd
```

- **使用**:

```sh
x cb org repo edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
