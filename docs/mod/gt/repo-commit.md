---
url: /mod/gt/repo-commit.md
---
# x gt repo commit

仓库提交管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt repo commit ls](#x-gt-repo-commit-ls) | 罗列仓库提交信息 |
| [x gt repo commit info](#x-gt-repo-commit-info) | 输出仓库提交详细信息 |
| [x gt repo commit diff](#x-gt-repo-commit-diff) | 显示两者提交的差异信息 |


### x gt repo commit ls

罗列仓库提交信息


- **使用**:

```sh
x gt repo commit ls [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名或commit SHA |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `-p`, `--path` &lt;filer_path&gt; | 过滤仓库文件路径 |
| `--author` &lt;user&#124;email&gt; | 过滤提交用户名或邮箱 |
| `--page` &lt;num&gt; | 目标页码 |
| `--per_page` &lt;num&gt; | 每页数据量 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo commit info

输出仓库提交详细信息


- **使用**:

```sh
x gt repo commit info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 分支名或commit SHA |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo commit diff

显示两者提交的差异信息


- **使用**:

```sh
x gt repo commit diff [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--base` &lt;branch&#124;commit SHA&gt; | 基于分支名或commit SHA |
| `--head` &lt;branch&#124;commit SHA&gt; | 目标分支名或commit SHA |
