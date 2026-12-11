# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving you deterministic control instead of relying on the model to remember an instruction.

## 1. Why It Matters

A prompt or `CLAUDE.md` rule is a request that Claude may or may not follow. A hook is code that the harness always executes. Use hooks to enforce formatting, block dangerous commands, log activity or inject context. Hooks complement [tool use](tool-use.md) and work with MCP tools too (see [MCP](mcp.md)).

## 2. Common Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `SessionStart` | A session begins or resumes | Load project context |
| `UserPromptSubmit` | User sends a prompt, before processing | Validate or add context |
| `PreToolUse` | Before a tool call runs | Block or modify risky calls |
| `PostToolUse` | After a tool call succeeds | Run formatter or linter |
| `Notification` | Claude needs attention | Desktop alert |
| `Stop` | Claude finishes responding | Run tests, force continuation |
| `SubagentStop` | A subagent finishes | Check subagent output |

## 3. Configuration

Hooks live in `settings.json` (user: `~/.claude/settings.json`; project: `.claude/settings.json`; local: `.claude/settings.local.json`). A `matcher` selects which tools the hook applies to.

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

- Matchers are tool names or regex (`Bash`, `Edit|Write`, `mcp__server__tool`); omit or use `*` to match all.
- The hook receives event data as JSON on stdin (tool name, tool input, session info).

## 4. Controlling Behavior with Exit Codes

| Exit code | Effect |
|-----------|--------|
| `0` | Success; stdout may be shown or added as context for some events |
| `2` | Blocking error; stderr is fed back to Claude (for `PreToolUse` the call is blocked) |
| Other | Non-blocking error; shown to the user, execution continues |

Hooks can alternatively print JSON to stdout for finer control, e.g. permission decisions (allow, deny, ask) in `PreToolUse`.

Example: a `PreToolUse` hook on `Bash` that reads the command from stdin and exits `2` with "Do not run rm -rf" on stderr stops the command, and Claude sees the reason.

## 5. Hooks vs Other Features

| Need | Best fit |
|------|----------|
| Guaranteed, deterministic action | Hook |
| Guidance and conventions | `CLAUDE.md` |
| Reusable instructions loaded on demand | Skill |
| Access to external systems | MCP server |

## 6. Security Considerations

- Hooks run with your user permissions; review any hook before enabling it, especially from shared repos.
- Quote shell variables and validate input from stdin; it can contain untrusted content.
- Keep hooks fast; slow hooks delay every matching event.
- Never print secrets in hook output.

## Key Takeaways

- Hooks are deterministic: the harness runs them, not the model.
- `PreToolUse` can block actions; `PostToolUse` reacts after them.
- Exit code `2` is a blocking error whose stderr goes back to Claude.
- Configure in `settings.json` with an event, a `matcher` and a `command`.
- Use `CLAUDE.md` for guidance and hooks for guarantees.

## Practice Questions

**1. Why use a hook instead of a `CLAUDE.md` instruction to run a formatter after every edit?**
A hook is always executed by the harness; a `CLAUDE.md` instruction is only guidance the model might skip.

**2. Which event lets you stop a tool call before it runs?**
`PreToolUse`, by exiting with code `2` (or returning a deny decision in JSON).

**3. What does exit code 2 do in a hook?**
It signals a blocking error; stderr is returned to Claude, and for `PreToolUse` the tool call is blocked.

**4. How do you make a hook apply only to file edits?**
Set the `matcher` to `Edit|Write` (tool names, regex allowed).

**5. How does a hook receive information about the tool call?**
As JSON on stdin, including the tool name and input.
