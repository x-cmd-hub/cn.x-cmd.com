---
url: /mod/coincap/--cfg.md
---
# x coincap --cfg

配置管理，可管理 apikey、请求默认代理等配置


::: info
- apikey: 设置 CoinCap Key 的 API 密钥
- proxy: 为 API 请求设置网络代理
:::


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x coincap --cfg cat](#x-coincap-cfg-cat) | 输出配置项 |
| [x coincap --cfg apikey=](#x-coincap-cfg-apikey) | 私人令牌 |
| [x coincap --cfg proxy=](#x-coincap-cfg-proxy) | 代理配置 |
| [x coincap --cfg set](#x-coincap-cfg-set) | 设置 CoinCap 配置 |


### x coincap --cfg cat

输出配置项


- **使用**:

```sh
x coincap --cfg cat
```

### x coincap --cfg apikey=

私人令牌


- **使用**:

```sh
x coincap --cfg apikey=
```

### x coincap --cfg proxy=

代理配置


- **使用**:

```sh
x coincap --cfg proxy=
```

### x coincap --cfg set

设置 CoinCap 配置


- **使用**:

```sh
x coincap --cfg set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x coincap --cfg set apikey=](#x-coincap-cfg-set-apikey) | apikey |
| [x coincap --cfg set proxy=](#x-coincap-cfg-set-proxy) | set proxy |


### x coincap --cfg set apikey=

apikey


- **使用**:

```sh
x coincap --cfg set apikey=
```

### x coincap --cfg set proxy=

set proxy


- **使用**:

```sh
x coincap --cfg set proxy=
```