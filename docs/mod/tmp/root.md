---
url: /mod/tmp/root.md
---
# x tmp root

临时根目录管理（默认 get）

## 使用

```sh
x tmp root [SUB_COMMAND] <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 子命令（get, get_, set）<br>`get` &#124; `get_` &#124; `set` |
| `#2` | 路径（仅 set 子命令需要） |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x tmp root get](#x-tmp-root-get) | 获取当前临时根目录 |
| [x tmp root set](#x-tmp-root-set) | 设置临时根目录 |


### x tmp root get

获取当前临时根目录


- **使用**:

```sh
x tmp root get
```

### x tmp root set

设置临时根目录


- **使用**:

```sh
x tmp root set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 新的临时根目录路径 |
