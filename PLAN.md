# Plan

One piece per week. Each week ends with: the piece working, its eval cases passing, and a short README.

## Week 1 — Hook
- [ ] Read [recipes/hook.md](recipes/hook.md)
- [ ] Write the rule in one sentence: block `git push` to `prod` unless CI passed for that commit
- [ ] Script in `hooks/block-unverified-prod-push/`
- [ ] Test it directly: `echo '<sample json>' | ./hook.sh; echo $?`
- [ ] Wire it in `.claude/settings.json` (narrow matcher)
- [ ] Try to break the rule on purpose in a real session
- [ ] Eval cases in `evals/hook-prod-push.md` (allowed push, blocked push, unrelated command)

## Week 2 — Skill
- [ ] Read [recipes/skill.md](recipes/skill.md)
- [ ] Rewrite a deploy/promote skill from scratch (main → staging → prod with verification), without looking at the existing one
- [ ] Description written as a trigger ("Use when…")
- [ ] Every step has: command, pass criterion, STOP condition
- [ ] Human gate before prod
- [ ] Mechanical parts moved to scripts
- [ ] Eval: it activates on natural requests and does NOT activate on unrelated ones
- [ ] Compare with the existing version; write down the differences

## Week 3 — Subagent
- [ ] Read [recipes/subagent.md](recipes/subagent.md)
- [ ] Accessibility reviewer: contrast, tap targets, labels
- [ ] Read-only tools only
- [ ] Strict output format (findings with severity, file:line, fix)
- [ ] Explicit "does not do" list
- [ ] Eval with a seeded diff whose problems are known in advance

## Week 4 — MCP server
- [ ] Read [recipes/mcp-server.md](recipes/mcp-server.md)
- [ ] `mcp/zenara-bookings`: read-only, TypeScript SDK, stdio
- [ ] Tools: `list_bookings(date, location?)`, `booking_stats(from, to)`
- [ ] No emails, phones or medical notes in outputs
- [ ] Credentials via env vars; a read-only database role
- [ ] Test every tool with MCP Inspector before using it from Claude
- [ ] Unit tests for handlers
- [ ] Eval: does the model pick the right tool and pass correct arguments?

## Week 5 — Evaluation and write-up
- [ ] Read [recipes/evaluation.md](recipes/evaluation.md)
- [ ] Re-run every eval; record pass/fail, time, tokens
- [ ] Polish READMEs
- [ ] Publish the repo
- [ ] LinkedIn post: "How I organize AI agents on a real project"
