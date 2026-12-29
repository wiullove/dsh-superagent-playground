# dsh-superagent-playground

Product experience repository for dsh-superagent on YSS DM Harness RC5.

## Usage

dsh-superagent runs on the DeepSeek Harness (`dsh`) command line.

### Quick start

环境要求：推荐使用 Node.js 18 或更高版本。

Install [Node.js](https://nodejs.org/), then start the Web UI:

```sh
npx @deepseek-ai/dsh web
```

The command starts the Web UI at `http://127.0.0.1:3080` by default and opens it in the default browser for a local launch. Pass `--no-open` to run the server without opening a browser.

### One-shot task

Run a single task in a fresh session from the terminal:

```sh
npx @deepseek-ai/dsh --profile headless "your task"
```

The command runs one fresh persisted session, prints the final answer, and exits.

### Other entry modes

| Command | Purpose |
| --- | --- |
| `npx @deepseek-ai/dsh --profile acp` | Serve automation clients over ACP stdio. |
| `npx @deepseek-ai/dsh --profile sdk` | Serve SDK clients over JSON-RPC stdio. |

See the [DeepSeek Harness documentation](https://deepseek-harness.github.io/deepseek-harness/) for the full Web UI guide and CLI reference.

## 反馈

有问题请提 Issue。
