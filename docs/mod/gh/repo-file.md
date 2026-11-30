---
url: /mod/gh/repo-file.md
---
# x gh repo file

仓库文件管理

## 例子

罗列仓库根目录的文件

```sh
x gh repo file ls --repo <owner/repo>
```

罗列仓库指定目录 &lt;dir&gt; 的文件

```sh
x gh repo file ls --repo <owner/repo> <dir>
```

上传本地 &lt;base_file_path&gt; 文件到 &lt;owner/repo&gt; github 仓库默认分支的 &lt;target_file_path&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh repo file ls](#x-gh-repo-file-ls) | 罗列仓库目录的文件 |
| [x gh repo file tree](#x-gh-repo-file-tree) | 罗列仓库目录的文件树 |
| [x gh repo file upload](#x-gh-repo-file-upload) | 上传文件到仓库 |
| [x gh repo file download](#x-gh-repo-file-download) | 从仓库下载文件 |


### x gh repo file ls

罗列仓库目录的文件



::: tip
最大罗列 1000 文件, 如果想罗列更多文件, 可以使用 `x gh repo file tree` 命令
:::


- **使用**:

```sh
x gh repo file ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库目录路径. 默认为根目录 |


### x gh repo file tree

罗列仓库目录的文件树



::: tip
当使用递归参数时, 树数组的限制为 100,000 个, 最大为 7 MB.
:::


- **使用**:

```sh
x gh repo file tree <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标 tree sha. 默认为仓库根目录 |


### x gh repo file upload

上传文件到仓库


- **例子**:

上传本地 &lt;base_file_path&gt; 文件到 &lt;owner/repo&gt; github 仓库默认分支的 &lt;target_file_path&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

- **使用**:

```sh
x gh repo file upload <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标上传仓库路径 |


### x gh repo file download

从仓库下载文件


- **使用**:

```sh
x gh repo file download <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标仓库文件路径 |
| `#2` | 下载到指定本地文件路径. (可选 下载到当前目录) |
