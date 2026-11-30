---
url: /mod/install/--info.md
---
# x install --info

同时打印软件的安装方法和项目评分卡


::: tip 等价于先 x install --printinfo 再 x install --report：上半段是本地收录的安装方法，
下半段是 x-cmd-install-stat 拉来的项目评分卡。
:::


## 例子

查看 jq 的安装方法和项目评分卡

```sh
x install --info jq
```

## 使用

```sh
x install --info <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要查询的软件名 |
