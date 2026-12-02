# Dependency injection

## Make required dependencies explicit

- Inject required collaborators through the constructor so instances are ready to use after construction. Keep constructors and registration factories fast and deterministic. Move network calls, queries, file I/O, background work, and substantial logging to explicit startup or operation paths that can handle failure and cancellation. Reserve method or property injection for genuinely optional hooks or framework entry points. Pass operation-specific inputs as ordinary method parameters. [Microsoft dependency injection guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)
- Treat a long constructor parameter list as a reason to review responsibilities. Extract cohesive behavior or policies when a class uses dependencies for unrelated work. Keep dependencies visible in the resulting interfaces or constructors.
- Prefer focused interfaces or function contracts at boundaries where consumers need substitution or isolation. Keep concrete types, value types, or pure functions where they express the dependency clearly. Bind and validate typed configuration at the composition boundary and pass those options to consumers. [Microsoft options pattern](https://learn.microsoft.com/en-us/dotnet/core/extensions/options)

## Match lifetime to ownership and concurrency

Use the narrowest lifetime that fits the service's state and ownership. Verify the actual container's scope and disposal semantics. [Microsoft service lifetimes](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/overview#service-lifetimes)

| Lifetime | Typical use | What to check |
| --- | --- | --- |
| Transient | A fresh instance per resolution. | Repeated creation costs are acceptable. A consumer that retains the instance extends its effective lifetime. |
| Scoped | One instance per request, message, or unit of work. | Scoped state stays within its owning operation. Concurrent operations use separate scopes when their work requires isolation. |
| Singleton | One shared instance for its owning container's lifetime. | The service and its retained dependencies support concurrent use as needed. Keep per-operation state out of it and bound retained data. |

- Inspect the whole dependency chain for captive dependencies. Keep scoped services out of singleton fields and constructor graphs. Review any transient retained by a singleton for long-lived ownership, concurrency, and disposal compatibility. [Microsoft dependency injection guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)
- For per-operation work in a long-lived host, create a scope at the dispatch boundary, resolve the scoped handler there, await its work, and dispose the scope. Give concurrently processed jobs their own scopes when they use operation-scoped state. In .NET, a background worker can inject `IServiceScopeFactory` and use `CreateAsyncScope` when its dependencies require asynchronous disposal. [Microsoft scoped background services](https://learn.microsoft.com/en-us/dotnet/core/extensions/scoped-service)
- Let the owning container scope dispose the services it creates. Dispose externally created services according to their documented ownership. Keep scoped resources in scope until all work using them has finished, including on failure or cancellation, and use asynchronous scope disposal when required. Avoid resolving scoped or disposable transient services from the root provider in .NET. [Microsoft disposal guidance](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines#disposal-of-services) · [Resource lifetimes and cancellation](design-performance.md#plan-resource-lifetimes-and-cancellation)

## Compose at the application boundary

- Wire registrations, decorators, and environment-specific implementations in the composition root, the application's startup boundary. Modules can expose registration functions that the root calls. Keep domain and application code independent of the container and declare collaborators explicitly. Confine runtime resolution to framework or dispatch boundaries so application classes have no need for a generic service locator. Use a focused factory or registry when selection depends on runtime data, such as a plugin or strategy key.
- Resolve dependency cycles by clarifying ownership and extracting shared behavior or moving orchestration to its owning boundary. Avoid hiding a cycle behind lazy resolution or proxies.
- Use the container's registration and scope validation when available, such as .NET's `ValidateOnBuild` and `ValidateScopes`. Exercise representative entry points with actual application wiring, including any runtime-selected implementation affected by the change. Verify scope isolation and disposal where lifetime changes can affect behavior. [Microsoft service provider options](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.serviceprovideroptions) · [Testing standard](testing.md#specify-evidence-for-each-material-risk)
