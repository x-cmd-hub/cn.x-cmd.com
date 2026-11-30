---
url: /mod/gh/user.md
---
# x gh user

用户管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh user info](#x-gh-user-info) | 输出用户信息 |
| [x gh user email](#x-gh-user-email) | 罗列当前用户邮件列表 |
| [x gh user issue](#x-gh-user-issue) | 罗列当前用户 issue |
| [x gh user repo](#x-gh-user-repo) | 用户仓库管理 |
| [x gh user ssh](#x-gh-user-ssh) | 用户 SSH key 管理 |
| [x gh user gpg](#x-gh-user-gpg) | 用户 GPG key 管理 |


### x gh user info

输出用户信息


- **例子**:

输出当前用户的信息

```sh
x gh user info
```

输出 &lt;username&gt; 用户公开的信息

```sh
x gh user info <username>
```

- **使用**:

```sh
x gh user info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x gh user email

罗列当前用户邮件列表


- **使用**:

```sh
x gh user email
```

### x gh user issue

罗列当前用户 issue


- **使用**:

```sh
x gh user issue
```

### x gh user repo

用户仓库管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gh user repo ls](#x-gh-user-repo-ls) | 开启交互式表格查看用户仓库 |
| [x gh user repo ll](#x-gh-user-repo-ll) | 罗列用户仓库 |
| [x gh user repo create](#x-gh-user-repo-create) | 创建当前用户仓库 |


### x gh user repo ls

开启交互式表格查看用户仓库


- **使用**:

```sh
x gh user repo ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x gh user repo ll

罗列用户仓库


- **例子**:

罗列当前用户授权仓库

```sh
x gh user repo ls
```

罗列 &lt;username&gt; 用户仓库

```sh
x gh user repo ls <username>
```

- **使用**:

```sh
x gh user repo ll <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户空间地址 |


### x gh user repo create

创建当前用户仓库


- **使用**:

```sh
x gh user repo create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 仓库名称 |


### x gh user ssh

用户 SSH key 管理


- **例子**:

罗列当前用户 SSH 公钥

```sh
x gh user ssh ls
```

使用标准输入流创建 GitHub SSH 公钥

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gh user ssh ls](#x-gh-user-ssh-ls) | 罗列用户 SSH 公钥信息 |
| [x gh user ssh create](#x-gh-user-ssh-create) | 添加 SSH 公钥给当前用户 |
| [x gh user ssh info](#x-gh-user-ssh-info) | 输出当前用户公钥详细信息 |
| [x gh user ssh rm](#x-gh-user-ssh-rm) | 移除当前用户公钥 |


### x gh user ssh ls

罗列用户 SSH 公钥信息


- **使用**:

```sh
x gh user ssh ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 指定用户名. 默认为当前用户 |


### x gh user ssh create

添加 SSH 公钥给当前用户


- **例子**:

为当前用户创建 &lt;title&gt; 描述信息的 SSH 公钥

```sh
x gh user ssh create --title <title> "ssh-rsa ..."
```

使用标准输入流创建 GitHub SSH 公钥

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **使用**:

```sh
x gh user ssh create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | SSH 公钥, stdin '-' |


### x gh user ssh info

输出当前用户公钥详细信息


- **使用**:

```sh
x gh user ssh info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 公钥ID (可通过 `x gh user ssh ls` 获取) |


### x gh user ssh rm

移除当前用户公钥


- **使用**:

```sh
x gh user ssh rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 公钥ID (可通过 `x gh user ssh ls` 获取) |


### x gh user gpg

用户 GPG key 管理


- **例子**:

罗列当前用户的 GPG 密钥

```sh
x gh user gpg ls
```

使用标准输入流传递 GPG 密钥并为当前用户添加该密钥

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gh user gpg ls](#x-gh-user-gpg-ls) | 罗列用户 GPG key 信息 |
| [x gh user gpg create](#x-gh-user-gpg-create) | 添加 GPG key 给当前用户 |
| [x gh user gpg info](#x-gh-user-gpg-info) | 输出当前用户 GPG key 信息 |
| [x gh user gpg rm](#x-gh-user-gpg-rm) | 移除当前用户 GPG key |


### x gh user gpg ls

罗列用户 GPG key 信息


- **使用**:

```sh
x gh user gpg ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 指定用户名. 默认为当前用户 |


### x gh user gpg create

添加 GPG key 给当前用户



::: tip * 关于生成 GPG 密钥信息, 可查看:
https://docs.github.com/zh/authentication/managing-commit-signature-verification/generating-a-new-gpg-key
* ASCII-armored 密钥格式开头 e.g: `-----BEGIN PGP PUBLIC KEY BLOCK-----...`
:::


- **例子**:

为当前用户添加 GPG 密钥

```sh
x gh user gpg create --name <key_name> '-----BEGIN PGP PUBLIC KEY BLOCK----- ...'
```

使用标准输入流传递 GPG 密钥并为当前用户添加该密钥

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **使用**:

```sh
x gh user gpg create <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | ASCII-armored 格式的 GPG 密钥. stdin(-) |


### x gh user gpg info

输出当前用户 GPG key 信息


- **使用**:

```sh
x gh user gpg info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | GPG key ID (可通过 `x gh user gpg ls` 获取) |


### x gh user gpg rm

移除当前用户 GPG key


- **使用**:

```sh
x gh user gpg rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | GPG key ID (可通过 `x gh user gpg ls` 获取) |
