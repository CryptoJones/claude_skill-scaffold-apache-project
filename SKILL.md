---
name: scaffold-apache-project
description: Set up a new Apache-2.0 Aaron-K-Clark project on disk + on Codeberg + on GitHub, with the canonical README/LICENSE/CI/footer conventions filled in. Use when Aaron asks to "start a new project", "create a repo for X", "scaffold a new tool", or any phrasing that means "fresh project at ~/Source/repos/<name>/".
---

# Scaffold an Aaron-K-Clark Apache-2.0 project

A fresh repo with all of Aaron's standing conventions baked in: Apache 2.0 LICENSE filled with his copyright, language-appropriate `.gitignore`, README skeleton with badges + Nebraska footer, GitHub Actions + Codeberg Woodpecker CI configs, dual remotes wired, initial commit, push to both.

## Inputs to gather (ask only if not already obvious from context)

1. **Project name** (e.g. `RunPodBoss`). Used for the repo + directory + README title.
2. **Short description** (one sentence). Used for the repo description on both forges + the README first line.
3. **Primary language** — Python, Bash, JS/TS, or other. Drives `.gitignore` + `pyproject.toml` / `package.json` shape + CI workflow contents.
4. **Public or private?** Most of Aaron's projects are public. Default public unless he says otherwise.
5. **One-line "why this exists"** if non-obvious. Drives the README "Why" paragraph.

## Files to create (canonical Aaron-K-Clark project shape)

### `LICENSE` — full Apache 2.0 text (VERBATIM — download it, never copy or paraphrase)

GitHub's licensee similarity-matches the text; a paraphrase (or a copy of one) makes the repo show "Other"/NOASSERTION. Fetch the canonical text:

```bash
curl -sf https://www.apache.org/licenses/LICENSE-2.0.txt -o LICENSE
sed -i 's/^   Copyright \[yyyy\] \[name of copyright owner\]$/   Copyright 2026 Aaron K. Clark/' LICENSE
```

The appendix copyright line is the ONLY permitted edit. After the first push, verify detection: `gh api repos/CryptoJones/<name> --jq .license.spdx_id` must print `Apache-2.0`. (Global rule in OMI: [[Licensing Rule - LICENSE files must be verbatim canonical texts]]; learned from Photoslop v0.63.1, where a paraphrased LICENSE showed as NOASSERTION.)

### `.gitignore`

Python projects:
```
__pycache__/
*.py[cod]
*.egg-info/
*.egg
build/
dist/
.eggs/
.venv/
venv/
env/
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
htmlcov/
.vscode/
.idea/
*.swp
.DS_Store
Thumbs.db
.claude/
```

Bash / shell projects: skip the Python lines, keep the IDE / OS / `.claude/` lines.

Always include `.claude/` to keep per-operator Claude Code state out of git.

### `pyproject.toml` (Python projects only)

```toml
[project]
name = "<project-slug>"
version = "0.1.0"
description = "<short description>"
readme = "README.md"
requires-python = ">=3.10"
license = { text = "Apache-2.0" }
authors = [{ name = "Aaron K. Clark", email = "akclark@thenetwerk.net" }]
keywords = [...relevant ones...]
classifiers = [
    "Development Status :: 3 - Alpha",
    "Intended Audience :: Developers",
    "License :: OSI Approved :: Apache Software License",
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: 3 :: Only",
]
dependencies = []

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "ruff>=0.4",
    "mypy>=1.9",
]

[project.urls]
Homepage = "https://github.com/CryptoJones/<name>"
Repository = "https://github.com/CryptoJones/<name>"
Issues = "https://github.com/CryptoJones/<name>/issues"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.ruff]
target-version = "py310"
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "I", "N", "W", "UP", "B", "SIM"]

[tool.mypy]
python_version = "3.10"
strict = true

[tool.pytest.ini_options]
testpaths = ["tests"]
```

### `README.md`

Canonical Aaron skeleton (badge row + cross-mirror callout + License section + **Nebraska footer**):

