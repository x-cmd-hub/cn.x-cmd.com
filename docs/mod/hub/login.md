---
url: /mod/hub/login.md
---
# x hub login

登录/注册账户


::: tip AI Agent 登录流程：
1. 执行 `x hub login`
2. 读取输出中的 URL=xxx
3. 将 URL 发送给用户，让用户在浏览器中打开并完成授权（无需用户回复已授权，程序会自动轮询检测）
4. 等待输出 STATUS=success 即表示登录成功

若轮询超时或被中断（输出 STATUS=timeout），可在用户完成授权后执行

`x hub login verify` 手动复查：返回 STATUS=success 表示登录成功，

STATUS=pending 表示尚未完成浏览器授权。
:::


## 例子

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

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hub login wxqr](#x-hub-login-wxqr) | 微信扫码登录 |
| [x hub login wechat](#x-hub-login-wechat) | 网页端微信登录 |
| [x hub login github](#x-hub-login-github) | 网页端 GitHub 登录 |
| [x hub login email](#x-hub-login-email) | 邮箱登录（需提前绑定邮箱） |
| [x hub login verify](#x-hub-login-verify) | 手动查询登录是否完成（用于自动轮询退出后复查） |


### x hub login wxqr

微信扫码登录


- **使用**:

```sh
x hub login wxqr
```

### x hub login wechat

网页端微信登录


- **使用**:

```sh
x hub login wechat
```

### x hub login github

网页端 GitHub 登录


- **使用**:

```sh
x hub login github
```

### x hub login email

邮箱登录（需提前绑定邮箱）


- **使用**:

```sh
x hub login email
```

### x hub login verify

手动查询登录是否完成（用于自动轮询退出后复查）


- **使用**:

```sh
x hub login verify <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 登录 ticket（可选，缺省读取上一次轮询的 ticket） |
