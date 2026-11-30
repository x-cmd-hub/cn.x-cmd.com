---
url: /mod/webtop/home.md
---
# x webtop home

管理 webtop 容器映射的 HOME 目录

## 例子

显示 webtop 容器 HOME 目录的映射路径

```sh
x webtop home get
```

跳转到 x-webtop-40000 容器映射的 HOME 目录

```sh
x webtop home cd x-webtop-40000
```

删除 x-webtop-40000 容器映射的 HOME 目录

```sh
x webtop home rm x-webtop-40000
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x webtop home get](#x-webtop-home-get) | 显示 webtop 容器 HOME 目录的映射路径 |
| [x webtop home cd](#x-webtop-home-cd) | 跳转到 webtop 容器映射的 HOME 目录 |
| [x webtop home ls](#x-webtop-home-ls) | 查看 webtop 容器映射的 HOME 目录 (默认启用交互式 app) |
| [x webtop home rm](#x-webtop-home-rm) | 删除 webtop 容器映射的 HOME 目录 |


### x webtop home get

显示 webtop 容器 HOME 目录的映射路径


- **使用**:

```sh
x webtop home get
```

### x webtop home cd

跳转到 webtop 容器映射的 HOME 目录


- **使用**:

```sh
x webtop home cd <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | webtop 容器 |


### x webtop home ls

查看 webtop 容器映射的 HOME 目录 (默认启用交互式 app)


- **使用**:

```sh
x webtop home ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--app` | 启用交互式 app |
| `--raw` | 显示原始数据 |


### x webtop home rm

删除 webtop 容器映射的 HOME 目录


- **使用**:

```sh
x webtop home rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | webtop 容器 |
