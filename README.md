# OpenCode + MiniMax Skills

OpenCode [agent skills](https://opencode.ai/docs/skills) that wrap the [MiniMax CLI (mmx-cli)](https://github.com/MiniMax-AI/cli) for full-stack AI generation: text, images, video, speech, music, vision, and search.

## Philosophy

**Use the wheel, don't reinvent it.**

mmx-cli is battle-tested, handles auth, polling with backoff, retries, dual-region (global/CN), and file downloads. We don't duplicate that logic. We just wrap it in SKILL.md so OpenCode can invoke it deterministically.

```
OpenCode (model) → SKILL.md (instruction) → mmx-cli (harness) → MiniMax API
```

The model calls a skill. The skill tells OpenCode to run a shell command. mmx-cli handles the async polling loop, retries, and file management. Same result every time.

## Why Not Roll Our Own Harness?

mmx-cli already implements the deterministic state machine pattern:

1. POST to API → get task_id
2. Poll until status == Success|Fail
3. Resolve file_id → download_url
4. Download to disk → return path

That's exactly how Anthropic, OpenAI, and Google handle async operations. We don't need to reimplement it.

## Skills

| Skill | Wraps | What it does |
|-------|-------|--------------|
| `minimax-text` | `mmx text chat` | Chat with MiniMax models |
| `minimax-image` | `mmx image generate` | Text-to-image, image-to-image |
| `minimax-video` | `mmx video generate` | Text-to-video, image-to-video |
| `minimax-speech` | `mmx speech synthesize` | Text-to-speech |
| `minimax-music` | `mmx music generate` | Text-to-music, covers |
| `minimax-vision` | `mmx vision` | Image understanding |
| `minimax-search` | `mmx search` | Web search |

## Installation

### 1. Install mmx-cli

```bash
npm install -g mmx-cli
```

### 2. Authenticate

```bash
mmx auth login
# Or with API key:
mmx auth login --api-key sk-xxxxx
```

### 3. Install Skills

Copy or symlink the skill folders to your OpenCode skills directory:

```bash
# Clone this repo
git clone https://github.com/mortonbaker/opencode-minimax-skills.git

# Copy skills to OpenCode
cp -r minimax-* ~/.claude/skills/
```

Or create them manually by copying the `SKILL.md` files from this repo.

## Usage

Once installed, OpenCode automatically discovers the skills. The model can invoke them:

```
The user wants an image of a cat in a spacesuit.
→ calls skill: minimax-image
→ skill tells model to run: mmx image generate --prompt "A cat in a spacesuit" --aspect-ratio 3:4
→ mmx-cli handles everything else
→ returns local file path
```

## How It Works

### Deterministic Flow (Example: Video)

```
1. Skill tells OpenCode: run "mmx video generate --prompt X --first-frame Y"
2. mmx-cli: POST /v1/video_generation → task_id
3. mmx-cli: poll /v1/query/video_generation until status=Success
4. mmx-cli: GET /v1/files/retrieve?file_id=xxx → download_url
5. mmx-cli: download to temp → print path
6. OpenCode receives path → presents to user
```

No LLM judgment in the loop. Same input → same output every time.

### Async Mode

For long-running tasks, use `--async` to return immediately:

```bash
mmx video generate --prompt "..." --first-frame ... --async
# Returns: { taskId: "123" }
```

Check status later:

```bash
mmx video task get --task-id 123
```

## Project Structure

```
opencode-minimax-skills/
├── minimax-image/SKILL.md
├── minimax-video/SKILL.md
├── minimax-speech/SKILL.md
├── minimax-music/SKILL.md
├── minimax-vision/SKILL.md
├── minimax-search/SKILL.md
└── minimax-text/SKILL.md
```

Each skill folder maps to OpenCode's skill discovery:
- `~/.claude/skills/<name>/SKILL.md`
- `.claude/skills/<name>/SKILL.md` (project-local)

## Updating

When mmx-cli adds new features, update the corresponding SKILL.md. The skill files here are versioned alongside mmx-cli releases.

Check mmx-cli releases: https://github.com/MiniMax-AI/cli/releases

## Comparison to OpenHarness

[OpenHarness](https://github.com/HKUDS/OpenHarness) is a full Python agent harness with 43 tools, memory, permissions, and swarm coordination. This project is different:

| | OpenHarness | This Project |
|---|---|---|
| Language | Python | SKILL.md + mmx-cli |
| Scope | Full agent loop | OpenCode skill wrapper |
| Customization | High (own tools/hooks) | Low (use mmx-cli as-is) |
| Maintenance | Significant | Minimal |
| Model | Any | Any (via OpenCode) |

OpenHarness is for teams building custom agents. This is for OpenCode users who want MiniMax capabilities with minimal setup.

## License

MIT - do whatever you want with these SKILL.md files.

## Contributing

PRs welcome if mmx-cli adds features that need new skill documentation.
