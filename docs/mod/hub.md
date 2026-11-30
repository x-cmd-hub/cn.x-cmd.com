---
url: /mod/hub.md
---
# x hub

hub 是构建在 x-cmd 云服务上的脚本管理工具，致力于帮助用户打造专属的云端脚本空间。它支持将脚本安全地上传至云端加密托管，确保隐私不泄露，同时便于随时访问、跨设备调用或分享给他人。


::: tip
AI Agent 可直接运行 `x hub login`，会自动获取登录 URL，将 URL 发送给用户在浏览器中完成授权即可
:::

::: tip
使用 hub 模块需要 x-cmd hub 账号，支持使用 GitHub 或微信登录
:::


## 例子

登录 Hub 账号，AI Agent 直接运行即可，将输出的 URL 发给用户完成授权

```sh
x hub login
```

上传本地文件 example.txt 到云端 me:example.txt, 并设置为公开文件

```sh
x hub file put --public example.txt
```

在知识库中搜索相关问题答案。

```sh
x hub rag ask "x-cmd 如何使用"
```

上传本地文件到云端

```sh
x hub file put <local_path> <remote_path>
```

从云端下载文件到本地

```sh
x hub file get <remote_path>
```

列出云端指定目录下的文件，默认为根目录

```sh
x hub file ls [<path>]
```

查看云端文件内容

```sh
x hub file cat [<username>:]<path>
```

创建文件分享链接

```sh
x hub share <remote_path>
```

在知识库中搜索问题

```sh
x hub rag ask <question>
```

上传文件到个人知识库

```sh
x hub rag upload <file>
```

云端编译脚本为二进制文件

```sh
x hub cc <file>
```

查看账户信息和空间使用

```sh
x hub info
```

将文件设为公开

```sh
x hub access set --public <path>
```

列出所有可用的 Skill 模板

```sh
x hub site skill ls
```

使用 Skill 模板创建 AI 站点

```sh
x hub site create --skill <skillId> --title <title> <file>
```
## 介绍



hub 模块通过 x-cmd 云服务帮助用户轻松管理文件云托管，并且结合 x-cmd 的 x 命令，即可实现云端脚本的运行。


- 双重文件加密以保护用户隐私，即使在服务端也无法获取用户数据。
- posix 文件操作，让熟悉用户`ls/cat`等命令的用户轻松上手。
- 文件共享支持，用户可以将云端文件分享给他人。



## 常用功能 - 云文件管理和分享



hub 参考 posix 的文件管理设计来实现文件管理功能。


1. **类 posix 文件操作**：继承 posix 命令 `ls/cat/rm` 等操作，用户通过这类命令即可管理云端文件，让用户管理云端文件如同管理本地文件一般。
2. **文件上传下载**：用户可以通过 `put/download` 命令操作来上传下载云端文件。且提供 `eput` 功能实现文件加密上传。
3. **更安全的文件分享**：文件全程以加密的形式在云上传输，下载到本地之后由 client 端解密。(仅限加密上传的文件)
4. **link 文件**：特有的 link 写法，无需将文件上传到 x-cmd 云服务器。x-cmd 服务器仅在云端文件中记录用户文件的 url，当需要运行该文件时，hub 将会自动下载对应url的文件，然后运行。



## 保障用户信息安全



在 `x hub` 中，信息安全主要涉及 密钥托管 和 文件安全 两方面：


1. **文件安全**：使用 `eput` 功能时，x-cmd 使用端对端加密技术，将用户文件加密后上传到云端。x-cmd 云端不会收到任何关于用户的明文文件。
2. **密钥托管**：端对端加密的过程中，x-cmd 在 client 端生成一对密钥对。并将密钥对加密后上传到云端。在用户更换设备时，可直接从 x-cmd 云端获取加密的密钥对，在本地输入密码解密后即可使用。



> 在第一次使用 `eput` 功能时，x-cmd 会指引用户输入一个密码来保护用户的密钥。用户在更换设备之后无需担心原有密钥传输问题，输入设置的密码即可继续管理 x-cmd 云端文件。



PS. 不过注意的是，你要是忘记了私钥的密码同时丢了明文的私钥文件，那么你的文件就无法解密了。所以要尽量记住你的密码。



## x-cmd 账户管理 以及 用户名机制



hub 还可以用于管理 x-cmd 的账户信息，x-cmd 支持使用 GitHub 以及微信进行登陆。首次登陆我们会为你自动创建账号。登陆后就可以使用 hub 云端文件管理功能了。



hub 也有对应的用户名机制，你可以通过 `account` 来查看你的用户名。默认用户名是 `u-<用户id>`。若你想修改用户名，可以通过 `account rename` 来修改。用户名前缀固定为 `u-`。



对于当前用户，x-cmd 允许使用 me 来代替用户名，例如 `file cat me:example.txt` 就可以查看存储在 x-cmd 的云端文件 example.txt 的内容。



## 与 x-cmd 的集成



hub 与 x-cmd 的集成非常紧密，用户可以通过 `x <用户名|alias>:<文件路径>` 的方式来运行云端文件。例如 `x me:example.sh` 就可以运行云端文件 example.sh。

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hub file](/mod/hub/file.md) | 文件管理 — 上传、下载、查看云端文件 |
| [x hub share](/mod/hub/share.md) | 管理云端文件的分享链接（默认为创建）。

当文件名以 .zip 结尾时，后端自动解压并创建多文件分享；其他文件按单文件分享处理。 |
| [x hub rag](/mod/hub/rag.md) | RAG 知识库 — 搜索、上传、管理个人知识库文档 |
| [x hub ai](/mod/hub/ai.md) | AI 聊天与 Agent 服务 |
| [x hub cc](/mod/hub/cc.md) | 云端编译脚本为二进制文件（支持 Go、Gop、Zig），默认下载到当前目录 |
| [x hub login](/mod/hub/login.md) | 登录/注册账户 |
| [x hub account](/mod/hub/account.md) | 账户管理 — 查看信息、重命名、绑定、升级套餐 |
| [x hub access](/mod/hub/access.md) | 访问控制 — 设置文件的公开或指定用户访问权限 |
| [x hub org](/mod/hub/org.md) | 组织管理 — 创建/删除组织，管理组织成员 |
| [x hub keypair](/mod/hub/keypair.md) | 密钥管理 — 生成、上传、下载加密密钥对 |
| [x hub site](/mod/hub/site.md) | AI 站点 — 查询 Skill 模板，创建和管理 AI 生成的网页 |
| [x hub logout](/mod/hub/logout.md) | 登出账户，清除本地 token 和密钥 |
| [x hub info](/mod/hub/info.md) | 查看账户信息（用户名、区域、邮箱、套餐、空间用量） |
| [x hub bind](/mod/hub/bind.md) | 绑定邮箱，用于接收通知和邮箱登录 |
| [x hub _advise](/mod/hub/_advise.md) | 补全专用命令，直接调用无效 |
