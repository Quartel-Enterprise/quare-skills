# quare-skills

Shared [Agent Skills](https://agentskills.io) for Quartel Enterprise repositories.

## Skills

| Skill | Purpose |
| --- | --- |
| [`pre-pr-review`](skills/pre-pr-review/SKILL.md) | Runs a local pre-PR code review using [`ai-review`](https://github.com/Quartel-Enterprise/ai-review) with **Gemini/Antigravity first** and automatic **fallback to Claude** on quota or errors |

## Install

1. Install the [`ai-review`](https://github.com/Quartel-Enterprise/ai-review) CLI once:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/Quartel-Enterprise/ai-review/main/install.sh | bash
   ```
2. Install these skills for your coding agents (Antigravity, Claude Code, Codex):
   ```bash
   npx skills add Quartel-Enterprise/quare-skills
   ```

Update anytime with:
```bash
ai-review update
npx skills update
```
