---
url: /mod/theme/ls.md
---
# x theme ls

罗列所有主题

## 例子

罗列当前所有环境的主题信息

```sh
x theme ls --info
```

罗列最新版本的所有主题 (下载并使用最新版本的主题资源，资源默认缓存 1 天)

```sh
x theme ls --all --no-cache
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x theme ls --all](#x-theme-ls-all) | 罗列所有主题信息 |
| [x theme ls --info](#x-theme-ls-info) | 罗列当前所有环境的主题信息 (默认选项) |


### x theme ls --all

罗列所有主题信息


- **使用**:

```sh
x theme ls --all|-a|all
```

### x theme ls --info

罗列当前所有环境的主题信息 (默认选项)


- **使用**:

```sh
x theme ls --info|-i|info
```