---
url: /mod/gtb.md
---
# x gtb

搜索和浏览 Project Gutenberg 中的书籍. 关于 Project Gutenberg，请访问 https://www.gutenberg.org/

## 例子

示例: 列出所有可用的书籍

```sh
x gtb
```

示例: 搜索 Dumas 相关的书籍

```sh
x gtb search Dumas
```

示例: 使用交互式 UI 搜索 Shakespeare

```sh
x gtb search Shakespeare --app
```

示例: 使用交互方式浏览 ID 100 的书籍

```sh
x gtb show 100
```

示例: 获取 ID 100 书籍的原文

```sh
x gtb txt 100
```

示例: 用浏览器打开 ID 100 的书籍

```sh
x gtb open 100
```

示例: 使用 DDGo 搜索 dumas 相关内容

```sh
x gtb : dumas
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gtb search](/mod/gtb/search.md) | 搜索符合条件的书籍 |
| [x gtb meta](/mod/gtb/meta.md) | 查看书籍数据的存储位置和所有书籍 |
| [x gtb ddgo](/mod/gtb/ddgo.md) | 使用 DuckDuckGo 搜索相关信息 |
| [x gtb txt](/mod/gtb/txt.md) | 获取书籍的原文本内容 |
| [x gtb show](/mod/gtb/show.md) | 使用交互方式的浏览书籍内容 |
| [x gtb open](/mod/gtb/open.md) | 使用默认浏览器查看电子书籍 |
