# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control over behavior.

## 1. Why It Matters

Instructions in prompts or `CLAUDE.md` are followed by the model, but not guaranteed. Hooks are executed by the harness, so they always run. Use them for formatting, validation, blocking risky actions, logging and notifications.

## 2. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block or approve a tool call, validate input |
| `PostToolUse` | After a tool call succeeds | Run a formatter or linter, log changes |
| `UserPromptSubmit` | When the user submits a prompt | Add context, validate prompts |
| `Notification` | When Claude Code sends a notification | Desktop or chat alerts |
| `Stop` | When Claude finishes responding | Run tests, check completion |
| `SubagentStop` | When a subagent finishes | Post-process subagent work |
| `SessionStart` | When a session begins or resumes | Load project context |

## 3. Configuration

Hooks live in `settings.json` (user, project or local scope). A `matcher` selects which tools the hook applies to.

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

## 4. Input and Output

- The hook receives JSON on stdin (session id, event name, tool name, tool input).
- The exit code controls the outcome:

| Exit code | Meaning |
|-----------|---------|
| `0` | Success; stdout may be shown or added as context depending on the event |
| `2` | Blocking error; stderr is fed back to Claude (for `PreToolUse` the tool call is blocked) |
| Other | Non-blocking error; shown to the user, execution continues |

- Hooks can also print structured JSON for finer control, such as allowing, denying or asking for permission.

## 5. Best Practices

- Keep hooks fast; they run synchronously in the loop.
- Treat hook input as untrusted; quote variables and validate paths.
- Hooks run with your user's permissions, so review hook commands from any shared repo.
- Use `PreToolUse` to enforce rules (e.g. protect `.env` files) rather than relying on prompts.
- Commit project hooks in `.claude/settings.json` to share them with a team.

## Key Takeaways

- Hooks are deterministic: the harness runs them, not the model.
- `PreToolUse` can block; `PostToolUse` reacts after the fact.
- Exit code `2` is the blocking signal and sends stderr back to Claude.
- Configure hooks in `settings.json` with an event, a `matcher` and a command.
- Hooks execute shell commands with your permissions, so secure them carefully.

## Practice Questions

**1. Why use a hook instead of a `CLAUDE.md` instruction to run a formatter?**
Hooks always run because the harness executes them; a `CLAUDE.md` instruction relies on the model remembering to follow it.

**2. Which event lets you stop a tool call before it executes?**
`PreToolUse`.

**3. What does exit code 2 do in a hook?**
It signals a blocking error: stderr is returned to Claude, and for `PreToolUse` the tool call is blocked.

**4. How does a hook receive information about the tool call?**
As JSON on stdin containing the event name, tool name and tool input.

**5. What does the `matcher` field do?**
It filters which tools the hook applies to, such as `Edit|Write`.
