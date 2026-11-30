---
url: /mod/clawhub/--cfg.md
---
# x clawhub --cfg

管理配置项（查看/设置/删除）

## 例子

输出 clawhub 模块的当前配置

```sh
x clawhub --cfg cat
```

切换回主站地址（镜像站同步不及时时可用）

```sh
x clawhub --cfg endpoint="https://clawhub.ai"
```

## 使用

```sh
x clawhub --cfg [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x clawhub --cfg clear](#x-clawhub-cfg-clear) | 清除当前会话设置的默认值, 恢复为配置记录默认值 |
| [x clawhub --cfg cat](#x-clawhub-cfg-cat) | 获取当前会话设置的所有默认值 |


### x clawhub --cfg clear

清除当前会话设置的默认值, 恢复为配置记录默认值


- **使用**:

```sh
x clawhub --cfg clear
```

### x clawhub --cfg cat

获取当前会话设置的所有默认值


- **使用**:

```sh
x clawhub --cfg cat
```