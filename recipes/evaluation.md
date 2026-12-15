# Recipe: Evaluation

**Use it for:** knowing that a piece works, and noticing when a change breaks it.

## For every piece
1. **Fixed cases:** 5 to 10 requests or inputs, each with its expected behavior.
2. **Negative cases:** when the piece must not trigger or must refuse.
3. **Run after every change** and record:

| Case | Expected | Result | Time | Tokens | Notes |
|---|---|---|---|---|---|

4. Keep results in `evals/` so progress is visible over time.

## What to measure
- **Hook:** blocks exactly what it should, allows everything else, and adds latency.
- **Skill:** activation precision (true and false triggers), and how many steps finish without human rescue.
- **Subagent:** findings vs. the known issues seeded in the case (missed or invented).
- **MCP server:** right tool chosen, arguments correct, no forbidden data returned.

## Pitfalls
- Only testing the happy path.
- Changing the cases to make a new version pass.
