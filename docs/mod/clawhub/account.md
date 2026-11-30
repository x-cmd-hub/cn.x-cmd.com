---
url: /mod/clawhub/account.md
---
# x clawhub account

账户管理（whoami/login/logout）

## 例子

检查是否已登录

```sh
x clawhub is-login
```

查看当前登录账户信息

```sh
x clawhub account whoami
```

使用 token 登录

```sh
x clawhub account login clh_xxxx
```

登出并清除本地 token

```sh
x clawhub account logout
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x clawhub account is-login](#x-clawhub-account-is-login) | 检查是否已登录（返回 0 表示已登录，返回 1 表示未登录） |
| [x clawhub account whoami](#x-clawhub-account-whoami) | 查看当前登录账户信息 |
| [x clawhub account login](#x-clawhub-account-login) | 登录 ClawHub 账户 |
| [x clawhub account logout](#x-clawhub-account-logout) | 登出账户，清除本地 token |


### x clawhub account is-login

检查是否已登录（返回 0 表示已登录，返回 1 表示未登录）


- **使用**:

```sh
x clawhub account is-login
```

### x clawhub account whoami

查看当前登录账户信息


- **使用**:

```sh
x clawhub account whoami
```

### x clawhub account login

登录 ClawHub 账户


- **例子**:

使用 Bearer token 登录 ClawHub

```sh
x clawhub login clh_xxxx
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x clawhub account login token](#x-clawhub-account-login-token) | 使用 Bearer token 登录 |


### x clawhub account login token

使用 Bearer token 登录


- **使用**:

```sh
x clawhub account login token <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | ClawHub Bearer token (以 clh_ 开头) |


### x clawhub account logout

登出账户，清除本地 token


- **使用**:

```sh
x clawhub account logout
```