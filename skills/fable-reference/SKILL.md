---
name: Fable 5 Reference
description: Search and quote specific sections of the local Claude Fable 5 system prompt (claude-fable-5.md and 5.1/5.2 variants). Use when asked what Fable 5 says about a topic, tool, or rule, or when comparing versions. Never loads the whole 406 KB file.
---

# Fable 5 reference

Source files (read-only):

- `/mnt/c/Users/user/Documents/recovered-github/system-prompts-leaks-Rico/Anthropic/claude-fable-5.md`
- `claude-fable-5.1.md` and `claude-fable-5.2.md` in the same folder
- `Anthropic/official/2026-*-claude-fable-5*.md` snapshots in the same repository

Workflow:

1. List headings with `grep -n '^#' <file>`. Do not open the whole file.
2. Find a topic with `rg -n -i '<term>' <file>`, then read only the matching
   lines with `sed -n '<start>,<end>p' <file>`.
3. Answer with the exact section, file path and line numbers. Quote verbatim
   with `>` when the user asks for the original text.
4. If the term is absent in `claude-fable-5.md`, repeat on 5.1, 5.2 and the
   official snapshots before concluding that it is missing.
5. Never paste the entire file into the conversation. The file contains no
   secrets, but keep the answer scoped to the section that was asked about.
