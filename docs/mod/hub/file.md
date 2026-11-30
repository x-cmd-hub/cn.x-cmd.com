---
url: /mod/hub/file.md
---
# x hub file

文件管理 — 上传、下载、查看云端文件

## 例子

列出当前用户云端 &lt;path&gt; 文件夹下的所有文件

```sh
x hub file ls <path>
```

查看 &lt;username&gt; 用户云端 &lt;path&gt; 文件内容

```sh
x hub file cat [<username>:]<path>
```

将 https://example.com/example.txt 链接为云端文件 me:demo

```sh
x hub file link https://example.com/example.txt demo
```

上传本地文件 &lt;local path&gt; 到云端 &lt;remote path&gt;

```sh
x hub file put <local path> <remote path>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hub file ls](#x-hub-file-ls) | 列出当前用户云端指定文件夹下的所有文件或目录，默认为根目录 |
| [x hub file ll](#x-hub-file-ll) | 列出当前用户云端指定文件夹下的所有文件或目录，并以表格形式显示扩展文件元数据。 |
| [x hub file cat](#x-hub-file-cat) | 查看云端文件内容 |
| [x hub file put](#x-hub-file-put) | 上传文件到云端, 默认为私有文件 |
| [x hub file get](#x-hub-file-get) | 下载云端文件到本地，默认下载到当前目录 |
| [x hub file link](#x-hub-file-link) | 将一个 url 链接转换为云端文件 |
| [x hub file which](#x-hub-file-which) | 查看云端文件的下载地址, 默认缓存 1 小时 |
| [x hub file rm](#x-hub-file-rm) | 删除云端文件 |
| [x hub file update](#x-hub-file-update) | 更新本地缓存文件。 |


### x hub file ls

列出当前用户云端指定文件夹下的所有文件或目录，默认为根目录


- **例子**:

列出当前用户云端 &lt;path&gt; 文件夹下的所有文件或目录

```sh
x hub file ls <path>
```

递归列出当前用户云端 &lt;path&gt; 文件夹下的所有文件或目录，并以表格形式显示扩展文件元数据

```sh
x hub file ls -R -l <path>
```

列出当前用户云端根目录下的所有文件或目录，并以表格形式显示扩展文件元数据

```sh
x hub file ls -l
```

- **使用**:

```sh
x hub file ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 指定文件夹路径 |


### x hub file ll

列出当前用户云端指定文件夹下的所有文件或目录，并以表格形式显示扩展文件元数据。


- **使用**:

```sh
x hub file ll
```

### x hub file cat

查看云端文件内容


- **使用**:

```sh
x hub file cat <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文件路径 |


### x hub file put

上传文件到云端, 默认为私有文件


- **例子**:

上传本地文件 example.txt 到云端 me:example.txt, 并设置为公开文件

```sh
x hub file put --public example.txt
```

上传本地文件 example.txt 到云端 me:demo/example.txt

```sh
x hub file put example.txt demo/
```

上传本地文件 example.txt 到云端 me:demo

```sh
x hub file put example.txt demo
```

- **使用**:

```sh
x hub file put|upload [FLAGS] <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 本地文件路径 |
| `#2` | 云端文件路径 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--force`, `-f` | 强制上传, 即使文件已存在 |
| `--public` | 设置为公开文件 |


### x hub file get

下载云端文件到本地，默认下载到当前目录


- **例子**:

下载云端文件 me:demo/example.txt 到本地 example.txt, 没有指定本地文件路径时, 默认为当前目录

```sh
x hub file download demo/example.txt
```

下载云端文件 me:demo/example.txt 到本地 example.txt

```sh
x hub file download demo/example.txt example.txt
```

下载云端文件 me:demo/example.txt 到本地 /tmp/example.txt, 若本地文件已存在, 则覆盖

```sh
x hub file download -f demo/example.txt /tmp/
```

- **使用**:

```sh
x hub file get|download <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 云端文件路径 |
| `#2` | 本地文件路径 |


### x hub file link

将一个 url 链接转换为云端文件


- **例子**:

将 https://example.com/example.txt 链接为云端文件 me:demo

```sh
x hub file link https://example.com/example.txt demo
```

- **使用**:

```sh
x hub file link <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 指定 url 链接 (支持 http/https)<br>`http://` &#124; `https://` |
| `#2` | 指定云端文件路径 |


### x hub file which

查看云端文件的下载地址, 默认缓存 1 小时


- **使用**:

```sh
x hub file which <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` |  |


### x hub file rm

删除云端文件


- **使用**:

```sh
x hub file rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` |  |


### x hub file update

更新本地缓存文件。


- **使用**:

```sh
x hub file update <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 需要更新的文件名。 |
