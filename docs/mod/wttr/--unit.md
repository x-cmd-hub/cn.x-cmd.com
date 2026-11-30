---
url: /mod/wttr/--unit.md
---
# x wttr --unit

全局设置温度以及风速所用的单位; 默认使用 adapt（自动感应） 参数

## 例子

服务器根据请求地址采用合适的单位

```sh
x wttr --unit adapt
```

风速采用千米每小时计量单位，温度采用摄氏温度

```sh
x wttr --unit metric
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x wttr --unit adapt](#x-wttr-unit-adapt) | 服务器根据请求地址采用合适的单位 |
| [x wttr --unit uscs](#x-wttr-unit-uscs) | 风速采用英里每小时计量单位，温度采用华氏温度 |
| [x wttr --unit metric](#x-wttr-unit-metric) | 风速采用千米每小时计量单位，温度采用摄氏温度 |
| [x wttr --unit METRIC](#x-wttr-unit-metric) | 风速采用米每秒计量单位，温度采用摄氏温度 |


### x wttr --unit adapt

服务器根据请求地址采用合适的单位


- **使用**:

```sh
x wttr --unit adapt
```

### x wttr --unit uscs

风速采用英里每小时计量单位，温度采用华氏温度


- **使用**:

```sh
x wttr --unit uscs
```

### x wttr --unit metric

风速采用千米每小时计量单位，温度采用摄氏温度


- **使用**:

```sh
x wttr --unit metric
```

### x wttr --unit METRIC

风速采用米每秒计量单位，温度采用摄氏温度


- **使用**:

```sh
x wttr --unit METRIC
```