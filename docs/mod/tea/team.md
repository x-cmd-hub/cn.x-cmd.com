---
url: /mod/tea/team.md
---
# x tea team

团队管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x tea team ls](#x-tea-team-ls) | 罗列当前用户或组织的团队 |
| [x tea team info](#x-tea-team-info) | 获取团队详细信息 |
| [x tea team create](#x-tea-team-create) | 创建团队 |
| [x tea team edit](#x-tea-team-edit) | 编辑团队 |
| [x tea team rm](#x-tea-team-rm) | 删除团队 |
| [x tea team repo](#x-tea-team-repo) | 管理组织团队仓库 |
| [x tea team member](#x-tea-team-member) | 团队成员管理 |


### x tea team ls

罗列当前用户或组织的团队


- **例子**:

罗列当前用户的团队

```sh
x tea team ls
```

罗列 &lt;org_path&gt; 组织的团队

```sh
x tea team ls --org <org_path>
```

- **使用**:

```sh
x tea team ls
```

### x tea team info

获取团队详细信息


- **使用**:

```sh
x tea team info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 团队 ID |


### x tea team create

创建团队


- **例子**:

创建一个允许访问代码的团队

```sh
x tea team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **使用**:

```sh
x tea team create [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 团队名称 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | 允许访问的仓库部分 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--org` &lt;path&gt; | 组织路径 |
| `--description` &lt;desc&gt; | 团队描述 |
| `--units_map` &lt;json&gt; | 仓库部分 (--units 参数) 所对应的权限 |
| `--permission` &lt;permission&gt; | 团队的访问权限 |
| `--can_create_org_repo` | 成员可以在组织中创建仓库 |
| `--includes_all_repositories` | 团队可以访问所有仓库 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x tea team edit

编辑团队


- **使用**:

```sh
x tea team edit|ed [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 团队 ID |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | 允许访问的仓库部分 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--name` &lt;name&gt; | 团队名称 |
| `--description` &lt;desc&gt; | 团队描述 |
| `--units_map` &lt;json&gt; | 仓库部分 (--units 参数) 所对应的权限 |
| `--permission` &lt;permission&gt; | 团队的访问权限 |
| `--can_create_org_repo` | 成员可以在组织中创建仓库 |
| `--includes_all_repositories` | 团队可以访问所有仓库 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x tea team rm

删除团队


- **使用**:

```sh
x tea team rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 团队名(team slug) |


### x tea team repo

管理组织团队仓库


- **例子**:

列出团队的所有仓库

```sh
x tea team repo ls --id <team_id>
```

将已有存储库 &lt;repo&gt; 添加到团队

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x tea team repo ls](#x-tea-team-repo-ls) | 列出团队的所有仓库 |
| [x tea team repo add](#x-tea-team-repo-add) | 将已有存储库添加到团队 |
| [x tea team repo rm](#x-tea-team-repo-rm) | 从组织团队中移除仓库 |


### x tea team repo ls

列出团队的所有仓库


- **使用**:

```sh
x tea team repo ls
```

### x tea team repo add

将已有存储库添加到团队


- **例子**:

将已有存储库 &lt;repo&gt; 添加到团队

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **使用**:

```sh
x tea team repo add <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名 |


### x tea team repo rm

从组织团队中移除仓库


- **使用**:

```sh
x tea team repo rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名 |


### x tea team member

团队成员管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x tea team member ls](#x-tea-team-member-ls) | 交互式表格显示组织成员关系 |
| [x tea team member add](#x-tea-team-member-add) | 添加团队成员 |
| [x tea team member info](#x-tea-team-member-info) | 显示团队成员信息 |
| [x tea team member rm](#x-tea-team-member-rm) | 删除团队成员 |


### x tea team member ls

交互式表格显示组织成员关系


- **例子**:

用交互式 UI 列出所有团队成员

```sh
x tea team member ls --team x-cmd/yy
```

- **使用**:

```sh
x tea team member ls
```

### x tea team member add

添加团队成员


- **使用**:

```sh
x tea team member add <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户名 |
| `#n` |  |


### x tea team member info

显示团队成员信息


- **使用**:

```sh
x tea team member info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户名 |


### x tea team member rm

删除团队成员


- **使用**:

```sh
x tea team member rm <#1> <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户名 |
| `#n` |  |
