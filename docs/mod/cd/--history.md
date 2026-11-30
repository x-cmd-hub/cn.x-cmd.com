---
url: /mod/cd/--history.md
---
# x cd --history

历史记录管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cd --history ls](#x-cd-history-ls) | 列出所有的历史路径 |
| [x cd --history top](#x-cd-history-top) | 添加指定路径到历史记录最前面 |
| [x cd --history rm](#x-cd-history-rm) | 删除历史记录中指定路径 |
| [x cd --history head](#x-cd-history-head) | 将历史记录中的前几行打印到标准输出 |
| [x cd --history clear](#x-cd-history-clear) | 清空历史记录 |
| [x cd --history trim](#x-cd-history-trim) | 修剪历史，去除无效的路径记录 |
| [x cd --history which](#x-cd-history-which) | 获取当前历史记录文件位置 |


### x cd --history ls

列出所有的历史路径


- **使用**:

```sh
x cd --history ls
```

### x cd --history top

添加指定路径到历史记录最前面


- **使用**:

```sh
x cd --history top <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 文件夹路径 |


### x cd --history rm

删除历史记录中指定路径


- **使用**:

```sh
x cd --history rm <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | 文件夹路径 |


### x cd --history head

将历史记录中的前几行打印到标准输出


- **使用**:

```sh
x cd --history head <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 行数 |


### x cd --history clear

清空历史记录


- **使用**:

```sh
x cd --history clear
```

### x cd --history trim

修剪历史，去除无效的路径记录


- **使用**:

```sh
x cd --history trim
```

### x cd --history which

获取当前历史记录文件位置


- **使用**:

```sh
x cd --history which
```