---
name: minimax-music
description: Generate music from text prompts using MiniMax's music generation API. Supports lyrics, instrumental mode, auto-lyrics generation, and cover songs from reference audio.
---

## When to Use

Use this when the user wants to create music tracks:
- Background music for videos
- Song creation with lyrics
- Instrumental tracks
- Cover versions of existing songs

## How to Use

### Basic Music Generation

```bash
mmx music generate --prompt "<description>" --out <output.mp3>
```

### With Lyrics

```bash
mmx music generate --prompt "<description>" --lyrics "<lyrics>" --out <output.mp3>
```

### Auto-Generate Lyrics

```bash
mmx music generate --prompt "<description>" --lyrics-optimizer --out <output.mp3>
```

### Instrumental (No Vocals)

```bash
mmx music generate --prompt "<description>" --instrumental --out <output.mp3>
```

### Cover Version

```bash
mmx music cover --prompt "<description>" --audio-file <source.mp3> --out <cover.mp3>
```

## Options

| Flag | Description | Example |
|------|-------------|---------|
| `--prompt <text>` | Music description (required) | "Upbeat pop, sunny day" |
| `--lyrics <text>` | Song lyrics | "[verse] La da dee..." |
| `--lyrics-optimizer` | Auto-generate lyrics from prompt | |
| `--instrumental` | No vocals, instrumental only | |
| `--out <path>` | Output file path | "song.mp3" |
| `--audio-file <path>` | Reference audio for cover | "original.mp3" |
| `--audio <url>` | Reference audio URL for cover | |

## Lyrics Format

Use bracket notation for sections:
- `[verse]`, `[chorus]`, `[bridge]`, `[intro]`, `[outro]`
- `[verse] La la la`
- `[chorus] This is the chorus`

## Tips

- Be specific about genre, mood, and tempo in prompt
- Include instrumentation details: "piano, guitar"
- Emotional descriptors help quality: "melancholic", "uplifting"
- Covers work best with clear audio source
