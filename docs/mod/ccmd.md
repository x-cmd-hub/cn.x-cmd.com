---
url: /mod/ccmd.md
---
# x ccmd

缓存命令执行结果，避免重复执行耗时命令。

支持设置缓存过期时间（n[smhdw] 格式），自动处理缓存失效和更新。

适用于 curl、复杂查询等耗时操作的缓存加速。


::: tip **默认执行方式**: `x ccmd -- <command>` 直接缓存命令输出
**时间单位**: s(秒), m(分), h(时), d(天), w(周) - 默认 1d

**使用示例**: `x ccmd 1h -- curl https://api.example.com/data`



**注意**: 执行 exec 子命令时，-- 是必须的，用于分隔 ccmd 参数和要执行的命令
:::


## 例子

示例: 缓存 ls 命令结果（默认1天）

```sh
x ccmd -- ls -la
```

示例: 缓存1小时的 HTTP 请求结果

```sh
x ccmd 1h -- curl https://httpbin.org/get
```

示例: 缓存30分钟的 IP 地理查询

```sh
x ccmd 30m -- x ips geo 1.1.1.1
```

示例: 查看 curl 命令的缓存路径

```sh
x ccmd which curl
```

示例: 清除 curl 命令的缓存

```sh
x ccmd invalidate curl
```

示例: 清除所有缓存

```sh
x ccmd clear
```

示例: 使用自定义缓存目录

```sh
x ccmd setup /tmp/my-cache
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ccmd which](/mod/ccmd/which.md) | 查看指定命令的缓存文件路径 |
| [x ccmd clear](/mod/ccmd/clear.md) | 清除所有缓存文件 |
| [x ccmd invalidate](/mod/ccmd/invalidate.md) | 清除指定命令的缓存，下次执行将重新生成 |
| [x ccmd setup](/mod/ccmd/setup.md) | 设置自定义缓存目录（默认使用系统临时目录） |
| [x ccmd teardown](/mod/ccmd/teardown.md) | 清理并删除自定义缓存目录设置 |
| [x ccmd exec](/mod/ccmd/exec.md) | 执行命令并缓存结果（默认子命令） |
| [x ccmd v1](/mod/ccmd/v1.md) | v1 API 接口（内部使用） |
| [x ccmd _x_cmd_advise_json](/mod/ccmd/_x_cmd_advise_json.md) | 生成 advise JSON（内部使用） |
