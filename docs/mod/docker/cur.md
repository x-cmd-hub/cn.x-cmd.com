---
url: /mod/docker/cur.md
---
# x docker cur

管理 docker 模块的当前会话默认值

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x docker cur set](#x-docker-cur-set) | 设置 docker 模块使用的会话默认值 |


### x docker cur set

设置 docker 模块使用的会话默认值


- **使用**:

```sh
x docker cur|--cur set [SUB_COMMAND] <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **子命令**:


| 名称 | 描述 |
| ------- | ------- |
| [x docker cur set refitcnmirror=](#x-docker-cur-set-refitcnmirror) | 在镜像重建期间使用中国镜像（enable 或 disable） |
| [x docker cur set snapdefault=](#x-docker-cur-set-snapdefault) | snap 模式默认使用的镜像名称 |


### x docker cur set refitcnmirror=

在镜像重建期间使用中国镜像（enable 或 disable）


- **使用**:

```sh
x docker cur|--cur set refitcnmirror=
```

### x docker cur set snapdefault=

snap 模式默认使用的镜像名称


- **使用**:

```sh
x docker cur|--cur set snapdefault=
```