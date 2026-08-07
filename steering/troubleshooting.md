---
description: Common failure modes, diagnostic commands, and recovery procedures for Solr Compass
alwaysApply: false
---

# Troubleshooting

Common failure modes and their resolutions for Solr Compass.

## When to Apply

Consult this guide when:
- `compass_setup` or `compass_health` reports errors
- Search returns unexpected or no results
- Indexing fails or produces warnings
- Docker or Solr containers behave unexpectedly

## Diagnostic Commands

Always start troubleshooting with these:

```text
compass_health {}
compass_status {}
compass_setup { "action": "check" }
```

## Common Issues

### Solr Not Reachable

**Symptoms:**
- `compass_health` reports connection refused
- `compass_setup` check fails with network error

**Causes & Fixes:**

| Cause | Fix |
|---|---|
| Docker not running | Start Docker Desktop, then retry |
| Containers stopped | `compass_setup { "action": "start" }` |
| Port conflict on 8983 | Stop the conflicting service or change `SOUK_COMPASS_SOLR_URL` |
| Docker daemon unresponsive | Restart Docker Desktop |

### Collections Missing

**Symptoms:**
- `compass_setup` check reports missing collections
- Search returns "collection not found" errors

**Fix:**
```text
compass_setup { "action": "initialize" }
```

This is idempotent — it only creates what's missing.

### Empty Search Results

**Symptoms:**
- Search returns zero results despite indexed content
- `topK` results all have very low scores

**Causes & Fixes:**

| Cause | Fix |
|---|---|
| Nothing indexed yet | Run `compass_index_folder` or `compass_index_artifacts` |
| Wrong scope | Check `scope` parameter matches where content was indexed |
| Wrong `root` filter | Verify the path matches exactly what was used during indexing |
| `minScore` too high | Lower or remove `minScore` to see all results |
| Embedding provider mismatch | Run `compass_status` and check for `providerMismatch` |
| Query too short or vague | Use more descriptive, specific queries |

### Provider Mismatch

**Symptoms:**
- `compass_status` shows `providerMismatch: true`
- Search results are nonsensical or all have the same low score

**Cause:** The embedding provider was changed without reindexing.

**Fix:** Full reindex of all affected collections:
```text
compass_reindex { "force": true }
compass_reindex_folder { "path": "/path/to/repo", "force": true }
```

### Indexing Failures

| Cause | Fix |
|---|---|
| Path doesn't exist | Verify absolute path is correct |
| Permission denied | Check file permissions on the target directory |
| Solr disk full | Check Docker volume usage; prune unused volumes |
| Embedding timeout | Local embedder may need more time on first run (model download) |
| File too large | Set `maxFileSize` to skip oversized files |

### Docker Issues

**Container won't start:**
```bash
docker logs souk-compass-solr-1
docker logs souk-compass-zookeeper-1
lsof -i :8983
lsof -i :2181
```

**Disk space issues:**
```bash
docker system df
docker system prune
```

**Container restart loop:**
- Usually caused by corrupt ZooKeeper data
- Fix: `docker compose down -v` then reinitialize (loses all indexed data)

### Performance Issues

**Slow searches:**
- Reduce `topK` (10 is usually sufficient)
- Add `root` filter for codebase searches
- Consider `SOUK_COMPASS_EF_SEARCH_SCALE` < 1.0 for speed over accuracy

**Slow indexing:**
- Local embedder is CPU-bound; expect ~50-100 files/minute on moderate hardware
- Switch to `bedrock-titan` for faster embedding at scale
- Use `maxFileSize` to skip large generated files

### Cache Issues

**Stale results after reindexing:**
- Clear SQLite cache: delete `~/.souk-compass/embed-cache.db`
- Restart the MCP server to clear in-memory cache

**Cache DB locked:**
- Stop all MCP server instances, then retry
- As workaround: `SOUK_COMPASS_CACHE_TIERS=memory,solr`

## Recovery Procedures

### Full Reset (Preserves Docker)

1. Stop containers: `compass_setup { "action": "stop" }`
2. Remove volumes: `docker compose down -v`
3. Delete local cache: `rm -f ~/.souk-compass/embed-cache.db`
4. Reinitialize: `compass_setup { "action": "initialize" }`
5. Reindex everything from scratch

### Partial Reset (Single Collection)

1. Delete and recreate: `compass_setup { "action": "create_collection", "name": "context-bazaar-codebase" }`
2. Reindex the relevant content

### Environment Variable Issues

1. Update variables in mcp.json or Kiro's power configuration
2. Reconnect the MCP server from Kiro's MCP Server view
3. Verify with `compass_health` that new settings are active
