# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at set points in its lifecycle, giving you deterministic control instead of relying on the model to remember an instruction.

## 1. Why It Matters

A line in a prompt or `CLAUDE.md` is a request; the model may skip it. A hook is executed by the harness, so it always runs. Use hooks for things that must happen every time: formatting, blocking dangerous commands, logging, notifications. Related: [tool use](tool-use.md) and [MCP](mcp.md) tools can also be matched by hooks.

## 2. Common Hook Events

| Event | Fires when | Typical use |
|-------|-----------|-------------|
| `PreToolUse` | Before a tool call runs | Block or approve a call, validate input |
| `PostToolUse` | After a tool call succeeds | Run a formatter or linter, log activity |
| `UserPromptSubmit` | User sends a prompt | Add context, validate the prompt |
| `Notification` | Claude needs attention | Desktop or chat alert |
| `Stop` | Claude finishes responding | Run tests, force further work |
| `SubagentStop` | A subagent finishes | Post-process subagent results |
| `SessionStart` | A session begins or resumes | Load project context |

## 3. Configuration

Hooks live in a `settings.json` file. A `matcher` selects which tools the hook applies to (a tool name, a pattern, or `*`; MCP tools match as `mcp__<server>__<tool>`).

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

| Location | Scope |
|----------|-------|
| `~/.claude/settings.json` | All your projects |
| `.claude/settings.json` | Shared with the team via version control |
| `.claude/settings.local.json` | Just you, not committed |

The `/hooks` command in a session lets you view and edit hooks. Exact field and variable names can change, so check the current docs.

## 4. Input and Control

The hook command receives JSON on stdin describing the event (tool name, tool input, session info). Its result controls Claude:

| Result | Effect |
|--------|--------|
| Exit code `0` | Success; proceed |
| Exit code `2` | Blocking error; stderr is fed back to Claude (for `PreToolUse` the call is blocked) |
| Other non-zero | Non-blocking error; shown to the user, execution continues |
| JSON on stdout | Finer control, such as allow, deny or ask for a permission decision |

Example: a `PreToolUse` hook on `Bash` that exits `2` when the command contains `rm -rf` stops the command and tells Claude why.

## 5. Hooks vs Other Features

| Need | Best fit |
|------|----------|
| Guaranteed, every-time action | Hook |
| Guidance and conventions | `CLAUDE.md` |
| Reusable task instructions | Skill or slash command |
| Access to external systems | MCP server |

## 6. Security Considerations

- Hooks run shell commands with your user's permissions; review any hook before adding it.
- Treat hook input (file paths, commands) as untrusted: quote variables and validate values.
- Project-level hooks come from the repo, so inspect them in unfamiliar repositories.
- Keep hooks fast; slow hooks stall the session.

## Key Takeaways

- Hooks are deterministic, harness-run commands tied to lifecycle events.
- Key events: `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Notification`, `Stop`, `SessionStart`.
- Configure them in `settings.json` with a `matcher` and a command.
- Exit code `2` blocks and feeds stderr back to Claude; `0` succeeds.
- Use hooks for must-happen actions, `CLAUDE.md` for guidance.

## Practice Questions

1. **Why use a hook instead of writing "always run the formatter" in CLAUDE.md?**
   A hook is executed by the harness every time, while a CLAUDE.md instruction is guidance the model may not follow.

2. **Which event lets you block a tool call before it runs?**
   `PreToolUse`, typically by exiting with code `2` or returning a deny decision.

3. **How would you auto-format files after Claude edits them?**
   Add a `PostToolUse` hook with matcher `Edit|Write` that runs a formatter on the changed file.

4. **How do you share a hook with your whole team?**
   Put it in `.claude/settings.json` and commit it; use `.claude/settings.local.json` for personal hooks.

5. **What is the security risk of hooks?**
   They run arbitrary shell commands with your permissions, so untrusted or unreviewed hooks (such as those in a cloned repo) can be harmful.
