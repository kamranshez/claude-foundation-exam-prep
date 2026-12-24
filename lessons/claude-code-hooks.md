# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember instructions.

## 1. Why It Matters

Instructions in `CLAUDE.md` or a prompt are suggestions the model may skip. A hook is executed by the harness, so it always runs. Use hooks to enforce formatting, block dangerous commands, log activity or inject context.

## 2. Where Hooks Are Configured

| File | Scope |
|------|-------|
| `~/.claude/settings.json` | All your projects (user) |
| `.claude/settings.json` | One project, shared via git |
| `.claude/settings.local.json` | One project, personal, not committed |

## 3. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block or validate commands |
| `PostToolUse` | After a tool call succeeds | Run formatter or linter |
| `UserPromptSubmit` | When the user submits a prompt | Add context, validate input |
| `Notification` | When Claude needs attention | Desktop alerts |
| `Stop` | When Claude finishes responding | Run tests, final checks |
| `SubagentStop` | When a subagent finishes | Post-process subagent output |
| `SessionStart` | At session start or resume | Load environment context |

## 4. Example Configuration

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

The `matcher` filters by tool name (regex-style, e.g. `Edit|Write`). Events without tools ignore it.

## 5. Input and Output

- The hook receives JSON on **stdin** describing the event (session id, tool name, tool input, etc.).
- **Exit code 0**: success; stdout may be shown or added as context.
- **Exit code 2**: blocking error. For `PreToolUse`, the tool call is blocked and stderr is fed back to Claude.
- **Other non-zero codes**: non-blocking error; execution continues.
- Hooks may also print structured JSON to control decisions (e.g. allow, deny, or ask).

Example `PreToolUse` guard (blocks `rm -rf`):

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command // empty')
if echo "$cmd" | grep -q 'rm -rf'; then
  echo "Destructive command blocked" >&2
  exit 2
fi
exit 0
```

## 6. Hooks vs Other Features

| Feature | Nature |
|---------|--------|
| `CLAUDE.md` | Guidance the model may follow |
| Permissions (allow/deny) | Rules on which tools can run |
| Hooks | Deterministic code run by the harness |
| Skills | Reusable instructions loaded on demand |

## 7. Best Practices and Security

- Hooks run with your user permissions: review them, since they can execute arbitrary code.
- Keep hooks fast; they run inline and slow ones stall the session.
- Quote shell variables and validate input from stdin.
- Prefer `PreToolUse` for prevention and `PostToolUse` for cleanup.
- Test hooks manually by piping sample JSON into the script.

## Key Takeaways

- Hooks give deterministic, harness-executed automation at lifecycle events.
- `PreToolUse` can block actions; `PostToolUse` reacts after them.
- Exit code 2 blocks and sends stderr back to Claude; 0 means success.
- Hooks receive event data as JSON on stdin and are set in `settings.json` files.
- Use hooks, not `CLAUDE.md`, when a behavior must always happen.
- Hooks run arbitrary commands, so treat them as trusted code.

## Practice Questions

**1. Why use a hook instead of a `CLAUDE.md` instruction to run a formatter after every edit?**
A hook is executed by the harness every time, so it is guaranteed. A `CLAUDE.md` instruction is only guidance the model might forget.

**2. Which event and exit code would you use to stop Claude from running a dangerous shell command?**
A `PreToolUse` hook (matching the Bash tool) that exits with code 2; stderr is returned to Claude.

**3. How does a hook receive information about the tool call?**
As JSON on standard input, including fields such as the tool name and `tool_input`.

**4. Where would you put a hook that applies to only you in a single project and should not be committed?**
In `.claude/settings.local.json`.

**5. What is the main security concern with hooks?**
They run arbitrary commands with your user permissions, so untrusted or unreviewed hook configurations can be harmful.
