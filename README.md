# Check Design

> An art-director gate for AI-built websites and designs. Score /100, top fixes, ship or rebuild — before your client sees it.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-blue.svg)](#install)
[![Stars](https://img.shields.io/github/stars/huzicuvas/check-design?style=social)](https://github.com/huzicuvas/check-design/stargazers)

![Check Design](docs/hero.png)

## Why this exists

AI design tools ship purple gradients, dead buttons and mobile overflow with total confidence. This skill makes your agent review its own work like an art director before delivery.

## What it does

- Scores hierarchy, typography, spacing, colour, contrast, alignment, imagery, CTA, mobile, anti-slop, brand fit, conversion
- International standards gate: WCAG 2.2 AA, Core Web Vitals, Nielsen heuristics, responsive breakpoints, SEO/meta
- Pass/fail gate: 85+ ship, 70–84 fix then ship, 50–69 revise, below 50 rebuild
- Automatic fail for invented proof, dead CTA, mobile horizontal scroll, unreadable contrast

## Install

### Muse / Muse

```bash
git clone https://github.com/huzicuvas/check-design.git
cp -r check-design ~/.muse/skills/check-design
```

Or copy this folder into your project's `.muse/skills/` directory.

### Any agent that reads SKILL.md

Copy `SKILL.md` (and `examples/`, `templates/`, `scripts/` if present) into your agent's skills folder, then restart / reload skills.

## Use

Say: **"review this design"**

## Examples

See [`examples/`](examples/) for fictional, copy-ready examples.

## Requirements

- An AI agent that can read `SKILL.md` (Muse, Muse, or similar)
- A design to review: screenshot(s), live URL, or HTML/CSS files — desktop + mobile (390px) if possible
- No API keys, no paid tools, nothing to compile

## Install — step by step

1. Clone this repo: `git clone https://github.com/huzicuvas/check-design.git`
2. Copy the folder into your agent's skills directory (for Muse: `cp -r check-design ~/.muse/skills/check-design`), or into your project's `.muse/skills/`.
3. Restart the agent / reload skills so it picks up `SKILL.md`.
4. Test it with one of the trigger phrases below. If the agent answers without following the skill's structure, the folder is in the wrong place — check the path in step 2.

## Before / after

**Before:** Agent ships the demo as-is: purple gradient, dead CTA button, mobile horizontal scroll, no score, no fix list.

**After:** Agent returns a scored review — e.g. **72/100, fix then ship** — with P1 fixes first (add primary CTA, project imagery, working nav), WCAG/contrast notes, and a clear ship / fix / rebuild verdict.

## Trigger usage

Say any of these to your agent:

- "review this design"
- "check this demo before I send it"
- "score this landing page"


## Star this repo

If this saved you one bad output, a star helps other builders find it. ⭐

## License

MIT — see [LICENSE](LICENSE).

## Use with any AI

This skill is AI-agnostic. The same instructions work in Muse, ChatGPT, Gemini, Cursor, Windsurf, Copilot, or any chat AI — pick your route:

### Claude Code / Claude.ai
Copy this folder into your skills directory (Claude Code: `~/.claude/skills/check-design/`), or upload `SKILL.md` as a Claude.ai Skill / project knowledge. Trigger it by name: “check-design”.

### ChatGPT (Custom GPT / Instructions)
Create a Custom GPT (or paste into Custom Instructions) and paste the full contents of [`PROMPT.md`](PROMPT.md) as its instructions. No code needed.

### Gemini (Gems)
Create a Gem and paste the full contents of [`PROMPT.md`](PROMPT.md) as the Gem's instructions.

### Cursor / Windsurf
Add `PROMPT.md` as a rule: Cursor → `.cursor/rules/check-design.mdc`; Windsurf → `.windsurf/rules/check-design.md`. Or reference it with `@PROMPT.md` in chat.

### Muse
Paste `PROMPT.md` into `.github/muse-instructions.md`, or attach it in Copilot Chat.

### Any other AI (generic system prompt)
Paste the full contents of [`PROMPT.md`](PROMPT.md) as the system prompt / first message, then give your request. Works with any model that follows instructions.

> `SKILL.md` is the canonical version (standard skill frontmatter). `PROMPT.md` is the same behaviour as a copy-paste prompt with no platform-specific wording.
