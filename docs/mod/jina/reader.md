---
url: /mod/jina/reader.md
---
# x jina reader

获取网页信息

## 例子

获取 x-cmd 网站的内容，以 Markdown 格式返回

```sh
x jina reader https://x-cmd.com
```

获取 x-cmd 网站的内容，以 HTML 格式返回

```sh
x jina reader --html https://x-cmd.com
```

获取 x-cmd 网站的内容，不使用本地和服务器上的缓存

```sh
x jina reader --nocache https://x-cmd.com
```

## 使用

```sh
x jina reader|r [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 网址 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--html` | 以 html 格式输出结果 |
| `--txt` | 以 txt 格式输出结果 |
| `--md` | 以 markdown 格式输出结果 |
| `--nocache` | 不使用本地和服务器上的缓存 |
| `--screenshot` | 获取网页截图 |
| `--imagecaption` | 描述网站上的图片内容 |
