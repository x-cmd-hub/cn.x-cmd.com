---
url: /mod/bwh/snapshot.md
---
# x bwh snapshot

管理 VPS 的快照。

## 例子

列出当前 VPS 的所有可用快照。

```sh
x bwh snapshot list
```

创建一个带有给定描述的新快照。

```sh
x bwh snapshot create <description>
```

删除指定的快照。

```sh
x bwh snapshot delete <fileName>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x bwh snapshot create](#x-bwh-snapshot-create) | 创建快照。 |
| [x bwh snapshot list](#x-bwh-snapshot-list) | 获取快照列表。 |
| [x bwh snapshot delete](#x-bwh-snapshot-delete) | 通过文件名删除快照。 |
| [x bwh snapshot restore](#x-bwh-snapshot-restore) | 通过文件名还原快照。 |
| [x bwh snapshot sticky](#x-bwh-snapshot-sticky) | 设置或删除粘性属性。 |
| [x bwh snapshot sticky-disable](#x-bwh-snapshot-sticky-disable) | 禁用设置或删除粘性属性的功能。 |
| [x bwh snapshot export](#x-bwh-snapshot-export) | 生成一个令牌，可以将快照转移到另一个实例。 |
| [x bwh snapshot import](#x-bwh-snapshot-import) | 从 VEID 和令牌标识的另一个实例中导入快照。 |


### x bwh snapshot create

创建快照。


- **使用**:

```sh
x bwh snapshot create
```

### x bwh snapshot list

获取快照列表。


- **使用**:

```sh
x bwh snapshot list
```

### x bwh snapshot delete

通过文件名删除快照。


- **使用**:

```sh
x bwh snapshot delete
```

### x bwh snapshot restore

通过文件名还原快照。


- **使用**:

```sh
x bwh snapshot restore
```

### x bwh snapshot sticky

设置或删除粘性属性。


- **使用**:

```sh
x bwh snapshot sticky
```

### x bwh snapshot sticky-disable

禁用设置或删除粘性属性的功能。


- **使用**:

```sh
x bwh snapshot sticky-disable
```

### x bwh snapshot export

生成一个令牌，可以将快照转移到另一个实例。


- **使用**:

```sh
x bwh snapshot export
```

### x bwh snapshot import

从 VEID 和令牌标识的另一个实例中导入快照。


- **使用**:

```sh
x bwh snapshot import
```