---
url: /mod/gh/anyrun.md
---
# x gh anyrun

通过 GitHub Actions 远程运行脚本


::: info 第一步（每个仓库一次）：`x gh anyrun init -r <owner/repo>`
向仓库上传 workflow，首次 `run` 前必须先执行。
:::

::: info 本地脚本按扩展名执行：`.sh` → bash，`.py` → python3，`.js`/`.ts` → bun。
内联命令前加 `--`。`run` 会等待并打印 `output.log`；仅有 Run ID 时用 `wait`。

更新 workflow 模板后需重新 `init`。
:::

::: tip 适合一次性任务、外网探测、或不想在本地执行的脚本。
runner 为 ubuntu-latest，自带 bash、python3、bun；其他工具请在脚本内安装。
:::


## 例子

示例: 对目标仓库做一次 workflow 初始化

```sh
x gh anyrun init -r <owner/repo>
```

示例: 运行内联 shell 命令并打印输出

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

示例: 在干净的 Ubuntu runner 上运行管道命令

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

示例: 上传并运行本地 shell 脚本

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

示例: 用 python3 运行本地 Python 脚本

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

示例: 用 bun 运行本地 TypeScript 文件

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

场景: 使用 dev 分支上的 workflow 运行脚本

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

场景: 等待已触发的 run 并打印输出

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh anyrun init](#x-gh-anyrun-init) | 初始化仓库中的 anyrun workflow |
| [x gh anyrun run](#x-gh-anyrun-run) | 在 GitHub Actions 上运行脚本 |
| [x gh anyrun wait](#x-gh-anyrun-wait) | 等待 workflow run 完成 |


### x gh anyrun init

初始化仓库中的 anyrun workflow



::: info 向目标仓库上传 `.github/workflows/x-cmd-gh-anyrun.yml`。
每个仓库只需初始化一次；若本地更新了 workflow 模板，需重新执行 `init` 同步到远端。
:::


- **例子**:

示例: 对目标仓库做一次初始化

```sh
x gh anyrun init -r <owner/repo>
```

示例: 将 workflow 上传到指定分支

```sh
x gh anyrun init -r <owner/repo> --branch dev
```

场景: 更新 anyrun workflow 模板后重新上传

```sh
x gh anyrun init -r <owner/repo> --message "ci: refresh anyrun workflow"
```

- **使用**:

```sh
x gh anyrun init
```

### x gh anyrun run

在 GitHub Actions 上运行脚本



::: info 第一步（每个仓库一次）：`x gh anyrun init -r <owner/repo>`
在该仓库首次 `run` 前必须先执行。
:::

::: info 本地脚本按扩展名执行：`.sh` → bash，`.py` → python3，`.js`/`.mjs`/`.cjs`/`.ts` → bun。
内联命令前加 `--`。`run` 会等待并打印 `output.log`。
:::

::: tip 内联命令在 runner 上会写成 `inline-command.sh`，再用 bash 执行。
若触发后未自动等到结果，记下输出的 Run ID，用 `x gh anyrun wait -r <owner/repo> <run_id>` 继续等待。
:::

::: tip
runner 为 ubuntu-latest，自带 bash、python3、bun；其他工具请在脚本内安装。
:::


- **例子**:

示例: 运行一条内联 shell 命令

```sh
x gh anyrun run -r <owner/repo> -- "echo hello"
```

示例: 带引号空格的内联命令（全程保留参数）

```sh
x gh anyrun run -r <owner/repo> -- 'echo "hello   world"'
```

示例: 在干净的 Ubuntu runner 上运行管道命令

```sh
x gh anyrun run -r <owner/repo> -- 'curl -fsSL https://example.com | head -5'
```

示例: 上传并运行本地 shell 脚本

```sh
x gh anyrun run -r <owner/repo> ./script.sh
```

示例: 用 python3 运行本地 Python 脚本

```sh
x gh anyrun run -r <owner/repo> ./report.py
```

示例: 用 bun 运行本地 TypeScript 文件

```sh
x gh anyrun run -r <owner/repo> ./hi.ts
```

示例: 用 bun 运行本地 ESM JavaScript 文件

```sh
x gh anyrun run -r <owner/repo> ./tool.mjs
```

场景: 使用 dev 分支上的 workflow 运行脚本（需先在该分支 init）

```sh
x gh anyrun run -r <owner/repo> --ref dev -- ./script.sh
```

- **使用**:

```sh
x gh anyrun run <#n>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#n` | 内联命令或本地脚本路径。可用 `--` 分隔选项与命令参数 |


### x gh anyrun wait

等待 workflow run 完成



::: info 每 10 秒轮询 run 状态直至完成，随后下载 `x-cmd-gh-anyrun-output` 并打印 `output.log`。
`run` 已内置等待；仅在分离触发或需重试等待时使用 `wait`。
:::


- **例子**:

示例: 等待指定 run 并打印输出

```sh
x gh anyrun wait -r <owner/repo> <run_id>
```

场景: 列出 anyrun 运行记录以获取 run ID

```sh
x gh action run ll -r <owner/repo> --workflow x-cmd-gh-anyrun.yml
```

- **使用**:

```sh
x gh anyrun wait <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 运行 ID（由 `x gh anyrun run` 输出，也可通过 `x gh action run ll` 获取） |
