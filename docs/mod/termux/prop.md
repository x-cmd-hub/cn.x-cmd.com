---
url: /mod/termux/prop.md
---
# x termux prop

输出 Termux 详细的的系统属性信息(近千项), 基于 getprop 命令信息美化而成.

## 例子

采用 fzf 方式交互查看 Termux 属性信息, 等同于 -&gt; x termux pp ls

```sh
x termux pp
```

输出所有 Termux 属性信息, 并通过 grep 过滤指定属性

```sh
x termux pp | grep <property>
```

输出所有 Termux 属性信息, 并通过正则表达式过滤以 sms 开头的属性 等同于 -&gt; x termux pp ls ^sms

```sh
x termux pp ^sms
```

以 JSON 格式输出所有 Termux 属性信息, 并通过正则表达式过滤以 sms 开头的属性 等同于 -&gt; x termux pp ls -j ^sms

```sh
x termux pp -j ^sms
```

获取指定 Termux 属性信息 - gsm.sim.operator.alpha, 等同于 -&gt; getprop gsm.sim.operator.alpha

```sh
x termux pp get gsm.sim.operator.alpha
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x termux prop ls](#x-termux-prop-ls) | 输出所有 Termux 属性信息 -&gt; 这是 x termux pp 的默认子命令, |
| [x termux prop get](#x-termux-prop-get) | 获取指定 Termux 属性信息, 等同于 getprop 命令. 建议用户不如直接调用 getprop 命令. |


### x termux prop ls

输出所有 Termux 属性信息 -&gt; 这是 x termux pp 的默认子命令,


- **例子**:

输出所有 Termux 属性信息, 以 JSON 格式输出

```sh
x termux pp ls -j
```

- **使用**:

```sh
x termux prop|pp ls [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 正则表达式, 用于过滤 Termux 属性信息 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `-j`, `--json` | 输出所有 Termux 属性信息, 以 JSON 格式输出 |
| `-y`, `--yml` | 输出所有 Termux 属性信息, 以 YAML 格式输出 |


### x termux prop get

获取指定 Termux 属性信息, 等同于 getprop 命令. 建议用户不如直接调用 getprop 命令.


- **使用**:

```sh
x termux prop|pp get
```