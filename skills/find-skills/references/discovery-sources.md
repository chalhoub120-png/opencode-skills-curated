# Discovery Sources and Matching Heuristics

This file supports `find-skills`. Read it when the catalog is large, a match is unclear, or you need to explain why one skill was chosen over another.

## Where to look

| Source | Path | What it gives you |
|--------|------|-------------------|
| Skill manifest | `skill-manifest.json` at repository root | Registered names, `Source`, `Hash`, `Risk`, `Status`, `Checked` |
| Project skills | `.opencode/skills/<name>/SKILL.md` | The actual trigger contract and instructions |
| User skills | `<user home>/.opencode/skills/<name>/SKILL.md` | User-level skills, if the host has them |
| Runtime skill list | The `available_skills` list in context | What is loaded right now in this session |

Prefer the manifest for the registry view and `SKILL.md` for the truth about behavior. A skill can exist on disk but be absent from the manifest, or appear in the runtime list but have no local directory.

## How to read a SKILL.md

The YAML frontmatter at the top is the important part:

```yaml
---
name: skill-name
description: What it does and, critically, when to trigger it.
---
```

- `name` is the identifier to report back to the user.
- `description` is the primary matching signal. It often contains explicit "Use when..." phrasing and near-miss exclusions.
- The body tells you prerequisites and output format. Skim it only for candidates that survived the description match.

If a description uses the `>-` folded style, read the whole folded value before judging it.

## Matching heuristics

1. **Match on the description's triggers.** Phrases like "Use when the user says..." are written to be matched. Treat them as the contract.
2. **Weight the domain term more than the verb.** "PDF" narrows the field far more than "process" or "get".
3. **Watch for explicit exclusions.** Many descriptions state what the skill is *not* for. Respect those boundaries; they exist to prevent overlap.
4. **Check the output shape.** If the user wants a file transform but the candidate produces a written brief, it is the wrong skill even if the topic matches.
5. **Penalize vague generalists.** A skill that claims to do everything usually fits nothing well.
6. **Apply the manifest health filter last.** Among equally good candidates, prefer `Status: OK` and lower `Risk`. If the best match is `REVIEW` or `MONITOR`, recommend it but say why it is flagged.

## Boundaries with adjacent skills

These skills are close enough that confusion is common. Keep the boundaries sharp:

| Skill | It is for | It is not for |
|-------|-----------|---------------|
| `find-skills` | Choosing which installed skill fits | Creating, testing, or doing the task |
| `skill-creator` | Writing, editing, evaluating, packaging skills | Searching for an existing skill |
| `deep-research` | Sourced web/topic briefs | Searching the local skill catalog |
| `mem-search` | Recalling prior sessions from memory | Discovering capabilities available now |
| `trailmark-finding-triage` | Triaging findings already produced | Generic "find a skill" requests |

When a request sits on a boundary, name the boundary in one sentence and let the user decide. For example: "If you want to *build* a new skill, that's `skill-creator`; if you want to know which existing one fits, I can search."

## Edge cases

- **No match found.** Say so plainly. Do not manufacture a recommendation from a loose keyword overlap.
- **Several equally good matches.** Present the top two with the trade-off, not a ranked list of five.
- **A skill exists but needs setup.** Mention the dependency, API key, or runtime in the recommendation so the user can decide.
- **A skill is in the manifest but missing on disk.** Treat it as unavailable and mark it as such.
- **The user names a skill explicitly.** Skip discovery and hand off to that skill directly.
- **The catalog is large.** Shortlist on `name` + `description` first, then open only the shortlisted `SKILL.md` files. Do not load every skill body into context.
