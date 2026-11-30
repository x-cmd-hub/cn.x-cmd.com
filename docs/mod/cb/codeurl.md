---
url: /mod/cb/codeurl.md
---
# x cb codeurl

获取 Codeberg 资源地址

## 例子

获取 x-cmd/x-cmd 仓库默认分支的 README.md 原始文件地址

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd
```

获取 x-cmd/x-cmd 仓库 X 分支的 LICENSE/LICENSE.txt 原始文件地址

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd/src/branch/X/LICENSE/LICENSE.txt
```

## 使用

```sh
x cb codeurl <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 以 https://codeberg.org 开头的资源地址 |
