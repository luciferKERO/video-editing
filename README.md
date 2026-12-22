<div align="center">

# Gameplay Video Editing

### Fast, personality-led editing workflow for gaming videos

[![Premiere Pro](https://img.shields.io/badge/Editor-Premiere%20Pro%202026-9999FF?style=for-the-badge&logo=adobepremierepro&logoColor=white)](https://www.adobe.com/products/premiere.html)
[![FFmpeg](https://img.shields.io/badge/Media-FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)](https://ffmpeg.org/)
[![Whisper](https://img.shields.io/badge/Transcription-Whisper-412991?style=for-the-badge)](https://github.com/SYSTRAN/faster-whisper)
[![Windows](https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)

<p>
A practical editing system for gameplay, multiplayer banter, horror reactions,
selective captions, audio ducking, and Premiere Pro timeline preparation.
</p>

</div>

---

## What This Is

A repeatable editing workflow built for raw gaming footage. It turns long recordings into tighter YouTube videos or short highlights without flattening reactions, jokes, tension, or crew chemistry.

Inspired by analysis of fast-paced Roblox gaming entertainment editing, especially Bloom / `@blccm`:

- Strong premise or reaction in the first `19–30s`
- Optional lobby banter before main gameplay
- Hard cuts around jokes, reactions, and escalation
- Selective captions instead of subtitles on every spoken word
- Controlled BGM, impact SFX, zooms, and visual punch-ins

> This project defines an editing workflow. It does not claim to control Premiere Pro automatically yet.

## Three Pacing Presets

| Preset | Best for | Cut rate | Average shot | Silence rule |
|:--|:--|--:|--:|:--|
| `hyper` | Chaotic montage, competitive highlights | `50–60/min` | `1.0–1.15s` | Trim silence over `0.30s` |
| `gameplay` | Funny gameplay and Discord banter | `38–48/min` | `1.25–1.55s` | Trim silence over `0.50s` |
| `commentary` | Horror, story, atmosphere | `24–36/min` | `1.65–2.45s` | Trim silence over `0.80s` |

`gameplay` is default. Silence rules produce review candidates, not blind cuts. Keep pauses before scares, punchlines, laughter, and confused reactions.

## Quick Command Format

Short syntax for future automation or manual workflow requests:

```text
/editkan:path=C:\Videos\raw.mp4:preset=gameplay:durasi=10-15m
```

Available presets:

```text
preset=hyper
preset=gameplay
preset=commentary
```

Available duration caps:

```text
1-3m   5-10m   10-15m   15-20m
```

Premiere Pro is default editor. Optional output folder:

```text
/editkan:path=C:\Videos\gameplay.mp4:preset=gameplay:durasi=10-15m:out=C:\Videos\hasil
```

## Workflow

```text
Raw footage
    ↓
Probe FPS, resolution, duration, and audio streams
    ↓
Extract dialogue + detect silence
    ↓
Select pacing preset and duration cap
    ↓
Mark hook, banter, reactions, jokes, scares, and chapter changes
    ↓
Remove traversal, loading, menus, and empty waits
    ↓
Build Premiere Pro timeline
    ↓
Add selective captions, punch-ins, SFX, BGM, and chapter cards
    ↓
Check loudness, sync, caption readability, and final duration
```

## Premiere Pro Timeline Layout

| Track | Content |
|:--|:--|
| `V1` | Master gameplay |
| `V2` | Punch-ins, crops, reaction angles |
| `V3` | Memes, PNGs, UI cards, flash frames |
| `V4` | Captions and kinetic text |
| `V5` | Chapter cards |
| `A1` | Mic and Discord dialogue |
| `A2` | Game audio and ambience |
| `A3` | BGM |
| `A4` | Impact, meme, and UI SFX |
| `A5` | Risers and transitions |

## Visual Rules

### Captions

- Use captions for punchlines, screams, overlapping banter, and important rules.
- Keep most captions to `1–3 words` per beat.
- Place regular captions lower-center.
- Use bold rounded sans-serif with dark outline or shadow.
- Use center-screen kinetic text only for strong emphasis.

### Speaker Colors

| Speaker | Color |
|:--|:--|
| Bloom / narrator | White |
| Divided | Purple |
| Lotte / Fade | Green |
| Issaram | Red |
| Dyso | Orange |
| Sketch / Spwb | Yellow |

Confirm speaker identity before applying colors. Color is a readability aid, not decoration.

### Motion Accents

Use sparingly:

- `1.2x–1.5x` digital punch-ins
- Whip-zoom blur for sudden reactions
- `2–5` frame cream-paper or black-starfield flashes
- Tilted YouTube / Discord cards in intros
- Short chapter cards during game or mode changes

Do not cover gameplay with constant memes or effects.

## Audio Rules

- Dialogue stays foreground.
- Duck BGM about `12–18 dB` under dialogue when separate stems exist.
- Hard-cut BGM before deliberate punchlines or scares.
- Target roughly `-14` to `-10 LUFS` integrated.
- Keep final true peak at or below `-1.0 dBTP`.
- Never treat a mixed stereo track as proof of exact BGM or SFX stems.

## Expected Deliverables

```text
edit_plan.json   Source timestamps, kept segments, preset, duration
 timeline.xml     Premiere Pro import timeline
 timeline.edl     CMX 3600 edit decision list
 captions.srt     Standard subtitles
 captions.ass     Styled subtitles
```

## Basic Tools

```bash
ffprobe -v error \
  -show_entries format=duration \
  -show_entries stream=index,codec_type,width,height,r_frame_rate,channels \
  -of json "INPUT.mp4"
```

```bash
ffmpeg -y -i "INPUT.mp4" \
  -map 0:a:0 -ac 1 -ar 16000 "dialogue.wav"
```

```bash
ffmpeg -hide_banner -i "dialogue.wav" \
  -af "silencedetect=noise=-35dB:d=0.30" -f null -
```

## Current Status

- [x] Three pacing presets defined
- [x] Premiere Pro track architecture defined
- [x] Caption, audio, hook, and cut rules defined
- [x] Compact `/editkan` syntax documented
- [ ] Premiere Pro direct automation
- [ ] Interactive dropdown form for `/editkan`
- [ ] Automatic XML/EDL generator
- [ ] Local Whisper batch pipeline

## License

No license selected yet. Add one before public reuse or redistribution.

<div align="center">

Made for tighter cuts, louder reactions, and better stories.

</div>
