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

Accounts used to drive unattended agent sessions never approve a pull request and never merge directly. The repository's ruleset, CODEOWNERS, required checks, and no-bypass rule are the review controls. A code-owner approval must come from an eligible owner account different from the author.

An unattended session may execute a merge only when the human has already approved that exact head in person. The only such path is repository-specific: under [ROAT ADR 0015](https://github.com/The-Urcydo/Role-Oriented-Agent-Template/blob/main/docs/decisions/0015-delegate-merges-under-a-guard.md), ROAT's orchestrator may press merge through ROAT's own guard, which verifies the in-person approval, the reviewed head and files, mergeability, and checks before merging under ROAT's rules. This is an expressly authorized, ROAT-only merge execution; it grants no organization-wide delegation, gives agent accounts no approval power, and creates no exception for any other repository.

## Where the rules live

- Repository-specific rules: the repository's `AGENTS.md`, `CONTRIBUTING.md`, and decision records.
- The access decision: [ROAT ADR 0013](https://github.com/The-Urcydo/Role-Oriented-Agent-Template/blob/main/docs/decisions/0013-single-owner-organization-access.md).
- Security: GitHub private vulnerability reporting on the affected repository.
- Conduct: the repository's code of conduct and its private channel form.

## Scope

This file is context, not a substitute for a repository's own rules. If this file and a repository's `AGENTS.md` disagree, the repository's rules win for that repository; raise the conflict instead of guessing.
