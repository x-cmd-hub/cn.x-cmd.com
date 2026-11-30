---
url: /mod/ossinsight/cfg.md
---
# x ossinsight cfg

管理 ossinsight 模块配置

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x ossinsight cfg get](#x-ossinsight-cfg-get) | 获取配置项 |
| [x ossinsight cfg set](#x-ossinsight-cfg-set) | 设置 OSSInsight 模块配置 |
| [x ossinsight cfg ls](#x-ossinsight-cfg-ls) | 列出当前配置 |


### x ossinsight cfg get

获取配置项


- **使用**:

```sh
x ossinsight cfg|--cfg get
```

### x ossinsight cfg set

设置 OSSInsight 模块配置


- **使用**:

```sh
x ossinsight cfg|--cfg set
```

### x ossinsight cfg ls

列出当前配置


- **例子**:

查看当前配置

```sh
x ossinsight cfg ls
```

查看端点配置

```sh
x ossinsight cfg get endpoint
```

- **使用**:

```sh
x ossinsight cfg|--cfg ls
```