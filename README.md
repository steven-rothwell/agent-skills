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

## Setup

Copy or link the skill folders you want into your agent's skill directory. For [Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills), use `.agents/skills/` in the project you want to review or `$HOME/.agents/skills/` for all projects. Cloning this repository alone leaves the folders outside those discovery paths.

For the full review workflow, keep all eight folders side by side. For example, the lead and a specialist should appear at `.agents/skills/review-pull-request/SKILL.md` and `.agents/skills/review-dotnet/SKILL.md`.

## Reviewing changes

Use `$review-pull-request` for one prioritized report. The lead selects specialists based on the behavior that changed. A C# query using SQL Server can call for `review-dotnet`, `review-database`, and `review-sql-server` even when the diff contains only a `.cs` file. Each specialist also works independently.

The lead can review alone or delegate distinct questions to up to two additional reviewers where supported. The lead verifies findings and combines duplicates.

For a GitHub PR, the lead tries GitHub CLI (`gh`) first and posts new, verified findings inline by default. The summary stays in chat. If the host requires permission to post, the lead asks before sending comments. Say “chat only” to keep the review private. Standalone branch and patch reviews stay in chat.

### Example requests

- `$review-pull-request https://github.com/OWNER/REPO/pull/42`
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
