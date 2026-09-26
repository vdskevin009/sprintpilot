# SprintPilot

## Requirements source of truth

Read `REQUIREMENTS.md` before planning or changing SprintPilot. Treat it as the canonical source for product intent, scope and requirement status.

For every user-requested change:
- identify affected requirement IDs, or add a new stable ID before/with implementation;
- do not mark a request implemented merely because it was discussed;
- update requirement status and implementation notes together with the code change;
- if a newer explicit decision conflicts with an older requirement, preserve the older item and mark it `Superseded`;
- record ambiguity under **Open questions / Needs confirmation** instead of inventing behavior;
- after merge/verification, update the requirement code reference so it stays aligned with the repository.

## Automatic GitHub work tracking

Apply the cross-project workflow defined by `vdskevin009/ai-control-plane` automatically. Kevin does not need to explicitly ask for tracking.

For every software request:
- search for an existing matching open Issue; update/use it if present, otherwise create a new Issue in this repository before or during implementation;
- use the Issue as the operational work item and keep its status truthful (`Backlog → Ready → In Progress → Testing → Verified → Done`, or the closest available equivalent);
- update `REQUIREMENTS.md` only when the request creates or changes durable product, business, architecture, safety, or long-lived behavioral truth;
- reference the Issue from implementation PRs/commits and reference affected requirement IDs when applicable;
- do not treat merge as verification; run applicable checks and keep partial, blocked, unsafe, or unverified work open with an explicit explanation;
- never leave an accepted software request only in chat.

Read `README.md` and relevant files under `docs/` before changing behavior.

Azure DevOps is the source of truth. SprintPilot must remain a companion that makes work safer and faster, not a second authoritative work-item store.

Preserve explicit review before Azure DevOps writes. Keep revision-safe writes, truthful success/failure reporting, visible-item scoping for bulk/AI actions, and conservative cleanup rules.

Do not expose PATs to the browser or logs. Preserve loopback-only local hosting and the existing Windows credential/session protections.

Run the relevant release checks before claiming completion:
- `dotnet build SprintPilot.sln -c Release`
- `dotnet run --project tests/SprintPilot.UnitTests -c Release --no-build`
- `dotnet run --project tests/SprintPilot.IntegrationTests -c Release --no-build`
- publish `src/SprintPilot.Web` when delivery behavior changes.

Do not claim AVD/browser/real-tenant behavior was verified unless the corresponding acceptance check actually ran.
