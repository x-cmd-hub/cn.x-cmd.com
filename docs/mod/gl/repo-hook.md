---
url: /mod/gl/repo-hook.md
---
# x gl repo hook

仓库钩子管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl repo hook ls](#x-gl-repo-hook-ls) | 罗列仓库钩子 |
| [x gl repo hook info](#x-gl-repo-hook-info) | 输出仓库钩子信息 |
| [x gl repo hook create](#x-gl-repo-hook-create) | 创建仓库钩子 |
| [x gl repo hook edit](#x-gl-repo-hook-edit) | 修改仓库钩子 |
| [x gl repo hook rm](#x-gl-repo-hook-rm) | 删除仓库钩子 |


### x gl repo hook ls

罗列仓库钩子


- **使用**:

```sh
x gl repo hook ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo hook info

输出仓库钩子信息


- **例子**:

获取 &lt;owner/repo&gt; 项目中 id 为 16533 的 hook 信息

```sh
x gl repo hook info --repo <owner/repo> 16533
```

- **使用**:

```sh
x gl repo hook info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 钩子的唯一标识符 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo hook create

创建仓库钩子


- **例子**:

为 &lt;owner/repo&gt; 项目添加一个链接为 &lt;url&gt; 的 hook

```sh
x gl repo hook create --repo <owner/repo> --url <url>
```

- **使用**:

```sh
x gl repo hook create [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--url` | hook 的链接 |
| `--token` | 用于验证接收到的有效载荷的密钥令牌 |
| `--push_events_branch_filter` | 仅对匹配分支的推送事件触发 hook |
| `--issues_events` | 在 issue 事件上触发 hook |
| `--job_events` | 在作业事件上触发 hook |
| `--note_events` | 在笔记事件上触发 hook |
| `--push_events` | 在推送事件上触发 hook |
| `--pipeline_events` | 在管道事件上触发 hook |
| `--tag_push_events` | 在标签推送事件上触发 hook |
| `--wiki_page_events` | 在 wiki 事件上触发 hook |
| `--deployment_events` | 在部署事件上触发 hook |
| `--merge_requests_events` | 在合并请求事件上触发 hook |
| `--enable_ssl_verification` | 触发 hook 时进行 SSL 验证 |
| `--confidential_note_events` | 在机密笔记事件上触发 hook |
| `--confidential_issues_events` | 在机密问题事件上触发 hook |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo hook edit

修改仓库钩子


- **例子**:

修改 &lt;owner/repo&gt; 项目中 hook id 为 16533 的 url

```sh
x gl repo hook edit --repo <owner/repo> --url <url> 16533
```

- **使用**:

```sh
x gl repo hook edit|ed [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 钩子的唯一标识符 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--url` | hook 的链接 |
| `--token` | 用于验证接收到的有效载荷的密钥令牌 |
| `--push_events_branch_filter` | 仅对匹配分支的推送事件触发 hook |
| `--issues_events` | 在问题事件上触发 hook |
| `--job_events` | 在作业事件上触发 hook |
| `--note_events` | 在笔记事件上触发 hook |
| `--push_events` | 在推送事件上触发 hook |
| `--pipeline_events` | 在管道事件上触发 hook |
| `--releases_events` | 在发布事件上触发 hook |
| `--tag_push_events` | 在标签推送事件上触发 hook |
| `--wiki_events` | 在 wiki 事件上触发 hook |
| `--deployment_events` | 在部署事件上触发 hook |
| `--merge_requests_events` | 在合并请求事件上触发 hook |
| `--enable_ssl_verification` | 触发 hook 时进行 SSL 验证 |
| `--confidential_note_events` | 在机密笔记事件上触发 hook |
| `--confidential_issues_events` | 在机密问题事件上触发 hook |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gl repo hook rm

删除仓库钩子


- **例子**:

删除 &lt;owner/repo&gt; 项目中 id 为 16533 的 hook

```sh
x gl repo hook rm --repo <owner/repo> 16533
```

- **使用**:

```sh
x gl repo hook rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 钩子的唯一标识符 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; 或 .id=&lt;仓库_id&gt; |
| `--yes`, `-y` | 忽略删除提示拦截 |
