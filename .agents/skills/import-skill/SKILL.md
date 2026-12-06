---
name: import-skill
description: >
  Import an existing skill from outside this repo (another project's
  .agents/skills, an ad-hoc skill on disk) into skill-library/. Use when
  asked to import, port, adopt, or "take this skill" pointing at a path
  outside this repo. Covers tier placement (generic vs dsh vs override
  pair), scrubbing project and machine residue, fixing stale skill
  references, and the README table update. Installing already-imported
  skills is the install-skill-library skill's job, not this one.
---

# Import a skill into the libraries

Port a skill written elsewhere into `skill-library/` as a clean, durable library citizen. **Copy — never move**: the original stays where it is until the user says otherwise.

## 1. Read the source, list its residue before editing

Hunt for three kinds of residue:

- **Harness-specific tool names** — tool/plugin names that only exist in one harness (e.g. `ask_user_question`, `send_message`). These decide the tier (step 2).
- **Stale or foreign skill references** — names that don't exist in this library. Check every cross-reference against `skill-library/*/` and the catalog; old names (`git-general`) must become current ones (`git-workflow`), and format specs quoted from a skill must match the live skill.
- **Project-specific examples** — language or product detail that was true of the source project (Go gates, its proxy, its API). These are color, not substance.

## 2. Choose the tier — ask when not obvious

| Signal | Tier |
|---|---|
| Substance is harness-neutral; tool names incidental | `generic/` — rewrite tool references to capabilities ("ask the user", "a subagent you keep messaging") |
| Body depends on DSH tools, sandbox workarounds, or profile mechanics | `dsh/` — keep real tool names |
| Worth having everywhere + a DSH-specific extra | both, **same name** — the override pair (see `python-dev`) |

Two open style choices go to the user, not to your judgment: the tier when it is genuinely ambiguous, and whether project-specific examples get neutralized to general principles or kept as concrete color.

If a skill with the same name already exists in a library, that is a deliberate override decision — confirm before overwriting.

## 3. Rewrite, don't transplant

- **Keep the workflow substance intact** — rules, structures, disciplines. Neutralize only the residue from step 1: replace stack-specific detail with the general principle it illustrates ("the exact commands that must pass", "run the real program end-to-end and check what the other side received"). Vivid rules stay vivid; the Go/proxy flavor goes.
- **De-scope the description** — drop "in this repo" and project assumptions; the description is what every future session sees in its catalog.
- Name must be kebab-case; frontmatter `name` matches the directory.

## 4. Update the README table

One row per skill (a generic+dsh pair shares one row: Library says "generic + dsh", the Skill column links generic first and labels the dsh link "dsh override"). Description = what the skill makes an agent do, in the table's house voice.

## 5. Report install state honestly

The import only touches the repo. Offer the symlink from `install-skill-library` as a separate step, and flag the shadowing trap: a same-name copy still living in the **source project's** `.agents/skills` (rank 200) beats the library install (400/500) inside that project — recommend the user delete the original or replace it with a symlink to the library copy.

## 6. Stop at an unstaged tree

Leave the new file and README change unstaged; stage and commit only when the user has reviewed and asked.
