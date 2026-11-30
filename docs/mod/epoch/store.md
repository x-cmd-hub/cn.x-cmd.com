---
url: /mod/epoch/store.md
---
# x epoch store

基于 store 目录的 epoch 文件操作（write / read / is / rm），支持 --store/--fp 路径覆盖


::: info
路径解析：--fp &lt;path&gt; 覆盖一切；否则用 &lt;--store&gt;/&lt;key&gt;；默认 --store=$___X_CMD_ROOT_DATA/epoch/store
:::

::: tip
想快速检查 store 里的文件是否新鲜？直接 `x epoch store --le 5m <key>`，省略子命令默认就是 is
:::

::: tip
写入了元数据行（如 key=v version=2）？`read` 只取第一行 epoch，其他行用 `cat` / `tail -n +2` / `awk` 取
:::

::: tip
需要毫秒精度？write 加 --real，文件里就是 1710000000.123；is 看到小数点自动用毫秒精度
:::


## 例子

示例: 标记 build 产物的写入时间

```sh
x epoch store write build-artifacts
```

示例: 1 小时内的 build 产物视为新鲜

```sh
x epoch store is --le 1h build-artifacts
```

示例: 读取 build 时间戳（脚本中可比较）

```sh
x epoch store read build-artifacts
```

示例: 清理 build 标记（缺失不报错）

```sh
x epoch store rm build-artifacts
```

场景: 软件包元数据 + 7 天 TTL 完整流程

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

场景: 写完后查看完整文件（含元数据行）

```sh
x epoch store write pkg-meta && cat "$(x epoch store which pkg-meta)"
```

场景: 用户缓存目录的时间戳 + 1 天 TTL 检查

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x epoch store write](#x-epoch-store-write) | 写入当前 epoch 到 store 下的 &lt;key&gt;（第 1 行是 epoch，后续行是元数据） |
| [x epoch store read](#x-epoch-store-read) | 读取并打印 store 下的 &lt;key&gt;（只读第 1 行 epoch） |
| [x epoch store is](#x-epoch-store-is) | 检查 store 下的 &lt;key&gt; 是否在指定范围内（必须显式指定 --le 或 --ge） |
| [x epoch store exist](#x-epoch-store-exist) | 检查 store 下的 &lt;key&gt; 文件是否存在（走 store 解析，返回 0/1，无输出） |
| [x epoch store rm](#x-epoch-store-rm) | 删除 store 下的 &lt;key&gt;（文件缺失不报错） |
| [x epoch store which](#x-epoch-store-which) | 打印 store 下的 &lt;key&gt; 实际路径（不做文件操作，仅路径解析） |


### x epoch store write

写入当前 epoch 到 store 下的 &lt;key&gt;（第 1 行是 epoch，后续行是元数据）


- **例子**:

示例: 标记 build 产物的写入时间

```sh
x epoch store write build-artifacts
```

示例: 用 real 格式写入（is 自动识别毫秒精度）

```sh
x epoch store write --real build-artifacts
```

示例: 写入 epoch 后追加元数据行；用 --fp 写到用户缓存目录

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" k=v ver=2
```

- **使用**:

```sh
x epoch store write [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--real` | 写带毫秒小数的实数（1710000000.123），is 自动启用毫秒精度 |
| `--store` &lt;dir&gt; | 覆盖 store 目录（默认 $___X_CMD_ROOT_DATA/epoch/store） |
| `--fp` &lt;path&gt; | 显式指定完整文件路径（覆盖 --store + &lt;key&gt;） |


### x epoch store read

读取并打印 store 下的 &lt;key&gt;（只读第 1 行 epoch）


- **例子**:

示例: 读取 build 产物的时间戳

```sh
x epoch store read build-artifacts
```

示例: 用 --fp 读取用户缓存目录的显式路径

```sh
x epoch store read --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **使用**:

```sh
x epoch store read [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--store` &lt;dir&gt; | 覆盖 store 目录 |
| `--fp` &lt;path&gt; | 显式指定完整文件路径 |


### x epoch store is

检查 store 下的 &lt;key&gt; 是否在指定范围内（必须显式指定 --le 或 --ge）


- **例子**:

示例: 1 小时内的 build 产物视为新鲜

```sh
x epoch store is --le 1h build-artifacts
```

示例: 软件包元数据在 1 到 5 分钟之间

```sh
x epoch store is --le 5m --ge 1m pkg-meta
```

示例: 用 --fp 检查用户缓存目录的 1 天 TTL

```sh
x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

示例: 缓存存在但超过 1 小时，需要重新生成

```sh
x epoch store is --ge 1h build-artifacts
```

- **使用**:

```sh
x epoch store is [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--le`, `--in` &lt;duration&gt; | 上限：距今不超过此时间（必填，除非 --ge 已给）；--in 是同义词 |
| `--ge` &lt;duration&gt; | 下限：距今至少此时间（如 1h 表示"至少 1 小时前"） |
| `--store` &lt;dir&gt; | 覆盖 store 目录 |
| `--fp` &lt;path&gt; | 显式指定完整文件路径（覆盖 --store + &lt;key&gt;） |


### x epoch store exist

检查 store 下的 &lt;key&gt; 文件是否存在（走 store 解析，返回 0/1，无输出）


- **例子**:

示例: 缓存文件存在则继续

```sh
x epoch store exist build-artifacts
```

示例: 缓存存在且超过 1 小时——需要重新生成

```sh
x epoch store exist build-artifacts && x epoch store is --ge 1h build-artifacts
```

- **使用**:

```sh
x epoch store exist [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--store` &lt;dir&gt; | 覆盖 store 目录 |
| `--fp` &lt;path&gt; | 显式指定完整文件路径 |


### x epoch store rm

删除 store 下的 &lt;key&gt;（文件缺失不报错）


- **例子**:

示例: 清理 build 标记（缺失不报错）

```sh
x epoch store rm build-artifacts
```

示例: 用 --fp 删除用户缓存目录的显式路径

```sh
x epoch store rm --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **使用**:

```sh
x epoch store rm [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--store` &lt;dir&gt; | 覆盖 store 目录 |
| `--fp` &lt;path&gt; | 显式指定完整文件路径 |


### x epoch store which

打印 store 下的 &lt;key&gt; 实际路径（不做文件操作，仅路径解析）


- **例子**:

示例: 打印 &lt;store&gt;/build-artifacts 的完整路径

```sh
x epoch store which build-artifacts
```

示例: 用 --store 查看备用目录的解析路径

```sh
x epoch store which --store /tmp/alt build-artifacts
```

示例: --fp 直接打印用户缓存目录的显式路径

```sh
x epoch store which --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **使用**:

```sh
x epoch store which [FLAGS]
```

- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--store` &lt;dir&gt; | 覆盖 store 目录 |
| `--fp` &lt;path&gt; | 显式指定完整文件路径 |
