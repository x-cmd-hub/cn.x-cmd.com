---
url: /mod/gh/browse.md
---
# x gh browse

使用浏览器打开 GitHub 资源

## 例子

使用浏览器打开当前目录的 GitHub 仓库

```sh
x gh browse
```

使用浏览器打开指定 &lt;owner&gt;/&lt;repo&gt; GitHub 仓库

```sh
x gh browse --repo <owner>/<repo>
```

使用浏览器打开指定 &lt;owner&gt;/&lt;repo&gt; GitHub 仓库中编号为 &lt;issue-number&gt; 的issue

```sh
x gh browse --repo <owner>/<repo> <issue-number>
```

## 使用

```sh
x gh browse|b <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | issue 或 pull request 编号 |
