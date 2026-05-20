---
name: minimax-image
description: Generate images from text prompts using MiniMax's image-01 model. Supports aspect ratios, batch generation, and image-to-image transformations.
---

## When to Use

Use this when the user wants to create images from text descriptions. Supports:
- Text-to-image generation
- Image-to-image transformations  
- Multiple aspect ratios (1:1, 16:9, 3:2, 4:3, 2:3, 3:4, 9:16, 21:9)
- Batch generation (up to 9 images per request)

## How to Use

Run the following command:

```bash
mmx image generate --prompt "<description>" --aspect-ratio <ratio> --n <count>
```

## Options

| Flag | Description | Example |
|------|-------------|---------|
| `--prompt <text>` | Image description (required) | "A sunset over mountains" |
| `--aspect-ratio <ratio>` | Image aspect ratio | "3:4", "16:9", "1:1" |
| `--n <count>` | Number of images (1-9) | "3" |
| `--out-dir <path>` | Output directory | "./generated" |
| `--model <model>` | Model to use | "image-01" (default) |

## Image-to-Image

To transform an existing image:

```bash
mmx image generate --prompt "<description>" --image <path-or-url>
```

## Output

The command returns local file paths to downloaded images. These paths can be used in subsequent prompts or shared with the user.

## Tips

- Be specific in prompts for best results
- Use aspect ratio flags to control composition
- For consistent character/subject, use subject_reference (image-to-image mode)
