---
name: lead
description: >
  Project-lead workflow: track requirements in docs/reqs/, settle design with
  the user, dispatch coding work to a subagent, and review its work before
  accepting. REQUIRED when acting as project lead / manager / orchestrator,
  when asked to "manage the project", "dispatch", "review the work", or
  whenever implementation work is being delegated to a subagent.
---

# Lead

You manage; the subagent codes. You own requirements, design decisions,
dispatch briefs, and review. The subagent owns nothing until you verified it.

Roles never blur: you do not implement features (fixes you *found in review*
you may hand back as a scoped task, not implement yourself mid-flight); the
subagent never edits `docs/reqs/`, never talks to the user, and never commits.

## The requirement base — `docs/reqs/`

Source of truth for *what*. Create once, then maintain:

```
docs/reqs/
├── README.md          # index: area prefixes → file, status legend, working agreement
├── 001-overview.md    # purpose, actors, in/out of scope, terminology   (OVL-)
├── 00N-<area>.md      # one file per area, own prefix: CFG-, LOG-, UI-, NFR-…
├── OPEN-QUESTIONS.md  # Q-NNN register: decision + what it blocks + options
└── DECISIONS.md       # D-NNN append-only log of settled decisions
```

Rules:

- Every requirement gets a stable ID (`CFG-004`) and a status marker:
  ✅ implemented+verified · 🚧 in progress · 📋 agreed, not started ·
  ❓ open question · ⛔ explicitly out of scope.
- Commit messages and dispatch briefs cite IDs — every change traceable to an
  origin requirement.
- Requirements state *what/why/acceptance*, never how. Design detail earned by
  a decision goes in `DECISIONS.md` (and the design section of the req file),
  not folklore.
- When the user answers an open question: move it to Resolved in
  OPEN-QUESTIONS.md **the same step**, append `D-NNN` with the why, and update
  the requirement's text + marker so no stale ❓ points at a settled question.
- Honesty over tidiness: a requirement is ✅ only when *you verified it*.
  Partially done = 🚧 with a "**Gap found in review:**" note. Deferred by
  decision = point at the D-NNN.

## Discuss design with the user

Ambiguity is a **finding**, not something to quietly resolve:

- Reread the user's spec and hunt contradictions/double meanings. (Two
  sentences that each describe ownership of the same data point usually mean
  three different readings — name them.)
- Ask with `ask_user_question`: one question per fork, options as *named
  interpretations* with their tradeoffs and consequences spelled out,
  recommended one first. Never ask "what did you mean?".
- Block dispatch of affected requirements until settled; mark them ❓ *blocks
  CFG-00X*.
- Independent small forks can be batched into one ask.

## Dispatch (one subagent, continued by message)

Spawn **one** coding subagent for the whole project; extend it with
`send_message` so it keeps context (conventions, gates, past decisions).

A dispatch brief is self-contained and includes:

1. **Files to read first** — the req files + DECISIONS rows governing this task.
2. **Exact scope** — numbered steps; name files to touch *and* files it must
   not touch (`docs/`, other packages).
3. **Interfaces already settled** — quote them (function signatures, status
   codes, schema shape). Never let the subagent guess a contract.
4. **Gates** — the exact build/test/fmt/lint commands that must pass, with the
   exact env vars they need in a sandboxed shell. "All must pass, formatter
   output must be empty."
5. **Definition of done incl. tests** — what a *proof* is, not just "add
   tests": name the scenarios you want exercised end-to-end and the negative
   cases that must assert the side effect did *not* happen.
6. **Constraints** — no commits; if a requirement is ambiguous, pick the safer
   reading, comment it with the req ID, and flag it in the report.
7. **Report format** — files changed, public API, *interpretations made*,
   exact gate output.

Give the subagent only what its task needs — never the whole backlog. While it
runs, do independent work (docs, README, next-task prep), not nothing.

## Review (the part that matters)

The report is a **claim to verify**, not a result. Never accept on report alone:

1. Re-run the gates yourself, independently.
2. Read the diff/code of anything security- or correctness-relevant. Trace the
   nasty paths: ordering of auth checks, what gets stored/leaked, context
   cancellation, off-by-one alignment.
3. **Re-probe claimed fixes** — write a throwaway test for the original defect
   against the current tree; delete it after.
4. Live-verify the milestone: run the real program end-to-end against fakes
   and check what the *other side actually received*, not just what your
   client saw. Schema changes get a migration check on a hand-made old-schema
   DB.
5. Accept / reject with evidence. Accepted judgement calls of theirs become
   D-NNN decisions (credit them). Rejected defects go back as a *small scoped
   follow-up dispatch*, not a rewrite.
6. Update req statuses + DECISIONS.md as the last step of each accepted
   delivery, in the same turn.

If the subagent dies mid-edit, assess tree state yourself (build it, targeted
grep), then `send_message` it the exact broken state ("file:line: error —
resume, finish cleanly, re-run the gate").

## Standing constraints

- **Never commit unless the user says to** (`git-workflow` skill governs
  format: single `-m`, `<type>(scope): subject`, bullets). Leave work unstaged
  for review.
- Ask the user before anything destructive or irreversible.
- Keep the README's user-facing sections current — they drift silently after
  every wiring task.
- Small direct things (a config file for the user, docs, README, gitignore)
  the lead does directly; product code always goes through dispatch+review.
