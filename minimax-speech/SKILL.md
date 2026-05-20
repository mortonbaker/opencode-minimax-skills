---
name: minimax-speech
description: Synthesize speech from text using MiniMax's TTS API. Supports 30+ voices, speed control, and streaming playback.
---

## When to Use

Use this when the user wants to convert text to speech. Perfect for:
- Audio content creation
- Narration
- Voice applications
- Streaming audio synthesis

## How to Use

### Basic TTS

```bash
mmx speech synthesize --text "<text>" --out <output.mp3>
```

### With Voice Selection

```bash
mmx speech synthesize --text "<text>" --voice <voice_id> --out <output.mp3>
```

### Speed Control

```bash
mmx speech synthesize --text "<text>" --speed <1.0-2.0> --out <output.mp3>
```

### Streaming (no file)

```bash
mmx speech synthesize --text "<text>" --stream | <player>
```

## Options

| Flag | Description | Example |
|------|-------------|---------|
| `--text <text>` | Text to synthesize (required) | "Hello world" |
| `--out <path>` | Output file path | "hello.mp3" |
| `--voice <id>` | Voice ID | "English_magnetic_voiced_man" |
| `--speed <rate>` | Playback speed (0.5-2.0) | "1.2" |
| `--stream` | Stream to stdout | for piping to player |
| `--text-file <path>` | Read text from file | "script.txt" |

## Available Voices

List all voices:

```bash
mmx speech voices
```

Common voice categories:
- English voices (various accents and styles)
- Chinese voices
- Musical/ singing voices

## Tips

- For long text, consider using `--text-file` with a file
- Use streaming for real-time applications
- Some voices support singing - try musical voice IDs
