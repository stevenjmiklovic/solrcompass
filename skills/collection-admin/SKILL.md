---
name: "collection-admin"
description: "Manage Solr Compass infrastructure: health checks, collection lifecycle, provider migration, index freshness monitoring, and remote SolrCloud configuration. Use when administering the search environment."
license: "Apache-2.0"
metadata:
  author: "JHU Sheridan Libraries"
  version: "0.1.0"
---

# Collection Admin

Specialized skill for managing Solr Compass infrastructure, collections, and operational health.

## Overview

This skill handles:
1. **Health monitoring** — Check connectivity, explain status in plain language
2. **Collection lifecycle** — Create, inspect, clear, and manage collections
3. **Provider migration** — Plan and execute embedding provider switches
4. **Freshness monitoring** — Track index staleness and recommend reindexing
5. **Remote deployment** — Guide configuration for external SolrCloud clusters

## When to Activate

Use this skill when:
- The user asks about the health or status of their Solr Compass environment
- Collections need to be created, cleared, or reorganized
- Switching embedding providers (local ↔ Bedrock)
- Diagnosing infrastructure issues (Docker, networking, disk)
- Setting up a remote SolrCloud deployment instead of local Docker
- Index maintenance is needed (freshness, consistency, cleanup)

## Health Monitoring

### Quick Health Check

Run diagnostics and report in plain language:

```text
compass_health {}
```

Interpret the response:

| Health field | Healthy | Unhealthy action |
|---|---|---|
| `solrReachable` | `true` | Check Docker: `docker info && docker ps` |
| `collectionsExist` | All three present | Run `compass_setup { "action": "initialize" }` |
| `configsetUploaded` | `true` | Re-upload configset via setup |

### Detailed Status Report

```text
compass_status {}
```

Report to the user:
- **Document counts** per collection (artifacts, documents, codebase)
- **Indexed roots** — which repositories are currently indexed
- **Embedding provider** — which provider is active
- **Provider mismatch** — whether mixed vectors exist (critical issue)
- **Last indexed** — when each root was last synchronized

### Status Interpretation Script

```
compass_status → response
├── providerMismatch: true → CRITICAL: Force reindex all collections
├── codebase roots empty → No repos indexed yet
├── artifact count: 0 → Need to run compass_index_artifacts
└── All healthy → Report "Environment is healthy, N docs indexed"
```

## Collection Lifecycle

### Create a New Collection

For project isolation or dedicated workloads:

```text
compass_setup { "action": "create_collection", "name": "codebase-<project-name>" }
```

**Naming conventions:**
- Codebase collections: `codebase-<project>` or `codebase-<team>-<project>`
- Document collections: `docs-<project>` or `docs-<domain>`
- Always lowercase, hyphens only, no special characters

### Inspect a Collection

Check what's in a specific collection:

```text
compass_status {}
```

Review the counts and roots for the target collection. For codebase collections, note which `root` paths are indexed.

### Clear a Collection

When a collection needs to be rebuilt from scratch:

> **Destructive operation.** Always confirm with the user before clearing.

1. Confirm the user intends to delete all content in the collection
2. Note that clearing + reindexing will re-embed all content (costs if using Bedrock)
3. Clear via force reindex with the appropriate tool:
   ```text
   compass_reindex_folder { "path": "<root>", "force": true }
   ```

### Remove an Indexed Root

To stop a repository from appearing in search results:
- Currently, removal requires clearing and reindexing without that root
- Document this limitation to the user
- Suggest creating separate collections for repos that may need independent lifecycle management

## Provider Migration

### Planning a Migration

Before switching providers, assess the impact:

1. **Check current state:**
   ```text
   compass_status {}
   ```
2. **Count total documents** across all collections
3. **Estimate reindex time** (see table below)
4. **Estimate cost** if migrating to Bedrock:
   - Count documents × average chunk size (200-500 tokens) ÷ 1000 × rate

| Total documents | Estimated reindex time (local) | Estimated reindex time (Bedrock) |
|---|---|---|
| < 500 | 5-10 minutes | < 2 minutes |
| 500-2,000 | 10-30 minutes | 2-5 minutes |
| 2,000-10,000 | 30-90 minutes | 5-20 minutes |
| 10,000+ | Hours | 20-60 minutes |

### Executing a Migration

> Load `steering/bedrock-embedding.md` for complete Bedrock setup instructions.

**Local → Bedrock:**

