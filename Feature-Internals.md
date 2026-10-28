# Feature Internals

## Dialogue preprocessing

The preprocessor (`src/lib/utils/dialogue-preprocessor.ts`) applies highlighting with strict precedence: `dialogue > highlighted-phrase > character-name`. Each layer masks its regions so subsequent passes cannot match inside them.

## Important phrase highlighting

When Phrase Highlighting is enabled, the `MinorTaskAgent` extracts important phrases in the background (fire-and-forget) after the Editor phase. Older messages are sequentially backfilled when an act line is loaded.

## Vector memory (`sqlite-vec`)

The `sqlite-vec` extension is globally registered via `main.rs` and available to JS queries.

- **Schema Constraints:** Requires explicit dimension definitions (e.g., `float[768]`).
- **IPC Limitations:** `tauri-plugin-sql` IPC cannot bind binary BLOBs from JS. You must pass vectors as JSON strings.
- **Primary Keys:** Use `last_insert_rowid()` in SQL, as JS numbers bind as `REAL` and `vec0` requires integers.
- **KNN Queries:** When JOINing with other tables, use a subquery pattern to ensure the `LIMIT` applies directly to the `vec0` virtual table scan.
