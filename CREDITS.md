# Credits

## This skill — written in-house, no outside author

The 2D Documentary Video Engine was written in the @i.raj1801 workspace in November 2026, from documentary research and four test renders of one video. It is original work: no third-party skill, text, or code was reused in it, so there is no outside author to credit and none has been invented here.

- **Curator / maintainer:** Raj Soni ([@i.raj1801](https://www.instagram.com/i.raj1801/) · [i-amraj](https://github.com/i-amraj))
- **Licence:** MIT — see `LICENSE`

## The reference documentary — unnamed, credit owed

The style was reverse-engineered from a 14-minute reference documentary (860 s, 245 hard cuts, median shot 2.6 s). The original skill never named it, and no name was found in the workspace records. If the reference is identified, its title and creator will be credited here.

## What Raj changed in v2 (this version)

- Fixed the skill's name: "documentory" → "documentary".
- Added the short-form vertical mode (§0B).
- Flagged the untested sections as experimental (§0A).
- Fixed five flaws (pace contradiction, 30 fps assumption, rounded budgets, voice-timing recovery, render chunk sizing) and added prerequisites plus a worked beat-table example.
- Wrote the README, this CREDITS file, and the MIT licence.

## Tools the skill uses (not authors — just the stack)

- [Remotion](https://www.remotion.dev/) — timing, rendering, audio
- [Three.js](https://threejs.org/) via React Three Fiber (`@remotion/three`) — 3D sets, lights, camera
- [ffmpeg](https://ffmpeg.org/) — audio analysis, joining render chunks

These are dependencies you install, not contributors to this skill. Their own licences apply to their own code.
