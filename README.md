# L2k Agent Skills

Personal agent skills for coding harnesses.

## Layout

```
skill-library/generic/<name>/SKILL.md   # harness-agnostic skills — install anywhere
skill-library/dsh/<name>/SKILL.md       # DSH-specific skills and overrides — DSH only
.agents/skills/<name>/SKILL.md          # repo skills: how to operate THIS repo (never installed globally)
```

## Skill libraries

Skills **in** this repo teach agents to work on this repo. Skills **for your environment** live in the libraries:

| Library | Skill | What it does |
|---|---|---|
| generic | [`git-workflow`](skill-library/generic/git-workflow/SKILL.md) | Keeps the git index under human review: agents leave changes unstaged, never bulk-stage or self-commit, and follow a `[AI]`-tagged Conventional-Commits format. |
| generic + dsh | [`python-dev`](skill-library/generic/python-dev/SKILL.md), [dsh override](skill-library/dsh/python-dev/SKILL.md) | Python development conventions: uv as the default toolchain. The dsh copy adds the `UV_CACHE_DIR` workaround for the DSH file sandbox and wins in DSH. |
| dsh | [`lead`](skill-library/dsh/lead/SKILL.md) | Project-lead workflow: requirements in `docs/reqs/` with stable IDs, design forks settled with named interpretations, one continued subagent under dispatch briefs, and review that re-runs gates and re-probes fixes before accepting. |

Install by **symlink** — the install directory decides the audience, and DSH's discovery rank makes the override work:

| Link into | Seen by | Rank |
|---|---|---|
| `~/.agents/skills/` | every harness (DSH, Claude Code, Codex, OpenCode) | 500 |
| `~/.dsh/skills/` | DSH only | 400 |

From the repo root:

```sh
ln -s "$PWD/skill-library/generic/git-workflow" ~/.agents/skills/git-workflow
ln -s "$PWD/skill-library/dsh/python-dev"       ~/.dsh/skills/python-dev
```

Lower rank wins a name collision, so a `dsh/` skill in `~/.dsh/skills` overrides the `generic/` copy in `~/.agents/skills` with no configuration. Symlinks mean `git pull` updates everything; DSH picks up new links and edits live, other harnesses at next session start. Full details in the [`install-skill-library`](.agents/skills/install-skill-library/SKILL.md) skill.

## Contributions

These are personal skills tuned to my own workflow, so I'm not accepting contributions — no pull requests, please. Issues pointing out broken instructions are still welcome. Fork away: the code is MIT-licensed.

## License

[MIT](LICENSE)

## Developed by

Anuruth Lertpiya
