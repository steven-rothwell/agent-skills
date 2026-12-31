---
name: review-dotnet
description: Use when reviewing .NET changes to async work, dependency injection and lifetimes, hosting configuration, ASP.NET Core request handling, LINQ, or Entity Framework Core reads and writes.
---

# Review .NET changes

Identify the target frameworks, nullable settings, provider, and relevant package versions from the affected project and shared build files. Trace a changed call from its entry point through the actual registrations and implementation. Check only the paths affected by the change.

## Follow the lifetime of the work

- For each new task, identify who awaits it, observes failures, and owns its dependencies until completion. Trace cancellation from the caller, including what happens if cancellation arrives after a write. Check whether retries repeat completed side effects.
- At realistic concurrency, identify blocking waits and how many operations each request starts. Check where fan-out is bounded and whether workers drain or cancel in-flight work on shutdown. For outbound HTTP, trace handler reuse and pooled connection lifetimes through the configured client or factory.
- Compare service lifetimes with where dependencies are resolved and retained. For background work, check that request state and scoped services remain valid. Verify disposal ownership for streams, responses, and async enumerators returned to callers.
- Inspect concurrent access to mutable singleton state and overlapping EF Core operations on the same `DbContext`. For example, trace both tasks passed to `Task.WhenAll` back to their context instances before reporting a conflict.

## Trace startup and requests

- Resolve effective settings from provider order and deployment overrides. Check when options are validated, whether invalid settings prevent startup, and which consumers see changes after reload.
- Match a representative request to its endpoint. Follow middleware and filters in execution order, including short circuits. Check the authentication scheme and authorization metadata applied to that endpoint.
- Follow binding, validation, nullable values, serialization options, exception mapping, and response codes through the configured pipeline. Check existing consumers for changed defaults or wire formats.

## Trace queries and writes

- Locate where LINQ executes. Check provider translation, materialization before filtering, repeated enumeration, query count per item, tracking, and ordering before pagination. Verify what the configured provider actually does before claiming a translation or performance failure.
- For `ExecuteUpdate`, `ExecuteDelete`, or raw SQL, check which `SaveChanges` hooks for auditing or soft deletion still run. Distinguish EF relationship cascades from database cascades. Check which stale tracked values a later save could write back over the direct change.
- Compare concurrency predicates and affected-row checks with the original token handling. Identify which writes commit together and which repeat on retry. Trace a conflict or failure between commands before claiming lost updates or partial completion.
- Prefer a focused existing test for the affected framework. For provider-dependent behavior, distinguish tests using the real provider from mocks or in-memory substitutes.

Return findings to the requester with the changed location, triggering call or lifetime, observable effect, and smallest fix or test. Identify any framework or configuration assumptions that remain unverified.
