---
url: /mod/cd/--relm.md
---
# x cd --relm

relm 管理


::: tip relm name=[ws&#124;git&#124;nm&#124;lm]，这几个别名已被占用
:ws   指向当前 .x-cmd workspace 根目录

  :git  指向当前 .git 目录

  :nm   指向当前 .node_modules 目录

  :lm   指向当前 .lua_modules 目录
:::


## 例子

列出环境已定义的所有 relm 值

```sh
c -r ls
```

获取名称为 git 的 relm 目录

```sh
c -r get git
```

使用 relm 自定义路径的别名，并跳转到对应的目录

```sh
c -r set t /path/to/directory
c :t

```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cd --relm ls](#x-cd-relm-ls) | 列出预定义和自定义的 relm |
| [x cd --relm set](#x-cd-relm-set) | 设置自定义的 relm 目录 |
| [x cd --relm get](#x-cd-relm-get) | 获取指定的 relm 目录 |
| [x cd --relm rm](#x-cd-relm-rm) | 删除指定的 relm 目录 |
| [x cd --relm cd](#x-cd-relm-cd) | 去到指定的 relm 目录 |


### x cd --relm ls

列出预定义和自定义的 relm


- **使用**:

```sh
x cd --relm|-r ls
```

### x cd --relm set

设置自定义的 relm 目录


- **使用**:

```sh
x cd --relm|-r set <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Relm 名字 |
| `#2` | 文件夹路径 |


### x cd --relm get

获取指定的 relm 目录


- **使用**:

```sh
x cd --relm|-r get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Relm 名字 |


### x cd --relm rm

删除指定的 relm 目录


- **使用**:

```sh
x cd --relm|-r rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Relm 名字 |


### x cd --relm cd

去到指定的 relm 目录


- **使用**:

```sh
x cd --relm|-r cd <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | Relm 名字 |
