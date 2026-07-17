# agent-skills

A collection of reusable [agent skills](https://agentskills.io/specification) for coding agents. Each skill lives in its own directory as a `SKILL.md` file with YAML frontmatter (`name` and `description`) that agents can discover and load on demand.

## Skills

| Skill | Description |
|-------|-------------|
| [`csharp-unit-test-naming`](./csharp-unit-test-naming/SKILL.md) | Enforces Microsoft's official three-part naming convention for C# unit tests, using parameter signatures to differentiate overloaded methods. Use whenever generating, updating, or reviewing unit tests in .NET. |

## Skill Format

Every skill follows the [agent skills specification](https://agentskills.io/specification):

```
skill-name/
  SKILL.md   # Main reference (required), with YAML frontmatter
```

Each `SKILL.md` begins with frontmatter:

```yaml
---
name: skill-name
description: Use when [specific triggering conditions]
---
```

- `name` — letters, numbers, and hyphens only.
- `description` — third-person, describes **when to use** the skill (not what it does), starting with "Use when...".

## Adding a Skill

1. Create a new directory named after the skill (verb-first, hyphenated; e.g. `validating-input`).
2. Add a `SKILL.md` with the required `name` and `description` frontmatter.
3. Keep the skill self-contained, concise, and focused on triggering conditions.
4. Add an entry to the table above.