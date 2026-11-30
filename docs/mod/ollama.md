---
url: /mod/ollama.md
---
# x ollama

本地部署大型语言模型的开源框架 ollama 的命令行客户端工具

## 例子

交互式 UI 查看和下载远程模型

```sh
x ollama la
```

查看本地已下载的模型

```sh
x ollama ls
```

把文件内容翻译为中文 （使用 alias 的方式）

```sh
@o --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

基于 CentOS 的维基百科内容进行聊天

```sh
x wkp extract CentOS | @o
```

把文件内容翻译为中文

```sh
x ollama chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

安装 ollama

```sh
x ollama install
```

下载 mistral 模型

```sh
x ollama pull mistral
```
## 介绍

x ollama 模块是本地部署大型语言模型的开源框架 ollama 的命令行客户端工具，由 x-cmd 驱动，主要使用 posix shell, awk 和 curl 来实现。

## 使用

```sh
x ollama [FLAGS] [SUB_COMMAND]
```

## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--help`, `-h` | ollama 帮助 |
| `--version`, `-v` | 显示版本信息 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ollama init](/mod/ollama/init.md) | 使用交互模式初始化配置 |
| [x ollama --cfg](/mod/ollama/--cfg.md) | 配置选项 |
| [x ollama chat](/mod/ollama/chat.md) | 与模型对话 |
| [x ollama install](/mod/ollama/install.md) | 安装 ollama |
| [x ollama uninstall](/mod/ollama/uninstall.md) | 卸载 ollama |
| [x ollama serve](/mod/ollama/serve.md) | 启动 ollama |
| [x ollama create](/mod/ollama/create.md) | 从 Modelfile 创建模型 |
| [x ollama la](/mod/ollama/la.md) | 交互式 UI 查看和下载远程模型 |
| [x ollama show](/mod/ollama/show.md) | 显示模型信息 |
| [x ollama run](/mod/ollama/run.md) | 运行模型 |
| [x ollama pull](/mod/ollama/pull.md) | 从注册表拉取模型 |
| [x ollama push](/mod/ollama/push.md) | 推送模型到注册表 |
| [x ollama help](/mod/ollama/help.md) | 帮助 |
| [x ollama ls](/mod/ollama/ls.md) | 查看本地已下载的模型 |
| [x ollama cp](/mod/ollama/cp.md) | 复制模型 |
| [x ollama rm](/mod/ollama/rm.md) | 移除模型 |
