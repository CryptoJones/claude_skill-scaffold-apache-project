# claude_skill-scaffold-apache-project

A [Claude Code](https://claude.com/claude-code) skill that sets up a new
Apache-2.0 project with a single canonical convention bundle: LICENSE,
`.gitignore`, README skeleton with badges, GitHub Actions + Codeberg
Woodpecker CI configs, dual remotes (Codeberg + GitHub), Nebraska
footer, initial commit, push to both.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg?logo=apache)](LICENSE)
[![Codeberg](https://img.shields.io/badge/Codeberg-CryptoJones%2Fclaude__skill--scaffold--apache--project-2185D0?logo=codeberg&logoColor=white)](https://codeberg.org/CryptoJones/claude_skill-scaffold-apache-project)
[![GitHub](https://img.shields.io/badge/GitHub-CryptoJones%2Fclaude__skill--scaffold--apache--project-181717?logo=github&logoColor=white)](https://github.com/CryptoJones/claude_skill-scaffold-apache-project)

> Mirrored on both [GitHub](https://github.com/CryptoJones/claude_skill-scaffold-apache-project) and
> [Codeberg](https://codeberg.org/CryptoJones/claude_skill-scaffold-apache-project). Issues filed on
> either are welcome; commits are pushed to both.

---

## What it does

When triggered (Aaron says "start a new project," "create a repo for X,"
"scaffold a new tool," or similar), the skill walks Claude Code through:

1. Gathering name + description + language inputs.
2. Creating the local directory + `git init`.
3. Writing the canonical files:
   - `LICENSE` — full Apache 2.0 text with the filled-in copyright.
   - `.gitignore` — language-appropriate (Python / Bash / etc.).
   - `pyproject.toml` (Python only) — name, deps, ruff + mypy + pytest config.
   - `README.md` — the badge row, cross-mirror callout, Nebraska footer.
   - `.github/workflows/test.yml` — GitHub Actions CI.
   - `.woodpecker.yml` — Codeberg Woodpecker CI.
4. Creating the Codeberg repo via API.
5. Creating the GitHub repo via `gh`.
6. Wiring both remotes (with the Codeberg token embedded in the URL for push convenience).
7. Setting topics on both forges.
8. Authoring the initial commit with the canonical author + co-authored-by trailer.
9. Pushing to both remotes.

The full skill definition is in [`SKILL.md`](SKILL.md).

## Install

Drop the skill into your Claude Code skills directory:

```bash
git clone https://github.com/CryptoJones/claude_skill-scaffold-apache-project.git \
  ~/.claude/skills/scaffold-apache-project
```

Or, for the Codeberg mirror:

```bash
git clone https://codeberg.org/CryptoJones/claude_skill-scaffold-apache-project.git \
  ~/.claude/skills/scaffold-apache-project
```

Restart Claude Code (or open `/hooks` once) for the new skill to be picked up.

## How Claude invokes it

When the trigger phrases above appear in a turn, the skill loads
automatically (the frontmatter `description` is what the model matches
against). You can also invoke it explicitly with `/scaffold-apache-project`.

## Customization

The skill is opinionated about Aaron's specific conventions
(Nebraska footer, Apache 2.0, `CryptoJones` GitHub/Codeberg accounts).
Fork the repo and edit `SKILL.md` to match your own conventions —
file paths, author names, license choice, footer text, remote
account names, etc.

## License

Apache 2.0. See [LICENSE](LICENSE).

Proudly Made in Nebraska. Go Big Red! 🌽 https://xkcd.com/2347/
