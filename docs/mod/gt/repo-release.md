---
url: /mod/gt/repo-release.md
---
# x gt repo release

仓库发布管理

## 例子

列出 x-cmd/x-cmd 仓库所有的发布版本

```sh
x gt repo release ls -r x-cmd/x-cmd
```

在 x-cmd/x-cmd 仓库的 test 分支上，发布 v1.1.0 版本，并添加描述信息 "# v1.1.0"

```sh
x gt repo release create --repo x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

将文件作为附件上传到 x-cmd/x-cmd 仓库的某个发行版本

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

罗列 x-cmd/x-cmd 仓库的某个发行版本下的所有附件

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gt repo release ls](#x-gt-repo-release-ls) | 罗列仓库所有发行版本 |
| [x gt repo release create](#x-gt-repo-release-create) | 创建仓库发行版本 |
| [x gt repo release info](#x-gt-repo-release-info) | 输出仓库发行版本信息 |
| [x gt repo release edit](#x-gt-repo-release-edit) | 编辑仓库发行版本信息 |
| [x gt repo release rm](#x-gt-repo-release-rm) | 删除仓库发行版本 |
| [x gt repo release latest](#x-gt-repo-release-latest) | 输出仓库最后一次发行版本信息 |
| [x gt repo release attachment](#x-gt-repo-release-attachment) | 仓库发行版本附件管理 |


### x gt repo release ls

罗列仓库所有发行版本


- **例子**:

列出 x-cmd/x-cmd 仓库所有的发布版本

```sh
x gt repo release ls -r x-cmd/x-cmd
```

- **使用**:

```sh
x gt repo release ls
```

### x gt repo release create

创建仓库发行版本


- **例子**:

在 x-cmd/x-cmd 仓库的 test 分支上，发布 v1.1.0 版本，并添加描述信息 "# v1.1.0"

```sh
x gt repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **使用**:

```sh
x gt repo release create
```

### x gt repo release info

输出仓库发行版本信息


- **例子**:

查看 x-cmd/x-cmd 仓库中 ID 为 &lt;release_id&gt; 的版本的信息

```sh
x gt repo release info -r x-cmd/x-cmd <release_id>
```

- **使用**:

```sh
x gt repo release info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发行ID (可通过 `x gt repo release ls` 获取) |


### x gt repo release edit

编辑仓库发行版本信息


- **例子**:

将 ID 为 &lt;release_id&gt; 的版本修改为预发版本

```sh
x gt repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **使用**:

```sh
x gt repo release edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发行ID (可通过 `x gt repo release ls` 获取) |


### x gt repo release rm

删除仓库发行版本


- **例子**:

删除 x-cmd/x-cmd 仓库中 ID 为 &lt;release_id&gt; 的发行版本

```sh
x gt repo release rm -r x-cmd/x-cmd <release_id>
```

- **使用**:

```sh
x gt repo release rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 发行ID (可通过 `x gt repo release ls` 获取) |


### x gt repo release latest

输出仓库最后一次发行版本信息


- **例子**:

查看 x-cmd/x-cmd 仓库最新发布的版本信息

```sh
x gt repo release latest -r x-cmd/x-cmd
```

- **使用**:

```sh
x gt repo release latest
```

### x gt repo release attachment

仓库发行版本附件管理


- **例子**:

将 &lt;file_path&gt; 作为附件上传到 x-cmd/x-cmd 仓库 ID 为 &lt;release_id&gt; 的发行版本

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

罗列 x-cmd/x-cmd 仓库 ID 为 &lt;release_id&gt; 的发行版本的所有附件

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

删除 x-cmd/x-cmd 仓库 ID 为 &lt;release_id&gt; 的发行版本下的 ID 为 &lt;attachment_id&gt; 的附件

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gt repo release attachment ls](#x-gt-repo-release-attachment-ls) | 罗列发行版本附件 |
| [x gt repo release attachment info](#x-gt-repo-release-attachment-info) | 输出发行版本附件信息 |
| [x gt repo release attachment upload](#x-gt-repo-release-attachment-upload) | 上传文件作为发行版本附件 |
| [x gt repo release attachment download](#x-gt-repo-release-attachment-download) | 下载发行版本附件 |
| [x gt repo release attachment rm](#x-gt-repo-release-attachment-rm) | 删除发行版本附件 |


### x gt repo release attachment ls

罗列发行版本附件


- **例子**:

罗列 x-cmd/x-cmd 仓库 ID 为 &lt;release_id&gt; 的发行版本的所有附件

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

以 JSON 格式输出 x-cmd/x-cmd 仓库 ID 为 &lt;release_id&gt; 的发行版本的所有附件

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id> --json
```

- **使用**:

```sh
x gt repo release attachment|asset ls
```

### x gt repo release attachment info

输出发行版本附件信息


- **例子**:

查看 x-cmd/x-cmd 仓库 ID 为 &lt;release_id&gt; 的发行版本下的 ID 为 &lt;attachment_id&gt; 的附件信息

```sh
x gt repo release attachment info --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

- **使用**:

```sh
x gt repo release attachment|asset info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 附件ID (可通过 `x gt repo release attachment ls` 获取) |


### x gt repo release attachment upload

上传文件作为发行版本附件



::: tip
通过将 `<file_path>` 设置为 `-` 从标准输入读取文件. 附件名称默认使用文件路径参数的文件名.
:::


- **例子**:

将 &lt;file_path&gt; 作为附件上传到 x-cmd/x-cmd 仓库 ID 为 &lt;release_id&gt; 的发行版本

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

- **使用**:

```sh
x gt repo release attachment|asset upload <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 待上传附件的文件路径. 使用 `-` 从标准输入读取 |


### x gt repo release attachment download

下载发行版本附件


- **例子**:

下载 x-cmd/x-cmd 仓库 ID 为 &lt;release_id&gt; 的发行版本下的 ID 为 &lt;attachment_id&gt; 的附件到当前目录

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

下载 x-cmd/x-cmd 仓库 ID 为 &lt;release_id&gt; 的发行版本下的 ID 为 &lt;attachment_id&gt; 的附件到 ./dist 目录

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> --dir ./dist <attachment_id>
```

- **使用**:

```sh
x gt repo release attachment|asset download <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 附件ID (可通过 `x gt repo release attachment ls` 获取) |


### x gt repo release attachment rm

删除发行版本附件


- **例子**:

删除 x-cmd/x-cmd 仓库 ID 为 &lt;release_id&gt; 的发行版本下的 ID 为 &lt;attachment_id&gt; 的附件

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **使用**:

```sh
x gt repo release attachment|asset rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 附件ID (可通过 `x gt repo release attachment ls` 获取) |
