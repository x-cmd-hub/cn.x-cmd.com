---
url: /mod/gt/repo-branch.md
---
# x gt repo branch

仓库分支管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt repo branch ls](#x-gt-repo-branch-ls) | 罗列仓库分支列表 |
| [x gt repo branch info](#x-gt-repo-branch-info) | 输出仓库分支详细信息 |
| [x gt repo branch create](#x-gt-repo-branch-create) | 创建仓库分支 |
| [x gt repo branch default](#x-gt-repo-branch-default) | 设置仓库默认分支 |
| [x gt repo branch protection](#x-gt-repo-branch-protection) | 仓库保护分支管理 |


### x gt repo branch ls

罗列仓库分支列表


- **使用**:

```sh
x gt repo branch ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x gt repo branch info

输出仓库分支详细信息


- **使用**:

```sh
x gt repo branch info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo branch create

创建仓库分支


- **使用**:

```sh
x gt repo branch create [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--refs` &lt;branch&gt; | 起点分支名 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo branch default

设置仓库默认分支


- **使用**:

```sh
x gt repo branch default [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo branch protection

仓库保护分支管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt repo branch protection set](#x-gt-repo-branch-protection-set) | 设置仓库保护分支策略 |
| [x gt repo branch protection edit](#x-gt-repo-branch-protection-edit) | 修改仓库保护分支策略 |
| [x gt repo branch protection unset](#x-gt-repo-branch-protection-unset) | 移除仓库保护分支策略 |


### x gt repo branch protection set

设置仓库保护分支策略


- **使用**:

```sh
x gt repo branch protection set [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo branch protection edit

修改仓库保护分支策略


- **使用**:

```sh
x gt repo branch protection edit|ed [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标分支名称或通配符 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--pusher` &lt;admin&#124;none&#124;username(separator ;)&gt; | 允许推送名单 |
| `--merger` &lt;admin&#124;none&#124;username(separator ;)&gt; | 允许合并名单 |
| `--new_wildcard` &lt;wildcard&gt; | 更新新通配符 |


### x gt repo branch protection unset

移除仓库保护分支策略


- **使用**:

```sh
x gt repo branch protection unset [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标分支名称或通配符 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
