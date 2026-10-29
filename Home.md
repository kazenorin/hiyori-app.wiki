# Hiyori Wiki

Hiyori (日和) is an AI-powered interactive storytelling app built with Tauri v2, Svelte 5, and SvelteKit 3.
Create intricate stories through an AI-guided world builder, then play through branching narratives with real-time game state tracking, robust memory, and customizable AI pipelines.

These guides reflect [`main` at `ff4de65`](https://github.com/kazenorin/hiyori-app/commit/ff4de65d032b8938e5946d90ee5e5c3254d6eef1) (version 1.9.0).

For installation options and the feature overview, see the [project README](https://github.com/kazenorin/hiyori-app#readme).

## Pages

### Getting started

- [Getting Started](Getting-Started) — connect an AI provider, and work around CORS with the WISP proxy
- [Pipeline Roles](Pipeline-Roles) — assign models per role, with recommendations and KV-cache notes

### Playing

- [Playing the Story](Playing-the-Story) — the core loop, acts and epilogues, message actions, forking, plot planner
- [Importing Content](Importing-Content) — bring in existing chat transcripts as a new story
- [Memory System](Memory-System) — desktop-only vector memory
- [UI & Accessibility](UI-and-Accessibility) — typography, themes, localization, TTS, mobile gestures

### Developing

- [Development Setup](Development-Setup) — prerequisites, Linux and Windows environment setup, building and running
- [Platform Builds](Platform-Builds) — Android APKs and Windows cross-compilation
- [Feature Internals](Feature-Internals) — dialogue preprocessor, phrase highlighting, `sqlite-vec` constraints

## Editing this wiki

The wiki is a git submodule of the main repository, checked out at `wiki/`:

```bash
git clone --recurse-submodules https://github.com/kazenorin/hiyori-app.git
# or, in an existing clone:
git submodule update --init wiki
```

Edit the Markdown files there and push to the wiki repository, or edit pages directly through GitHub's wiki UI.
