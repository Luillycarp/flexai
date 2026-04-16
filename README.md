# FlexAI — Universal AI Client

A fast, flexible web client that connects to **any OpenAI-compatible API endpoint**. Built as a single `index.html` — no build tools, no dependencies, runs anywhere.

🌐 **Live app:** https://luillycarp.github.io/flexai

## Features

- **Universal endpoint** — connect to any OpenAI-compatible API (HF Spaces, Groq, OpenRouter, Ollama, OpenAI, DeepSeek, etc.)
- **Streaming support** — real-time token-by-token responses
- **Multiple conversations** — manage and switch between chat sessions
- **Full parameter control** — temperature, max tokens, context window size
- **System prompt panel** — custom instructions per session
- **Preset endpoints** — one-click config for popular providers
- **Dark/Light mode** — auto-detects system preference
- **Keyboard shortcuts** — `Enter` to send, `Ctrl+K` to clear chat

## Quick Start

1. Open https://luillycarp.github.io/flexai
2. Click the **☰** icon or the sidebar panel
3. Enter your endpoint URL (e.g. your HF Space URL + `/v1`)
4. Set your model ID and API key (if required)
5. Click **Guardar y conectar** — done!

## Preset Endpoints

| Preset | URL | Notes |
|--------|-----|-------|
| HF Space | `https://your-space.hf.space/v1` | Your Hugging Face Space |
| Groq | `https://api.groq.com/openai/v1` | Very fast inference |
| OpenRouter | `https://openrouter.ai/api/v1` | 100+ models, free tier |
| Localhost | `http://localhost:11434/v1` | Ollama local |
| OpenAI | `https://api.openai.com/v1` | GPT models |
| DeepSeek | `https://api.deepseek.com/v1` | Cheap & capable |

## Keyboard Shortcuts

- `Enter` — Send message
- `Shift+Enter` — New line
- `Ctrl+K` — Clear current chat
- `Escape` — Close system prompt panel

## Tech

Pure HTML/CSS/JS. No frameworks, no bundler. ~45KB total.
