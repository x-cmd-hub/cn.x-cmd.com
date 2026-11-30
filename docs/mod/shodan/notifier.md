---
url: /mod/shodan/notifier.md
---
# x shodan notifier

通知管理

## 例子

使用交互式用户界面列出通知管理人

```sh
x shodan notifier ls
```

使用终端表格列出通知管理人

```sh
x shodan notifier ll
```

查找默认管理人

```sh
x shodan notifier info default
```

删除 通知者

```sh
x shodan notifier rm <notifier ID>
```

列出所有的可用的联系方式

```sh
x shodan notifier provider
```

增加新的通知方式, 提供的联系方式为邮件， 描述是 email, 发送到的邮箱为 x-cmd@x-cmd.com

```sh
x shodan notifier create --provider email --description "offical email" -- x-cmd@x-cmd.com
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shodan notifier ls](#x-shodan-notifier-ls) | 使用交互式用户界面列出通知管理人 |
| [x shodan notifier ll](#x-shodan-notifier-ll) | 使用终端表格列出通知管理人 |
| [x shodan notifier info](#x-shodan-notifier-info) | 根据 ID 查找管理人信息 |
| [x shodan notifier rm](#x-shodan-notifier-rm) | 删除 通知者 |
| [x shodan notifier create](#x-shodan-notifier-create) | 增加通知者 |
| [x shodan notifier edit](#x-shodan-notifier-edit) | 编辑 通知者 |
| [x shodan notifier provider](#x-shodan-notifier-provider) | 列出所有的可用的联系方式 |


### x shodan notifier ls

使用交互式用户界面列出通知管理人


- **使用**:

```sh
x shodan notifier ls
```

### x shodan notifier ll

使用终端表格列出通知管理人


- **使用**:

```sh
x shodan notifier ll
```

### x shodan notifier info

根据 ID 查找管理人信息


- **使用**:

```sh
x shodan notifier info
```

### x shodan notifier rm

删除 通知者


- **使用**:

```sh
x shodan notifier rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 通知者 ID |


### x shodan notifier create

增加通知者


- **使用**:

```sh
x shodan notifier create [OPTIONS] [FLAGS]
```

- **选项**:


| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-p`, `--provider` |  | 通知方式 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-d`, `--description` | 描述 |
| `--` | 联系地址 |


### x shodan notifier edit

编辑 通知者


- **使用**:

```sh
x shodan notifier edit|ed
```

### x shodan notifier provider

列出所有的可用的联系方式


- **使用**:

```sh
x shodan notifier provider
```