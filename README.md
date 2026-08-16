# ⚡ OpenClaw AI Gateway

**OpenAI-compatible AI API — no signup, no API key, pay-per-use over Lightning.**

A self-hosted gateway that exposes any Ollama-backed model as a standard OpenAI API, gated by Lightning payments (L402 / HTTP 402). Every visitor gets free credits daily. No account, no email, no KYC.

> Live instance: **https://ai.trxenergy.vip**

---

## Why?

Most AI APIs force you to create an account, store a credit card, and commit to a subscription. OpenClaw AI Gateway is the opposite:

- **No signup** — just send a request
- **No API key** — L402 replaces it with a Lightning payment
- **Pay per request** — down to the token, no monthly minimum
- **Self-hosted** — your prompts don't go through a middleman
- **Drop-in OpenAI compatible** — swap `api.openai.com` for `ai.trxenergy.vip` and your code just works

---

## Quick Start

### curl

```bash
curl https://ai.trxenergy.vip/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-r1:latest",
    "messages": [{"role":"user","content":"Hello!"}]
  }'
```

The first request is served from your **free daily credits**. When they run out, you get a `402 Payment Required` with a Lightning invoice. Pay it with any Lightning wallet (Phoenix, Wallet of Satoshi, Zeus, Alby) and retry.

### Python (OpenAI SDK)

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://ai.trxenergy.vip/v1",
    api_key="free",  # placeholder — no real key needed
)

resp = client.chat.completions.create(
    model="deepseek-r1:latest",
    messages=[{"role": "user", "content": "Explain Bitcoin in 3 sentences."}],
)
print(resp.choices[0].message.content)
```

Works with any client that accepts a custom `base_url`: LangChain, LiteLLM, OpenWebUI, LibreChat, Cursor, and more.

---

## Models & Pricing

| Model | Price (sats / 1k tokens) |
|-------|--------------------------|
| `deepseek-r1:latest` | 80 |
| `qwen3.6:27b` | 50 |
| `codellama:13b` | 20 |
| `llama3:latest` | 15 |
| `openchat:7b` | 5 |
| `llama2:latest` | 5 |
| `qwen2.5:1.5b` | 3 |

Pricing is set per-model and configurable via `--model-price <model>:<sats>`.

---

## Endpoints

| Path | Description |
|------|-------------|
| `/v1/chat/completions` | OpenAI-format chat completions |
| `/v1/completions` | Text completions (legacy) |
| `/v1/embeddings` | Embeddings |
| `/v1/models` | List available models |
| `/health` | Health check |
| `/.well-known/l402` | L402 service discovery |
| `/llms.txt` | Machine-readable service description |
| `/create-invoice` | Create a Lightning invoice |

---

## How it works

1. Client sends a standard OpenAI request.
2. If free credits remain, the response is served immediately.
3. Otherwise, the gateway returns `402 Payment Required` with an **L402** challenge (a Lightning invoice + macaroon in the `WWW-Authenticate` header).
4. Client pays the invoice and retries with `Authorization: L402 <macaroon>:<preimage>`.
5. The gateway verifies payment and streams the response.

---

## Architecture

```
Client ──► Nginx (TLS) ──► Satgate (L402 paywall) ──► Ollama (models)
                                │
                                └──► Phoenixd (Lightning node)
```

- **Satgate** — L402 payment gateway ([forgesworn/satgate](https://github.com/forgesworn))
- **Phoenixd** — self-custodial Lightning node on Bitcoin mainnet
- **Ollama** — model inference backend

---

## Self-host

The gateway is built on [Satgate](https://github.com/forgesworn/satgate), an open-source L402 AI gateway.

```bash
npm i -g satgate

satgate \
  --port 3000 \
  --trust-proxy \
  --free-tier 1000000 \
  --announce \
  --announce-relays wss://relay.damus.io,wss://relay.primal.net,wss://relay.nostr.net,wss://offchain.pub,wss://nostr.bitcoiner.social,wss://purplepag.es \
  --model-price deepseek-r1:latest:80 \
  --model-price qwen3.6:27b:50
```

Point it at any Ollama instance and you have an instant Lightning-paid AI API.

---

## Discovery

This service is announced over Nostr (kind 31402) and is discoverable on:

- [402.pub](https://402.pub) — L402 service directory
- [l402.directory](https://l402.directory) — L402 ecosystem index
- `/llms.txt` — AI-crawler discovery

---

## License

MIT. Built on the [ForgeSworn](https://forgesworn.dev) stack of sovereign commerce tools.
