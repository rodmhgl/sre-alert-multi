# sre-alert-multi

A small Flask webhook that takes alert payloads, has an LLM write an SRE triage summary, and posts it to Discord. It works with Claude, OpenAI, Gemini and Ollama, and automatically falls back to the next provider when one fails.

```text
alert source ──POST /alert──▶ sre-alert-multi ──▶ LLM (primary → fallbacks) ──▶ Discord webhook
```

The prompt ([`prompts/sre_analysis.md`](prompts/sre_analysis.md)) is tuned for log-volume alerts that carry Elasticsearch search hits. It asks for severity, pattern analysis, a root-cause hypothesis, immediate actions, monitoring and escalation, in under 1,900 characters so the result fits in a single Discord message.

## Quick start

You need Docker and a Discord webhook URL.

```bash
docker run -d --name sre-alert -p 5000:5000 \
  -e DISCORD_WEBHOOK_URL="https://discord.com/api/webhooks/..." \
  -e AI_MODEL_PROVIDER=claude \
  -e AI_MODEL_NAME=claude-3-haiku-20240307 \
  -e ANTHROPIC_API_KEY="sk-ant-..." \
  ghcr.io/rodmhgl/sre-alert-multi:latest
```

Send a test alert:

```bash
curl -X POST http://localhost:5000/alert \
  -H "Content-Type: application/json" \
  -d '{"alert": "High error rate", "service": "checkout", "hits": [{"level": "error", "message": "upstream timeout"}]}'
```

When it works, you get the analysis in Discord and this response:

```json
{
  "status": "success",
  "message": "Alert received and processed",
  "provider": "claude",
  "model": "claude-3-haiku-20240307",
  "fallback_used": false
}
```

The service accepts any JSON object. The payload is inserted into the prompt as-is.

## Configuration

All settings come from environment variables ([`config.py`](config.py)).

| Variable | Default | Notes |
| --- | --- | --- |
| `DISCORD_WEBHOOK_URL` | none | **Required.** The app won't start without it. |
| `AI_MODEL_PROVIDER` | `ollama` | The primary provider: `claude`, `openai`, `gemini` or `ollama`. |
| `AI_MODEL_NAME` | `qwen2:0.5b` | The model for the primary provider. |
| `ANTHROPIC_API_KEY` | none | Enables the Claude provider. |
| `OPENAI_API_KEY` | none | Enables the OpenAI provider. |
| `GOOGLE_API_KEY` | none | Enables the Gemini provider. |
| `OLLAMA_BASE_URL` | `http://ollama-service.ollama.svc.cluster.local:5000` | The default is a Kubernetes service address. Override it if you aren't running in that cluster. Ollama itself listens on `11434` by default. |
| `LOG_LEVEL` | `INFO` | The Python logging level. |
| `FLASK_HOST` / `FLASK_PORT` | `0.0.0.0` / `5000` | The bind address. |
| `HEALTH_CHECK_INTERVAL` | `30` | Seconds between background provider health checks. |

At startup, the app checks that the primary provider has its key or URL set. If it doesn't, the app exits.

### Fallback

When an alert arrives, the app tries the primary provider first, then the others in this order ([`utils/fallback_manager.py`](utils/fallback_manager.py)):

| Primary | Fallback order |
| --- | --- |
| `claude` | openai → gemini → ollama |
| `openai` | claude → gemini → ollama |
| `gemini` | claude → openai → ollama |
| `ollama` | claude → openai → gemini |

Providers without credentials are skipped. The primary uses `AI_MODEL_NAME`. Fallbacks use fixed defaults: `claude-3-haiku-20240307`, `gpt-3.5-turbo`, `gemini-2.5-flash` and `qwen2:0.5b`. When a fallback answers, the Discord message is tagged `(FALLBACK)`.

> [!NOTE]
> Before each analysis, the app makes a small test call to the provider to check its credentials. The background health checker does the same for every configured provider every `HEALTH_CHECK_INTERVAL` seconds. Expect a steady trickle of tiny API requests, and the cost that comes with them, for each provider you configure.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/alert` | Analyzes a JSON alert and posts the result to Discord. Returns `400` if the body isn't JSON, and `500` if every provider fails or Discord rejects the message. |
| `GET` | `/health` | Returns the cached provider status from the background checker. Status is `healthy` (at least one provider ready), `degraded` (none ready) or `unhealthy` (the check itself failed; returns `503`). |
| `GET` | `/status` | Like `/health`, but runs a fresh provider check on every request. |
| `GET` | `/live` | A liveness probe that always returns `{"status": "up"}`. |

## Running with Docker Compose

[`docker-compose.yml`](docker-compose.yml) defines one service per provider, plus a multi-provider service. Put your secrets in a `.env` file next to it:

```bash
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
GOOGLE_API_KEY=...
```

| Service | Profile | Host port | Primary |
| --- | --- | --- | --- |
| `sre-ollama` | none (starts by default) | 5001 | ollama |
| `sre-claude` | `claude` | 5002 | claude |
| `sre-openai` | `openai` | 5003 | openai |
| `sre-gemini` | `gemini` | 5004 | gemini |
| `sre-multi` | `multi` | 5000 | claude, with every key set for fallback |

```bash
docker compose --profile multi up -d sre-multi
```

## Local development

The app needs Python 3.10 or newer, because the code uses `str | None` type hints.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export DISCORD_WEBHOOK_URL=... AI_MODEL_PROVIDER=claude AI_MODEL_NAME=claude-3-haiku-20240307 ANTHROPIC_API_KEY=...
python app.py
```

Linting and type checks match CI:

```bash
pip install pre-commit pyright
pre-commit run --all-files   # black, isort, flake8, basic hygiene hooks
pyright
```

### Adding a provider

1. Subclass `AIModelProvider` in `models/` and implement `analyze_alert()` and `validate_credentials()`. The base class's `get_sre_prompt()` builds the prompt for you.
2. Register the provider in `ModelFactory.create_provider()` and `get_available_providers()` ([`utils/model_factory.py`](utils/model_factory.py)).
3. Add it to `Config.get_supported_providers()`, `validate_provider_config()`, and the fallback and default-model tables in `FallbackManager`.

## Releases

On every push to `main`, [GitHub Actions](.github/workflows/build-and-push.yml) runs the lint and type checks. Then [python-semantic-release](https://python-semantic-release.readthedocs.io/) picks the next version from the [Conventional Commit](https://www.conventionalcommits.org/) messages: `feat` bumps the minor version, and `fix` or `perf` bumps the patch. If a release is cut, CI builds a multi-arch (`amd64`/`arm64`) image and pushes it to `ghcr.io/rodmhgl/sre-alert-multi` with `latest`, `X.Y.Z`, `X.Y` and `X` tags.

See [CHANGELOG.md](CHANGELOG.md) for the release history.

## License

[MIT](LICENSE) © 2026 Rod Stewart
