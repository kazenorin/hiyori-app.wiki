# Development Setup

## Prerequisites

- [Node.js](https://nodejs.org/) v24+
- [Rust](https://www.rust-lang.org/tools/install) via `rustup` for native builds. Use a current stable toolchain; `Cargo.toml` declares 1.77.2 as the app's minimum, but locked dependencies may require a newer compiler.

The current JavaScript stack is **Svelte 5, SvelteKit 3, Vite 8, TypeScript 6, Skeleton 5, Tailwind CSS 4, and AI SDK 7**. Use the checked-in lockfile (`npm ci`) for a reproducible install, as the deployment workflow does. `npm install` is also available for local development.

### Linux system dependencies

Tauri requires WebKit2GTK and related libraries:

```bash
sudo apt install -y libwebkit2gtk-4.1-dev build-essential curl wget file libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev
```

_(If developing via WSL2, ensure Rust is installed directly within your WSL environment along with `build-essential gcc make`)._

### Windows environment setup

Building and running Hiyori natively on Windows (`npm run tauri dev` / `npm run tauri build`) needs four things: **Node.js 24+**, **Rust** (installed via `rustup`), the **Visual C++ Build Tools** (MSVC compiler + Windows SDK), and **Python 3** (used by `node-gyp`).

Install everything with `winget` from PowerShell:

```powershell
# 1. Node.js — nvm-windows is optional but recommended for managing versions.
winget install -e --id CoreyButler.NVMforWindows
# Open a NEW terminal so nvm's PATH takes effect, then:
nvm install 24
nvm use 24

# 2. Rust toolchain (cargo/rustc) — required by the Tauri CLI to compile src-tauri.
winget install -e --id Rustlang.Rustup

# 3. MSVC build tools + Windows SDK — required by the Rust/Tauri linker AND by
#    node-gyp (to compile the native `better-sqlite3` dev dependency).
winget install -e --id Microsoft.VisualStudio.2022.BuildTools --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"

# 4. Python — required by node-gyp.
winget install -e --id Python.Python.3.12
```

> **Restart your terminal after each install.** `winget` updates the system `PATH`, but already-open shells (and editors like WebStorm/VS Code) won't pick it up until restarted. Verify with `node --version`, `cargo --version`, and `rustc --version`.

Then install the JavaScript dependencies and run the app:

```powershell
npm install
npm run tauri dev
```

> **Troubleshooting:**
>
> - **`failed to run 'cargo metadata' ... program not found`** — Rust isn't installed, or the terminal hasn't been restarted so its `PATH` isn't loaded. Install `Rustlang.Rustup` (step 2) and open a new terminal.
> - **Linker / `link.exe` errors during the Rust build** — the MSVC Build Tools (step 3) are missing, or the `Desktop development with C++` workload wasn't selected.
> - **`better-sqlite3` native build skipped / `node-gyp` cannot find Python** — when no compatible prebuilt binary is available, `better-sqlite3` must compile from source using Python and the MSVC toolchain. Check the install output and any install-script restrictions, then rebuild:
>
>   ```powershell
>   npm rebuild better-sqlite3
>   ```
>
> - **`Tsconfig not found` on a clean checkout** — SvelteKit 3 generates `node_modules/$app/tsconfig.json`, not `.svelte-kit/tsconfig.json`. The root `tsconfig.json` must extend `$app/tsconfig`; run `npm run check` to synchronize the generated configuration. Do not restore the old generated path.
> - **Vite reports `EBUSY` for a Rust `.exe` on Windows** — the current `vite.config.ts` excludes `src-tauri/target/**` from the dev watcher. Keep that exclusion when modifying watcher settings.

## Building and Running

For web-only development, start the Vite dev server at `http://localhost:1420`:

```bash
npm install
npm run dev
```

For desktop development, use this instead; Tauri starts Vite and opens the hot-reload window:

```bash
npm run tauri dev
```

Build standalone platform binaries:

```bash
npm run tauri build
```

Build the standalone static Web App (SPA):

```bash
npm install
npm run build
```

The resulting `build/` directory can be deployed to any static host (Netlify, Vercel, GitHub Pages) or served locally. App data is stored in the browser via OPFS (Origin Private File System). PWA generation is enabled only for root-hosted web builds with an empty `BASE_PATH`; it is disabled for Tauri builds and subpath deployments, including the GitHub Pages build at `/hiyori-app`.

For a subpath deployment, set `BASE_PATH` when building. The GitHub Pages workflow also copies `build/index.html` to `build/404.html` so direct-route refreshes fall back to the SPA.

### Configuration and checks

- `sveltekit.config.ts` exports the SvelteKit configuration, passed to `withPwa(kitConfig, …)` in `vite.config.ts`. It replaces `svelte.config.js` and uses the static adapter with a `200.html` fallback.
- `vite.config.ts` configures Tailwind, SvelteKit, and `@vite-pwa/sveltekit`. The manifest link is added manually in `src/app.html` because SvelteKit 3 does not run Vite's `transformIndexHtml` hook.
- `tsconfig.json` extends `$app/tsconfig`, the SvelteKit 3 generated configuration. The `#lib/*` subpath import maps to `src/lib/*` via `package.json`.
- `npm install` runs the WASM-copy postinstall script. `npm run build` first updates the bundled config-asset manifest via `prebuild`; review any generated manifest changes before committing.

```bash
npm run check        # synchronize SvelteKit and run Svelte/TypeScript checks
npm run lint         # ESLint
npm test             # Vitest (single run)
```

See the current [package scripts and dependencies](https://github.com/kazenorin/hiyori-app/blob/main/package.json), [Vite configuration](https://github.com/kazenorin/hiyori-app/blob/main/vite.config.ts), [SvelteKit configuration](https://github.com/kazenorin/hiyori-app/blob/main/sveltekit.config.ts), [TypeScript configuration](https://github.com/kazenorin/hiyori-app/blob/main/tsconfig.json), and [deployment workflow](https://github.com/kazenorin/hiyori-app/blob/main/.github/workflows/deploy.yml).

## Related

- [Platform Builds](Platform-Builds) — Android APKs and Windows cross-compilation
- [Feature Internals](Feature-Internals) — implementation details worth knowing before changing pipeline or memory code
