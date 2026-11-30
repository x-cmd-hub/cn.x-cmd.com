---
url: /mod/gddy/domain.md
---
# x gddy domain

管理域名

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gddy domain ls](#x-gddy-domain-ls) | 检索某个 Shopper ID 的域名 |
| [x gddy domain available](#x-gddy-domain-available) | 确定指定域名是否可用(账号下至少有 20 个域名才能用此 api) |
| [x gddy domain info](#x-gddy-domain-info) | 读取指定域的详细信息 |
| [x gddy domain record](#x-gddy-domain-record) | 记录管理 |


### x gddy domain ls

检索某个 Shopper ID 的域名


- **使用**:

```sh
x gddy domain ls
```

### x gddy domain available

确定指定域名是否可用(账号下至少有 20 个域名才能用此 api)


- **使用**:

```sh
x gddy domain available <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要检查可用性的域名 |


### x gddy domain info

读取指定域的详细信息


- **使用**:

```sh
x gddy domain info <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 需要检索其详细信息的域名 |


### x gddy domain record

记录管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gddy domain record add](#x-gddy-domain-record-add) | 将指定的 DNS 记录添加到域名 |
| [x gddy domain record ls](#x-gddy-domain-record-ls) | 使用交互式 UI 检索指定域名的 DNS 记录 |
| [x gddy domain record ll](#x-gddy-domain-record-ll) | 检索指定域名的 DNS 记录 |
| [x gddy domain record edit](#x-gddy-domain-record-edit) | 使用指定类型和名称编辑指定域名 |
| [x gddy domain record rm](#x-gddy-domain-record-rm) | 删除指定类型和名称的指定域的所有 DNS 记录 |


### x gddy domain record add

将指定的 DNS 记录添加到域名


- **使用**:

```sh
x gddy domain record add <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要增加的 DNS 记录的域名 |


### x gddy domain record ls

使用交互式 UI 检索指定域名的 DNS 记录


- **使用**:

```sh
x gddy domain record ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要检索其 DNS 记录的域名 |


### x gddy domain record ll

检索指定域名的 DNS 记录


- **使用**:

```sh
x gddy domain record ll <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要检索的 DNS 记录的域名 |


### x gddy domain record edit

使用指定类型和名称编辑指定域名


- **使用**:

```sh
x gddy domain record edit <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要修改的 DNS 记录的域名 |


### x gddy domain record rm

删除指定类型和名称的指定域的所有 DNS 记录


- **使用**:

```sh
x gddy domain record rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 要删除 DNS 记录的域名 |
