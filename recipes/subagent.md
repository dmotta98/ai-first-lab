# Recipe: Subagent

**Use it for:** work that would pollute the main conversation (wide exploration, reviews) or that benefits from a separate point of view with fewer permissions.

## Anatomy
- **Location:** `.claude/agents/<name>.md`.
- **Frontmatter:**
  - `name`.
  - `description`: when to delegate to it.
  - `tools`: only what it needs.
  - `model`: optional.
- **Body:** the system prompt. It covers the role, what input it receives, what it must not do, and the exact output format.

## Steps
1. Define the task and its output, e.g. "returns findings with severity, file:line and a minimal fix".
2. Restrict tools to the minimum. A reviewer gets read-only tools.
3. Make the output format strict, because another agent will parse it.
4. Write the "does not do" list: no edits, no commits, no spawning other agents.
5. Test it on a case whose correct answer you already know.

## Checklist
- [ ] Least-privilege tool list
- [ ] Output format with an example
- [ ] Clear scope boundaries
- [ ] Description tells the orchestrator when (and when not) to use it

## Pitfalls
- Giving it every tool "just in case".
- Free-form output that the orchestrator can't rely on.
