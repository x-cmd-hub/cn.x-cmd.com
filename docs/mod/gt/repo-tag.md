---
url: /mod/gt/repo-tag.md
---
# x gt repo tag

仓库标签管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt repo tag ls](#x-gt-repo-tag-ls) | 罗列仓库标签 |
| [x gt repo tag create](#x-gt-repo-tag-create) | 创建仓库标签 |


### x gt repo tag ls

罗列仓库标签


- **使用**:

```sh
x gt repo tag ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 csv 格式输出获取数据 |
| `--yml` | 以 yml 格式输出获取数据 |


### x gt repo tag create

创建仓库标签


- **使用**:

```sh
x gt repo tag create [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 新创建的标签名称 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--refs` &lt;branch_name&gt; | 目标起始分支名 |
| `--message` &lt;tag_msg&gt; | 标签信息 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
