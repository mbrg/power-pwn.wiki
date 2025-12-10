# Copilot Studio Hunter - Enum

## Description

Enumerates Azure tenant IDs or Power Platform environment IDs by discovering subdomains of `api.powerplatform.com` using subfinder. This passive reconnaissance technique reveals tenant and environment identifiers that can be used for further scanning with the deep-scan module.

Results are displayed in real-time and automatically saved to the `final_results` directory.

---

## Prerequisites

This module requires **subfinder** to be installed and available in your PATH:

| Tool | Purpose | Installation |
|------|---------|--------------|
| **subfinder** | Subdomain enumeration | [subfinder GitHub](https://github.com/projectdiscovery/subfinder) |

### Installation Options

```bash
# macOS
brew install subfinder

# Linux (via Go)
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest

# Or use the init script
python init_repo.py --install-external-tools
```

---

## Usage

### Enumerate Tenant IDs

```bash
powerpwn copilot-studio-hunter enum -e tenant
```

### Enumerate Environment IDs

```bash
powerpwn copilot-studio-hunter enum -e environment -t 600
```

---

## Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `-e`, `--enumerate` | Type to enumerate: `tenant` or `environment` | — (required) |
| `-t`, `--timeout` | Timeout for enumeration process (seconds) | 300 (5 min) |

---

## Output

- Results are printed in real-time as they are discovered
- All results are saved to: `final_results/{type}_enumeration_results_{timestamp}.txt`
- Output format: GUID-formatted IDs (e.g., `Default-12345678-1234-1234-1234-123456789012`)

> **Tip:** Use discovered tenant/environment IDs as input for the `deep-scan` module to find exposed Copilot Studio bots.