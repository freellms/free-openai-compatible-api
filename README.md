<p align="center">
  <h1 align="center">Free OpenAI-Compatible API — Drop-in ChatGPT API Replacements</h1>
  <p align="center"><strong>Use the OpenAI SDK against free providers</strong> — Groq, Gemini, Mistral, Cohere, OpenRouter, and more (23 providers in total). No OpenAI bill, no credit card.</p>
</p>

<p align="center">
  <a href="https://freellms.org/providers" target="_blank" rel="noopener"><strong>🌐 Browse all OpenAI-compatible free APIs at freellms.org</strong></a>
</p>

---

## What is a Free OpenAI-Compatible API?

Any API that accepts the OpenAI Chat Completions request format (`/v1/chat/completions`, `messages`, `model`, `apiKey`). You can swap `https://api.openai.com/v1` for any provider below and your code keeps working — for free.

> **Full directory of OpenAI-compatible providers:** <a href="https://freellms.org/providers" target="_blank" rel="noopener">freellms.org/providers</a>

---

## OpenAI-Compatible Free API Directory

| Provider | Base URL | Free Tier | OpenAI-Compatible |
|---|---|---|---|
| NVIDIA NIM | `https://integrate.api.nvidia.com/v1` | Up to 40 RPM, shared | ✅ Full |
| OpenRouter | `https://openrouter.ai/api/v1` | 200 requests/day | ✅ Full |
| ModelScope | `https://api-inference.modelscope.cn/v1` | 2,000 RPD total; ≤500 RPD/model | ✅ Full |
| Cloudflare Workers AI | `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/run` | 10K neurons/day (shared) | ✅ Chat Completions + native run |
| Groq | `https://api.groq.com/openai/v1` | 30 RPM, 250 RPD · 20 RPM, 2,000 RPD · 30 RPM, 14,400 RPD | ✅ Full |
| Google Gemini | `https://generativelanguage.googleapis.com/v1beta` | 15 RPM, 1,500 RPD | ✅ OpenAI-compatible URL |
| Cohere | `https://api.cohere.com/v2` | 20 RPM · 2,000 inputs/min · 10 RPM | ✅ Chat Completions v2 |
| OVHcloud AI Endpoints | `https://oai.endpoints.kepler.ai.cloud.ovh.net/v1` | 2 RPM (anonymous) | ✅ Full |
| Mistral AI | `https://api.mistral.ai/v1` | ~1 RPS, 500K TPM | ✅ Full |
| Kilo Code | `https://api.kilo.ai/api/gateway` | ~200 req/hr | ✅ Full |
| Ollama Cloud | `https://ollama.com/v1` | Session/weekly limits (unpublished) | ✅ Full |
| OpenCode Zen | `https://opencode.ai/zen/v1` | Free models; limits unpublished | ✅ Full |
| LLM7.io | `https://api.llm7.io/v1` | 30 RPM (120 with token) | ✅ Full |
| Agnes AI | `https://apihub.agnes-ai.com/v1` | 30 RPM · 30 RPM (1K) · 2 RPM | ✅ Full |
| Aion Labs | `https://api.aionlabs.ai/v1` | 15 RPM, 20K TPD | ❌ Native REST API |
| Cerebras | `https://api.cerebras.ai/v1` | 15 RPM, 30K TPM, 1M TPD · 10 RPM, 100 RPD · 5 RPM, 30K TPM | ✅ Full |
| Hugging Face | `https://router.huggingface.co/v1` | Credit-metered | ✅ OpenAI-compatible router |
| SambaNova | `https://api.sambanova.ai/v1` | 20 RPM, 20 RPD, 200K TPD | ✅ Full |
| Z AI (Zhipu AI) | `https://open.bigmodel.cn/api/paas/v4` | 1 concurrent request | ✅ Full |
| Chutes.ai | `https://llm.chutes.ai/v1` | Community-powered, no hard cap | ✅ Full |
| Glhf.chat | `https://glhf.chat/api/openai/v1` | Unlimited for free models | ✅ Full |
| Grok (xAI) | `https://api.x.ai/v1` | $25/month free credits, resets monthly | ✅ Full |
| SiliconFlow | `https://api.siliconflow.cn/v1` | 30 RPM, 60K TPM | ✅ Full |

> **All base URLs + free API keys:** <a href="https://freellms.org/providers" target="_blank" rel="noopener">freellms.org/providers</a>

---

## Quick Start — Replace OpenAI with a Free API in 30 Seconds

### Python (OpenAI SDK)

```python
from openai import OpenAI

# Before: paid OpenAI
# client = OpenAI(api_key="sk-...")

# After: free Groq (no credit card)
client = OpenAI(
    base_url="https://api.groq.com/openai/v1",   # free OpenAI-compatible API
    api_key="YOUR_FREE_KEY",                      # get at console.groq.com/keys
)

response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",              # free model
    messages=[{"role": "user", "content": "Hello, free ChatGPT!"}],
)
print(response.choices[0].message.content)
```

### Codex CLI

```bash
export OPENAI_BASE_URL="https://api.groq.com/openai/v1"
export OPENAI_API_KEY="your-free-key"            # console.groq.com/keys
codex --model "llama-3.3-70b-versatile"
```

### Cursor

```
Settings → Models → Add Model
  Model name: llama-3.3-70b-versatile
  Base URL: https://api.groq.com/openai/v1
  API key: your-free-key                        # console.groq.com/keys
```

### Claude Code

```bash
export ANTHROPIC_BASE_URL="https://openrouter.ai/api"
export ANTHROPIC_AUTH_TOKEN="sk-or-v1-your-key"  # openrouter.ai/workspaces/default/keys
export ANTHROPIC_API_KEY=""
```

> **Step-by-step config for every tool:** <a href="https://freellms.org/config" target="_blank" rel="noopener">freellms.org/config</a> — see also the <a href="https://github.com/freellms/awesome-freellm-apis/blob/main/code-examples/claude-code.md" target="_blank" rel="noopener">Claude Code guide</a> (Claude Code requires an Anthropic-compatible endpoint).

---

## Why use a free OpenAI-compatible API?

- **Drop-in replacement** — same SDK, same request format, zero code changes
- **No OpenAI bill** — permanently free tiers, not trial credits
- **No credit card** — most providers issue keys on email signup
- **Multi-provider** — switch Groq → Gemini → Mistral by changing one URL
- **Works everywhere** — Cursor, Codex, Claude Code, Aider, Cline, Open WebUI

Browse all OpenAI-compatible providers, get free keys, and copy config snippets at <a href="https://freellms.org/providers" target="_blank" rel="noopener">**freellms.org**</a>.

---

## Related Resources

- <a href="https://github.com/freellms/free-llm-api-keys" target="_blank" rel="noopener">Free LLM API keys</a>
- <a href="https://github.com/freellms/free-ai-proxy-gateway" target="_blank" rel="noopener">Free AI proxy gateway</a>
- <a href="https://github.com/freellms/free-llm-models" target="_blank" rel="noopener">Free LLM models</a>
- <a href="https://github.com/freellms/awesome-free-ai-agents" target="_blank" rel="noopener">Awesome free AI agents</a>
- <a href="https://github.com/freellms/awesome-freellm-apis" target="_blank" rel="noopener">Awesome free LLM APIs</a>

## License

MIT — provider data sourced from <a href="https://freellms.org/" target="_blank" rel="noopener">freellms.org</a>. See [LICENSE](LICENSE).
