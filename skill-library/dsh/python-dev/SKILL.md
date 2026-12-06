---
name: python-dev
description: >
  Python development conventions. REQUIRED when working in Python.
---

# Python development

## UV Toolchain

- The default toolchain is `uv`.
- Documentation can be fetched from https://raw.githubusercontent.com/astral-sh/uv/refs/heads/main/docs/guides/index.md
- The DSH sandbox can't write `~/.cache/uv`, so prefix every uv call with
  `UV_CACHE_DIR="<work_dir>/.uv-cache" uv <command>`.
