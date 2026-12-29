# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember.

## 1. Why It Matters

Instructions in prompts or `CLAUDE.md` are advisory; Claude may skip them. Hooks are executed by the harness, so they always run. Use them to enforce formatting, block dangerous commands, log activity or inject context.

## 2. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block or validate commands, edits to protected files |
| `PostToolUse` | After a tool call succeeds | Run formatter, linter or tests |
| `UserPromptSubmit` | When the user submits a prompt | Add context, validate input |
| `Stop` | When Claude finishes responding | Notify, run final checks |
| `SessionStart` | When a session starts or resumes | Load project context |
| `Notification` | When Claude needs attention | Desktop alert |

## 3. Configuration

Hooks live in settings files (`~/.claude/settings.json`, `.claude/settings.json`, or `.claude/settings.local.json`). A `matcher` selects which tools the hook applies to.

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

- The hook receives event data as JSON on **stdin** (session ID, tool name, tool input).
- **Exit code 0**: success; stdout may be shown or added as context for some events.
- **Exit code 2**: blocking error. For `PreToolUse` the tool call is blocked and stderr is fed back to Claude.
- **Other non-zero codes**: non-blocking error; execution continues.
- Hooks can also print JSON to control behaviour (for example allow, deny or ask for a permission decision).

## 5. Example: Block Dangerous Commands

```bash
#!/bin/bash
# PreToolUse hook for the Bash tool
cmd=$(jq -r '.tool_input.command')
if echo "$cmd" | grep -q "rm -rf"; then
  echo "Blocked: rm -rf is not allowed" >&2
  exit 2
fi
exit 0
```

## 6. Hooks vs Other Features

| Feature | Nature | Use for |
|---------|--------|---------|
| `CLAUDE.md` | Advisory instructions | Conventions, context |
| Permissions | Allow/deny rules for tools | Access control |
| Hooks | Deterministic scripts | Guaranteed automation |

## 7. Security Notes

- Hooks run with your user's permissions; review them before use.
- Quote shell variables and validate input from stdin.
- Project hooks in a shared repo are code: treat changes like any other code review.

## Key Takeaways

- Hooks are deterministic automation triggered by lifecycle events.
- `PreToolUse` can block; `PostToolUse` reacts after the fact.
- Exit code 2 blocks and sends stderr to Claude; exit 0 is success.
- Configure in `settings.json` using `matcher` plus a command.
- Use hooks for guarantees, `CLAUDE.md` for guidance.

## Practice Questions

1. **Why use a hook instead of a `CLAUDE.md` instruction to run a formatter after every edit?**
   Hooks are executed by the harness every time, while `CLAUDE.md` is advisory and may be ignored.

2. **Which event lets you stop a tool call before it runs?**
   `PreToolUse`, by exiting with code 2 (or returning a deny decision).

3. **How does a hook receive information about the tool call?**
   As JSON on stdin.

4. **What happens when a hook exits with a non-blocking error code such as 1?**
   The error is reported but Claude's execution continues.

5. **Where can hooks be configured?**
   In user, project or local settings files (`~/.claude/settings.json`, `.claude/settings.json`, `.claude/settings.local.json`).
