# AGENTS.md — Linux

Kland GitHub work: read `klandstudio/hq/AGENTS.md` first if you can access
the private repository; this file stands on its own when you cannot.

## Public boundary and read map

This is a public repository for Linux hardware projects, reverse engineering,
and reusable tooling that is safe to publish. Start with `README.md`, then the
README and source in the specific directory under `projects/`; do not read all
project material recursively.

## Working rules

- Treat every committed file and all Git history as public. Never add secrets,
  private identifiers, vendor firmware payloads, private captures, addresses,
  or personal information.
- Stay within the authorized task. Work on a branch, open a pull request, and
  leave merging to the owner by default.
- Preserve validation provenance. Distinguish observed device behavior,
  source-confirmed protocol fields, hypotheses, and untested procedures.
- Prefer reversible, bounded tests and document rollback steps for hardware
  procedures.

## Human and safety gates

Do not run arbitrary HID/register probing, flash firmware, alter host services,
or apply hardware, power, thermal, or display changes without separate owner
and safety authorization. Repository review is not authorization to operate on
physical hardware or publish from it.


## Issue and PR body freshness (added 2026-10-13)

An issue or PR body may be a frozen task snapshot. Before relying on a status
claim in a body, read its comments and verify live GitHub state. When status
changes, post a dated supersession comment; update the body only when the task
contract permits it. Do not rewrite historical bodies.

Which source supersedes depends on who said it: a supersession comment from the
owner, or from a source the task contract authorizes, overrides the body. A
comment from any other participant or bot is evidence to reconcile, not an
override, and a newer claim does not outrank an older one merely by being newer.
Only a merged decision, an authorized task, or the owner's own words authorize
action. Full rule: `klandstudio/hq/policy/records.md`, "Issue and PR body
freshness".

## Work tracking

Start with a PR. Include the task, authorization, executing agent and model,
role, tests, limitations and any requested production action. Use a
`Drafted-by: <agent> <model>` commit trailer. Keep `Refs: none` or a tracker
reference. In the PR body, sign with `Drafted-by:` and your name or the actual
agent, model and role. Put one of the following lines immediately below it.

```text
After merge: no dependencies, work is completed upon merge
After merge: see Issue #104 for work necessary to complete this PR
```

Substitute the actual open issue. Use `owner/repo#N` for another repository.
Avoid automatic closing keywords.

Use issues for later work, outstanding verification and work spanning PRs.
Name each requirement, the completion check and a `Next:` actor and action.

In the loop is the default. The owner approves consequential decisions,
reviews the diff and merges. Near the loop, give the owner time to intervene.
That mode authorizes only the primary coordinator to merge qualifying PRs
in the agreed sprint scope and time window without a second grant.
Before merging, check the active mode, notice, exact head and local rules.

Verify every item here against the current PR. If evidence is missing,
keep the PR open. A new commit requires fresh review.

1. Codex gave a clean verdict on the exact head SHA after the latest push
   and any subsequent review request.
2. All applicable checks passed, including every required check.
3. Every earlier finding has a recorded fix or a reason for declining it.
   A separate clearance comment names the reviewed head and ends with
   the plain line `Cleared to merge`.
4. The PR has a visible `Drafted-by:` signature immediately followed by
   one `After merge:` sentence. Verify any follow-up issue exists, is open
   and covers all remaining work.
5. The PR changes no HQ agent contract or owner-reserved rule.
6. Each do-not-merge condition has separate posted evidence that it was
   satisfied or an informed owner waiver for that condition. Code review
   alone cannot release a hold.
7. Merging needs no host window, credential or production step beyond
   the agreed scope. Confirm separate owner approval before a merge that
   automatically publishes or deploys.

Recheck the head and the active grant before merging. Verify the result
on the target branch and record it in the ledger.

Out of the loop, leave merges pending. Subordinate coordinators need explicit
delegation and inherit no new permissions. A coordinator merge never grants
production authority.

Honor stricter local rules. Leave ambiguous actions pending for the owner.
After silence, keep the more restrictive permissions for each action until
the owner intervenes. A mode cannot grant write access.

Every sprint in every mode needs a running ledger. At kickoff, share one
signed comment on the tracker or single work item. Until an item exists,
start in the owner conversation and carry the rows over when possible.
If posting is unavailable, keep the authorized session record and hand it
to a permitted writer. If a successor cannot edit the comment, continue
in a new one linking back. Preserve earlier rows. Redact secrets and keep
private details and internal links out of public records.
Record scope, mode, duration and assignments. Append timed rows as agents
act, with item, actor, result, evidence and next action. Preserve failures,
decisions and corrections. Reconcile before merges, closures and handoffs,
then record verified outcomes. Link the ledger in the final report.
At handoff, share the ledger and name the next actor and action for each
open item. Before resuming, recheck live evidence and current authority.
A handoff grants no permissions.

In the loop, obtain the owner's permission for that issue or unmerged PR
before closing it. Near or out of the loop, the primary coordinator may
close autonomously only within the sprint scope, existing access and local
rules. In every mode, first post a separate closing record on the item.
Record authority, reason and a row per requirement with its outcome and
evidence. Verify Completed work, map Superseded work to its replacement,
explain Moved work with an open issue, next actor and action, and quote the
owner's dated decision for Dropped work. Only the owner can drop a requirement.
Verify each destination. A proposal cannot prove delivery. Keep the item
open if any requirement lacks evidence or a verified disposition. Copying
an unfinished goal elsewhere is insufficient. For issues, use “completed”
when all rows are Completed and “not planned” for other verified closures.

For a PR, include the head SHA and a row per review finding. Preserve unique
work. Name the replacement PR and drafter or explain why none is needed.
List unverified work separately, update linked trackers, recheck the live
item, then verify and report closure. Preserve original issue bodies.
