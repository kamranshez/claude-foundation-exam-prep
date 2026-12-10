# Claude Code Hooks

Hooks are user-defined shell commands that Claude Code runs automatically at specific points in its lifecycle, giving you deterministic control instead of relying on the model to remember an instruction.

## 1. Why It Matters

A line in a prompt or `CLAUDE.md` is only a request; Claude may not follow it every time. A hook is executed by the harness itself, so it always runs. Use hooks to enforce formatting, block dangerous commands, log activity or inject context. Hooks complement [tool use](tool-use.md) and [MCP](mcp.md) tools, since they can match both built-in and MCP tool calls.

## 2. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block or approve a command, validate input |
| `PostToolUse` | After a tool call succeeds | Run a formatter or linter, run tests |
| `UserPromptSubmit` | When the user submits a prompt | Add context, validate or filter prompts |
| `Notification` | When Claude Code sends a notification | Desktop or chat alert |
| `Stop` | When Claude finishes responding | Final checks, force Claude to continue |
| `SubagentStop` | When a subagent finishes | Same as `Stop`, for subagents |
| `SessionStart` | When a session begins or resumes | Load project context |

## 3. Configuration

Hooks live in a settings file: `~/.claude/settings.json` (user), `.claude/settings.json` (project, shared) or `.claude/settings.local.json` (project, personal).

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

- `matcher` filters by tool name (regex-style, e.g. `Edit|Write`, `Bash`, `mcp__server__tool`). Omit it or use `*` to match all.
- Events without tools (such as `Stop`) take no matcher.
- Use `$CLAUDE_PROJECT_DIR` to reference scripts in the project.

## 4. Input and Output

The hook receives JSON on **stdin** (session ID, event name, tool name, tool input, etc.). It communicates back through its **exit code** and optionally JSON on stdout.

| Exit code | Meaning |
|-----------|---------|
| `0` | Success; stdout may be shown or added as context (for some events) |
| `2` | Blocking error; stderr is fed back to Claude. On `PreToolUse` the tool call is blocked |
| Other | Non-blocking error; shown to the user, execution continues |

Example `PreToolUse` script that blocks `rm -rf`:

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command')
if echo "$cmd" | grep -q 'rm -rf'; then
  echo "Destructive command blocked by policy" >&2
  exit 2
fi
exit 0
```

## 5. Hooks vs Other Features

| Need | Best fit |
|------|----------|
| Guaranteed, every-time behaviour | Hook |
| Guidance and conventions Claude should usually follow | `CLAUDE.md` |
| Reusable instructions loaded on demand | Skill |
| Give Claude new capabilities or data | MCP server |

## 6. Security

Hooks run with your user's permissions and execute arbitrary shell commands. Review any hook before adding it, especially from a shared repository, quote shell variables, and never trust tool input blindly.

## Key Takeaways

- Hooks are deterministic: the harness runs them, not the model.
- Key events: `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Stop`, `SessionStart`.
- Configured in `settings.json` with an event, optional `matcher` and a command.
- The hook gets JSON on stdin; exit code `2` blocks and sends stderr back to Claude.
- Use `PreToolUse` to gate actions and `PostToolUse` to format or test.
- Hooks execute shell code with your permissions, so treat them as security-sensitive.

## Practice Questions

**1. Why use a hook instead of writing "always run the formatter" in CLAUDE.md?**
A hook is executed by the harness every time the event fires, so it is guaranteed. CLAUDE.md is guidance the model may not follow.

**2. Which event and exit code would you use to stop Claude running a dangerous Bash command?**
A `PreToolUse` hook matching `Bash` that exits with code `2`. Its stderr is returned to Claude as the reason.

**3. How does a hook receive information about the tool call?**
As JSON on stdin, including the event name, tool name and `tool_input`.

**4. Which event suits running a linter after Claude edits a file?**
`PostToolUse` with a matcher such as `Edit|Write`.

**5. What happens if a hook exits with a code other than 0 or 2?**
It is a non-blocking error: the user sees it, but Claude Code continues.
