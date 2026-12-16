# Claude Code Hooks

Hooks are user-defined commands that Claude Code runs automatically at specific points in its lifecycle, giving deterministic control instead of relying on the model to remember.

## 1. Why It Matters

Instructions in prompts or `CLAUDE.md` are advisory; Claude may skip them. Hooks are executed by the harness, so they always run. Use them to enforce rules (block dangerous commands), automate chores (format after edits) and add context.

## 2. Hook Events

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `SessionStart` | Session begins or resumes | Load context, set env vars |
| `UserPromptSubmit` | User submits a prompt, before processing | Add context, validate prompts |
| `PreToolUse` | Before a tool call runs | Block or allow calls, modify checks |
| `PostToolUse` | After a tool call succeeds | Run formatter, linter or tests |
| `Notification` | Claude Code sends a notification | Desktop or chat alerts |
| `Stop` | Claude finishes responding | Verify work, force continuation |
| `SubagentStop` | A subagent finishes | Validate subagent output |
| `PreCompact` | Before context compaction | Save important state |

## 3. Configuration

Hooks live in `settings.json` (user `~/.claude/settings.json`, project `.claude/settings.json`, or local `.claude/settings.local.json`).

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

- `matcher` filters by tool name (regex, e.g. `Bash`, `Edit|Write`); `*` or empty matches all. Events without tools ignore it.
- `type: "command"` runs a shell command.
- Hook input arrives as JSON on stdin (session id, `tool_name`, `tool_input`, etc.).

## 4. Controlling Behavior

| Exit code / output | Effect |
|--------------------|--------|
| Exit `0` | Success; stdout is shown (or added as context for `UserPromptSubmit`/`SessionStart`) |
| Exit `2` | Blocking error; stderr is fed back to Claude. For `PreToolUse` the tool call is blocked |
| Other non-zero | Non-blocking error; execution continues |
| JSON on stdout (exit 0) | Fine-grained control, e.g. `permissionDecision` (`allow`/`deny`/`ask`) for `PreToolUse`, or `decision: "block"` with a `reason` |

## 5. Example: Block Dangerous Commands

```bash
#!/bin/bash
# PreToolUse hook for Bash
cmd=$(jq -r '.tool_input.command')
if echo "$cmd" | grep -q 'rm -rf'; then
  echo "Blocked: rm -rf is not allowed" >&2
  exit 2
fi
exit 0
```

## 6. Best Practices and Safety

- Hooks run with your user's permissions: review them like any script.
- Quote shell variables and validate input from stdin; it can contain untrusted data.
- Keep hooks fast; they run synchronously and have timeouts.
- Use `$CLAUDE_PROJECT_DIR` for project-relative script paths.
- Share team-wide hooks in `.claude/settings.json`; keep personal ones in local settings.

## Key Takeaways

- Hooks give deterministic, harness-enforced behavior; prompts only give guidance.
- Key events: `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Stop`, `SessionStart`.
- Exit code `2` blocks and sends stderr to Claude; `0` means success.
- `matcher` selects which tools a hook applies to.
- Hooks are configured in `settings.json` and run with your permissions, so treat them as trusted code.

## Practice Questions

**1. Why use a hook instead of a `CLAUDE.md` instruction to run a formatter?**
Hooks are executed by the harness every time; `CLAUDE.md` is advisory and may be ignored.

**2. Which event lets you prevent a tool call from running?**
`PreToolUse`, by exiting with code `2` or returning a `deny` permission decision.

**3. What does exit code `2` do in a hook?**
It signals a blocking error: stderr is returned to Claude, and for `PreToolUse` the tool call is blocked.

**4. How do you run a hook only after file edits?**
Use a `PostToolUse` hook with `"matcher": "Edit|Write"`.

**5. How does a hook receive details about the tool call?**
As JSON on stdin, including fields such as `tool_name` and `tool_input`.
