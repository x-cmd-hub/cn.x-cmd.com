---
url: /mod/shodan/alert.md
---
# x shodan alert

网络警报管理

## 例子

交互式 UI 查看网络警报详细信息

```sh
x shodan alert ls
```

终端表格查看网络警报详细信息

```sh
x shodan alert ll
```

根据 Alert ID 删除警报

```sh
x shodan alert rm <alert ID>
```

把修改警报所绑定的 IP 地址改为 1.1.1.1

```sh
x shodan alert edit <alert ID> 1.1.1.1
```

获取一个网络警报的详细信息

```sh
x shodan alert info <alert ID>
```

创建一个名为 "google" 的 Shodan 警报，针对目标主机8.8.8.8。警报将在300秒后过期

```sh
x shodan alert create google 8.8.8.8 --expire 300
```

查看可用的 触发器名字,匹配规则和描述

```sh
x shodan alert trigger ls
```

用终端表格展示数据

```sh
x shodan alert trigger ll
```

将指定触发器添加到指定的警报ID:&lt;Alert ID&gt; 中。该触发器将监视目标主机 8.8.8.8 的端口 22。

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

当监视到 &lt;trigger name&gt; 的情况时触发警报

```sh
x shodan alert trigger enable <Alert ID> <trigger name>
```

从白名单中移除；重新开始为指定的触发器接收通知

```sh
x shodan alert trigger rm <Alert ID> <trigger name>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x shodan alert ls](#x-shodan-alert-ls) | 交互式 UI 查看网络警报详细信息 |
| [x shodan alert ll](#x-shodan-alert-ll) | 终端表格查看网络警报详细信息 |
| [x shodan alert info](#x-shodan-alert-info) | 获取一个网络警报的详细信息 |
| [x shodan alert create](#x-shodan-alert-create) | 创建一个警报来监视一个网络范围 |
| [x shodan alert rm](#x-shodan-alert-rm) | 删除一个警报 |
| [x shodan alert edit](#x-shodan-alert-edit) | 编辑警报中监视的网络. |
| [x shodan alert trigger](#x-shodan-alert-trigger) | 触发器管理 |


### x shodan alert ls

交互式 UI 查看网络警报详细信息


- **使用**:

```sh
x shodan alert ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 CSV 格式输出获取数据 |
| `--app` | 交互式 UI 展示数据 |


### x shodan alert ll

终端表格查看网络警报详细信息


- **使用**:

```sh
x shodan alert ll
```

### x shodan alert info

获取一个网络警报的详细信息


- **使用**:

```sh
x shodan alert info [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 一个警报的ID |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 CSV 格式输出获取数据 |
| `--app` | 用终端表格展示数据 |


### x shodan alert create

创建一个警报来监视一个网络范围


- **使用**:

```sh
x shodan alert create [FLAGS] <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 警报的名称 |
| `#2` | ip |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--expire` | 警报应保持活动状态的秒数 |
| `--json` | 以 JSON 格式输出获取数据 |
| `--app` | yml 表格展示数据 |


### x shodan alert rm

删除一个警报


- **使用**:

```sh
x shodan alert rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 一个警报的ID |


### x shodan alert edit

编辑警报中监视的网络.


- **使用**:

```sh
x shodan alert edit|ed [FLAGS] <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 一个警报的ID |
| `#2` | ip |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出获取数据 |
| `--app` | yml 表格展示数据 |


### x shodan alert trigger

触发器管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x shodan alert trigger add](#x-shodan-alert-trigger-add) | 加入到白名单, 忽略与触发器匹配的指定服务 |
| [x shodan alert trigger rm](#x-shodan-alert-trigger-rm) | 从白名单中移除；重新开始为指定的触发器接收通知 |
| [x shodan alert trigger enable](#x-shodan-alert-trigger-enable) | 启用触发器；当指定的触发条件满足时，接收通知 |
| [x shodan alert trigger disable](#x-shodan-alert-trigger-disable) | 禁用触发器；停止接收指定触发器的通知 |
| [x shodan alert trigger ls](#x-shodan-alert-trigger-ls) | 获取可用触发器列表 |
| [x shodan alert trigger ll](#x-shodan-alert-trigger-ll) | 用终端表格展示数据 |


### x shodan alert trigger add

加入到白名单, 忽略与触发器匹配的指定服务


- **使用**:

```sh
x shodan alert trigger add <#1> <#2> <#3>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 一个警报的ID |
| `#2` | 触发器名字 |
| `#3` | 指定格式为“IP:端口”的服务 (例如 "1.1.1.1:80") |


### x shodan alert trigger rm

从白名单中移除；重新开始为指定的触发器接收通知


- **使用**:

```sh
x shodan alert trigger rm <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 一个警报的ID |
| `#2` | 触发器名字 |


### x shodan alert trigger enable

启用触发器；当指定的触发条件满足时，接收通知


- **使用**:

```sh
x shodan alert trigger enable <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 一个警报的ID |
| `#2` | 触发器名字 |


### x shodan alert trigger disable

禁用触发器；停止接收指定触发器的通知


- **使用**:

```sh
x shodan alert trigger disable <#1> <#2>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 一个警报的ID |
| `#2` | 触发器名字 |


### x shodan alert trigger ls

获取可用触发器列表


- **使用**:

```sh
x shodan alert trigger ls [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--json` | 以 JSON 格式输出获取数据 |
| `--csv` | 以 CSV 格式输出获取数据 |
| `--app` | 交互式 UI 展示数据 |


### x shodan alert trigger ll

用终端表格展示数据


- **使用**:

```sh
x shodan alert trigger ll
```