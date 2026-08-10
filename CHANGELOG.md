# Changelog

All notable changes to this project will be documented in this file.

This project follows [Semantic Versioning](https://semver.org/).

## [0.2.0] - 2026-08-10

### Added

- Rebuilt MCP server from updated upstream souk-compass (context-bazaar)
- Status badges (release, version, GitHub Packages, license) and Kiro wordmark in README header
- Six specialized skills: search-strategist, content-resolver, codebase-indexer, memory-curator, workspace-profiler, collection-admin
- Steering files for guided workflows (semantic search, codebase onboarding, memory management, Bedrock embedding, troubleshooting)
- Workspace hooks for changelog entry and incremental indexing
- Optional Zotero integration for formal citation export
- Amazon Bedrock Titan embedding provider option

### Changed

- Package version now matches power version (unified at 0.2.0)
- Upgraded upstream MCP server with considerable feature additions

## [0.1.2] - 2025-08-07

### Added

- Initial public release as a standalone Kiro power
- POWER.md with full documentation (activation bootstrap, workflows, tool reference, troubleshooting)
- MCP server configuration for `@stevenjmiklovic/solrcompass@0.1.0`
- README with installation instructions (GitHub and local)

### Notes

- Sourced from [context-bazaar](https://github.com/jhu-sheridan-libraries/context-bazaar) knowledge artifact `solr-compass` v0.1.2
- MCP server package version is `0.1.0` (npm); power documentation version is `0.1.2` (artifact)
