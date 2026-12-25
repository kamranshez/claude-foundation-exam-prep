# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember an instruction.

## 1. Why It Matters

A prompt or memory note such as "always run the formatter" is only a request, and the model may skip it. A hook is executed by the harness, so it happens every time. Use hooks for formatting, blocking dangerous commands, logging, notifications and injecting context.

## 2. Common Hook Events

| Event | Fires when | Typical use |
|-------|-----------|-------------|
| `PreToolUse` | Before a tool call runs | Block or approve a call, validate input |
| `PostToolUse` | After a tool call succeeds | Run a formatter or linter, log activity |
| `UserPromptSubmit` | User submits a prompt | Add context, validate the prompt |
| `Notification` | Claude Code sends a notification | Desktop or chat alert |
| `Stop` | Claude finishes responding | Run tests, force continued work |
| `SubagentStop` | A subagent finishes | Check subagent output |
| `SessionStart` | A session begins or resumes | Load project context |

## 3. Configuration

Hooks live in settings files: `~/.claude/settings.json` (user), `.claude/settings.json` (project, shared) or `.claude/settings.local.json` (project, personal).

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "npx prettier --write \"$CLAUDE_PROJECT_DIR\"" }
        ]
      }
    ]
  }
}
```

- `matcher` selects which tools the hook applies to (a name, a regex such as `Edit|Write`, or `*` for all). Events without tools ignore it.
- The hook command receives event details as JSON on stdin.

## 4. Controlling Behaviour with Exit Codes

| Exit code | Meaning |
|-----------|---------|
| `0` | Success; stdout may be shown or used as context for some events |
| `2` | Blocking error; stderr is fed back to Claude, and a `PreToolUse` call is blocked |
| Other | Non-blocking error; shown to the user, execution continues |

Hooks can also print structured JSON for finer control, such as allow, deny or ask decisions for a tool call.

Example: a `PreToolUse` hook on `Bash` that reads the command from stdin and exits `2` with a message if it contains `rm -rf`.

## 5. Hooks vs Other Features

| Feature | Executed by | Guaranteed? |
|---------|-------------|-------------|
| Hook | Harness | Yes, deterministic |
| CLAUDE.md instruction | Model | No, advisory |
| Permission rules | Harness | Yes, but only allow/deny/ask |
| Slash command / skill | Model, on request | No |

## 6. Security Notes

- Hooks run with your user permissions, so review any hook before adding it, especially from shared repos.
- Quote shell variables and validate input from stdin.
- Avoid touching sensitive files such as `.env` in hooks.

## Key Takeaways

- Hooks are harness-run commands tied to lifecycle events, so they are deterministic.
- `PreToolUse` can block a tool call; `PostToolUse` reacts after it.
- Exit code `2` is the blocking signal, and stderr goes back to Claude.
- Use `matcher` to target specific tools.
- Prefer hooks over CLAUDE.md when something must always happen.

## Practice Questions

1. **Why use a hook instead of a CLAUDE.md instruction to run a formatter after every edit?**
   Hooks are executed by the harness every time, while CLAUDE.md is advisory and the model may skip it.

2. **Which event and exit code would you use to stop Claude running a dangerous Bash command?**
   A `PreToolUse` hook matching `Bash` that exits with code `2`. Stderr is returned to Claude.

3. **What does a hook receive as input?**
   Event details as JSON on stdin, such as the tool name and tool input.

4. **Where would you put a hook that the whole team should share?**
   In `.claude/settings.json` in the project, committed to the repo. Personal hooks go in `.claude/settings.local.json` or `~/.claude/settings.json`.

5. **What does a non-zero exit code other than 2 do?**
   It is a non-blocking error: the user sees it and execution continues.
