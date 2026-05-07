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
