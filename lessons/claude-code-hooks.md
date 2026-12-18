# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control that prompts alone cannot guarantee.

## 1. Why It Matters

Instructions in a prompt or `CLAUDE.md` are advisory: Claude may forget or skip them. Hooks are executed by the harness, so they always run. Use them to enforce formatting, block dangerous commands, log activity or notify you.

## 2. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block or validate commands, edits to protected files |
| `PostToolUse` | After a tool call succeeds | Run formatter or linter, run tests |
| `UserPromptSubmit` | When the user submits a prompt | Add context, validate input |
| `Stop` | When Claude finishes responding | Notify, check work is complete |
| `SubagentStop` | When a subagent finishes | Post-process subagent results |
| `SessionStart` | When a session begins or resumes | Load project context |
| `Notification` | When Claude needs attention | Desktop or chat alert |

## 3. Configuration

Hooks live in `settings.json` (user: `~/.claude/settings.json`, project: `.claude/settings.json`, local: `.claude/settings.local.json`).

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

- `matcher` filters by tool name (regex-style, e.g. `Bash`, `Edit|Write`). It applies to tool events.
- `command` receives event details as JSON on stdin.

## 4. Controlling Behavior with Exit Codes

| Exit code | Effect |
|-----------|--------|
| `0` | Success; stdout is handled normally |
| `2` | Blocking error; stderr is fed back to Claude (for `PreToolUse` the tool call is blocked) |
| Other | Non-blocking error; shown to the user, execution continues |

Hooks can also print structured JSON to stdout for finer control, such as allowing, denying or asking for permission.

## 5. Example: Block Edits to Secrets

```bash
#!/bin/bash
# PreToolUse hook for Edit|Write
file=$(jq -r '.tool_input.file_path')
if [[ "$file" == *.env ]]; then
  echo "Editing .env files is not allowed" >&2
  exit 2
fi
```

## 6. Hooks vs. Other Features

| Feature | Nature | Use for |
|---------|--------|---------|
| `CLAUDE.md` | Advisory context | Conventions, project knowledge |
| Permissions | Allow/deny rules | Which tools may run |
| Hooks | Deterministic code | Guaranteed automation and enforcement |

## Key Takeaways

- Hooks run automatically and deterministically; prompts and `CLAUDE.md` do not guarantee behavior.
- `PreToolUse` can block actions; `PostToolUse` reacts to completed actions.
- Exit code `2` is the blocking signal and feeds stderr back to Claude.
- Use `matcher` to target specific tools.
- Hooks run your commands with your permissions, so review them for security.

## Practice Questions

**1. Which hook event would you use to run a formatter after Claude edits a file?**
`PostToolUse`, with a matcher such as `Edit|Write`.

**2. How does a hook block a tool call?**
Use a `PreToolUse` hook that exits with code `2` (stderr explains why to Claude), or return a structured JSON deny decision.

**3. Why use a hook instead of a `CLAUDE.md` instruction to run tests?**
`CLAUDE.md` is advisory and may be ignored; a hook is executed by the harness every time.

**4. Where can hooks be configured?**
In `settings.json` files at user, project or local level.

**5. What happens on a non-zero exit code other than 2?**
It is a non-blocking error: the user sees it and execution continues.
