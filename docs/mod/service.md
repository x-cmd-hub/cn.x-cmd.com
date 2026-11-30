---
url: /mod/service.md
---
# x service

管理系统服务的启动、停止、重启、状态查看等操作。

支持查看服务日志、检查服务存活状态、暂停/恢复服务等功能。


::: tip 服务名可以带或不带 .service 后缀。
使用 log 子命令可以查看服务的实时日志输出。
:::


## 例子

示例: 启动 nginx 服务

```sh
x service start nginx
```

示例: 停止 nginx 服务

```sh
x service stop nginx
```

示例: 重启 nginx 服务

```sh
x service restart nginx
```

示例: 查看 nginx 服务状态

```sh
x service status nginx
```

示例: 查看 nginx 服务日志

```sh
x service log nginx
```

示例: 检查 nginx 服务是否存活

```sh
x service isalive nginx
```

示例: 暂停 nginx 服务

```sh
x service pause nginx
```

示例: 恢复 nginx 服务

```sh
x service resume nginx
```

示例: 注册 myservice 开机自启动

```sh
x service install myservice
```

示例: 取消 myservice 开机自启动

```sh
x service uninstall myservice
```

## 使用

```sh
x service [SUB_COMMAND] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 服务名称 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x service start](/mod/service/start.md) | 启动指定服务 |
| [x service stop](/mod/service/stop.md) | 停止指定服务 |
| [x service restart](/mod/service/restart.md) | 重启指定服务 |
| [x service status](/mod/service/status.md) | 查看服务状态 |
| [x service log](/mod/service/log.md) | 查看服务日志 |
| [x service isalive](/mod/service/isalive.md) | 检查服务是否存活运行 |
| [x service pause](/mod/service/pause.md) | 暂停服务 |
| [x service resume](/mod/service/resume.md) | 恢复暂停的服务 |
| [x service rm](/mod/service/rm.md) | 移除服务 |
| [x service install](/mod/service/install.md) | 注册开机自启动（生成 launchd plist 或 systemd unit） |
| [x service uninstall](/mod/service/uninstall.md) | 取消开机自启动 |
