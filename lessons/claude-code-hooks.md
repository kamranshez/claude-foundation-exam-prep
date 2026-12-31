# Claude Code Hooks

Hooks are user-defined shell commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember.

## 1. Why It Matters

Instructions in a prompt or `CLAUDE.md` are advisory; Claude may skip them. Hooks are enforced by the harness, so they suit rules that must always happen: formatting after edits, blocking dangerous commands, logging, or notifications.

## 2. Common Hook Events

| Event | Fires when | Typical use |
|-------|-----------|-------------|
| `PreToolUse` | Before a tool call runs | Block or validate commands, protect files |
| `PostToolUse` | After a tool call succeeds | Run formatter or linter, run tests |
| `UserPromptSubmit` | User submits a prompt | Add context, validate input |
| `Notification` | Claude sends a notification | Desktop or chat alert |
| `Stop` | Claude finishes responding | Final checks, force more work |
| `SubagentStop` | A subagent finishes | Validate subagent output |
| `SessionStart` | A session starts or resumes | Load project context |

Check the official docs for the current full list of events.

## 3. Configuration

Hooks live in `settings.json` (user: `~/.claude/settings.json`, project: `.claude/settings.json`, local: `.claude/settings.local.json`). A `matcher` selects which tools the hook applies to.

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

The `/hooks` command in a session lets you view and manage hooks.

## 4. Input and Output

- The hook receives JSON on **stdin** (session ID, event name, tool name and tool input).
- The **exit code** controls the result:

| Exit code | Meaning |
|-----------|---------|
| 0 | Success; Claude continues |
| 2 | Blocking error; stderr is fed back to Claude (for `PreToolUse` the tool call is blocked) |
| Other | Non-blocking error; shown to the user, execution continues |

- Hooks can instead print structured JSON to stdout for finer control (for example, a permission decision or extra context).

Example `PreToolUse` guard script:

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command')
if echo "$cmd" | grep -q "rm -rf"; then
  echo "Blocked: rm -rf is not allowed" >&2
  exit 2
fi
```

## 5. Security and Best Practices

- Hooks run with **your user's permissions**; review any hook before adding it.
- Quote variables and validate inputs; tool input is untrusted.
- Keep hooks fast; they run synchronously in the agent loop.
- Use project hooks for team-wide rules, and local settings for personal ones.

## Key Takeaways

- Hooks give deterministic, harness-enforced behavior; prompts are only advisory.
- `PreToolUse` can block; `PostToolUse` reacts to completed calls.
- Exit code 2 blocks and sends stderr back to Claude.
- Configure in `settings.json` with an event, a `matcher` and a command.
- Treat hooks as code running with your permissions.

## Practice Questions

**1. Why use a hook instead of a `CLAUDE.md` instruction to run a formatter?**
Hooks are executed by the harness every time; a `CLAUDE.md` instruction is advisory and may be skipped.

**2. Which event lets you stop a dangerous Bash command before it runs?**
`PreToolUse`, exiting with code 2 (or returning a deny decision in JSON).

**3. What does exit code 2 do in a hook?**
It signals a blocking error; stderr is sent back to Claude, and for `PreToolUse` the tool call is blocked.

**4. How does a hook receive details about the tool call?**
As JSON on stdin, including the tool name and tool input.

**5. What does the `matcher` field do?**
It restricts the hook to specific tools, such as `Edit|Write`.
