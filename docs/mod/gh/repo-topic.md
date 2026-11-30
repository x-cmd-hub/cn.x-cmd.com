---
url: /mod/gh/repo-topic.md
---
# x gh repo topic

仓库的主题分类管理

## 例子

列出 x-cmd/x-cmd 仓库所有的主题标签

```sh
x gh repo topic add -r user/x-cmd bug
```

给 x-cmd 仓库添加一个叫 bug 的主题标签

```sh
x gh repo topic ls -r x-cmd/x-cmd
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh repo topic ls](#x-gh-repo-topic-ls) | 列出仓库所有的主题标签 |
| [x gh repo topic add](#x-gh-repo-topic-add) | 添加仓库主题标签 |
| [x gh repo topic replace](#x-gh-repo-topic-replace) | 替换仓库所有的主题标签 |


### x gh repo topic ls

列出仓库所有的主题标签


- **使用**:

```sh
x gh repo topic ls
```

### x gh repo topic add

添加仓库主题标签


- **使用**:

```sh
x gh repo topic add <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要添加到仓库的主题标签 (以 , 分隔) |


### x gh repo topic replace

替换仓库所有的主题标签


- **使用**:

```sh
x gh repo topic replace <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要替换仓库的主题标签 (以 , 分隔) |
