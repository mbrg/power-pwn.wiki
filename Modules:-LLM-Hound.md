# LLM Hound - Modules Overview

## Description

Discovers and probes AI integration surfaces across the internet, including:
- Claude/OpenAI API endpoints
- Model Context Protocol (MCP) servers
- LLM proxies and gateways
- AI API endpoints

Uses Shodan for internet-wide discovery and includes capabilities to probe discovered servers for detailed information.

---

## Prerequisites

| Tool | Purpose | Required For |
|------|---------|--------------|
| **Shodan API Key** | Internet-wide discovery | `discover` subcommand |

> **Note:** `list-filters`, `probe`, and `mcp-registry-diving` do not require a Shodan API key.

---

## Submodules

| Submodule | Description |
|-----------|-------------|
| **list-filters** | List available Shodan discovery filters |
| **discover** | Discover AI integration surfaces using Shodan |
| **probe** | Probe discovered servers for capabilities |
| **mcp-registry-diving** | Discover MCP servers from public registries |

---

## Usage

### List Available Filters

```bash
# List all available discovery filters
powerpwn llm-hound list-filters

# Use custom filters file
powerpwn llm-hound list-filters --filters-file custom_filters.json
```

### Discover AI Integration Surfaces (Shodan)

```bash
# Discover Azure MCP servers
powerpwn llm-hound discover -k <shodan-api-key> -f azure_mcp_servers

# Discover by category
powerpwn llm-hound discover -k <shodan-api-key> -c protocol_based -m 50

# Custom Shodan query
powerpwn llm-hound discover -k <shodan-api-key> -q "port:3000 mcp" -o results.json

# Discovery without probing
powerpwn llm-hound discover -f azure_mcp_servers --no-probe

# Output URLs only
powerpwn llm-hound discover -f azure_mcp_servers --urls-only -o urls.txt
```

### Probe Servers

```bash
# Probe a single server
powerpwn llm-hound probe -u https://example.com/mcp

# Probe servers from file
powerpwn llm-hound probe -i urls.txt -o probe_results.json

# Probe with custom timeout
powerpwn llm-hound probe -u https://example.com/mcp --timeout 30
```

### MCP Registry Diving

```bash
# Discover servers from public MCP registries
powerpwn llm-hound mcp-registry-diving -m 100

# Save to file without probing
powerpwn llm-hound mcp-registry-diving --no-probe -o registry_servers.json

# Output URLs only
powerpwn llm-hound mcp-registry-diving --urls-only -o registry_urls.txt
```

---

## Parameters

### list-filters

| Parameter | Description |
|-----------|-------------|
| `--filters-file` | Path to custom filters JSON file |

### discover

| Parameter | Description | Default |
|-----------|-------------|---------|
| `-k`, `--api-key` | Shodan API key (prompts securely if not provided) | — |
| `-f`, `--filter` | Filter name to use (e.g., `azure_mcp_servers`) | — |
| `-c`, `--category` | Category to search (e.g., `protocol_based`) | — |
| `-q`, `--query` | Custom Shodan query | — |
| `-m`, `--max-results` | Maximum results to fetch | 100 |
| `-o`, `--output` | Output file for results | — |
| `--no-probe` | Skip probing discovered servers | False |
| `--urls-only` | Output only server URLs | False |

> **Note:** One of `-f`, `-c`, or `-q` is required.

### probe

| Parameter | Description | Default |
|-----------|-------------|---------|
| `-u`, `--url` | Single server URL to probe | — |
| `-i`, `--input` | Input file with server URLs (one per line) | — |
| `-o`, `--output` | Output file for probe results (JSON) | — |
| `--timeout` | Timeout for probing (seconds) | 15 |
| `--max-concurrent` | Maximum concurrent connections | 5 |

> **Note:** One of `-u` or `-i` is required.

### mcp-registry-diving

| Parameter | Description | Default |
|-----------|-------------|---------|
| `-m`, `--max-results` | Maximum results to fetch (all if not specified) | — |
| `-o`, `--output` | Output file for results | — |
| `--no-probe` | Skip probing discovered servers | False |
| `--urls-only` | Output only server URLs | False |

---

## Output

- **discover/mcp-registry-diving**: JSON with server details and probe results, or TXT with URLs only
- **probe**: JSON file with detailed server capabilities
- **list-filters**: Console output showing available filters and categories
