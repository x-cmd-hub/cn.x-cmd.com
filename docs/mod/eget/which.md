---
url: /mod/eget/which.md
---
# x eget which

查找 snap 缓存的 binary 完整路径（不解压、不下载，仅返回已缓存版本）

## 例子

按 owner/repo 查找缓存路径

```sh
x eget which BurntSushi/ripgrep
```

按裸名查找（自动通过 x install 反查 owner）

```sh
x eget which rg
```

用短名指定 forge

```sh
x eget which gh:cli/cli
```

按 owner/repo 查找缓存路径

```sh
x eget which BurntSushi/ripgrep
```

按裸名查找（自动通过 x install 反查 owner）

```sh
x eget which rg
```

用短名指定 forge

```sh
x eget which gh:cli/cli
```

## 使用

```sh
x eget which
```