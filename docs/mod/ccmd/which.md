---
url: /mod/ccmd/which.md
---
# x ccmd which

查看指定命令的缓存文件路径

## 例子

示例: 查看 curl 命令的缓存路径

```sh
x ccmd which curl
```

示例: 查看带参数命令的缓存路径

```sh
x ccmd which "curl https://api.example.com"
```

## 使用

```sh
x ccmd which <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 要查询缓存路径的命令及其参数 |
