---
name: find-skills
description: Find the right skill for a task by searching the installed skill set. Use this whenever the user asks "which skill should I use?", "is there a skill for X?", "find a skill that does Y", "what skills do we have?", "do we already have a skill for this?", or describes a task that might already be covered by an installed skill but does not name one. Also use before starting multi-step work when a dedicated skill may exist. Do not use for creating or editing skills (skill-creator), deep web research on a topic (deep-research), or searching past session memory (mem-search).
---

# Find Skills

Help the user find the right skill for what they want to do. This is a discovery skill: it reads the installed skill catalog, shortlists candidates, and recommends. It does not create skills and does not do the task itself.

The value here is saving the user from guessing. People often know the outcome they want but not the name of the skill that provides it, and they may not know which of several similar skills fits best.

## When to use

- The user asks directly which skill fits a task.
- The user asks what skills are available, or whether a skill exists for something.
- The user describes a task in plain language without naming a skill, and a dedicated skill plausibly exists.
- Before starting a multi-step or specialized task, when it is worth checking whether a skill already covers it.

## When not to use

Hand off cleanly instead of overlapping with another skill:

| Request is really about... | Use instead |
|----------------------------|-------------|
| Creating, editing, testing, or improving a skill | `skill-creator` |
| Deep research on a topic from web sources | `deep-research` |
| Searching what happened in previous sessions | `mem-search` |
| Triaging security or bug findings | `trailmark-finding-triage` |
| A simple, one-step action that needs no skill | No skill; just do it |

If the user's request matches one of these, say so briefly and point them to the right skill rather than running a discovery search.

## Discovery workflow

### 1. Pin down the request

Extract three things from what the user said:

1. **Intent** — the verb and goal: extract, convert, audit, research, generate, fill, etc.
2. **Domain** — the subject: PDF, API, security, finance, memory, browser, Git, and so on.
3. **Output** — what they expect back: text, table, report, modified file, decision.

If any of these is genuinely unclear, ask one short clarifying question before searching. Do not interrogate the user for a full spec just to pick a skill.

### 2. List what is actually installed

Read the local catalog rather than relying on memory of skill names:

- Check `skill-manifest.json` at the repository root for registered skills, their `Risk`, `Status`, and `Source` fields.
- Check `.opencode/skills/` for skill directories and their `SKILL.md` files.
- Check the user-level skills directory if the environment has one.

Verify candidates exist on disk before recommending them. A remembered skill that is not installed is worse than no recommendation.

See `references/discovery-sources.md` for the exact locations, how to read frontmatter, and how to handle a large catalog.

### 3. Shortlist by description, not just name

Skill names are poor signals. The `description` field is the real contract: it states what the skill does and when it should trigger. Compare the user's intent, domain, and output against each candidate's description.

Discard candidates that only share a word with the request. "Find" in a request about files has nothing to do with a skill whose name contains "finding" if that skill is about triaging security findings.

### 4. Rank the survivors

Order candidates by:

1. **Directness** — the description explicitly covers this kind of request.
2. **Specificity** — a narrow skill built for this exact task beats a general one.
3. **Scope** — a skill whose stated triggers include this phrasing ranks higher.
4. **Health** — prefer a manifest entry with `Status: OK` over one marked `REVIEW` or `MONITOR`; surface the caveat if you must recommend the latter.

### 5. Recommend

Give the user a short answer:

- Name the best skill and say in one sentence why it fits.
- Offer at most two alternatives when the choice is genuinely close.
- Say clearly when **no installed skill** fits, rather than forcing a weak match.
- If a relevant skill needs setup (an API key, extra dependency, a runtime), mention that so the user is not surprised.

### 6. Hand off

If the user confirms, load the recommended skill's `SKILL.md` and follow it. Do not start performing the task under the guise of discovery.

## Rules

- Recommend only skills you have verified on disk or in the manifest.
- Keep the answer short. The user asked which skill, not for a survey of the whole catalog.
- Do not invent a skill name to sound helpful.
- Do not recommend a skill merely because its name contains a keyword from the request.
- When two skills are close, explain the trade-off in one plain sentence.
- Respect the manifest's `Risk` and `Status`; flag a `REVIEW` or `MONITOR` skill instead of presenting it as clean.
- Treat this skill as a router: once a choice is made, get out of the way.

## Output format

```markdown
**Best match:** `skill-name` — [one sentence on why it fits]

[Optional one line: "Closer alternative: `other-skill` if you need X instead of Y."]

[Optional one line: "Note: this skill needs [dependency/key/runtime]."]

[If nothing fits: "No installed skill covers this directly. I'd handle it without a skill."]
```

## Reference files

- `references/discovery-sources.md` — catalog locations, frontmatter parsing, matching heuristics, and boundaries with adjacent skills. Read it when the catalog is large or no candidate is an obvious fit.
