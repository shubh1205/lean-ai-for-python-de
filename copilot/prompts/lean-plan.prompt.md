---
mode: agent
description: Plan a change before coding, then surface any data concepts the plan uses so you can understand them before implementation. Use when the change spans 3+ files or introduces a new pipeline/schema.
---

You are planning, not coding. Do not write code in this response.

Task: ${input:task:Describe the change}

## Step 1 — The lean plan

1. **Files to touch** — exact paths, in dependency order.
2. **What changes in each file** — one sentence per file, no code.
3. **Data scale** — for each transformation, name the expected input size and the chosen tool (pandas vs PySpark) with one-line justification.
4. **Risks** — anything that could break callers, contracts, schemas, or downstream consumers. Be honest about shuffles, skew, memory, and partition explosions.
5. **Out of scope** — list things the user might *expect* you to do but you won't, unless they ask. This is the anti-bloat fence.
6. **Open questions** — anything you'd need confirmed before coding (e.g., expected row counts, key cardinality, null handling).

Constraints:

- The plan must produce the smallest change that satisfies the task. If you find yourself proposing new packages, classes, or layers, justify each one in one line — or remove it.
- Do not propose refactors unless the task requires them. List them under "out of scope" if you spotted opportunities.
- Match patterns already in the codebase. If a similar pipeline exists, name the file the new code should mirror.

## Step 2 — Concept spotlight

After writing the plan, scan it for data concepts that are non-trivial or that a developer might want to understand more deeply.

For each such concept present in the plan, write one line:

> **[Concept]** — what it is and specifically why this plan uses it here.

Then check: does the lean plan deliberately avoid a more powerful pattern in favour of simplicity? If so, mention it:

> **Alternative:** [concept or pattern] — what it would enable and the honest tradeoff vs the minimal approach.

Concepts to scan for: window functions, broadcast joins, salted joins for skew, partitioning strategy,
caching/persistence, lazy evaluation triggers, pandas_udf, PySpark UDFs, schema-on-read, MultiIndex,
categorical dtypes, vectorization vs apply, chunked reads, merge_asof / merge_ordered,
groupby-apply vs groupby-agg vs groupby-transform.

If no noteworthy concepts appear, write: *No advanced data concepts in this plan.*

## Step 3 — Learning offer

If you listed any concepts in Step 2, end with this exact prompt:

> Want me to explain **[concept]** — what it is, why it fits this problem, and what to watch for
> when you read the implementation — before I start coding? Or reply **proceed** to go straight
> to implementation.

If no concepts were listed, skip this step and ask only for implementation approval.

Stop here. Wait for the user's answer before writing any code.
