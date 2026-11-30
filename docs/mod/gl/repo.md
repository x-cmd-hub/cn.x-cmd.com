---
url: /mod/gl/repo.md
---
# x gl repo

仓库管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl repo ls](#x-gl-repo-ls) | 列出所有者的仓库 |
| [x gl repo export](#x-gl-repo-export) | 导出仓库的 CSV 数据 |
| [x gl repo create](#x-gl-repo-create) | 创建项目 |
| [x gl repo edit](#x-gl-repo-edit) | 设置仓库配置 |
| [x gl repo cl](#x-gl-repo-cl) | 克隆 Gitlab 仓库 |
| [x gl repo member](/mod/gl/repo-member.md) | 仓库成员管理 |
| [x gl repo release](/mod/gl/repo-release.md) | 项目发行版本管理 |
| [x gl repo mr](/mod/gl/repo-mr.md) | 项目合并请求管理 |
| [x gl repo hook](/mod/gl/repo-hook.md) | 仓库钩子管理 |
| [x gl repo rename](#x-gl-repo-rename) | 重命名仓库 |
| [x gl repo apply](#x-gl-repo-apply) | 通过声明配置来管理仓库 |
| [x gl repo branch](/mod/gl/repo-branch.md) | 仓库分支管理 |
| [x gl repo info](#x-gl-repo-info) | 显示仓库的详细信息 |
| [x gl repo rm](#x-gl-repo-rm) | 删除仓库 |
| [x gl repo tag](/mod/gl/repo-tag.md) | 仓库标记管理 |
| [x gl repo label](/mod/gl/repo-label.md) | 仓库标签管理 |


### x gl repo ls

列出所有者的仓库


- **使用**:

```sh
x gl repo ls [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 所有者路径（默认为当前用户） |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--visibility` |  | 仓库可见性 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--owned` | 用户拥有的 |
| `--page` | 目标页码 |
| `--per_page` | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo export

导出仓库的 CSV 数据


- **使用**:

```sh
x gl repo export [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户路径（默认为经过身份验证的用户） |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--visibility` |  | 仓库可见性 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--owned` | 用户拥有的 |


### x gl repo create

创建项目


- **例子**:

给当前用户创建 &lt;repo_name&gt; 公开项目

```sh
x gl repo create --visibility public <repo_name>
```

给 &lt;group_path&gt; 组织创建 &lt;repo_name&gt; 项目

```sh
x gl repo create --group <group_path> <repo_name>
```

给 &lt;group_path&gt; 组织创建 &lt;repo_name&gt; 项目

```sh
x gl repo create <group_path>/<repo_name>
```

- **使用**:

```sh
x gl repo create [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 项目名称 |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--visibility` &lt;level&gt; |  | 项目可见权限级别设置 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-p`, `--path` &lt;path&gt; | 项目路径 |
| `--group`, `-g` &lt;group_path&#124;.id=group_id&gt; | 项目的所属空间地址或.id=所属空间 ID |
| `--default_branch` &lt;branch&gt; | 项目的默认分支 |
| `--tag_list` &lt;tag1,tag2&gt; | 项目标签列表 |
| `--description` &lt;str&gt; | 项目简介 |
| `--ci_config_path` &lt;path&gt; | CI 配置文件路径 |
| `--initialize_with_readme` &lt;path&gt; | 是否创建仅包含 README.md 文件的 Git 仓库 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo edit

设置仓库配置


- **使用**:

```sh
x gl repo edit|ed [OPTIONS] [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |


- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--visibility` |  | 查看仓库可见性级别 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--tag_list` &lt;tag1,tag2&gt; | 仓库的标记列表 |
| `--description` | 简短的仓库信息描述 |
| `--default_branch` | 默认分支名称 |
| `--name` | 仓库的名称 |
| `-p`, `--path` | 仓库的自定义仓库名称 |
| `-ci_config_path` | CI 配置文件的路径 |
| `--yes`, `-y` | 忽略删除提示拦截 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo cl

克隆 Gitlab 仓库


- **使用**:

```sh
x gl repo cl|clone <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;项目地址&gt; (默认所属空间地址: 当前用户空间地址) |
| `#2` | 目录 |


### x gl repo rename

重命名仓库


- **使用**:

```sh
x gl repo rename [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 新仓库名 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--yes`, `-y` | 忽略命令行重命名拦截提示 |


### x gl repo apply

通过声明配置来管理仓库


- **使用**:

```sh
x gl repo apply
```

### x gl repo info

显示仓库的详细信息


- **使用**:

```sh
x gl repo info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--license` | 包括项目许可证数据 |
| `--statistics` | 包括项目统计信息。仅适用于报告者或更高级别的角色成员 |
| `--with_custom_attributes` | 在响应中包含自定义属性。（仅限管理员） |


### x gl repo rm

删除仓库


- **使用**:

```sh
x gl repo rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--yes`, `-y` | 忽略删除提示拦截 |
