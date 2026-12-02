# Operating and recovering a component

Use this guide for components with an operator, a production dependency or persistent state. Keep the resulting values in the team's existing runbook. Link that runbook from the deployment contract. The team that can act on a signal should own its definition.

## Define a signal that reflects user impact

Name the operation, the population measured, the source of measurements and the action an operator will take. For a UI, a successful page load may still leave users unable to submit a form. For a batch pipeline, a healthy process can still publish yesterday's data. Measure successful task completion or the age of the last reconciled publication as appropriate.

For each service objective, specify the numerator and denominator or measured distribution, the target, the time window, exclusions and expected reporting delay. Define how an operator distinguishes no traffic from missing telemetry. Record the dashboard or query, the escalation route, and the first read-only diagnostic check.

## Logging and diagnostics

### Emit consistent events

- Use stable event names and message templates. Pass variable values as typed attributes through the structured logger. Reuse the project's field names, types, and units. Use the format or protocol the collection pipeline supports, such as JSON logs or OTLP. [OpenTelemetry Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/) · [OTLP specification](https://opentelemetry.io/docs/specs/otlp/)
- Prefer compile-time or source-generated logging APIs when available and suitable, especially on hot paths. In .NET, prefer `[LoggerMessage]` source generation for supported events to avoid repeated template parsing and boxing of value types. Guard expensive field construction when the level may be disabled. For trimmed or Native AOT targets, choose compatible logging providers and enrichers and verify the published build. [Microsoft Learn on compile-time logging](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging/source-generation) · [Native AOT overview](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/)
- Record when the event occurred and its severity. Attach service name, environment, and deployed version through the logger's resource or execution context. Use UTC for human-readable timestamps and the precision supported by the pipeline. Include instance identity where it helps diagnose a failure. [OpenTelemetry Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
- Attach the active trace and span IDs when available. Use the platform's trace propagation across HTTP and messaging boundaries. For work outside a trace, use the project's operation or job identifier where correlation is needed. Apply the rules for permitted fields to all logged identifiers. [W3C Trace Context](https://www.w3.org/TR/trace-context/) · [Log data and audit records](security-privacy.md#protect-log-data-and-audit-records)

### Choose severity and report failures

Map the project's logging levels consistently across components. Choose severity according to the operation's observed outcome.

| Level | When to use it |
| --- | --- |
| Critical or fatal | The process cannot continue or the component has lost a core capability. |
| Error | An operation ends in an unexpected failure that needs investigation. |
| Warning | Recoverable degradation or unexpected behavior that merits attention. |
| Info | Significant lifecycle changes and expected outcomes useful to operators. |
| Debug or trace | Detailed diagnostics enabled at the appropriate scope and verbosity. |

- Log an unexpected exception once at the boundary that knows the outcome, such as the HTTP error handler or worker entry point. Record the exception type and retain a safe stack trace when it aids diagnosis. Treat exception messages and stack details as potentially sensitive. Classify expected validation failures, business outcomes, and routine cancellation according to their operational meaning. [OpenTelemetry exception conventions](https://opentelemetry.io/docs/specs/semconv/exceptions/exceptions-logs/)
- Page on actionable conditions that require immediate response, such as user-facing failures above an agreed threshold. Record the triggering condition and expected response in the runbook. [Google SRE monitoring guidance](https://sre.google/sre-book/monitoring-distributed-systems/)

### Operate the logging pipeline

- Prefer standard output and error streams in containers when the runtime collects them. When buffering asynchronously, bound the queue and define its overflow policy and shutdown flush behavior. Make dropped records and delivery failures observable, and document the expected behavior when the sink slows or becomes unavailable. [Kubernetes logging architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/) · [OpenTelemetry Collector resiliency](https://opentelemetry.io/docs/collector/resiliency/)
- Use metrics or summary events for repetitive work, such as per-item processing in a large batch. Sample routine high-volume diagnostics when needed. Preserve required records under the [audit policy](security-privacy.md#protect-log-data-and-audit-records).
- Keep the diagnostic query, severity defaults, temporary verbosity overrides and their expiry, sampling rules, retention, and authorized readers in the project runbook. Verify correlation, emitted fields, and sink failure behavior with the [testing standard](testing.md#specify-evidence-for-each-material-risk).

## Model failure and recovery

| Situation | What the runbook should establish | Evidence to retain |
| --- | --- | --- |
| Traffic bursts or sustained overload | Measured capacity, configured rate, burst, and concurrency limits, queue bounds where applicable, alert thresholds for saturation or rejection, and the signal that confirms recovery. See [API rate limiting](api-conventions.md#rate-limiting-and-overload-protection). | Load-test results showing admitted traffic, rejections, dependency health, and time to recover |
| A dependency slows or fails | Deadline, degraded user experience, retry owner, load limit and signal to restore normal operation | A bounded failure exercise showing downstream recovery and queue drainage |
| A stateful component becomes unavailable | Recovery time objective (maximum acceptable outage), recovery point objective (maximum acceptable data loss), backup scope and restore owner | Date and duration of an isolated restore, recovered checkpoint and reconciled business records |
| Processing stops halfway | Commit boundary, durable checkpoint, duplicate handling and procedure for resuming outstanding work | A replay or reconciliation result showing which items completed exactly as intended |
| A schema or configuration change interrupts service | Compatible application versions, last reversible step, and conditions for roll-forward or rollback | Rehearsal with representative state and a recorded decision point |

## Handoff after a recovery exercise

Record the scenario, revision, elapsed recovery time, observed data gap and unresolved customer impact. Compare actual results with the team's objectives. Assign a follow-up owner and verification date for any missed objective. Keep sensitive incident evidence in the access-controlled system referenced by the runbook.
