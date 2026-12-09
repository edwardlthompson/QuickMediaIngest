# Build Plan

<!-- remaining-tally -->
**Remaining:** AGENT 2 · AUTO 0 · HUMAN 0 · ADB 0 · **2 open**
<!-- /remaining-tally -->
> Open work only. Finished sprints: [COMPLETED_TASKS.md](COMPLETED_TASKS.md). Alignment: `docs/BOOTSTRAP_ALIGNMENT.md`.

**Release:** v1.5.0 · **Template:** v1.5.0 · **Tests:** 360 (Release)

<!-- product-brief-sync:begin -->
> Read `AGENT.md` before any sprint row.

**One-liner:** Ingest photos and videos into dated, shoot-based folders
**Do not drift:** ingest, photos, videos, wpf, foss
<!-- product-brief-sync:end -->

## Legend

| Label | Owner |
|-------|-------|
| `[AGENT]` | Cursor Agent — code, docs, tests, CI |
| `[HUMAN]` | Human — OAuth, optional UI glance, push approval, deferred CI policy |
| `[ADB]` | Human — Android device/emulator testing (N/A for this product) |
| `[AUTO]` | CI, Dependabot, gate scripts |
Status: 🔲 open · ✅ done · ❌ blocked — format `🔲 [OWNER] Description`. Done rows leave this file for `COMPLETED_TASKS.md`.

## Sequential lane

Avalonia is a second **view**, not a fork. Do not compile `MainViewModel` into Desktop. Keep `.cursor/stack-selection.json` as `dotnet-wpf`. Specs: `docs/features/ingest-chrome.md`, `docs/features/linux-parity.md`.

_(none open — history in [COMPLETED_TASKS.md](COMPLETED_TASKS.md))_

### Local agent (This Computer)

Standing queue for This Computer. Rows: `🔲 [AGENT][LOCAL] … — scope: path`.

<!-- local-agent-lane:begin -->
- 🔲 [AGENT] Rebuild on .NET 8.0.34 SDK/runtime — scope: global.json,Directory.Build.props (news P1, 2026-11-13) https://devblogs.microsoft.com/dotnet/dotnet-and-dotnet-framework-november-2026-servicing-updates/
- 🔲 [AGENT] Move to .NET 10 LTS (net10.0/net10.0-windows, SDK 10.0.116+, Microsoft.* 10.0.16) and replace the 8.0.422 pins — scope: global.json,Directory.Build.props,.github/workflows/ (news P1, 2026-12-09) https://devblogs.microsoft.com/dotnet/dotnet-and-dotnet-framework-december-2026-servicing-updates/
<!-- local-agent-lane:end -->

### Cloud agent (Cursor Cloud)

Standing queue for Cursor Cloud. Rows: `🔲 [AGENT][CLOUD] … — scope: path`.

<!-- cloud-agent-lane:begin -->
_No cloud agent items._
<!-- cloud-agent-lane:end -->


## Ongoing Maintenance

_(none open — history in [COMPLETED_TASKS.md](COMPLETED_TASKS.md))_

## Parallel lane

_(none — Sequential lock first; `/scope` only after a feature’s public API is locked)_

## Human & device (after automation)

_(none — history in [COMPLETED_TASKS.md](COMPLETED_TASKS.md))_

## Before you ship

```powershell
.\scripts\run-human-signoffs.ps1              # full automated pass
.\scripts\run-human-signoffs.ps1 -PublishedExe  # + portable exe libvips smoke
$env:QMI_ALLOW_PUSH='1'; .\scripts\run-human-signoffs.ps1 -Push -WaitCi 300

```

| Check | Command |
|-------|---------|
| Human sign-offs | `.\scripts\run-human-signoffs.ps1` |
| LAN FTP smoke (optional) | `.\scripts\smoke-human-verification.ps1` |
| WPF feature gates | `bash scripts/feature-gate.sh --stack dotnet-wpf` |
| Pre-release | `bash scripts/pre-release-gate.sh` |
| Human backlog automation | `.\scripts\automate-human-backlog.ps1` |
## Archive

Finished work lives in [COMPLETED_TASKS.md](COMPLETED_TASKS.md). Do not keep completed sprints or ✅ rows on this board.

## Open PRs

<!-- open-prs-sync:begin -->
_No open Dependabot or Release Please PRs._
<!-- open-prs-sync:end -->

### Template gaps (synced)

> Auto-managed. Do not hand-edit inside the markers.

<!-- template-gaps-sync:begin -->
_No template gaps._
<!-- template-gaps-sync:end -->

