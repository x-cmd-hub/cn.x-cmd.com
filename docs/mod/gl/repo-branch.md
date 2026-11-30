---
url: /mod/gl/repo-branch.md
---
# x gl repo branch

仓库分支管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl repo branch ls](#x-gl-repo-branch-ls) | 列出仓库分支 |
| [x gl repo branch info](#x-gl-repo-branch-info) | 获取仓库分支信息 |
| [x gl repo branch rm](#x-gl-repo-branch-rm) | 删除仓库分支 |
| [x gl repo branch default](#x-gl-repo-branch-default) | 设置默认分支 |
| [x gl repo branch protection](#x-gl-repo-branch-protection) | 保护分支管理 |


### x gl repo branch ls

列出仓库分支


- **使用**:

```sh
x gl repo branch ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--search` &lt;owner/repo&gt; | 返回包含搜索字符串的分支列表 |
| `--page` | 目标页码 |
| `--per_page` | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo branch info

获取仓库分支信息


- **使用**:

```sh
x gl repo branch info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo branch rm

删除仓库分支


- **使用**:

```sh
x gl repo branch rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--merged` | 删除合并到仓库默认分支中的所有分支 |


### x gl repo branch default

设置默认分支


- **使用**:

```sh
x gl repo branch default [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo branch protection

保护分支管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gl repo branch protection info](#x-gl-repo-branch-protection-info) | 保护分支信息 |
| [x gl repo branch protection ls](#x-gl-repo-branch-protection-ls) | 保护分支列表 |
| [x gl repo branch protection unset](#x-gl-repo-branch-protection-unset) | 删除分支保护 |
| [x gl repo branch protection set](#x-gl-repo-branch-protection-set) | 将分支设置为保护分支 |


### x gl repo branch protection info

保护分支信息


- **使用**:

```sh
x gl repo branch protection info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo branch protection ls

保护分支列表


- **使用**:

```sh
x gl repo branch protection ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--search` | 要搜索的受保护分支的名称或部分名称 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo branch protection unset

删除分支保护


- **使用**:

```sh
x gl repo branch protection unset [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |


### x gl repo branch protection set

将分支设置为保护分支


- **使用**:

```sh
x gl repo branch protection set [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--push_access_level` | 允许推送的访问级别（默认值：40） |
| `--merge_access_level` | 允许合并的访问级别（默认值：40） |
| `--unprotect_access_level` | 允许取消保护的访问级别（默认值：40） |
| `--allow_force_push` | 允许所有具有推送访问权限的用户强制推送 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
