---
url: /mod/fjo/user.md
---
# x fjo user

用户管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x fjo user info](#x-fjo-user-info) | 输出用户信息 |
| [x fjo user repo](#x-fjo-user-repo) | 用户仓库管理 |
| [x fjo user email](#x-fjo-user-email) | 罗列当前用户邮件列表 |


### x fjo user info

输出用户信息


- **例子**:

输出当前用户的信息

```sh
x fjo user info
```

输出 &lt;username&gt; 用户公开的信息

```sh
x fjo user info <username>
```

- **使用**:

```sh
x fjo user info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x fjo user repo

用户仓库管理


- **例子**:

使用交互式 UI, 列出当前用户仓库

```sh
x fjo user repo ls
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x fjo user repo ls](#x-fjo-user-repo-ls) | 开启交互式表格查看用户仓库 |
| [x fjo user repo ll](#x-fjo-user-repo-ll) | 罗列用户仓库 |
| [x fjo user repo create](#x-fjo-user-repo-create) | 创建当前用户仓库 |


### x fjo user repo ls

开启交互式表格查看用户仓库


- **使用**:

```sh
x fjo user repo ls
```

### x fjo user repo ll

罗列用户仓库


- **使用**:

```sh
x fjo user repo ll
```

### x fjo user repo create

创建当前用户仓库


- **使用**:

```sh
x fjo user repo create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名称 |


### x fjo user email

罗列当前用户邮件列表


- **使用**:

```sh
x fjo user email
```