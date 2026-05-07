# Install

`lean-ai-for-python-data` is a directory of plain files. The installer is a small shell script that fetches them from a tagged GitHub release; for air-gapped or fully manual installs, the per-tool sections below show the equivalent `cp` commands.

You can install for multiple tools in the same project — they don't conflict.

## Quick install (recommended)

From the root of your project:

```bash
# Single tool
curl -sSL https://raw.githubusercontent.com/shubh1205/lean-ai-for-python-data/main/install.sh | bash -s -- claude-code

# Multiple tools at once
curl -sSL https://raw.githubusercontent.com/shubh1205/lean-ai-for-python-data/main/install.sh | bash -s -- cursor copilot

# Pin to a tag for reproducible installs (recommended for shared scripts/CI)
curl -sSL https://raw.githubusercontent.com/shubh1205/lean-ai-for-python-data/v1/install.sh | bash -s -- --ref=v1 claude-code

# List supported tools
curl -sSL https://raw.githubusercontent.com/shubh1205/lean-ai-for-python-data/main/install.sh | bash -s -- --list
```

Tools accepted: `cursor`, `claude-code`, `agents-md`, `copilot`, `windsurf`, `cline`.

The script:

- downloads a tarball of `lean-ai-for-python-data` at the given ref (defaults to `main`),
- copies only the files for the requested tool(s) into the right paths in your project,
- appends to existing single-file rules (`CLAUDE.md`, `AGENTS.md`, `.windsurfrules`, `.clinerules`, `.github/copilot-instructions.md`) instead of overwriting,
- prints the `.gitignore` lines you need to add when it finishes.

If you'd rather not pipe `curl` to `bash`, fetch the script first and inspect it:

```bash
curl -fsSLO https://raw.githubusercontent.com/shubh1205/lean-ai-for-python-data/main/install.sh
less install.sh
bash install.sh claude-code
```

## Manual install (offline / air-gapped)

If your environment can't reach GitHub at install time, clone the repo somewhere local once and use the per-tool `cp` snippets in the sections below:

```bash
git clone https://github.com/shubh1205/lean-ai-for-python-data.git ~/code/lean-ai-for-python-data
```

Jump to your tool:

