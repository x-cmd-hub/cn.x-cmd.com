---
url: /mod/env/var.md
---
# x env var

备份或恢复环境

## 例子

恢复备份的 HELLO 环境变量

```sh
x env var recover HELLO
```

恢复所有变量所记录的环境

```sh
x env var recoverall
```

把当前 node 的 PATH 记录在叫 np 和 jp 的变量中; 备份版本为 node 的环境

```sh
np=<node_PATH>; jp=<java_PATH> x env var backup np jp
```

恢复 np 和 jp 变量中所记录的环境

```sh
x env var recover np jp
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x env var backup](#x-env-var-backup) | 备份环境变量 |
| [x env var get_backup](#x-env-var-get-backup) | 查看备份的环境变量的值 |


### x env var backup

备份环境变量


- **使用**:

```sh
x env var backup
```

### x env var get_backup

查看备份的环境变量的值


- **使用**:

```sh
x env var get_backup
```