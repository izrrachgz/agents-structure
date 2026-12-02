# Testing

## Specify evidence for each material risk

Write each acceptance case as a starting state, action and observable outcome. Name the test boundary and the command or CI job that exercises it. A useful check for an interrupted update observes both the answer returned to the caller and the state a second caller can read. Select cases from the following table according to the change.

| Change | Representative case | Observable pass condition |
| --- | --- | --- |
| User workflow | Complete the critical path using a keyboard, trigger an input error, then correct it | Focus stays usable, the error identifies the field, and completion is perceivable. Map the result to applicable [WCAG 2.2 criteria](https://www.w3.org/TR/WCAG22/). |
| Async UI loading | Delay the response, interact with the UI, then navigate away or start a newer load before the first one finishes | Loading feedback is perceivable, the UI stays responsive, owned resources are released when their scope ends, and the obsolete result cannot update the view |
| Pending UI action | Hold the response and attempt to repeat the action by mouse and keyboard. Exercise success, failure, and cancellation where supported. Use a controlled clock if the UI applies a minimum disabled interval. | One operation starts, unrelated controls stay usable, Cancel works only when available, and the original action returns after settlement and any minimum interval, subject to its normal eligibility |
| Access or ownership | Two synthetic principals with different scopes request the same record | The authorized principal succeeds and the denied request discloses no protected fields or state changes |
| Data evolution | Upgrade a representative previous schema containing missing and legacy values, interrupt the backfill, then resume | Counts, constraints and domain totals reconcile. Readers supported during rollout still work. |
| Relational query refactor | Compare results before and after on data with duplicate matches, nulls, or tied sort keys as applicable | Output names, values, row counts, duplicates, and any promised order or pagination match the existing contract |
| Relational index change | Compare before-and-after plans and read and write costs on representative data and parameters. Rehearse the migration on a representative table when build or lock time matters. | Query results and constraints match the intended behavior, the target workload meets its performance goal within the agreed write and storage budget, and the migration meets its operational limits |
| Concurrent or retried work | Deliver the same logical operation twice, including after its first response is lost | The final state and externally visible side effects satisfy the documented duplicate-delivery contract |
| Rate limiting and overload | Send a short burst followed by sustained overload from representative callers. Exercise multiple replicas and client retries where applicable. | The intended burst is admitted, limits hold across their documented scopes, in-flight and queued work stay bounded, rejection and retry guidance match the contract, and the service recovers when traffic subsides |
| Shared-resource synchronization | Contend for the same resource, then cancel a waiter or fail a holder | The protected invariant and concurrency limit hold, and later work can acquire the resource |
| Dependency wiring or lifetime | Start the application with representative registrations. Exercise affected entry points in separate scopes and include failure or cancellation when cleanup is at risk. | The intended implementation is resolved, per-operation state stays isolated, and each owner releases its resources when its scope ends |
| Cancellation or resource ownership | Interrupt work after it acquires a resource or stages a write. Exercise cancellation around a commit boundary when applicable. | Owned resources are released, the reported outcome matches what became durable, and independent work can continue. |
| Diagnostic logging | Follow a request or job across an affected boundary. Capture emitted records for an expected outcome and an unexpected failure using synthetic sensitive values. | Event names and fields match the schema, available context correlates across the boundary, the unexpected failure is recorded once, and disallowed values are absent |
| Log delivery | Slow or disconnect the sink and exercise the overflow policy under representative load | Resource use stays within documented bounds, delivery failures or drops are observable, and required records follow their documented failure-handling policy |
| Logging in trimmed or AOT builds | Publish a supported trimmed or AOT target and exercise an operation that emits a structured event | The shipped build emits the expected event and fields through the configured provider |
| Operational change | Apply the proposed configuration in an isolated environment, then exercise recovery | The intended resources change, the health probe observes a real operation and the recovery procedure restores the stated service level |

Record the revision, fixture or seed, relevant environment differences, expected result and actual result. Use synthetic or sanitized fixtures. Where mocks replace an important boundary, identify the integration or contract check covering that boundary. For performance claims, compare equivalent workloads and report sample size, tail latency, errors and resource use alongside the baseline.

For a flaky failure, preserve the first failure evidence, repeated-run count and suspected dependency. Give a quarantined case an owner, a restoration condition and a record of the coverage gap. For accessibility, combine automation with manual checks for focus order, accessible names and status announcements where applicable.

## Running the checks

- Reproduce a defect before fixing it when practical, then add or update a test that fails for the original behavior.
- Test externally observable behavior and meaningful invariants rather than private implementation details.
- Cover important success, failure, authorization, and boundary paths in proportion to risk.
- Check existing behavior affected by each implementation phase, including supported callers and previously stored data when relevant. Record any unavoidable regression and the checks that establish its impact.
- Keep tests deterministic. Control time, randomness, network access, and shared state at their boundaries.
- Run the narrowest affected tests first. Run broader suites when shared code, public contracts, or high-risk paths change.
- Never delete or weaken a valid assertion only to make a suite pass; explain genuine contract changes.
