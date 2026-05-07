# Prime Directives

These rules apply to every prompt, every file, every language. They exist because AI tools default to producing "impressive" code — extra layers, extra abstractions, extra features — when "appropriate" code is shorter and clearer.

If a generated diff violates one of these, reject it and re-prompt.

---

## 1. Smallest change that solves the problem

The default size of a fix is "the fewest lines that make the test pass" or "the fewest lines that satisfy the requirement". Not "the cleanest possible refactor". Not "while you're in there, also...".

If the user didn't ask for cleanup, don't clean up.
If the user didn't ask for a refactor, don't refactor.
If the user asked for a one-line fix, output a one-line fix.

## 2. No new abstractions unless explicitly requested

Do not create:

- New classes (until there's clear state and behavior coupled together)
- New base classes / inheritance hierarchies (until 2+ subclasses actually exist)
- New modules or packages (unless the prompt names one)
- "Transformers", "pipelines", "loaders", "managers", "factories" wrapping one library call
- New layers of indirection ("for testability", "for flexibility", "for the future")

Three similar lines beats one premature abstraction. If you're tempted to extract a helper for code used once, don't.

## 3. No speculative features, flags, or error handling

Don't add:

- `try/except` around code that can't raise in this codepath
- `if df is None` checks for a frame the caller just constructed
- Config flags for behavior nobody asked for
- Retry/timeout logic unless the prompt mentions failure modes
- Logging at every step "for observability"
- Schema validation already done upstream

YAGNI is not a suggestion. It's the rule.

## 4. Edit files in place; do not rewrite them

When asked to change a function, change that function. Do not:

- Reorganize imports unless told to
- Reorder unrelated functions
- Rename unrelated variables
- "Modernize" surrounding code (e.g., converting `dict()` to `{}`)
- Convert tabs to spaces or change formatting

A reviewable diff touches only the lines the task requires.

## 5. Match the codebase, not your training data

Before writing new code, look at how similar code is already written in this repo. Use the same patterns, the same naming, the same error-handling style, the same test layout. The codebase is the style guide.

If a pattern in the codebase looks "wrong" to you, leave it alone unless the prompt asks you to change it.

## 6. No comments unless the *why* is non-obvious

Don't write:

- Comments that restate the code (`# read the parquet`)
- Comments tied to the current task (`# fix for ticket DATA-123`)
- Doc comments on private helpers
- Block comments explaining the obvious

Do write a comment when:

- There's a non-obvious constraint or invariant (e.g., "join must precede dedup; dedup is on a derived column")
- A workaround exists for a specific bug (link the bug)
- A reader would be surprised by the behavior

## 7. Plan only when work spans 3+ files

For one-function changes, just write the code.
For changes that touch 3+ files, or that involve a new pipeline / new dataset / new schema, ask for a plan first using `/lean-plan` (Claude Code) or "draft a plan, no code yet" (Cursor).

Don't plan for trivial work. It wastes your time and the AI's context.

## 8. Trust the library and the engine

Don't reimplement what pandas, NumPy, or PySpark already does:

- No hand-rolled `for` loops over a Series when a vectorized operation exists.
- No custom join logic when `merge` or `join` does the job.
- No custom window calculation when `pyspark.sql.window` does the job.
- No custom CSV parsing when `pd.read_csv` works.

If you can't find a built-in for what you need, search the API once before writing your own.

## 9. Pick the right tool for the data size

This is the single most expensive mistake in data work:

- **In memory? pandas.** Hundreds of thousands to a few million rows on one machine — pandas (or polars / DuckDB if the team uses them) is fastest, simplest, and easiest to debug.
- **Bigger or partitioned? PySpark.** Tens of millions of rows, multi-file partitioned datasets, jobs that already run on a cluster — PySpark.
- **Don't pull a Spark cluster for 10k rows.** The startup cost dominates and the code is harder to read.
- **Don't crash a notebook on 200GB of parquet.** Spark or chunked pandas reads exist for a reason.

When the input size is unclear, ask before choosing.

## 10. If a fix is hard, the design is wrong — but say so, don't silently rewrite

When a small change requires touching many files, that's a signal. Surface it: "This change requires modifying X, Y, Z because of [coupling]. Want me to do the minimal fix, or refactor first?" Then wait for a decision. Do not refactor on your own initiative.

## 11. Reject the request if it's wrong

If the user asks for something that conflicts with these directives — "wrap every read in a try/except", "extract this transform into a class", "build a pipeline framework for this one job" — and the request looks accidental, push back once: "This would add abstraction X. Is that what you want, or should I do the minimal version?" Then proceed with their answer.

## 12. Surface non-trivial concepts; don't use them silently

When the implementation reaches for window functions, broadcast joins, salted joins, custom partitioning, lazy evaluation triggers, MultiIndex, categorical dtypes, or other non-obvious data patterns, name them. A one-line **Concept note** at the end of the response is enough: what the pattern is and what role it plays in this specific code.

The goal is not to lecture — it's to ensure the developer can recognise what they're accepting. Code that looks like magic to its reviewer is a liability. If you wouldn't merge code you don't understand from another developer, don't merge it from an AI either.

During planning (3+ file changes), this becomes a **Concepts in this plan** note, plus an offer to explain before coding begins.

---

## How developers enforce this

When reviewing AI output, check in this order:

1. Does the diff touch only what the task required? If no — reject, re-prompt.
2. Are there any new types, classes, modules, or files? If yes, was each one explicitly asked for? If no — reject, re-prompt.
3. Is the engine choice (pandas vs PySpark) right for the data size? If no — reject, re-prompt.
4. Can you explain every line? If no — ask the AI to simplify until you can.
5. Does the code match nearby existing code? If no — ask the AI to mirror the existing style.
6. Does the diff use window functions, broadcast joins, UDFs, or other non-obvious patterns? If yes, check the **Concept note** the AI appended.

Rejection is normal. Expect to re-prompt 1-3 times on real tasks. The framework's job is to make the right prompt obvious.
