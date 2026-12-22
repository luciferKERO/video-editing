---
name: editkan
description: Edit gameplay video in Premiere Pro with FFmpeg and presets.
version: 1.0.0
author: Luci, Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [video-editing, gameplay, ffmpeg, whisper, premiere-pro]
    related_skills: []
---

# Gameplay Video Editing Skill

Use this workflow for raw solo or multiplayer gameplay. It targets fast, personality-led YouTube gaming edits: clear hook, crew banter, reaction timing, selective captions, hard cuts, controlled SFX, and clean audio. Premiere Pro is primary editor. Workflow produces Premiere-importable XML/EDL plus SRT/ASS captions; DaVinci Resolve remains compatible.

## When to Use

- Rough-cutting gameplay and multiplayer Discord footage
- Removing dead traversal, menus, repeated takes, and empty waits
- Building a 1–3m, 5–10m, 10–15m, or 15–20m edit
- Creating subtitle files and Premiere Pro timelines
- Mixing mic, Discord, game audio, BGM, and SFX
- Do not use for AI video generation, product video, or motion graphics from HTML

## Presets

Choose explicitly with `preset=hyper`, `preset=gameplay`, or `preset=commentary`.

| Preset | Use | Cut rate | ASL | Silence rule |
|---|---|---:|---:|---|
| `hyper` | Competitive, chaotic, montage | 50–60/min | 1.0–1.15s | Trim silence >0.30s; preserve only punchline holds |
| `gameplay` | Funny, high-energy structured gameplay | 38–48/min | 1.25–1.55s | Trim silence >0.50s; review 0.30–0.80s holds |
| `commentary` | Chill, narrative, atmosphere | 24–36/min | 1.65–2.45s | Trim silence >0.80s; preserve reaction and story pauses |

Use `hyper` for high-density footage. Use `gameplay` as default. Use `commentary` when reaction, horror tension, or story needs breathing room. Metrics guide decisions; never force cuts when action or dialogue needs time.

## Editing Rules

- Open with title-aligned threat, reaction, or premise. Deliver payoff within 19–30 seconds.
- Remove queue, loading, menu, and traversal waits.
- Use three beats: hook, social setup, escalating game section.
- Use hard chapter reset for mode/game changes: title card, audio reset, then new gameplay.
- Caption punchlines, overlapping banter, screams, and rules; do not caption every spoken word by default.
- Keep most captions to 1–3 words. Use center pops only for strong emphasis.
- Use occasional 2–5 frame flashes, whip-zoom blur, UI/Discord cards, or PNG cutaways. Do not spam meme overlays.

## Track Layout

- `V1` gameplay master
- `V2` punch-ins, angle changes, reaction crops
- `V3` memes, PNGs, UI/Discord cards, flash frames
- `V4` subtitles and kinetic text
- `V5` chapter cards
- `A1` mic and Discord dialogue
- `A2` game audio and ambience
- `A3` BGM
- `A4` impact, meme, and UI SFX
- `A5` risers and transitions

## Procedure

1. Probe source with `terminal` and `ffprobe`. Record FPS, resolution, duration, audio streams, and separate mic/Discord/game tracks.
2. Extract dialogue to 16 kHz mono with `ffmpeg`. Run `silencedetect=noise=-35dB:d=0.30`. Use local `faster_whisper` with word timestamps when available.
3. Select preset and duration cap. Mark dialogue, reactions, scares, jokes, chapter changes, and usable gameplay.
4. Trim dead air. Protect pauses before scares, punchlines, laughter, and confused reactions.
5. Build the hook first. Put title payoff or strongest reaction before 00:30.
6. Add selective captions, punch-ins, SFX, BGM, chapter cards, and audio transitions.
7. Mix dialogue foreground. Duck BGM roughly 12–18 dB under speech. Limit true peak to `-1.0 dBTP`; target roughly `-14` to `-10 LUFS` integrated.
8. Export `edit_plan.json`, `timeline.edl`, `timeline.xml`, `captions.srt`, and `captions.ass`.
9. Import XML/EDL into Premiere Pro, relink source media if prompted, then finish effects, mix, and render inside Premiere.
10. Verify source properties, XML parsing, EDL numbering, subtitle timestamps, duration, and preview sync.

## Commands

```text
ffprobe -v error -show_entries format=duration -show_entries stream=index,codec_type,width,height,r_frame_rate,channels -of json "INPUT.mp4"
ffmpeg -y -i "INPUT.mp4" -map 0:a:0 -ac 1 -ar 16000 "dialogue.wav"
ffmpeg -hide_banner -i "dialogue.wav" -af "silencedetect=noise=-35dB:d=0.30" -f null -
```

## How to Call

Premiere Pro is automatic default. The skill is available in Hermes slash autocomplete as `/editkan`.

When user sends `/editkan` with no values, ask for:

1. Source video path
2. Preset: `gameplay` (Recommended), `hyper`, or `commentary`
3. Duration: `10-15m` (Recommended), `1-3m`, `5-10m`, or `15-20m`
4. Optional output folder

Compact syntax:

```text
/editkan:path=C:\Videos\raw.mp4:preset=gameplay:durasi=10-15m
```

Supported fields: `path`, `preset`, `durasi`, optional `out`, and optional `editor=resolve`. Default editor stays `premiere`.

## Verification

- All source properties recorded.
- Edit plan contains source and kept timestamps.
- Timeline duration fits requested cap.
- EDL events are sequential and frame-aligned.
- XML parses with `xml.etree.ElementTree`.
- SRT/ASS timestamps are ordered and non-negative.
- Preview has synced audio, readable captions, no clipping, and title payoff before 00:30.

## Pitfalls

- Do not auto-delete every pause over 0.30s; comedy and horror need reaction holds.
- Do not claim exact BGM or SFX stems from one mixed stereo file.
- Do not let source peaks at 0 dBFS pass final export.
- Match XML/EDL timebase to source FPS.
- Tell user when Premiere may require media relinking.
