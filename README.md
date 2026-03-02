# 💬 LobeChat + Crazyrouter Setup Guide

> Deploy LobeChat with 300+ AI models via Crazyrouter — Save 45% on API costs.

[Crazyrouter](https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community?ref=github) — One API key for all AI models.

## 💰 Price Comparison

| Model | Official (In/Out per 1M tokens) | Crazyrouter | Savings |
|-------|--------------------------------|-------------|---------|
| Claude Opus 4 | $15 / $75 | $8.25 / $41.25 | **45%** |
| Claude Sonnet 4 | $3 / $15 | $1.65 / $8.25 | **45%** |
| GPT-4o | $2.50 / $10 | $1.38 / $5.50 | **45%** |

## ⚡ Quick Start

### Docker (Recommended)
```bash
docker run -d \
  --name lobechat \
  -p 3210:3210 \
  -e OPENAI_API_KEY=sk-your-crazyrouter-key \
  -e OPENAI_PROXY_URL=https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community/v1 \
  lobehub/lobe-chat
```

Then visit `http://localhost:3210`.

### Docker Compose
```yaml
version: "3.8"
services:
  lobechat:
    image: lobehub/lobe-chat
    ports:
      - "3210:3210"
    environment:
      - OPENAI_API_KEY=sk-your-crazyrouter-key
      - OPENAI_PROXY_URL=https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community/v1
    restart: unless-stopped
```

### Manual Configuration
1. Open LobeChat → **Settings** → **Language Model**
2. Select **OpenAI**
3. Set:
   - **API Key**: `sk-your-crazyrouter-key`
   - **API Proxy URL**: `https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community/v1`
4. Add custom models: `claude-sonnet-4-20250514`, `claude-opus-4-20250514`

## 🎯 Recommended Models

| Use Case | Model | Why |
|----------|-------|-----|
| Daily chat | `claude-sonnet-4` | Best quality/price |
| Complex tasks | `claude-opus-4` | Most capable |
| Quick answers | `gpt-4o-mini` | Fast and cheap |
| Long context | `gemini-2.5-pro` | 1M token window |

## ✨ LobeChat Features with Crazyrouter

- ✅ Multi-model switching in one interface
- ✅ Plugin ecosystem (web browsing, code execution)
- ✅ Knowledge base / RAG
- ✅ Image generation (DALL-E via Crazyrouter)
- ✅ TTS / STT
- ✅ Mobile responsive

## ❓ FAQ

**Q: Does LobeChat work with Crazyrouter?**
A: Yes, fully compatible via OpenAI proxy URL.

**Q: Can I use Claude in LobeChat?**
A: Yes! Add Claude model IDs as custom models.

**Q: How to update?**
A: `docker pull lobehub/lobe-chat && docker compose up -d`

## 🔗 Links
- 🌐 [Crazyrouter](https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community?ref=github)
- 💬 [LobeChat](https://github.com/lobehub/lobe-chat)
- 💬 [Telegram](https://t.me/crzrouter)

## 📄 License
MIT

