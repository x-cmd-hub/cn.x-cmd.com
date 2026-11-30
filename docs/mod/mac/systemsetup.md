---
url: /mod/mac/systemsetup.md
---
# x mac systemsetup

系统设置 (System Settings)

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac systemsetup report](#x-mac-systemsetup-report) | 显示系统设置报告，包括当前时区、启动磁盘、远程访问状态等 |
| [x mac systemsetup time](#x-mac-systemsetup-time) | 获取或设置系统时间 |
| [x mac systemsetup date](#x-mac-systemsetup-date) | 获取或设置系统日期 |
| [x mac systemsetup timezone](#x-mac-systemsetup-timezone) | 获取或设置当前时区 |
| [x mac systemsetup startupdisk](#x-mac-systemsetup-startupdisk) | 获取或设置启动磁盘 |
| [x mac systemsetup attr](#x-mac-systemsetup-attr) | 查询或设置系统属性 |


### x mac systemsetup report

显示系统设置报告，包括当前时区、启动磁盘、远程访问状态等


- **使用**:

```sh
x mac systemsetup|ss report
```

### x mac systemsetup time

获取或设置系统时间


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x mac systemsetup time get](#x-mac-systemsetup-time-get) | 获取系统时间 |
| [x mac systemsetup time set](#x-mac-systemsetup-time-set) | 设置系统时间 |


### x mac systemsetup time get

获取系统时间


- **使用**:

```sh
x mac systemsetup|ss time get
```

### x mac systemsetup time set

设置系统时间


- **使用**:

```sh
x mac systemsetup|ss time set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 时间 (hh:mm:ss) |


### x mac systemsetup date

获取或设置系统日期


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x mac systemsetup date get](#x-mac-systemsetup-date-get) | 获取系统日期 |
| [x mac systemsetup date set](#x-mac-systemsetup-date-set) | 设置系统日期 |


### x mac systemsetup date get

获取系统日期


- **使用**:

```sh
x mac systemsetup|ss date get
```

### x mac systemsetup date set

设置系统日期


- **使用**:

```sh
x mac systemsetup|ss date set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 日期 (mm:dd:yy) |


### x mac systemsetup timezone

获取或设置当前时区


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x mac systemsetup timezone ls](#x-mac-systemsetup-timezone-ls) | 列出系统支持的时区 |
| [x mac systemsetup timezone get](#x-mac-systemsetup-timezone-get) | 获取系统使用的时区 |
| [x mac systemsetup timezone set](#x-mac-systemsetup-timezone-set) | 设置系统使用的时区 |


### x mac systemsetup timezone ls

列出系统支持的时区


- **使用**:

```sh
x mac systemsetup|ss timezone|tz ls
```

### x mac systemsetup timezone get

获取系统使用的时区


- **使用**:

```sh
x mac systemsetup|ss timezone|tz get
```

### x mac systemsetup timezone set

设置系统使用的时区


- **使用**:

```sh
x mac systemsetup|ss timezone|tz set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 时区 |


### x mac systemsetup startupdisk

获取或设置启动磁盘


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x mac systemsetup startupdisk ls](#x-mac-systemsetup-startupdisk-ls) | 列出所有可用的启动磁盘 |
| [x mac systemsetup startupdisk get](#x-mac-systemsetup-startupdisk-get) | 获取系统使用的启动磁盘路径 |
| [x mac systemsetup startupdisk set](#x-mac-systemsetup-startupdisk-set) | 设置系统使用的启动磁盘路径 |


### x mac systemsetup startupdisk ls

列出所有可用的启动磁盘


- **使用**:

```sh
x mac systemsetup|ss startupdisk|sdisk ls
```

### x mac systemsetup startupdisk get

获取系统使用的启动磁盘路径


- **使用**:

```sh
x mac systemsetup|ss startupdisk|sdisk get
```

### x mac systemsetup startupdisk set

设置系统使用的启动磁盘路径


- **使用**:

```sh
x mac systemsetup|ss startupdisk|sdisk set <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 启动磁盘路径 |


### x mac systemsetup attr

查询或设置系统属性


- **例子**:

获取计算机进入睡眠前的空闲时间

```sh
x mac ss attr sleep
```

设置计算机进入睡眠前的空闲时间为 2 分钟

```sh
x mac ss attr sleep 2
```

- **使用**:

```sh
x mac systemsetup|ss attr <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 系统属性<br>`networktime` &#124; `wakeon-net` &#124; `wakeon-modem` &#124; `restart-freeze` &#124; `restart-powerfailure` ... |
| `#2` | 属性值 |
