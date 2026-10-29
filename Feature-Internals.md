# Feature Internals

## Dialogue preprocessing

The preprocessor (`src/lib/utils/dialogue-preprocessor.ts`) applies highlighting with strict precedence: `dialogue > highlighted-phrase > character-name`. Each layer masks its regions so subsequent passes cannot match inside them.

## Important phrase highlighting

When Phrase Highlighting is enabled, the `MinorTaskAgent` extracts important phrases in the background (fire-and-forget) after the Editor phase. Older messages are sequentially backfilled when an act line is loaded.

## Debug logging

In the developer settings, set **Log Level** to **Debug** to reveal **LLM stream logging**. **Log input messages** and **Log completed response** are independently configurable and both default to off. They control full input-message and completed-response content in streaming logs; leaving them off does not disable all debug logging.

At Debug level, completed main-chat messages are also written to the story's `main-chat.log` as timestamped, pretty-printed JSON entries with selected fields, including narrative content and reasoning. These story-log entries are separate from the stream-logging toggles. Review logs for private story content before sharing them.

See the [developer settings](https://github.com/kazenorin/hiyori-app/blob/main/src/lib/features/settings/sections/DeveloperSection.svelte), [streaming logger calls](https://github.com/kazenorin/hiyori-app/blob/main/src/lib/ai/streaming.ts), and [chat logger](https://github.com/kazenorin/hiyori-app/blob/main/src/lib/logging/chat-logger.ts).

## Vector memory (`sqlite-vec`)

The `sqlite-vec` extension is globally registered via `main.rs` and available to JS queries.

- **Schema Constraints:** Requires explicit dimension definitions (e.g., `float[768]`).
- **IPC Limitations:** `tauri-plugin-sql` IPC cannot bind binary BLOBs from JS. You must pass vectors as JSON strings.
- **Primary Keys:** Use `last_insert_rowid()` in SQL, as JS numbers bind as `REAL` and `vec0` requires integers.
- **KNN Queries:** When JOINing with other tables, use a subquery pattern to ensure the `LIMIT` applies directly to the `vec0` virtual table scan.
