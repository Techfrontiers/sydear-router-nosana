# SYDEAR Router Gateway on Nosana

Nosana provider prototype for a self-hosted AI gateway, built for the
Decentralize AI Hackathon Round 2 (HackerNoon x Nosana x Arweave x MEXC).

## What it is

The gateway routes chat requests by `provider/model` naming. Nosana's
hosted inference API is OpenAI-compatible, so the gateway gains a
decentralized-GPU provider by changing the base URL and key, reading the
live model list (never hardcoding a model id), and billing per token
against credits.

Every routed request produces a receipt: gateway request id, timestamp,
provider, model, prompt and completion tokens, cost estimate from the
model's own pricing, plus Nosana's own record (requestId, costNano,
status) fetched from the usage API, so anyone can verify a receipt
against the provider's ledger.

## Files

- `nosana_provider.py` — provider module (stdlib only). Model addressed
  as `nosana/<model-id>`. No key is stored anywhere; the key is passed
  in by the caller.
- `mock_nosana.py` — localhost mock of the three endpoints, with the
  same error shapes (401 `invalid_api_key`, 402 `insufficient_credits`,
  404 `model_not_found`).
- `test_nosana_provider.py` — 10 offline checks against the mock server.
- `LICENSE` — MIT License (applies to this plugin repository only).

## Reproduce (offline)

No API key and no GPU spend required:

```bash
python3 test_nosana_provider.py
```

Expected output: `10/10 PASS` (exit code `0`).

To point the same plugin at any OpenAI-compatible Nosana endpoint (hosted
Inference API or a self-hosted GPU deployment), pass its `/v1` base URL:

```python
import nosana_provider as np

models = np.list_models(base_url="https://<your-nosana-endpoint>/v1", api_key=API_KEY)
resp = np.chat(
    base_url="https://<your-nosana-endpoint>/v1",
    api_key=API_KEY,
    model="llama3.2:3b",
    messages=[{"role": "user", "content": "Say CODEX-OK and nothing else."}],
)
receipt = np.make_receipt(np.new_request_id(), "llama3.2:3b", pricing=None, completion_data=resp)
```

## Live Verification

Two distinct Nosana paths were tested with this exact plugin module:

### 1. Hosted Inference API (`https://inference.nosana.com/v1`) — Blocked

- **2026-11-01 & 2026-12-07:** `GET /v1/models` returned `200 OK` with 2
  models served (`qwen/qwen3.8-27b` for chat, `nvidia/nemotron-3-embed-1b`
  for embeddings). The served list changes with GPU availability.
- Live chat requests returned `402 insufficient_credits` even with a
  5-token output cap on a key with empty usage history — including after
  claiming the $70 hackathon participant credit on 2026-12-07, because
  those credits are scoped to **GPU Deployments only**, not the hosted
  Inference API.

### 2. Self-hosted Ollama on Nosana GPU Deploy — Verified (2026-12-07)

By changing only the `base_url` to a self-hosted OpenAI-compatible Ollama
deployment running on a rented Nosana GPU:

- **Credits claimed:** `$70.00` (Deploy-only) → **`$69.71` remaining**
  after deploy and test (~`$0.29` spent)
- **Hardware & plan:** RTX 3060, `$0.05/hour`, 1 replica, Stateful
- **App ID:** `DbpSgdKGyJkie4Jpy3HEQLzLroMnsUtWSMVBRodD2uDW`
- **Deployment URL:** `https://deploy.nosana.com/deployments/DbpSgdKGyJkie4Jpy3HEQLzLroMnsUtWSMVBRodD2uDW`
  *(stopped after verification to avoid idle spend; returns 404 when
  checked on 2026-12-25)*
- **Model:** `llama3.2:3b` (3.2B, Q4_K_M, ~2 GB)
- **Image workaround:** The default Ollama template image (`ollama:0.40.2`)
  returned HTTP 500 on `/api/tags` on that host. The working deployment
  used `ollama:0.11.4` with `OLLAMA_MODELS=/models`. Four earlier test
  deployments were stopped with no ongoing charges.
- **Live plugin call (`2026-12-07T13:47:21Z` / 20:47 ICT):**
  - `GET /v1/models` → `200 OK`, listed `llama3.2:3b`
  - Prompt: `"Say CODEX-OK and nothing else."`
  - Output: `"CODEX-OK"` (`finish_reason: stop`)
  - Latency: `3.4s`
  - Tokens: `34` prompt + `5` completion
  - Gateway request ID: `gw-70b31fd5aba3430c`

### Receipt Limitation (Deploy GPU)

Nosana's `/credits/llm/usage` API covers the **hosted Inference API**, not
self-hosted GPU Deployments. As a result, the live Deploy receipt does not
include a `nosana_request_id` or `costNano`. The verifiable artifacts for
this run are the App ID above, the `$0.05/hr` rental rate, the credit
balance change (`$70.00` → `$69.71`), and the call log.

## Roadmap (before 2027-02-27)

- Persistent receipt storage (schema designed; not yet implemented)
- Live gateway integration as a separate step (no live gateway code or
  secrets are stored in this repository)

## License

Released under the [MIT License](LICENSE). The license applies only to
the `sydear-router-nosana` plugin, mock server, and tests in this
repository.
