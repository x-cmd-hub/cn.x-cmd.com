---
url: /mod/webtop/stop.md
---
# x webtop stop

停止 webtop 容器

## 例子

停止容器名为 x-webtop-40000 的容器

```sh
x webtop container stop x-webtop-40000
```

停止容器后缀名为 40000 的容器

```sh
x webtop container stop 40000
```

停止容器 ID 为 1c574bbf68f1 的容器

```sh
x webtop container stop --id 1c574bbf68f1
```

停止所有 webtop 容器

```sh
x webtop container stop --all
```

## 使用

```sh
x webtop stop [SUB_COMMAND] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x webtop stop --all](#x-webtop-stop-all) | 停止所有 webtop 容器 |


### x webtop stop --all

停止所有 webtop 容器


- **使用**:

```sh
x webtop stop --all|-a
```