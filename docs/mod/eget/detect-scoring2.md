---
url: /mod/eget/detect-scoring2.md
---
# x eget detect-scoring2

用 BISCORING（双向跨平台评分）算法跑 detect，不下载；只选为当前平台设计的 asset


::: tip 与 `detect-test` 同形状但用 BISCORING 算法：每个 asset 在 6 平台同时算分，目标平台的候选只在「该 asset 跨平台最高分正好落在本平台」时才算真匹配。
对 darwin/amd64 跑 h5i 这种上游没给 Intel Mac 发 binary 的 case，scoring 会选个 Windows zip（5 分勉强过 threshold），scoring2 正确 fail 让你知道上游有 gap。

下游 `x eget download` / `resolve` 等的默认算法仍是 scoring；显式设 `___X_CMD_EGET_DETECT_MODE=scoring2` 才能切到 scoring2。
:::


## 例子

看 h5i 在当前系统的 BISCORING 结果（Intel Mac 上应 fail）

```sh
x eget detect-scoring2 h5i-dev/h5i
```

在 darwin/arm64 上看 BISCORING（应选 aarch64-apple-darwin）

```sh
x eget detect-scoring2 -s darwin/arm64 h5i-dev/h5i
```

## 使用

```sh
x eget detect-scoring2 [OPTIONS]
```

## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-s`, `--system` |  | 目标平台（默认当前系统） |
| `-t`, `--tag` |  | 指定 release 版本标签 |
