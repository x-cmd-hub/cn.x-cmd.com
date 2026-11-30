---
url: /mod/wkp/--cfg.md
---
# x wkp --cfg

配置管理，可管理代理、API 访问端点配置


::: info
- proxy: 为 API 请求设置网络代理
- endpoint: 设置 API 访问端点，非必需
:::


## 使用

```sh
x wkp --cfg [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `proxy=` &#124; `endpoint=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x wkp --cfg clear](#x-wkp-cfg-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x wkp --cfg cat](#x-wkp-cfg-cat) | 获取当前会话设置的所有默认值 |


### x wkp --cfg clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x wkp --cfg clear
```

### x wkp --cfg cat

获取当前会话设置的所有默认值


- **使用**:

```sh
x wkp --cfg cat
```