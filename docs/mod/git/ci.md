---
url: /mod/git/ci.md
---
# x git ci

记录对仓库的更改，支持 AI 自动生成提交信息


::: tip 不带 `-m` 参数时，自动调用 AI 根据 `git diff` 生成符合 Conventional Commits 规范的提交信息。
传入 `-m` 时使用指定的提交信息。其他参数透传给原生 `git commit`。
:::


## 例子

示例: AI 自动生成提交信息（基于 git diff）

```sh
x git ci
```

示例: 指定提交信息

```sh
x git ci -m 'feat: add user login'
```

示例: 指定消息+作者，组合使用

```sh
x git ci -m 'fix: typo' --author='name@email.com'
```

## 使用

```sh
x git ci|commit <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `git commit` 参数（--amend, --author, -S 等） |
