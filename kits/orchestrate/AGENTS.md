
## Orchestrating

If the human asks you to orchestrate (to run a project through agent lanes, or to "be the orchestrator"), follow the `orchestrate` skill. It builds on `subagent-tabs` for launching lanes and on `drilldown` for asks, so prime the workspace with all three: `wt kit orchestrate subagents drilldown`. Lanes you launch get every kit but `orchestrate` and `subagents`.
