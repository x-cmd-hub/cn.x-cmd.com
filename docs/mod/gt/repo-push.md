---
url: /mod/gt/repo-push.md
---
# x gt repo push

仓库推送规则管理

## 例子

启用并设置 &lt;owner/repo&gt; 仓库推送邮箱后缀规则为 '@x-cmd.com'

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt repo push set](#x-gt-repo-push-set) | 设置仓库推送规则 |
| [x gt repo push info](#x-gt-repo-push-info) | 输出仓库推送规则信息 |


### x gt repo push set

设置仓库推送规则


- **例子**:

启用并设置 &lt;owner/repo&gt; 仓库推送邮箱后缀规则为 '@x-cmd.com'

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

- **使用**:

```sh
x gt repo push set [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--author_email_suffix` &lt;email_suffix&gt; | 设置推送规则邮箱后缀 |
| `--commit_message_regex` &lt;regex&gt; | 设置推送 commit message 校验正则 |
| `--max_file_size` &lt;size&gt; | 限制推送单文件体积(MB, &lt;=100MB) |
| `--restrict_push_own_commit` | 启用只能推送自己的提交 |
| `--restrict_author_email_suffix` | 启用只允许指定邮箱域名后缀的提交 |
| `--restrict_commit_message` | 启用提交信息正则表达式校验 |
| `--restrict_file_size` | 启用限制单文件大小 |
| `--except_manager` | 启用仓库管理员不受上述规则限制 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo push info

输出仓库推送规则信息


- **使用**:

```sh
x gt repo push info [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |
