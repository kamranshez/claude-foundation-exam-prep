# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember.

## 1. Why It Matters

Instructions in a prompt or `CLAUDE.md` are followed by the model, but not guaranteed. A hook is run by the harness itself, so it happens every time. Use hooks to enforce formatting, block dangerous commands, log activity or send notifications. Hooks pair well with [tool use](tool-use.md) because most events wrap tool calls.

## 2. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool runs | Block or validate a command |
| `PostToolUse` | After a tool succeeds | Run a formatter or linter |
| `UserPromptSubmit` | When the user submits a prompt | Add context or validate input |
| `Notification` | When Claude needs attention | Desktop or chat alert |
| `Stop` | When Claude finishes responding | Run tests, final checks |
| `SubagentStop` | When a subagent finishes | Check subagent output |
| `SessionStart` | When a session begins or resumes | Load project context |

## 3. Configuration

Hooks live in settings files (`~/.claude/settings.json` for user, `.claude/settings.json` for project, `.claude/settings.local.json` for personal project overrides). A `matcher` selects which tools the hook applies to.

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

## 4. Input and Control

The hook command receives event details as JSON on stdin (for example `tool_name` and `tool_input`). It communicates back through its exit code:

| Exit code | Meaning |
|-----------|---------|
| 0 | Success; the action continues |
| 2 | Blocking error; stderr is fed back to Claude (for `PreToolUse`, the tool call is blocked) |
| Other | Non-blocking error; shown to the user, execution continues |

Hooks can also print structured JSON to stdout for finer control, such as allowing, denying or asking for permission.

```bash
# Block commands that touch .env files
cmd=$(jq -r '.tool_input.command // ""')
if echo "$cmd" | grep -q '\.env'; then
  echo "Access to .env files is not allowed" >&2
  exit 2
fi
```

## 5. Hooks vs Other Mechanisms

| Mechanism | Guaranteed? | Best for |
|-----------|-------------|----------|
| Hook | Yes, run by the harness | Rules that must always apply |
| `CLAUDE.md` | No, model-followed guidance | Conventions and context |
| Permissions | Yes, allow/deny rules | Which tools and commands may run |

## 6. Security Notes

- Hooks run shell commands with your user permissions, so review them before adding.
- Quote variables and validate input from stdin to avoid injection.
- Use absolute paths or `$CLAUDE_PROJECT_DIR` for scripts.
- Keep hooks fast; slow hooks delay every matching action.

## Key Takeaways

- Hooks are deterministic: the harness runs them, not the model.
- `PreToolUse` can block; `PostToolUse` reacts after the fact.
- Exit code 2 is the blocking signal, and stderr goes back to Claude.
- Input arrives as JSON on stdin; matchers filter by tool name.
- Use `CLAUDE.md` for guidance and hooks for rules that must always hold.

## Practice Questions

**1. Why choose a hook over a `CLAUDE.md` instruction to run a formatter after every edit?**
A hook is executed by the harness every time, while `CLAUDE.md` is only guidance the model may not follow.

**2. Which event and exit code would you use to stop Claude from running a destructive shell command?**
`PreToolUse` with a matcher for the Bash tool, and exit code 2 (stderr explains the reason to Claude).

**3. How does a hook script learn which tool is being called?**
Claude Code sends event JSON on stdin, including `tool_name` and `tool_input`.

**4. A hook exits with code 1. What happens?**
It is a non-blocking error: the message is shown to the user and Claude continues.

**5. Where would you put a hook that applies only to one project and is shared with the team?**
In `.claude/settings.json` in the project (use `.claude/settings.local.json` for personal, uncommitted settings).
