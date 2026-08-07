# Bedrock Embedding Setup

This steering file provides instructions for configuring Solr Compass to use Amazon Bedrock Titan for embedding instead of the default local provider.

## When to Apply

Use this guide when:
- The user wants higher-quality embeddings with longer input support
- The user has AWS credentials and Bedrock model access already configured
- Performance of the local embedder is insufficient (large codebases, many documents)
- The user explicitly asks to use Bedrock or Titan embeddings

## Overview

Solr Compass supports two embedding providers:

| Provider | Model | Dimensions | Max Input | Requirements |
|---|---|---|---|---|
| `local` (default) | Xenova/all-MiniLM-L6-v2 | 384 → padded to 1024 | 512 tokens | None (runs on CPU) |
| `bedrock-titan` | amazon.titan-embed-text-v2:0 | 1024 (native) | 8,192 tokens | AWS credentials + Bedrock access |

**Bedrock Titan advantages:**
- Native 1024-dimensional vectors (no padding — better semantic fidelity)
- 16x longer input window (8,192 vs 512 tokens) — fewer truncated chunks
- Faster embedding for large batches (cloud GPU vs local CPU)
- Better multilingual support

## Configuration

### Step 1: Set Environment Variables

Update the MCP server environment in your Kiro power configuration (mcp.json or Kiro's power settings):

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
        "AWS_REGION": "us-east-1",
        "AWS_ACCESS_KEY_ID": "<your-access-key>",
        "AWS_SECRET_ACCESS_KEY": "<your-secret-key>"
      }
    }
  }
}
```

### Step 2: AWS Credentials

Solr Compass uses standard AWS SDK credential resolution. Provide credentials via any of these methods (in priority order):

1. **Environment variables** (shown above) — simplest for local development:
   - `AWS_ACCESS_KEY_ID`
   - `AWS_SECRET_ACCESS_KEY`
   - `AWS_SESSION_TOKEN` (if using temporary credentials / SSO)
   - `AWS_REGION` (required — must match where Bedrock is enabled)

2. **AWS credentials file** (`~/.aws/credentials`) — if already configured for other AWS tools:
   - Set `AWS_PROFILE` in the env block if using a named profile
   - Ensure the profile has Bedrock permissions

3. **IAM instance role** — when running on EC2/ECS with an attached role:
   - No explicit credentials needed; just set `AWS_REGION`

### Step 3: Verify Bedrock Model Access

The model `amazon.titan-embed-text-v2:0` must be enabled in your AWS account. Assuming Bedrock is already set up in your cloud environment, verify the model is accessible in your configured region.

Required IAM permission:
```json
{
  "Effect": "Allow",
  "Action": "bedrock:InvokeModel",
  "Resource": "arn:aws:bedrock:*::foundation-model/amazon.titan-embed-text-v2:0"
}
```

### Step 4: Reconnect the MCP Server

After changing environment variables:
1. Save the updated mcp.json or power configuration
2. Reconnect the MCP server from Kiro's MCP Server view
3. Verify with:
   ```text
   compass_health {}
   compass_status {}
   ```
4. Confirm the status shows `embedProvider: "bedrock-titan"` with no errors

## Migration: Local to Bedrock

**Important:** Vectors from different embedding models are NOT comparable. After switching providers, you must fully reindex all collections.

### Migration Steps

1. Update the environment variables (Steps 1-2 above)
2. Reconnect the MCP server (Step 4)
3. Verify connectivity:
   ```text
   compass_health {}
   ```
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
   Confirm `providerMismatch` is `false` and all documents show the `bedrock-titan` provider tag.

### Migration Time Estimates

| Collection size | Estimated time (Bedrock) |
|---|---|
| < 100 documents | < 1 minute |
| 100–1,000 documents | 1–5 minutes |
| 1,000–10,000 documents | 5–30 minutes |
| 10,000+ documents | 30+ minutes |

Bedrock has API rate limits. For very large reindexing jobs, the server handles throttling and retries automatically.

## Cost Considerations

Amazon Bedrock Titan Embed charges per input token. Approximate costs:
- Embedding is charged per 1,000 input tokens
- A typical code file chunk is 200-500 tokens
- Reindexing 1,000 files ≈ 200K-500K tokens
- Consult [AWS Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) for current rates

The embedding cache (`SOUK_COMPASS_CACHE_TIERS`) significantly reduces costs by avoiding re-embedding unchanged content.

## Region Selection

Choose an AWS region where:
- Amazon Bedrock is available
- `amazon.titan-embed-text-v2:0` is enabled
- Latency to your development machine is acceptable

Common regions with Bedrock availability:
- `us-east-1` (N. Virginia)
- `us-west-2` (Oregon)
- `eu-west-1` (Ireland)
- `ap-southeast-1` (Singapore)

Set the region in the `AWS_REGION` environment variable.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "AccessDeniedException" | Missing Bedrock permissions | Add `bedrock:InvokeModel` to IAM policy |
| "UnrecognizedClientException" | Invalid credentials | Verify `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` |
| "ModelNotFound" | Model not enabled in region | Enable Titan Embed v2 in Bedrock console for your region |
| "ThrottlingException" | Rate limit exceeded | Automatic retry handles this; reduce concurrent indexing if persistent |
| "ExpiredTokenException" | Session token expired | Refresh SSO/STS credentials and reconnect MCP server |
| Provider mismatch after switch | Old vectors in collection | Force reindex all collections |

## Switching Back to Local

To revert to the local provider:
1. Change `SOUK_COMPASS_EMBED_PROVIDER` back to `local`
2. Remove or keep AWS credentials (they won't be used)
3. Reconnect MCP server
4. Force reindex all collections (vectors are incompatible between providers)
