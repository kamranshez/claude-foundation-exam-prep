# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving you deterministic control instead of relying on the model to remember an instruction.

## 1. Why It Matters

A line in `CLAUDE.md` is guidance: Claude usually follows it, but not always. A hook is code that the harness runs every time its event fires. Use hooks when something must always happen (format after every edit, block writes to `.env`, log every command). They build on [tool use](tool-use.md) because most hooks fire around tool calls.

## 2. Common Hook Events

| Event | Fires when | Typical use |
|-------|-----------|-------------|
| `PreToolUse` | Before a tool runs | Block or approve calls, validate input |
| `PostToolUse` | After a tool succeeds | Run a formatter or linter, log changes |
| `UserPromptSubmit` | User submits a prompt | Add context, reject unsafe prompts |
| `Notification` | Claude needs attention or permission | Desktop or chat alert |
| `Stop` | Claude finishes responding | Run tests, force more work |
| `SubagentStop` | A subagent finishes | Check subagent output |
| `SessionStart` | A session begins or resumes | Load project context |

Check the official docs for the current full list of events.

## 3. Configuration

Hooks live in a `settings.json` file under the `hooks` key. A `matcher` selects which tools the hook applies to (tool name or regex; omit or use `*` for all).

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

| Settings file | Scope |
|---------------|-------|
| `~/.claude/settings.json` | All your projects (user) |
| `.claude/settings.json` | This project, shared via version control |
| `.claude/settings.local.json` | This project, just you (not committed) |

The `/hooks` command shows and edits configured hooks inside a session.

## 4. How a Hook Talks to Claude

The hook receives JSON on **stdin** (event name, tool name, tool input, session info). It answers with its **exit code** and optional output.

| Exit code | Meaning |
|-----------|---------|
| `0` | Success; stdout is shown to the user (for some events it is added to context) |
| `2` | Blocking error; stderr is fed back to Claude. For `PreToolUse` the tool call is blocked |
| Other | Non-blocking error; shown to the user and execution continues |

A hook can also print structured JSON (for example a `permissionDecision` of allow, deny or ask for `PreToolUse`) for finer control.

Example `PreToolUse` guard (blocks edits to `.env`):

```bash
#!/bin/bash
path=$(jq -r '.tool_input.file_path // empty')
if [[ "$path" == *".env"* ]]; then
  echo "Editing .env files is not allowed." >&2
  exit 2
fi
exit 0
```

## 5. Hooks vs Other Features

| Need | Best fit |
|------|----------|
| Guaranteed automatic action on an event | Hook |
| Soft guidance and conventions | `CLAUDE.md` |
| Allow or deny specific tools | Permission rules |
| Reusable capability Claude chooses to use | Skill, subagent or MCP server |

## 6. Security Considerations

- Hooks run shell commands with **your user's permissions**; review any hook before enabling it, especially from a shared repo.
- Treat hook input as untrusted: quote variables and validate paths.
- Use absolute paths or `$CLAUDE_PROJECT_DIR` so hooks do not depend on the working directory.
- Keep hooks fast; they run inline and slow ones delay Claude.

## Key Takeaways

- Hooks give deterministic, automatic behaviour at lifecycle events; `CLAUDE.md` only guides.
- The main events are `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Notification` and `Stop`.
- Configure them in `settings.json` (user, project or local) with a `matcher` for tools.
- A hook reads JSON on stdin; exit code `2` blocks and sends stderr back to Claude.
- Hooks execute with your permissions, so review them like any script.

## Practice Questions

1. **Why use a hook instead of a `CLAUDE.md` instruction to run a formatter after every edit?**
   A hook is executed by the harness every time, so it is guaranteed. A `CLAUDE.md` instruction is only guidance that Claude may skip.

2. **Which event lets you block a tool call before it happens?**
   `PreToolUse`. Exiting with code 2 (or returning a deny decision) blocks the call.

3. **What does exit code 2 do in a hook?**
   It signals a blocking error: stderr is returned to Claude, and for `PreToolUse` the tool call does not run.

4. **How does a hook receive information about the tool call?**
   As JSON on stdin, including the tool name and its input.

5. **Where would you put a hook that the whole team should share?**
   In `.claude/settings.json`, committed to the repository. Personal-only hooks go in `.claude/settings.local.json` or `~/.claude/settings.json`.
