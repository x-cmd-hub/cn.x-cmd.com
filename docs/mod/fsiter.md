---
url: /mod/fsiter.md
---
# x fsiter

灵活过滤迭代的文件/目录搜索工具。

支持深度优先搜索遍历、文件/目录过滤、隐藏文件处理。

提供交互式列表和脚本友好查询功能。



默认行为（无子命令）列出当前目录的非隐藏项目。


::: tip 这些选项可以组合：--file --hidden 显示所有文件包括隐藏文件。
--ls 的过滤选项：

--file: 只显示文件

--folder: 只显示目录

--hidden: 包含隐藏文件（以.开头）

--hidden-only: 只显示隐藏文件






脚本中可使用内部函数如 --file_, --dir1_ 等
:::


## 例子

示例：列出当前目录所有非隐藏项目

```sh
x fsiter
```

示例：列出 /tmp 目录的内容

```sh
x fsiter /tmp
```

示例：显式列出目录内容

```sh
x fsiter --ls /home
```

示例：只列出文件（排除目录）

```sh
x fsiter --ls --file
```

示例：只列出目录

```sh
x fsiter --ls --folder
```

示例：列出所有项目包括隐藏文件

```sh
x fsiter --ls --hidden
```

示例：只列出隐藏的文件和目录

```sh
x fsiter --ls --hidden-only
```

示例：列出所有文件包括隐藏文件

```sh
x fsiter --ls --file --hidden
```

示例：列出 /var 中所有目录包括隐藏目录

```sh
x fsiter --ls --folder --hidden /var
```

示例：深度优先遍历 /home/user，打印每个项目（仅直接子项）

```sh
x fsiter --dfs /home/user 0 0 echo
```

示例：带深度限制的 DFS（最大深度=2，即当前层+往下2层）

```sh
x fsiter --dfs /home/user 0 2 echo
```

示例：统计 /var/log 中的项目数量

```sh
x fsiter --filecount /var/log
```

示例：检查目录是否为空

```sh
x fsiter --dirempty /tmp/test && echo "Empty" || echo "Not empty"
```

示例：检查当前目录是否存在匹配模式的文件

```sh
x fsiter --exist .bashrc && echo "Found"
```

示例：统计 /etc 中所有文件（包括隐藏文件）数量

```sh
x fsiter --ls --file --hidden /etc | wc -l
```

示例：DFS 深度限制为1，输出文件内容（当前目录+一级子目录）

```sh
x fsiter --dfs . 0 1 cat
```

示例：列出隐藏配置文件并限制数量

```sh
x fsiter --ls --hidden ~/.config | head -20
```

示例：统计 /usr/bin 中的可执行文件数量

```sh
x fsiter --filecount /usr/bin
```

示例：检查并处理匹配模式的文件

```sh
x fsiter --exist config && cat config*
```

示例：列出日志文件并显示详细信息

```sh
x fsiter --ls --file /var/log | xargs ls -lh
```

示例：计算所有源文件的 MD5

```sh
for f in $(x fsiter --ls --file src); do x hash md5 "$f"; done
```

示例：获取带深度限制的文件信息（最大深度=2）

```sh
x fsiter --dfs /home 0 2 stat
```

示例：仅当目录为空时才删除

```sh
x fsiter --dirempty ./temp && rmdir ./temp
```

示例：统计隐藏目录数量

```sh
x fsiter --ls --folder --hidden | wc -l
```

示例：保存文件数量到文件

```sh
x fsiter --filecount . > count.txt && cat count.txt
```

示例：列出当前目录中所有 .sh 文件

```sh
x fsiter --glob . "*.sh"
```

示例：列出 /etc 中所有 .conf 文件

```sh
x fsiter --glob /etc "*.conf"
```

示例：列出所有 .c 和 .h 文件

```sh
x fsiter --glob . "*.[ch]"
```

示例：列出 src 目录中以 test_ 开头的项目

```sh
x fsiter --glob src "test_*"
```

示例：使用 glob 匹配删除所有 .log 文件

```sh
x fsiter --glob . "*.log" | xargs rm
```

示例：列出 cron/default/ 目录下的内容（尾部 / 仅匹配目录）

```sh
x fsiter --glob . "cron/default/"
```

示例：多级 glob - 在 job 的任意子目录中查找 crontab.tsv

```sh
x fsiter --glob . "job/*/crontab.tsv"
```

示例：多级 glob - 在任意两层级路径中查找 crontab.tsv

```sh
x fsiter --glob . "*/*/crontab.tsv"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x fsiter --ls](/mod/fsiter/--ls.md) | 列出目录内容（支持过滤选项，无子命令时默认使用） |
| [x fsiter --dfs](/mod/fsiter/--dfs.md) | 深度优先搜索遍历目录树 |
| [x fsiter --filecount](/mod/fsiter/--filecount.md) | 统计目录中的项目数量 |
| [x fsiter --dirempty](/mod/fsiter/--dirempty.md) | 检查目录是否为空（空返回0，非空返回1） |
| [x fsiter --exist](/mod/fsiter/--exist.md) | 检查当前目录是否存在匹配模式的文件或目录 |
| [x fsiter --count_](/mod/fsiter/--count_.md) | 通过 x_ 变量返回匹配文件计数（在当前目录中搜索 *pattern*） |
| [x fsiter --glob](/mod/fsiter/--glob.md) | 列出指定目录中匹配 glob 模式的项目 |
| [x fsiter --file_](/mod/fsiter/--file_.md) | 【脚本】获取所有文件（换行分隔，通过 x_ 返回） |
| [x fsiter --file1_](/mod/fsiter/--file1_.md) | 【脚本】只获取第一个文件（通过 x_ 返回） |
| [x fsiter --file01_](/mod/fsiter/--file01_.md) | 【脚本】只有存在一个文件时才获取（通过 x_ 返回） |
| [x fsiter --dir_](/mod/fsiter/--dir_.md) | 【脚本】获取所有目录（换行分隔，通过 x_ 返回） |
| [x fsiter --dir1_](/mod/fsiter/--dir1_.md) | 【脚本】只获取第一个目录（通过 x_ 返回） |
| [x fsiter --dir01_](/mod/fsiter/--dir01_.md) | 【脚本】只有存在一个目录时才获取（通过 x_ 返回） |
