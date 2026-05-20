---
name: minimax-search
description: Search the web using MiniMax's search API. Returns search results with snippets and sources for current information.
---

## When to Use

Use this when the user needs:
- Current information from the web
- Answers to factual questions
- Research on topics
- News and updates

## How to Use

### Basic Search

```bash
mmx search "<query>"
```

### With More Options

```bash
mmx search query --q "<query>" --output json
```

## Options

| Flag | Description | Example |
|------|-------------|---------|
| `--q <query>` | Search query | "Latest AI news" |
| `--output <format>` | Output format | "json", "text" |

## Examples

```bash
# Simple search
mmx search "MiniMax AI latest news"

# JSON output for parsing
mmx search query --q "weather today" --output json
```

## Output

Returns search results with:
- Title
- URL/Source
- Snippet/preview
- Formatting appropriate to output type

## Tips

- Good for factual queries requiring current information
- Can be combined with other tools: search for context, then generate content
