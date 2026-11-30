---
url: /mod/webtop/unpause.md
---
# x webtop unpause

取消暂停 webtop 容器内的进程

## 例子

取消暂停 x-webtop-40000 容器内的所有进程

```sh
x webtop container unpause x-webtop-40000
```

取消暂停容器 ID 为 1c574bbf68f1 容器内的进程

```sh
x webtop container unpause --id 1c574bbf68f1
```

取消暂停所有 webtop 容器内的进程

```sh
x webtop container unpause --all
```

## 使用

```sh
x webtop unpause [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 容器 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x webtop unpause --all](#x-webtop-unpause-all) | 所有 webtop 容器 |


### x webtop unpause --all

所有 webtop 容器


- **使用**:

```sh
x webtop unpause --all|-a
```