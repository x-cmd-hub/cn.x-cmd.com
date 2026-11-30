---
url: /mod/tee.md
---
# x tee

执行命令并将其输出同时写入标准输出和文件。

与传统管道 tee 不同，此方式通过命名管道技术保持命令的 exit code

和环境变量修改。

## 例子

示例: 编译并记录日志(保持 exit code，可用于 CI 判断)

```sh
x tee output.txt -- make build
```

示例: 部署并记录(失败时 exit code 可被捕获)

```sh
x tee deploy.log -- ./deploy.sh
```

示例: 运行测试并保存结果(保留测试失败状态)

```sh
x tee results.txt -- pytest tests/
```

示例: 多命令组合(使用 eval 包装 shell 操作符)

```sh
x tee -a build.log -- eval 'make clean && make'
```

示例: 同时捕获 stdout 和 stderr 到文件

```sh
x tee /tmp/build.log -- make 2>&1
```

## 使用

```sh
x tee
```