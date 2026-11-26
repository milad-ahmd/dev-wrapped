> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/dev-wrapped)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/dev-wrapped/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🎁 dev-wrapped

**Your year in code from your own git history: streaks, hours, languages, an archetype and a shareable card. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/dev-wrapped)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/dev-wrapped?style=social)](https://github.com/milad-ahmd/dev-wrapped)
![Category](https://img.shields.io/badge/category-Fun%20%26%20Viral-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/dev-wrapped/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- dev-wrapped
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/dev-wrapped /tmp/dev-wrapped
mkdir -p ~/.claude/skills && cp -r /tmp/dev-wrapped/skills/dev-wrapped ~/.claude/skills/
```

**Per project:** copy `skills/dev-wrapped` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/dev-wrapped/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Make me a Spotify Wrapped for my code this year
How many commits did I make in 2026 and when do I code?
```

The full workflow, rules and output format are in [`SKILL.md`](skills/dev-wrapped/SKILL.md).

## 🔎 Sample output

`wrapped.py` is plain Python 3 with no dependencies and only reads your git history. Real output on a demo repo with a year of late-night commits:

```text
$ python3 wrapped.py --repos ~/code --year 2026

Your 2026 in code: The Night Owl (75% of commits between 22:00 and 05:00)

commits        140 across 1 repos
active days    116
longest streak 5 days (2026-01-07 to 2026-01-11)
busiest day    2026-07-01 (3 commits)
busiest month  Feb (21 commits)
lines          +2167 / -0
night owl 75%  early bird 0%  weekends 27%
languages      TypeScript 55%, Python 26%, Go 20%
repos          wrapped-demo (140)
verbs          refactor (35), test (30), docs (27), add (24), fix (24)
…
```

`--svg card.svg` draws a 1200x630 card (`--theme light|dark`) and `--md` writes a short recap; both show counts, languages and the archetype, and leave out repo names, file paths and emails unless you pass `--show-repos` or `--show-details`.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
