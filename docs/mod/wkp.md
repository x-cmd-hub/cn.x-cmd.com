---
url: /mod/wkp.md
---
# x wkp

用于搜索维基百科和获取文章摘要

## 例子

示例: 在维基百科上搜索 'AI'

```sh
x wkp search AI
```

示例: 使用交互式 UI 搜索并查看结果

```sh
x wkp search AI --app
```

示例: 获取 'OpenAI' 的文章摘要

```sh
x wkp extract OpenAI
```

示例: 搜索并显示第一个结果的摘要

```sh
x wkp hop Python
```

示例: 获取 'pythen' 的搜索建议

```sh
x wkp suggest pythen
```

示例: 使用 DDGo 在维基百科搜索 OpenAI

```sh
x wkp : OpenAI
```

示例: 用浏览器打开 Linux 词条页面

```sh
x wkp open Linux
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x wkp extract](/mod/wkp/extract.md) | 获取页面的摘录 |
| [x wkp search](/mod/wkp/search.md) | 根据标题搜索维基百科页面 |
| [x wkp suggest](/mod/wkp/suggest.md) | 获取用于查询的维基百科搜索建议 |
| [x wkp hop](/mod/wkp/hop.md) | 搜索页面标题并输出第一个结果的摘录 |
| [x wkp ddgo](/mod/wkp/ddgo.md) | 使用 DuckDuckGo 在维基百科中搜索相关信息 |
| [x wkp open](/mod/wkp/open.md) | 用默认浏览器打开搜索的维基百科页面 |
| [x wkp init](/mod/wkp/init.md) | 使用交互模式初始化配置 |
| [x wkp --cur](/mod/wkp/--cur.md) | 当前会话默认值管理 |
| [x wkp --cfg](/mod/wkp/--cfg.md) | 配置管理，可管理代理、API 访问端点配置 |
