---
name: review-test-quality
description: Use when reviewing automated tests, changes to CI test selection or execution, or whether a behavior change has meaningful regression coverage and reliable assertions.
---

# Review test quality

Map each changed behavior to the tests that would detect a regression. Include existing tests outside the diff. Start with the consequence a caller could observe, then locate the setup, action, and assertion that exercise it.

## Verify execution

Trace a relevant test from CI triggers and job conditions through the target matrix, runner, adapter, discovery rules, filters, and skips. Compare expected tests with the executed names and counts in available reports. Check what happens when zero tests match and whether failures reach the required check through scripts and job settings. For VSTest, check the effective `TreatNoTestsAsError` setting. If results are unavailable, identify what remains unverified.

## Challenge the evidence

- **Detection** — mentally undo the production change or substitute a plausible incorrect result. Identify the precise assertion that would fail. Check for vacuous assertions on empty results, expected values derived from the implementation, swallowed exceptions, or an unawaited operation.
- **Representative inputs** — check whether fixtures distinguish correct from incorrect behavior. For example, a page-size test using exactly one page cannot detect a missing limit. Use the smallest counterexample that exposes the difference.
- **Boundaries** — verify that mocks preserve the behavior under test. A stub returning sorted records cannot establish that a database query sorts correctly. Check existing integration or contract coverage before requesting another test.
- **Reliability** — trace shared state, cleanup, parallel execution, random inputs, clocks, locale, and asynchronous completion. Describe the specific order or timing that changes the outcome.
- **Failure paths** — check observable state after rejected inputs, retries, cancellation, and partial failures when those paths changed. Verify side effects as well as return values where the contract requires both.

Run focused tests when safe. Distinguish a demonstrated failure from a gap inferred by inspection. Follow applicable repository naming conventions and keep naming feedback separate from behavioral defects.

Return the changed location, regression the suite would miss or condition causing a false failure, and the smallest useful setup and assertion. Avoid test-count targets and blanket coverage requests. If existing tests already protect the behavior, say so.
