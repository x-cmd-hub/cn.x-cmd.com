---
url: /mod/hashdir.md
---
# x hashdir

通过递归遍历所有文件和子目录来计算目录内容的加密哈希。

输出包含每个文件的哈希值和相对路径，可用于验证目录完整性

或检测随时间的变化。



默认算法为 MD5（如果不指定）。


::: tip 输出格式："&lt;哈希&gt; &lt;相对路径&gt;"
目录只列出路径（无哈希值）

文件按字母顺序排序以保证输出一致性
:::


## 例子

示例：计算目录内容的 MD5 哈希（默认算法）

```sh
x hashdir /path/to/dir
```

示例：计算目录的 MD5 哈希

```sh
x hashdir --md5 /path/to/dir
```

示例：计算目录的 SHA1 哈希

```sh
x hashdir --sha1 /path/to/dir
```

示例：计算目录的 SHA256 哈希

```sh
x hashdir --sha256 /path/to/dir
```

示例：计算目录的 SHA384 哈希

```sh
x hashdir --sha384 /path/to/dir
```

示例：计算目录的 SHA512 哈希

```sh
x hashdir --sha512 /path/to/dir
```

示例：保存目录哈希到文件以便后续比较

```sh
x hashdir --sha1 ./project > project.sha1
```

示例：比较当前目录哈希与预期值

```sh
x hashdir --md5 /path/to/dir | diff - expected.md5
```

示例：创建基线哈希用于版本控制

```sh
x hashdir --md5 /path/to/dir > baseline.md5 && git add baseline.md5
```

示例：计算 web 目录的 SHA512 哈希

```sh
x hashdir --sha512 /var/www
```

示例：计算配置目录的哈希

```sh
x hashdir --sha256 /etc/nginx
```

示例：列出当前目录哈希并按文件名排序

```sh
x hashdir --md5 . | sort
```

示例：计算并保存备份目录哈希

```sh
x hashdir --sha1 /backup/data | tee backup.sha1
```

示例：比较源码和分发目录

```sh
x hashdir --md5 ./src --md5 ./dist | diff -q - <(echo "Different")
```

示例：在 git 中跟踪目录变化

```sh
x hashdir --sha256 . > hash.txt && git diff hash.txt
```

## 使用

```sh
x hashdir [OPTIONS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `--md5` |  | 使用 MD5 算法计算目录哈希（默认） |
| `--sha1` |  | 使用 SHA1 算法计算目录哈希 |
| `--sha256` |  | 使用 SHA256 算法计算目录哈希 |
| `--sha384` |  | 使用 SHA384 算法计算目录哈希 |
| `--sha512` |  | 使用 SHA512 算法计算目录哈希 |
