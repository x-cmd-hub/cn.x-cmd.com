---
url: /mod/feishu/login.md
---
# x feishu login

扫描二维码登录创建飞书机器人


::: tip 飞书机器人登录（x feishu login）
用途：通过扫描飞书 App 中的二维码，创建并配置智能机器人

该命令会获取 app_id 和 app_secret 并自动保存到配置

登录成功后可直接使用智能机器人功能



自动检测运行环境：

  终端交互环境 - 自动进入阻塞模式，等待用户扫码后保存配置

  非终端环境（Agent/管道） - 自动进入非阻塞模式，返回二维码和 session 后退出



Agent 使用流程：
  1. x feishu login         - 获取二维码
  2. x feishu login --check  - 查询登录状态，扫码成功后自动保存配置
:::


## 例子

扫描二维码登录创建飞书机器人

```sh
x feishu login
```

查询登录状态（Agent 模式）

```sh
x feishu login --check
```

## 使用

```sh
x feishu login
```