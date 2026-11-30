---
url: /mod/mac/note.md
---
# x mac note

Apple Notes 的 CLI


::: tip
若首次运行出现权限问题，可前往系统设置的【隐私与安全性】&gt;【自动化】，将终端（Terminal）或所使用的运行环境（如 iTerm、x、Alfred 等）勾选允许访问“备忘录”。
:::


## 例子

添加一个名为 note1 的备忘录

```sh
x mac note add note1
```

打开名为 note1 的备忘录

```sh
x mac note open note1
```

删除名为 note1 的备忘录

```sh
x mac note rm note1
```

列出所有 Apple Notes 的备忘录

```sh
x mac note ls
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac note ls](#x-mac-note-ls) | 列出所有 Apple Notes 的备忘录 |
| [x mac note get](#x-mac-note-get) | 获取指定备忘录的详细信息 |
| [x mac note open](#x-mac-note-open) | 打开指定名称的备忘录 |
| [x mac note open_new](#x-mac-note-open-new) | 打开一个新的空白备忘录 |
| [x mac note add](#x-mac-note-add) | 添加一个新的备忘录 |
| [x mac note add_folder](#x-mac-note-add-folder) | 添加一个新的文件夹 |
| [x mac note rm](#x-mac-note-rm) | 删除指定名称的备忘录 |
| [x mac note rm_folder](#x-mac-note-rm-folder) | 删除指定名称的文件夹 |


### x mac note ls

列出所有 Apple Notes 的备忘录


- **使用**:

```sh
x mac note ls
```

### x mac note get

获取指定备忘录的详细信息


- **例子**:

获取标题为 “note1” 备忘录的详细信息

```sh
x mac re get "note1"
```

- **使用**:

```sh
x mac note get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 备忘录标题 |


### x mac note open

打开指定名称的备忘录


- **例子**:

打开名为 note1 的备忘录

```sh
x mac note open note1
```

- **使用**:

```sh
x mac note open|open_note <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 备忘录名称 |


### x mac note open_new

打开一个新的空白备忘录


- **使用**:

```sh
x mac note open_new
```

### x mac note add

添加一个新的备忘录


- **例子**:

添加一个名为 note1 的备忘录

```sh
x mac note add note1
```

在 x-cmd 文件夹中添加一个名为 note1 的备忘录

```sh
x mac note add x-cmd note1
```

在 x-cmd 文件夹的 mac 子文件夹中添加一个名为 note1 的备忘录

```sh
x mac note add x-cmd mac note1
```

- **使用**:

```sh
x mac note add <#1> <#2> <#3>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 父文件夹名称 |
| `#2` | 子文件夹名称 |
| `#3` | 备忘录名称 |


### x mac note add_folder

添加一个新的文件夹


- **例子**:

添加一个名为 x-cmd 的文件夹

```sh
x mac note add_folder x-cmd
```

在 x-cmd 文件夹中添加一个名为 mac 的子文件夹

```sh
x mac note add_folder x-cmd mac
```

- **使用**:

```sh
x mac note add_folder <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文件夹名称 |
| `#2` | 子文件夹名称 |


### x mac note rm

删除指定名称的备忘录


- **例子**:

删除名为 note1 的备忘录

```sh
x mac note rm note1
```

删除 x-cmd 文件夹中名为 note1 的备忘录

```sh
x mac note rm x-cmd note1
```

删除 x-cmd 文件夹下 mac 子文件夹中名为 note1 的备忘录

```sh
x mac note rm x-cmd mac note1
```

- **使用**:

```sh
x mac note rm <#1> <#2> <#3>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 父文件夹名称 |
| `#2` | 子文件夹名称 |
| `#3` | 备忘录名称 |


### x mac note rm_folder

删除指定名称的文件夹


- **例子**:

删除 x-cmd 文件夹

```sh
x mac note rm_folder x-cmd
```

删除 x-cmd 文件夹的 mac 子文件夹

```sh
x mac note rm_folder x-cmd mac
```

- **使用**:

```sh
x mac note rm_folder <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文件夹名称 |
| `#2` | 子文件夹名称 |
