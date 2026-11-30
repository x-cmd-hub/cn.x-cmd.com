---
url: /mod/tea/org.md
---
# x tea org

组织管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x tea org ls](#x-tea-org-ls) | 罗列用户参与的所有组织 |
| [x tea org info](#x-tea-org-info) | 显示组织详细信息 |
| [x tea org member](#x-tea-org-member) | 组织成员管理 |
| [x tea org repo](#x-tea-org-repo) | 列出所有仓库 |


### x tea org ls

罗列用户参与的所有组织


- **使用**:

```sh
x tea org ls
```

### x tea org info

显示组织详细信息


- **例子**:

列出 x-cmd 组织的详细信息

```sh
x tea org info x-cmd
```

- **使用**:

```sh
x tea org info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


### x tea org member

组织成员管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x tea org member ls](#x-tea-org-member-ls) | 交互式表格显示组织成员关系 |
| [x tea org member ll](#x-tea-org-member-ll) | 罗列组织成员 |
| [x tea org member rm](#x-tea-org-member-rm) | 删除组织成员 |


### x tea org member ls

交互式表格显示组织成员关系


- **例子**:

用交互式 UI 列出所有组织成员

```sh
x tea org membership ls --org mnnnx
```

- **使用**:

```sh
x tea org member|membership ls
```

### x tea org member ll

罗列组织成员


- **例子**:

用终端表格列出所有组织成员

```sh
x tea org membership ll --org mnnnx
```

- **使用**:

```sh
x tea org member|membership ll
```

### x tea org member rm

删除组织成员


- **使用**:

```sh
x tea org member|membership rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x tea org repo

列出所有仓库


- **例子**:

用交互式 UI ，列出 x-cmd 组织下所有私有的仓库

```sh
x tea org repo ls x-cmd
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x tea org repo ls](#x-tea-org-repo-ls) | 交互式表格显示组织仓库 |
| [x tea org repo ll](#x-tea-org-repo-ll) | 罗列组织仓库列表 |
| [x tea org repo create](#x-tea-org-repo-create) | 创建组织仓库 |


### x tea org repo ls

交互式表格显示组织仓库


- **使用**:

```sh
x tea org repo ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


### x tea org repo ll

罗列组织仓库列表


- **使用**:

```sh
x tea org repo ll <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 组织路径 |


### x tea org repo create

创建组织仓库


- **例子**:

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x tea org repo create <org_path>/<repo_name>
```

在 &lt;org_path&gt; 组织中创建 &lt;repo_name&gt; 仓库

```sh
x tea org repo create --org <org_path> <repo_name>
```

- **使用**:

```sh
x tea org repo create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名称 |
