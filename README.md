# Python project template (uv + ruff + pyright + pytest + Claude Code)

[Copier](https://copier.readthedocs.io/) template for starting a clean Python project,
with Claude Code guardrails already wired in.

## What a generated project contains

| Layer | File | Role |
|---|---|---|
| Instructions | `CLAUDE.md` | Commands, architecture rules, testing rules, definition of done |
| PreToolUse hook | `.claude/hooks/enforce_uv.py` | Blocks bare `pip`/`python`/`pytest`, forces `uv` |
| PostToolUse hook | `.claude/hooks/post_edit.py` | `ruff --fix` + `ruff format` on every edited file |
| Stop hook | `.claude/hooks/stop_gate.py` | ruff + pyright + test quality + pytest before Claude says "done" |
| Test quality | `tools/check_test_quality.py` | Flags tests that cannot fail (no assert, `assert True`, tautologies, unexplained skips, swallowed exceptions) |
| Mutation testing | `mutmut` | Checks that tests actually catch bugs (weekly / on-demand in CI) |
| Pre-commit | `.pre-commit-config.yaml` | Same checks on every `git commit` |
| CI | `.github/workflows/ci.yml` | Final gate on GitHub |
| Tool config | `pyproject.toml` | ruff, pyright (`standard`), pytest, coverage (80% branch), mutmut |

## Prerequisites (once)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
```

## Create a new project

```bash
uvx copier copy gh:Glenrunc/python-template my-project
cd my-project
git init
uv sync
uv run pre-commit install
git add . && git commit -m "Initial commit"
```

Then run `claude` in the folder: `/hooks` lists the active hooks.

## Evolve the template

Edit this repository, commit, and tag a new version (semantic versioning):

```bash
git commit -am "Describe the change"
git tag v1.2.0
git push && git push --tags
```

In an existing project (clean working tree first):

```bash
uvx copier update
```

Copier re-applies template changes without overwriting your code.
