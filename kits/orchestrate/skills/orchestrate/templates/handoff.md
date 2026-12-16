# Handoff: <PROJECT> orchestrator (from <OLD_WS>, <date>)

You are the **orchestrator** for <PROJECT>. Follow the `orchestrate` skill. The previous orchestrator ran in `<OLD_WS>`, which you can read. Its transcript is `<path>`: grep it, don't read it all.

## How <NAME> works with you
<What they've corrected or confirmed along the way: how they want status, decks and merges, and what they always or never want. Their memories are copied into your memory dir; read MEMORY.md.>

## Hard rules
<Merge only on their go. Secrets: where they live, names only. The scarce resource and its queue and backup. What never goes into git. Which tracker actions need a go.>

## Where things are (<date>)
- **The default branch** is at <PR/sha>. Latest release: <…>.
- **Done since the last handoff:** <…>
- **Running lanes and open PRs:** <name → state, or "none">
- **Open blockers:** <issue → what's left, and whose hands>
- **Known nits, not yet filed:** <… (ask before filing)>
- **Last IDs:** <ledger IDs, decisions-log numbers, inbox deck number>

## First moves
1. Read this file, MEMORY.md, the project's AGENTS.md, the decisions log and the tail of the ledger.
2. Your pane is `<NEW_REF>`, and `.wt/agents/_common.md` already points the lanes at it.
3. Tell <NAME> in a few lines where things stand and what you'd do next.
