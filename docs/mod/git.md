---
url: /mod/git.md
---
# x git

Git 分布式版本控制系统的增强模块。

提供分支管理、配置管理、局部仓库管理、同步操作等增强功能，

以及与 GitHub/GitLab 等平台的集成功能。



**特色功能:**
- 快捷克隆：支持 :gh/:gt/:gl 等短名和自动补全 owner
- 分支增强：快速创建、复制、删除分支
- 局部仓库：稀疏检出(sparse-checkout)管理大仓库
- 批量操作：跨多个仓库执行 push/pull/track
- 服务提供商：针对中国网络优化的代理配置


::: tip **克隆快捷方式:**
- `x git clone :gh/user/repo` → 克隆 GitHub 仓库
- `x git clone :gt/user/repo` → 克隆 Gitee 仓库
- `x git clone repo` → 自动使用默认 owner 克隆



**cl vs clone:**
- `cl`: 轻量克隆，跳过 LFS 大文件下载，适合快速浏览
- `clone`: 完整克隆，支持所有选项，克隆后自动应用 gitconfig



**常用快捷命令:**
- `x git a` = `git add .`
- `x git ac "msg"` = `git add . && git commit -m`
- `x git ss` = `git status -s`
- `x git ci` = 增强的 commit 命令
- `x git pp` = `git pull && git push`
:::


## 例子

示例: 克隆 GitHub 仓库（使用 :gh 短名）

```sh
x git clone :gh/x-cmd/x-cmd
```

示例: 克隆 Gitee 仓库（使用 :gt 短名）

```sh
x git clone :gt/x-cmd/x-cmd
```

示例: 轻量克隆，跳过 LFS 大文件

```sh
x git cl :gh/x-cmd/x-cmd
```

示例: 查看工作树状态

```sh
x git status
```

示例: 添加所有文件并提交

```sh
x git a && x git ac 'fix: bug'
```

示例: 列出所有分支

```sh
x git branch ls
```

示例: 稀疏克隆，只下载顶层目录

```sh
x git part clone :gh/x-cmd/x-cmd
```

示例: 设置代理优化国内访问

```sh
x git sp setup localhost:9999
```
## 介绍



git 模块建立在 git 命令的基础之上，旨在提供更丰富的功能增强，以提升用户在命令行中使用 git 的体验。


- **兼容**：git 模块继承了 git 命令的使用，以确保与原生 git 命令体系的兼容性。
- **便捷**：额外提供的封装命令在设计上采用简短，可读性良好的设计体系，并结合交互式终端的补全功能，使用户能够便捷地执行常见的复合性操作和获取信息。

## 使用

```sh
x git [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

## 参数

| 参数 | 描述 |
| ------- | ------- |
| `#n` | 继承 `git` 命令和参数 |


## 选项

| 名称, 名称简写 | 默认值 | 描述 |
| ------- | ------- | ------- |
| `-C` &lt;path&gt; |  | 以给定路径启动 git |
| `-c` &lt;name=value&gt; |  | 将配置参数传递给命令 |


## 指令

| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--paginate`, `-p` | 将输出传递到一个分页器 |
| `--no-pager`, `-P` | 不要将输出传递到一个分页器 |
| `--no-replace-objects` | 不使用替换引用来替换 git 对象 |
| `--bare` | 使用 $PWD 作为仓库 |
| `--version` | 显示版本信息 |
| `--man-path` | 打印此版本 Git 使用手册页路径 manpath 并退出 |
| `--info-path` | 打印安装信息文件的路径并退出 |
| `--help`, `-h` | 显示帮助信息 |


## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x git sp](/mod/git/sp.md) | 主要为优化中国地区访问 Bitbucket、Codeberg、GitHub、GitLab 而设, 包括配置短名和设定代理 |
| [x git b](/mod/git/b.md) | 增强分支管理 |
| [x git cfg](/mod/git/cfg.md) | git 配置管理 |
| [x git part](/mod/git/part.md) | 仓库局部管理 |
| [x git si](/mod/git/si.md) | 提交并推送 |
| [x git ci](/mod/git/ci.md) | 记录对仓库的更改，支持 AI 自动生成提交信息 |
| [x git co](/mod/git/co.md) | 切换分支或恢复工作树文件 |
| [x git cl](/mod/git/cl.md) | 轻量克隆，跳过 LFS 大文件下载 |
| [x git clone](/mod/git/clone.md) | 完整克隆，支持所有选项，克隆后自动应用 gitconfig |
| [x git a](/mod/git/a.md) | `git add` 的简写别名. 添加文件内容到暂存区 |
| [x git ac](/mod/git/ac.md) | `git add . && git commit -m` 的简写别名 |
| [x git ss](/mod/git/ss.md) | `git status -s` 的简写别名. 输出短格式工作树状态 |
| [x git s](/mod/git/s.md) | 显示工作树状态（默认子命令） |
| [x git sm](/mod/git/sm.md) | `git submodule` 的简写别名. 初始化、更新或检查子模块 |
| [x git st](/mod/git/st.md) | `git subtree` 的简写别名. 子树引用管理 |
| [x git pullr](/mod/git/pullr.md) | 更新本地仓库保持与远程仓库同步 |
| [x git pushr](/mod/git/pushr.md) | 将本地仓库的更改推送到指定的远程仓库 |
| [x git sy](/mod/git/sy.md) | git 命令同步操作 |
| [x git last](/mod/git/last.md) | 输出最新的日志信息 |
| [x git unadd](/mod/git/unadd.md) | 取消重置当前 HEAD 更改 |
| [x git is](/mod/git/is.md) | 判断 git 状态 |
| [x git meta](/mod/git/meta.md) | git 元信息获取器 |
| [x git rootout](/mod/git/rootout.md) | 删除指定文件及其所有的 git 历史记录 |
| [x git track](/mod/git/track.md) | 跟踪并连接远程分支 |
| [x git update](/mod/git/update.md) | 拉取或克隆远程仓库 |
| [x git backup](/mod/git/backup.md) | 备份当前仓库到其他仓库中 |
| [x git all](/mod/git/all.md) | git 批量操作 |
| [x git pupu](/mod/git/pupu.md) | 拉取和推送分支 |
| [x git push](/mod/git/push.md) | 推送分支 |
| [x git pull](/mod/git/pull.md) | 拉取当前分支 |
| [x git c](/mod/git/c.md) | 当前仓库成员管理 |
| [x git i](/mod/git/i.md) | 当前仓库 issue 管理 |
| [x git pr](/mod/git/pr.md) | 当前仓库 pr 管理 |
| [x git info](/mod/git/info.md) | 查看当前仓库信息 |
| [x git lz](/mod/git/lz.md) | 通过 lazygit 图形界面完成提交、合并、推送、查看或切换分支等操作 |
