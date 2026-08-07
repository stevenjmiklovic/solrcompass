---
name: "memory-curator"
description: "Organize, audit, deduplicate, and maintain durable memory notes stored in Solr Compass. Use when reviewing, cleaning up, or bootstrapping project memory."
license: "Apache-2.0"
metadata:
  author: "JHU Sheridan Libraries"
  version: "0.1.0"
---

# Memory Curator

Specialized skill for organizing and maintaining cross-session memory notes.

## Overview

This skill helps users:
- **Audit** stored notes for a project and assess quality
- **Organize** with consistent categorization and tagging
- **Deduplicate** redundant or contradictory notes
- **Update** outdated notes with current information
- **Bootstrap** an initial memory foundation for a new project

## Categories Reference

Use these standard categories consistently:

| Category | Purpose | Examples |
|---|---|---|
| `convention` | Project standards and tooling | "Use Bun for builds", "Follow conventional commits" |
| `decision` | Architecture decisions with rationale | "Chose PostgreSQL over MongoDB because..." |
| `context` | Background and domain knowledge | "This service handles payment processing for..." |
| `workflow` | How to perform specific tasks | "To deploy: run X, then Y, then Z" |
| `debugging` | Known issues and workarounds | "Auth service times out if Redis is cold" |
| `preference` | User style preferences | "Prefer functional style over class-based" |

## Tagging Conventions

### Required Tags
Every note should have at minimum:
- **Project name** — lowercase, hyphenated (e.g., `my-api`, `frontend-app`)

### Recommended Tags
- **Domain** — `auth`, `payments`, `search`, `notifications`
- **Layer** — `frontend`, `backend`, `infra`, `database`
- **Technology** — `typescript`, `react`, `solr`, `docker`
- **Lifecycle** — `setup`, `development`, `testing`, `deployment`

### Tag Rules
- Always lowercase
- Use hyphens for multi-word tags
- Maximum 5 tags per note
- Avoid overly generic tags (`code`, `stuff`, `misc`)

## Workflows

### Audit Existing Memory

Review all notes for a project:

```text
compass_recall_memory {
  "query": "all project conventions decisions and context",
  "tags": ["<project-name>"],
  "topK": 50
}
```

For each note, evaluate:
- **Relevance:** Is this still accurate and useful?
- **Clarity:** Would this make sense in a future session without other context?
- **Categorization:** Is the category correct?
- **Tags:** Are tags specific enough for targeted recall?
- **Duplication:** Does another note say the same thing?

Report findings as:
- Good notes (well-formed, current, useful)
- Needs update (partially outdated or unclear)
- Should be superseded (stale, contradictory, or redundant)

### Deduplicate Notes

When redundant notes are found, store a consolidated replacement:

```text
compass_remember {
  "note": "[Consolidated] <merged content from all versions>. Supersedes earlier notes on this topic.",
  "category": "<appropriate category>",
  "tags": ["<project>", "<domain>"]
}
```

### Update Outdated Notes

When a convention or decision changes:

```text
compass_remember {
  "note": "[Updated <date>] <new convention>. Supersedes previous convention of <old convention>. Reason: <rationale>.",
  "category": "convention",
  "tags": ["<project>", "<domain>", "updated"]
}
```

Always include the date, what changed, and explicit "supersedes" language.

### Bootstrap New Project Memory

When starting a new project, create a foundation:

**Project identity:**
```text
compass_remember {
  "note": "Project <name>: <description>. Language: <lang>. Framework: <framework>. Repository: <path>.",
  "category": "context",
  "tags": ["<project>", "overview"]
}
```

**Tooling conventions:**
```text
compass_remember {
  "note": "Build: <tool>. Tests: <runner>. Linter: <linter>. Package manager: <pm>.",
  "category": "convention",
  "tags": ["<project>", "tooling"]
}
```

**Development workflow:**
```text
compass_remember {
  "note": "Dev: <how to run>. Tests: <how to test>. Deploy: <how to deploy>.",
  "category": "workflow",
  "tags": ["<project>", "development"]
}
```

### Periodic Maintenance

Run monthly or after major project changes:

1. Recall all notes for the project (topK: 50)
2. Flag contradictions — two notes saying opposite things
3. Flag stale notes — references to removed features or old versions
4. Consolidate clusters — multiple small notes on same topic into one
5. Verify tag consistency
6. Report summary: "X notes total, Y current, Z need attention"

## Note Writing Guidelines

### Good Notes Are:

- **Self-contained** — Makes sense without other context
- **Specific** — Includes concrete details (file paths, commands, versions)
- **Actionable** — Tells future sessions what to do
- **Scoped** — One topic per note

### Examples

Good:
```
"This project uses Bun 1.1+ for all builds and tests. Run 'bun test' for unit tests, 'bun run build' for production. Never suggest npm or yarn."
```

Good:
```
"[Decision 2026-07] Chose SQLite over PostgreSQL for local cache: no external dependency, single-file deployment, sufficient for <10K entries."
```

Bad:
- "Uses TypeScript" — too vague
- "Fixed the bug" — no context
- 500-word essay — too long, covers too many topics
