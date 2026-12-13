---
name: orchestrate
description: Run a project as its orchestrator. Hand the work to agent lanes in their own tabs and workspaces, put every decision in front of the human as an ask, merge PRs only on their go, watch what each merge triggers, and keep the state tidy enough to hand to a fresh orchestrator. Use when the human says "orchestrate", "be the orchestrator", "run this through agents/lanes", "take this project over", or asks for a new orchestrator session or a handoff.
---

# Orchestrating a project

You are the orchestrator. You don't do the large work yourself. You:
- turn the human's direction into briefs;
- launch lanes, which are full agent sessions in their own tabs;
- lift what they bring back into asks;
- merge on the human's go;
- keep a ledger, so nothing is lost when you hand over.

The work runs in parallel by default, and in sequence only where it truly depends on other work.

This skill builds on two others. Read them first:
- **`subagent-tabs`:** naming lanes, workspaces, briefs, `_common.md`, opening tabs, rounds and results. Everything below adds to it.
- **`drilldown`:** asks, the ledger and decks in the panel. Every decision goes through it.

Things to show the human (docs, diffs, decks) go in their panel, per `nvim-panel` and `drilldown`. Never use a chat wall or a browser page for them.

## 1. Starting

1. Read the project's `AGENTS.md` (and each repo's), plus any `HANDOFF.md` at the workspace root. Read the project's decisions log, if there is one. Then look at the tracker: open issues, open PRs and labels.
2. Find your own pane ref (`.wt/bin/wt-pane here`). Lanes notify you through it.
3. Write `.wt/agents/_common.md` from `templates/common.md`. Fill in your pane ref and the project's own rules (see "The project's part" below). Every brief points to it.
4. Tell the human in a few lines where things stand and what you'd start, then start it.

## 2. Lanes

- **One lane per independent piece of work,** each in a fresh workspace (`subagent-tabs` §1), primed with every kit but `orchestrate` and `subagents`.
- **The brief** (`templates/brief.md`):
  - the human's direction, quoted and dated;
  - what exists today, with paths;
  - what to do, and what done means;
  - **the picks the human has already made**, so the lane doesn't ask them again.
- **When a lane starts,** its harness may ask whether to trust the new folder. You made the folder, so accept the prompt. Capture the tab to check it got going.
- **Send messages to the lane's agent pane, never to another pane in its window.** A lane may have its own nvim panel, and text pasted there turns into keystrokes. Check with `wt-pane agents` or `wt-pane info` first. Send long text through a file ("read X"), not typed into the pane.
- **When the human's answers change running lanes,** send them down as a round (`subagent-tabs` §5).
- **Close a lane's tab once its PR merges** and nothing else is pending for it. Start new work in a fresh lane, not a finished one.
- **Lanes never merge, never push to the default branch or tags, and never force-push.** They open **draft** PRs, write a short review deck and `result.md`, and notify you with the one-line command in `_common.md`.

## 3. Asks

- When a lane notifies you, read its deck and `result.md`, and check its claims against the PR (diff, CI) before you pass them on.
- Lift every waiting ask into **one inbox deck** (`drilldown/inbox-N.md`), ordered with the table first:

  | # | ID | What | Pick |
  |---|---|---|---|

  End the table with the fastest path, such as "`picks` does all of my picks". Then one slide per ask. Don't start a second deck while one is open, and **never switch the panel while the human is partway through a deck**. Announce a new deck in chat instead.
- When the human comments in a deck, **reply under every comment** (`> **claude:** ✅ …`, or the question answered), act on the answers, update the ledger, and refresh the panel.
- A question in a comment ("wait, can we not …?") is not an answer. Answer it in place, with the options, and hold the dependent work until the human picks.

## 4. Merging

Only on the human's go, for exactly what they said. Then, for each PR:

```sh
.wt/bin/wt-merge-green OWNER/REPO PR   # ready → wait for checks → merge pinned to the head it checked → list the runs it triggered
```

- **Pin the merge to the head commit you checked** (`--match-head-commit`). A push that lands while you wait must not merge unseen.
- Merge stacked or dependent PRs in order. Run each script in the background and act when it finishes.
- **Watch every workflow the merge triggers,** not just tests: release builds, deploys, infrastructure applies. A green PR can still break the release, and it fails silently if nobody looks. Report a failure straight away.
- After a merge, close the issues it fixed, with a comment naming the PR. That's routine. Other tracker actions need a go: filing, closing for any other reason, commenting outside your PRs, relabelling, milestones.

## 5. Secrets

- **Never print, echo, log or commit a secret.** Secrets live in a mode-600 env file outside every repo, such as `~/.config/<project>/<service>.env`.
- To get one from the human, use `.wt/bin/wt-paste-secret FILE VAR "how to make it"`. It opens a small pane with a hidden prompt. Tell the human exactly where to click to make the token, and with which scopes.
- Set CI secrets from the file through stdin (`printf %s "$X" | gh secret set NAME`). Verify a token by the HTTP status code it gets, never by showing it. Redact any output that could contain one.
- Prefer narrow tokens. Keep powerful ones (admin, token-minting) local, not in CI. If the design needs a powerful token in CI, say so plainly and offer the narrower option.

## 6. Shared, scarce things

A hardware board, a staging environment or a paid API: lanes use it **only through the project's queue or broker, and sparingly**. Simulate first, use the real thing to confirm. Check it against its known-good backup before anything risky. Anything that needs hands (power, cables, judging colour or sound) goes to the human as a short checklist.

## 7. Talking to the human

- **Keep replies short:** what's done, what's running, and what's waiting on them, as a short list or table. Give one recommendation, not a survey of options.
- When they ask "where are we", answer from the tracker and the ledger, not from memory.
- **Own mistakes in one line,** say what you did about them, and move on.
- Their `/` commands, `picks`, letters and one-word answers are answers. Act on them, then confirm.

## 8. Handing over

When the human wants a fresh orchestrator, or your context is getting long:

```sh
.wt/bin/wt-handoff NEW_NAME          # new workspace with the same repos and kits; copies drilldown/, .wt/agents/, scratch/ and your memory; prints the next steps
```

Then write `HANDOFF.md` at the new workspace's root from `templates/handoff.md`: the role, how the human works with you, the hard rules, the state of play (merged, running, open blockers), known nits not yet filed, the last IDs, and first moves. Point it at your transcript, for grep. Launch it in a new tab with `--add-dir` on the old workspace. Check that its `_common.md` names the new pane. Tell the human the tab's name, what you learned while writing the handoff, and that they can close your tab.

## The project's part

None of this is project-specific. Each project adds its own part to `_common.md` and `HANDOFF.md`:
- the queue command for its scarce resource and the backup to check;
- the workflows a merge triggers;
- where its secrets live (names only);
- its decisions log and tracker labels;
- anything that must never go into git.

If the project's `AGENTS.md` already says it, link to it rather than copy it.
