---
name: install-skill-library
description: >
  Install this repo's skill libraries (skill-library/generic and skill-library/dsh) into the
  environment. Use when asked to install, link, deploy, update, verify, or uninstall the skill
  libraries, or to wire them into a harness or a new machine. One mechanism: symlinks —
  ~/.agents/skills for harness-agnostic skills, ~/.dsh/skills for DSH-specific ones.
---

# Install skill libraries

This repo keeps two **skill libraries** separate from the repo's own skills:

- `skill-library/generic/` — harness-agnostic skills, installable anywhere.
- `skill-library/dsh/` — DSH-specific skills and overrides; DSH only.

Repo-local skills (teaching agents to operate this repo) live in `.agents/skills/` and are never installed globally.

## Install directory decides the audience

| Directory | Seen by | Discovery rank |
|---|---|---|
| `~/.agents/skills/` | every harness (DSH, Claude Code, Codex, OpenCode) | 500 |
| `~/.dsh/skills/` | DSH only | 400 |

Lower rank wins a name collision, so a DSH override placed in `~/.dsh/skills/` beats the generic copy in `~/.agents/skills/` automatically. **Install by symlink, never copy** — `git pull` then updates every harness with no reinstall.

## Install

From the **repo root** (so `$PWD` resolves), one link per skill:

```sh
# generic library → all harnesses
ln -s "$PWD/skill-library/generic/<name>" ~/.agents/skills/<name>

# dsh library → DSH only
mkdir -p ~/.dsh/skills
ln -s "$PWD/skill-library/dsh/<name>" ~/.dsh/skills/<name>
```

Never link `skill-library/dsh/` skills into `~/.agents/skills/` — they leak DSH assumptions into other harnesses. Other harness directories (`~/.claude/skills`, `~/.codex/skills`) need a link only if that harness does not read `~/.agents/skills`.

When reporting the install to the user, note briefly that these directories feed skill-capable agent presets only: a session on the `minimal` preset (no skills mounted) is unaffected.

## Verify

```sh
find ~/.agents/skills ~/.dsh/skills -maxdepth 1 -xtype l   # dead links
readlink -f ~/.dsh/skills/<name>                           # resolves into this repo
```

A moved or deleted library skill leaves a dead link behind; remove it with `rm ~/.dsh/skills/<name>` (a symlink, never `rm -r` — verify with `readlink` first). Confirm the skill shows in the harness catalog; DSH hot-reloads new links within a session, other harnesses discover at next session start.

## DSH precedence facts

- Discovery is one level deep per root: `<name>/SKILL.md` or `<name>.md`. **No nested `**/SKILL.md`** — a library's own subdirectory nesting is never scanned.
- Ranks: `<projRoot>/.dsh/skills` 100, `<projRoot>/.agents/skills` 200, `~/.dsh/skills` 400, `~/.agents/skills` 500, bundled 600. Project root = nearest ancestor with `.git`.
- Skill names are kebab-case. A collision drops the loser entirely — nothing merges — and logs a shadow warning in DSH logs only, so an override must be a **complete standalone skill**.

## Updating

```sh
git pull   # from the repo root
```

Symlinks mean nothing else to do: DSH live for content changes, other harnesses next session.

## Uninstall

Remove this repo's links from `~/.agents/skills` and `~/.dsh/skills` (`rm` on each link, never `rm -r`).
