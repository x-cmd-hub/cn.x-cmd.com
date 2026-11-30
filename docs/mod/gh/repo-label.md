---
url: /mod/gh/repo-label.md
---
# x gh repo label

仓库 issue 标签管理

## 例子

列出 x-cmd/x-cmd 仓库的所有 label

```sh
x gh repo label ls -r x-cmd/x-cmd
```

给 x-cmd/x-cmd 创建一个 enhancement 的标签

```sh
x gh repo label create -r x-cmd/x-cmd enhancement
```

删除 user/myrepo 仓库的 enhancement 标签

```sh
x gh repo label rm --repo user/myrepo enhancement
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh repo label ls](#x-gh-repo-label-ls) | 罗列仓库的所有标签 |
| [x gh repo label create](#x-gh-repo-label-create) | 为仓库创建标签 |
| [x gh repo label edit](#x-gh-repo-label-edit) | 更新仓库的标签 |
| [x gh repo label rm](#x-gh-repo-label-rm) | 删除仓库的标签 |


### x gh repo label ls

罗列仓库的所有标签


- **使用**:

```sh
x gh repo label ls
```

### x gh repo label create

为仓库创建标签


- **使用**:

```sh
x gh repo label create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 标签名称 |


### x gh repo label edit

更新仓库的标签


- **使用**:

```sh
x gh repo label edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 标签名称 |


### x gh repo label rm

删除仓库的标签


- **使用**:

```sh
x gh repo label rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 标签名称 |
