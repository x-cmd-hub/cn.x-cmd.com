---
url: /mod/gddy.md
---
# x gddy

通过终端命令管理 Godaddy website


::: tip 获取 Godaddy api key 和 secret key: https://developer.godaddy.com/keys
- 交互环境中可使用 `x gddy init` 进行初始化配置，配置信息将存放于本地保存
- 亦可运行命令 `x gddy --cfg key=<key> secret=<secret>` 添加私人令牌
- 请设置 production 环境的 key 和 secret
- x gddy &lt;subcmd&gt;, 若 subcmd 不是正确的 subcmd， 则会把 subcmd 当作域名来去查找是否可用
:::


## 例子

列出当前账号下的所以域名

```sh
x gddy domain ls
```

查看 google.com 的域名是否可用

```sh
x gddy search google.com
```

向指定域名 x-net.org 添加一个名为 hjj 的 DNS 记录，记录的数据为 "114.34.18.48"

```sh
x gddy domain record add --name hjj --data "114.34.18.48" x-net.org
```

指定域名 x-net.org 中移除名为 hjj 的 DNS 记录

```sh
x gddy domain record rm --name hjj  x-net.org
```

查看域名 x-net.org 的详细信息

```sh
x gddy domain info x-net.org
```
## 介绍

    gddy 模块是 X-CMD 对 godaddy 接口的封装， 使用 posix shell, awk 和 curl 来实现。



## 大体功能介绍

    gddy 模块主题提供了日常最常使用的域名信息查询和域名的 DNS 的增删改查

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gddy domain](/mod/gddy/domain.md) | 管理域名 |
| [x gddy search](/mod/gddy/search.md) | 查看指定域名是否可用(账号下至少有 20 个域名才能用此 api) |
| [x gddy init](/mod/gddy/init.md) | 初始化配置 |
| [x gddy --cfg](/mod/gddy/--cfg.md) | godaddy 配置管理 |
