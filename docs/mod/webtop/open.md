---
url: /mod/webtop/open.md
---
# x webtop open

用浏览器打开 webtop 容器桌面或查看相关资源网站

## 例子

以交互式 UI 选择可用的 webtop 容器并用浏览器打开

```sh
x webtop open
```

用浏览器打开 x-webtop-40000 容器的桌面

```sh
x webtop open x-webtop-40000
```

打开 webtop 官方 github

```sh
x webtop open github
```

打开 webtop 官方网站

```sh
x webtop open default
```

## 使用

```sh
x webtop open|o [SUB_COMMAND] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 容器 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x webtop open gh](#x-webtop-open-gh) | 打开 webtop 官方 github |
| [x webtop open default](#x-webtop-open-default) | 打开 webtop 官方网站 |


### x webtop open gh

打开 webtop 官方 github


- **使用**:

```sh
x webtop open|o gh|github
```

### x webtop open default

打开 webtop 官方网站


- **使用**:

```sh
x webtop open|o default
```