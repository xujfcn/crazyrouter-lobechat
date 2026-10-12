# 💬 LobeChat + Crazyrouter Setup Guide

> Deploy LobeChat with available AI models via Crazyrouter.

[Crazyrouter](https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community) — One API key for compatible models.

## Current prices

[Current model prices](https://crazyrouter.com/en/pricing). Rates depend on the model, account group and billing unit; there is no universal discount. Check input, output, cache and task charges before use.

## ⚡ Quick Start

### Docker (Recommended)
```bash
docker run -d \
  --name lobechat \
  -p 3210:3210 \
  -e OPENAI_API_KEY=sk-your-crazyrouter-key \
  -e OPENAI_PROXY_URL=https://crazyrouter.com/v1 \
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
      - OPENAI_PROXY_URL=https://crazyrouter.com/v1
    restart: unless-stopped
```

### Manual Configuration
1. Open LobeChat → **Settings** → **Language Model**
2. Select **OpenAI**
3. Set:
   - **API Key**: `sk-your-crazyrouter-key`
   - **API Proxy URL**: `https://crazyrouter.com/v1`
4. Add custom models: `claude-sonnet-4-6`, `claude-opus-4-8`

## 🎯 Recommended Models

| Use Case | Model | Why |
|----------|-------|-----|
| Daily chat | `claude-sonnet-4-6` | Best quality/price |
| Complex tasks | `claude-opus-4-6` | Most capable |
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
- 🌐 [Crazyrouter](https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community)
- 💬 [LobeChat](https://github.com/lobehub/lobe-chat)
- 💬 [Telegram](https://t.me/crzrouter)

## 📄 License
MIT
