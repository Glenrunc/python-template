# Python project template (uv + ruff + pyright + pytest + Claude Code)

Template [Copier](https://copier.readthedocs.io/) pour démarrer un projet Python propre,
avec les garde-fous Claude Code déjà branchés.

## Ce que contient un projet généré

| Couche | Fichier | Rôle |
|---|---|---|
| Consignes | `CLAUDE.md` | Commandes, architecture, définition de « fini » |
| Hook PreToolUse | `.claude/hooks/enforce_uv.py` | Bloque `pip`/`python`/`pytest` nus → force `uv` |
| Hook PostToolUse | `.claude/hooks/post_edit.py` | `ruff --fix` + `ruff format` sur chaque fichier édité |
| Hook Stop | `.claude/hooks/stop_gate.py` | ruff + pyright + pytest avant que Claude dise « fini » |
| Pre-commit | `.pre-commit-config.yaml` | Mêmes contrôles à chaque `git commit` |
| CI | `.github/workflows/ci.yml` | Barrière finale sur GitHub |
| Config outils | `pyproject.toml` | Règles ruff, pyright (mode `standard`), pytest |

## Prérequis (une fois)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
```

## Créer un nouveau projet

```bash
uvx copier copy ~/python-template mon-projet
cd mon-projet
git init
uv sync
uv run pre-commit install
git add . && git commit -m "Initial commit"
```

Puis lancer `claude` dans le dossier : `/hooks` montre les hooks actifs.

## Faire évoluer le template

Modifie ce dossier, versionne-le avec git (`git tag v1.1`), puis dans un projet existant :

```bash
uvx copier update
```

Copier réapplique les changements du template sans écraser ton code.
(Nécessite que le template soit un repo git avec des tags.)
