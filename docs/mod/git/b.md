---
url: /mod/git/b.md
---
# x git b

增强分支管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x git b ls](#x-git-b-ls) | 罗列分支 |
| [x git b mv](#x-git-b-mv) | 重命名分支 |
| [x git b cp](#x-git-b-cp) | 复制分支 |
| [x git b rm](#x-git-b-rm) | 删除分支 |
| [x git b desc](#x-git-b-desc) | 显示分支描述 |
| [x git b map](#x-git-b-map) | 选择集合分支并执行操作 |


### x git b ls

罗列分支


- **使用**:

```sh
x git b|branch ls
```

### x git b mv

重命名分支


- **使用**:

```sh
x git b|branch mv <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 旧分支名 |
| `#2` | 新分支名 |


### x git b cp

复制分支


- **使用**:

```sh
x git b|branch cp <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 源分支名 |
| `#2` | 新分支名 |


### x git b rm

删除分支


- **使用**:

```sh
x git b|branch rm <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | 分支名 |


### x git b desc

显示分支描述


- **使用**:

```sh
x git b|branch desc <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` |  |


### x git b map

选择集合分支并执行操作


- **使用**:

```sh
x git b|branch map <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 远程仓库的名称 |
| `#2` | 执行代码 |
