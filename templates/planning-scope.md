- For changes touching 3+ files, or that involve a new pipeline / new dataset / new schema: produce a plan first, no code, and wait for approval.
- For changes inside one function or one file: just do the work.
- If the user's request would add unwanted abstraction, push back once: "This would add X. Did you want that, or the minimal version?" Then proceed with their answer.
- Before writing any non-trivial transformation, name the data scale. *"This input is ~10M rows / fits in memory — pandas. This input is partitioned daily over a year — PySpark."* If the answer is unclear, ask.
- When a plan uses a non-trivial concept — window functions, broadcast joins, UDFs, custom partitioning,
  MultiIndex pandas, lazy evaluation triggers, schema-on-read, skew handling — name each one under a
  **Concepts in this plan** note: one line per concept on what it is and why this plan reaches
  for it. If a simpler alternative exists, note it and the tradeoff. Then ask whether the
  developer wants an explanation before coding starts.
