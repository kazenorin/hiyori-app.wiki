# Memory System

An advanced feature disabled by default (unavailable in the web app due to browser SQLite limitations).

- Requires both a **Memory provider** and an **Embedding provider**.
- Memory extraction runs automatically after narrative generation.
- Use the **Memory Manager** page to search past context by character, location, or both.

## Implementation constraints

Vector storage uses the `sqlite-vec` extension. See [Feature Internals](Feature-Internals) for the schema, IPC, and KNN-query constraints that apply when working on this system.
