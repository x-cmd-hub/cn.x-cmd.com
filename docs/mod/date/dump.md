---
url: /mod/date/dump.md
---
# x date dump

格式化输出当前时间或时间戳；省略 --&lt;fmt&gt; 时默认为 ISO 格式

## 例子

示例: 以 ISO 格式输出当前时间（dump 默认）

```sh
x date dump
```

示例: 显式指定 ISO 格式输出当前时间

```sh
x date dump --iso
```

示例: UTC 零时区 ISO 格式

```sh
x date dump --iso0
```

示例: 字符串格式，适合文件名

```sh
x date dump --str
```

示例: 变量名格式

```sh
x date dump --varname
```

示例: UTC 变量名格式（无时区偏移）

```sh
x date dump --varname0
```

示例: UTC 短格式 ID

```sh
x date dump --vlid
```

示例: RFC 3339 格式输出

```sh
x date dump --rfc
```

示例: Email 头格式 (RFC 2822 / RFC 5322)

```sh
x date dump --email
```

示例: 用 strftime 风格自定义格式输出

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

示例: 用 Go 风格时间格式输出

```sh
x date dump --go '2006-01-02 15:04:05 Z07:00'
```

示例: 时间戳转 ISO 格式（支持秒/毫秒/小数）

```sh
x date dump --iso 1743038674
```

示例: 时间戳转字符串格式

```sh
x date dump --str 1743038674
```

示例: 时间戳转变量名格式

```sh
x date dump --varname 1743038674
```

示例: 时间戳转 UTC 短格式 ID

```sh
x date dump --vlid 1743038674
```

示例: 指定时区偏移输出

```sh
x date dump --offset '+0000' --iso
```

示例: 当前时间加 1 天后再格式输出

```sh
x date dump -v 1d --iso
```

示例: 反向输出原始 epoch 秒数

```sh
x date dump --second 1743038674
```

## 使用

```sh
x date dump [FLAGS] <#1>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#1` | 可选时间戳（秒级/毫秒级/带小数），省略时使用当前时间 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--iso` | ISO 格式 YYYY-MM-DDThh:mm:ss+tz |
| `--str` | 字符串格式 YYYY-MM-DD_hh:mm:ss+tz（适合文件名） |
| `--varname` | 变量名格式 YYYY_MM_DD_hh_mm_ss_tz |
| `--vlid` | UTC 短格式 ID YYMMDD_hhmmss（variable length ID） |
| `--rfc` | RFC 3339 格式 YYYY-MM-DD hh:mm:ss+tz（ISO 8601 兼容，空格分隔） |
| `--email` | Email 头格式 (RFC 2822 / RFC 5322): 'Fri, 27 Mar 2026 09:24:34 +0800' |
| `--fmt` | 自定义 strftime 格式字符串，支持 %Y %y %m %d %H %M %S %z %:z %_z %a %A %b %B %N %[1-9]N %% |
| `--go` | Go 风格时间格式（参考时间 2006-01-02 15:04:05 MST），自动转换为 --fmt |
| `--offset` | 显式指定时区偏移（如 +0800 / -0500 / +0000），省略时使用系统时区 |
| `--second` | 反向输出原始 epoch 秒数（其它 --&lt;fmt&gt; 输出日期字符串） |
| `-v` | 应用时间偏移（humantime 单位：1d/2h/30m/1y1mo 或裸秒数），再格式输出 |
