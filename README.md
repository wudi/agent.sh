# agent.sh

**An LLM agent that fits between `git` and `jq`.** Just 98 lines of Bash.

```bash
git log -20 --format=%s \
  | ./agent.sh "List user-facing changes as a JSON array of strings" \
  | jq -r '.[] | "- \(.)"' > changelog.md
```

Pipe in data with a goal, or pipe in the task itself.

```bash
cat problem.md | ./agent.sh | tee answer.md
```

The agent can run commands, check their output, and try again.
Only the answer goes to `stdout`. Watch each step on `stderr`.

## Chain agents with Unix tools

Turn customer feedback into a ranked feature list. The first agent normalizes requests, Unix counts them, and the second agent writes the report.

```bash
set -o pipefail
./agent.sh "Give each feature request a consistent short label, one per line. Keep duplicates." < feedback.txt \
  | sort | uniq -c | sort -rn \
  | ./agent.sh "Write a ranked Markdown list. Preserve the exact counts." \
  > priorities.md
```

## Quick start on macOS

```bash
brew install jq coreutils
chmod +x agent.sh
export MODEL="your-model-id"
# Set OPENAI_API_KEY in your environment first.
echo "Explain a Unix pipe in one sentence." | ./agent.sh
```

Commands require approval by default and run with your permissions.
Use an isolated workspace and keep secrets out of the input and command output.

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `MODEL` | Required unless using `--manual` | Model ID for Chat Completions. |
| `OPENAI_API_KEY` | Unset | Bearer token for endpoints that require authentication. |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | API base URL. The script appends `/chat/completions`. |
| `MAX_STEPS` | `10` | Maximum turns per agent, from 1 to 999. |
| `VERIFY` | Unset | Bash command run on `DONE`. A nonzero exit sends feedback to the agent. |
| `NO_COLOR` | Unset | Any nonempty value disables terminal colors. |

The script uses `TMPDIR` (default `/tmp`) for request files. Setting `TERM` to `dumb` disables colors.
Commands inherit only `PATH`, `HOME`, and `LANG` (default `C`).
