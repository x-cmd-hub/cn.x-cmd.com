---
url: /mod/kimi/--cur.md
---
# x kimi --cur

当前会话默认值管理


::: info
- apikey: 设置 kimi code Key 的 API 密钥
- model: 设置 kimi code AI 的模型
- endpoint: 设置端点，非必需
- proxy: 为 API 请求设置网络代理
:::


## 使用

```sh
x kimi --cur [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x kimi --cur clear](#x-kimi-cur-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x kimi --cur ls](#x-kimi-cur-ls) | 罗列当前会话设置的所有默认值 |


### x kimi --cur clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x kimi --cur clear
```

### x kimi --cur ls

罗列当前会话设置的所有默认值


- **使用**:

```sh
x kimi --cur ls
```