---
url: /mod/wttr.md
---
# x wttr

wttr 是一个天气预报模块，通过 wttr.in 获取任意地点的实时天气信息及 3 天预报。支持城市、机场（IATA 代码）、GPS 坐标和区域代码查询。还可以查看月相和自定义温度/风速单位。

## 例子

示例: 查看当前位置的天气

```sh
x wttr
```

示例: 查看中山市的天气

```sh
x wttr zhongshan
```

示例: 查看北京的天气

```sh
x wttr Beijing
```

示例: 查看当前月相

```sh
x wttr moon
```

示例: 查看指定日期的月相

```sh
x wttr moon@2024-01-01
```

示例: 使用交互式 app 查看天气

```sh
x wttr --app
```

示例: 查看当天天气 (简洁格式)

```sh
x wttr --api "?1n"
```

示例: 使用公制单位显示天气

```sh
x wttr --unit m
```

示例: 使用英制单位显示天气

```sh
x wttr --unit u
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x wttr :help](/mod/wttr/:help.md) | 查看 wttr.in 官方 help 文档 |
| [x wttr --app](/mod/wttr/--app.md) | 显示当前位置的天气预报 |
| [x wttr --api](/mod/wttr/--api.md) | 提供指定的参数 |
| [x wttr --unit](/mod/wttr/--unit.md) | 全局设置温度以及风速所用的单位; 默认使用 adapt（自动感应） 参数 |
