# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember.

## 1. Why It Matters

Instructions in prompts or `CLAUDE.md` are advisory: Claude may forget or skip them. Hooks are executed by the harness, so they always run. Use them to enforce rules, such as formatting, blocking dangerous commands or logging.

## 2. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block or modify risky calls (e.g. `rm -rf`) |
| `PostToolUse` | After a tool call succeeds | Run formatter or linter on edited files |
| `UserPromptSubmit` | When the user submits a prompt | Add context or validate the prompt |
| `Stop` | When Claude finishes responding | Run tests, notify the user |
| `SessionStart` | When a session begins or resumes | Load project context |
| `Notification` | When Claude needs attention | Desktop alert |

## 3. Configuration

Hooks live in settings files (`~/.claude/settings.json` for user, `.claude/settings.json` for shared project, `.claude/settings.local.json` for personal project settings).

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

- `matcher` filters by tool name (regex-style, e.g. `Bash`, `Edit|Write`).
- The hook receives event details as JSON on stdin.
- `/hooks` lets you view and manage configured hooks.

## 4. Controlling Behaviour with Exit Codes

| Exit code | Effect |
|-----------|--------|
| `0` | Success; stdout may be shown or added as context |
| `2` | Blocking error; for `PreToolUse` the tool call is blocked and stderr is fed back to Claude |
| Other | Non-blocking error; shown to the user, execution continues |

Hooks can also print structured JSON to make finer decisions (allow, deny, ask, add context).

## 5. Hooks vs Other Features

| Need | Best fit |
|------|----------|
| Guaranteed action every time | Hook |
| Guidance and project conventions | `CLAUDE.md` |
| Reusable task instructions loaded on demand | Skill |
| External tools and data | MCP server |

## 6. Best Practices and Safety

- Hooks run with your user permissions and execute arbitrary shell commands; review them before enabling, especially from shared repos.
- Keep hooks fast; they run inline and can slow the session.
- Quote variables and validate input to avoid shell injection.
- Use `PreToolUse` for prevention, `PostToolUse` for cleanup (the tool has already run).

## Key Takeaways

- Hooks are deterministic: the harness runs them, not the model.
- `PreToolUse` can block actions; `PostToolUse` reacts after them.
- Exit code `2` blocks and sends stderr back to Claude.
- Configure in `settings.json` with an event, a `matcher` and a command.
- Treat hooks as code that runs with your privileges.

## Practice Questions

**1. Why use a hook instead of a `CLAUDE.md` instruction to run a formatter?**
Hooks always run because the harness executes them. A `CLAUDE.md` instruction is advisory and may be ignored.

**2. Which event lets you stop a dangerous Bash command before it runs?**
`PreToolUse`, with a hook that exits with code `2`.

**3. What happens when a `PreToolUse` hook exits with code 2?**
The tool call is blocked and the hook's stderr is returned to Claude so it can adjust.

**4. What does the `matcher` field do?**
It selects which tools the hook applies to, such as `Bash` or `Edit|Write`.

**5. Why should you review hooks from a cloned repository?**
They run arbitrary shell commands with your user permissions, so a malicious project could abuse them.
