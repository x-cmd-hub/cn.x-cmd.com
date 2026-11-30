---
url: /mod/pip.md
---
# x pip

增强型 pip 命令


::: info 继承 'pip' 参数选项与指令
可查看 https://pip.pypa.io/en/stable/ 官网

可通过 `x pip help` 命令查看更多信息
:::


## 使用

```sh
x pip [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `pip` 子命令或参数选项 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x pip --nv](#x-pip-nv) | 使用交互式 UI 来选择需要安装的应用 |
| [x pip install](#x-pip-install) | 安装软件包 |
| [x pip audit](#x-pip-audit) | 扫描 Python 环境中是否存在已知漏洞的包 |


### x pip --nv

使用交互式 UI 来选择需要安装的应用


- **使用**:

```sh
x pip --nv
```

### x pip install

安装软件包


- **使用**:

```sh
x pip install <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 应用程序名 |


### x pip audit

扫描 Python 环境中是否存在已知漏洞的包


- **使用**:

```sh
x pip audit
```