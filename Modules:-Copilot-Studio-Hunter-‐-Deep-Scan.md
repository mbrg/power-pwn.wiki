# Copilot Studio Hunter - Deep Scan

## Description

Conducts deep scanning to discover open Copilot Studio bots based on domains, tenant IDs, or environment IDs. This module leverages Copilot Studio & Power Platform mechanics, the Power Platform API, FFUF, and Puppeteer to automate bot discovery.

Discovered bots are automatically tested for attached knowledge sources.

---

## Prerequisites

This module requires external tools to be installed and available in your PATH:

| Tool | Purpose | Installation |
|------|---------|--------------|
| **FFUF** | Web fuzzing | [FFUF GitHub](https://github.com/ffuf/ffuf) |
| **Puppeteer** | Browser automation | [Puppeteer GitHub](https://github.com/puppeteer/puppeteer) |

### Puppeteer Setup

Puppeteer may need to be installed locally via the internal project directory:

```bash
cd src/powerpwn/copilot_studio/tools/pup_is_webchat_live
npm install
```

> **Windows Users:** Chrome should be installed in the default location (`C:\Program Files\Google\Chrome\Application\chrome.exe`).

---

## Usage

### Scan by Domain

```bash
powerpwn copilot-studio-hunter deep-scan -d example.com -r 1 -t 20
```

### Scan by Tenant ID

```bash
powerpwn copilot-studio-hunter deep-scan -i Default-12345678-1234-1234-1234-123456789012
```

### Scan by Environment ID

```bash
powerpwn copilot-studio-hunter deep-scan -e <environment-id> -x http://proxy:8080
```

---

## Parameters

### Target (one required)

| Parameter | Description |
|-----------|-------------|
| `-d`, `--domain` | Domain to query for tenant ID and scan (e.g., `example.com`) |
| `-i`, `--tenant-id` | Tenant ID to scan (with or without `Default-` prefix) |
| `-e`, `--environment-id` | Environment ID to scan directly |

### FFUF Options

| Parameter | Description | Default |
|-----------|-------------|---------|
| `-t`, `--threads` | Number of concurrent FFUF threads | 10 |
| `-r`, `--rate` | Rate limit in seconds between requests | 0 |
| `-p`, `--delay` | Delay between requests in seconds (supports decimals, e.g., `0.5`) | 0 |
| `--mode` | FFUF output mode: `verbose` or `silent` | silent |
| `-x`, `--proxy` | Proxy URL for requests (e.g., `http://127.0.0.1:8080`) | — |

### Timeouts

| Parameter | Description | Default |
|-----------|-------------|---------|
| `-tp`, `--timeout_prefix` | Timeout for solution prefix scan (seconds) | 1800 (30 min) |
| `-tb`, `--timeout_bots` | Timeout for each bot scan (seconds) | 3600 (1 hour) |

> **Tip:** For domain/tenant/environment scans, consider using a rotating proxy (`-x`) to avoid IP-based rate limiting on Power Platform API endpoints.