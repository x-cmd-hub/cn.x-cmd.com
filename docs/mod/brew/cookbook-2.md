---
url: /mod/brew/cookbook-2.md
---

<Terminal demo="/cookbook/mod/brew.2.cn.json" size="large" />

# x brew (2) - Homebrew 下载量统计与隐私设置

## 获取 Homebrew 官方统计的软件下载量数据

`x brew` 支持查看 `Homebrew` 核心程序包、cask 软件等的下载安装数据。

```sh
x brew analytics data
```

![x brew analytics data](/image/mod/brew.2_1.webp)

此外，还支持指定输出格式和查询的天数，如以 `CSV` 格式输出 `Homebrew` cask 软件最近 30 天中下载量前 10 的包。

```sh
x brew analytics data cask --csv --30 | head -n 10
```

## 关闭 Homebrew 的跟踪分析

`Homebrew` 默认会收集用户的使用数据，如软件安装、卸载、更新等操作数据，以优化软件的安装和使用体验。

如果你对此存在疑虑，可以运行以下命令关闭：

```sh
x brew analytics off
```


---
[更多] 如果想进一步了解 brew 模块，请浏览 x-cmd 官网 - x-cmd.com/mod/brew
