# example-mcps — High-Level Design

## Overview

Reference MCP implementations that serve as templates for the community. Each connector is a standalone project that can be deployed independently.

## Architecture

```
example-mcps/
├── aws-scanner/
│   ├── src/
│   ├── package.json
│   ├── Dockerfile
│   └── README.md
├── terraform-cloud/
│   ├── src/
│   ├── package.json
│   ├── Dockerfile
│   └── README.md
├── servicenow/
│   ├── src/
│   ├── pyproject.toml
│   ├── Dockerfile
│   └── README.md
├── datadog/
│   ├── src/
│   ├── package.json
│   ├── Dockerfile
│   └── README.md
├── pagerduty/
│   ├── src/
│   ├── pyproject.toml
│   ├── Dockerfile
│   └── README.md
└── README.md
```

## Each Connector Implements

- `GET /health` — Health check
- `POST /mcp/v1/tools/list` — Tool discovery
- `POST /mcp/v1/tools/:toolName` — Tool invocation
- Dockerfile for container deployment
- README with setup instructions and required credentials
