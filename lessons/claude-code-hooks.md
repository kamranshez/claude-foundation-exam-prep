# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember.

## 1. Why It Matters

Instructions in prompts or `CLAUDE.md` are advisory: Claude may forget or skip them. Hooks are executed by the harness, so they always run. Use them to enforce rules (block dangerous commands), automate chores (format after edits) and add context.

## 2. Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block or modify risky calls |
| `PostToolUse` | After a tool call succeeds | Run formatters, linters, tests |
| `UserPromptSubmit` | When the user submits a prompt | Add context, validate prompts |
| `Notification` | When Claude needs attention | Desktop or chat alerts |
| `Stop` | When Claude finishes responding | Force continued work, run checks |
| `SubagentStop` | When a subagent finishes | Validate subagent output |
| `SessionStart` | When a session begins or resumes | Load project context |

## 3. Configuration

Hooks live in `settings.json` (user `~/.claude/settings.json`, project `.claude/settings.json`, or local `.claude/settings.local.json`).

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

- `matcher` selects which tools the hook applies to (a name, a regex-style `Edit|Write`, or `*` for all). Events without tools ignore it.
- `type: "command"` runs a shell command.
- The hook receives event details as JSON on stdin (tool name, tool input, session info).

## 4. Controlling Behavior with Exit Codes

| Exit code | Meaning |
|-----------|---------|
| `0` | Success; stdout may be added as context for some events |
| `2` | Blocking error; stderr is fed back to Claude, and for `PreToolUse` the tool call is blocked |
| Other | Non-blocking error; shown to the user, execution continues |

Hooks can also print structured JSON (for example a permission decision of allow, deny or ask) for finer control.

Example `PreToolUse` guard script:

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command')
if echo "$cmd" | grep -q "rm -rf"; then
  echo "Blocked: destructive command" >&2
  exit 2
fi
```

## 5. Hooks vs. Other Features

| Feature | Nature |
|---------|--------|
| `CLAUDE.md` | Advisory guidance Claude reads |
| Permissions rules | Allow/deny lists for tools |
| Hooks | Deterministic code run by the harness |
| Skills | Instructions Claude loads when relevant |

## 6. Best Practices and Cautions

- Keep hooks fast; they run synchronously and slow every matching action.
- Hooks run with your user permissions. Review them like any script, and quote variables to avoid injection.
- Be careful with `Stop` hooks that always block, which can cause endless loops.
- Prefer project-level hooks for team rules, committed to the repo.

## Key Takeaways

- Hooks are deterministic: the harness runs them, not the model.
- Key events: `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Stop`, `Notification`, `SessionStart`.
- Exit code `2` blocks and sends stderr back to Claude; `0` is success.
- Configure them in `settings.json` with a `matcher` and a command.
- Use hooks for enforcement and automation, `CLAUDE.md` for guidance.

## Practice Questions

1. **Why use a hook instead of a `CLAUDE.md` instruction to run a formatter after every edit?**
   Hooks are executed deterministically by the harness; `CLAUDE.md` is advisory and Claude may skip it.

2. **Which event and exit code would you use to prevent Claude from running a dangerous shell command?**
   A `PreToolUse` hook matching `Bash` that exits with code `2`, with the reason written to stderr.

3. **What does the `matcher` field do?**
   It selects which tools a hook applies to, such as `Edit|Write` or `*` for all tools.

4. **Where does a hook receive information about the tool call?**
   As JSON on stdin, including the tool name and tool input.

5. **What risk comes with a `Stop` hook that always blocks?**
   Claude can never finish, creating an endless loop.
