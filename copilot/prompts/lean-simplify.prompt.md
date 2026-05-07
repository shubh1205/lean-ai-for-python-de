---
mode: agent
description: Review the most recent change and remove unnecessary complexity. Surfaces removed patterns with a brief explanation so you understand why simpler wins here. Does not add features.
---

Target: ${input:target:File or area to simplify (leave empty for most recent change)} (if empty, review the most recent change in the conversation)

## Step 1 — Simplify

Look for and remove:

1. **Premature abstractions** — base classes with one subclass, factories with one product, a "transformer" wrapping one pandas call. Inline them.
2. **Hand-rolled loops over rows** — replace with vectorized pandas / Spark SQL functions when an obvious one exists.
3. **Speculative error handling** — `try/except` around code that can't raise here, schema validation already done upstream, nil-checks for values that can't be nil. Remove.
4. **Drive-by additions** — comments, `print` statements, logging, intermediate variables, columns, or struct fields the original task didn't require. Remove.
5. **Redundant indirection** — helper functions used once that obscure the logic. Inline.
6. **Wrong-tool patterns** — `toPandas()` on a big frame followed by re-uploading; pandas `iterrows` where vectorized ops exist; UDFs where built-in SQL functions would do; `collect()` for a count.
7. **Style mismatches** — code that doesn't match the rest of this repo's style. Match the existing patterns.

Constraints:

- Do not add features.
- Do not change observable behavior or output schemas.
- Do not rename anything that other files reference, unless you also update those references.
- If you can't simplify safely, say so and stop. Don't invent simplifications.

Output a diff. Then list, in one line each, what you removed and why.

## Step 2 — Concept spotlight

For each significant pattern you removed, write one line:

> **[Pattern removed]** — why it was unnecessary here and what the simpler version achieves instead.

If a removed pattern is a legitimate tool in the right context, add a second line:

> **When it *would* be right:** [the scenario where this pattern earns its place].

This distinction matters: the goal is to recognise the right tool for the right job, not to avoid
all advanced patterns forever.

If nothing noteworthy was removed, skip this step.
