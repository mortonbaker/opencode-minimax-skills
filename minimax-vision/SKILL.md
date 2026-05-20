---
name: minimax-vision
description: Analyze and understand images using MiniMax's vision API. Can describe images, answer questions about visual content, and extract information.
---

## When to Use

Use this when the user wants to:
- Understand what's in an image
- Extract information from photos/diagrams
- Ask questions about visual content
- Describe images for accessibility

## How to Use

### Describe an Image

```bash
mmx vision <path-or-url>
```

### With Custom Prompt

```bash
mmx vision describe --image <path-or-url> --prompt "<question>"
```

### Using a File ID

```bash
mmx vision describe --file-id <id>
```

## Options

| Flag | Description | Example |
|------|-------------|---------|
| `--image <path>` | Image file or URL | "photo.jpg" |
| `--prompt <text>` | Question about image | "What breed is this dog?" |
| `--file-id <id>` | Previously uploaded file ID | |

## Examples

### Describe a photo

```bash
mmx vision describe --image https://example.com/photo.jpg --prompt "Describe this image"
```

### Identify objects

```bash
mmx vision photo.jpg
```

### Extract text from screenshot

```bash
mmx vision screenshot.png --prompt "Extract all text from this screenshot"
```

## Tips

- Can handle both local files and URLs
- Works with screenshots, photos, diagrams
- Good for extracting structured data from images
- Combine with other tools: analyze image, then use description to generate video
