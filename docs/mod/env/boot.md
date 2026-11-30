---
url: /mod/env/boot.md
---
# x env boot

为指定 pkg 应用注入相应环境变量。例如 java 的 JAVA_HOME

## 例子

为 java 注入环境变量，例如 JAVA_HOME

```sh
x env boot java
```

## 使用

```sh
x env boot <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | pkg 应用及其版本，格式：&lt;软件包名&gt;=&lt;版本号&gt; |
