# Getting Started

[![Black Hat Arsenal](https://img.shields.io/badge/Black%20Hat%20Arsenal-USA%202023-blue)](https://www.toolswatch.org)
[![DEFCON30](https://img.shields.io/badge/DEFCON-30-8A2BE2)](https://forum.defcon.org/node/241932)

[![stars](https://img.shields.io/github/stars/mbrg/power-pwn?icon=github&style=social)](https://github.com/mbrg/power-pwn)
[![twitter](https://img.shields.io/twitter/follow/mbrg0?icon=twitter&style=social&label=Follow)](https://twitter.com/intent/follow?screen_name=mbrg0)
[![email me](https://img.shields.io/badge/michael.bargury-owasp.org-red?logo=Gmail)](mailto:michael.bargury@owasp.org)

---

## Overview

Power Pwn is an offensive and defensive security toolset for Microsoft 365 Power Platform and AI services.

![powerpwn](https://github.com/mbrg/power-pwn/blob/main/wiki/powerpwn_asci_black.png)

---

## Installation

**Basic install:**
```bash
pip install powerpwn
```

**Verify it works:**
```bash
powerpwn --help
```

> **Note:** Some modules require additional tools (ffuf, subfinder, Node.js, Puppeteer). See the module-specific pages in the right panel for detailed requirements.

---

## Quick Start Recommendations

| Goal | Start With |
|------|------------|
| Scan your Microsoft 365 tenant | **PowerDump** |
| Hunt for exposed Copilot Studio bots | **Copilot Studio Hunter** |
| Test M365 Copilot for data leakage | **Copilot M365** |
| Find exposed AI agents on the internet | **LLM Hound** |

Browse the **right panel menu** for detailed documentation on each module.