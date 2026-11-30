---
url: /mod/str.md
---
# x str

高性能字符串处理模块，提供丰富的字符串操作功能。

支持大小写转换、修剪、分割、替换、编码解码、哈希计算等。

底层模块，不支持子命令级别的 help。


::: tip 这是底层高性能模块，所有 TLDR 示例放在根级别。
支持管道输入和参数输入两种方式。
:::

::: info `split` 系列通过 `eval` 将结果写回调用方的 shell 数组变量，因此仅在
bash/zsh 中可用，不支持 dash/sh 等无数组语法的 shell。

调用形式：x str split &lt;delim&gt; &lt;array_name&gt; &lt;&lt;&lt; &lt;string&gt;

最后一个参数为目标数组名；推荐使用 here-string 形式以保证跨 shell 一致。
:::


## 例子

示例: 将字符串转为大写

```sh
x str upper hello
```

示例: 管道方式将字符串转为小写

```sh
echo "Hello World" | x str lower
```

示例: 去除字符串两端空白

```sh
x str trim "  hello  "
```

示例: 去除字符串开头空白

```sh
x str triml "  hello"
```

示例: 去除字符串结尾空白

```sh
x str trimr "hello  "
```

示例: 取索引 1-3 的子串（结果: bc）

```sh
x str slice abcdef 1:3
```

示例: 取除最后一个字符外的子串（结果: abcde）

```sh
x str slice abcdef 0:-1
```

示例: 取除最后两个字符外的子串（结果: abcd）

```sh
x str slice abcdef 0:-2
```

示例: 从索引 2 取到末尾（结果: cdef）

```sh
x str slice abcdef 2:
```

示例: 从开头取到索引 3（结果: abc）

```sh
x str slice abcdef :3
```

示例: 取最后 3 个字符（结果: def）

```sh
x str slice abcdef -3:
```

示例: 取倒数第 5 到倒数第 2 个字符（结果: bcd）

```sh
x str slice abcdef -5:-2
```

示例: 从第 2 位取 3 个字符，C 风格（结果: cde）

```sh
x str substr abcdef 2 3
```

示例: 用 here-string 分割字符串，结果写入数组 arr

```sh
x str split "," arr <<<a,b,c
```

示例: 分割后遍历输出数组元素

```sh
x str split "," arr <<<a,b,c; echo "${arr[@]}"
```

示例: 按冒号分割并逐行输出各段

```sh
x str split ":" parts <<<"path:to:file"; printf '%s\n' "${parts[@]}"
```

示例: 替换第一个匹配

```sh
x str replace "hello world" world bash
```

示例: 替换所有匹配

```sh
x str replace_all "a,b,a" a x
```

示例: 用逗号连接多个字符串

```sh
x str join "," a b c
```

示例: 计算字符串长度

```sh
x str len hello
```

示例: 检查是否以 he 开头

```sh
x str startswith "hello" "he"
```

示例: 检查是否以 lo 结尾

```sh
x str endswith "hello" "lo"
```

示例: Base64 编码

```sh
x str base64 hello
```

示例: Base64 解码

```sh
x str unbase64 aGVsbG8=
```

示例: 计算 MD5 哈希

```sh
x str md5 hello
```

示例: 计算 SHA256 哈希

```sh
x str sha256 hello
```

示例: 将 DOS 换行符转为 Unix

```sh
x str dos2unix file.txt
```

示例: 将 Unix 换行符转为 DOS

```sh
x str unix2dos file.txt
```

示例: 重复字符 10 次

```sh
x str repeat "*" 10
```

示例: 查找子串位置

```sh
x str indexof "hello world" world
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x str upper](/mod/str/upper.md) | 将字符串转为大写 |
| [x str lower](/mod/str/lower.md) | 将字符串转为小写 |
| [x str trim](/mod/str/trim.md) | 去除字符串两端空白字符 |
| [x str triml](/mod/str/triml.md) | 去除字符串开头空白字符 |
| [x str trimr](/mod/str/trimr.md) | 去除字符串结尾空白字符 |
| [x str split](/mod/str/split.md) | 按分隔符分割字符串 |
| [x str replace](/mod/str/replace.md) | 替换第一个匹配的子串 |
| [x str replace_all](/mod/str/replace_all.md) | 替换所有匹配的子串 |
| [x str md5](/mod/str/md5.md) | 计算 MD5 哈希值 |
| [x str sha256](/mod/str/sha256.md) | 计算 SHA256 哈希值 |
| [x str base64](/mod/str/base64.md) | Base64 编码 |
| [x str unbase64](/mod/str/unbase64.md) | Base64 解码 |
| [x str join](/mod/str/join.md) | 使用分隔符连接多个字符串 |
| [x str len](/mod/str/len.md) | 计算字符串长度 |
| [x str slice](/mod/str/slice.md) | 截取字符串片段（索引从 0 开始）。两种风格：
- slice: Python 风格，用冒号分隔起止位置（如 1:3、0:-1），负数索引从末尾计数
- substr: C 风格，参数为起始位置和长度（如 substr str 2 3） |
| [x str startswith](/mod/str/startswith.md) | 检查字符串是否以指定前缀开头 |
| [x str endswith](/mod/str/endswith.md) | 检查字符串是否以指定后缀结尾 |
| [x str indexof](/mod/str/indexof.md) | 查找子串在字符串中的位置索引 |
| [x str repeat](/mod/str/repeat.md) | 重复字符串指定次数 |
| [x str work](/mod/str/work.md) | 字符串批量处理工作框架 |
| [x str ml](/mod/str/ml.md) | 多行文本处理（wrap、trim 等多行操作） |
| [x str regex](/mod/str/regex.md) | 正则表达式匹配 |
| [x str dos2unix](/mod/str/dos2unix.md) | 将 DOS/Windows 换行符转换为 Unix 换行符 |
| [x str unix2dos](/mod/str/unix2dos.md) | 将 Unix 换行符转换为 DOS/Windows 换行符 |
