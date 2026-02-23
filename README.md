# 💬 LobeChat + Crazyrouter

> Deploy LobeChat with 300+ AI models via Crazyrouter.

## 🐳 Docker
```bash
docker run -d -p 3210:3210 \
  -e OPENAI_API_KEY=sk-your-crazyrouter-key \
  -e OPENAI_PROXY_URL=https://crazyrouter.com/v1 \
  lobehub/lobe-chat
```

## ⚙️ Manual Config
Settings → Language Model → OpenAI:
- API Key: `sk-your-crazyrouter-key`
- API Proxy: `https://crazyrouter.com/v1`

## 🔗 [Crazyrouter](https://crazyrouter.com?ref=github) | [LobeChat](https://github.com/lobehub/lobe-chat)
## 📄 License: MIT
