# 2D Documentary Skill — make documentary videos in code, free

Curated by **Raj Soni** ([@i.raj1801](https://www.instagram.com/i.raj1801/) · [i-amraj](https://github.com/i-amraj)) — one skill that turns a topic into a finished documentary video: researched script, deadpan stick-figure characters in real 3D sets, a floating camera, rendered MP4. No AI image generation, no stock footage, no video model, no credits burned.

> **Watch it work:** the documentary reel made with this skill is on [@i.raj1801](https://www.instagram.com/i.raj1801/).

## What it makes

Round-headed 2D stick-figure characters living inside real Three.js 3D sets — deadpan skits, big ideas turned into physical objects (an org chart as a glowing bicycle wheel, a data center drinking a lake through a straw), a new thing to look at every few seconds. Everything is built and animated in code.

Two modes in one skill:

| Mode | Format | Length | For |
|---|---|---|---|
| **Long-form** | 16:9, 1920×1080, 30 fps | 1, 3, 5, 10 or 12 min | YouTube documentaries, explainers |
| **Short-form** (new in v2) | 9:16, 1080×1920, 50 fps | ~60 seconds | Reels / Shorts — hook in the first 2 seconds, captions on, one idea only |

## How it works — five steps, seven gates

1. **Titles** — the skill searches the web and offers 10+ titles (5 in the news, 5+ evergreen). You pick one.
2. **Length + pace** — 1/3/5/10/12 minutes, then Fast / Standard / Calm.
3. **Script** — researched, sourced, word-counted, with production markup (`[CARD]`, `[TITLE]`, `[STAMP: APR 1993]`). You approve it.
4. **Voice-over** — you record or generate it; the skill times every cut, card and camera landing to the real voice.
5. **Video** — character sheet approval → beat table + storyboard stills approval → render (here, or on your own graphics card).

If you arrive mid-way (already have a topic, script or voice-over), it starts at the matching step. Tell it to skip a gate and it will, including what the gate would have shown.

## Install

You need Node 20+, ffmpeg, and Remotion 4.x with `@remotion/three`.

```bash
git clone https://github.com/i-amraj/2d-documentary-skill
cp -r 2d-documentary-skill ~/.claude/skills/2d-documentary-skill
```

Then, in Claude Code (or any agent that reads `SKILL.md`):

```text
Make a documentary about <topic> using the 2d-documentary-skill
```

For a 60-second reel instead:

```text
Make a 60-second vertical documentary reel about <topic> using the 2d-documentary-skill (short-form mode)
```

## What changed in v2 (this version)

The original skill (written in our workspace, November 2026) was long-form 16:9 only, and its name was misspelled "documentory". This version:

- Fixes the spelling to **documentary** everywhere.
- Adds the **short-form vertical mode** (§0B) — hook-first, captions on, compressed gates — without touching the long-form engine.
- **Flags what is proven and what is not** (§0A): the Fast-pace toolkit and the environmental-effects system are marked experimental — they were written but never tuned on a finished video. Do not treat their numbers as settled.
- Fixes **five real flaws**: the Standard-pace rhythm contradiction (2.5 s vs 3 s), frame counts that silently assumed 30 fps, rounded word budgets, a voice-timing fallback with no recovery step, and fixed render-chunk sizes.
- Adds the missing pieces: prerequisites, a worked beat-table example, and a licence.

Full list of changes: see the curator's note at the top of `SKILL.md`.

## Honest notes (read before you start)

- **The skill is free. The agent running it may not be** — Claude Code needs a paid plan (Pro $20/mo is the cheapest). That is the one cost. The render itself uses free tools (Remotion, Three.js, ffmpeg).
- **Rendering 3D without a GPU is slow.** Our cloud VM took ~25 minutes for one test minute, and the most detailed set ran under one frame per second. For anything over ~3 minutes, render on your own graphics card — the skill asks you first.
- **Two sections are experimental** (Fast-pace toolkit, environmental effects). They work on paper; they have not been tuned on a finished video. If you tune them, please share what you learn.
- **The style was reverse-engineered from a 14-minute reference documentary** that the original skill never named. If you recognise it, tell us — it belongs in `CREDITS.md`.

## Licence

MIT — see [`LICENSE`](LICENSE). Use it, change it, sell what you make with it. Keep the licence and copyright notice with it.
