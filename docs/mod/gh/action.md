---
url: /mod/gh/action.md
---
# x gh action

GitHub action 管理

## 例子

罗列存储库中的工作流

```sh
x gh action workflow ls --repo <owner/repo>
```

罗列显示目标工作流的运行信息

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

罗列储存库中的工作流的运行信息

```sh
x gh action run ls --repo <owner/repo>
```

从 &lt;owner/repo&gt; 仓库中 下载 &lt;artifact_id&gt; 构建产物

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x gh action workflow](/mod/gh/action-workflow.md) | 工作流管理 |
| [x gh action run](/mod/gh/action-run.md) | 工作流运行管理 |
| [x gh action artifact](/mod/gh/action-artifact.md) | 构建产物管理 |
