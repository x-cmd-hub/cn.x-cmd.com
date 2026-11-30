---
url: /mod/bakman.md
---
# x bakman

简单的文件备份和恢复工具。



功能特性：
- 自动为文件添加时间戳备份
- 支持列出、恢复和清理历史备份
- 备份文件按原始路径结构存储


::: tip 备份存储位置: $___X_CMD_ROOT_DATA/bakman/
时间戳格式: YYMMDD_HHMMSS
:::


## 例子

示例: 备份单个文件

```sh
x bakman backup /path/to/config.json
```

示例: 批量备份多个配置文件

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

示例: 列出所有备份

```sh
x bakman list
```

示例: 列出指定文件的所有备份版本

```sh
x bakman list /path/to/config.json
```

示例: 恢复到最新版本

```sh
x bakman restore /path/to/config.json
```

示例: 恢复到指定版本

```sh
x bakman restore /path/to/config.json 260319_075050
```

示例: 显示最新备份的完整路径

```sh
x bakman latest /path/to/config.json
```

示例: 清理旧备份，保留最新的5个（默认）

```sh
x bakman clean /path/to/config.json
```

示例: 自定义保留数量，保留最新的10个

```sh
x bakman clean /path/to/config.json 10
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x bakman backup](/mod/bakman/backup.md) | 创建带时间戳的文件备份 |
| [x bakman restore](/mod/bakman/restore.md) | 从备份恢复文件 |
| [x bakman list](/mod/bakman/list.md) | 列出备份文件 |
| [x bakman clean](/mod/bakman/clean.md) | 清理旧备份，保留指定数量的最新备份 |
| [x bakman latest](/mod/bakman/latest.md) | 显示文件的最新备份路径 |
