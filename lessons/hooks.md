# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving you deterministic control instead of relying on the model to remember an instruction.

## 1. Why Hooks Matter

A line in `CLAUDE.md` such as "always run the formatter" is a request the model may skip. A hook is executed by the harness, so it happens every time. Use hooks for formatting, validation, blocking dangerous commands, logging and notifications. They complement [tool use](tool-use.md) and [MCP](mcp.md) tools, because hooks can match both built-in and `mcp__<server>__<tool>` names.

## 2. Common Hook Events

| Event | Fires when | Typical use |
|-------|-----------|-------------|
| `PreToolUse` | Before a tool call runs | Block or approve a call, validate input |
| `PostToolUse` | After a tool call succeeds | Run a formatter or linter, log changes |
| `UserPromptSubmit` | User submits a prompt | Add context, reject a prompt |
| `Notification` | Claude needs attention | Desktop or chat alert |
| `Stop` | Claude finishes responding | Run tests, force further work |
| `SubagentStop` | A subagent finishes | Validate subagent output |
| `SessionStart` | A session begins or resumes | Load project context |

## 3. Configuration

Hooks live in settings files: `~/.claude/settings.json` (user), `.claude/settings.json` (project, shareable) or `.claude/settings.local.json` (personal, not committed).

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

- `matcher` filters by tool name (regex or exact string); it applies to tool events such as `PreToolUse` and `PostToolUse`.
- `type: "command"` runs a shell command.
- `/hooks` inside a session lets you view and manage configured hooks.

## 4. Input and Output

The hook receives JSON on **stdin** describing the event (session ID, tool name, tool input, working directory). It communicates back through its exit code:

| Exit code | Meaning |
|-----------|---------|
| `0` | Success; stdout is shown or used as context for some events |
| `2` | Blocking error; stderr is fed back to Claude, and in `PreToolUse` the tool call is blocked |
| Other | Non-blocking error; execution continues |

Hooks can also print structured JSON to stdout for finer control, such as a permission decision of allow, deny or ask.

Example `PreToolUse` guard (blocks `rm -rf`):

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command // empty')
if echo "$cmd" | grep -q 'rm -rf'; then
  echo "Destructive command blocked" >&2
  exit 2
fi
exit 0
```

## 5. Security Considerations

- Hooks run with your user permissions, so review any hook before adding it, especially from shared repositories.
- Quote variables and validate input to avoid shell injection.
- Use absolute paths or `$CLAUDE_PROJECT_DIR` so hooks do not depend on the current directory.
- Keep hooks fast; they run synchronously and slow ones delay the session.

## Key Takeaways

- Hooks give deterministic, harness-enforced automation, unlike instructions in prompts.
- Key events: `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Notification`, `Stop`, `SessionStart`.
- Configure them under `hooks` in settings files, with a `matcher` to target tools.
- Input arrives as JSON on stdin; exit code `2` blocks and sends stderr to Claude.
- Hooks run with your privileges, so treat them as code that needs review.

## Practice Questions

1. **Why use a hook instead of a `CLAUDE.md` instruction to run a formatter?**
   A hook is executed by the harness every time, while a `CLAUDE.md` instruction is guidance the model might not follow.

2. **Which event lets you stop a tool call before it runs?**
   `PreToolUse`; exiting with code 2 (or returning a deny decision) blocks the call.

3. **How does a hook receive information about the tool call?**
   Claude Code passes a JSON payload on stdin containing details such as the tool name and tool input.

4. **What does exit code 2 do in a hook?**
   It signals a blocking error: stderr is sent back to Claude, and for `PreToolUse` the tool call is prevented.

5. **Where would you put a hook that the whole team should share?**
   In `.claude/settings.json`, committed to the repository; personal hooks go in `.claude/settings.local.json` or `~/.claude/settings.json`.
