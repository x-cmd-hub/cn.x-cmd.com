---
url: /mod/bwh/info.md
---
# x bwh info

查看 VPS 的详细信息。

## 例子

获取 VPS 信息并打印至终端

```sh
x bwh info get
```

查看正在运行的 VPS 信息

```sh
x bwh info live
```

获取目前正在使用和可选择安装的 VPS 系统信息

```sh
x bwh info availableos
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x bwh info get](#x-bwh-info-get) | 获取 VPS 信息 |
| [x bwh info live](#x-bwh-info-live) | 查看正在运行的 VPS 信息 |
| [x bwh info availableos](#x-bwh-info-availableos) | 获取已安装和可用的 VPS 系统信息 |
| [x bwh info auditlog](#x-bwh-info-auditlog) | 返回带有 Kiwivm 中审核日志下显示的详细审核日志的数组。 |
| [x bwh info ratelimit](#x-bwh-info-ratelimit) | 当您在很短的时间内执行太多的 API 呼叫时，Kiwivm API 可能会在几分钟内开始删除请求。此通话允许监视此问题。 |
| [x bwh info rawusagestats](#x-bwh-info-rawusagestats) | 返回一个二维阵列，其中具有 Kiwivm 中详细统计数据的详细用法统计信息。 |
| [x bwh info suspensiondetails](#x-bwh-info-suspensiondetails) | 检索与服务悬挂有关的信息。 |
| [x bwh info brief](#x-bwh-info-brief) | 提供数据用量以及下次清零日期的简短报告 |


### x bwh info get

获取 VPS 信息


- **使用**:

```sh
x bwh info get
```

### x bwh info live

查看正在运行的 VPS 信息


- **使用**:

```sh
x bwh info live
```

### x bwh info availableos

获取已安装和可用的 VPS 系统信息


- **使用**:

```sh
x bwh info availableos
```

### x bwh info auditlog

返回带有 Kiwivm 中审核日志下显示的详细审核日志的数组。


- **使用**:

```sh
x bwh info auditlog
```

### x bwh info ratelimit

当您在很短的时间内执行太多的 API 呼叫时，Kiwivm API 可能会在几分钟内开始删除请求。此通话允许监视此问题。


- **使用**:

```sh
x bwh info ratelimit
```

### x bwh info rawusagestats

返回一个二维阵列，其中具有 Kiwivm 中详细统计数据的详细用法统计信息。


- **使用**:

```sh
x bwh info rawusagestats
```

### x bwh info suspensiondetails

检索与服务悬挂有关的信息。


- **使用**:

```sh
x bwh info suspensiondetails
```

### x bwh info brief

提供数据用量以及下次清零日期的简短报告


- **使用**:

```sh
x bwh info brief
```