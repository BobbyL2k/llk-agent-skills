# L2k Agent Skills

Personal agent skills for coding harnesses (DeepSeek Harness, Claude Code, Codex, OpenCode).

## Skills

| Skill | What it does |
|---|---|
| [`git-workflow`](skills/git-workflow/SKILL.md) | Keeps the git index under human review: agents leave changes unstaged, never bulk-stage or self-commit, and follow a `[AI]`-tagged Conventional-Commits format. |

## Layout

```
skills/<name>/SKILL.md   # one directory per skill, with YAML frontmatter (name, description)
```

## Install

Symlink a skill directory into your harness's skills directory. Symlinks keep the skill up to date on every `git pull`, with no reinstall.

```sh
# All harnesses that read the shared ~/.agents/skills
ln -s "$PWD/skills/git-workflow" ~/.agents/skills/git-workflow

# Claude Code only
ln -s "$PWD/skills/git-workflow" ~/.claude/skills/git-workflow
```

Start a new session afterwards — skills are discovered at session start.

## Developed by

Anuruth Lertpiya
