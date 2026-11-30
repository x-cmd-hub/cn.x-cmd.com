---
url: /mod/gl/user.md
---
# x gl user

用户管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl user info](#x-gl-user-info) | 输出用户信息 |
| [x gl user email](#x-gl-user-email) | 获取当前用户电子邮件 |
| [x gl user ssh](#x-gl-user-ssh) | SSH key 管理 |
| [x gl user gpg](#x-gl-user-gpg) | GPG key 管理 |
| [x gl user repo](#x-gl-user-repo) | 用户的仓库管理 |


### x gl user info

输出用户信息


- **使用**:

```sh
x gl user info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | &lt;user_login_path&gt; 或 .id=&lt;user_id&gt; (为空则为当前用户) |


### x gl user email

获取当前用户电子邮件


- **使用**:

```sh
x gl user email
```

### x gl user ssh

SSH key 管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gl user ssh ls](#x-gl-user-ssh-ls) | 罗列用户 SSH public keys |
| [x gl user ssh info](#x-gl-user-ssh-info) | 输出用户 SSH public key 信息 |
| [x gl user ssh create](#x-gl-user-ssh-create) | 创建用户 SSH public key |
| [x gl user ssh rm](#x-gl-user-ssh-rm) | 删除用户 SSH public key |


### x gl user ssh ls

罗列用户 SSH public keys


- **使用**:

```sh
x gl user ssh ls
```

### x gl user ssh info

输出用户 SSH public key 信息


- **使用**:

```sh
x gl user ssh info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | SSH 的密钥 ID |


### x gl user ssh create

创建用户 SSH public key


- **使用**:

```sh
x gl user ssh create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | SSH 的公钥。stdin ("-"") |


### x gl user ssh rm

删除用户 SSH public key


- **使用**:

```sh
x gl user ssh rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | SSH 的 key ID |


### x gl user gpg

GPG key 管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gl user gpg ls](#x-gl-user-gpg-ls) | 罗列用户 GPG keys |
| [x gl user gpg info](#x-gl-user-gpg-info) | 输出用户 GPG key 信息 |
| [x gl user gpg create](#x-gl-user-gpg-create) | 创建用户 GPG key |
| [x gl user gpg rm](#x-gl-user-gpg-rm) | 删除用户 GPG key |


### x gl user gpg ls

罗列用户 GPG keys


- **使用**:

```sh
x gl user gpg ls
```

### x gl user gpg info

输出用户 GPG key 信息


- **使用**:

```sh
x gl user gpg info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | GPG 的密钥 ID |


### x gl user gpg create

创建用户 GPG key


- **使用**:

```sh
x gl user gpg create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | GPG key。stdin ("-"") |


### x gl user gpg rm

删除用户 GPG key


- **使用**:

```sh
x gl user gpg rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | GPG 的 key ID |


### x gl user repo

用户的仓库管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gl user repo ls](#x-gl-user-repo-ls) | 列出用户的仓库 |


### x gl user repo ls

列出用户的仓库


- **使用**:

```sh
x gl user repo ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户路径（默认为经过身份验证的用户） |
