# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving you deterministic control instead of relying on the model to remember.

## 1. Why It Matters

Instructions in prompts or memory are suggestions Claude may not follow. Hooks are executed by the harness, so they always run. Use them to enforce formatting, block dangerous commands, log activity or inject context.

## 2. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block or approve a call, validate inputs |
| `PostToolUse` | After a tool call succeeds | Run formatters, linters, tests |
| `UserPromptSubmit` | When the user submits a prompt | Add context, validate prompts |
| `Notification` | When Claude Code sends a notification | Desktop or chat alerts |
| `Stop` | When Claude finishes responding | Final checks, summaries |
| `SubagentStop` | When a subagent finishes | Post-process subagent work |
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

- `matcher` selects tool names (exact, `|` alternatives or regex). Omit or use `*` for all.
- Each hook has a `type` (usually `command`) and the command to run.

## 4. Input and Output

- The hook receives JSON on **stdin** describing the event (session ID, tool name, tool input, etc.).
- **Exit code 0**: success; stdout may be shown or added as context.
- **Exit code 2**: blocking error. For `PreToolUse`, the tool call is blocked and stderr is fed back to Claude.
- **Other non-zero codes**: non-blocking error; execution continues.
- Hooks can also return structured JSON to make decisions (for example allow, deny or ask for a tool call).

Example `PreToolUse` guard (blocks `rm -rf`):

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command' )
if echo "$cmd" | grep -q 'rm -rf'; then
  echo "Destructive command blocked" >&2
  exit 2
fi
exit 0
```

## 5. Hooks vs Other Features

| Feature | Nature | Best for |
|---------|--------|----------|
| Hooks | Deterministic, run by the harness | Rules that must always apply |
| CLAUDE.md / memory | Guidance in context, model may deviate | Conventions and preferences |
| Permissions | Allow/deny rules for tools | Access control |
| Skills | Instructions loaded on demand | Reusable workflows |

## 6. Security Considerations

- Hooks run shell commands with your user permissions, so review them before use.
- Treat project-level hooks from untrusted repos with caution.
- Quote variables and validate input to avoid command injection.

## Key Takeaways

- Hooks are deterministic automation triggered by lifecycle events.
- `PreToolUse` can block actions; `PostToolUse` reacts to completed ones.
- Exit code 2 blocks and sends stderr to Claude; code 0 means success.
- Configure in `settings.json` with an event, optional `matcher` and a command.
- Use hooks for rules that must always happen; use CLAUDE.md for soft guidance.

## Practice Questions

1. **Why use a hook instead of a CLAUDE.md instruction to run a formatter after every edit?**
   Hooks are executed by the harness and always run; CLAUDE.md is guidance the model might skip.

2. **Which event lets you prevent a tool call from executing?**
   `PreToolUse`, by exiting with code 2 (or returning a deny decision).

3. **What does a hook with exit code 2 do on `PreToolUse`?**
   It blocks the tool call and passes stderr back to Claude so it can adjust.

4. **How does a hook receive information about the event?**
   As JSON on standard input.

5. **What does the `matcher` field do?**
   It filters which tools (for example `Edit|Write`) trigger the hook.
