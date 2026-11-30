---
url: /mod/gl/deploy.md
---
# x gl deploy

部署管理

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gl deploy list](#x-gl-deploy-list) | 获取项目中的部署列表 |
| [x gl deploy get](#x-gl-deploy-get) | 获取指定部署 |
| [x gl deploy add](#x-gl-deploy-add) | 创建一个部署 |
| [x gl deploy edit](#x-gl-deploy-edit) | 更新部署 |
| [x gl deploy rm](#x-gl-deploy-rm) | 删除部署 |
| [x gl deploy key](#x-gl-deploy-key) | 部署密钥管理 |


### x gl deploy list

获取项目中的部署列表


- **使用**:

```sh
x gl deploy list|ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 经过身份验证的用户拥有的项目的 ID 或 URL 编码路径 |


### x gl deploy get

获取指定部署


- **使用**:

```sh
x gl deploy get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 经过身份验证的用户拥有的项目的 ID 或 URL 编码路径 |


### x gl deploy add

创建一个部署


- **使用**:

```sh
x gl deploy add <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 经过身份验证的用户拥有的项目的 ID 或 URL 编码路径 |


### x gl deploy edit

更新部署


- **使用**:

```sh
x gl deploy edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 经过身份验证的用户拥有的项目的 ID 或 URL 编码路径 |


### x gl deploy rm

删除部署


- **使用**:

```sh
x gl deploy rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 经过身份验证的用户拥有的项目的 ID 或 URL 编码路径 |


### x gl deploy key

部署密钥管理


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x gl deploy key list](#x-gl-deploy-key-list) | 获取项目的部署密钥的列表 |
| [x gl deploy key get](#x-gl-deploy-key-get) | 获取一个部署密钥 |
| [x gl deploy key add](#x-gl-deploy-key-add) | 为项目创建一个新的部署密钥 |
| [x gl deploy key edit](#x-gl-deploy-key-edit) | 更新部署秘钥 |
| [x gl deploy key rm](#x-gl-deploy-key-rm) | 删除部署秘钥 |
| [x gl deploy key enable](#x-gl-deploy-key-enable) | 为项目启用部署密钥 |


### x gl deploy key list

获取项目的部署密钥的列表


- **使用**:

```sh
x gl deploy key list|ls <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 经过身份验证的用户拥有的项目的 ID 或 URL 编码路径 |


### x gl deploy key get

获取一个部署密钥


- **使用**:

```sh
x gl deploy key get <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 经过身份验证的用户拥有的项目的 ID 或 URL 编码路径 |


### x gl deploy key add

为项目创建一个新的部署密钥


- **使用**:

```sh
x gl deploy key add <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 经过身份验证的用户拥有的项目的 ID 或 URL 编码路径 |


### x gl deploy key edit

更新部署秘钥


- **使用**:

```sh
x gl deploy key edit|ed <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 经过身份验证的用户拥有的项目的 ID 或 URL 编码路径 |


### x gl deploy key rm

删除部署秘钥


- **使用**:

```sh
x gl deploy key rm <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 经过身份验证的用户拥有的项目的 ID 或 URL 编码路径 |


### x gl deploy key enable

为项目启用部署密钥


- **使用**:

```sh
x gl deploy key enable <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 经过身份验证的用户拥有的项目的 ID 或 URL 编码路径 |
