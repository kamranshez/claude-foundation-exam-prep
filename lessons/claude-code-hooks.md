# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember an instruction.

## 1. Why Hooks Matter

Instructions in prompts or `CLAUDE.md` are advisory: the model may skip them. Hooks are executed by the harness, so they always run. Use them to enforce formatting, block dangerous commands, log activity or inject context.

## 2. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block or validate commands, protect files |
| `PostToolUse` | After a tool call succeeds | Run formatter, linter or tests |
| `UserPromptSubmit` | When the user submits a prompt | Add context, validate input |
| `Stop` | When Claude finishes responding | Notify, or force further work |
| `SubagentStop` | When a subagent finishes | Post-process subagent output |
| `SessionStart` | When a session begins or resumes | Load project context |
| `Notification` | When Claude needs attention | Desktop or chat alerts |

## 3. Configuration

Hooks live in `settings.json` (user: `~/.claude/settings.json`; project: `.claude/settings.json`; local: `.claude/settings.local.json`).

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

- `matcher` selects tools by name (regex-style, e.g. `Bash`, `Edit|Write`). Omit or use `*` to match all.
- Event details arrive as JSON on **stdin** (session id, tool name, tool input).
- `$CLAUDE_PROJECT_DIR` points at the project root.

## 4. Controlling Behavior with Exit Codes

| Exit code | Meaning |
|-----------|---------|
| `0` | Success; stdout may be shown or added as context |
| `2` | Blocking error; stderr is fed back to Claude. On `PreToolUse` the tool call is blocked |
| Other | Non-blocking error; shown to the user, execution continues |

Hooks can also print structured JSON (e.g. a permission decision of allow, deny or ask) for finer control.

Example `PreToolUse` guard (reads JSON from stdin, blocks `rm -rf`):

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command' )
if echo "$cmd" | grep -q 'rm -rf'; then
  echo "Blocked: rm -rf is not allowed" >&2
  exit 2
fi
```

## 5. Hooks vs Other Features

| Feature | Nature | Best for |
|---------|--------|----------|
| `CLAUDE.md` | Advisory instructions | Conventions, context |
| Permissions | Allow/deny rules per tool | Access control |
| Hooks | Deterministic scripts | Enforcement, automation |
| Skills | On-demand instructions | Reusable workflows |

## 6. Security Notes

- Hooks run with your user's permissions and execute arbitrary shell commands. Review hooks from untrusted repos before trusting them.
- Quote variables and validate input from stdin to avoid injection.
- Keep hooks fast; they run inline and slow ones delay the session.

## Key Takeaways

- Hooks are deterministic, harness-run commands tied to lifecycle events.
- `PreToolUse` can block actions; `PostToolUse` suits formatting and testing.
- Exit code `2` is the blocking signal and its stderr goes back to Claude.
- Input arrives as JSON on stdin; configure in `settings.json` with a `matcher`.
- Use hooks when something must always happen; use `CLAUDE.md` for guidance.

## Practice Questions

1. **Why use a hook instead of a `CLAUDE.md` instruction to run a formatter after every edit?**
   Hooks are executed by the harness every time, so they are guaranteed. `CLAUDE.md` is advisory and may be ignored.

2. **Which event and exit code block a tool call before it runs?**
   `PreToolUse` with exit code `2`; stderr is returned to Claude as the reason.

3. **How does a hook receive information about the tool call?**
   As JSON on stdin (including tool name and tool input).

4. **Where can hooks be configured, and which is shared with a team?**
   User, project and local `settings.json` files. `.claude/settings.json` in the project is committed and shared; `.claude/settings.local.json` is personal.

5. **What does a non-zero exit code other than 2 do?**
   It is a non-blocking error: shown to the user, but execution continues.
