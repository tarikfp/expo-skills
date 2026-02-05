# Expo Skills

A Codex-compatible mirror of [expo/skills](https://github.com/expo/skills).

This repository tracks Expo's official skill set and keeps the same plugin/skills structure so it can be consumed by Codex skill tooling.

## Install a skill in Codex

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo tarikfp/expo-skills \
  --path plugins/<plugin-name>/skills/<skill-name>
```

Example:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo tarikfp/expo-skills \
  --path plugins/expo-app-design/skills/expo-app-design
```

## Source

Original upstream:
- [expo/skills](https://github.com/expo/skills)
