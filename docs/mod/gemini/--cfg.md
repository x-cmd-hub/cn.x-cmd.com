---
url: /mod/gemini/--cfg.md
---
# x gemini --cfg

配置管理，可管理 apikey、请求默认代理等配置


::: info
- apikey: 设置 gemini Key 的 API 密钥
- model: 设置 gemini AI 的模型
- temperature: 设置 gemini AI 生成文本的随机性
- proxy: 为 API 请求设置网络代理
:::


## 例子

设置默认使用 gemini-3-pro-preview 模型

```sh
x gemini --cfg model="gemini-3-pro-preview"
```

输出 gemini 模块的当前配置

```sh
x gemini --cfg cat
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gemini --cfg cat](#x-gemini-cfg-cat) | 输出配置项 |
| [x gemini --cfg apikey=](#x-gemini-cfg-apikey) | 私人令牌 |
| [x gemini --cfg model=](#x-gemini-cfg-model) | 模型选择 |
| [x gemini --cfg proxy=](#x-gemini-cfg-proxy) | 代理配置 |
| [x gemini --cfg endpoint=](#x-gemini-cfg-endpoint) | API 访问端点. [默认: https://generativelanguage.googleapis.com] |
| [x gemini --cfg set](#x-gemini-cfg-set) | 设置 gemini 配置 |
| [x gemini --cfg rm](#x-gemini-cfg-rm) | 删除指定配置项 |


### x gemini --cfg cat

输出配置项


- **使用**:

```sh
x gemini --cfg cat
```

### x gemini --cfg apikey=

私人令牌


- **使用**:

```sh
x gemini --cfg apikey=
```

### x gemini --cfg model=

模型选择


- **使用**:

```sh
x gemini --cfg model=
```

### x gemini --cfg proxy=

代理配置


- **使用**:

```sh
x gemini --cfg proxy=
```

### x gemini --cfg endpoint=

API 访问端点. [默认: https://generativelanguage.googleapis.com]


- **使用**:

```sh
x gemini --cfg endpoint=
```

### x gemini --cfg set

设置 gemini 配置


- **使用**:

```sh
x gemini --cfg set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy` &#124; `endpoint=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gemini --cfg set apikey=](#x-gemini-cfg-set-apikey) | apikey |
| [x gemini --cfg set model=](#x-gemini-cfg-set-model) | 模型选择 |
| [x gemini --cfg set proxy=](#x-gemini-cfg-set-proxy) | set proxy |
| [x gemini --cfg set endpoint=](#x-gemini-cfg-set-endpoint) | API 访问端点. [默认: https://generativelanguage.googleapis.com] |


### x gemini --cfg set apikey=

apikey


- **使用**:

```sh
x gemini --cfg set apikey=
```

### x gemini --cfg set model=

模型选择


- **使用**:

```sh
x gemini --cfg set model=
```

### x gemini --cfg set proxy=

set proxy


- **使用**:

```sh
x gemini --cfg set proxy=
```

### x gemini --cfg set endpoint=

API 访问端点. [默认: https://generativelanguage.googleapis.com]


- **使用**:

```sh
x gemini --cfg set endpoint=
```

### x gemini --cfg rm

删除指定配置项


- **使用**:

```sh
x gemini --cfg rm
```