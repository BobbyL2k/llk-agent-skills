---
name: git-workflow
description: >
  Development workflow with Git. REQUIRED before making changes with Git (commit, stage, stash).
---

# Git

## Workflow

- DO NOT make changes to the git index (staging files, stashing, committing) without an explicit request from the user. The user marks files as **reviewed** by staging them into the index.
- Leave code changes **unstaged** for review.
- Never work around this rule with commands that stage or commit more than was asked for. In particular: no `git add -A` / `git add .`, no `git commit -a` / `--all`, no `git commit --amend`, and no `--no-verify`. Stage only the files the user names.
- Typical workflow
  - Co-development
    1. User requests code changes
    2. Agent makes code changes
    3. User may review and stage files to the index
      - NOTE: The user may review as the agent works — don't be alarmed if you find files staged.
    4. Loop back to step 1 as needed
    5. Reviewed (staged) files are ready to be committed
      - User requests a **commit message**
        1. Agent writes a commit message for the user (don't commit)
        2. User performs the commit themselves
      - User requests the agent to **commit**
        1. Agent commits the already **staged** changes and reports the commit message back to the user
      - Git index is empty (nothing reviewed)
        - Only commit when the user asks, and tag the message `[AI]` (see the commit format below)

## Commit message format (General)

Use this format when the repo documents no commit convention of its own. If a section below declares its own format, that one wins.

- Pass the whole message as a **single `-m`** (heredoc or quoted string). Separate `-m` flags join with blank lines and break the body into fragments.
- Prefix the `<type>` with `[AI]` when the contents of the commit were **not reviewed** by the user. Reviewed commits get no tag.

```
<optional-ai-tag> <type>: <imperative subject, ≤72 chars>

<bullet points covering the changes>

<Optional footer>
```

| Type | Use for |
|---|---|
| `feat` | New functionality |
| `fix` | Bug fix |
| `refactor` | Code change that neither adds a feature nor fixes a bug |
| `perf` | Performance improvement |
| `docs` | Documentation only |
| `test` | Adding or fixing tests |
| `dx` | Developer ergonomics and experience |
| `ax` | Agent ergonomics and experience |
| `chore` | Maintenance that fits nowhere else |

```
feat: add --json flag for machine-readable output

- Scripts piping the CLI into jq were parsing human-readable tables
- Every subcommand now emits stable JSON when the flag is set
- Exit codes unchanged; error objects gain a "code" field

Refs: #41
```
