# claude-session

A CLI tool to browse, search, and inspect your [Claude Code](https://claude.ai/code) conversation history from the terminal.

Claude Code stores all sessions as `.jsonl` files under `~/.claude/projects/`. This tool makes them navigable without digging through raw JSON.

## Install

```bash
curl -o ~/.local/bin/claude-session \
  https://raw.githubusercontent.com/qwert22356/claude-session/main/claude-session
chmod +x ~/.local/bin/claude-session
```

Make sure `~/.local/bin` is in your `$PATH`. On macOS/Linux it usually is; if not, add this to your `.zshrc` / `.bashrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

**Requirements:** Python 3.10+ (pre-installed on macOS 12+)

## Usage

```
claude-session                              List all sessions (newest first)
claude-session --time                       Sort by modification time
claude-session --project <name>            Filter by project path
claude-session <id>                         Show full session transcript
claude-session <id> --head <n>             Show first N exchanges
claude-session <id> --grep <pattern>       Search within a session
claude-session --grep <pattern>            Search across all sessions
```

## Examples

**List all sessions:**
```
$ claude-session

Users/jason/Documents/2026/my-project
  2026-06-15 19:08  5ada8fb0-9a54-4ad8-883b-7990da4a8711  怎么查你的历史session id?
  2026-06-14 17:57  0e0a2f19-bf09-40ca-a06b-c356e6777e1d  帮我分析一下这个数据集...
  2026-06-13 16:20  89bd4cf8-aeb1-406d-b5e9-c2640a9c9e89  给我整个大纲，梳理逻辑...

3 session(s) total
```

**Preview first 2 exchanges of a session:**
```
$ claude-session 89bd4cf8-aeb1-406d-b5e9-c2640a9c9e89 --head 2

Session: 89bd4cf8-aeb1-406d-b5e9-c2640a9c9e89

User  2026-06-13 17:08
给我整个大纲，梳理逻辑...

Assistant  2026-06-13 17:10
# 大纲
...
```

**Search across all sessions:**
```
$ claude-session --grep "SAI"

89bd4cf8  (2026-06-13 17:08)  [user]     ...缺少社区sonic和SAI的能力...
89bd4cf8  (2026-06-13 17:28)  [assistant] ...SAI壁垒是核心竞争力...

2 match(es)
```

**Resume a session in Claude Code:**
```bash
claude --resume 89bd4cf8-aeb1-406d-b5e9-c2640a9c9e89
```

## How it works

Claude Code writes each conversation to `~/.claude/projects/<project-path-hash>/<session-id>.jsonl`. Each line is a JSON record. This tool reads those files, deduplicates streamed assistant messages, and renders them in a readable format.

Session files are stored locally — nothing is sent anywhere.

## Related

- [supa-check](https://github.com/qwert22356/supa-check) — CLI to monitor Supabase free-tier projects
