---
url: /mod/sleep/cookbook-1.md
---

# 不用写 Crontab 的周期性任务 | x sleep

每次要周期性执行任务就要去配置 crontab？语法复杂难记，还要担心格式写错？

`x sleep` 是 x-cmd 提供的周期性任务工具，**不用配置 Crontab**，一行命令搞定周期性任务。

## 快速上手

```bash
# 每 5 秒执行命令
x sleep schd -i 5s -- echo "tick"

# 每 5 秒执行命令，执行 10 次后停止
x sleep schd -i 5s -n 10 -- echo "tick"

# 每小时运行备份脚本
x sleep schd -i 1h -- backup.sh
```

- 按 `Ctrl + C` 停止周期性任务。
- 时间格式：`s`（秒）、`m`（分钟）、`h`（小时）、`d`（天）


## 常用场景

### 场景 1：周期性提醒（每 25 分钟）

```bash
x sleep schd -i 25m -- say "休息一下"
```

:::tip
macOS 用户：使用 `say` 命令可以语音提醒你休息！
:::

### 场景 2：循环测试（每 10 秒）

```bash
x sleep schd -i 10s -n 5 -- make test
```

`-n 5` 表示执行 5 次后自动停止。

### 场景 3：监控日志（每秒）

```bash
x sleep schd -i 1s -- tail -n 10 /var/log/system.log
```


## 对比 Crontab

| 需求 | Crontab 写法 | x sleep schd 写法 |
|------|--------------|-------------------|
| 每 5 秒 | ❌ 不支持 | `x sleep schd -i 5s cmd` |
| 每分钟 | `* * * * * cmd` | `x sleep schd -i 1m cmd` |
| 每小时 | `0 * * * * cmd` | `x sleep schd -i 1h cmd` |
| 每天凌晨 | `0 0 * * * cmd` | `x sleep schd -i 1d cmd` |

## 常见问题

### Q: 和 Crontab 有什么区别？

主要区别：
- **简单**：不需要记住复杂的时间语法
- **秒级**：Crontab 最小单位是分钟，schd 支持秒级
- **临时性**：不需要编辑配置文件，适合临时任务停止
- **可停止**：随时 Ctrl+C 停止，Crontab 需要手动删除

### Q: 关闭窗口任务会停止吗？

会停止。`x sleep schd` 是前台进程，关闭窗口会自动终止。如果需要后台运行，可以结合 `nohup`：

```bash
nohup x-cmd sleep schd -i 1h -- backup.sh &
```