```markdown
# <Project Name>

<One-sentence tagline.>

[![Tests](https://github.com/CryptoJones/<name>/actions/workflows/test.yml/badge.svg)](https://github.com/CryptoJones/<name>/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg?logo=apache)](LICENSE)
[![Codeberg](https://img.shields.io/badge/Codeberg-CryptoJones%2F<name>-2185D0?logo=codeberg&logoColor=white)](https://codeberg.org/CryptoJones/<name>)
[![GitHub](https://img.shields.io/badge/GitHub-CryptoJones%2F<name>-181717?logo=github&logoColor=white)](https://github.com/CryptoJones/<name>)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Version](https://img.shields.io/badge/version-v0.1.0-orange)]()

> Mirrored on both [GitHub](https://github.com/CryptoJones/<name>) and
> [Codeberg](https://codeberg.org/CryptoJones/<name>). Issues filed on
> either are welcome; commits are pushed to both.

---

## What it does

<paragraph>

## Quick start

```bash
...
```

## License

Apache 2.0. See [LICENSE](LICENSE).

Proudly Made in Nebraska. Go Big Red! 🌽 https://xkcd.com/2347/
```

**Critical:** the footer is the literal last line. No `---` horizontal rule above it. No flavor text wrapping the URL. Verbatim:

```
Proudly Made in Nebraska. Go Big Red! 🌽 https://xkcd.com/2347/
```

### `.github/workflows/test.yml`

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # — language-appropriate setup + test steps here —
```

### `.woodpecker.yml` (Codeberg CI)

```yaml
when:
  - event: push
  - event: pull_request

steps:
  test:
    image: python:3.12-slim  # or appropriate base
    commands:
      - ...
```

## Steps (in order)

1. **Gather inputs** — at minimum, project name + short description + language. Ask up front if unclear.
2. **`mkdir ~/Source/repos/<name>` + `cd` in.**
3. **`git init -q -b main`** (use `main`, not `master`).
4. **Write the files above**, filling in placeholders.
5. **Create the Codeberg repo** via API:
   ```bash
   curl -s -X POST "https://codeberg.org/api/v1/user/repos" \
     -H "Authorization: token $CB_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name":"<name>","description":"<desc>","private":<true|false>,"auto_init":false,"default_branch":"main"}'
   ```
6. **Create the GitHub repo** via gh:
   ```bash
   gh repo create CryptoJones/<name> --<public|private> --description "<desc>" --homepage "<homepage>" --source=. --remote=github --push
   ```
7. **Wire the Codeberg remote** with the token embedded for push convenience:
   ```bash
   git remote add codeberg "https://cryptojones:${CB_TOKEN}@codeberg.org/CryptoJones/<name>.git"
   ```
8. **Set topics on both forges.** Pick 5–10 relevant ones (`gh repo edit --add-topic ...` for GitHub; `PUT /repos/.../topics` JSON for Codeberg).
9. **Initial commit + push to both.** Author goes through `--author="Aaron K. Clark <akclark@thenetwerk.net>"` + `Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>` trailer.
10. **Force-converge after push** if the two squash-commit hashes diverge in any later step. Use `git push --force-with-lease`.

## Conventions baked in (the why)

- **Apache 2.0** is Aaron's default license unless he asks for something else. Full LICENSE text + filled-in copyright + SPDX header (`# SPDX-License-Identifier: Apache-2.0`) at the top of every source file Aaron writes.
- **Nebraska footer** is the literal last line of every README, model card, repo description, every issue/PR body, every comment Claude authors on Aaron's behalf. xkcd 2347 (Dependency — the Nebraska comic). Never a different number.
- **Dual remotes** — Codeberg + GitHub, mirrored. Squash-merge on both, force-converge if the squash commits diverge.
- **Branch is `main`**, not `master`. Even if you used a different name during init, rename before pushing.
- **`.claude/` in `.gitignore`** — keeps per-operator Claude Code state out of the public history.

## After scaffold

The repo is ready. Hand it back to Aaron with:

- The Codeberg URL
- The GitHub URL
- A reminder: "Want me to add an issue tracker setup, a CONTRIBUTING.md, or jump straight into the first feature?"
