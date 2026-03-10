# example-mcps

Reference MCP server implementations for the Doki Stack platform. Demonstrates how to build custom MCP servers using the MCP SDK.

## Purpose

This repository contains production-quality reference implementations of MCP servers for popular tools. Each connector demonstrates best practices for tool registration, schema validation, error handling, and health checks using the Doki Stack MCP SDK.

## Connectors

| Connector | Language | Description |
|-----------|----------|-------------|
| AWS Scanner | TypeScript | Scans AWS accounts for resource inventory using read-only IAM credentials |
| Terraform Cloud | TypeScript | Reads workspace state, run history, and variables from Terraform Cloud |
| ServiceNow | Python | Queries ServiceNow CMDB for configuration items and relationships |
| Datadog | TypeScript | Fetches monitors, dashboards, and SLO data from Datadog |
| PagerDuty | Python | Reads services, incidents, and on-call schedules from PagerDuty |

## Implementation Phase

**Phase 2-3** — Built after the MCP SDK is stable. Community contributions welcome.

## License

Apache License 2.0 — see [LICENSE](LICENSE)
