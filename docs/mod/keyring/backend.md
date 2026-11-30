---
url: /mod/keyring/backend.md
---
# x keyring backend

切换 / 查询 OS 后端(keychain / secret_service / kwallet / windows / null)


::: tip
优先级:env &gt; marker 文件 &gt; OS 自动识别(Darwin = keychain, Linux = secret_service, Windows = 本地 Credential Manager)。
:::

::: tip
`windows` 后端:Windows 上用 Credential Manager 存储(`x keyring backend set windows`);首次调用带 ~1s 冷启动,适合少调场景。
:::

::: tip
`null` = 禁用 keyring,适合 CI / sandbox。
:::


## 例子

列出所有可用后端

```sh
x keyring backend ls
```

打印当前生效的后端

```sh
x keyring backend get
```

pin 到 secret_service

```sh
x keyring backend set secret_service
```

pin 到 Windows Credential Manager

```sh
x keyring backend set windows
```

禁用 keyring(拒所有调用)

```sh
x keyring backend set null
```

## 使用

```sh
x keyring backend
```