# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember an instruction.

## 1. Why It Matters

A prompt or `CLAUDE.md` line like "always run the formatter" is a request the model may skip. A hook is executed by the harness, so it happens every time. Use hooks for formatting, blocking dangerous commands, logging, notifications and injecting context. See also [MCP](mcp.md) and [Tool Use](tool-use.md): hooks can match MCP tools by name.

## 2. Common Hook Events

| Event | Fires | Typical use |
|-------|-------|-------------|
| `PreToolUse` | Before a tool call runs | Block or approve a call, validate arguments |
| `PostToolUse` | After a tool call succeeds | Run formatter/linter/tests on edited files |
| `UserPromptSubmit` | When the user submits a prompt | Add context, reject a prompt |
| `Notification` | When Claude needs attention | Desktop or Slack alert |
| `Stop` | When Claude finishes responding | Check work is complete, force continuation |
| `SubagentStop` | When a subagent finishes | Same checks for subagents |
| `SessionStart` | Session begins or resumes | Load project context |

## 3. Configuration

Hooks live in settings files (`~/.claude/settings.json`, `.claude/settings.json` shared with the team, or `.claude/settings.local.json` personal). Each event has matchers (tool names or regex) and the commands to run.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "prettier --write \"$CLAUDE_PROJECT_DIR\"/src" }
        ]
      }
    ]
  }
}
```

- `matcher` is matched against the tool name (e.g. `Bash`, `Edit|Write`, `mcp__github__.*`).
- `/hooks` inside a session lets you view and manage hooks.

## 4. Input and Output

The hook receives JSON on stdin (session id, event name, tool name, tool input, etc.) and communicates back via exit code or JSON on stdout.

| Exit code | Meaning |
|-----------|---------|
| 0 | Success; stdout may be shown or added as context for some events |
| 2 | Blocking error; stderr is fed back to Claude (for `PreToolUse` the call is blocked) |
| Other | Non-blocking error; shown to the user, execution continues |

JSON output can express richer decisions, such as allowing, denying or asking for confirmation on a tool call, or stopping Claude.

Example `PreToolUse` guard (blocks `rm -rf`):

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command // empty')
if echo "$cmd" | grep -q 'rm -rf'; then
  echo "Destructive command blocked" >&2
  exit 2
fi
```

## 5. Hooks vs Other Mechanisms

| Mechanism | Nature | Best for |
|-----------|--------|----------|
| Hook | Deterministic, runs outside the model | Rules that must always happen |
| `CLAUDE.md` | Guidance in context; model may deviate | Conventions and preferences |
| Permission rules | Allow/deny/ask lists per tool | Coarse access control |

## 6. Security Considerations

- Hooks run shell commands with your user's permissions; review any hook before adding it, especially from shared repos.
- Treat the JSON input as untrusted (it may contain model- or file-derived text); quote variables and avoid `eval`.
- Keep hooks fast; slow ones delay every matching tool call.

## Key Takeaways

- Hooks give deterministic, harness-enforced behaviour at lifecycle events; prompts only give guidance.
- Key events: `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Stop`, `Notification`, `SessionStart`.
- Configure in settings JSON with a `matcher` and a `command`; scope is user, project or local.
- Exit code 2 blocks (and sends stderr to Claude); 0 is success; other codes are non-blocking errors.
- Use `PreToolUse` to prevent actions and `PostToolUse` to react after them.
- Hooks execute with your permissions, so audit them like any code.

## Practice Questions

**1. Why choose a hook over a `CLAUDE.md` instruction for "always run the linter after edits"?**
A hook is executed by the harness every time, whereas a `CLAUDE.md` instruction is only guidance the model might not follow.

**2. Which event and exit code would you use to stop Claude from running a dangerous Bash command?**
A `PreToolUse` hook matching `Bash` that exits with code 2; stderr is returned to Claude and the call is blocked.

**3. How would you target all tools from an MCP server named `github` in a hook matcher?**
Use a regex on the tool name such as `mcp__github__.*`.

**4. A hook script exits with code 1. What happens?**
It is a non-blocking error: the user sees the error, but Claude's action continues.

**5. Where would you put a hook so the whole team shares it?**
In `.claude/settings.json`, committed to version control (use `.claude/settings.local.json` for personal hooks).
