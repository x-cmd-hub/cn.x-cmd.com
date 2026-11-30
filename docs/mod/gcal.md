---
url: /mod/gcal.md
---
# x gcal

本增强模块为 GNU gcal 提供了封装，便于用户进行配置与行为自定义，并进一步增强其实用功能。

## 例子

启动交互式配置，设置国家代码和日历格式

```sh
x gcal --init
```

打印本月日历

```sh
x gcal
```

打印 2025 年的日历

```sh
x gcal 2025
```

列出所有支持的节假日国家代码

```sh
x gcal cc
```

配置日历以使用中国法定节假日

```sh
x gcal --cfg cc=CN
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gcal -hh](/mod/gcal/-hh.md) | 显示扩展帮助文本并退出程序 |
| [x gcal -L](/mod/gcal/-L.md) | 显示软件许可证并退出程序 |
| [x gcal -V](/mod/gcal/-V.md) | 显示版本信息并退出程序 |
| [x gcal -p](/mod/gcal/-p.md) | 通过外部 `less` 分页器输出结果 |
| [x gcal init](/mod/gcal/init.md) | 使用交互模式初始化配置 |
| [x gcal cfg](/mod/gcal/cfg.md) | 管理配置文件和偏好设置，例如国家代码和日历类型 |
| [x gcal cur](/mod/gcal/cur.md) | 当前会话默认值管理 |
| [x gcal cc](/mod/gcal/cc.md) | 显示支持的国家节假日代码列表 |
| [x gcal --runmain](/mod/gcal/--runmain.md) | 直接执行 gcal 命令（会优先使用系统已安装的 gcal，否则使用 pixi exec 提供的 gcal） |
