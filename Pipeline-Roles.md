# Pipeline Roles

## Assigning Provider Roles

![Provider roles configuration panel](images/provider-roles.png)

All pipeline roles default to your **Main Provider**. To optimize speed and cost, assign smaller/faster models to minor roles in **Settings → Pipeline Roles**. You can mix providers and models across roles. The main narrative phases share an ordered context prefix containing available world content, story so far, act plot, frozen summaries, raw scenes, upcoming scene plot, and character profiles, followed by phase-specific outputs and instructions.

- Enable the **Reviewer** to unlock the **Editor** role. Choose between **detailed** (thorough analysis) and **quick** (fast pass/fail) review modes.
- The **Minor Task Agent** defaults to Main; a separate assignment is optional. Phrase extraction requires **Important Phrase Highlighting** to be enabled and a valid resolved Minor Task Agent provider. Template fitting also uses the resolved Minor Task Agent provider.

## Role Recommendations

The "minimum" requirement is a local Gemma 12B class model for everything.

Using open weight/open source frontier models (e.g. DeepSeek V4 Pro, GLM-5, Kimi K2.6) for everything is good, but may also be too slow for a semi-interactive game.

| Role | Recommendation | KV-cache |
| --- | --- | --- |
| **Main Provider** | Cloud "Flash"-class models (e.g. DeepSeek V4 Flash, Gemini 3.1 Flash Lite Preview), or local ~24-30B models (e.g. Qwen3.6 27B/35B A3B, Gemma 31b/26B A4B, GPT-OSS 20B) | — |
| **Minor Task Agent** | Small, fast non-reasoning models (e.g. Gemma E4B, 12B class). May work with even smaller models. | Not needed |
| **Plot Planner** | Strong frontier models with Event-based mode; "Flash"-class with Guidance-based mode. Both modes are token-heavy and slow, but they drive the entire story direction. | Needed for Guidance-based, not for Event-based |
| **Writer** | Same as Main Provider, may also opt for frontier models. What you read will mostly be written by this model. | Needed |
| **Reviewer** | Reasoning models — quick review with stronger models, or detailed review with local ~24-30B models | Needed |
| **Editor** | Fast non-reasoning models, but not too weak — quality still matters (e.g. Gemma E4B/12B class). Depending on the reviewer, the editor will be asked to rewrite stuff. | Needed |
| **Game Master** | Same as Main Provider. Primarily generates decisions that drive the plot — weaker models work if decision quality isn't critical | Needed |
| **Summarizer** | Same as Main Provider, or a stronger frontier model with reasoning disabled — better summarization means higher-quality context for other agents | Needed |

> **KV-cache note:** "Needed" indicates roles where prompt caching is especially useful, not a requirement to run the app. Using the same provider and model can improve reuse, but cache hits depend on the provider's rules and the matching request prefix; they are not guaranteed across roles or turns. Minor Task Agent requests are smaller and task-specific, so prioritize speed and cost there.

### Frozen summaries and recent scenes

The **summarization-point interval** defaults to **8 scenes**; `0` disables frozen-summary substitution and keeps scene history raw. The pipeline holds a summary snapshot stable within each interval and appends newer scenes as raw context to reduce prompt-prefix churn.

With the default interval, runs for scenes **1–15** retain raw history; runs **16–23** use the snapshot covering scenes **1–8**, and runs **24–31** use the snapshot covering scenes **1–16**. The snapshot stays one interval below the current boundary because the async summarizer persists each scene's summary on the following scene's message. If the required snapshot is missing, the pipeline retains raw history instead of dropping scenes.

See the [shared context builder](https://github.com/kazenorin/hiyori-app/blob/main/src/lib/ai/pipeline/message-builder.ts) and [summarization-point resolver](https://github.com/kazenorin/hiyori-app/blob/main/src/lib/ai/pipeline/summarization-point.ts).

![Pipeline roles with detailed assignments](images/pipeline-roles.png)

## Next

Start a story: [Playing the Story](Playing-the-Story).
