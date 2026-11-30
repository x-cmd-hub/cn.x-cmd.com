---
url: /mod/bakman/restore.md
---
# x bakman restore

从备份恢复文件

## 例子

示例: 恢复最新版本

```sh
x bakman restore /path/to/config.json
```

示例: 恢复指定版本

```sh
x bakman restore /path/to/config.json 260319_075050
```

## 使用

```sh
x bakman restore <#1> <#2>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要恢复的文件路径 |
| `#2` | 备份版本时间戳（可选，默认最新） |