1. Configure environment (see bedrock-embedding steering file)
2. Reconnect MCP server
3. Verify health: `compass_health {}`
4. Force reindex all collections:
   ```text
   compass_reindex { "force": true }
   compass_reindex_folder { "path": "/repo1", "force": true }
   compass_reindex_folder { "path": "/repo2", "force": true }
   ```
5. Verify: `compass_status {}` — confirm no `providerMismatch`

**Bedrock → Local:**

1. Change `SOUK_COMPASS_EMBED_PROVIDER` to `local`
2. Remove Bedrock-specific env vars (or leave — they'll be ignored)
3. Reconnect MCP server
4. Force reindex all collections (same as above)
5. Note: Local embedder is slower; large collections will take significantly longer

### Rollback

If migration fails midway:
- The collection will have mixed vectors (`providerMismatch: true`)
- Revert the provider setting to the original
- Force reindex to restore consistency
- Do NOT search during a partial migration — results will be unreliable

## Freshness Monitoring

### Detecting Stale Indexes

A codebase index becomes stale when:
- Files have been modified since last indexing
- New files have been added
- Files have been deleted (still appear in search results)
- The repository has been rebased or branch-switched

### Freshness Assessment

1. Run `compass_status {}` to get the last indexed timestamp for each root
2. Compare against recent git activity:
   ```bash
   git log --oneline -5   # recent commits
   git diff --stat HEAD~5  # files changed in last 5 commits
   ```
3. If significant changes exist since last index → recommend `compass_reindex_folder`

### Reindexing Recommendations

| Situation | Action |
|---|---|
| A few files changed | Incremental: `compass_reindex_folder { "path": "..." }` |
| Major refactoring | Force: `compass_reindex_folder { "path": "...", "force": true }` |
| Branch switch | Force reindex (file content changed significantly) |
| New repo cloned | Fresh index: `compass_index_folder { "path": "...", "chunked": true }` |
| Nothing changed | No action needed |

### Scheduled Maintenance Workflow

For projects under active development, suggest:

1. **Daily (automatic via PostFileSave hook):** Incremental reindex on file saves
2. **Weekly (manual):** Run `compass_status` and assess freshness
3. **After major changes:** Force reindex affected roots
4. **Monthly:** Full health check + memory audit

## Remote SolrCloud Deployment

### When to Use Remote Solr

- Team sharing — multiple developers searching the same indexed content
- Persistent infrastructure — indexes survive laptop restarts / Docker resets
- Performance — dedicated Solr instance with more resources
- Compliance — data must stay in a specific environment

### Configuration

Change the connection to point to remote Solr:

```json
{
  "SOUK_COMPASS_SOLR_URL": "https://solr.internal.example.com:8983",
  "SOUK_COMPASS_SOLR_COLLECTION": "team-artifacts",
  "SOUK_COMPASS_USER_COLLECTION": "team-user-docs",
  "SOUK_COMPASS_CODEBASE_COLLECTION": "team-codebase"
}
```

### Remote Setup Requirements

1. **Configset uploaded:** The `souk-compass` configset must be installed on the remote cluster
2. **Schema compatibility:** 1024-dimension vector field with the expected schema
3. **Jetty header limit:** `-Dsolr.jetty.request.header.size=65536` (kNN vectors exceed default)
4. **Collections created:** All three collections must exist before indexing
5. **Network access:** The MCP server must be able to reach the Solr URL

### Validation After Remote Setup

```text
compass_health {}
compass_status {}
```

Confirm:
- Solr is reachable at the configured URL
- All three collections exist and are accessible
- No permission errors on read or write operations

## Disk and Resource Management

### Monitoring Disk Usage

```bash
# Docker volume sizes
docker system df -v | grep souk-compass

# Total Solr data
docker exec souk-compass-solr-1 du -sh /var/solr/data/
```

### Reducing Disk Usage

1. **Remove unused collections:** Only keep collections actively needed
2. **Clear old codebase roots:** Reindex without stale repositories
3. **Prune embedding cache:** `rm ~/.souk-compass/embed-cache.db` (will be rebuilt)
4. **Docker cleanup:** `docker system prune` (safe — removes unused resources)

### Resource Limits

- Default Solr heap: controlled by Docker Compose (typically 512MB-1GB)
- ZooKeeper: minimal resource usage
- For large indexes (10K+ documents): consider increasing Solr heap in docker-compose.yml

## Integration with Other Skills

- **After codebase-indexer runs** → Verify health and freshness with this skill
- **Before provider migration** → This skill plans the migration and estimates impact
- **When troubleshooting** → Load `steering/troubleshooting.md` for detailed error resolution
- **After workspace-profiler** → Ensure collections are healthy and content is fresh
