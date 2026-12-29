# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember.

## 1. Why It Matters

Instructions in prompts or `CLAUDE.md` are advisory: Claude may forget them. Hooks are executed by the harness, so they always run. Use them to enforce formatting, block dangerous commands, log activity or inject context.

## 2. Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block or approve a call, validate input |
| `PostToolUse` | After a tool call succeeds | Run a formatter or linter, log |
| `UserPromptSubmit` | When the user submits a prompt | Add context, validate prompts |
| `Notification` | When Claude sends a notification | Desktop or chat alerts |
| `Stop` | When Claude finishes responding | Run tests, force further work |
| `SubagentStop` | When a subagent finishes | Check subagent output |
| `SessionStart` | When a session starts or resumes | Load project context |

## 3. Configuration

Hooks live in `settings.json` (user `~/.claude/settings.json`, project `.claude/settings.json`, or local `.claude/settings.local.json`).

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

- `matcher` selects tools by name (regex, e.g. `Bash`, `Edit|Write`). It applies to tool events.
- `type: "command"` runs a shell command.
- The event data is passed to the command as JSON on **stdin** (session id, tool name, tool input).

## 4. Controlling Behavior with Exit Codes

| Exit code | Meaning |
|-----------|---------|
| `0` | Success; stdout may be shown or added as context |
| `2` | **Blocking** error; stderr is fed back to Claude (for `PreToolUse` the tool call is blocked) |
| Other | Non-blocking error; shown to the user, execution continues |

Hooks can also print JSON to stdout for finer control, for example a permission decision of allow, deny or ask.

## 5. Example: Block Dangerous Commands

```bash
#!/bin/bash
# PreToolUse hook for Bash
cmd=$(jq -r '.tool_input.command')
if echo "$cmd" | grep -q "rm -rf"; then
  echo "Blocked: rm -rf is not allowed" >&2
  exit 2
fi
exit 0
```

## 6. Hooks vs Other Features

| Feature | Nature | Use for |
|---------|--------|---------|
| `CLAUDE.md` | Advisory guidance | Conventions, context |
| Permissions | Allow/deny rules per tool | Access control |
| Hooks | Deterministic code | Guaranteed automation and checks |
| Skills | Reusable instructions loaded on demand | Repeatable workflows |

## 7. Security Notes

- Hooks run with your user's permissions, so review them before use.
- Quote shell variables and validate input from stdin.
- Project hooks come from the repo, so treat untrusted repos with care.

## Key Takeaways

- Hooks are deterministic: the harness runs them, not the model.
- `PreToolUse` can block a call; `PostToolUse` reacts after it.
- Exit code `2` is the blocking signal and stderr goes back to Claude.
- Input arrives as JSON on stdin; `matcher` filters by tool name.
- Configure them in `settings.json` at user, project or local scope.
- Use hooks for must-happen rules; use `CLAUDE.md` for guidance.

## Practice Questions

1. **Why use a hook instead of a `CLAUDE.md` instruction to run a formatter after every edit?**
   Hooks are executed by the harness, so they run every time. `CLAUDE.md` is advisory and may be ignored.

2. **Which event lets you stop a tool call before it runs?**
   `PreToolUse`, by exiting with code 2 (or returning a deny decision).

3. **How does a hook command receive information about the tool call?**
   As JSON on stdin, including the tool name and tool input.

4. **What does exit code 2 do in a `PostToolUse` hook?**
   The tool already ran, so it cannot be undone; stderr is fed back to Claude as feedback.

5. **Where can hooks be configured?**
   In `settings.json` files at user, project (`.claude/settings.json`) or local (`.claude/settings.local.json`) scope.
