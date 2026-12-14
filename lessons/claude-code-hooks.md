# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving you deterministic control instead of relying on the model to remember.

## 1. Why It Matters

Instructions in prompts or CLAUDE.md are advisory: Claude may forget or skip them. A hook is executed by the harness, so it always runs. Use hooks to enforce formatting, block dangerous commands, log activity or inject context.

## 2. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block or approve a call, validate input |
| `PostToolUse` | After a tool call succeeds | Run a formatter or linter, run tests |
| `UserPromptSubmit` | When the user submits a prompt | Add context, validate prompts |
| `Notification` | When Claude Code sends a notification | Desktop or chat alerts |
| `Stop` | When Claude finishes responding | Final checks, force continuation |
| `SubagentStop` | When a subagent finishes | Verify subagent output |
| `SessionStart` | When a session starts or resumes | Load project context |

## 3. Configuration

Hooks live in settings files: `~/.claude/settings.json` (user), `.claude/settings.json` (project, shared) or `.claude/settings.local.json` (project, personal). A `matcher` selects which tools the hook applies to.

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

- The hook receives event data as **JSON on stdin** (e.g. `tool_name`, `tool_input`, `session_id`).
- **Exit code 0**: success; stdout may be added as context for some events.
- **Exit code 2**: blocking error. For `PreToolUse`, the tool call is blocked and stderr is fed back to Claude.
- **Other non-zero codes**: non-blocking error; execution continues.
- A hook can instead print structured JSON to control decisions (for example allow, deny or ask for a tool call).

## 5. Example: Block Edits to Secrets

```bash
#!/bin/bash
# PreToolUse hook: reads JSON from stdin
path=$(jq -r '.tool_input.file_path // empty')
if [[ "$path" == *.env ]]; then
  echo "Editing .env files is not allowed." >&2
  exit 2
fi
exit 0
```

## 6. Security Notes

- Hooks run with your user's permissions. Review hook commands before adding them, especially from shared repos.
- Quote variables and validate input to avoid injection.
- Prefer hooks over CLAUDE.md instructions for rules that must never be broken.

## Key Takeaways

- Hooks are deterministic: the harness runs them, not the model.
- `PreToolUse` can block; `PostToolUse` is for follow-up actions like formatting.
- Input arrives as JSON on stdin; exit code 2 blocks and sends stderr back to Claude.
- `matcher` filters by tool name (regex such as `Edit|Write`).
- Configure in user, project or local settings files.

## Practice Questions

1. **Why use a hook instead of a CLAUDE.md instruction to run a formatter?**
   Hooks always execute; CLAUDE.md instructions are advisory and may be ignored.

2. **Which event lets you stop a tool call before it runs?**
   `PreToolUse`, by exiting with code 2 (or returning a deny decision).

3. **How does a hook script receive information about the tool call?**
   As JSON on stdin, including `tool_name` and `tool_input`.

4. **What does exit code 2 do in a `PreToolUse` hook?**
   It blocks the tool call and passes stderr back to Claude as feedback.

5. **Where can project-shared hooks be configured?**
   In `.claude/settings.json` (personal-only ones go in `.claude/settings.local.json`).
