---
url: /mod/umami/cfg.md
---
# x umami cfg

管理 umami 模块配置

## 使用

```sh
x umami cfg|--cfg [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x umami cfg cat](#x-umami-cfg-cat) | 输出配置项 |
| [x umami cfg set](#x-umami-cfg-set) | 设置 Umami 模块配置 |


### x umami cfg cat

输出配置项


- **使用**:

```sh
x umami cfg|--cfg cat
```

### x umami cfg set

设置 Umami 模块配置


- **例子**:

设置访问令牌

```sh
x umami cfg set token=<your-token>
```

设置令牌和端点

```sh
x umami cfg set token=<token> endpoint=<endpoint>
```

使用指定 profile 设置令牌

```sh
x umami cfg set token=<token> --profile myprofile
```

查看当前配置

```sh
x umami cfg cat
```

- **使用**:

```sh
x umami cfg|--cfg set <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |
