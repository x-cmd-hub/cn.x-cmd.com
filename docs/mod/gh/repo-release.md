---
url: /mod/gh/repo-release.md
---
# x gh repo release

仓库发布管理

## 例子

列出 x-cmd/x-cmd 仓库所有的发布版本

```sh
x gh repo release ls -r x-cmd/x-cmd
```

为 v0.0.1 标签创建发行版本

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

上传 &lt;file_path&gt; 文件作为 &lt;owner/repo&gt; 仓库中 &lt;releaese_id&gt; 发行版本的附件资源

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh repo release ls](#x-gh-repo-release-ls) | 罗列仓库所有发行版本 |
| [x gh repo release create](#x-gh-repo-release-create) | 创建仓库发行版本 |
| [x gh repo release edit](#x-gh-repo-release-edit) | 编辑仓库发行版本信息 |
| [x gh repo release info](#x-gh-repo-release-info) | 查看仓库发行版本信息 |
| [x gh repo release latest](#x-gh-repo-release-latest) | 查看仓库最新的发行版本信息 |
| [x gh repo release rm](#x-gh-repo-release-rm) | 删除仓库发行版本 |
| [x gh repo release attachment](#x-gh-repo-release-attachment) | 仓库发行附件资源管理 |


### x gh repo release ls

罗列仓库所有发行版本


- **例子**:

列出 x-cmd/x-cmd 仓库所有的发布版本

```sh
x gh repo release ls -r x-cmd/x-cmd
```

- **使用**:

```sh
x gh repo release ls
```

### x gh repo release create

创建仓库发行版本


- **例子**:

为 v0.0.1 标签创建发行版本

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

在 x-cmd/x-cmd 仓库的 test 分支上，发布 v1.1.0 版本，并添加描述信息 "# v1.1.0"

```sh
x gh repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **使用**:

```sh
x gh repo release create
```

### x gh repo release edit

编辑仓库发行版本信息


- **例子**:

将 ID 为 &lt;release_id&gt; 的版本修改为预发版本

```sh
x gh repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **使用**:

```sh
x gh repo release edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发行ID (可通过 `x gh repo release ls` 获取) |


### x gh repo release info

查看仓库发行版本信息


- **例子**:

查看 x-cmd/x-cmd 仓库中 ID 为 &lt;release_id&gt; 的版本的信息

```sh
x gh repo release info -r x-cmd/x-cmd <release_id>
```

- **使用**:

```sh
x gh repo release info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发行ID (可通过 `x gh repo release ls` 获取) |


### x gh repo release latest

查看仓库最新的发行版本信息


- **例子**:

查看 x-cmd/x-cmd 仓库最新发布的版本信息

```sh
x gh repo release latest -r x-cmd/x-cmd
```

- **使用**:

```sh
x gh repo release latest
```

### x gh repo release rm

删除仓库发行版本


- **例子**:

删除 x-cmd/x-cmd 仓库中 ID 为 &lt;release_id&gt; 的发行版本

```sh
x gh repo release rm -r x-cmd/x-cmd <release_id>
```

- **使用**:

```sh
x gh repo release rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发行ID (可通过 `x gh repo release ls` 获取) |


### x gh repo release attachment

仓库发行附件资源管理


- **例子**:

罗列 &lt;owner/repo&gt; 仓库中 ID 为 &lt;releaese_id&gt; 的发行版本中的所有附件资源

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

上传 &lt;file_path&gt; 文件作为 &lt;owner/repo&gt; 仓库中 &lt;releaese_id&gt; 发行版本的附件资源

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

下载 &lt;owner/repo&gt; 仓库中 ID 为 &lt;release_id&gt; 的发布版本的全部附件

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gh repo release attachment ls](#x-gh-repo-release-attachment-ls) | 罗列仓库附件资源 |
| [x gh repo release attachment info](#x-gh-repo-release-attachment-info) | 获取仓库附件资源详细信息 |
| [x gh repo release attachment upload](#x-gh-repo-release-attachment-upload) | 上传仓库附件资源 |
| [x gh repo release attachment edit](#x-gh-repo-release-attachment-edit) | 修改仓库附件资源信息 |
| [x gh repo release attachment rm](#x-gh-repo-release-attachment-rm) | 删除仓库附件资源 |
| [x gh repo release attachment download](#x-gh-repo-release-attachment-download) | 下载指定的仓库附件资源 |
| [x gh repo release attachment downloadall](#x-gh-repo-release-attachment-downloadall) | 下载指定版本的所有附件资源 |


### x gh repo release attachment ls

罗列仓库附件资源


- **例子**:

罗列 &lt;owner/repo&gt; 仓库中 ID 为 &lt;releaese_id&gt; 的发行版本中的所有附件资源

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **使用**:

```sh
x gh repo release attachment|asset ls
```

### x gh repo release attachment info

获取仓库附件资源详细信息


- **例子**:

查看 &lt;owner/repo&gt; 仓库中 ID 为 &lt;attachment_id&gt; 的附件资源的信息

```sh
x gh repo release attachment info --repo <owner/repo> <attachment_id>
```

- **使用**:

```sh
x gh repo release attachment|asset info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 附件资源 ID (可通过 `x gh repo release attachment ls` 获取) |


### x gh repo release attachment upload

上传仓库附件资源


- **例子**:

上传 &lt;file_path&gt; 文件作为 &lt;owner/repo&gt; 仓库中 &lt;releaese_id&gt; 发行版本的附件资源

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **使用**:

```sh
x gh repo release attachment|asset upload <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 目标上传附件资源文件目录地址, stdin '-' |


### x gh repo release attachment edit

修改仓库附件资源信息


- **例子**:

修改 &lt;owner/repo&gt; 仓库中附件的名称

```sh
x gh repo release attachment edit --repo <owner/repo> --name <file_name> <attachment_id>
```

- **使用**:

```sh
x gh repo release attachment|asset edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 附件资源 ID (可通过 `x gh repo release attachment ls` 获取) |


### x gh repo release attachment rm

删除仓库附件资源


- **例子**:

删除 &lt;owner/repo&gt; 仓库中 ID 为 &lt;attachment_id&gt; 的附件资源

```sh
x gh repo release attachment rm --repo <owner/repo> <attachment_id>
```

- **使用**:

```sh
x gh repo release attachment|asset rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 附件资源 ID (可通过 `x gh repo release attachment ls` 获取) |


### x gh repo release attachment download

下载指定的仓库附件资源


- **例子**:

下载 &lt;owner/repo&gt; 仓库中 ID 为 &lt;attachment_id&gt; 的附件资源

```sh
x gh repo release attachment download --repo <owner/repo> <attachment_id>
```

- **使用**:

```sh
x gh repo release attachment|asset download <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 附件资源 ID (可通过 `x gh repo release attachment ls` 获取) |


### x gh repo release attachment downloadall

下载指定版本的所有附件资源


- **例子**:

下载 &lt;owner/repo&gt; 仓库中 ID 为 &lt;release_id&gt; 的发布版本的全部附件

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **使用**:

```sh
x gh repo release attachment|asset downloadall <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发布 ID |
