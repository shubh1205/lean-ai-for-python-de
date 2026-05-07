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
