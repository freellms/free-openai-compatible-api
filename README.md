<p align="center">
  <h1 align="center">Free OpenAI-Compatible API — Drop-in ChatGPT API Replacements</h1>
  <p align="center"><strong>Use the OpenAI SDK against free providers</strong> — Groq, Gemini, Mistral, Cohere, OpenRouter, and more (29 providers in total). No OpenAI bill, no credit card.</p>
</p>

<p align="center">
  <a href="https://freellms.org/providers/" target="_blank" rel="noopener"><strong>🌐 Browse all OpenAI-compatible free APIs at freellms.org</strong></a>
</p>

---

## What is a Free OpenAI-Compatible API?

Any API that accepts the OpenAI Chat Completions request format (`/v1/chat/completions`, `messages`, `model`, `apiKey`). You can swap `https://api.openai.com/v1` for any provider below and your code keeps working — for free.

> **Full directory of OpenAI-compatible providers:** <a href="https://freellms.org/providers/" target="_blank" rel="noopener">freellms.org/providers</a>

---

## OpenAI-Compatible Free API Directory

| Provider | Base URL | Free Tier | OpenAI-Compatible |
|---|---|---|---|
| Groq | `https://api.groq.com/openai/v1` | 30 RPM, 14,400 RPD | ✅ Full |
| Google Gemini | `https://generativelanguage.googleapis.com/v1beta` | 15 RPM, 1,500 RPD | ✅ Full |
| Mistral AI | `https://api.mistral.ai/v1` | Free tier | ✅ Full |
| Cohere | `https://api.cohere.com/v2` | 20 RPM | ✅ Full |
| OpenRouter | `https://openrouter.ai/api/v1` | 1K RPD | ✅ Full |
| NVIDIA NIM | `https://integrate.api.nvidia.com/v1` | Free tier | ✅ Full |
| GitHub Models | `https://models.github.ai/inference` | Free tier | ✅ Full |
| Cloudflare Workers AI | `https://api.cloudflare.com/client/v4/accounts/{id}/ai/run` | 10K neurons/day | ✅ Full |
| Cerebras | `https://api.cerebras.ai/v1` | 5 RPM | ✅ Full |
| Hugging Face | `https://router.huggingface.co/v1` | Free tier | ✅ Full |
| SambaNova | `https://api.sambanova.ai/v1` | 20 RPM | ✅ Full |
| LLM7.io | `https://api.llm7.io/v1` | 30 RPM | ✅ Full |
| Z AI (Zhipu) | `https://open.bigmodel.cn/api/paas/v4` | Free tier | ✅ Full |
| DeepSeek | `https://api.deepseek.com/v1` | Free tier | ✅ Full |

> **All base URLs + free API keys:** <a href="https://freellms.org/providers/" target="_blank" rel="noopener">freellms.org/providers</a>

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

> **Step-by-step config for every tool:** <a href="https://freellms.org/config/" target="_blank" rel="noopener">freellms.org/config</a> — see also the <a href="https://github.com/freellms/awesome-freellm-apis/blob/main/code-examples/claude-code.md" target="_blank" rel="noopener">Claude Code guide</a> (Claude Code requires an Anthropic-compatible endpoint).

---

## Why use a free OpenAI-compatible API?

- **Drop-in replacement** — same SDK, same request format, zero code changes
- **No OpenAI bill** — permanently free tiers, not trial credits
- **No credit card** — most providers issue keys on email signup
- **Multi-provider** — switch Groq → Gemini → Mistral by changing one URL
- **Works everywhere** — Cursor, Codex, Claude Code, Aider, Cline, Open WebUI

Browse all OpenAI-compatible providers, get free keys, and copy config snippets at <a href="https://freellms.org/providers/" target="_blank" rel="noopener">**freellms.org**</a>.

---

## Related Resources

- <a href="https://github.com/freellms/free-llm-api-keys" target="_blank" rel="noopener">Free LLM API keys</a>
- <a href="https://github.com/freellms/free-ai-proxy-gateway" target="_blank" rel="noopener">Free AI proxy gateway</a>
- <a href="https://github.com/freellms/free-llm-models" target="_blank" rel="noopener">Free LLM models</a>
- <a href="https://github.com/freellms/awesome-free-ai-agents" target="_blank" rel="noopener">Awesome free AI agents</a>
- <a href="https://github.com/freellms/awesome-freellm-apis" target="_blank" rel="noopener">Awesome free LLM APIs</a>

## License

MIT — provider data sourced from <a href="https://freellms.org/" target="_blank" rel="noopener">freellms.org</a>, updated daily. See [LICENSE](LICENSE).