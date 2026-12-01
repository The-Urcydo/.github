# Organization context

This file is the shared context for every agent working in `The-Urcydo`. Read the repository's own `AGENTS.md` first; this file supplies the organization-level facts that apply everywhere.

## Accounts

Every account in `The-Urcydo` belongs to the same owner, one per home machine:

- `nguyenquocduyloc`
- `NguyenLoc231`
- `shiniroku`
- `shinkir6u`

The owner drives agent sessions from those machines. The accounts are not independent maintainers. The organization exists so the owner's machines can share repositories.

The accounts keep organization owner roles because each machine needs to create and add repositories and work across the organization. The owner accepts the broader permission that comes with the role. Organization-wide two-factor authentication is required.

## Review rule

Accounts used to drive unattended agent sessions never approve a pull request. The repository's ruleset, CODEOWNERS where the repository uses it, required checks, and no-bypass rule are the review controls. Where a repository still requires a Code Owner approval, it must come from an eligible owner account different from the author.

An unattended session may merge only when the repository's own decision record, accepted under that repository's rules, authorizes it, the merge is pinned to the reviewed head, and the repository's required checks and review status are green. The organization does not grant a general merge delegation: each repository that allows agent merges names its guard and its gate in its own rules. No agent merges outside the repository's named guard.

ROAT is the first such repository. Under [ROAT ADR 0017](https://github.com/The-Urcydo/Role-Oriented-Agent-Template/blob/main/docs/decisions/0017-agent-review-replaces-owner-approval.md), its merge gate is `ci-gate` plus an `agent-review` commit status on the exact head, with zero required approvals and only same-repository branches eligible. `agent-review` is a commit status, not a GitHub approval, and grants no approval power. ROAT's orchestrator presses merge through ROAT's guard, which checks the reviewed head and files, both gates, mergeability and checks. This grants no approval power to agent accounts and creates no exception for any other repository. The owner's accounts cannot distinguish builder from reviewer, so independence rests on the vendor/model and session recorded in the status, not on the login.

## Where the rules live

- Repository-specific rules: the repository's `AGENTS.md`, `CONTRIBUTING.md`, and decision records.
- The access decision: [ROAT ADR 0013](https://github.com/The-Urcydo/Role-Oriented-Agent-Template/blob/main/docs/decisions/0013-single-owner-organization-access.md).
- The merge decision: [ROAT ADR 0017](https://github.com/The-Urcydo/Role-Oriented-Agent-Template/blob/main/docs/decisions/0017-agent-review-replaces-owner-approval.md).
- Security: GitHub private vulnerability reporting on the affected repository.
- Conduct: the repository's code of conduct and its private channel form.

## Scope

This file is context, not a substitute for a repository's own rules. If this file and a repository's `AGENTS.md` disagree, the repository's rules win for that repository; raise the conflict instead of guessing.
