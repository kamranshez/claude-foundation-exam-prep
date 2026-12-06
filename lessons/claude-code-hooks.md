# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving you deterministic control instead of relying on the model to remember an instruction.

## 1. Why It Matters

A line in a prompt or `CLAUDE.md` such as "always run the formatter" is a request, and Claude may skip it. A hook is executed by the harness, so it happens every time. Use hooks to enforce rules, automate chores and block risky actions. They complement [tool use](tool-use.md) and [MCP](mcp.md) tools, because hooks can match on both.

## 2. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block dangerous commands, validate input |
| `PostToolUse` | After a tool call succeeds | Auto-format, lint, run tests |
| `UserPromptSubmit` | When the user submits a prompt | Add context, validate prompts |
| `Notification` | When Claude Code sends a notification | Desktop or chat alerts |
| `Stop` | When Claude finishes responding | Final checks, force more work |
| `SessionStart` | When a session begins or resumes | Load project context |

## 3. Configuration

Hooks live in `settings.json` files (user, project, or local). A hook has an event, an optional `matcher` for tool names, and a command.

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

| Scope | File | Shared? |
|-------|------|---------|
| User | `~/.claude/settings.json` | No, all your projects |
| Project | `.claude/settings.json` | Yes, committed to the repo |
| Local | `.claude/settings.local.json` | No, personal and git-ignored |

The `/hooks` command shows and manages configured hooks. Exact field names and environment variables can change between versions, so check the current docs.

## 4. Input, Output and Exit Codes

The hook receives event details as JSON on stdin (for example `tool_name` and `tool_input`). Its result is controlled by the exit code:

| Exit code | Effect |
|-----------|--------|
| 0 | Success; the action proceeds (stdout may be shown or added as context for some events) |
| 2 | Blocking error; for `PreToolUse` the tool call is blocked and stderr is fed back to Claude |
| Other | Non-blocking error; shown to the user, execution continues |

Hooks can also print structured JSON to make finer decisions, such as allow, deny or ask.

Example `PreToolUse` guard script:

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command')
if echo "$cmd" | grep -q "rm -rf"; then
  echo "Blocked: destructive command" >&2
  exit 2
fi
```

## 5. Hooks vs Other Features

| Feature | Nature | Best for |
|---------|--------|----------|
| Hooks | Deterministic; always run | Rules that must never be skipped |
| `CLAUDE.md` | Guidance Claude reads | Conventions and context |
| Permissions | Allow/deny rules for tools | Controlling what Claude may do |
| Skills | Instructions loaded on demand | Reusable task workflows |

## 6. Security

Hooks run shell commands with your user's permissions. Review hooks from any untrusted repository before enabling them, quote variables, and never pass unvalidated input to a shell.

## Key Takeaways

- Hooks are deterministic: the harness runs them, not the model.
- `PreToolUse` can block actions; `PostToolUse` reacts to completed ones.
- `matcher` filters by tool name (regex-style, e.g. `Edit|Write`).
- Exit code 2 blocks and sends stderr back to Claude; 0 means success.
- Configure in user, project or local `settings.json`; project hooks are shared via git.
- Use hooks for must-happen rules and `CLAUDE.md` for soft guidance.
- Hooks execute arbitrary commands, so treat them as a security surface.

## Practice Questions

**1. Why use a hook instead of telling Claude in `CLAUDE.md` to run a formatter after edits?**
A hook is executed by the harness every time the event occurs, so it is deterministic. `CLAUDE.md` is guidance the model may not follow.

**2. Which event and exit code would you use to stop Claude running `rm -rf`?**
A `PreToolUse` hook matching the Bash tool that exits with code 2. The tool call is blocked and stderr is returned to Claude.

**3. Where do you put a hook that should apply to the whole team?**
In the project `.claude/settings.json`, committed to the repo. Personal hooks go in `.claude/settings.local.json` or `~/.claude/settings.json`.

**4. What does a hook receive as input?**
JSON on stdin describing the event, such as the tool name and tool input.

**5. What is a security concern with hooks?**
They run arbitrary shell commands with your permissions, so hooks from untrusted repositories should be reviewed before use.
