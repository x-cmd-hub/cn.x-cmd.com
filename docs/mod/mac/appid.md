---
url: /mod/mac/appid.md
---
# x mac appid

列出安装在 /Applications 目录的应用程序及其 App ID

## 例子

列出安装在 /Applications 目录的应用程序

```sh
x mac appid ls
```

获取 Docker Desktop 的 APP ID

```sh
x mac appid get Docker.app
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac appid ls](#x-mac-appid-ls) | 列出所有应用的 App ID |
| [x mac appid get](#x-mac-appid-get) | 获取指定应用的 App ID |


### x mac appid ls

列出所有应用的 App ID


- **使用**:

```sh
x mac appid ls
```

### x mac appid get

获取指定应用的 App ID


- **使用**:

```sh
x mac appid get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 应用程序名 |
