---
url: /mod/hash.md
---
# x hash

为文件或标准输入计算加密哈希校验和。

支持 MD5、SHA1、SHA256、SHA384、SHA512 算法。

自动检测系统可用工具（md5sum、sha1sum、shasum 等），

需要时回退到 cosmo 工具。



可以使用 assert（带输出）或 match（静默，用于脚本）验证文件完整性。


::: tip 支持的算法：
- md5：32位十六进制字符（128位）
- sha1：40位十六进制字符（160位）
- sha256：64位十六进制字符（256位）
- sha384：96位十六进制字符（384位）
- sha512：128位十六进制字符（512位）



使用 "assert" 获取可读验证输出。

使用 "match" 用于脚本（返回 0/1/2，无输出）。

"verify" 是 "assert" 的别名。
:::


## 例子

示例：计算 file.txt 的 SHA1 哈希值

```sh
x hash file.txt
```

示例：计算文件的 MD5 哈希值

```sh
x hash md5 file.txt
```

示例：计算文件的 SHA1 哈希值

```sh
x hash sha1 file.txt
```

示例：计算文件的 SHA256 哈希值

```sh
x hash sha256 file.txt
```

示例：计算文件的 SHA384 哈希值

```sh
x hash sha384 file.txt
```

示例：计算文件的 SHA512 哈希值

```sh
x hash sha512 file.txt
```

示例：打印文件的所有哈希类型（MD5/SHA1/SHA256/SHA384/SHA512）

```sh
x hash info file.txt
```

示例：计算管道输入文本的哈希值

```sh
echo "hello" | x hash
```

示例：计算不含换行符的字符串 SHA256

```sh
echo -n "password" | x hash sha256
```

示例：计算多个 .txt 文件的 MD5

```sh
x hash md5 *.txt
```

示例：计算多种类型文件的 SHA256

```sh
x hash sha256 *.py *.sh
```

示例：断言文件 MD5 哈希（显示匹配/不匹配消息）

```sh
x hash assert file.txt d41d8cd98f00b204e9800998ecf8427e
```

示例：验证文件哈希（assert 的别名）

```sh
x hash verify file.txt d41d8cd98f00b204e9800998ecf8427e
```

示例：静默匹配文件哈希（匹配返回 0，不匹配返回 1，用于脚本）

```sh
x hash match file.txt d41d8cd98f00b204e9800998ecf8427e && echo "OK"
```

示例：检查文件哈希是否与预期不符（已更改）

```sh
x hash match file.txt $EXPECTED_HASH || echo "File changed!"
```

示例：验证下载的 ISO 文件完整性

```sh
x hash sha256 download.iso | grep -q $EXPECTED_SHA256 && echo "Verified"
```

示例：安装 cosmo 哈希工具以提高性能

```sh
x hash speedup
```

示例：计算系统文件哈希用于审计

```sh
x hash md5 /etc/passwd
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x hash md5](/mod/hash/md5.md) | 计算文件的 MD5 散列值（128位，32位十六进制） |
| [x hash sha1](/mod/hash/sha1.md) | 计算文件的 SHA1 散列值（160位，40位十六进制） |
| [x hash sha256](/mod/hash/sha256.md) | 计算文件的 SHA256 散列值（256位，64位十六进制） |
| [x hash sha384](/mod/hash/sha384.md) | 计算文件的 SHA384 散列值（384位，96位十六进制） |
| [x hash sha512](/mod/hash/sha512.md) | 计算文件的 SHA512 散列值（512位，128位十六进制） |
| [x hash info](/mod/hash/info.md) | 打印文件的所有哈希类型（MD5、SHA1、SHA256、SHA384、SHA512） |
| [x hash assert](/mod/hash/assert.md) | 验证文件哈希与预期值（从长度自动检测算法）。通过日志输出显示匹配/不匹配。匹配返回 0，不匹配返回 1。"verify" 是 "assert" 的别名。 |
| [x hash match](/mod/hash/match.md) | 静默匹配文件哈希与预期值（用于脚本）。匹配返回 0，不匹配返回 1，无法识别算法返回 2。无输出。 |
| [x hash speedup](/mod/hash/speedup.md) | 安装 cosmo 哈希工具以提高性能 |
