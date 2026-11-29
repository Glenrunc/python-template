# Python project template (uv + ruff + pyright + pytest + Claude Code)

[Copier](https://copier.readthedocs.io/) template for starting a clean, ship-ready Python
project, with Claude Code guardrails already wired in.

## What a generated project contains

| Layer | File | Role |
|---|---|---|
| Instructions | `CLAUDE.md` | Commands, architecture layers, testing rules, commits/releases, definition of done |
| PreToolUse hook | `.claude/hooks/enforce_uv.py` | Blocks bare `pip`/`python`/`pytest`, forces `uv` |
| PostToolUse hook | `.claude/hooks/post_edit.py` | `ruff --fix` + `ruff format` on every edited file |
| Stop hook | `.claude/hooks/stop_gate.py` | ruff + pyright + import-linter + test quality + pytest before Claude says "done" |
| Skill | `.claude/skills/mutation-testing/` | Scoped mutmut run; kill or justify every surviving mutant |
| Test quality | `tools/check_test_quality.py` | Flags tests that cannot fail |
| Architecture | `[tool.importlinter]` | Layer contract: entrypoints → adapters → services → domain |
| Security | ruff `S`, gitleaks, pip-audit | Insecure code, leaked secrets, vulnerable dependencies |
| Pre-commit | `.pre-commit-config.yaml` | All checks on commit + Conventional Commits on commit messages |
| CI | `.github/workflows/ci.yml` | quality + security on every push; mutation testing weekly |
| Release | `.github/workflows/release.yml` | Tag `vX.Y.Z` → checks, build, GitHub Release with notes |
| Updates | `.github/dependabot.yml` | Weekly PRs for Python deps, monthly for GitHub Actions |
| License | `LICENSE` | MIT, Apache-2.0 or proprietary |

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
git add . && git commit -m "chore: initial commit"
```

Then run `claude` in the folder: `/hooks` lists the active hooks. After the first push,
protect `main` (see the generated README).

## Evolve the template

`.github/workflows/test-template.yml` generates a project and runs every check on each
push and weekly, so the template cannot silently break.

```bash
git commit -am "feat: describe the change"
git tag v1.4.0            # semantic versioning
git push && git push --tags
```

In an existing project (clean working tree first): `uvx copier update`.
