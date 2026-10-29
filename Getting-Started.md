# Getting Started

## 1. Setting Up Your AI Provider

![Settings page showing AI provider configuration](images/settings-page-dark.png)

Nothing works without an AI provider.

1. Go to **Settings → AI Providers** and click **+ Add Provider**.
2. Choose a provider type: **OpenAI Compatible**, **OpenAI**, **OpenRouter**, or **Ollama**.
3. Fill in the **Base URL**, **Model**, and any required **API key** (use the **Fetch Models** button to auto-populate models if supported).
4. For the **OpenAI** provider type, select `chat-completions` or `responses` to match the endpoint. OpenAI Compatible, OpenRouter, and Ollama use their chat integrations rather than this API-type switch.
5. If needed for web app usage, enable **CORS bypass** and provide a **WISP proxy URL**; the bypass uses libcurl through that proxy.

> **Ollama (Local) Users:** Set `OLLAMA_ORIGINS=*` on your Ollama server to allow browser CORS requests.

## 2. WISP Proxy & Advanced Routing

Since some API providers do not support CORS, API requests from the web app directly to those providers will fail.

- **Per-Provider CORS Bypass:** Provider settings expose a bypass toggle and WISP proxy URL. In the web app, both are needed to route requests through libcurl and WISP; libcurl is not a separate proxy-free option. Native Tauri builds use the native HTTP client instead.
- **WISP Protocol:** This app supports the [WISP-protocol proxy](https://github.com/MercuryWorkshop/wisp-protocol). You can easily proxy web app requests by setting up a local server using [wisp-server-python](https://github.com/MercuryWorkshop/wisp-server-python).
- **Advanced Usage (Cost & Token Management):** For power users managing multiple APIs, consider routing your Hiyori requests through an intermediate gateway. Deploying a self-contained Docker Compose stack running LiteLLM on a local NAS is an excellent strategy to bypass CORS restrictions, unify your endpoints, and monitor your overall token usage without relying on a host-machine database.

> **Web App Note:** `localhost`/`127.0.0.1` is allowed on HTTP. All other hosts require HTTPS. An HTTPS web app can only call HTTPS providers or localhost providers.

## Next

Assign models to the individual pipeline roles: [Pipeline Roles](Pipeline-Roles).
