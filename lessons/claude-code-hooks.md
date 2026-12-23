# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at set points in its lifecycle, giving deterministic control that prompts alone cannot guarantee.

## 1. Why It Matters

Instructions in prompts or `CLAUDE.md` are advisory: Claude may forget or skip them. A hook is executed by the harness, not by the model, so it always runs. Use hooks for formatting, blocking dangerous commands, logging, notifications and injecting context.

## 2. Common Hook Events

| Event | Fires | Typical use |
|-------|-------|-------------|
| `PreToolUse` | Before a tool call runs | Block or approve a command, validate input |
| `PostToolUse` | After a tool call succeeds | Run a formatter or linter, log changes |
| `UserPromptSubmit` | When the user submits a prompt | Add context, reject a prompt |
| `Notification` | When Claude needs attention | Desktop or chat alert |
| `Stop` | When Claude finishes responding | Run tests, force further work |
| `SubagentStop` | When a subagent finishes | Post-process subagent output |
| `SessionStart` | When a session begins or resumes | Load project context |

## 3. Configuration

Hooks live in a settings file: `~/.claude/settings.json` (user), `.claude/settings.json` (project, shared) or `.claude/settings.local.json` (project, personal).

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

- `matcher` filters by tool name (regex-style, e.g. `Bash`, `Edit|Write`). Omit or use `*` to match all.
- `type: "command"` runs a shell command.
- The hook receives event details as JSON on stdin (tool name, tool input, session info).

## 4. Controlling Behaviour with Exit Codes

| Exit code | Meaning |
|-----------|---------|
| `0` | Success. Stdout may be shown or added as context (for some events) |
| `2` | Blocking error. For `PreToolUse` the tool call is blocked and stderr is fed back to Claude |
| Other | Non-blocking error. Shown to the user, execution continues |

Hooks can also print structured JSON (for example a permission decision of allow, deny or ask) for finer control.

### Example: block `rm -rf`

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command')
if echo "$cmd" | grep -q 'rm -rf'; then
  echo "Destructive command blocked" >&2
  exit 2
fi
```

## 5. Hooks vs Other Mechanisms

| Mechanism | Guaranteed? | Best for |
|-----------|-------------|----------|
| Hook | Yes, runs every time | Enforced rules and automation |
| `CLAUDE.md` | No, advisory | Conventions and project context |
| Permissions (allow/deny) | Yes | Which tools may run |
| Skills / slash commands | On demand | Reusable workflows |

## 6. Security Considerations

- Hooks run with your user permissions, so review them like any script.
- Treat hook input as untrusted: quote variables and validate paths.
- Project hooks in a shared repo run for everyone who uses it, so review changes to `.claude/settings.json`.

## Key Takeaways

- Hooks are run by the harness, so they are deterministic, unlike prompt instructions.
- `PreToolUse` can block actions; `PostToolUse` reacts to completed ones.
- Exit code `2` blocks and sends stderr back to Claude; `0` means success.
- Configure in `settings.json` with an event, a `matcher` and a command.
- Hooks execute arbitrary commands, so treat them as security-sensitive.

## Practice Questions

1. **Why use a hook instead of a `CLAUDE.md` instruction to run a formatter after every edit?**
   Hooks run deterministically every time; `CLAUDE.md` guidance is advisory and may be ignored.

2. **Which event lets you prevent a tool call from running?**
   `PreToolUse`, by exiting with code 2 (or returning a deny decision).

3. **What does a hook exit code of 2 do in `PreToolUse`?**
   It blocks the tool call and passes stderr back to Claude as feedback.

4. **How do you limit a hook to file edits only?**
   Set `matcher` to `Edit|Write` (the relevant tool names).

5. **Why must project-level hooks be reviewed carefully?**
   They execute arbitrary shell commands with the user's permissions for everyone using the repo.
