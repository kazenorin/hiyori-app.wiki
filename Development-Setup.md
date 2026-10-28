# Development Setup

## Prerequisites

- [Node.js](https://nodejs.org/) v24+
- [Rust](https://www.rust-lang.org/tools/install) 1.77.2+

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
> - **`better-sqlite3` native build skipped / `node-gyp` cannot find Python** — `better-sqlite3` ships no prebuilt binary for Node 24 and is compiled from source. Approve the install scripts and rebuild:
>
>   ```powershell
>   npm install-scripts approve better-sqlite3 sharp protobufjs
>   npm rebuild better-sqlite3
>   ```

## Building and Running

Start the Vite dev server (`http://localhost:1420`) and launch the Tauri hot-reload window:

```bash
npm install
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

The resulting `build/` directory can be deployed to any static host (Netlify, Vercel, GitHub Pages) or served locally. App data is stored in the browser via OPFS (Origin Private File System). The web app is PWA-enabled and can be installed as a standalone application.

## Related

- [Platform Builds](Platform-Builds) — Android APKs and Windows cross-compilation
- [Feature Internals](Feature-Internals) — implementation details worth knowing before changing pipeline or memory code
