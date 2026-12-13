# Shared context for the lanes on <PROJECT>

You are one of several agents working on <PROJECT>, each in your own workspace, branch and tab. The orchestrator that briefed you is in `<ORCH_WS>`, and its pane is `<ORCH_REF>`. The human is <NAME> (<pronouns, or they/them>).

## Read first
- Each repo's `AGENTS.md`, then <the architecture doc, decisions log, contract or spec>, then your issue (`gh issue view N --json title,body,comments`).

## Ground rules
- **Stay in your lane.** Your brief lists what you own. Write anything outside it up as an ask.
- **Git:** commit on your branch. When the work is reviewable, push it and open a **draft** PR with "Refs #N". **Never mark a PR ready, never merge, never push to the default branch or tags, and never force-push.**
- **Decide alone** anything that's local and reversible, and list it. **Stop and ask** about anything that sets a public contract, changes the decisions log, adds a dependency, or crosses into another lane.
- **Secrets are never printed or committed.**
- <The project's part: the queue command for the scarce resource, what needs hands, what never goes into git.>

## When your PR is ready
1. Write `<ORCH_WS>/.wt/agents/<your name>/deck.md`, a short review deck in the `drilldown` slide format, in plain terms. It covers:
   - the work and why it exists, with the PR link;
   - how it's verified: the commands run and their results;
   - the decisions you made alone;
   - one slide per ask (`<NAME>-1`, …), each with its background, the question, lettered options and your pick.
2. Write `result.md` next to it: what you did, your decisions, the verification, what needs hands, and open asks.
3. **Don't show the deck yourself.** Tell the orchestrator with exactly:
   ```
   .wt/bin/wt-pane send '<ORCH_REF>' 'AGENT <your name>: deck ready (.wt/agents/<your name>/deck.md)' && .wt/bin/wt-pane key '<ORCH_REF>' enter
   ```
   If you're blocked, use the same command with `blocked: <one line>`. Write the ask into the deck first, and keep working on whatever doesn't depend on it.
