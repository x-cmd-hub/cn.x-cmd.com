---
url: /mod/gh/repo-tag.md
---
# x gh repo tag

仓库标签管理

## 例子

为 GitHub 的 &lt;owner/repo&gt; 的远程仓库为 &lt;commit_sha&gt; 创建一个 v0.0.1 的标签

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh repo tag ls](#x-gh-repo-tag-ls) | 罗列仓库标签列表 |
| [x gh repo tag info](#x-gh-repo-tag-info) | 输出仓库标签详细信息 |
| [x gh repo tag ref](#x-gh-repo-tag-ref) | 输出 Git 数据库的 tag 引用信息 |
| [x gh repo tag create](#x-gh-repo-tag-create) | 创建仓库标签 |
| [x gh repo tag rm](#x-gh-repo-tag-rm) | 删除仓库标签 |


### x gh repo tag ls

罗列仓库标签列表


- **使用**:

```sh
x gh repo tag ls
```

### x gh repo tag info

输出仓库标签详细信息


- **使用**:

```sh
x gh repo tag info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 标签名称 e.g (v0.0.1) 或 .sha=&lt;tag_sha&gt; |


### x gh repo tag ref

输出 Git 数据库的 tag 引用信息


- **使用**:

```sh
x gh repo tag ref <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 标签名称 e.g (v0.0.1) |


### x gh repo tag create

创建仓库标签



::: tip
`--object` 通常是以指定分支最新的 commit 进行创建标签，而分支对应 &lt;commit_sha&gt; 你可以通过 `x gh repo branch ...` 的信息进行获取
:::


- **例子**:

为 GitHub 的 &lt;owner/repo&gt; 的远程仓库基于 &lt;commit_sha&gt; 创建一个 v0.0.1 的标签

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

- **使用**:

```sh
x gh repo tag create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 标签名称 e.g (v0.0.1) |


### x gh repo tag rm

删除仓库标签


- **使用**:

```sh
x gh repo tag rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 标签名称 e.g (v0.0.1) |
