# Solr Compass Power for Kiro

Solr-backed semantic search, codebase retrieval, and cross-session memory for [Kiro](https://kiro.dev) through a guided MCP workflow.

## Features

- Vector, BM25 keyword, and hybrid search across multiple Solr collections
- Codebase indexing with automatic chunking and incremental sync
- User document storage and retrieval
- Durable cross-session memory notes
- Workspace profiling against knowledge artifacts
- Local embedding by default (no cloud credentials required) or optional Amazon Titan provider

## Installation

### From GitHub

1. Open Kiro's **Powers** panel
2. Click **Add power from GitHub**
3. Paste this repository URL:
   ```
   https://github.com/stevenjmiklovic/solrcompass
   ```
4. Kiro installs the power and configures the MCP server automatically

### From a Local Clone

```bash
git clone https://github.com/stevenjmiklovic/solrcompass.git
```

Then in Kiro: **Powers** panel → **Add power from Local Path** → select the cloned directory.

## Prerequisites

- [Bun](https://bun.sh) 1.0 or later on `PATH`
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) for the bundled local SolrCloud environment

No additional installation steps are needed. Kiro launches the version-pinned npm package `@stevenjmiklovic/solrcompass@0.1.0` through `bunx --bun` automatically.

## Usage

Once installed, mention any of these keywords in Kiro chat to activate the power:

- "semantic search", "solr", "compass"
- "index codebase", "search code"
- "remember this", "recall memory"

Or invoke it explicitly: ask Kiro to "use the Solr Compass power to index this repository."

On activation, the power:

1. Checks that Solr is reachable via Docker
2. If not running, offers to initialize a local SolrCloud instance (pulls `solr:10.0.0` and `zookeeper:3.9.3` images)
3. Creates persistent collections for artifacts, documents, and source code
4. Proceeds with your requested search or indexing task

## Quick Start Examples

**Index and search a codebase:**

```text
compass_index_folder { "path": "/path/to/your/repo", "chunked": true }

compass_search_codebase {
  "query": "Where is the authentication middleware?",
  "root": "/path/to/your/repo",
  "mode": "hybrid",
  "topK": 10
}
```

**Store and recall a project note:**

```text
compass_remember {
  "note": "This project uses Bun for builds and tests.",
  "category": "convention",
  "tags": ["my-project"]
}

compass_recall_memory {
  "query": "How does this project run tests?",
  "tags": ["my-project"],
  "topK": 5
}
```

See the full [POWER.md](POWER.md) for complete workflow documentation, tool reference, configuration variables, and troubleshooting.

## Repository Layout

```
solrcompass/
├── POWER.md       # Power definition (installed by Kiro)
├── mcp.json       # MCP server launch configuration
├── LICENSE        # Apache-2.0
└── README.md
```

## Origin

This power is sourced from the [context-bazaar](https://github.com/jhu-sheridan-libraries/context-bazaar) knowledge artifact catalog, compiled using the [Kanon CLI](https://github.com/jhu-sheridan-libraries/context-bazaar/tree/main/kanon). The canonical artifact lives at [`kanon/knowledge/solr-compass/`](https://github.com/jhu-sheridan-libraries/context-bazaar/tree/main/kanon/knowledge/solr-compass).

## License

[Apache-2.0](LICENSE)
