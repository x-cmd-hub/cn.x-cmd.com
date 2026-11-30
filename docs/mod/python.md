---
url: /mod/python.md
---
# x python

增强型 python 命令


::: info 继承 'python' 参数选项与指令
可查看 https://docs.python.org/ 官网

可通过 `x python --help` 命令查看更多信息
:::

## 介绍



python 模块致力于增强 python 用户在命令行中的用户体验。



## 尽力而为的一致



尽量与 python 命令保持一致。但因为会有增强所以会导致不同，例如


1. `x python me:hi.py`，python模块会先把 试着从 hub 中下载 该文件到本地，然后执行
2. 因为 1 的增强，如果你刚好想运行当前文件夹中 `me:hi.py`，只能够在前面加上 `./`: `x python ./me:hi.py`
3. 我们认为目录名中存在 ":" 的情况极为罕见，因此有如此设计。



## 加入 GPT 功能



如果你想知道如何使用 python 命令实现功能，可以采用 co ( copilot，简写为 `,` ): 例如 `x python , 如何设置一个 HTTP 服务器以提供所有位于 $HOME 的内容 `，就会返回 `python -m http.server --directory "$HOME"`



如果你需要以此查询相应的代码，可以采用 coco（code copilot, 简写为 `,,` ): 


1. `x python ,, 将 $HOME 目录下文件名放到 dict`
2. 我们会采用本地的 python 解析器 进行 lint，来检测语法的正确性。如果有问题，用户可以选择将问题和代码打包返回 gpt，重新提问。

## 使用

```sh
x python <#1> <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | python 脚本 |
| `#n` | 继承 `python` 子命令或参数选项 |
