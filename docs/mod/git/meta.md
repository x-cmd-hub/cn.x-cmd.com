---
url: /mod/git/meta.md
---
# x git meta

git 元信息获取器

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x git meta info](#x-git-meta-info) | 输出当前 git 存储库的元信息 |
| [x git meta size](#x-git-meta-size) | 输出当前 git 元数据大小 |
| [x git meta id](#x-git-meta-id) | 输出对象哈希 id |
| [x git meta branch](#x-git-meta-branch) | 输出当前分支名 |
| [x git meta tag](#x-git-meta-tag) | 输出当前 HEAD 对应的 Git 标签名称 |
| [x git meta name](#x-git-meta-name) | 输出元配置名称 |
| [x git meta owner](#x-git-meta-owner) | 输出配置的远程仓库所有者 |
| [x git meta path](#x-git-meta-path) | 输出配置的远程仓库路径 |
| [x git meta url](#x-git-meta-url) | 输出配置的远程仓库 url |
| [x git meta root](#x-git-meta-root) | 输出元根路径 |
| [x git meta config](#x-git-meta-config) | 输出配置内容 |
| [x git meta sizetop](#x-git-meta-sizetop) | 输出 git 元数据大小 |
| [x git meta lastfetch](#x-git-meta-lastfetch) | 输出上次拉取时间 |
| [x git meta lastmodified](#x-git-meta-lastmodified) | 输出上次修改时间 |
| [x git meta sincelastfetch](#x-git-meta-sincelastfetch) | 输出当前时间与上次拉取时间的间隔 |
| [x git meta sincelastmodified](#x-git-meta-sincelastmodified) | 输出当前时间与上次修改时间的间隔 |
| [x git meta isclean](#x-git-meta-isclean) | 输出判断仓库是否没有更改 |
| [x git meta commit](#x-git-meta-commit) | 输出所有 commit |
| [x git meta blob](#x-git-meta-blob) | 输出 blob 对象 |


### x git meta info

输出当前 git 存储库的元信息


- **使用**:

```sh
x git meta info
```

### x git meta size

输出当前 git 元数据大小


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x git meta size -H](#x-git-meta-size-h) | 输出可读更好的 git 元数据大小 |


### x git meta size -H

输出可读更好的 git 元数据大小


- **使用**:

```sh
x git meta size -H
```

### x git meta id

输出对象哈希 id


- **使用**:

```sh
x git meta id <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 指定对象. 默认为 HEAD |


### x git meta branch

输出当前分支名


- **使用**:

```sh
x git meta branch
```

### x git meta tag

输出当前 HEAD 对应的 Git 标签名称


- **使用**:

```sh
x git meta tag
```

### x git meta name

输出元配置名称


- **使用**:

```sh
x git meta name
```

### x git meta owner

输出配置的远程仓库所有者


- **使用**:

```sh
x git meta owner
```

### x git meta path

输出配置的远程仓库路径


- **使用**:

```sh
x git meta path
```

### x git meta url

输出配置的远程仓库 url


- **使用**:

```sh
x git meta url
```

### x git meta root

输出元根路径


- **使用**:

```sh
x git meta root
```

### x git meta config

输出配置内容


- **使用**:

```sh
x git meta config
```

### x git meta sizetop

输出 git 元数据大小


- **使用**:

```sh
x git meta sizetop
```

### x git meta lastfetch

输出上次拉取时间


- **使用**:

```sh
x git meta lastfetch
```

### x git meta lastmodified

输出上次修改时间


- **使用**:

```sh
x git meta lastmodified
```

### x git meta sincelastfetch

输出当前时间与上次拉取时间的间隔


- **使用**:

```sh
x git meta sincelastfetch
```

### x git meta sincelastmodified

输出当前时间与上次修改时间的间隔


- **使用**:

```sh
x git meta sincelastmodified
```

### x git meta isclean

输出判断仓库是否没有更改


- **使用**:

```sh
x git meta isclean
```

### x git meta commit

输出所有 commit


- **使用**:

```sh
x git meta commit
```

### x git meta blob

输出 blob 对象


- **使用**:

```sh
x git meta blob
```