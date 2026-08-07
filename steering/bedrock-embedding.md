---
description: Configuration guide for Amazon Bedrock Titan embedding provider using a Bedrock API key
alwaysApply: false
---

# Bedrock Embedding Setup

Configuration guide for using Amazon Bedrock Titan as the embedding provider instead of the default local model. This setup requires a Bedrock API key (bearer token) for authentication.

## Overview

| Provider | Model | Dimensions | Max Input | Requirements |
|---|---|---|---|---|
| `local` (default) | Xenova/all-MiniLM-L6-v2 | 384 padded to 1024 | 512 tokens | None (CPU) |
| `bedrock-titan` | amazon.titan-embed-text-v2:0 | 1024 native | 8,192 tokens | Bedrock API key |

**Bedrock Titan advantages:**
- Native 1024-dimensional vectors (no padding — better semantic fidelity)
- 16x longer input window (8,192 vs 512 tokens) — fewer truncated chunks
- Faster embedding for large batches (cloud GPU vs local CPU)
- Better multilingual support

## Prerequisites

You need a **Bedrock API key** generated from the Amazon Bedrock console. Bedrock API keys authenticate requests using a bearer token and are scoped specifically to Bedrock and Bedrock Runtime actions.

There are two types of Bedrock API keys:
- **Short-term** — Lasts up to 12 hours; inherits permissions from the IAM principal that generated it
- **Long-term** — Persistent; scoped to specific models and actions via IAM policy

Generate your API key from the **Amazon Bedrock console** under API keys management. Ensure the key has permission to invoke `amazon.titan-embed-text-v2:0`.

## Configuration

### Step 1: Set the Embedding Provider and API Key

Update the MCP server environment in your power configuration:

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
        "AWS_BEARER_TOKEN_BEDROCK": "${BEDROCK_API_KEY}"
      }
    }
  }
}
```

> **Security:** The `AWS_BEARER_TOKEN_BEDROCK` value above uses a shell variable reference. Set the actual API key in your environment (e.g., `export BEDROCK_API_KEY=<your-key>`), NOT directly in mcp.json or any committed file.

### Step 2: Set Your API Key in the Environment

Export the Bedrock API key in your shell before launching Kiro:

```bash
export BEDROCK_API_KEY="brk_xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```

Or add it to your shell profile (`~/.bashrc`, `~/.zshrc`) for persistence across sessions:

```bash
echo 'export BEDROCK_API_KEY="brk_xxxxxxxxxxxxxxxxxxxxxxxxxxxx"' >> ~/.zshrc
```

The MCP server inherits environment variables from the parent process. The key is never stored in project files.

### Alternative: SSO / Identity Center

If your organization uses AWS IAM Identity Center (SSO), you can authenticate via SSO instead of a Bedrock API key:

1. Log in to your SSO profile:
   ```bash
   aws sso login --profile <your-profile-name>
   ```
2. Add `AWS_PROFILE` to the env block in your mcp.json:
   ```json
   "AWS_PROFILE": "<your-profile-name>"
   ```
3. Ensure the SSO role has `bedrock:InvokeModel` permission for `amazon.titan-embed-text-v2:0`

SSO sessions are temporary and must be refreshed periodically with `aws sso login`.

### Step 3: Verify Model Access

The Bedrock API key must have permission to invoke embedding models. The required IAM permission on the principal that generated the key:

```json
{
  "Effect": "Allow",
  "Action": [
    "bedrock:InvokeModel",
    "bedrock:CallWithBearerToken"
  ],
  "Resource": "arn:aws:bedrock:*::foundation-model/amazon.titan-embed-text-v2:0"
}
```

### Step 4: Reconnect the MCP Server

After setting the environment and updating configuration:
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
| "AccessDeniedException" | API key lacks Bedrock permissions | Ensure key was generated with `bedrock:InvokeModel` permission |
| "UnrecognizedClientException" | Invalid or expired API key | Generate a new Bedrock API key from the console |
| "ModelNotFound" | Model not enabled in region | Enable Titan Embed v2 in Bedrock console for your region |
| "ThrottlingException" | Rate limit exceeded | Automatic retry; reduce concurrent indexing if persistent |
| "ExpiredTokenException" | Short-term API key or SSO session expired | Generate a new key or run `aws sso login` again |
| Provider mismatch | Old vectors in collection | Force reindex all collections |

## Switching Back to Local

1. Change `SOUK_COMPASS_EMBED_PROVIDER` back to `local`
2. Reconnect MCP server
3. Force reindex all collections (vectors are incompatible between providers)
