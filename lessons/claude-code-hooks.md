# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember an instruction.

## 1. Why Hooks Matter

Instructions in prompts or `CLAUDE.md` are advisory: the model may skip them. A hook is executed by the harness, so it always runs. Use hooks to enforce formatting, block dangerous commands, log activity, or inject context. Hooks complement [tool use](tool-use.md) and [MCP](mcp.md) tools, since they can match both.

## 2. Common Hook Events

| Event | Fires | Typical use |
|-------|-------|-------------|
| `PreToolUse` | Before a tool call runs | Block or modify risky calls (e.g. `rm -rf`) |
| `PostToolUse` | After a tool call succeeds | Run a formatter or linter on edited files |
| `UserPromptSubmit` | When the user submits a prompt | Add context or validate the prompt |
| `Stop` | When Claude finishes responding | Run tests; force Claude to continue if checks fail |
| `SessionStart` | When a session begins or resumes | Load project context |
| `Notification` | When Claude needs attention | Desktop alert |

## 3. Configuration

Hooks live in `settings.json` (user: `~/.claude/settings.json`; project: `.claude/settings.json`; local: `.claude/settings.local.json`).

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

- `matcher` filters by tool name (regex-style, e.g. `Bash`, `Edit|Write`, `mcp__server__tool`).
- The hook receives event details as JSON on stdin.

## 4. Exit Codes and Control

| Exit code | Meaning |
|-----------|---------|
| `0` | Success; stdout is handled normally |
| `2` | Blocking error; stderr is fed back to Claude (and `PreToolUse` blocks the call) |
| Other | Non-blocking error; shown to the user, execution continues |

Hooks can also print structured JSON to stdout to allow, deny, or ask for permission, or to stop Claude.

## 5. Example: Block Destructive Commands

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command')
if echo "$cmd" | grep -q 'rm -rf'; then
  echo "Blocked: rm -rf is not allowed" >&2
  exit 2
fi
```

Registered as a `PreToolUse` hook with matcher `Bash`, this stops the command and tells Claude why.

## 6. Security Considerations

- Hooks run with your user permissions, so review them before adding.
- Quote variables and validate input to avoid shell injection.
- Prefer project hooks that are committed and code-reviewed.

## Key Takeaways

- Hooks are deterministic; prompts and `CLAUDE.md` are not.
- `PreToolUse` can block, `PostToolUse` can react (format, lint), `Stop` can enforce completion checks.
- Exit code `2` is the blocking signal; stderr goes back to Claude.
- Configure in `settings.json` with an event, a `matcher`, and a command.
- Hooks execute arbitrary commands, so treat them as trusted code.

## Practice Questions

**1. Why use a hook instead of a `CLAUDE.md` instruction to run a formatter after every edit?**
A hook is executed by the harness every time, so it is guaranteed. A `CLAUDE.md` instruction relies on the model remembering it.

**2. Which event and exit code would you use to prevent Claude from running a specific Bash command?**
`PreToolUse` with matcher `Bash`, exiting with code `2`. The stderr message is returned to Claude.

**3. What does the `matcher` field do?**
It filters which tools trigger the hook, by tool name (e.g. `Edit|Write`, or an MCP tool name).

**4. How could you make Claude keep working until tests pass?**
Use a `Stop` hook that runs the tests and, on failure, returns a blocking result so Claude continues.

**5. Where can hooks be configured?**
In user, project, or local `settings.json` files.
