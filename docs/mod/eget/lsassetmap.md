---
url: /mod/eget/lsassetmap.md
---
# x eget lsassetmap

输出 6 平台各自的最佳 candidate（独立诊断工具，不影响实际下载选择）


::: tip 跟 `x eget lsasset` 同一次 release JSON，但只输出 6 行（darwin/linux/win × arm64/amd64），每行对应一个平台的"如果用这个平台会选哪个 asset"。空槽表示该平台无 candidate 达到 threshold。
与 `lsasset` 的差异：lsasset 列所有原始 asset；lsassetmap 列每平台的最优 1 个。`resolve` / `download` / `use` / `snap` 等所有 subcmd 的 asset 选择不受 lsassetmap 影响 —— 它是只读诊断工具。

用例：当前平台 best 分数异常低（勉强过 5）时，看其它平台是不是都高分 → 提示 `--system` 选错了或者上游没给本平台 asset。
:::


## 例子

看 ripgrep 在 6 平台的最佳 asset

```sh
x eget lsassetmap BurntSushi/ripgrep
```

看 h5i 缺哪个平台的 asset

```sh
x eget lsassetmap h5i-dev/h5i
```

看指定 tag 的 6 平台分布

```sh
x eget lsassetmap --tag v0.4.1 h5i-dev/h5i
```

## 使用

```sh
x eget lsassetmap [OPTIONS] [FLAGS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | 指定 release 版本标签 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--pre-release` | 允许预发布版本（无 --tag 时生效） |
