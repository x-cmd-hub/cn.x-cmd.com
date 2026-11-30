---
url: /mod/facl.md
---
# x facl

该模块提供更直观的方式来显示文件的访问控制列表 (ACL)。

## 例子

获取当前路径的文件访问控制列表

```sh
x facl
```

获取 test 文件的访问控制列表

```sh
x facl test
```

## 使用

```sh
x facl [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` |  |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x facl get](/mod/facl/get.md) | 获取文件访问控制列表 |
| [x facl set](/mod/facl/set.md) | 设置文件访问控制列表 |
