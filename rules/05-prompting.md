# Prompting Playbook

This file is for the developer, not the AI. It's the shared vocabulary for getting good output from your AI tools on data work.

## The four-part prompt

A good prompt has four parts. Drop any of them and quality drops.

1. **Where** — file path and function/area: `In src/transforms/orders.py, in clean_orders...`
2. **What** — the change, in plain language: `...drop rows where order_id is null and dedupe on (order_id, ts)...`
3. **How small** — explicit scope: `...edit the function in place. No new module, no helper, no new test file — extend the existing one.`
4. **Why** (optional but useful) — context the AI can't infer: `...upstream sometimes emits duplicates from a retry; the latest ts wins.`

Skipping #3 is the #1 cause of overengineered output. For data work, also state #5 below.

## The fifth part for data: scale

Always tell the AI the data scale and engine. The AI cannot guess this from the code:

- "This frame is ~5M rows, fits in memory — pandas."
- "This is a partitioned dataset, ~2TB across the year — PySpark, broadcast the dim table if it's small."
- "Scale unknown — ask before choosing."

This single line saves you from getting a Spark job for a notebook task or an `iterrows` loop for 100M rows.

## Phrases that work

- **"The smallest change that does X."** Pin it to almost every prompt.
- **"Vectorize this — no `apply(axis=1)`, no row loops."** For pandas perf fixes.
- **"Use `pyspark.sql.functions` — no UDFs unless I approve."** For PySpark.
- **"Edit in place. Don't reorganize anything else."** Stops drive-by refactors.
- **"No new files. No new modules. No new classes."** Use when you know the change is local.
- **"Match the style of `path/to/similar/transform.py`."** Anchors the AI to your codebase.
- **"Show me the diff first; don't write the file yet."** Useful for non-trivial changes.
- **"Plan only. No code."** Use before any change touching 3+ files.

## Phrases that backfire

- **"Refactor X for clarity"** — open invitation to rewrite. Be specific about what's unclear.
- **"Make it more pythonic"** — vague; AI introduces abstractions you didn't want.
- **"Add proper error handling"** — produces wrap-everything noise. Say *what* error case you care about.
- **"Make it production-ready"** — produces logging, metrics, retries you didn't ask for.
- **"Optimize this"** — too vague. Say *what* you're optimizing for: runtime, memory, code length.
- **"While you're at it, also..."** — two prompts pretending to be one. Send them separately.

## When NOT to use AI

Faster to do it yourself:

- 1-3 line changes you already know.
- Renaming a column in one file (your IDE does this).
- A `df.rename` you've typed a hundred times.
- Anything where typing the prompt takes longer than typing the code.

The AI is for: new transformations, unfamiliar APIs (PySpark window functions you haven't used), boilerplate that fits a clear pattern, test scaffolding, and "explain what this does" reading tasks.

## Reviewing AI output: the six checks

Before accepting a diff, in order:

1. **Scope check.** Does the diff touch only what I asked?
2. **Engine check.** Is the tool (pandas / PySpark) right for the data scale?
3. **Abstraction check.** Any new classes, modules, files? Did I ask for each one?
4. **Idiom check.** Vectorized where it should be? UDFs only where SQL functions can't reach?
5. **Comprehension check.** Can I explain every line without re-reading?
6. **Pattern check.** Does it look like the rest of the codebase?

Three rejections are normal on a hard task. Four is a sign the prompt is wrong, not the AI.

## Pushing back when the AI overengineers

When you get a bloated diff, the fix is usually a single follow-up:

> "Roll that back. The smallest possible change is [one-line description]. Do that instead, no new types or files."

If it overengineers a second time on the same task, the task is the wrong size for one prompt — break it down.

## When to use `/lean-plan`

Use it when:

- The task touches 3+ files.
- You're not sure which transforms are involved.
- The task introduces a new pipeline / new schema / new dataset.
- You're modifying a contract that has multiple downstream consumers.

Don't use it when:

- The fix is local to one function.
- You already know the answer and just want it typed out.
- The work is bounded enough that re-prompting is cheaper than planning.

A plan is a tool for alignment, not a ritual.

## Understanding the concept notes

Every AI response that uses a non-trivial data pattern appends a **Concept note** — a short section at the end naming each pattern and what role it plays in this code. Concepts to expect: window functions, broadcast joins, salted joins, `pandas_udf`, MultiIndex, categorical dtypes, lazy evaluation triggers.

If a concept note is missing on a diff that uses one of these, ask:

> "What data concepts does this diff use and why? Add a concept note."

Use `/lean-simplify` to remove unnecessary complexity and learn *why* each removed pattern was the wrong tool here.

## Worked examples

See [`examples/prompting-patterns.md`](../examples/prompting-patterns.md) for three before/after prompts on real data tasks.
