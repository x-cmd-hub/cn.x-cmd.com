---
url: /mod/uuid.md
---
# x uuid

生成 UUID（通用唯一标识符），支持 UUIDv4 和 UUIDv7 格式。 UUIDv7 是时间有序的（RFC 9562, 2024），天然可排序，数据库索引性能优于 UUIDv4。


::: tip
本模块从 `x rand uuid` 独立而来（v0.8.13 起），`x rand uuid` 现已指向 `x uuid`
:::

::: tip
需要更强的随机性和隐藏生成时间时用 v4（即 `x uuid get`）；在日志、排序等有序场景中，v7 是更好的选择
:::


## 例子

示例: 生成一个 UUID

```sh
x uuid
```

示例: 生成一个 UUID（优先使用系统命令，回退到 pv4）

```sh
x uuid get
```

示例: 生成一个 UUIDv7（优先利用系统 UUID 随机位 + 当前时间戳）

```sh
x uuid v7
```

示例: 生成一个 UUIDv4（优先系统命令，回退 urandom）

```sh
x uuid v4
```

示例: 从 UUIDv7 反算毫秒级时间戳

```sh
x uuid parsev7 "019dd021-c7c0-7xxx-xxxx-xxxxxxxxxxxx"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x uuid get](/mod/uuid/get.md) | 生成 UUID（优先使用系统 uuid/uuidgen 命令，不可用时回退到 pv4） |
| [x uuid v4](/mod/uuid/v4.md) | 生成 UUIDv4（优先使用系统命令，不可用时回退到纯 urandom 生成） |
| [x uuid pv4](/mod/uuid/pv4.md) | 纯 UUIDv4 生成（使用 /dev/urandom，不依赖系统 uuid/uuidgen 命令） |
| [x uuid v7](/mod/uuid/v7.md) | 生成 UUIDv7（RFC 9562 时间有序格式）。

优先利用系统 UUID 随机源（/proc/sys/kernel/random/uuid 或 uuid/uuidgen 命令）的随机位，搭配当前 v7 时间戳；

若系统无可用的 UUID 随机源，则回退到纯 UUIDv7（pv7）生成。 |
| [x uuid pv7](/mod/uuid/pv7.md) | 纯 UUIDv7 生成（使用 /dev/urandom，不依赖系统 uuid/uuidgen 命令） |
| [x uuid parsev7](/mod/uuid/parsev7.md) | 从 UUIDv7 字符串中提取编码的毫秒级 Unix 时间戳 |
