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



::: tip AI Agent 登录流程：
1. 执行 `x hub login`
2. 读取输出中的 URL=xxx
3. 将 URL 发送给用户，让用户在浏览器中打开并完成授权（无需用户回复已授权，程序会自动轮询检测）
4. 等待输出 STATUS=success 即表示登录成功

若轮询超时或被中断（输出 STATUS=timeout），可在用户完成授权后执行

`x hub login verify` 手动复查：返回 STATUS=success 表示登录成功，

STATUS=pending 表示尚未完成浏览器授权。
:::


- **例子**:

登录/注册账户，AI Agent 直接运行即可

```sh
x hub login
```

使用 GitHub 登录

```sh
x hub login github
```

使用邮箱登录

```sh
x hub login email <email>
```

微信登录，指定过期时间（如 1d、7d）

```sh
x hub login --expire <duration> wechat
```

邮箱登录，指定过期时间和地区

```sh
x hub login --expire <duration> --region <region> email <email>
```

手动查询登录是否完成（自动轮询退出后复查）

```sh
x hub login verify
```

- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | 微信扫码登录 |
| [x hub account login wechat](#x-hub-account-login-wechat) | 网页端微信登录 |
| [x hub account login github](#x-hub-account-login-github) | 网页端 GitHub 登录 |
| [x hub account login email](#x-hub-account-login-email) | 邮箱登录（需提前绑定邮箱） |
| [x hub account login verify](#x-hub-account-login-verify) | 手动查询登录是否完成（用于自动轮询退出后复查） |


### x hub account login wxqr

微信扫码登录


- **使用**:

```sh
x hub account login wxqr
```

### x hub account login wechat

网页端微信登录


- **使用**:

```sh
x hub account login wechat
```

### x hub account login github

网页端 GitHub 登录


- **使用**:

```sh
x hub account login github
```

### x hub account login email

邮箱登录（需提前绑定邮箱）


- **使用**:

```sh
x hub account login email
```

### x hub account login verify

手动查询登录是否完成（用于自动轮询退出后复查）


- **使用**:

```sh
x hub account login verify <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 登录 ticket（可选，缺省读取上一次轮询的 ticket） |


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