---
url: /mod/hub/share.md
---
# x hub share

管理云端文件的分享链接（默认为创建）。

当文件名以 .zip 结尾时，后端自动解压并创建多文件分享；其他文件按单文件分享处理。

## 例子

为云端文件 me:demo/example.txt 创建永久分享链接

```sh
x hub share demo/example.txt
```

为云端文件 me:demo/example.txt 创建有效期为 1 小时的分享链接

```sh
x hub share --expires 3600 demo/example.txt
```

为云端文件 me:demo/example.txt 创建带密码保护的分享链接

```sh
x hub share --password <password> demo/example.txt
```

直传本地文件 ./local.txt 创建分享（文件不入云端文件库）

```sh
x hub share --file ./local.txt
```

直传本地图片并以 album/photo.jpg 作为 URL 展示路径

```sh
x hub share --file ./photo.jpg --path album/photo.jpg
```

为云端 zip 文件创建多文件分享链接（后端按 .zip 后缀自动解压）

```sh
x hub share <path/to/archive.zip>
```

直传本地 site.zip 并自动解压，创建多文件分享链接

```sh
x hub share --file ./site.zip
```

直传本地 zip，指定 main.html 作为入口，并强制覆盖已存在的同名目录

```sh
x hub share --file ./site.zip --entry main.html --force
```

## 使用

```sh
x hub share [SUB_COMMAND] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 云端文件路径（引用模式） |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hub share ls](#x-hub-share-ls) | 列出所有分享链接 |
| [x hub share rm](#x-hub-share-rm) | 删除分享链接 |
| [x hub share update](#x-hub-share-update) | 更新分享链接设置 |


### x hub share ls

列出所有分享链接


- **例子**:

列出所有分享链接

```sh
x hub share ls
```

以 JSON 格式列出所有分享链接

```sh
x hub share ls --json
```

列出指定空间下的分享链接

```sh
x hub share ls --space <name>
```

- **使用**:

```sh
x hub share ls
```

### x hub share rm

删除分享链接


- **例子**:

删除分享链接 &lt;fileId&gt;

```sh
x hub share rm <fileId>
```

- **使用**:

```sh
x hub share rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文件 ID |


### x hub share update

更新分享链接设置


- **例子**:

设置分享链接 &lt;fileId&gt; 需要登录才能访问

```sh
x hub share update --require-login <fileId>
```

重新设置分享链接 &lt;fileId&gt; 的有效期为 1 小时

```sh
x hub share update --expires 3600 <fileId>
```

为分享链接 &lt;fileId&gt; 设置访问密码

```sh
x hub share update --password <password> <fileId>
```

移除分享链接 &lt;fileId&gt; 的访问密码

```sh
x hub share update --remove-password <fileId>
```

- **使用**:

```sh
x hub share update <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文件 ID |
