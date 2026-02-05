# expo-skills

A Codex-focused adaptation of [expo/skills](https://github.com/expo/skills).

## Purpose

This repository provides Expo-oriented skills that can be installed into Codex.

## Install in Codex

Install a skill from this repo:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo tarikfp/expo-skills \
  --path skills/<skill-name>
```

Install directly from a URL:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --url https://github.com/tarikfp/expo-skills/tree/main/skills/<skill-name>
```

## Recommended repo layout

```text
skills/
  <skill-name>/
    SKILL.md
    references/ (optional)
    scripts/ (optional)
    assets/ (optional)
```

Each skill should include a valid `SKILL.md` frontmatter with `name` and `description`.
