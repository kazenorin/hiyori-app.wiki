# Memory System

An advanced feature disabled by default and supported only in the desktop app (not in the web or Android app).

- Requires both a **Memory provider** and an **Embedding provider**.
- When enabled, memory extraction runs in the concurrent **Summarizer → Character Profile Compressor → Memory** chain using the previous narrative. It does not wait for the current turn's narrative to finish before the chain starts.
- Use the **Memory Manager** page to search past context by character, location, or both.

## Implementation constraints

Vector storage uses the `sqlite-vec` extension. See [Feature Internals](Feature-Internals) for the schema, IPC, and KNN-query constraints that apply when working on this system.
