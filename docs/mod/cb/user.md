---
url: /mod/cb/user.md
---
# x cb user

用户管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x cb user info](#x-cb-user-info) | 输出用户信息 |
| [x cb user repo](#x-cb-user-repo) | 用户仓库管理 |
| [x cb user email](#x-cb-user-email) | 罗列当前用户邮件列表 |


### x cb user info

输出用户信息


- **例子**:

输出当前用户的信息

```sh
x cb user info
```

输出 &lt;username&gt; 用户公开的信息

```sh
x cb user info <username>
```

- **使用**:

```sh
x cb user info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x cb user repo

用户仓库管理


- **例子**:

使用交互式 UI, 列出当前用户仓库

```sh
x cb user repo ls
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x cb user repo ls](#x-cb-user-repo-ls) | 开启交互式表格查看用户仓库 |
| [x cb user repo ll](#x-cb-user-repo-ll) | 罗列用户仓库 |
| [x cb user repo create](#x-cb-user-repo-create) | 创建当前用户仓库 |


### x cb user repo ls

开启交互式表格查看用户仓库


- **使用**:

```sh
x cb user repo ls
```

### x cb user repo ll

罗列用户仓库


- **使用**:

```sh
x cb user repo ll
```

### x cb user repo create

创建当前用户仓库


- **使用**:

```sh
x cb user repo create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名称 |


### x cb user email

罗列当前用户邮件列表


- **使用**:

```sh
x cb user email
```