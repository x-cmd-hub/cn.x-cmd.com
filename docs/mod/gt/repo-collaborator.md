---
url: /mod/gt/repo-collaborator.md
---
# x gt repo collaborator

仓库成员管理

## 例子

以列表格式罗列仓库 &lt;owner&gt;/&lt;repo&gt; 的成员

```sh
x gt repo collaborator ls --repo <owner>/<repo>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt repo collaborator ls](#x-gt-repo-collaborator-ls) | 开启交互式表格查看仓库成员 |
| [x gt repo collaborator ll](#x-gt-repo-collaborator-ll) | 罗列仓库成员 |
| [x gt repo collaborator add](#x-gt-repo-collaborator-add) | 添加仓库成员 |
| [x gt repo collaborator edit](#x-gt-repo-collaborator-edit) | 修改仓库成员权限 |
| [x gt repo collaborator rm](#x-gt-repo-collaborator-rm) | 移除仓库成员 |


### x gt repo collaborator ls

开启交互式表格查看仓库成员


- **例子**:

开启交互式表格查看当前用户仓库 &lt;repo&gt; 中的仓库成员

```sh
x gt repo collaborator ls --repo <repo>
```

开启交互式表格查看 &lt;org_path&gt;/&lt;repo&gt; 组织仓库中的仓库成员

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **使用**:

```sh
x gt repo collaborator ls [FLAGS]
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


### x gt repo collaborator ll

罗列仓库成员


- **例子**:

罗列当前用户仓库 &lt;repo&gt; 中的仓库成员

```sh
x gt repo collaborator ls --repo <repo>
```

罗列 &lt;org_path&gt;/&lt;repo&gt; 组织仓库中的仓库成员

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **使用**:

```sh
x gt repo collaborator ll [FLAGS]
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


### x gt repo collaborator add

添加仓库成员


- **例子**:

添加 &lt;user&gt; 成员到 &lt;org&gt;/&lt;repo&gt; 之中. 并赋予推送 &lt;push&gt; 权限

```sh
x gt repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **使用**:

```sh
x gt repo collaborator add [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--permission`, `-p` | 成员权限 |
| `--repo`, `-r` | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo collaborator edit

修改仓库成员权限



::: danger
受 Gitee 接口影响无法修改个人权限
:::


- **例子**:

修改&lt;org&gt;/&lt;repo&gt; 之中的 &lt;user&gt; 成员权限为 push 权限

```sh
x gt repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **使用**:

```sh
x gt repo collaborator edit|ed [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--permission`, `-p` &lt;pull,push,admin&gt; | 成员权限 |
| `--json`, `-j` | 以 JSON 格式输出获取数据 |


### x gt repo collaborator rm

移除仓库成员


- **使用**:

```sh
x gt repo collaborator rm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所属空间地址&gt;/&lt;仓库地址&gt; |
| `--yes`, `-y` | 忽略命令行删除拦截提示 |
