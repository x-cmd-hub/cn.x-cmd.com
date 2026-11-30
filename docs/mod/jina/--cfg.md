---
url: /mod/jina/--cfg.md
---
# x jina --cfg

配置管理，可管理 apikey、请求默认代理等配置

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x jina --cfg cat](#x-jina-cfg-cat) | 输出配置项 |
| [x jina --cfg apikey=](#x-jina-cfg-apikey) | 私人令牌 |
| [x jina --cfg embedModel=](#x-jina-cfg-embedmodel) | Embedding 模型选择 |
| [x jina --cfg rerankerModel=](#x-jina-cfg-rerankermodel) | 信息检索模型选择 |
| [x jina --cfg proxy=](#x-jina-cfg-proxy) | 代理配置 |
| [x jina --cfg set](#x-jina-cfg-set) | 设置 jina 配置 |
| [x jina --cfg rm](#x-jina-cfg-rm) | 删除指定配置项 |


### x jina --cfg cat

输出配置项


- **使用**:

```sh
x jina --cfg|cfg cat
```

### x jina --cfg apikey=

私人令牌


- **使用**:

```sh
x jina --cfg|cfg apikey=
```

### x jina --cfg embedModel=

Embedding 模型选择


- **使用**:

```sh
x jina --cfg|cfg embedModel=
```

### x jina --cfg rerankerModel=

信息检索模型选择


- **使用**:

```sh
x jina --cfg|cfg rerankerModel=
```

### x jina --cfg proxy=

代理配置


- **使用**:

```sh
x jina --cfg|cfg proxy=
```

### x jina --cfg set

设置 jina 配置


- **使用**:

```sh
x jina --cfg|cfg set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `embedModel=` &#124; `rerankerModel=` &#124; `proxy` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x jina --cfg set apikey=](#x-jina-cfg-set-apikey) | apikey |
| [x jina --cfg set embedModel=](#x-jina-cfg-set-embedmodel) | Embedding 模型选择 |
| [x jina --cfg set rerankerModel=](#x-jina-cfg-set-rerankermodel) | 信息检索模型选择 |
| [x jina --cfg set proxy=](#x-jina-cfg-set-proxy) | set proxy |


### x jina --cfg set apikey=

apikey


- **使用**:

```sh
x jina --cfg|cfg set apikey=
```

### x jina --cfg set embedModel=

Embedding 模型选择


- **使用**:

```sh
x jina --cfg|cfg set embedModel=
```

### x jina --cfg set rerankerModel=

信息检索模型选择


- **使用**:

```sh
x jina --cfg|cfg set rerankerModel=
```

### x jina --cfg set proxy=

set proxy


- **使用**:

```sh
x jina --cfg|cfg set proxy=
```

### x jina --cfg rm

删除指定配置项


- **使用**:

```sh
x jina --cfg|cfg rm
```