---
name: review-dotnet
description: Use when reviewing .NET changes for runtime behavior, async and resource lifetimes, dependency injection, ASP.NET Core contracts, or LINQ and Entity Framework Core behavior.
---

# Review .NET changes

Identify the target frameworks, nullable settings, provider, and relevant package versions from the affected project and shared build files. Trace a changed call from its entry point through the actual registrations and implementation. Check only the paths affected by the change.

## Follow the lifetime of the work

- For each new task, identify who awaits it, observes failures, and owns its dependencies until completion. Trace cancellation from the caller, including what happens if cancellation arrives after a write. Check whether retries repeat completed side effects.
- Compare service lifetimes with where dependencies are resolved and retained. For background work, check that request state and scoped services remain valid. Verify disposal ownership for streams, responses, and async enumerators returned to callers.
- Inspect concurrent access to mutable singleton state and overlapping EF Core operations on the same `DbContext`. For example, trace both tasks passed to `Task.WhenAll` back to their context instances before reporting a conflict.

## Check observable behavior

- Follow binding, validation, nullable values, serialization options, exception mapping, and response codes through the configured pipeline. Check existing consumers for changed defaults or wire formats.
- Locate where LINQ executes. Check provider translation, materialization before filtering, repeated enumeration, query count per item, tracking, and ordering before pagination. Verify what the configured provider actually does before claiming a translation or performance failure.
- Prefer a focused existing test for the affected framework. For provider-dependent behavior, distinguish tests using the real provider from mocks or in-memory substitutes.

Return findings to the requester with the changed location, triggering call or lifetime, observable effect, and smallest fix or test. Identify any framework or configuration assumptions that remain unverified.
