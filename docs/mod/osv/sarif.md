---
url: /mod/osv/sarif.md
---
# x osv sarif

采用 osv-scanner 扫描系统安装的软件包或本地项目的依赖并生成统一的 SARIF 报告

## 例子

扫描 apt 安装的软件包并生成统一的 SARIF 报告

```sh
x osv sarif dpkg
```

扫描指定目录的 npm 项目的依赖并生成统一的 SARIF 报告

```sh
x osv sarif npm project/dir/
```

扫描指定目录的 pip 项目的依赖生成统一的 SARIF 报告并以 JSON 格式输出

```sh
x osv sarif pip project/dir/ --json
```

## 子命令

| 名称 | 描述 |
| ------- | ------- |
| [x osv sarif auto](#x-osv-sarif-auto) | 自动扫描系统和项目的漏洞（当前仅支持自动扫描 pip 和 npm 项目） |
| [x osv sarif dpkg](#x-osv-sarif-dpkg) | 扫描 dpkg 系的包 |
| [x osv sarif apk](#x-osv-sarif-apk) | 扫描 apk 系的包 |
| [x osv sarif docker](#x-osv-sarif-docker) | 扫描 docker image |
| [x osv sarif pip](#x-osv-sarif-pip) | 扫描 pip 项目 |
| [x osv sarif npm](#x-osv-sarif-npm) | 扫描 npm 项目 |


### x osv sarif auto

自动扫描系统和项目的漏洞（当前仅支持自动扫描 pip 和 npm 项目）


- **使用**:

```sh
x osv sarif auto
```

### x osv sarif dpkg

扫描 dpkg 系的包


- **使用**:

```sh
x osv sarif dpkg
```

### x osv sarif apk

扫描 apk 系的包


- **使用**:

```sh
x osv sarif apk
```

### x osv sarif docker

扫描 docker image


- **使用**:

```sh
x osv sarif docker [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | docker 镜像名 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--all` | 扫描所有 docker image |


### x osv sarif pip

扫描 pip 项目


- **使用**:

```sh
x osv sarif pip [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 项目路径 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--yml` | 以 YAML 格式输出 |
| `--json` | 以 JSON  格式输出 |
| `--csv` | 以 CSV 格式输出 |


### x osv sarif npm

扫描 npm 项目


- **使用**:

```sh
x osv sarif npm [FLAGS] <#1>
```

- **参数**:


| 参数 | 描述 |
| ------- | ------- |
| `#1` | 项目路径 |


- **指令**:


| 名称, 名称简写 | 描述 |
| ------- | ------- |
| `--yml` | 以 YAML 格式输出 |
| `--json` | 以 JSON  格式输出 |
| `--csv` | 以 CSV 格式输出 |
