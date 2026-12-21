The build and delivery pipeline. How assets get to the game, and how the game gets to a player.

| Doc | What it covers |
|---|---|
| [Asset Versioning](Ci-Asset-Versioning) | Where binary assets live and how they are split between required and opt in. |
| [LFS Proxy](Ci-Lfs-Proxy) | The Cloudflare Worker fronting R2, the auth model, and the preview and release split. |
| [Web Export](Spikes-2026-04-22-Web-Export-Threading) | The threaded web build. |
| [Settings](Ci-Settings) | The settings autoload and screen. |
| [Overnight bug bot](Ci-Bug-Bot) | The workflow that diagnoses a triaged bug, shows it in the job summary and writes it to Linear on a real run. |
