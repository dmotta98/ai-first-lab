# Recipe: Hook

**Use it for:** rules that must hold no matter what. An instruction in CLAUDE.md can be ignored; a hook cannot.

## Anatomy
- **Location:** `.claude/settings.json` → `hooks` → event → matcher → command.
- **Events:**

| Event | When | Typical use |
|---|---|---|
| `PreToolUse` | before a tool runs | prevent (can block) |
| `PostToolUse` | after a tool runs | check, log, format |
| `UserPromptSubmit` | when a prompt is sent | add context, validate input |
| `Stop` | when the agent finishes | reminders, final checks |
| `SessionStart` | session start | load context |

- **Contract:**
  - **stdin:** JSON with the event, the tool name and its input.
  - **Exit 0:** allow.
  - **Exit 2:** block; stderr is shown to the model as the reason.
  - **Finer control:** JSON on stdout.

## Steps
1. State the rule in one sentence: "never X when Y".
2. Pick the event: use `PreToolUse` to prevent; use `PostToolUse` or `Stop` to notify.
3. Make the matcher as narrow as possible.
4. Write the script: read stdin, decide, exit with the right code, and give a clear reason on stderr.
5. Test it without the model: `echo '<json>' | ./hook.sh; echo $?`.
6. Test it in a session and try to break the rule.

## Checklist
- [ ] Fast: no network calls unless unavoidable, with a timeout
- [ ] Fails safe: decide explicitly what happens if the check itself errors
- [ ] Reason message tells the model what to do instead
- [ ] No secrets printed

## Pitfalls
- A matcher that is too broad makes the agent slow and annoying.
- Blocking without an actionable reason causes the model to retry blindly.
