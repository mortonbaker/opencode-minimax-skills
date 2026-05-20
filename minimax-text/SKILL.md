---
name: minimax-text
description: Chat with MiniMax models using text. Supports streaming, system prompts, JSON output, and multi-turn conversations.
---

## When to Use

Use this when the user wants to:
- Chat with AI models
- Generate text content
- Get explanations or help
- Have multi-turn conversations

## How to Use

### Basic Chat

```bash
mmx text chat --message "<text>"
```

### Streaming Response

```bash
mmx text chat --message "<text>" --stream
```

### With System Prompt

```bash
mmx text chat --system "<instructions>" --message "<text>"
```

### Multi-Turn

```bash
mmx text chat --message "<first>" --message "<second>" --message "<third>"
```

### JSON Output

```bash
mmx text chat --message "<text>" --output json
```

## Options

| Flag | Description | Example |
|------|-------------|---------|
| `--message <text>` | Message to send (can repeat for multi-turn) | "Hello" |
| `--model <model>` | Model to use | "MiniMax-M2.7-highspeed" |
| `--system <text>` | System prompt | "You are a helpful assistant" |
| `--stream` | Stream response | real-time output |
| `--output <format>` | Output format | "json", "text" |
| `--messages-file <path>` | Load messages from JSON file | "chat.json" |

## Available Models

| Model | Description |
|-------|-------------|
| `MiniMax-M2.7` | Most capable, slower |
| `MiniMax-M2.7-highspeed` | Fast version |
| `MiniMax-M2.5` | Balanced |
| `MiniMax-M2` | Previous generation |

## Examples

### Code generation

```bash
mmx text chat --system "You are a coding assistant" --message "Write a Python function"
```

### JSON response

```bash
mmx text chat --message "Return a JSON object with name and age" --output json
```

## Tips

- Use `--stream` for real-time feedback on long responses
- System prompts set behavior context
- Multi-turn via repeated `--message` flags
- JSON output useful for structured data extraction
