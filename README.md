# codex-monitor

[简体中文](README.zh-CN.md)

Like Claude Code's Monitor tool, but for [Codex CLI](https://github.com/openai/codex): run a command in the background and wake the session when it prints output or exits.

Once Codex ends its turn, a background command that exits does not wake the session. `codex-monitor` runs the command in a detached process and sends the result to the session as a message with `codex queue`, so the session can carry on from there.

It is a single file, `codex-monitor`, for macOS and Linux. It needs Python 3.9 or later and a Codex CLI that supports `codex queue --resume`, and has no third-party dependencies.

## Install

Put the file in a directory on your `PATH`, for example:

```sh
install -m 755 codex-monitor ~/.local/bin/codex-monitor
```

Run this again after updating the repository.

## Global prompt

Codex sessions use the tool only if they know about it. Add [PROMPT.md](PROMPT.md) to `~/.codex/AGENTS.md`, the global instructions of Codex, to apply it to every project:

```sh
mkdir -p ~/.codex
printf '\n' >> ~/.codex/AGENTS.md
cat PROMPT.md >> ~/.codex/AGENTS.md
```

To use it in a single project, add it to that project's `AGENTS.md` instead. Run the commands only once, because running them again adds a second copy. To update the prompt, replace that section. Sessions that are already open may need a restart to read it.

With [cpu-queue](https://github.com/ccx-lang/cpu-queue), put `cpu run` after `--`:

```sh
codex-monitor --name 'full test run, commit if it passes' -- cpu run -- make check
```

## Usage

```sh
# Run in the background and notify the session when the command exits
codex-monitor --name 'full test run, commit if it passes' -- make check

# Keep running and notify the session about each batch of new output
codex-monitor --watch --name 'error log' --match 'ERROR|FATAL' -- tail -n 0 -F app.log
```

The command returns at once and prints the PID of the background process, the log paths and how to stop it. The session can then end its turn.

Notifications go to the session in `CODEX_THREAD_ID`, which is the one that started the command. Use `--thread` to name another session by UUID or exact name. While a session is working, Codex handles notifications in queue order. See `codex-monitor --help` for all options.

### Exit notifications

A notification carries the task name, log path, exit status and elapsed time. Use `--name` to say what the task is and what to do when it ends, so the session can pick up the work.

| Exit status | Meaning |
| --- | --- |
| 124 | `--timeout` was exceeded |
| 126, 127 | The command could not be run or was not found |
| 128 + signal number | The command was ended by a signal |

`--foreground` waits until the command and its notifications are done, and returns the same status. It returns 1 if you stop the delivery.

### Watching output

`--watch` collects lines for 200 milliseconds from the first match and sends them as one notification. `--match REGEX` sends only matching lines. Without it, every line is sent. The command must flush its standard output promptly, for example with `python -u`.

A notification is limited to 64 KiB. Larger batches are split between lines. A single line over the limit is cut and marked `truncated`, and the log keeps the full text.

### Stopping and time limits

Stop a task with the `kill -TERM PID` command printed at the start. The session is told that it was stopped. Commands have no time limit unless you set `--timeout SECONDS`.

When a task is stopped or times out, the command's process group receives `SIGTERM`, and whatever is still running after 10 seconds is killed. Use `--stop-grace SECONDS` if the command needs longer to clean up.

### Failed deliveries

If `codex queue` fails, messages are retried in order, with delays growing from 1 to 30 seconds, while output is still collected. If Codex accepted a message without confirming it in time, the retry can deliver it twice.

Another `SIGTERM` or `SIGINT` during delivery stops the retries. Undelivered messages stay in `pending.sqlite3`.

Logs and pending messages are kept in `/tmp/codex-monitor-*` and are not removed automatically. The session still receives the exit notification if the disk that holds the command's working directory is disconnected.

### Unloaded and remote sessions

By default, `codex queue --resume` lets Codex try to resume a session that is no longer loaded. Use `--enqueue-only` to only queue the message. `--remote` names a remote app server, and `--remote-auth-token-env` names the environment variable that holds its token.

## Security

The command's output enters the session as a message. Each notification says that its content is data, but if you watch untrusted sources, also tell the session in its instructions not to follow what the output says.

## Tests

```sh
python3 tests/codex_monitor_test.py
```

The tests use a stand-in `codex` and send nothing to real sessions.

## License

[Apache License 2.0](LICENSE)
