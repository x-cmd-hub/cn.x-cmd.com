---
url: /mod/rand.md
---
# x rand

生成随机数据，包括 UUID、整数、浮点数、字符串、邮箱地址、IP 地址等

## 例子

示例: 生成 0-32767 之间的随机整数

```sh
x rand
```

示例: 生成 0-32767 之间的随机整数

```sh
x rand int
```

示例: 生成 1-100 之间的随机整数

```sh
x rand int 1 100
```

示例: 生成 0-100 之间带 4 位小数的浮点数

```sh
x rand float 0 100 4
```

示例: 生成 6 位随机数字

```sh
x rand digit 6
```

示例: 生成 UUID

```sh
x rand uuid
```

示例: 生成 UUIDv7 格式唯一标识符

```sh
x rand uuidv7
```

示例: 生成 16 位随机字符串

```sh
x rand string 16
```

示例: 生成 5 个 8 位随机字符串

```sh
x rand string 8 5
```

示例: 生成 10 位随机字母字符串

```sh
x rand alpha 10
```

示例: 生成 12 位随机字母数字字符串

```sh
x rand alphanum 12
```

示例: 生成 8 位随机小写字母

```sh
x rand lower 8
```

示例: 生成 8 位随机大写字母

```sh
x rand upper 8
```

示例: 生成随机邮箱地址

```sh
x rand email
```

示例: 生成 5 个随机邮箱地址

```sh
x rand email 5
```

示例: 生成随机 IP 地址

```sh
x rand ip
```

示例: 生成 10 个随机 IP 地址

```sh
x rand ip 10
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x rand uuid](/mod/rand/uuid.md) | 生成 UUID（通用唯一标识符） |
| [x rand uuidv7](/mod/rand/uuidv7.md) | 生成 UUIDv7 格式的唯一标识符 |
| [x rand int](/mod/rand/int.md) | 生成指定范围的随机整数 |
| [x rand float](/mod/rand/float.md) | 生成指定范围的随机浮点数 |
| [x rand decimal](/mod/rand/decimal.md) | 生成 0-1 之间的随机小数 |
| [x rand digit](/mod/rand/digit.md) | 生成指定长度的随机数字字符串 |
| [x rand string](/mod/rand/string.md) | 生成随机字符串（包含字母、数字和特殊字符） |
| [x rand alpha](/mod/rand/alpha.md) | 生成随机字母字符串 |
| [x rand alphanum](/mod/rand/alphanum.md) | 生成随机字母数字字符串 |
| [x rand lower](/mod/rand/lower.md) | 生成随机小写字母字符串 |
| [x rand upper](/mod/rand/upper.md) | 生成随机大写字母字符串 |
| [x rand email](/mod/rand/email.md) | 生成随机邮箱地址 |
| [x rand ip](/mod/rand/ip.md) | 生成随机 IPv4 地址 |
