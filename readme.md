# Gemini Suite

Chat with Gemini from a terminal, connect a Messages API client, or send a prompt to a console that has opted into remote access. The Python CLI works on its own. The optional FastAPI proxy adds an HTTP API, WebSocket connections and a shared dashboard.

[CLI setup](#start-a-terminal-session) · [Proxy setup](#install-the-proxy) · [Connect consoles](#connect-a-console) · [HTTP API](#generate-text-over-http) · [Dashboard](#dashboard) · [Offline tests](#offline-tests) · [Troubleshooting](#troubleshooting)

![Gemini Proxy dashboard showing two connected consoles with sample requests and token counts](docs/images/dashboard.png)

*The local dashboard with simulated client activity. The example uses no live Gemini traffic.*

## Start a terminal session

Install Python 3.10 or newer with `venv` support and Bash. Get a [Google Gemini API key](https://aistudio.google.com/app/apikeys) for live conversations. To try the software without credentials, start with the [offline tests](#offline-tests).

From a checkout of this repository, run the [CLI installer](gemini-cli/install.sh) as your regular user.

```bash
cd gemini-cli
bash install.sh
gemini-cli
```

The installer places the application and virtual environment under `~/.gemini-cli/`. It installs the launcher in `/usr/local/bin` when writable. If the launcher is missing, follow the installer’s instructions or run the application directly.

```bash
"$HOME/.gemini-cli/venv/bin/python" "$HOME/.gemini-cli/gemini_cli.py"
```

At the prompt, enter `/setup` and paste your Google key into the hidden field. Use `/model <model-id>` to choose a model available to your account. Try asking for a small Python example, review the result and use `/file write example.py` to save the last code block.

| Command | What it does |
| --- | --- |
| `/help` · `/exit` | Show commands or close the session |
| `/setup` · `/config` | Save your Google key or inspect settings with both keys masked |
| `/models` · `/model` · `/model <model-id>` | Show the built-in model list, inspect the active model or change it |
| `/clear` | Clear the current conversation history |
| `/file read <path>` | Display a local text file with syntax highlighting |
| `/file write <path>` | Save the latest code block and ask before replacing an existing file |
| `/exec <command>` | Ask for confirmation before running a local shell command |
| `/remote` · `/remote setup` | Inspect connection status or enter the WebSocket URL and proxy key |
| `/remote on` · `/remote off` | Join or leave the proxy |

The [CLI](gemini-cli/gemini_cli.py) stores settings in `~/.gemini-cli/config.json`. Keep it private. The model list is built into the app and includes older preview names. Check [Google’s model catalog](https://ai.google.dev/gemini-api/docs/models) before making paid requests.

<details>
<summary>CLI configuration reference</summary>

| Setting | Purpose |
| --- | --- |
| `api_key` · `model` | Google API key and Gemini model used by this console |
| `timeout` | Request timeout in seconds, initially `60` |
| `max_tokens` · `temperature` | Output limit and sampling temperature, initially `8192` and `0.7` |
| `server_url` | Proxy WebSocket URL, initially `ws://localhost:8000/ws/remote` |
| `proxy_api_key` | Shared proxy credential entered through `/remote setup` |
| `client_name` | Prefix for the generated connection ID, usually the device name |
| `auto_remote` | Connect at startup when set to `true`. Defaults to `false` |

</details>

## Install the proxy

Use the [proxy installer](gemini-proxy/install.sh) on a Linux host running systemd. Start in the repository root. Review the installer before running it with administrator privileges.

```bash
cd gemini-proxy
sudo bash install.sh
sudoedit /etc/gemini-proxy/config.env
```

The installer creates a service account, an environment under `/opt/gemini-proxy` and a [systemd unit](gemini-proxy/gemini-proxy.service). Configure these values before starting the service.

| Variable | Recommended setup |
| --- | --- |
| `GEMINI_API_KEY` | Server-side Google key for direct HTTP generation and model-assisted management |
| `PROXY_API_KEY` | Unique, high-entropy secret shared only with trusted clients. Replace the bundled placeholder. |
| `HOST` | Use `127.0.0.1` for local access. The installer defaults to all interfaces. |
| `PORT` | Local HTTP and WebSocket port, initially `8000` |
| `MANAGEMENT_MODEL` | Model for natural-language management, initially `gemini-2.5-flash-preview-05-20`. See [known limitations](#troubleshooting). |

```bash
sudo systemctl enable --now gemini-proxy
sudo systemctl status gemini-proxy
curl -fsS http://127.0.0.1:8000/health
```

The public health response reports the version, key configuration, management model and number of connected clients. A configured key alone cannot confirm model availability.

For access from other devices, terminate TLS at a trusted reverse proxy, forward the WebSocket `Upgrade` and `Connection` headers, and use HTTPS and WSS. Keep the backend private. Run a single application worker because the connection registry and statistics live in process memory.

## Connect a console

1. Type `/remote setup` in a trusted CLI session. Enter `ws://127.0.0.1:8000/ws/remote` for a proxy on the same machine and the server’s `PROXY_API_KEY`.
2. Run `/remote on`. The CLI sends `X-API-Key` during the WebSocket handshake, sends a `register` message and waits for `registered`. Older clients need an update and a fresh setup.
3. In a separate shell, make the same proxy key available as `PROXY_API_KEY` using your local secret manager. List the connected consoles.

```bash
BASE_URL=http://127.0.0.1:8000
curl -fsS -H "X-API-Key: $PROXY_API_KEY" "$BASE_URL/v1/remote/clients"
```

Copy a current `client_id` from the response into the request below. A successful reply includes the client ID, prompt and generated text.

```bash
curl -fsS "$BASE_URL/v1/remote/send" \
  -H "X-API-Key: $PROXY_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"client_id":"REPLACE_WITH_CLIENT_ID","prompt":"Write a one-line greeting.","timeout":60}'
```

The console uses its own Gemini credentials. Incoming prompts generate text. File writes and shell commands stay local to the person at the keyboard. Local and remote turns share one conversation and run sequentially, including while the terminal waits for input. Failed or canceled turns stay out of the history. The terminal displays a complete chat response once streaming finishes.

> [!IMPORTANT]
> Only connect sessions whose conversation history you are willing to share with trusted proxy users. Use `/remote off` to disconnect. After a server restart, run `/remote on` again and refresh the client list.

## Generate text over HTTP

Use the same `BASE_URL` and `PROXY_API_KEY` as above. Direct generation uses the server’s Google key and can run without any connected console. Live requests can incur charges.

**Messages API.** The proxy accepts text messages in the Anthropic Messages format and translates them for Gemini. Replace the model placeholder with an available Gemini ID. To receive server-sent events, add `"stream": true` and use `curl -N`.

```bash
curl -fsS "$BASE_URL/v1/messages" \
  -H "X-API-Key: $PROXY_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
    "model":"REPLACE_WITH_MODEL_ID",
    "messages":[{"role":"user","content":"Suggest a title for a design review."}],
    "max_tokens":128
  }'
```

**Native Gemini format.** The `/v1/gemini/generate` route accepts a `contents` array and optional `generationConfig`. Its default is an older Flash preview. Confirm model availability before using this example.

```bash
curl -fsS "$BASE_URL/v1/gemini/generate" \
  -H "X-API-Key: $PROXY_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"contents":[{"role":"user","parts":[{"text":"Write a one-line greeting."}]}]}'
```

<details>
<summary>Python client and model aliases</summary>

With the Anthropic Python SDK installed, point its base URL at the proxy. Set `GEMINI_MODEL` to a supported model ID. The SDK submits a Messages request to this service, which uses Gemini for generation.

```python
import os
from anthropic import Anthropic

client = Anthropic(
    base_url="http://127.0.0.1:8000",
    api_key=os.environ["PROXY_API_KEY"],
)
reply = client.messages.create(
    model=os.environ["GEMINI_MODEL"],
    max_tokens=128,
    messages=[{"role": "user", "content": "Outline a short design review."}],
)
print(reply.content[0].text)
```

The [proxy source](gemini-proxy/gemini_proxy.py) defines these aliases. Other model IDs pass through unchanged. These are routing rules, and the provider may retire the target models independently.

| Messages model ID | Gemini target |
| --- | --- |
| `claude-3-opus` | `gemini-1.5-pro` |
| `claude-3-sonnet` | `gemini-1.5-flash` |
| `claude-3-haiku` | `gemini-2.0-flash` |
| `claude-3.5-sonnet` or `gemini-2.5-pro` | `gemini-2.5-pro-preview-05-06` |
| `claude-3.5-haiku` or `gemini-2.5-flash` | `gemini-2.5-flash-preview-05-20` |

</details>

## Dashboard

The `/dashboard` page refreshes every ten seconds. It shows request and token totals, management activity, client status, the latest prompt for each console and the last 20 recorded requests. The screenshot above uses synthetic data.

Prefer the `X-API-Key` header through a trusted client or authenticated gateway. The dashboard also accepts a `?key=` query parameter. URLs can persist in browser history and proxy logs, so avoid sharing or bookmarking links that contain credentials. The server keeps its key out of the returned HTML.

### Route reference

The discovery endpoints `GET /`, `GET /health` and `GET /docs` are public. Use the `X-API-Key` header for the following routes, including the WebSocket upgrade.

| Route | Purpose |
| --- | --- |
| `POST /v1/messages` | Generate a text response or stream events in Messages format |
| `POST /v1/gemini/generate` | Submit a native Gemini request |
| `GET /v1/remote/clients` | Read current console IDs and status |
| `POST /v1/remote/send` | Send a JSON prompt to one connected client and wait for its reply |
| `POST /v1/remote/broadcast` | Send the `prompt` query parameter to all connected consoles. Returns the recipient count. |
| `WS /ws/remote` | Register a client and correlate prompts and responses by request ID |
| `GET /dashboard` | View the live dashboard |
| `POST /v1/manage` | Experimental command routing with `command` and optional `target_client` |
| `GET /v1/manage/{command}` | Experimental URL-based equivalent. Commands in URLs can appear in logs. |

The management routes are intended to use console metadata and usage totals to interpret commands such as “List connected clients” or “Show server statistics.” For direct control, use the `/v1/remote/` routes. See the current limitation below.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Management command fails with `KeyError` | The current management prompt contains unescaped JSON braces. Formatting can fail before any model call. This also affects the dashboard command box. Use the direct client list, send and broadcast routes. |
| Console fails to register | Check `/health`, the URL ending in `/ws/remote`, the proxy key and WebSocket forwarding. Re-run `/remote setup` after an upgrade. |
| Client ID no longer exists | Reconnect with `/remote on` and read the fresh ID from `/v1/remote/clients`. |
| Generation fails | Check the relevant Google key, model ID and [Google API quota](https://console.cloud.google.com/apis/api/generativelanguage.googleapis.com). |
| Service fails to start | Review the unit status and logs. Check the environment file locally and keep its contents private. |

```bash
sudo systemctl status gemini-proxy
sudo journalctl -u gemini-proxy -f
```

Use `sudo systemctl restart gemini-proxy` after configuration changes. The same service accepts `start` and `stop`.

## Offline tests

Run these checks from the repository root with no provider credentials.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
.venv/bin/python -m pytest -q
bash -n gemini-cli/install.sh
bash -n gemini-proxy/install.sh
```

The [CLI tests](tests/test_cli.py), [proxy tests](tests/test_proxy.py) and [integration suite](tests/test_remote_integration.py) use synthetic responses and a temporary loopback server. They cover the REST → WebSocket → CLI path while the console waits for input, complete chat responses, cancellation and connection cleanup. They make no requests to Google. Live models, billing and provider quotas require separate verification.

## License

[MIT](LICENSE) · Copyright © 2026 susus1432
