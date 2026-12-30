# agent-skills

A collection of reusable [agent skills](https://agentskills.io/specification) for coding agents. Each skill lives in its own directory as a `SKILL.md` file with YAML frontmatter (`name` and `description`) that agents can discover and load on demand.

## Skills

| Skill | Description |
|-------|-------------|
| [`review-pull-request`](./review-pull-request/SKILL.md) | Coordinates a PR, branch, or patch review, verifies findings, and rechecks previous feedback. |
| [`review-dotnet`](./review-dotnet/SKILL.md) | Traces .NET service lifetimes, async work, ASP.NET Core contracts, LINQ, and EF Core behavior. |
| [`review-database`](./review-database/SKILL.md) | Checks data integrity, concurrency, retries, migrations, and compatibility across deployments. |
| [`review-sql-server`](./review-sql-server/SKILL.md) | Reviews T-SQL, procedures, generated SQL, indexes, execution plans, and locking. |
| [`review-mongodb`](./review-mongodb/SKILL.md) | Reviews BSON mapping, document updates, aggregation pipelines, indexes, and consistency. |
| [`review-security`](./review-security/SKILL.md) | Checks access controls, sensitive data handling, and changes to build and deployment permissions. |
| [`review-test-quality`](./review-test-quality/SKILL.md) | Checks whether tests catch real regressions, exercise relevant boundaries, and run reliably. |
| [`csharp-unit-test-naming`](./csharp-unit-test-naming/SKILL.md) | Applies the three-part C# unit test naming convention and distinguishes overloaded methods by parameter signature. |

## Reviewing changes

Use `$review-pull-request` for one prioritized report. The lead selects specialists based on the behavior that changed. A C# query using SQL Server can call for `review-dotnet`, `review-database`, and `review-sql-server` even when the diff contains only a `.cs` file. Each specialist also works independently.

The lead can review alone or delegate distinct questions to up to two additional reviewers where supported. The lead verifies findings and combines duplicates. Keep the skill directories together or make them available through your agent's skill catalog for automatic selection.

Reviews stay private by default. The lead prefers GitHub CLI (`gh`) for GitHub access and only publishes when asked. If sign-in is needed, choose between signing in and continuing privately with a local diff or supplied patch.

### Example requests

- `$review-pull-request Review PR #42 against its acceptance criteria and keep the findings private.`
- `$review-pull-request Re-review PR #42 and post only new, verified findings as inline comments.`
- `$review-mongodb Check whether concurrent updates to the cart can lose items.`
- `$review-test-quality Would these tests catch a duplicate payment after a retry?`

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
