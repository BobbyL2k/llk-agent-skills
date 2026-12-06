---
name: install-skill-in-repo
description: >
  Install one specific skill from this repo's skill-library into another
  project, as a project-scoped copy in that project's skills directory.
  Use when the user names a skill and a destination repo and asks to install,
  add, pin, or enable the skill there ("put git-workflow into ~/dev/foo").
  Installing globally into the user's home is install-skill-library's job,
  not this one.
---

# Install a library skill into a specific repo

Project-scoped install: one skill, one destination repo the user names. The project gets its own **copy** at project rank, above its agents' global installs.

Copy, **never symlink**, into a project: a repo must stay self-contained — cloneable to another machine, movable, committable — with no dangling dependency on this checkout's path. A copy also lets the project tune the skill for itself. (Global installs into `~/` are the opposite: there a symlink into this checkout is right, because the checkout *is* the source. See `install-skill-library`.)

## 1. Collect the two inputs

- **Skill name** — must exist in `skill-library/generic/` or `skill-library/dsh/`. Never invent one or offer a near-match outside the libraries.
- **Destination repo** — an absolute path (expand `~`) the user gave. If missing or ambiguous, ask; do not guess a project. Verify the directory exists before copying.

## 2. Destination directory follows the skill's tier

| Skill lives in | Copy it into | Project rank |
|---|---|---|
| `skill-library/generic/` | `<dest>/.agents/skills/<name>` | 200 |
| `skill-library/dsh/` | `<dest>/.dsh/skills/<name>` | 100 |

In DSH discovery, lower rank wins a name collision.

Never place a `dsh/` skill in a project's `.agents/skills` — it leaks DSH assumptions into every other harness reading that directory. If a user asks for exactly that, say why and offer the `.dsh/skills` placement.

## 3. Copy, from this repo's root

```sh
mkdir -p <dest-repo>/.agents/skills          # or .dsh/skills
cp -r "$PWD/skill-library/<tier>/<name>" <dest-repo>/.agents/skills/
```

Copy the whole skill directory (frontmatter `name` keeps its identity; the directory name must match it). If the skill has an entry other than `SKILL.md`, copy what it references too — a bare `SKILL.md` in a copied skill breaks its resource links.

Writing outside this workspace may need file-access approval — request it once per install; if the harness refuses, tell the user instead of working around it.

## 4. Collisions: check, confirm, then replace

Before copying, `ls -la` the destination directory. If `<name>` already exists there, the project already owns a copy of that name — show the user what is there (`ls`, `head` of its SKILL.md description) and ask before overwriting; do not silently clobber a project-local or previously tuned copy. A leftover **symlink into this repo** from an older install is yours to replace: `rm` the link (never `rm -r`), verified with `readlink` first, then copy.

A name collision with a **global** install needs no asking: rank decides it (step 2), the project copy wins in that project, and a shadow warning in DSH logs is expected. Ask only for a copy that lives *in the destination project itself*.

## 5. Verify and report

```sh
test -f <dest-repo>/.agents/skills/<name>/SKILL.md && echo OK
```

Report which tier went where, that the project now owns the copy (updates here do **not** propagate — re-install or let the project edit its copy), that DSH hot-reloads it (new session otherwise), and note other harnesses pick project skills up at their next session start.

## Uninstall (from the destination)

`rm -r <dest>/.agents/skills/<name>` — the project's own copy; this repo is untouched.
