# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember instructions.

## 1. Why It Matters

Prompts and `CLAUDE.md` are suggestions; Claude may skip them. Hooks are executed by the harness, so they always run. Use them for formatting, blocking dangerous commands, logging, notifications and injecting context.

## 2. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block or approve calls, validate input |
| `PostToolUse` | After a tool call succeeds | Run formatter or linter, log changes |
| `UserPromptSubmit` | When the user submits a prompt | Add context, validate prompts |
| `Notification` | When Claude needs attention | Desktop or chat alerts |
| `Stop` | When Claude finishes responding | Run tests, force continued work |
| `SubagentStop` | When a subagent finishes | Post-process subagent results |
| `SessionStart` | On session start or resume | Load project context |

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

- `matcher` filters by tool name (regex or exact); omit it or use `*` to match all.
- The hook receives event data as JSON on stdin (session id, tool name, tool input).

## 4. Exit Codes and Control

| Exit code | Meaning |
|-----------|---------|
| `0` | Success; stdout may be shown or added as context for some events |
| `2` | Blocking error; stderr is fed back to Claude (for `PreToolUse` the call is blocked) |
| Other | Non-blocking error; shown to the user, execution continues |

Hooks can also print JSON to stdout for finer control, for example a `PreToolUse` permission decision of allow, deny or ask.

## 5. Hooks vs Other Features

| Feature | Nature | Use when |
|---------|--------|----------|
| `CLAUDE.md` | Guidance Claude reads | Conventions, preferences |
| Permissions | Allow/deny rules for tools | Static access control |
| Hooks | Deterministic code at events | Must-happen automation or dynamic checks |
| Skills | On-demand instructions | Reusable workflows |

## 6. Best Practices and Safety

- Hooks run with your user permissions; review them like any script.
- Quote shell variables and validate stdin input; treat it as untrusted.
- Keep hooks fast; slow ones delay every matching event.
- Use `PreToolUse` with exit code 2 to protect files such as `.env` or production configs.
- Commit project hooks in `.claude/settings.json` so the team shares them.

## Key Takeaways

- Hooks give deterministic, harness-executed automation; prompts do not.
- `PreToolUse` can block, `PostToolUse` reacts after the fact.
- Exit code 2 is the blocking signal; stderr goes back to Claude.
- Configure with `matcher` plus a `command` in `settings.json`.
- Hooks run with your privileges, so write and review them carefully.

## Practice Questions

1. **Which hook event would you use to stop Claude from editing `.env`?**
   `PreToolUse` with a matcher on Edit/Write, exiting with code 2.

2. **How does a hook receive information about the tool call?**
   As JSON on stdin.

3. **What does exit code 2 do in a hook?**
   It signals a blocking error; stderr is returned to Claude, and for `PreToolUse` the tool call is blocked.

4. **Why use a hook instead of a `CLAUDE.md` instruction to run a formatter?**
   Hooks always execute; `CLAUDE.md` instructions are only guidance the model may not follow.

5. **Which event suits running tests when Claude finishes a turn?**
   `Stop`.
