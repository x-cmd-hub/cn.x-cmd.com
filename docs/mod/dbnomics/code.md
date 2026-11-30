---
url: /mod/dbnomics/code.md
---
# x dbnomics code

查看代码参考表，用于构建动态别名。详情: x dbnomics code --help

## 例子

国家代码表（2字母 → IMF WEO 3字母，用于 imf.&lt;cc&gt;.* 别名）

```sh
x dbnomics code region2
```

IMF WEO 指标后缀表（用于 imf.*.&lt;suffix&gt; 别名）

```sh
x dbnomics code weoseries
```

货币代码表（ISO 4217 → BIS pair，用于 bis.&lt;currency&gt; 别名）

```sh
x dbnomics code currency
```

央行利率国家代码表（用于 bis.rate.&lt;cc&gt; 别名）

```sh
x dbnomics code cbpol
```

经济联盟代码表（用于 imf.&lt;group&gt;.* 别名，如 eu、g7、asean）

```sh
x dbnomics code weoagg
```

## 使用

```sh
x dbnomics code <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 代码表名称 (region2, weoseries, currency, cbpol, weoagg)<br>`region2` &#124; `weoseries` &#124; `currency` &#124; `cbpol` &#124; `weoagg` |
