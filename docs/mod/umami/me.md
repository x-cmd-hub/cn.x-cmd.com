---
url: /mod/umami/me.md
---
# x umami me

获取当前用户相关信息

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x umami me ls](#x-umami-me-ls) | 获取用户信息、团队、网站列表 |


### x umami me ls

获取用户信息、团队、网站列表


- **例子**:

获取当前用户信息

```sh
x umami me ls --me
```

获取用户团队列表

```sh
x umami me ls --teams
```

获取用户网站列表

```sh
x umami me ls --websites
```

以 JSON 格式获取用户信息

```sh
x umami me ls --me --json
```

以 JSON 格式获取团队列表

```sh
x umami me ls --teams --json
```

以 JSON 格式获取网站列表

```sh
x umami me ls --websites --json
```

- **使用**:

```sh
x umami me ls
```