---
url: /mod/ls/cookbook-2.md
---

# x ls (2) - 查看系统信息

## 查看进程信息

`x ls :ps` 提供了交互式 APP，它能帮用户快速查看当前系统中所有正在运行的进程及其基本信息（如进程ID、内存使用量等），适合需要频繁检查和控制进程的用户。

```sh
x ls :ps
```

![x ls :ps 1](/image/mod/ls.2_1.webp)

![x ls :ps 2](/image/mod/ls.2_2.webp)

- 在交互式 APP 中：
   - 用户可以使用键盘快捷键浏览不同的进程，并查看每个进程的详细信息。
   - 在选中一个进程并按下回车键后，将提供下一步快捷操作菜单，比如查看详细信息、结束进程等。

## 查看 CPU 信息

`x ls :cpu` 可以快速查看当前系统的 CPU 配置和状态信息，包括处理器的型号、核心数、线程数等。

```sh
x ls :cpu
```

![x ls :cpu](/image/mod/ls.2_3.webp)

## 查看虚拟内存信息

`x ls :mem` 能够显示当前系统的虚拟内存使用情况，包括总内存、已使用内存、空闲内存等指标。

```sh
x ls :mem
```

![x ls :mem](/image/mod/ls.2_4.webp)

---
[更多] 如果想进一步了解 ls 模块，请浏览 x-cmd 官网 - x-cmd.com/mod/ls