- [Cursor](#cursor)
- [Claude Code](#claude-code)
- [OpenAI Codex / OpenCode / Antigravity / Aider (AGENTS.md)](#openai-codex--opencode--antigravity--aider-agentsmd)
- [GitHub Copilot](#github-copilot)
- [Windsurf](#windsurf)
- [Cline](#cline)
- [Other tools](#other-tools)

---

## Add the imported files to `.gitignore`

The files installed by the snippets below are **not your project's code** — they're a local copy of `lean-ai-for-python-data`, and this repo is the source of truth. Treat them like editor configuration: each developer installs them in their own checkout, and they should not be committed to the project repo.

Add the relevant entries to your project's `.gitignore` for the tool(s) you installed:

```gitignore
# lean-ai-for-python-data — installed locally per developer; source of truth lives at
# https://github.com/shubh1205/lean-ai-for-python-data. Do not commit.

# Cursor
.cursor/rules/

# Claude Code
CLAUDE.md
.claude/commands/

# OpenAI Codex / OpenCode / Antigravity / Aider
AGENTS.md

# GitHub Copilot
.github/copilot-instructions.md
.github/instructions/
.github/prompts/

# Windsurf
.windsurfrules

# Cline
.clinerules
```

Only include the lines for tools you actually use. If your project already commits one of these paths for a different reason (e.g. a hand-written `CLAUDE.md` predating this pack), exclude that specific path from the list and use the appended-install path instead so your existing content is preserved.

---

## Cursor

Cursor auto-loads any file in `.cursor/rules/` on every prompt. Each `.mdc` file has YAML frontmatter that scopes it to the right files (the pandas style rule only triggers on `*.py` and `*.ipynb`, etc.).

The rule files use specific names (`prime-directives.mdc`, `python-style.mdc`, `pandas-style.mdc`, `pyspark-style.mdc`, `testing.mdc`, `planning-scope.mdc`, `self-review.mdc`). If you already have files with any of those names, the copy below will overwrite them — check first and merge manually if needed.

```bash
mkdir -p .cursor/rules
cp -R ~/code/lean-ai-for-python-data/cursor/rules/. .cursor/rules/
```

**Verify:** open the project in Cursor, start a chat, and ask:

> "What rules are loaded for this project?"

The reply should mention "prime directives", and — if you have a Python file open — "Python style", "Pandas style", and "PySpark style".

**Cursor versions:** rules use the `.mdc` format with frontmatter (`description`, `globs`, `alwaysApply`). Supported in Cursor 0.45+. Older Cursor versions used a single `.cursorrules` file at repo root — if you're on an older version, concatenate the rule files into `.cursorrules` manually.

---

## Claude Code

Claude Code reads `CLAUDE.md` from the repo root on every session and exposes any file in `.claude/commands/` as a slash command.

If `CLAUDE.md` already exists in your project, the snippet below appends to it rather than replacing it. Your existing content is preserved.

```bash
if [ -f ./CLAUDE.md ]; then
  printf '\n\n---\n\n' >> ./CLAUDE.md
  cat ~/code/lean-ai-for-python-data/claude-code/CLAUDE.md >> ./CLAUDE.md
  echo "Appended to existing CLAUDE.md"
else
  cp ~/code/lean-ai-for-python-data/claude-code/CLAUDE.md ./CLAUDE.md
  echo "Created CLAUDE.md"
fi
mkdir -p .claude/commands
cp ~/code/lean-ai-for-python-data/claude-code/commands/*.md .claude/commands/
```

**Verify:** run `claude` in the project directory and try:

```text
/lean-plan dedupe orders_df on (order_id, customer_id) keeping latest updated_at
```

You should see the assistant produce a plan (file list, data scale, risks, out-of-scope, open questions) and then surface any non-trivial data concepts it uses so you can choose to learn about them before implementation starts.

**Available commands after install:**

- `/lean-plan <task>` — produce a lean plan, surface data concepts used, and offer to explain them before coding.
- `/lean-simplify [target]` — review the most recent change (or a target), remove unnecessary complexity, and explain what was removed and why.
- `/lean-review [target]` — review pending Python changes against the rules; report issues, surface advanced concepts in the diff.

---

## OpenAI Codex / OpenCode / Antigravity / Aider (AGENTS.md)

These tools follow the [`AGENTS.md`](https://agents.md) standard — a single markdown file at the repo root that the agent reads on every session.

If `AGENTS.md` already exists in your project, the snippet below appends to it rather than replacing it.

```bash
if [ -f ./AGENTS.md ]; then
  printf '\n\n---\n\n' >> ./AGENTS.md
  cat ~/code/lean-ai-for-python-data/agents-md/AGENTS.md >> ./AGENTS.md
  echo "Appended to existing AGENTS.md"
else
  cp ~/code/lean-ai-for-python-data/agents-md/AGENTS.md ./AGENTS.md
  echo "Created AGENTS.md"
fi
```

**Verify per tool:**

- **OpenAI Codex CLI** (`codex`): start a session in the repo, ask "what conventions are loaded?". Codex echoes the AGENTS.md content.
- **OpenCode** (`opencode`): start a session and ask the same. Should reference the prime directives.
- **Google Antigravity**: open the project; the agent surfaces AGENTS.md in its context panel.
- **Aider**: AGENTS.md is auto-detected on recent versions. On older versions, run `aider --read AGENTS.md`.

**User-level (cross-project) install for Codex:** copy the same content to `~/.codex/AGENTS.md` to apply your rules to every project. The repo-level `AGENTS.md` overrides anything in the user-level file when both exist.

---

## GitHub Copilot

Copilot reads three things from `.github/`:

1. **`.github/copilot-instructions.md`** — repo-wide instructions, applied to every Copilot interaction.
2. **`.github/instructions/*.instructions.md`** — path-scoped instructions with frontmatter (similar to Cursor's `.mdc`):

   ```text
   ---
   applyTo: "**/*.py,**/*.ipynb"
   ---
   ```

3. **`.github/prompts/*.prompt.md`** — reusable chat prompts, invokable from the Copilot Chat input.

If `.github/copilot-instructions.md` already exists, the snippet appends to it. The per-topic instruction files use specific names (`python-style.instructions.md`, `pandas-style.instructions.md`, `pyspark-style.instructions.md`, `testing.instructions.md`) — if you already have files with those names, the copy will overwrite them; merge manually if needed.

```bash
mkdir -p .github/instructions .github/prompts
if [ -f .github/copilot-instructions.md ]; then
  printf '\n\n---\n\n' >> .github/copilot-instructions.md
  cat ~/code/lean-ai-for-python-data/copilot/copilot-instructions.md >> .github/copilot-instructions.md
  echo "Appended to existing copilot-instructions.md"
else
  cp ~/code/lean-ai-for-python-data/copilot/copilot-instructions.md .github/copilot-instructions.md
  echo "Created copilot-instructions.md"
fi
cp ~/code/lean-ai-for-python-data/copilot/instructions/*.instructions.md .github/instructions/
cp ~/code/lean-ai-for-python-data/copilot/prompts/*.prompt.md .github/prompts/
```

**Verify:**

- In Copilot Chat: ask "show me the loaded instructions" — it should reference the prime directives.
- In Copilot Chat: type `/lean-plan` (or use the prompt picker). The `lean-plan`, `lean-simplify`, and `lean-review` prompts should appear.

**Note:** path-scoped instructions and prompt files require a recent Copilot Chat version (VS Code Copilot Chat 0.20+, or the equivalent on JetBrains). The repo-wide `copilot-instructions.md` works on all versions.

---

## Windsurf

Windsurf (Codeium's IDE) reads `.windsurfrules` from the repo root.

If `.windsurfrules` already exists in your project, the snippet below appends to it rather than replacing it.

```bash
if [ -f ./.windsurfrules ]; then
  printf '\n\n---\n\n' >> ./.windsurfrules
  cat ~/code/lean-ai-for-python-data/windsurf/.windsurfrules >> ./.windsurfrules
  echo "Appended to existing .windsurfrules"
else
  cp ~/code/lean-ai-for-python-data/windsurf/.windsurfrules ./.windsurfrules
  echo "Created .windsurfrules"
fi
```

**Verify:** open the project in Windsurf, ask Cascade "what rules are loaded for this project?". Should reference the prime directives.

---

## Cline

Cline reads `.clinerules` from the repo root.

If `.clinerules` already exists in your project, the snippet below appends to it rather than replacing it.

```bash
if [ -f ./.clinerules ]; then
  printf '\n\n---\n\n' >> ./.clinerules
  cat ~/code/lean-ai-for-python-data/cline/.clinerules >> ./.clinerules
  echo "Appended to existing .clinerules"
else
  cp ~/code/lean-ai-for-python-data/cline/.clinerules ./.clinerules
  echo "Created .clinerules"
fi
```

**Verify:** open the project, start a Cline task. Ask "what rules are active?". Should reference the prime directives.

Cline also supports a `.clinerules/` *directory* with multiple files. If you prefer that layout, create the directory and split `.clinerules` into multiple files (e.g. `01-prime-directives.md`, `02-pandas-style.md`).

---

## Other tools

If your AI tool isn't listed:

1. Check whether it supports `AGENTS.md` — many newer tools do. If yes, use the [AGENTS.md install](#openai-codex--opencode--antigravity--aider-agentsmd).
2. If it reads from a custom file or directory, copy the files from `templates/` and rename them to whatever the tool expects. The templates are plain markdown with no tool-specific formatting.
3. Open an issue or PR with the format your tool uses, and we'll add an adapter directory.

---

## Updates

The rules will evolve. To pull updates, re-run the installer (or your manual `cp` snippet) for the same tool:

```bash
curl -sSL https://raw.githubusercontent.com/shubh1205/lean-ai-for-python-data/main/install.sh | bash -s -- claude-code
```

Pin a specific version with `--ref=v1` (or `LEAN_AI_REF=v1`) so a CI/setup script reproduces the same files every time.

For single-file tools where you appended content (`CLAUDE.md`, `AGENTS.md`, `.windsurfrules`, `.clinerules`, `.github/copilot-instructions.md`), re-running will append again. To avoid duplicates, remove the previous lean-ai-for-python-data block first — the section starts at the `---` separator the installer wrote — then re-run. For directory-based tools (Cursor, Claude Code commands, Copilot prompts/instructions), re-running cleanly overwrites the files.

If you've added project-specific rules, keep them in *separate* files (e.g., `06-our-conventions.mdc`) so updates don't overwrite them.

---

## Customizing for your project

The rules are intentionally generic Python data work. To add project-specific rules, don't edit the installed files — your changes may be overwritten on the next update. Instead, add new files alongside them.

For example, in Cursor:

```text
.cursor/rules/
  prime-directives.mdc        # from this pack
  python-style.mdc            # from this pack
  pandas-style.mdc            # from this pack
  pyspark-style.mdc           # from this pack
  testing.mdc                 # from this pack
  06-our-conventions.mdc      # yours — internal data lake paths, source schemas
  07-our-architecture.mdc     # yours — pipeline layout, where new transforms go
```

For tools that use a single rules file (Windsurf, Cline, AGENTS.md), append a "## Project-specific conventions" section at the end of the file. Keep additions short; if a section grows past ~80 lines, it's probably trying to do too much.

---

## Per-developer overrides

If a developer wants their own additions on top of the project rules:

- **Cursor:** put them in `.cursor/rules/personal-*.mdc` and add the pattern to `.gitignore`.
- **Claude Code:** put them in `~/.claude/CLAUDE.md` (user-level memory, applies across all projects).
- **Codex:** put them in `~/.codex/AGENTS.md` (user-level, applies to every project).
- **Copilot:** GitHub account settings allow personal custom instructions in addition to repo ones.
- **Other tools:** consult your tool's docs for user-level rules; most support some form of them.

This keeps personal preferences out of the project repo while still letting them apply.

---

## Uninstall

For tools where the install **created** the file, delete it entirely. For tools where the install **appended** to an existing file, remove the lean-ai-for-python-data block (everything from the `---` separator to the end of the file, or between separators if you have content below it).

```bash
# Cursor — always a fresh copy, safe to delete
rm -rf .cursor/rules

# Claude Code — delete commands; edit or delete CLAUDE.md depending on whether you appended
rm -rf .claude/commands
# If CLAUDE.md was created by this pack: rm CLAUDE.md
# If CLAUDE.md already existed: remove the appended section manually

# AGENTS.md tools
# If AGENTS.md was created by this pack: rm AGENTS.md
# If AGENTS.md already existed: remove the appended section manually

# Copilot — delete instruction and prompt files; edit or delete copilot-instructions.md
rm -f .github/instructions/python-style.instructions.md \
      .github/instructions/pandas-style.instructions.md \
      .github/instructions/pyspark-style.instructions.md \
      .github/instructions/testing.instructions.md \
      .github/prompts/lean-plan.prompt.md \
      .github/prompts/lean-simplify.prompt.md \
      .github/prompts/lean-review.prompt.md
# If copilot-instructions.md was created by this pack: rm .github/copilot-instructions.md
# If copilot-instructions.md already existed: remove the appended section manually

# Windsurf
# If .windsurfrules was created by this pack: rm .windsurfrules
# If .windsurfrules already existed: remove the appended section manually

# Cline
# If .clinerules was created by this pack: rm .clinerules
# If .clinerules already existed: remove the appended section manually
```
