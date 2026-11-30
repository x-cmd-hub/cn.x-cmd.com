---
url: /mod/bwh/sshkey.md
---
# x bwh sshkey

管理 VPS 的 SSH 密钥。

## 例子

获取并显示与当前 VPS 关联的 SSH 密钥。

```sh
x bwh sshkey get
```

更新当前 VPS 的 SSH 密钥。提供新的 SSH 密钥作为参数。

```sh
x bwh sshkey update <new_sshkey>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x bwh sshkey update](#x-bwh-sshkey-update) | 更新 Hypervisor Vault 中的 VM SSH keys 。 |
| [x bwh sshkey get](#x-bwh-sshkey-get) | 将 SSH keys 存储在 Hyprovisor Vault 中，以及存储在计费门户网站中的 keys 。 |


### x bwh sshkey update

更新 Hypervisor Vault 中的 VM SSH keys 。


- **使用**:

```sh
x bwh sshkey update
```

### x bwh sshkey get

将 SSH keys 存储在 Hyprovisor Vault 中，以及存储在计费门户网站中的 keys 。


- **使用**:

```sh
x bwh sshkey get
```