---
name: minimax-video
description: Generate videos from text or images using MiniMax Hailuo. Supports text-to-video, image-to-video, start-end frame interpolation, and subject-consistent video generation.
---

## When to Use

Use this when the user wants to create video content. Supports multiple modes:
- **T2V**: Text-to-video from prompt alone
- **I2V**: Image-to-video (provide first frame image)
- **SEF**: Start-end frame interpolation (provide first and last frame)
- **S2V**: Subject-consistent video (provide subject reference image)

## How to Use

### Text-to-Video

```bash
mmx video generate --prompt "<description>"
```

### Image-to-Video (I2V)

```bash
mmx video generate --prompt "<description>" --first-frame <path-or-url>
```

### Start-End Frame Interpolation

```bash
mmx video generate --prompt "<description>" --first-frame <path> --last-frame <path>
```

### Subject-Consistent Video

```bash
mmx video generate --prompt "<description>" --subject-image <path-or-url>
```

## Options

| Flag | Description | Example |
|------|-------------|---------|
| `--prompt <text>` | Video description (required) | "A man waving" |
| `--first-frame <path>` | First frame image or URL | "start.jpg" |
| `--last-frame <path>` | Last frame image (SEF mode) | "end.jpg" |
| `--subject-image <path>` | Subject reference image | "character.jpg" |
| `--model <model>` | Model to use | "MiniMax-Hailuo-2.3", "MiniMax-Hailuo-2.3-Fast" |
| `--duration <seconds>` | Video length | "6" or "10" |
| `--resolution <res>` | Resolution | "768P", "1080P" |
| `--download <path>` | Save directly to file | "output.mp4" |
| `--no-wait` / `--async` | Don't poll, return task ID immediately | for agent use |

## Models

| Model | Mode | Speed |
|-------|------|-------|
| `MiniMax-Hailuo-2.3` | T2V, I2V | Standard |
| `MiniMax-Hailuo-2.3-Fast` | I2V only | Fast |
| `MiniMax-Hailuo-02` | T2V, I2V, SEF | Standard |
| `S2V-01` | S2V (subject) | Standard |

## Async Mode (for agents)

Use `--async` to get task ID immediately without waiting:

```bash
mmx video generate --prompt "<description>" --first-frame <image> --async
# Returns: { taskId: "123456" }
```

Check status later with:

```bash
mmx video task get --task-id <id>
```

## Output

By default, waits for completion, downloads to temp location, and returns the file path.
