# Playing the Story

## 1. The Core Loop

Send a message → AI generates narrative → you choose a decision (or enter your own) → repeat.

If generation is interrupted and a valid saved run is available, use **Continue Generation** to reuse completed phase outputs and rerun unfinished phases, or **Discard Generation** to remove the saved run. Recovery is phase-based, not a continuation from the exact last streamed token.

- **Concluding Acts:** When an act ends (via the `end-act` tool or player choice), choosing "Continue to Next Act" creates a new act line. Choosing "End the story here" writes a concluding Epilogue with a selectable ending type (good, bad, bittersweet, or alternative).

  ![Act conclusion options showing Continue and End](images/concluding-act.png)

- **Message Actions:** Every AI message features buttons to **Copy** (Markdown), **Read** (TTS), **Fork** (branch narrative), **Regenerate**, or **Edit** (reveals structured fields like scene title, background, and narrative that aren't visible in standard reading mode).

## 2. Branching Narratives (Forking)

![Fork dialog showing plot mode and branch options](images/fork-dialog.png)

Forking lets you explore "what if" scenarios. Click **Fork** on any assistant message and choose:

- **Keep current plot:** Continue with the identical plot outline from the fork point.
- **Tell us what's different:** Describe the divergence in an interview, allowing the AI to generate an entirely new act plot for the branch.

## 3. Plot Planner & Act Plots

Enable the Plot Planner in **Settings → Pipeline Roles** to shape future narrative direction. Initial act-plot preparation supplies the Writer's outline; during turn processing, the Plot Planner runs after Writer → Reviewer → Editor, concurrently with the Game Master, to prepare subsequent direction. The Editor is skipped when the Reviewer accepts the Writer's output as-is.

- **Event-based mode (Recommended):** Structures the story through narrative phases (introduction → rising action → climax → falling action → resolution). The Writer uses the `advance-phase` tool to progress through phases based on milestone gating (narrative completion score, player divergence score, goal completion). Runs at a configurable reevaluation frequency (default every 10 scenes).
- **Guidance-based mode:** Runs every turn with strong, Bethesda-style directional guidance.

## Related

- [Importing Content](Importing-Content) — start from an existing chat transcript
- [Memory System](Memory-System) — desktop-only long-term recall
- [UI & Accessibility](UI-and-Accessibility) — typography, themes, TTS, mobile gestures
