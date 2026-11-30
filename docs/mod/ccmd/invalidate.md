---
url: /mod/ccmd/invalidate.md
---
# x ccmd invalidate

清除指定命令的缓存，下次执行将重新生成

## 例子

示例: 清除 curl 命令的缓存

```sh
x ccmd invalidate curl
```

示例: 清除特定命令参数的缓存

```sh
x ccmd invalidate "curl https://api.example.com"
```

## 使用

```sh
x ccmd invalidate|- <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 要清除缓存的命令及其参数 |
