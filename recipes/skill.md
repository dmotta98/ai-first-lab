# Recipe: Skill

**Use it for:** repeatable workflows that need judgment (deploy, audit, migrate). Unlike CLAUDE.md, it only costs context when it is used.

## Anatomy
- **Location:** `.claude/skills/<name>/SKILL.md`, plus optional scripts and templates next to it.
- **Frontmatter:**
  - `name`.
  - `description`, the most important line. The model reads it to decide whether to load the skill, so it must say **what it does and when to use it**.
- **Body:** numbered steps. Each step has a command, a pass criterion and a STOP condition.

## Steps
1. Pick something you have done by hand three or more times.
2. Write the description as a trigger: "Use when the user asks to X or Y."
3. For each step, write the command, what counts as passing, and what to do on failure.
4. Add human gates before irreversible actions.
5. Move mechanical work into scripts: the skill orchestrates, scripts execute.
6. Test activation: it triggers on natural phrasing and stays silent on unrelated requests.

## Checklist
- [ ] Description is specific and includes trigger phrases
- [ ] Every step is verifiable
- [ ] STOP conditions are explicit (never "try again until it works")
- [ ] Gates before prod or destructive actions
- [ ] Bounded waits (max polls × interval)

## Pitfalls
- A vague description makes the skill never trigger, or trigger always.
- Long prose instead of steps leads the model to improvise.
