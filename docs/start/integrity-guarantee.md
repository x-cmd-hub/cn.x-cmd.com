---
url: /start/integrity-guarantee.md
---

# 我们采用了 `hashsum` 进行版本代码的完整性保证

```sh
{
    x sha512 "$___X_CMD_ROOT_CODE/X"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/mod"
    x hashdir --sha512 "$___X_CMD_ROOT_CODE/adv"
} | x sha512
```

这个值定义了当前版本的 sum。可以与 `$___X_CMD_ROOT_METADATA` 目录下的 version_sum 文件进行比对。如果不一致，说明当前版本的代码已经被篡改。

也可以直接通过 `x version verify` 来验证当前版本的完整性。
