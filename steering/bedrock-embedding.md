---
description: Configuration guide for Amazon Bedrock Titan embedding provider — setup, migration, and troubleshooting
alwaysApply: false
---

# Bedrock Embedding Setup

Configuration guide for using Amazon Bedrock Titan as the embedding provider instead of the default local model.

## Overview

| Provider | Model | Dimensions | Max Input | Requirements |
|---|---|---|---|---|
| `local` (default) | Xenova/all-MiniLM-L6-v2 | 384 padded to 1024 | 512 tokens | None (CPU) |
| `bedrock-titan` | amazon.titan-embed-text-v2:0 | 1024 native | 8,192 tokens | AWS credentials + Bedrock access |

**Bedrock Titan advantages:**
- Native 1024-dimensional vectors (no padding — better semantic fidelity)
- 16x longer input window (8,192 vs 512 tokens) — fewer truncated chunks
- Faster embedding for large batches (cloud GPU vs local CPU)
- Better multilingual support

## Configuration

### Step 1: Set the Embedding Provider

Update the MCP server environment in your power configuration to select `bedrock-titan`:

```json
{
  "mcpServers": {
    "solr-compass": {
      "command": "bunx",
      "args": ["--bun", "@stevenjmiklovic/solrcompass@0.1.0"],
      "env": {
        "SOUK_COMPASS_SOLR_URL": "http://localhost:8983",
        "SOUK_COMPASS_SOLR_COLLECTION": "context-bazaar",
        "SOUK_COMPASS_USER_COLLECTION": "context-bazaar-user-docs",
        "SOUK_COMPASS_CODEBASE_COLLECTION": "context-bazaar-codebase",
        "SOUK_COMPASS_EMBED_PROVIDER": "bedrock-titan",
        "SOUK_COMPASS_EMBED_DIMENSIONS": "1024",
        "SOUK_COMPASS_CACHE_TIERS": "memory,sqlite,solr",
        "SOUK_COMPASS_CACHE_DB": "~/.souk-compass/embed-cache.db",
        "SOUK_COMPASS_EMBED_CACHE_SIZE": "1000",
        "SOUK_COMPASS_EF_SEARCH_SCALE": "1.0",
        "AWS_REGION": "us-east-1"
      }
    }
  }
}
```

> **Security:** Do NOT place `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, or `AWS_SESSION_TOKEN` directly in mcp.json or any committed file. Use external credential resolution as described below.

### Step 2: AWS Credentials

Solr Compass uses the standard AWS SDK credential chain. **Never hardcode credentials in configuration files.** Use one of these secure methods:

1. **AWS credentials file** (`~/.aws/credentials`) — recommended for local development:
   - Configure a named profile with `aws configure --profile <name>`
   - Set `AWS_PROFILE` in the env block to select that profile
   - Credentials stay outside the project and are never committed

2. **Environment variables** (set in your shell, not in mcp.json):
   - Export `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and optionally `AWS_SESSION_TOKEN` in your terminal session
   - These are inherited by child processes automatically
   - `AWS_REGION` is required and safe to include in mcp.json (not a secret)

3. **IAM instance role** (EC2/ECS with attached role):
   - No explicit credentials needed; just set `AWS_REGION`
   - The SDK resolves credentials from instance metadata automatically

4. **SSO / Identity Center**:
   - Run `aws sso login --profile <name>` to authenticate
   - Set `AWS_PROFILE` in the env block

### Step 3: Verify Bedrock Model Access

The model `amazon.titan-embed-text-v2:0` must be enabled in your AWS account. Required IAM permission:

```json
{
  "Effect": "Allow",
  "Action": "bedrock:InvokeModel",
  "Resource": "arn:aws:bedrock:*::foundation-model/amazon.titan-embed-text-v2:0"
}
```

### Step 4: Reconnect the MCP Server

After changing environment variables:
1. Save the updated configuration
2. Reconnect the MCP server from Kiro's MCP Server view
3. Verify:
   ```text
   compass_health {}
   compass_status {}
   ```
4. Confirm status shows `embedProvider: "bedrock-titan"` with no errors

## Migration: Local to Bedrock

> **Important:** Vectors from different embedding models are NOT comparable. After switching providers, you MUST fully reindex all collections.

### Migration Steps

1. Update the environment variables (Steps 1-2 above)
2. Reconnect the MCP server
3. Verify connectivity: `compass_health {}`
4. Force reindex all content:
   ```text
   compass_reindex { "force": true }
   compass_reindex_folder { "path": "/path/to/repo1", "force": true }
   compass_reindex_folder { "path": "/path/to/repo2", "force": true }
   ```
5. Verify no provider mismatch:
   ```text
   compass_status {}
   ```
   Confirm `providerMismatch` is `false`.

### Migration Time Estimates

| Collection size | Estimated time |
|---|---|
| < 100 documents | < 1 minute |
| 100-1,000 documents | 1-5 minutes |
| 1,000-10,000 documents | 5-30 minutes |
| 10,000+ documents | 30+ minutes |

Bedrock has API rate limits. The server handles throttling and retries automatically.

## Cost Considerations

- Bedrock Titan Embed charges per 1,000 input tokens
- A typical code file chunk is 200-500 tokens
- Reindexing 1,000 files is approximately 200K-500K tokens
- The embedding cache significantly reduces costs by avoiding re-embedding unchanged content
- Consult [AWS Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) for current rates

## Region Selection

Choose an AWS region where Bedrock is available with `amazon.titan-embed-text-v2:0` enabled:
- `us-east-1` (N. Virginia)
- `us-west-2` (Oregon)
- `eu-west-1` (Ireland)
- `ap-southeast-1` (Singapore)

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "AccessDeniedException" | Missing Bedrock permissions | Add `bedrock:InvokeModel` to IAM policy |
| "UnrecognizedClientException" | Invalid credentials | Verify `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` |
| "ModelNotFound" | Model not enabled in region | Enable Titan Embed v2 in Bedrock console |
| "ThrottlingException" | Rate limit exceeded | Automatic retry; reduce concurrent indexing if persistent |
| "ExpiredTokenException" | Session token expired | Refresh credentials and reconnect MCP server |
| Provider mismatch | Old vectors in collection | Force reindex all collections |

## Switching Back to Local

1. Change `SOUK_COMPASS_EMBED_PROVIDER` back to `local`
2. Reconnect MCP server
3. Force reindex all collections (vectors are incompatible between providers)
