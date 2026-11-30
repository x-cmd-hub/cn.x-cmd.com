---
url: /mod/gh/codeurl.md
---
# x gh codeurl

获取 GitHub 资源地址

## 例子

获取 x-cmd/x-cmd 仓库默认分支的 README.md 原始文件地址

```sh
x gh codeurl https://github.com/x-cmd/x-cmd
```

获取 x-cmd/x-cmd 仓库 X 分支的 LICENSE/LICENSE.txt 原始文件地址

```sh
x gh codeurl https://github.com/x-cmd/x-cmd/blob/X/LICENSE/LICENSE.txt
```

获取 koalaman/shellcheck 仓库的 GitHub-Actions wiki 文章的原始文件地址

```sh
x gh codeurl https://github.com/koalaman/shellcheck/wiki/GitHub-Actions
```

## 使用

```sh
x gh codeurl <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 以 https://github.com 开头的资源地址 |
