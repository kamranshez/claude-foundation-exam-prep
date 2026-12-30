# Claude Code Hooks

Hooks are user-defined shell commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember an instruction.

## 1. Why It Matters

A line in a prompt or CLAUDE.md is a request, and Claude may not follow it every time. A hook is code run by the harness, so it happens every time. Use hooks to enforce formatting, block dangerous commands, log activity or send notifications. Hooks complement [tool use](tool-use.md) and [MCP](mcp.md) tools, since hooks can match both.

## 2. Common Hook Events

| Event | Fires when | Typical use |
|-------|-----------|-------------|
| `PreToolUse` | Before a tool call runs | Block or approve calls, validate input |
| `PostToolUse` | After a tool call succeeds | Run a formatter or linter, log changes |
| `UserPromptSubmit` | The user submits a prompt | Add context, validate the prompt |
| `Notification` | Claude Code sends a notification | Desktop or chat alert |
| `Stop` | Claude finishes responding | Run tests, check work is complete |
| `SubagentStop` | A subagent finishes | Post-process subagent results |
| `SessionStart` | A session begins or resumes | Load project context |

## 3. Configuration

Hooks live in a `settings.json` file:

| File | Scope |
|------|-------|
| `~/.claude/settings.json` | All your projects |
| `.claude/settings.json` | One project, shareable via git |
| `.claude/settings.local.json` | One project, personal, not committed |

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

- `matcher` filters by tool name (regex-style such as `Edit|Write`, or `Bash`). Omit it or use `*` to match all.
- Tool-related events receive JSON on **stdin** describing the event (session, tool name, tool input).
- Use `/hooks` in Claude Code to view and manage configured hooks.

## 4. Controlling Behavior with Exit Codes

| Exit code | Effect |
|-----------|--------|
| `0` | Success; continue. Stdout may be added as context for some events |
| `2` | Blocking error; stderr is fed back to Claude. For `PreToolUse` the tool call is blocked |
| Other non-zero | Non-blocking error; shown to the user, execution continues |

Hooks can also print structured JSON (for example a permission decision of allow, deny or ask) for finer control.

Example `PreToolUse` guard (blocks `rm -rf`):

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command')
if echo "$cmd" | grep -q 'rm -rf'; then
  echo "Blocked: rm -rf is not allowed" >&2
  exit 2
fi
exit 0
```

## 5. Hooks vs Related Features

| Feature | Nature | Best for |
|---------|--------|----------|
| Hooks | Deterministic code run by the harness | Rules that must always happen |
| CLAUDE.md | Guidance Claude reads | Conventions and context |
| Permissions | Allow/deny rules for tools | Coarse access control |
| Skills / slash commands | Reusable instructions or prompts | Repeatable workflows |

## 6. Security Notes

- Hooks run with **your user's permissions**, so review any hook before adding it, especially from a shared repo.
- Quote variables and validate input to avoid shell injection.
- Use absolute paths or project-relative paths you control.

## Key Takeaways

- Hooks are shell commands triggered by lifecycle events; they make behavior deterministic.
- `PreToolUse` can block a call; `PostToolUse` reacts after it, e.g. formatting.
- Exit code `2` is the blocking signal and its stderr goes back to Claude.
- Configure hooks in `settings.json` (user, project, or local) with a `matcher` and a `command`.
- Hooks execute with your permissions, so treat them as trusted code.

## Practice Questions

**1. Why use a hook instead of writing "always run the formatter" in CLAUDE.md?**
A hook is executed by the harness every time the event fires, so it is deterministic. A CLAUDE.md instruction is guidance that the model may not follow.

**2. Which event and exit code would you use to stop Claude from running a dangerous Bash command?**
A `PreToolUse` hook matching `Bash` that exits with code `2`. The call is blocked and stderr is returned to Claude.

**3. Where would you put a hook that only you want, for one project, and that should not be committed?**
`.claude/settings.local.json`.

**4. A hook exits with code 1. What happens?**
It is a non-blocking error: the user sees it, but execution continues.

**5. How does a hook learn which tool is being called and with what input?**
Claude Code passes event data as JSON on stdin (including the tool name and tool input).
