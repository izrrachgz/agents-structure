# Code style

## What the component owner should record

Describe the component in terms of the outcome it owns, its callers, and its durable state. Identify its source of truth, the unit of change, and the rule that must hold after every successful change. Include one local example. For an import job, that rule might be “replaying an accepted batch preserves the number of accepted records.” Link to the implementation and the check that establishes the rule.

| When the component owns | Record the design decision | Evidence a maintainer can inspect |
| --- | --- | --- |
| A user interaction | Entry and completion states, keyboard and focus behavior, pending and interrupted work, and how the user recovers their input | An interaction example covering a failed save and a successful retry |
| Shared behavior or a service | Which layer validates input, authorizes the actor, commits state, and reports failure | A caller-to-commit trace showing when success becomes observable |
| Persistent data | Stable identity, units, null semantics, uniqueness, transaction boundary, retention owner and deletion behavior for derived copies | A schema constraint or equivalent invariant plus the migration that preserves existing records |
| A job or integration | Ordering assumptions, deadlines, retry owner, duplicate detection and the checkpoint used after interruption | A worked example of a partial batch resumed after a restart |
| Infrastructure or configuration | Source of desired state, scope of the change, treatment of drift and how operators recover previous state | A reviewed plan or equivalent before-and-after comparison |

For consequential tradeoffs, record the alternatives considered, the measurement that informed the choice, and the condition that would justify revisiting it. For a latency or capacity target, specify the operation, workload, percentile and measurement window. Decide which diagnostics operators need and which fields must be redacted before collection.

When a component processes sensitive data, identify the minimum fields each consumer needs, who may read or change them, where copies persist, and how a retention or deletion decision propagates. For security-sensitive dependencies, record their source, update owner and the check used to accept an update. The [NIST SSDF](https://csrc.nist.gov/projects/ssdf) provides a framework for selecting secure development practices.

## Implementation conventions

- Follow the conventions already established in the nearest production and test files.
- Use clear domain names and small, cohesive units. Group files and folders by feature, component, or responsibility using the surrounding codebase's conventions. Keep generated and hand-maintained files in their established locations.
- Give each new or changed class, method, and delegate declaration a brief documentation comment in the language's customary form, such as C# XML documentation or Python docstrings. State its purpose and keep public behavior explicit by documenting important caller obligations, side effects, or cancellation behavior. Explain the rationale and invariants of complex code blocks in nearby comments.
- Give meaningful string, numeric, and other literals descriptive names. Use constants or typed values for stable rules, typed options for values callers set, and the existing configuration system for deployment-specific values. Keep each value and its default in one authoritative place.
- Handle errors at the layer that has enough context to recover or produce an actionable message.
- Use the project's structured logger for operational diagnostics. Follow the [logging and diagnostics standard](operational-readiness.md#logging-and-diagnostics) for event fields, severity, and error reporting.
- Apply the boy scout rule in legacy code you already touch. Make a small, verifiable improvement when practical and check that behavior stays consistent. When cleanup would require substantial effort or broaden the patch, report it as follow-up work.
- Use the repository formatter and linter when they exist; do not hand-format against generated output.

## Reusable task commands

When completing a deployment, benchmark, API collection run, or similar repeatable task, leave a callable script or project-native command when feasible. Reuse a suitable existing entry point. If one is needed, save it in the project's established location and make run-specific values configurable. Verify the documented invocation within the task's authorized scope.

Update the maintained documentation closest to the task, such as the deployment contract, runbook, or benchmark guide. Record the script or command location, working directory, exact invocation, prerequisites, inputs, and expected outputs or side effects. For a benchmark, record the workload and settings needed for comparable runs.

Always tell the requester in the final report which command was added, updated, or reused. Include how to run it and link to its documentation. If a reusable command was impractical, explain why.

## Frontend components

- Keep UI files focused on rendering, interaction, and presentation state. Keep field-level form checks such as required fields and input format close to the form for immediate feedback before submission. Place business rules and unrelated validation in the owning application or domain module. Enforce rules for submitted data at the trusted boundary.
- Keep the UI thread available for input and rendering while data loads. Use native asynchronous I/O for fetches and a worker or background executor for substantial CPU-bound work. Apply results through the framework's required UI context. [Async work and synchronization](design-performance.md#use-asynchronous-work-and-synchronize-shared-access) · [HTML standard on Web Workers](https://html.spec.whatwg.org/multipage/workers.html)
- Show a perceivable loading state while data is pending. Prefer skeletons that reserve space and match the expected content when the layout is known. Treat skeleton shapes as decorative and provide accessible loading status text. Give empty and error states their own feedback. [WCAG guidance on status messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)
- For an action that calls the backend or starts expensive work, prefer one active operation per action. On the first valid activation, set its pending state synchronously before starting work and disable the trigger immediately. Use the same pending guard for clicks, keyboard shortcuts, and form submissions so they cannot start duplicates. Keep unrelated controls usable.
- Keep the original action disabled until the operation succeeds, fails, or cancellation settles. Offer a clearly labeled, keyboard-accessible Cancel action when the active operation can accept cancellation. If the same control switches to Cancel, make cancellation its sole action. If a brief minimum disabled interval helps stabilize loading feedback, restore the original action after both the interval and the operation have ended. Apply its normal eligibility rules when restoring it.
- Use the framework's cleanup lifecycle when a component is unmounted or destroyed, and when a subscription or load is replaced. Cancel pending work where supported, unsubscribe handlers, clear timers, and release owned resources such as workers. Guard against obsolete results updating a disposed component or replacing newer data.
