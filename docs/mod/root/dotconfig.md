---
url: /mod/root/dotconfig.md
---
# x root dotconfig

将 x-cmd 模块配置映射到 ~/.config，方便 chezmoi 等工具进行全局同步

## 例子

激活 dotconfig 链接，将配置移动到 ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

查看 dotconfig 链接的当前状态

```sh
x root dotconfig status
```

检查 dotconfig 是否已激活

```sh
x root dotconfig isactivated
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x root dotconfig activate](#x-root-dotconfig-activate) | 激活 dotconfig 链接，将配置目录移动到 ~/.config/x-cmd-cfg 并创建符号链接 |
| [x root dotconfig isactivated](#x-root-dotconfig-isactivated) | 检查 dotconfig 链接是否已激活 |
| [x root dotconfig status](#x-root-dotconfig-status) | 显示 dotconfig 链接的当前状态 |


### x root dotconfig activate

激活 dotconfig 链接，将配置目录移动到 ~/.config/x-cmd-cfg 并创建符号链接


- **使用**:

```sh
x root dotconfig activate
```

### x root dotconfig isactivated

检查 dotconfig 链接是否已激活


- **使用**:

```sh
x root dotconfig isactivated
```

### x root dotconfig status

显示 dotconfig 链接的当前状态


- **使用**:

```sh
x root dotconfig status
```