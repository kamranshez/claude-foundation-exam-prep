# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving you deterministic control instead of relying on the model to remember.

## 1. Why It Matters

Instructions in prompts or `CLAUDE.md` are advisory: Claude may forget or skip them. A hook is executed by the harness itself, so it always runs. Use hooks to enforce rules (block dangerous commands), automate chores (format after edits) and add context (inject project state).

## 2. Common Hook Events

| Event | Fires when | Typical use |
|-------|-----------|-------------|
| `PreToolUse` | Before a tool call runs | Block or approve a command, validate input |
| `PostToolUse` | After a tool call succeeds | Run a formatter or linter, log activity |
| `UserPromptSubmit` | User submits a prompt | Add context, validate the prompt |
| `Stop` | Claude finishes responding | Run tests, notify the user |
| `SessionStart` | A session begins or resumes | Load environment or project context |
| `Notification` | Claude Code sends a notification | Desktop alert when input is needed |

## 3. Configuration

Hooks live in a `settings.json` file under a `hooks` key. Scopes follow settings files: user (`~/.claude/settings.json`), project (`.claude/settings.json`, shared) and local (`.claude/settings.local.json`, personal).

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

- `matcher` filters by tool name (regex-style, e.g. `Edit|Write`, or an MCP tool such as `mcp__server__tool`). Events without tools ignore it.
- `command` is a shell command; `$CLAUDE_PROJECT_DIR` points at the project root.
- The `/hooks` command lets you view and manage configured hooks.

## 4. Input and Output

The hook receives event data as JSON on **stdin** (session ID, tool name, tool input, etc.). It talks back through its exit code:

| Exit code | Meaning |
|-----------|---------|
| 0 | Success; stdout may be added as context for some events |
| 2 | Blocking error; stderr is fed back to Claude, and a `PreToolUse` call is blocked |
| Other | Non-blocking error; shown to the user, execution continues |

Hooks can also print structured JSON for finer control (for example, allow, deny or ask for permission on a `PreToolUse`).

Example: block `rm -rf` in a PreToolUse hook script.

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command' < /dev/stdin)
if echo "$cmd" | grep -q 'rm -rf'; then
  echo "Destructive command blocked" >&2
  exit 2
fi
```

## 5. Hooks vs Other Features

| Feature | Nature | Use for |
|---------|--------|---------|
| Hooks | Deterministic, always run | Enforcement and automation |
| `CLAUDE.md` | Advisory context | Conventions and guidance |
| Permissions | Allow/deny rules for tools | Coarse access control |
| Skills | Model-invoked instructions | Reusable workflows |

## 6. Security Considerations

- Hooks run with your user permissions; review any hook before adding it, especially from a shared project.
- Quote shell variables and validate input from stdin to avoid injection.
- Use absolute paths or `$CLAUDE_PROJECT_DIR` so scripts resolve reliably.

## Key Takeaways

- Hooks are deterministic commands triggered by lifecycle events, unlike advisory prompts.
- `PreToolUse` can block; `PostToolUse` suits formatting and logging; `Stop` suits final checks.
- Configure them in `settings.json` with an event, a `matcher` and a `command`.
- Input arrives as JSON on stdin; exit code 2 is a blocking error whose stderr goes to Claude.
- Treat hooks as executable code with your privileges.

## Practice Questions

**1. Why use a hook instead of a `CLAUDE.md` instruction to run a formatter?**
Hooks always execute; `CLAUDE.md` is only guidance Claude may not follow.

**2. Which event lets you prevent a tool call from running?**
`PreToolUse`, by exiting with code 2 (or returning a deny decision in JSON).

**3. How does a hook script receive the tool's input?**
As JSON on standard input.

**4. What does exit code 2 do?**
It signals a blocking error: stderr is sent back to Claude and, for `PreToolUse`, the tool call is blocked.

**5. What does the `matcher` field do?**
It filters which tools trigger the hook, e.g. `Edit|Write`.
