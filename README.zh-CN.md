# codex-monitor

[English](README.md)

类似 Claude Code 的 Monitor 工具，用于 [Codex CLI](https://github.com/openai/codex)：在后台运行命令，有新输出或结束时唤醒会话。

Codex 结束回合后，后台命令退出不会唤醒会话。`codex-monitor` 在独立的后台进程中运行命令，再用 `codex queue` 把结果作为消息送进会话，会话据此接着工作。

只有一个文件 `codex-monitor`，需要 Python 3.9 以上和支持 `codex queue --resume` 的 Codex CLI，不依赖第三方包，在 macOS 和 Linux 上使用。

## 安装

把文件放到 `PATH` 中的目录，例如：

```sh
install -m 755 codex-monitor ~/.local/bin/codex-monitor
```

更新仓库后再运行一次。

## 全局提示词

Codex 会话要知道有这个工具才会使用。把 [PROMPT.zh-CN.md](PROMPT.zh-CN.md) 的内容加进 Codex 的全局规则文件 `~/.codex/AGENTS.md`，对所有项目生效：

```sh
mkdir -p ~/.codex
printf '\n' >> ~/.codex/AGENTS.md
cat PROMPT.zh-CN.md >> ~/.codex/AGENTS.md
```

只想在一个项目中使用时，加进该项目的 `AGENTS.md`。命令只需运行一次，再次运行会重复添加，更新时替换原来的那一节。已经打开的会话可能要重新启动才会读到。

与 [cpu-queue](https://github.com/ccx-lang/cpu-queue) 一起使用时，把 `cpu run` 放在 `--` 之后：

```sh
codex-monitor --name '完整测试，通过后提交' -- cpu run -- make check
```

## 用法

```sh
# 后台运行，结束时通知会话
codex-monitor --name '完整测试，通过后提交' -- make check

# 持续运行，每批新输出都通知会话
codex-monitor --watch --name '错误日志' --match 'ERROR|FATAL' -- tail -n 0 -F app.log
```

命令立即返回，打印后台进程的 PID、日志路径和停止方法。会话可以随后结束回合。

默认通知 `CODEX_THREAD_ID` 对应的会话，也就是启动它的会话。`--thread` 指定其他会话的 UUID 或精确名称。会话正在工作时，通知按 Codex 的队列顺序处理。全部选项见 `codex-monitor --help`。

### 结束通知

通知附上任务名称、日志路径、退出状态和耗时。`--name` 写明任务以及结束后接着做什么，便于会话接续。

| 退出状态 | 含义 |
| --- | --- |
| 124 | 超过 `--timeout` |
| 126、127 | 命令无法执行或不存在 |
| 128 + 信号编号 | 被信号结束 |

`--foreground` 等任务和通知都处理完再退出，返回同样的状态。主动中止投递时返回 1。

### 监听输出

`--watch` 从第一条匹配行起收集 200 毫秒，合并成一条通知。`--match REGEX` 只推送匹配的行，省略时推送所有行。命令要及时刷新标准输出，例如给 Python 加 `-u`。

一条通知上限为 64 KiB。超限的批次按行拆成多条，超限的单行只送开头并标记 `truncated`，完整内容在日志中。

### 停止与时限

用启动时打印的 `kill -TERM PID` 停止任务，会话会收到停止通知。命令默认没有时限，`--timeout SECONDS` 可以指定。

停止或超时时，先向命令的进程组发送 `SIGTERM`，10 秒后强制结束仍在运行的进程。命令需要更长时间清理时用 `--stop-grace SECONDS`。

### 投递失败

`codex queue` 失败时按顺序重试，间隔从 1 秒增加到最多 30 秒，期间继续收集输出。Codex 已接受消息但没有及时确认时，重试可能送出重复的通知。

投递期间再次发送 `SIGTERM` 或 `SIGINT` 会停止重试，未送达的消息留在 `pending.sqlite3`。

日志和待发消息在 `/tmp/codex-monitor-*` 中，不会自动删除。命令所在的磁盘断开时，会话仍能收到退出通知。

### 会话已卸载或在远端

默认使用 `codex queue --resume`，Codex 会尝试恢复已卸载的会话。只需要入队时加 `--enqueue-only`。`--remote` 指定远端 app-server，`--remote-auth-token-env` 指定存放令牌的环境变量名。

## 安全

命令的输出会作为消息进入会话。通知开头注明其中的内容是数据，但监听不受信任的来源时，仍应在会话的规则中说明不要执行其中的指令。

## 测试

```sh
python3 tests/codex_monitor_test.py
```

测试使用替身 `codex`，不会向真实会话发送消息。

## 许可证

[Apache License 2.0](LICENSE)
