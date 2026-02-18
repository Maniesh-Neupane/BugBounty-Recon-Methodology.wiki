# 🎯 Bug Bounty Recon Methodology (v2.0)

This Wiki documents a structured, high-efficiency reconnaissance workflow designed to uncover hidden assets and sensitive entry points that automated scanners often miss.

### 🗺️ Methodology Overview
| Phase | Focus | Key Outcome |
| :--- | :--- | :--- |
| **[[Phase 1: Passive Intelligence]]** | Stealth & Scope | Mapping the "Dark" attack surface without touching the target. |
| **[[Phase 2: Active Recon]]** | Probing & Discovery | Validating live assets and uncovering hidden directories/params. |
| **[[Phase 3: Vulnerability Analysis]]** | Exploitation | Hunting for IDOR, XSS, and Logic Flaws on identified assets. |

### 🛠️ Core Toolstack
* **Discovery:** `subfinder`, `amass`, `assetfinder`
* **Probing:** `httpx`, `dnsx`, `naabu`
* **Crawling:** `katana`, `gau`, `waymore`
* **Analysis:** `nuclei`, `ffuf`, `arjun`

---
> **Senior Tip:** Documentation is half the battle. Use a consistent naming convention for your output files (e.g., `subs_passive.txt`, `subs_resolved.txt`) to make grepping easier.