---
url: /mod/webtop/pause.md
---
# x webtop pause

暂停 webtop 容器内的所有进程

## 例子

暂停 x-webtop-40000 容器内的所有进程

```sh
x webtop container pause x-webtop-40000
```

暂停容器 ID 为 1c574bbf68f1 容器内的进程

```sh
x webtop container pause --id 1c574bbf68f1
```

暂停所有 webtop 容器内的进程

```sh
x webtop container pause --all
```

## 使用

```sh
x webtop pause [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 容器 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x webtop pause --all](#x-webtop-pause-all) | 所有 webtop 容器 |


### x webtop pause --all

所有 webtop 容器


- **使用**:

```sh
x webtop pause --all|-a
```