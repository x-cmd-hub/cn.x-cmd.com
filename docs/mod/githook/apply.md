---
url: /mod/githook/apply.md
---
# x githook apply

根据 githook yml 配置文件，在当前的 .git 目录下生成 githook 执行文件，并在当前 git 仓库中激活

## 使用

```sh
x githook apply <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 用户可指定 githook yml 配置文件的路径。默认为 .x-cmd/git/hook.yml |
