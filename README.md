# agent.sh

**An LLM agent that fits between `git` and `jq`.** Under 100 lines of Bash.

https://asciinema.org/a/1277578

## Quick start on macOS and Linux

Install `agent.sh` in `/usr/local/bin` with one command.

```bash
tmp=$(mktemp) && curl -fsSL https://raw.githubusercontent.com/wudi/agent.sh/refs/heads/master/agent.sh -o "$tmp" && sudo mkdir -p /usr/local/bin && sudo install -m 755 "$tmp" /usr/local/bin/agent.sh && rm -f "$tmp"
```

Requires Bash, curl, jq and GNU timeout. Install missing tools with `brew install jq coreutils` on macOS or `sudo apt install bash curl jq coreutils` on Debian/Ubuntu.

With `/usr/local/bin` on your `PATH`, set `OPENAI_API_KEY`, replace `your-model-id`, and run `agent.sh` from any directory.

```bash
export MODEL="your-model-id"
echo "Explain a Unix pipe in one sentence." | agent.sh
```

Each model request includes the current local time and time zone, OS and architecture, Bash version, and working directory. Home paths use `~`.
Commands require approval by default and run with your permissions.
Use an isolated workspace and keep secrets out of the input and command output.

<details>
<summary>Download to the current directory only</summary>

With `jq` and GNU `timeout` installed, run the following command and use `bash agent.sh` in this directory.

```bash
curl -fsSL https://raw.githubusercontent.com/wudi/agent.sh/refs/heads/master/agent.sh -o agent.sh && chmod +x agent.sh
```

</details>

## Unix pipelines

```bash
git log -20 --format=%s \
  | agent.sh "List user-facing changes as a JSON array of strings" \
  | jq -r '.[] | "- \(.)"' > changelog.md
```

Pipe in data with a goal, or pipe in the task itself.

```bash
cat problem.md | agent.sh | tee answer.md
```

The agent can run commands, check their output, and try again.
Only the answer goes to `stdout`. Watch each step on `stderr`.

## Chain agents with Unix tools

Turn customer feedback into a ranked feature list. The first agent normalizes requests, Unix counts them, and the second agent writes the report.

```bash
set -o pipefail
agent.sh "Give each feature request a consistent short label, one per line. Keep duplicates." < feedback.txt \
  | sort | uniq -c | sort -rn \
  | agent.sh "Write a ranked Markdown list. Preserve the exact counts." \
  > priorities.md
```

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `MODEL` | Required unless using `--manual` | Model ID for Chat Completions. |
| `OPENAI_API_KEY` | Unset | Bearer token for endpoints that require authentication. |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | API base URL. The script appends `/chat/completions`. |
| `MAX_STEPS` | `100` | Maximum turns per agent, from 1 to 999. |
| `VERIFY` | Unset | Bash command run on `DONE`. A nonzero exit sends feedback to the agent. |
| `NO_COLOR` | Unset | Any nonempty value disables terminal colors. |

The script uses `TMPDIR` (default `/tmp`) for request files. Setting `TERM` to `dumb` disables colors.
Commands inherit `PATH`, `HOME`, `LANG` (default `C`), and `TZ` if set. Use `TZ=Asia/Shanghai agent.sh "What time is it?"` to override the system time zone.

## License
MIT
