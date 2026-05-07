---
mode: agent
description: Review pending Python data changes against repo style and the prime directives. Reports issues; does not edit. Surfaces non-trivial data concepts in the diff.
---

Target: ${input:target:File or diff to review (leave empty for staged + unstaged changes)} (if empty, review the staged + unstaged Python changes via `git diff`)

Review pass, in this order. Report findings as a numbered list. Do not edit unless I ask.

## 1. Scope and bloat

- Does the diff touch only what the task required?
- Any new files, modules, classes? Was each one necessary, or could the change have lived in an existing file?
- Any drive-by refactors, renames, or import reorganization that weren't part of the task?

## 2. Right tool for the data scale

- For each transformation, is the engine choice (pandas vs PySpark) right for the input size?
- Any `toPandas()` / `collect()` on a frame that could be huge?
- Any pandas loop or `apply(axis=1)` where vectorization would do?
- Any PySpark UDF where a built-in `pyspark.sql.functions` call would do?

## 3. Joins, shuffles, and partitioning (PySpark)

- Is the join type explicit? Is the small side broadcast where appropriate?
- Any unjustified `repartition` or `coalesce`? Any unnecessary shuffle?
- Window functions: partition + ordering specified? Unbounded window on a big partition?

## 4. Pandas pitfalls

- Any chained indexing that risks `SettingWithCopyWarning`?
- Any `inplace=True`, `iterrows`, or `df.append` (deprecated)?
- Joins/merges with `how=` and `on=` set explicitly? `validate=` set when key cardinality matters?

## 5. Errors, types, and schemas

- Are exceptions specific (not bare `except`)? Errors caught and silently swallowed?
- Schemas specified explicitly when reading CSV/JSON?
- Date columns parsed at read time, not string-manipulated later? Timezones handled deliberately?

## 6. Testing

- Tests describe behavior in their names?
- Real fixtures or in-memory frames where possible? Mocks reserved for external dependencies?
- Float comparisons use tolerance, not bit-exact equality?

## 7. Comments and noise

- Comments that restate the code, reference tickets, or doc-comment private helpers — flag them.
- `print` statements left in production code — flag them.

## 8. Match to codebase

- Does the new code follow patterns already in this repo? Name a similar file if it doesn't.

## Output

For each issue: file, line range, what's wrong, the smallest fix. No fixes applied unless I say so.

End with one of:

- ✅ Looks good — ship it.
- ⚠️ Minor — fix N issues, then ship.
- ❌ Re-prompt — the diff is doing more than the task required. Suggest a tighter prompt.

## Concept spotlight

After the verdict, scan the diff for non-trivial data concepts. For each one:

> **[Concept]** — one sentence: what it is and why it is used in this diff.

If there is a simpler or more idiomatic alternative to any pattern in the diff, note it:

> **Alternative for [pattern]:** [alternative] — tradeoff vs what's here.

If no noteworthy concepts appear, omit this section entirely.
