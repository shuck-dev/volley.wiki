How the agent system that helps build Volley! is shaped, and what it's allowed to do. The runtime reference (role rosters, commit templates, tier table) lives in [`ai/swarm/README.md`](Ai-Swarm-README); the protocol material lives in [`ai/skills/gru/dispatch.md`](Ai-Skills-Gru-Dispatch), [`ai/skills/minions/commits.md`](Ai-Skills-Minions-Commits), and [`ai/skills/minions/reviewers.md`](Ai-Skills-Minions-Reviewers). What's in flight reads off Linear's `Dispatched` state and `gh pr list`, not a tracked board. This folder is the design layer above all of those.

| Doc | Purpose |
|---|---|
| [Swarm Architecture](Ai-Swarm-Architecture) | The ten-stage mission lifecycle (interrogate through cleanup), then the rationale: the Gru-and-minions model, two pools, scratchpad layout, worktree discipline, session tiers, PR verdict flow, and the open spikes still in motion. |
| [Dispatcher Focus and WIP](Ai-Dispatcher-Focus-and-Wip) | Why the dispatcher caps its own open coordination threads and parallelises through fan-out: the throughput math, the switching tax, and the orchestrator-worker evidence. |

Related research, kept under [`research/`](Research-the-Case-for-Open-Development): the open-development essay touches on what stays human in the work as AI takes over the boilerplate.
