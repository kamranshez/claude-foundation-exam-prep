# Claude Code Hooks

Hooks are user-defined shell commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember an instruction.

## 1. Why It Matters

A prompt or a CLAUDE.md rule such as "always run the formatter" is only a request, and Claude may skip it. A hook is executed by the harness itself, so it always runs. Use hooks to enforce rules, automate chores and block risky actions. This complements [tool use](tool-use.md) and [MCP](mcp.md) tools, since hooks can match on those tool calls.

## 2. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `PreToolUse` | Before a tool call runs | Block dangerous commands, validate input |
| `PostToolUse` | After a tool call succeeds | Auto-format, lint, run tests |
| `UserPromptSubmit` | When the user submits a prompt | Add context, validate prompts |
| `Stop` | When Claude finishes responding | Check work is complete, notify |
| `SubagentStop` | When a subagent finishes | Validate subagent output |
| `Notification` | When Claude Code sends a notification | Desktop or chat alerts |
| `SessionStart` | When a session begins or resumes | Load project context |
| `PreCompact` | Before context compaction | Save state |

## 3. Configuration

Hooks live in a settings file: `~/.claude/settings.json` (user), `.claude/settings.json` (project, shareable) or `.claude/settings.local.json` (project, personal).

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

- `matcher` selects which tools the hook applies to (tool name, regex such as `Edit|Write`, or `*` for all). MCP tools are matched by names like `mcp__server__tool`.
- Events without tools (such as `Stop`) take no matcher.
- `type: "command"` runs a shell command. Use `$CLAUDE_PROJECT_DIR` to refer to the project root.

## 4. Input and Output

The hook receives a JSON object on **stdin** with fields such as `session_id`, `hook_event_name`, `tool_name` and `tool_input`.

| Exit code | Effect |
|-----------|--------|
| `0` | Success; stdout is handled per event (shown to the user, or added as context for some events) |
| `2` | Blocking error; stderr is fed back to Claude. For `PreToolUse` this blocks the tool call |
| Other | Non-blocking error; the user sees it and execution continues |

Hooks can also print structured JSON to stdout for finer control, such as allowing, denying or asking for permission in `PreToolUse`.

Example `PreToolUse` script that blocks `rm -rf`:

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command // empty')
if echo "$cmd" | grep -q 'rm -rf'; then
  echo "Blocked: rm -rf is not allowed" >&2
  exit 2
fi
exit 0
```

## 5. Hooks vs Other Features

| Feature | Nature | Best for |
|---------|--------|----------|
| Hook | Deterministic, always runs | Enforcement and automation |
| CLAUDE.md | Guidance Claude may follow | Conventions and context |
| Permissions | Allow/deny rules per tool | Access control |

## 6. Security Notes

- Hooks run with your user permissions, so review hook commands from any shared or untrusted repo.
- Quote shell variables and validate the JSON input to avoid injection.
- Keep hooks fast, since they run in the agent loop (they also have a timeout).

## Key Takeaways

- Hooks give deterministic, harness-enforced behavior; CLAUDE.md only guides.
- Key events: `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Stop`, `SessionStart`.
- Configure under `hooks` in settings.json with a `matcher` and a `command`.
- Input arrives as JSON on stdin; exit code `2` blocks and sends stderr to Claude.
- Treat hook commands as code that runs with your permissions.

## Practice Questions

**1. Why use a hook instead of a CLAUDE.md instruction to run a formatter after every edit?**
A hook is run by the harness every time, deterministically. A CLAUDE.md instruction is guidance the model may forget or skip.

**2. Which event and exit code would you use to stop Claude from running a dangerous shell command?**
A `PreToolUse` hook with a matcher for `Bash` that exits with code `2`. Its stderr message goes back to Claude.

**3. How does a hook receive information about the tool call?**
As a JSON object on stdin, including `tool_name` and `tool_input`.

**4. What does a non-zero exit code other than 2 do?**
It is a non-blocking error: the user sees it and Claude continues.

**5. Where would you put a hook the whole team should share?**
In the project's `.claude/settings.json`, committed to the repo. Personal hooks go in `.claude/settings.local.json` or `~/.claude/settings.json`.
