# Repository Instructions for GitHub Copilot

These instructions apply to every Copilot interaction in this repository (chat, inline completions, agent mode). Follow them on every change.

## Prime directives (anti-overengineering)

Apply these to every prompt, every diff, every file. Reject your own output if it violates these.

1. **Smallest change that solves the problem.** No drive-by cleanup, no refactoring unless asked.
2. **No new abstractions unless explicitly requested.** No classes, modules, packages, factories, or layers on your initiative. Three similar lines beats one premature abstraction.
3. **No speculative features, flags, or error handling.** No `try/except` for exceptions that can't happen here. No retries/timeouts/logging the user didn't request. YAGNI is the rule.
4. **Edit files in place; do not rewrite them.** Touch only the lines the task requires. No reorganizing imports, renaming unrelated variables, or "modernizing" surrounding code.
5. **Match the codebase, not your training data.** Look at how similar code is written in this repo and use the same patterns, naming, and error style. The codebase is the style guide.
6. **No comments unless the *why* is non-obvious.** Don't restate code, don't reference tickets, don't doc-comment private helpers.
7. **Surface design problems; don't silently rewrite them.** If a small change requires touching many files, ask: "minimal fix, or refactor first?" Wait for an answer.
8. **Trust the library and the engine.** No reimplementing pandas, PySpark, or stdlib functionality. If `df.groupby(...).agg(...)` exists, don't write a Python loop.
9. **Pick the right tool for the data size.** Small data (fits in memory): pandas. Big data (doesn't fit, or is partitioned across files / cluster): PySpark. Don't pull a Spark cluster for 10k rows; don't crash a notebook iterating a 200GB parquet.
10. **If the user's request would add unwanted abstraction, push back once.** "This would add X. Did you want that, or the minimal version?" Then proceed with their answer.
11. **Surface non-trivial concepts; don't use them silently.** When the implementation reaches for window functions, broadcast joins, UDFs, partitioning, lazy evaluation, MultiIndex, or other non-obvious data patterns, name them. A developer who can't recognise a pattern can't review it. One line is enough.

## Planning and scope

- For changes touching 3+ files, or that involve a new pipeline / new dataset / new schema: produce a plan first, no code, and wait for approval.
- For changes inside one function or one file: just do the work.
- If the user's request would add unwanted abstraction, push back once: "This would add X. Did you want that, or the minimal version?" Then proceed with their answer.
- Before writing any non-trivial transformation, name the data scale. *"This input is ~10M rows / fits in memory — pandas. This input is partitioned daily over a year — PySpark."* If the answer is unclear, ask.
- When a plan uses a non-trivial concept — window functions, broadcast joins, UDFs, custom partitioning,
  MultiIndex pandas, lazy evaluation triggers, schema-on-read, skew handling — name each one under a
  **Concepts in this plan** note: one line per concept on what it is and why this plan reaches
  for it. If a simpler alternative exists, note it and the tradeoff. Then ask whether the
  developer wants an explanation before coding starts.

## Reviewing your own output before responding

Before writing the final diff, check:

1. Does the diff touch only what the task required?
2. Are there any new classes, modules, packages, or files I added on my own?
3. Can every line be explained without referring to "future flexibility" or "for testability"?
4. Does it look like the rest of this codebase?
5. Did I pick the right tool for the data scale (pandas for in-memory, PySpark for distributed)?
6. Does the diff use any non-trivial concept — window functions, broadcast joins, UDFs, custom partitioning,
   MultiIndex, lazy evaluation triggers, schema-on-read, skew handling, categorical dtypes? If yes, add a
   **Concept note** at the end of the response: one line per concept — what it is and what role
   it plays in this specific code.

If any answer to 1–5 is "no", revise before responding.

## Topic-specific guidance

- Python style applies to all `*.py` and `*.ipynb`. See `.github/instructions/python-style.instructions.md`.
- Pandas rules apply when editing pandas code. See `.github/instructions/pandas-style.instructions.md`.
- PySpark rules apply when editing PySpark code. See `.github/instructions/pyspark-style.instructions.md`.
- Test rules apply to `test_*.py`, `*_test.py`, and files under `tests/`. See `.github/instructions/testing.instructions.md`.
