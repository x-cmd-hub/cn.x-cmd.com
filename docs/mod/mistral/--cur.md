---
url: /mod/mistral/--cur.md
---
# x mistral --cur

当前会话默认值管理


::: info
- apikey: 设置 mistral Key 的 API 密钥
- model: 设置 mistral AI 的模型
- endpoint: 设置端点，非必需
- proxy: 为 API 请求设置网络代理
:::


## 使用

```sh
x mistral --cur [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mistral --cur clear](#x-mistral-cur-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x mistral --cur ls](#x-mistral-cur-ls) | 罗列当前会话设置的所有默认值 |


### x mistral --cur clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x mistral --cur clear
```

### x mistral --cur ls

罗列当前会话设置的所有默认值


- **使用**:

```sh
x mistral --cur ls
```