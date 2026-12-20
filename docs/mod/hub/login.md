---
url: /mod/hub/login.md
---
# x hub login

登录/注册账户


::: tip
非阻塞登录：输出的 URL 发给用户授权；TOKEN 与本地配置均已就绪，授权后（最长 60 秒）API 与 x hub 子命令直接可用，期间 401 token_not_active 重试即可。
:::


## 例子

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

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hub login website](#x-hub-login-website) | 打开浏览器完成登录与授权 |
| [x hub login wxqr](#x-hub-login-wxqr) | 终端内微信扫码，验证即登录 |
| [x hub login email](#x-hub-login-email) | 邮箱验证登录（需已绑定邮箱） |
| [x hub login agent](#x-hub-login-agent) | 非阻塞：输出 URL 与 TOKEN 后立即退出，配置已写入，按输出 HINT 操作 |


### x hub login website

打开浏览器完成登录与授权


- **使用**:

```sh
x hub login website
```

### x hub login wxqr

终端内微信扫码，验证即登录


- **使用**:

```sh
x hub login wxqr
```

### x hub login email

邮箱验证登录（需已绑定邮箱）


- **使用**:

```sh
x hub login email
```

### x hub login agent

非阻塞：输出 URL 与 TOKEN 后立即退出，配置已写入，按输出 HINT 操作


- **使用**:

```sh
x hub login agent
```