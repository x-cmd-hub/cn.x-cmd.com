---
url: /mod/root.md
---
# x root

x-cmd 根目录管理

## 例子

查看 x-cmd 根目录实际指向的路径

```sh
x root repoint
```

把根目录实例文件夹迁移到 ~/disk2/x-cmd-root，原路径 ___X_CMD_ROOT 保留为指向它的符号链接

```sh
x root repoint apply ~/disk2/x-cmd-root
```

撤销 repoint，把根目录实例文件夹移回默认路径

```sh
x root repoint revoke
```

列出 x-cmd 所有关键变量和对应的目录路径

```sh
x root
```

激活 dotconfig 链接，将配置移动到 ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x root ls](/mod/root/ls.md) | 列出 x-cmd 所有关键变量和对应的目录路径 |
| [x root repoint](/mod/root/repoint.md) | 管理 x-cmd 根目录（`___X_CMD_ROOT`）的实际指向 — 把根目录实例文件夹迁移到其它位置，原位置留下符号链接 |
| [x root dotconfig](/mod/root/dotconfig.md) | 将 x-cmd 模块配置映射到 ~/.config，方便 chezmoi 等工具进行全局同步 |
