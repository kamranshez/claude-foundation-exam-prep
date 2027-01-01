# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember.

## 1. Why It Matters

Instructions in prompts or memory are followed "most of the time". Hooks are executed by the harness, so they are guaranteed. Use them for formatting, blocking dangerous actions, logging and notifications.

## 2. Common Hook Events

| Event | Fires when | Typical use |
|-------|-----------|-------------|
| `PreToolUse` | Before a tool call runs | Block or validate commands |
| `PostToolUse` | After a tool call succeeds | Run formatters or linters |
| `UserPromptSubmit` | User submits a prompt | Add context, validate input |
| `Notification` | Claude needs attention | Desktop or chat alerts |
| `Stop` | Claude finishes responding | Run tests, final checks |
| `SubagentStop` | A subagent finishes | Post-process subagent output |
| `SessionStart` | A session begins or resumes | Load environment or context |

## 3. Configuration

Hooks live in `settings.json` (user `~/.claude/settings.json`, project `.claude/settings.json`, or local `.claude/settings.local.json`).

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "npx prettier --write \"$CLAUDE_FILE_PATH\"" }
        ]
      }
    ]
  }
}
```

- `matcher` filters by tool name (regex-style, e.g. `Bash`, `Edit|Write`). Omit it or use `*` to match all.
- The hook receives event details as JSON on stdin (tool name, tool input, session info).

## 4. Controlling Behavior with Exit Codes

| Exit code | Effect |
|-----------|--------|
| `0` | Success. Stdout may be shown or added as context depending on event |
| `2` | Blocking error. For `PreToolUse` the tool call is blocked and stderr is fed back to Claude |
| Other | Non-blocking error. Shown to the user, execution continues |

Hooks can also print structured JSON to stdout for finer control (for example, allow, deny or ask on a tool call).

## 5. Example: Block Dangerous Commands

```bash
#!/bin/bash
# PreToolUse hook for Bash
cmd=$(jq -r '.tool_input.command')
if echo "$cmd" | grep -q "rm -rf /"; then
  echo "Blocked: destructive command" >&2
  exit 2
fi
exit 0
```

## 6. Hooks vs Other Features

| Feature | Guaranteed? | Best for |
|---------|-------------|----------|
| Hooks | Yes, run by the harness | Rules that must always apply |
| CLAUDE.md / memory | No, advisory | Conventions and context |
| Permissions | Yes, for allow/deny rules | Coarse tool access control |
| Skills | Model-invoked | Reusable task instructions |

## 7. Security Notes

- Hooks run with your user's permissions. Review hook commands before adding them, especially in shared project settings.
- Quote variables and validate input from stdin to avoid injection.

## Key Takeaways

- Hooks are deterministic, harness-run commands tied to lifecycle events.
- `PreToolUse` can block; `PostToolUse` is ideal for formatting and linting.
- Exit code `2` blocks and sends stderr back to Claude; other non-zero codes do not block.
- Configure in `settings.json` with an event, optional `matcher`, and a command.
- Use hooks when something must always happen; use CLAUDE.md for guidance.

## Practice Questions

1. **Why use a hook instead of a CLAUDE.md instruction to run a formatter after edits?**
   Hooks are executed by the harness every time, so they are guaranteed, while CLAUDE.md is advisory.

2. **Which event and exit code block a tool call before it runs?**
   `PreToolUse` with exit code `2`; stderr is returned to Claude.

3. **How do you make a hook fire only for file edits?**
   Set `matcher` to `Edit|Write` (tool names) on the event.

4. **A hook exits with code 1. What happens?**
   It is a non-blocking error: the user sees it and execution continues.

5. **Where can hooks be configured?**
   In user, project or local `settings.json` files under the `hooks` key.
