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

Accounts used to drive unattended agent sessions never approve a pull request and never merge. The repository's ruleset, CODEOWNERS, required checks, and no-bypass rule are the review controls. A code-owner approval must come from a different account than the author.

## Where the rules live

- Repository-specific rules: the repository's `AGENTS.md`, `CONTRIBUTING.md`, and decision records.
- The access decision: [ADR 0008 in Agents-Skills-Roles-Oriented](https://github.com/The-Urcydo/Agents-Skills-Roles-Oriented/blob/main/docs/decisions/0008-single-owner-organization-access.md).
- Security: GitHub private vulnerability reporting on the affected repository.
- Conduct: the repository's code of conduct and its private channel form.

## Scope

This file is context, not a substitute for a repository's own rules. If this file and a repository's `AGENTS.md` disagree, the repository's rules win for that repository; raise the conflict instead of guessing.
