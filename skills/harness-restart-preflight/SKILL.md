---
name: harness-restart-preflight
description: Check whether an agent harness, desktop client, runner, or host can be safely restarted or updated. Use when active tasks, workers, background processes, unsaved work, automated jobs, or local worktrees may be affected. This skill does not authorize a restart.
---

# Harness Restart Preflight

Return a current, evidence-backed verdict for the exact restart boundary: READY, WAIT, or UNKNOWN. A saved chat is not proof that its worktree, active workers, or external operations will survive a restart.

## 1. Establish the boundary

Identify the application, harness, runner, or host being restarted, its version if available, the reason for restarting, and which local and remote workloads depend on it. A desktop application restart is different from a host reboot, a CLI restart, or a plugin update. Check authoritative current documentation when behavior depends on the version; do not assume tasks survive because they are remote.

Read-only by default. A request to assess readiness does not authorize stopping processes, running backups or exports, committing or stashing files, changing schedules, or installing updates. Keep existing permissions; do not inspect unrelated conversations or reveal credentials, environment variables, or full command lines that may contain secrets.

## 2. Inventory affected work

Use the actual host's supported task/status tools or interfaces. Cover all affected projects, not just the current session. A recent-task list with pagination or a visibility limit is not a complete inventory.

- Identify relevant tasks, workers, child processes, background commands, builds, tests, training jobs, transfers, and Git operations. Read status and metadata first; inspect only the details necessary to establish independence or risk.
- An executing task, pending approval or input that will resume an affected action, unfinished handoff, or in-flight external operation is a blocker. An idle parent does not prove that its children are idle. Silence or low CPU usage does not prove completion.
- Separate independently running remote jobs from jobs controlled through a local runner, proxy, or tunnel. Confirm that independence rather than assuming it.
- Check accessible scheduled jobs and queued continuations that could begin in the expected restart window. Do not disable or reschedule them. The mere existence of a later scheduled task is not a permanent blocker.
- Check for unsaved editor buffers, drafts, in-memory state, and worktrees that depend on the harness. A saved dirty or untracked file does not automatically require a commit or stash, but verify that the actual worktree and required files will remain accessible. Chat history, an artifact preview, or one backed-up session does not establish that all work is preserved. If necessary and authorized, compare precise worktree paths, current refs and status, and verified backup or export evidence. Do not silently clean up or move files.
- For an interrupted payment, deployment, migration, or other external operation, reconcile its outcome before any retry. A restart is not a recovery protocol.

If the user only wants to restart one surface, avoid auditing unrelated systems. If a confirmed blocker is found, report WAIT promptly and identify any remaining coverage gaps. Do not wait for a stalled job to finish unless requested.

## 3. Refresh before reporting

Immediately before a READY verdict, recheck the affected task inventory, previously active or ambiguous workers, relevant background operations and upcoming triggers. A new job or contradiction invalidates the earlier snapshot. Exclude only the precisely identified read-only preflight itself, after its own helpers have finished.

Report the timestamp and scope. Treat readiness as a short-lived snapshot for immediate action, not a lock on new work or a guarantee of zero risk. Ask the user to avoid launching additional tasks during the check. If new work starts or the result becomes stale, reassess.

## 4. Verdict

| Verdict | Condition | Report |
| --- | --- | --- |
| WAIT | Known affected work, unsaved state, or conflicting imminent operation | Name the blocker, fresh evidence, and what must finish or be preserved. |
| UNKNOWN | No confirmed blocker but incomplete, stale, or ambiguous coverage | Name the missing evidence and the cheapest way to resolve it; do not imply safety. |
| READY | Affected scope covered, no unresolved blocker, sufficient preservation evidence, fresh final snapshot | Scope, timestamp, checks, any temporary-service caveats, and immediate next step. |

If a blocker and coverage gap both exist, use WAIT and disclose the gap. A completed backup and restart readiness are separate claims. A READY verdict does not itself execute or authorize the restart; do so only if the user has requested that action and the final check still holds.

## Worked checks

- A completed parent task has an active child writing to a worktree: WAIT, even if the chat transcript is saved.
- A remote training job is verified independent of the desktop client; the local checkout is preserved and no other affected work is active: it need not block the desktop restart.
- Only the current project's task list is visible, but a restart affects all projects: UNKNOWN, unless a visible blocker already warrants WAIT.
- A draft lives only in an unsaved editor buffer, or a temporary worktree's survival is unverified: do not declare READY merely because the latest chat message was saved.
