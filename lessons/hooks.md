# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember.

## 1. Why It Matters

Instructions in prompts or `CLAUDE.md` are advice: Claude may forget or skip them. Hooks are enforced by the harness, so "always format after editing" or "never touch `.env`" happens every time. They can also block actions and feed information back to Claude. See also [tool use](tool-use.md) and [MCP](mcp.md), since hooks match on tool names, including MCP tools.

## 2. Hook Events

| Event | Fires when | Typical use |
|-------|-----------|-------------|
| `PreToolUse` | Before a tool runs | Block dangerous commands, require approval |
| `PostToolUse` | After a tool succeeds | Run formatter, linter or tests |
| `UserPromptSubmit` | User submits a prompt | Add context, validate input |
| `Notification` | Claude needs attention | Desktop or push alert |
| `Stop` | Claude finishes responding | Check work is complete, notify |
| `SubagentStop` | A subagent finishes | Validate subagent output |
| `SessionStart` | A session begins or resumes | Load project context |

## 3. Configuration

Hooks live in settings files (`~/.claude/settings.json` for user, `.claude/settings.json` for shared project, `.claude/settings.local.json` for personal project). A `matcher` selects tools by name (regex or `*`).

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

The `/hooks` command lets you view and manage configured hooks.

## 4. Input and Control

The hook receives JSON on stdin (session id, event name, tool name and tool input). It controls Claude through its exit code:

| Exit code | Effect |
|-----------|--------|
| 0 | Success; stdout may be added as context for some events |
| 2 | Blocking error; stderr is fed back to Claude (for `PreToolUse` the tool call is blocked) |
| Other | Non-blocking error; shown to the user, execution continues |

A hook can instead print structured JSON to stdout for finer control, such as allowing, denying or asking for permission.

```bash
#!/bin/bash
# PreToolUse hook: block edits to .env files
path=$(jq -r '.tool_input.file_path // empty')
if [[ "$path" == *.env ]]; then
  echo "Editing .env is not allowed" >&2
  exit 2
fi
```

## 5. Hooks vs Other Features

| Need | Best fit |
|------|----------|
| Guaranteed, deterministic action | Hook |
| Guidance and project conventions | `CLAUDE.md` |
| New capability or external system | MCP server / tool |

## 6. Security

Hooks run shell commands with your user's permissions. Review hook code, quote variables, validate input, use absolute paths (or `$CLAUDE_PROJECT_DIR`) and never run hooks from untrusted sources.

## Key Takeaways

- Hooks are deterministic, harness-run commands at lifecycle events; prompts are only suggestions.
- `PreToolUse` can block; `PostToolUse` reacts after the tool has run.
- Exit code 2 is a blocking error and its stderr goes back to Claude.
- Configure in `settings.json` with an event, a `matcher` and a command.
- Hooks execute with your permissions, so treat them as trusted code.

## Practice Questions

**1. Which hook event lets you stop a tool call before it executes?**
`PreToolUse`, by exiting with code 2 (or returning a deny decision in JSON).

**2. You want Prettier to run after every file edit. Which event and matcher?**
`PostToolUse` with matcher `Edit|Write`.

**3. What does exit code 2 do in a hook?**
It signals a blocking error: stderr is fed back to Claude, and for `PreToolUse` the tool call is blocked.

**4. Why use a hook instead of a `CLAUDE.md` rule for "never edit .env"?**
Hooks are enforced deterministically by the harness; `CLAUDE.md` is guidance the model might not follow.

**5. How does a hook receive information about the tool call?**
As JSON on stdin, including the tool name and tool input.
