# API conventions

## Describe the contract from the consumer's perspective

Include the owner, consumer, supported versions, input and output examples, and the point at which success is durable. Specify field meanings, units, time zone, precision, identity, ordering, bounds, and the differences among absent, empty and null values. Publish a failure example that tells the consumer whether retrying is safe and how to correlate a failure with operator diagnostics.

| Boundary | Additional details to include |
| --- | --- |
| HTTP | Method, path, authorization scope, content type, status codes, pagination stability, cache behavior and concurrency conditions. Use [OpenAPI 3.2.1](https://spec.openapis.org/oas/v3.2.1.html) where supported. For structured errors using [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457), document problem types and extension fields that clients can rely on. |
| Events | Sender, receiver, channel, message identity, schema, delivery guarantees, ordering scope, replay window and handling of unprocessable messages. [AsyncAPI 3.1.0](https://www.asyncapi.com/docs/reference/specification/v3.1.0) describes channels, operations and messages. Record broker-specific guarantees alongside the description. |
| Files, views and datasets | Encoding, keys, row meaning, freshness, completeness marker, late corrections, deletion signals and the owner's reconciliation method |
| Commands and libraries | Arguments, defaults, return and exit semantics, diagnostic output, side effects, concurrency guarantees and compatibility of persisted results |

## Evolve a contract

Inventory the readers and writers that can coexist during rollout. Check an old consumer with new output and a new consumer with old input when both combinations are supported. An added enum value can break an exhaustive consumer even when the schema still validates. For a breaking change, identify the replacement, migration example, supported overlap, usage signal and owner of retirement. Pin the description format to the version your validation and generation tools can read.

## Implementation conventions

- Preserve backward compatibility unless the task explicitly authorizes a breaking change.
- Validate untrusted input at the boundary and return stable, actionable errors without leaking internals or secrets.
- Keep authentication separate from authorization, and enforce authorization on the server for every protected operation.
- Use consistent resource names, status semantics, pagination, idempotency, and error shapes across neighboring endpoints.
- Treat retries and duplicate delivery as normal for networked systems; make mutating operations idempotent where the domain permits it.
- Update contract tests and public documentation whenever request, response, event, or error behavior changes.

## Rate limiting and overload protection

- Apply admission limits before expensive work. Use a policy suited to the operation and the resources it consumes. A token bucket can admit a controlled burst while limiting sustained arrivals. Use concurrency limits for expensive or long-running work, and bound the depth and wait time of any queue. Set limits against measured service and dependency capacity. [ASP.NET Core rate limiting](https://learn.microsoft.com/en-us/aspnet/core/performance/rate-limit)
- Define who shares each limit. Use per-client, per-tenant, or per-operation policies where fairness matters, and a service-wide budget where a shared dependency needs protection. Document whether enforcement is per replica or across the service and verify the effective aggregate limit. Keep numeric limits configurable. [Google SRE guidance on handling overload](https://sre.google/sre-book/handling-overload/)
- For quota rejections, return HTTP `429 Too Many Requests` or gRPC `RESOURCE_EXHAUSTED`. Document when callers may retry, and include HTTP `Retry-After` when a retry time is known. For retry-safe operations, have clients honor server retry guidance and use bounded exponential backoff with jitter to spread retry traffic. [RFC 6585](https://datatracker.ietf.org/doc/html/rfc6585#section-4) · [gRPC status codes](https://grpc.io/docs/guides/status-codes/) · [gRPC retry guidance](https://grpc.io/docs/guides/retry/)

Record capacity targets and alert thresholds in the project runbook. Verify the policy with representative burst and overload tests. [Operational readiness](operational-readiness.md#model-failure-and-recovery) · [Testing standard](testing.md#specify-evidence-for-each-material-risk)
