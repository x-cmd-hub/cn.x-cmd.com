---
url: /mod/mac/tidsudo.md
---
# x mac tidsudo

管理指纹 (TouchID) 对 sudo 认证的支持

## 例子

使用指纹 (TouchID) 进行 sudo 认证，失败时将回退到密码验证

```sh
x mac tidsudo enable
```

查看当前指纹 (TouchID) 认证状态

```sh
x mac tidsudo status
```

禁用指纹 (TouchID) 进行 sudo 认证，恢复为仅使用密码验证

```sh
x mac tidsudo disable
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x mac tidsudo status](#x-mac-tidsudo-status) | 查看当前是否启用了指纹 (TouchID) 进行 sudo 认证 |
| [x mac tidsudo enable](#x-mac-tidsudo-enable) | 使用指纹 (TouchID) 进行 sudo 认证，失败时将回退到密码验证 |
| [x mac tidsudo disable](#x-mac-tidsudo-disable) | 禁用指纹 (TouchID) 进行 sudo 认证，恢复为仅使用密码验证 |


### x mac tidsudo status

查看当前是否启用了指纹 (TouchID) 进行 sudo 认证


- **使用**:

```sh
x mac tidsudo status
```

### x mac tidsudo enable

使用指纹 (TouchID) 进行 sudo 认证，失败时将回退到密码验证


- **使用**:

```sh
x mac tidsudo enable
```

### x mac tidsudo disable

禁用指纹 (TouchID) 进行 sudo 认证，恢复为仅使用密码验证


- **使用**:

```sh
x mac tidsudo disable
```