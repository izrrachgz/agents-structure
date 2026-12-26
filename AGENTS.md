# Repository instructions

This repository uses Codex-native project guidance. Keep this file concise and put detailed standards in `docs/standards/` or a focused skill under `.agents/skills/`.

## Working agreements

When adopting this scaffold, fill in the project purpose, owning team, component
boundaries, supported consumers, and location of the operational runbook here.
Include the exact working directory and command for local setup, a focused
check, and the full CI check. Link to the maintained source when these differ
by component. Identify which paths are generated and where their inputs live.
Keep environment-specific thresholds and release steps in the deployment contract.

- Read the applicable `AGENTS.md` files and the files directly relevant to the task before editing.
- Preserve user changes and keep each patch focused on the requested outcome.
- Prefer the repository's existing tools and conventions. Do not add a production dependency without explaining why it is needed.
- Run the narrowest meaningful validation after a change, then expand validation when the risk justifies it.
- For repeatable tasks such as deployments, benchmarks, and API collection runs, follow the [reusable commands standard](docs/standards/code-style.md#reusable-task-commands).
- Report changed files, validation performed, and any unresolved risks.

## Standards routing

- For implementation work, read `docs/standards/code-style.md`.
- For feature design, technology choices, algorithms, data structures,
  concurrency, resource lifetimes, or cancellation, read `docs/standards/design-performance.md`.
- For dependency injection, service lifetimes, or composition changes, read `docs/standards/dependency-injection.md`.
- For designing or refactoring relational queries, read `docs/standards/database-queries.md`.
- For database design and SQL authoring, use [database-design-general](.agents/skills/database-design-general/SKILL.md) and follow its guide for the target engine.
- For relational query performance and index changes, read `docs/standards/database-indexing.md`.
- For changes to durable state, production dependencies, logging, or service health, read `docs/standards/operational-readiness.md`.
- For test changes or behavior fixes, read `docs/standards/testing.md`.
- For changes to a consumer contract (HTTP, events, files, commands, datasets, or shared libraries), read `docs/standards/api-conventions.md`.

## Security and operations

- Projects adopting this scaffold must implement and verify the security and privacy controls applicable to their software under ISO/IEC 27001:2022 and ISO/IEC 27701:2025. Follow the [adoption standard](docs/standards/security-privacy.md) to establish scope, retain evidence, and resolve gaps.
- When handling untrusted input, rendering external content, running executables, or integrating model tools, follow the [secure implementation practices](docs/standards/security-privacy.md#secure-implementation-practices).
- Never commit credentials, access tokens, private keys, or populated local environment files.
- Treat production changes, destructive data operations, releases, and deployments as approval-gated actions.
- Do not weaken security checks merely to make validation pass.

## Code review rules

- Prioritize correctness, security, behavior regressions, compatibility, and missing tests.
- Lead with actionable findings tied to concrete files and behavior.
- Avoid style-only findings when an automated formatter or linter should enforce them.

## Reusable workflows

Use UB Mode as the primary workflow for writing or changing code, including
defect fixes and refactors. Read `.agents/skills/ub-mode/SKILL.md` before
implementation and follow it wherever another implementation workflow overlaps.
Keep commits, pushes, and worktree cleanup within the authorized scope.

Before implementing a feature, enhancement, or bug fix, share a brief plan
divided into phases with the checks for each phase. Skip the upfront plan only
when the requester explicitly asks to start implementation immediately.
Verify existing behavior as each phase lands. If a regression cannot be avoided
within scope, tell the requester as soon as it is identified and include the
affected behavior and verification in the final report.

- `$ub-mode` for implementation, test-first development, and refactoring.
- `$fix-issue` for reproducing and diagnosing a defect. Use it alongside UB Mode when a fix needs additional diagnosis.
- `$review-change` for read-only change review.
- `$deploy` for deployment preparation or execution.

Custom read-only agent roles are defined in `.codex/agents/`. Use subagents when the user asks for delegation or when an approved workflow explicitly calls for independent parallel review.
