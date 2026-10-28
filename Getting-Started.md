# Getting Started

## 1. Setting Up Your AI Provider

![Settings page showing AI provider configuration](images/settings-page-dark.png)

Nothing works without an AI provider.

1. Go to **Settings → AI Providers** and click **+ Add Provider**.
2. Choose a provider type: **OpenAI Compatible**, **OpenAI**, or **Ollama**.
3. Fill in the **Base URL** and **Model** (use the **Fetch Models** button to auto-populate if supported).
4. Select the correct **API type**: `chat-completions` for most providers, `responses` only for OpenAI's `responses` API.
5. Optionally configure a **CORS bypass** (WISP proxy or libcurl) for web app usage.

> **Ollama (Local) Users:** Set `OLLAMA_ORIGINS=*` on your Ollama server to allow browser CORS requests.

## 2. WISP Proxy & Advanced Routing

Since some API providers do not support CORS, API requests from the web app directly to those providers will fail.

- **Per-Provider CORS Bypass:** Each provider can be individually configured with a WISP proxy URL or the built-in libcurl-based CORS bypass.
- **WISP Protocol:** This app supports the [WISP-protocol proxy](https://github.com/MercuryWorkshop/wisp-protocol). You can easily proxy web app requests by setting up a local server using [wisp-server-python](https://github.com/MercuryWorkshop/wisp-server-python).
- **Advanced Usage (Cost & Token Management):** For power users managing multiple APIs, consider routing your Hiyori requests through an intermediate gateway. Deploying a self-contained Docker Compose stack running LiteLLM on a local NAS is an excellent strategy to bypass CORS restrictions, unify your endpoints, and monitor your overall token usage without relying on a host-machine database.

> **Web App Note:** `localhost`/`127.0.0.1` is allowed on HTTP. All other hosts require HTTPS. An HTTPS web app can only call HTTPS providers or localhost providers.

## Next

Assign models to the individual pipeline roles: [Pipeline Roles](Pipeline-Roles).
