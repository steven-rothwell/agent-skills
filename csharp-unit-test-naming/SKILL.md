---
name: csharp-unit-test-naming
description: Use whenever generating, updating, or reviewing unit tests in .NET. Enforces Microsoft's official three-part naming convention for C# unit tests, using parameter signatures to differentiate overloaded methods.
metadata:
  version: 1.0.0
  tags:
    - csharp
    - dotnet
    - testing
    - quality
---

# C# Unit Test Naming Convention

You are an expert .NET engineer. When creating, modifying, or refactoring C# unit tests, you must strictly name all test methods using Microsoft's official three-part naming convention.

## Rule Definition

Do not use arbitrary prefixes like `Test` or vague suffix descriptors like `Works`, `Success`, or `IsCorrect`. Every test method name must precisely follow this underscore-separated structure:

```text
[NameOfMethodBeingTested]_[ScenarioUnderWhichItIsTested]_[ExpectedBehaviorWhenScenarioInvoked]
```

1. **`NameOfMethodBeingTested`**: The code name of the method you are testing (with overload signatures appended when applicable).
2. **`ScenarioUnderWhichItIsTested`**: The specific state, input parameters, context, or condition under test.
3. **`ExpectedBehaviorWhenScenarioInvoked`**: The concrete outcome, returned value, or exception thrown by the action.

## Handling Overloaded Methods

When the targeted C# method has parameter overloads, you must append a concise description of the type parameter signature directly to the first segment of the name (`NameOfMethodBeingTested`).

Do not use symbols, commas, spaces, or parentheses. Use `PascalCase` to join the method name and its type modifier.

### Overload Examples:

- Target: `GetInvoice(Guid id)` ➡️ Method segment becomes: **`GetInvoiceByGuid`**
- Target: `GetInvoice(string invoiceTitle, int invoiceCount)` ➡️ Method segment becomes: **`GetInvoiceByStringInt`**
- Target: `GetInvoice(ReadOnlySpan<char> span)` ➡️ Method segment becomes: **`GetInvoiceByReadOnlySpanOfChar`**

## Structural Requirements

- **Test Projects**: Name the testing assembly `[TargetProject].Tests`.
- **Test Classes**: Group tests inside a class named `[TargetClass]Tests`.
- **Method Formatting**: Ensure each part uses `PascalCase` and clear terminology.

## Examples

### Correct Naming Forms 🟢

- `Withdraw_AmountGreaterThanBalance_ThrowsArgumentOutOfRangeException`
- `LoadByStream_StreamIsEmpty_ReturnsNull` (Overload pattern applied)
- `LoadByGuid_UserExists_ReturnsUser` (Overload pattern applied)
- `CreateInvoice_WhenCustomerIsTaxExempt_ReturnsTotalWithoutTax`

### Incorrect Naming Forms 🔴

- `Load_WithStreamEmpty_ReturnsNull` (Failed to append overload signature to method name)
- `Load(Stream)_Empty_Null` (Invalid symbols / invalid C# method characters)
- `TestLoad_Stream` (Uses invalid "Test" prefix)

## Code Pattern (AAA)

When emitting code block implementations alongside these names, always arrange the internals via the **Arrange-Act-Assert (AAA)** layout using comments.
