---
url: /mod/gh/team.md
---
# x gh team

团队管理

## 例子

罗列当前用户的团队

```sh
x gh team ls
```

罗列 &lt;org_path&gt; 组织的团队

```sh
x gh team ls --org <org_path>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh team ls](#x-gh-team-ls) | 罗列当前用户或组织的团队 |
| [x gh team info](#x-gh-team-info) | 获取团队详细信息 |
| [x gh team create](#x-gh-team-create) | 创建团队 |
| [x gh team edit](#x-gh-team-edit) | 编辑团队 |
| [x gh team rm](#x-gh-team-rm) | 删除团队 |
| [x gh team child](#x-gh-team-child) | 罗列指定团队的子团队 |
| [x gh team repo](#x-gh-team-repo) | 管理组织团队仓库 |


### x gh team ls

罗列当前用户或组织的团队


- **例子**:

罗列当前用户的团队

```sh
x gh team ls
```

罗列 &lt;org_path&gt; 组织的团队

```sh
x gh team ls --org <org_path>
```

- **使用**:

```sh
x gh team ls
```

### x gh team info

获取团队详细信息


- **使用**:

```sh
x gh team info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 团队名(team slug) |


### x gh team create

创建团队


- **使用**:

```sh
x gh team create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 团队名称 |


### x gh team edit

编辑团队


- **使用**:

```sh
x gh team edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标修改团队名称(team slug) |


### x gh team rm

删除团队


- **使用**:

```sh
x gh team rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 团队名(team slug) |


### x gh team child

罗列指定团队的子团队


- **使用**:

```sh
x gh team child <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 团队名(team slug) |


### x gh team repo

管理组织团队仓库


- **例子**:

列出对经过身份验证的用户可见的团队仓库

```sh
x gh team repo ls --org <org_path> --team <team_slug>
```

将已有存储库 &lt;repo_1&gt; &lt;repo_2&gt; 添加到团队

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gh team repo ls](#x-gh-team-repo-ls) | 列出对经过身份验证的用户可见的团队仓库 |
| [x gh team repo check](#x-gh-team-repo-check) | 校验团队是否具有该repo的权限 |
| [x gh team repo add](#x-gh-team-repo-add) | 将已有存储库添加到团队 |
| [x gh team repo edit](#x-gh-team-repo-edit) | 更新团队对仓库的权限 |
| [x gh team repo rm](#x-gh-team-repo-rm) | 从组织团队中移除仓库 |


### x gh team repo ls

列出对经过身份验证的用户可见的团队仓库


- **使用**:

```sh
x gh team repo ls
```

### x gh team repo check

校验团队是否具有该repo的权限


- **使用**:

```sh
x gh team repo check <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名 |


### x gh team repo add

将已有存储库添加到团队


- **例子**:

将已有存储库 &lt;repo_1&gt; &lt;repo_2&gt; 添加到团队

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **使用**:

```sh
x gh team repo add <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名 |


### x gh team repo edit

更新团队对仓库的权限


- **使用**:

```sh
x gh team repo edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名 |


### x gh team repo rm

从组织团队中移除仓库


- **使用**:

```sh
x gh team repo rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名 |
