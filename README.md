# sf-startup-tour-edit

A [Claude Code](https://claude.com/claude-code) **Skill** for editing the [SF Startup Tour](https://sfstartuptour.com) — a long-form YouTube series of founder interviews and SF vlogs.

The whole edit runs through Claude using an open pipeline of **ffmpeg + whisper.cpp + Python** — no Premiere, no DaVinci. Claude cuts raw 4K footage (Sony ZV-E10 + DJI mic audio) into a 10–12 minute episode plus horizontal and vertical teasers: transcript-based rough cuts, removing spoken "cut" take-restarts, face-centred punch-ins, DJI audio sync, word-timed captions, animated lower-thirds, and side-chain-ducked music.

[`SKILL.md`](SKILL.md) is the full playbook: story structure, pacing, look, audio, teasers, a delivery checklist, and the hard-won rules from each episode.

## Watch

- Playlist: https://www.youtube.com/@Mooksie
- Episodes 1–5 are live on the channel.

## How it works

Claude reads `SKILL.md`, then drives the per-episode scripts (cut-list generation, segment rendering, the V2 re-cut editor, voiceover condensing, teaser builder, and a scanner that catches every spoken "cut"). Pieces are cached by content, so re-versions only re-render what changed.

> Built with Claude for the Claude Builder Club student builds.
