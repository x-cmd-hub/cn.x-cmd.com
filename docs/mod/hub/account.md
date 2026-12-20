---
url: /mod/hub/account.md
---
# x hub account

账户管理 — 查看信息、重命名、绑定、升级套餐

## 例子

查看账户信息（用户名、区域、邮箱、套餐、空间用量）

```sh
x hub account info
```

登录/注册账户

```sh
x hub account login
```

使用邮箱登录

```sh
x hub account login email <email>
```

重命名账户

```sh
x hub account rename <new_name>
```

绑定邮箱

```sh
x hub account bind email <email>
```

升级账户套餐

```sh
x hub account upgrade --plan <plan>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hub account login](#x-hub-account-login) | 登录/注册账户，账户不存在则自动注册 |
| [x hub account logout](#x-hub-account-logout) | 登出账户，清除本地 token 和密钥 |
| [x hub account info](#x-hub-account-info) | 查看账户信息（用户名、区域、邮箱、套餐）和云端空间用量 |
| [x hub account rename](#x-hub-account-rename) | 重命名账户 |
| [x hub account upgrade](#x-hub-account-upgrade) | 升级账户套餐（starter / pro，按月或按年） |
| [x hub account bind](#x-hub-account-bind) | 绑定邮箱，绑定后可使用邮箱登录 |
| [x hub account delete](#x-hub-account-delete) | 删除账户（不可恢复） |


### x hub account login

登录/注册账户，账户不存在则自动注册



::: tip
非阻塞登录：输出的 URL 发给用户授权；TOKEN 与本地配置均已就绪，授权后（最长 60 秒）API 与 x hub 子命令直接可用，期间 401 token_not_active 重试即可。
:::


- **例子**:

登录/注册账户（统一认证），AI Agent 直接运行即可

```sh
x hub login
```

打开浏览器授权登录（浏览器内可选 GitHub/微信/邮箱完成登录）

```sh
x hub login website
```

终端内微信扫码直接登录（本人认证，无授权确认页）

```sh
x hub login wxqr
```

邮箱验证直接登录（本人认证，无授权确认页）

```sh
x hub login email <email>
```

非阻塞登录：输出 URL 与 TOKEN 立即返回，配置已就绪

```sh
x hub login agent
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x hub account login website](#x-hub-account-login-website) | 打开浏览器完成登录与授权 |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | 终端内微信扫码，验证即登录 |
| [x hub account login email](#x-hub-account-login-email) | 邮箱验证登录（需已绑定邮箱） |
| [x hub account login agent](#x-hub-account-login-agent) | 非阻塞：输出 URL 与 TOKEN 后立即退出，配置已写入，按输出 HINT 操作 |


### x hub account login website

打开浏览器完成登录与授权


- **使用**:

```sh
x hub account login website
```

### x hub account login wxqr

终端内微信扫码，验证即登录


- **使用**:

```sh
x hub account login wxqr
```

### x hub account login email

邮箱验证登录（需已绑定邮箱）


- **使用**:

```sh
x hub account login email
```

### x hub account login agent

非阻塞：输出 URL 与 TOKEN 后立即退出，配置已写入，按输出 HINT 操作


- **使用**:

```sh
x hub account login agent
```

### x hub account logout

登出账户，清除本地 token 和密钥


- **使用**:

```sh
x hub account logout
```

### x hub account info

查看账户信息（用户名、区域、邮箱、套餐）和云端空间用量


- **使用**:

```sh
x hub account info
```

### x hub account rename

重命名账户


- **使用**:

```sh
x hub account rename <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 新账户名 [regex: ^[a-zA-Z0-9_]{6,16}$] |


### x hub account upgrade

升级账户套餐（starter / pro，按月或按年）


- **使用**:

```sh
x hub account upgrade
```

### x hub account bind

绑定邮箱，绑定后可使用邮箱登录


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x hub account bind email](#x-hub-account-bind-email) | 绑定邮箱 |


### x hub account bind email

绑定邮箱


- **使用**:

```sh
x hub account bind email <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 邮箱地址 |


### x hub account delete

删除账户（不可恢复）


- **使用**:

```sh
x hub account delete
```