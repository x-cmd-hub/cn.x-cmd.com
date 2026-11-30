---
url: /mod/env/unboot.md
---
# x env unboot

清除 `env boot` 命令注入的环境变量

## 例子

清除 `env boot` 命令为 java 注入的环境变量

```sh
x env unboot java
```

## 使用

```sh
x env unboot <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | pkg 应用及其版本，格式：&lt;软件包名&gt;=&lt;版本号&gt; |
