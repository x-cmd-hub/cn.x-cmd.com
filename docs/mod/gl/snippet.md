---
url: /mod/gl/snippet.md
---
# x gl snippet

项目代码段管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl snippet list](#x-gl-snippet-list) | 获取当前用户的片段列表 |
| [x gl snippet add](#x-gl-snippet-add) | 创建一个新的代码段 |
| [x gl snippet get](#x-gl-snippet-get) | 获取一个代码段列表 |
| [x gl snippet file](#x-gl-snippet-file) | 以纯文本形式返回原始文件的内容 |
| [x gl snippet edit](#x-gl-snippet-edit) | 更新现有代码段 |
| [x gl snippet rm](#x-gl-snippet-rm) | 删除已有的代码段 |
| [x gl snippet public](#x-gl-snippet-public) | 列出所有公共代码段 |


### x gl snippet list

获取当前用户的片段列表


- **使用**:

```sh
x gl snippet list|ls
```

### x gl snippet add

创建一个新的代码段


- **使用**:

```sh
x gl snippet add
```

### x gl snippet get

获取一个代码段列表


- **使用**:

```sh
x gl snippet get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要检索的代码段的 ID |


### x gl snippet file

以纯文本形式返回原始文件的内容


- **使用**:

```sh
x gl snippet file|f <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要检索的代码段的 ID |


### x gl snippet edit

更新现有代码段


- **使用**:

```sh
x gl snippet edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要更新的代码段的 ID |


### x gl snippet rm

删除已有的代码段


- **使用**:

```sh
x gl snippet rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要删除的代码段的 ID |


### x gl snippet public

列出所有公共代码段


- **使用**:

```sh
x gl snippet public|p
```