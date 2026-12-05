---
name: sf-startup-tour-edit
description: Edit an SF Startup Tour episode (Pramukh's YouTube series) from raw Sony ZV-E10 clips, DJI mic audio and voiceovers into a 10-12 min long-form video plus 40s horizontal and vertical teasers. Use whenever the user asks to edit, cut, re-version, caption or make teasers for an SF Startup Tour episode, or mentions removing a spoken "cut" from their footage.
---

# SF Startup Tour — editing playbook

Long-form YouTube vlog + business interviews (Casey Neistat energy, interview substance). Built with ffmpeg + whisper.cpp + Python, not by driving DaVinci. The pipeline lives in each episode folder's `SF Tour Edit/scripts/` (EP1: `/Volumes/SANDISK SSD/YC Ep 1/SF Tour Edit/scripts/`; some scripts still hard-code the old `/Volumes/SANDISK SSD/SF Tour Edit` path — set `EDIT`/`ROOT` to the episode folder first) — reuse and adapt it rather than starting over:

| script | does |
|---|---|
| `make_edl.py` | cut list (clip, in, out, look, audio, gfx) + word-timed captions + caption spelling fixes |
| `build.py` | renders each source segment from 4K: deshake, color look, 1080p25, denoise/level audio (V1 pipeline; `render_segment`, `text_png` reused later) |
| `build_v2.py` | the real editor: re-cuts processed segments, removes pauses, face-centred punch-ins, DJI audio swap, animated graphics, music ducking, final export. Pieces are cached by content, so re-versions are fast |
| `make_vo_edit.py` | condenses a voiceover to chosen phrase ranges (cut on waveform pauses) |
| `build_teaser.py` | 40s horizontal + vertical teasers |
| `scan_cut.py` | finds every spoken "cut" (see below) |

Tools: `~/tools/whisper.cpp` (built from source; `ggml-small.en.bin`; `whisper-server` for fast batch use), `~/tools/venv` (python 3.12 + `opencv-python-headless<5`, numpy, Pillow). Homebrew ffmpeg on this Mac has **no** drawtext/subtitles/libass/vidstab: render text with Pillow PNGs and overlay them; `anlmdn` segfaults — don't use it.

## Hard rules (learned the hard way on EP1)

1. **Remove every spoken "cut" — and the false start before it.** Pramukh says "cut" to restart a take (e.g. "...and uh — *cut* — what's up guys"). Whisper misses a lone "cut" in long audio and mishears it as "Scott/cot/caught". Full-file, sentence-mode and 8s-window scans all missed real ones. Before delivering ANY version:
   - run `python3 scripts/scan_cut.py <dialog stem> <each voiceover>` — scan the **dialog stem** (`work/v2/joined.mp4`, no music) and **each voiceover file separately**, never only the final mix;
   - for each hit, look at the waveform energy (25 ms RMS) to find the pause before the false start and after the "cut", and cut there; re-read the splice with whisper to confirm it reads cleanly;
   - also check the raw source around every take restart ("What's up guys" said twice = there was a "cut" between).
   Do not tell the user a version is "cut"-free unless scan_cut.py ran on it.
2. **Never trust whisper word timestamps for cut points** — they drift up to ~2 s on some clips. Snap cuts to waveform pauses.
3. **Never overwrite a delivered version.** Name `SF_Startup_Tour_V#.mp4` in `render/`; the user names versions (V2, V3, V4…). Back up before re-exporting. Stopping a render mid-write corrupts the output file.
4. Use the user's preferred audio: **DJI mic** (`DJI_*.WAV`) over camera audio for the main interview, especially with traffic. Sync with log-energy envelope cross-correlation at 100 Hz, refine at sample level; check drift at 3 points. Copy the WAV onto the SSD first (the DJI drive unmounts).
5. Don't upload or post anything; the user uploads.

## Story structure (10-12 min)

1. **Cold open ~40s**: the strongest lines from across the episode, rapid cuts (dropouts, "live in SF for $0", the big quote from the finale guest).
2. Title card `SF STARTUP TOUR / EPISODE 0N · DAY ONE` → Pramukh's selfie intro + 1-2 smooth b-roll shots.
3. Walk/location beats — **say each beat once** (e.g. "Claude Lane" appeared 3x in V1; user wanted it once).
4. Location (e.g. Corgi Cafe) → straight to something fun (corgi petting → matcha review). Cut "looking for people to interview" filler.
5. Interviews **grouped by person** (same person's clips back-to-back, even if shot apart).
6. Short bridges (e.g. dead-mic time-lapse) stay **brief**: ~25-30s VO of only the key lines, time-lapse trimmed to the VO.
7. Finale: the main founder interview (Pier 23 at night in EP1), ends on a quotable line → SUBSCRIBE end card.

## Pacing

- Remove pauses > 0.45 s inside talking shots.
- Punch-in reframes every 5-7 s on sentence boundaries: alternate 1.0x / 1.2x (1.1x if already zoomed), **crop centred on the speaker's face** (OpenCV Haar; in two-shots pick the speaker by side — guest left, Pramukh right in EP1).
- Drop shaky sped-up b-roll; keep only stable b-roll. Max one short b-roll between talking beats.

## Look

- Captions: bottom, ALL CAPS, Arial Black white with black stroke, ≤ 5 words per card, word-timed, **delayed 0.45 s** (whisper runs early). User is happy with this style.
- Graphics: **white only, no orange/accent colours**, Avenir Next. Lower third = name (Demi 52) + one-line descriptor (Medium 32), slide-in + fade, above the captions. Callouts = dark rounded pill, white text, scale/fade in. Titles = Avenir Next Heavy, letter-spaced, over 35% dim. Nothing that looks like default "AI" yellow boxes or Impact meme text.
- When introducing a founder, show their LinkedIn card (crop to banner/name/headline; drop mutual connections + buttons), slide in top-right.
- Colour: light Rec709 grades (day / indoor / night looks in `build.py`). Stabilise handheld with deshake + 8% crop.
- Spellings: **Dheer** (not Deer), Lakshmi, RouterPlus, Corgi Cafe, Claude / Claude Code, Kearny, Speedrun, Embarcadero, Pramukh. Add new names to the caption fix maps in `make_edl.py`.

## Audio

- Dialog to −16 LUFS (long-form), −14 LUFS (teasers). Music low (≈0.16 gain) and side-chain ducked under voice.
- **Music never stops**: chain tracks end-to-end with ~3 s crossfades for the whole runtime (check `silencedetect` shows no gaps). Score the finale: switch to the motivational track (e.g. *Forever and Always*) on the guest's "just keep building"-type line, louder (≈0.24) and ducked gently (ratio 4), and time its swell to the climax quote — extend short tracks by looping a steady 8-bar phrase (measure the phrase period by autocorrelation) with 0.8 s crossfades. `scripts/remix_music.py` re-mixes audio only (video stream copied) in seconds.
- Heavy denoise chain for no-mic audio: highpass, 2x afftdn, gentle agate, compressor, loudnorm. DJI chain: highpass 70, light afftdn, +4 dB @120 Hz, +2 dB @3 kHz, compressor, loudnorm.

## Teasers (every episode)

- Content: don't stack the same theme (EP1 V1 had three "dropped out" lines — user wanted variety). End on the finale guest's **motivational** close, not a regret line. Pick reel clips as explicit ranges (`REEL` in `build_teaser.py`).
- Caption teaser clips from a **fresh transcript of each short clip** (precise timings), hand-write cards where whisper garbles names/repeats (`MANUAL_CAPS`); never show words spoken outside the clip.
- Length 40-45 s is fine. Versions: `Teaser Horizontal V2 SF Startup Tour EPN.mp4` etc. — separate from long-form version numbers.
- 40-45 s each: 2.3 s intro card (`EPISODE N` / `SF STARTUP TOUR` / catchy hook line, e.g. "CORGI CAFE + THE DROPOUTS GOING ALL IN") → cold-open highlights ending on a strong line → 3.4 s CTA `WATCH THE FULL EPISODE / SFSTARTUPTOUR.COM / EPISODE N · OUT NOW`.
- `Teaser Horizontal SF Startup Tour EPN.mp4` (1920x1080, LinkedIn, clean; flash only into/out of the reel).
- `Teaser Vertical SF Startup Tour EPN.mp4` (1080x1920, 608-px crop centred on whoever is talking — verify every piece by eye and pin x where detection fails; white flash on every cut; bigger captions mid-frame, clear of Shorts UI).

## Delivery checklist

- [ ] scan_cut.py on dialog stem + every VO: 0 unresolved hits
- [ ] contact sheet every 3 s reviewed (framing, captions, graphics, no table/floor shots)
- [ ] blackdetect / freezedetect clean; no clipping; section loudness within ~1 LU
- [ ] .mp4 H.264 1080p25 + AAC; length 10-12 min
- [ ] YouTube description: chapters from `work/v2/sections.json`, sfstartuptour.com, music credits (Uppbeat: `Music: 'Reborn' by KEM on #Uppbeat https://uppbeat.io/c/kem` + license code; NCS tracks need their ncs.io link)

## Music variety across episodes

Every episode must sound different. Library: `/Volumes/SANDISK SSD/Music Library/` (mood folders + `CREDITS.txt`). Before scoring, read `USAGE.md` there: the opener and the motivational ending are always tracks never used before; any other track may return at most once, in a different role/position. After scoring, log each track's role and timestamps in `USAGE.md`. If the folders don't have enough fresh tracks, tell the user exactly which moods to find (with Uppbeat search terms and lengths).

## Render speed (without cooking the Mac)

- Decode 4K with `-hwaccel videotoolbox` (same speed, ~half the CPU) and encode with `h264_videotoolbox`.
- Render independent segments **5 at a time by default** (`WORKERS=5`; the user's choice). The machine is an M2 Pro with 10 cores, and each ffmpeg worker uses about 3 cores (3 workers ≈ 70% CPU), so 5 is the useful ceiling. Never go above 5: 10 workers is not faster, it just fights over cores and the hardware encoder and throttles.
- Cache everything by content (segment/piece filenames include clip + in/out + zoom) so re-versions only re-render what changed; write to `.part.mp4` then rename.
- EP2 pipeline: `YC  Ep 2/SF Tour Edit/scripts/` — `sync_audio.py` (DJI↔camera offset + drift), `make_dialog.py` (dual-lav auto-mix), `sfst_lib.py` (shared graphics/captions), `edit_ep2.py` (the editor).

## Creator's standing rules (from Ep2 V1 feedback, rated 6/10)
- Two themes per interview episode (Ep2: co-founders + hardware); cut anything off-theme.
- 40 s highlight hook first, then the host's own on-camera intro ("Hey, I'm Pramukh… day one"), then the first guest.
- Every guest's self-introduction is ALWAYS in the video, punched in on both people (personal).
- Interview clips ALWAYS include the host's question before the answer — never start mid-answer. Show the question as a clean white on-screen title ("Q: …") while it's asked (host audio is hard to hear).
- Before cutting, list every question with timestamps in QUESTIONS_TO_RANK.md and have the creator score them /10; build around the top scores.
- People always in frame and centered on every punch-in/jump cut — never everyone pushed to one side. Contact-sheet every cut. Fix bad source angles by cropping/re-centering.
- No blurry shots (Laplacian-variance check); punch-in ≤1.3× on 4K→1080p.
- No robotics/robot-arm footage. Minimal b-roll in interviews, never random overlays/PiP.
- No audio cutoffs: cut only in word gaps with 10–30 ms crossfades; whisper the final dialog and diff vs. intended text — any truncated word is a bug.
- No hard music stops or silent gaps (viewers read them as glitches); crossfade between tracks.
- Always re-verify DJI sync against camera scratch audio at 3 points + lip sync (creator suspected ~0.5 s lag on Ep2 Jason).
- Copyrighted songs only as a few seconds of in-scene audio (e.g. host singing in the Waymo).
- Vary pacing deliberately; nothing should feel random/choppy.

- **Final pass: encode with libx264** (`-preset veryfast -crf 17`, `-frames:v` exact), not h264_videotoolbox. In EP2 V3 the hardware encoder wrote a few corrupt packets (mid-file and at the end) on a 22-min final. Intermediate shots can stay on videotoolbox. Always run `ffmpeg -v error -i FINAL -f null -` and expect 0 lines.
