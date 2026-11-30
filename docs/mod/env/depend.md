---
url: /mod/env/depend.md
---
# x env depend

查看 package 的依赖关系

## 例子

查找已安装的软件包中哪些包是依赖于 node

```sh
x env depend dependency node
```

查找 ts-node 软件包的依赖关系

```sh
x env depend dependent ts-node
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x env depend dependent](#x-env-depend-dependent) | 查找指定软件包的依赖 |
| [x env depend dependency](#x-env-depend-dependency) | 查找已安装的软件包中哪些依赖于指定软件 |


### x env depend dependent

查找指定软件包的依赖


- **使用**:

```sh
x env depend dependent
```

### x env depend dependency

查找已安装的软件包中哪些依赖于指定软件


- **使用**:

```sh
x env depend dependency
```