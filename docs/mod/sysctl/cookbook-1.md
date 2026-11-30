---
url: /mod/sysctl/cookbook-1.md
---

# x sysctl | 增强版内核参数查看工具

`sysctl` 是查看和修改内核参数的命令，但原生命令输出冗长且不易阅读。**x sysctl** 提供了更直观的交互式界面，让内核参数查看变得简单高效。

## 快速上手

### 交互式浏览（默认）

```bash
x sysctl
```

在终端中启动交互式 TUI 界面：
- 支持键盘上下滚动浏览
- 实时显示参数名和当前值
- 按 `q` 退出

### 搜索特定参数

```bash
x sysctl fz
```

启动 fzf 交互式搜索：
- 输入关键词实时过滤（如 `vm` 查看虚拟机相关参数）
- 支持模糊匹配
- 回车查看选中参数详情

### 脚本处理（TSV 格式）

```bash
x sysctl --tsv
```

以 TSV 格式输出，适合脚本处理：
```
vm.swapusage	kern.osrevision	hw.memsize
...
```

## 常用场景

### 查看内存相关参数

```bash
x sysctl fz
# 然后输入：memsize
```

快速找到 `hw.memsize`、`hw.memsize_usable` 等内存相关参数。

### 查看系统版本信息

```bash
x sysctl | grep kern.osrelease
```

### 导出所有参数到文件

```bash
x sysctl --tsv > sysctl_all.txt
```

## 输出格式对比

| 格式 | 命令 | 用途 |
|------|------|------|
| **TUI** | `x sysctl` | 交互式浏览 |
| **TSV** | `x sysctl --tsv` | 脚本处理 |
| **CSV** | `x sysctl --csv` | 表格导入 |
| **Raw** | `x sysctl --raw` | 原始格式 |

## 与原生 sysctl 的区别

| 功能 | 原生 sysctl | x sysctl |
|------|-------------|----------|
| 交互式浏览 | ❌ | ✅ TUI 界面 |
| 模糊搜索 | ❌ | ✅ fzf 支持 |
| 结构化输出 | ❌ | ✅ TSV/CSV |
| 查看所有参数 | `sysctl -a` | `x sysctl --tsv` |

## 注意事项

- **只读模式**：x sysctl 主要用于查看参数，修改参数仍需使用原生 `sysctl`
- **权限**：某些敏感参数需要 root 权限才能查看
- **macOS vs Linux**：参数名有所不同，x sysctl 会自动适配
