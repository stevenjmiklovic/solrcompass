---
name: "workspace-profiler"
description: "Scan project configuration files, build a technology profile, match against indexed artifacts, identify knowledge gaps, and set up persistent workspace-aware suggestions. Use when onboarding a project or discovering relevant guidance."
license: "Apache-2.0"
metadata:
  author: "JHU Sheridan Libraries"
  version: "0.1.0"
---

# Workspace Profiler

Specialized skill for analyzing a project's technology stack and matching it against indexed knowledge artifacts to surface relevant guidance automatically.

## Overview

This skill:
1. **Scans** representative configuration files in a workspace
2. **Builds** a technology profile (languages, frameworks, tools, patterns)
3. **Matches** the profile against indexed artifacts
4. **Identifies** knowledge gaps where guidance is needed but unavailable
5. **Persists** the profile for ongoing context-aware suggestions

## When to Activate

Use this skill when:
- A user starts working in a new or unfamiliar codebase
- The user asks "what guidance is relevant to this project?"
- After indexing artifacts, to understand which ones apply to the current workspace
- When switching between projects and needing to refresh context
- Periodically to discover newly indexed artifacts that match the workspace

## Phase 1: Scan Configuration Files

Identify and read representative files that reveal the technology stack. **Never send large source files or files that may contain secrets.**

### Safe Files to Include

| Category | Files |
|---|---|
| Package manifests | `package.json`, `Cargo.toml`, `go.mod`, `pyproject.toml`, `pom.xml`, `build.gradle` |
| Language config | `tsconfig.json`, `babel.config.*`, `.eslintrc.*`, `rustfmt.toml` |
| Build tools | `webpack.config.*`, `vite.config.*`, `Makefile`, `Dockerfile` |
| Infrastructure | `docker-compose.yml`, `serverless.yml`, `cdk.json`, `terraform/*.tf` |
| CI/CD | `.github/workflows/*.yml`, `.gitlab-ci.yml`, `Jenkinsfile` |
| Project metadata | `README.md` (first 50 lines), `.editorconfig`, `.nvmrc`, `.tool-versions` |

### Files to NEVER Include

- `.env`, `.env.*` — contain secrets
- `*.key`, `*.pem`, `*.cert` — private keys
- Lock files — too large, low signal
- Source code files — too large for profiling
- `node_modules/`, `vendor/`, `.venv/` — dependencies

### Scanning Strategy

1. List the project root to identify which config files exist
2. Read each identified file (only the relevant portion — first 100 lines for large files)
3. Extract only the structural/configuration content, not sensitive values
4. Build the file set for `compass_profile_workspace`

## Phase 2: Build Technology Profile

From the scanned files, extract:

### Language & Runtime
- Primary language (TypeScript, Python, Rust, Go, Java, etc.)
- Runtime version (Node 22, Python 3.12, Bun 1.1, etc.)
- Module system (ESM, CommonJS, mixed)

### Frameworks & Libraries
- Web framework (Express, Fastify, Django, Actix, Gin, etc.)
- Frontend framework (React, Vue, Svelte, Angular, etc.)
- Testing framework (Jest, Vitest, Pytest, etc.)
- ORM/database library (Prisma, Drizzle, SQLAlchemy, etc.)

### Build & Tooling
- Package manager (npm, yarn, pnpm, bun, cargo, pip)
- Build tool (Vite, webpack, esbuild, tsc, cargo)
- Linter/formatter (ESLint, Prettier, Biome, Ruff, clippy)
- CI/CD platform (GitHub Actions, GitLab CI, etc.)

### Architecture Patterns
- Monorepo vs. single package
- Microservices vs. monolith
- API style (REST, GraphQL, gRPC)
- Deployment target (serverless, containers, VMs)

### Summarize as a Profile

```text
{
  "language": "TypeScript",
  "runtime": "Bun 1.1",
  "framework": "Express",
  "testing": "Vitest",
  "build": "Vite + tsc",
  "packageManager": "bun",
  "architecture": "monorepo",
  "deployment": "Docker + ECS",
  "ci": "GitHub Actions"
}
```

## Phase 3: Match Against Artifacts

Use the profiled files with `compass_profile_workspace`:

```text
compass_profile_workspace {
  "files": [
    { "path": "package.json", "content": "<sanitized content>" },
    { "path": "tsconfig.json", "content": "<content>" },
    { "path": "Dockerfile", "content": "<content>" }
  ],
  "topK": 10,
  "persist": false
}
```

**Important:** Set `persist: false` for the initial scan. Only persist after confirming no secrets are present.

Also run a targeted artifact search based on the extracted profile:

```text
compass_search {
  "query": "TypeScript Bun Express monorepo Docker deployment",
  "scope": "artifacts",
  "mode": "hybrid",
  "topK": 10,
  "minScore": 0.5
}
```

## Phase 4: Identify Knowledge Gaps

Compare the technology profile against matched artifacts:

### Gap Analysis

For each technology in the profile, check if matching guidance exists:

| Technology | Has artifact? | Gap? |
|---|---|---|
| TypeScript/Bun | Yes — "typescript-conventions" | No |
| Express.js | Yes — "express-patterns" | No |
| Vitest testing | No matching artifact | **GAP** |
| Docker deployment | Partial — covers build but not ECS | **PARTIAL** |
| GitHub Actions CI | No matching artifact | **GAP** |

### Report Gaps

Present findings as:
- **Covered** — Artifacts exist that match this technology
- **Partially covered** — Some guidance exists but doesn't address the specific usage pattern
- **Gap** — No relevant artifact found; consider creating one

### Recommend Actions

For each gap:
1. Suggest creating a knowledge artifact if the team has internal conventions
2. Suggest indexing external documentation that covers the gap
3. Suggest storing a memory note with the project's conventions for that technology

## Phase 5: Persist and Maintain

### Persist the Profile

If the file content is confirmed safe (no secrets):

```text
compass_profile_workspace {
  "files": [<same file set>],
  "topK": 10,
  "persist": true
}
```

### Store a Summary Memory Note

```text
compass_remember {
  "note": "Workspace profile for <project>: TypeScript/Bun monorepo, Express API, Vitest tests, Docker/ECS deployment, GitHub Actions CI. Matched artifacts: <list>. Gaps: <list>.",
  "category": "context",
  "tags": ["<project>", "profile", "workspace"]
}
```

### Refresh Cadence

Re-profile when:
- Major dependencies are added or removed
- The project architecture changes (e.g., monolith → microservices)
- New artifacts are indexed that might now match
- Switching to work on a different project

## Multi-Project Profiling

When multiple repositories are indexed:

1. Profile each workspace separately
2. Store separate memory notes for each project
3. Use project-specific tags for recall
4. Compare profiles to identify shared patterns across projects:
   ```text
   compass_recall_memory {
     "query": "workspace profile technology stack",
     "tags": ["profile"],
     "topK": 10
   }
   ```

## Integration with Other Skills

- **After profiling** → Use **search-strategist** to find detailed guidance for matched artifacts
- **Gaps identified** → Use **memory-curator** to bootstrap conventions for uncovered technologies
- **New repo onboarded** → Use **codebase-indexer** to index it, then profile
- **Profile changes** → Use **collection-admin** to verify index is up to date
