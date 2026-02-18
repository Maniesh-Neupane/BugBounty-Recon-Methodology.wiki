### 🚀 Phase 2: Active Recon & Probing

| Step | Focus | Primary Tools | Example Command |
| :--- | :--- | :--- | :--- |
| **2.1 Port Scanning** | Services & Ports | `naabu`, `nmap` | `naabu -list subdomains.txt` |
| **2.2 Web Probing** | HTTP/HTTPS Status | `httpx` | `httpx -l subs.txt -sc -td` |
| **2.3 Fuzzing** | Hidden Files/Dirs | `ffuf`, `dirsearch` | `ffuf -u URL/FUZZ -w wordlist` |
| **2.4 Content Discovery** | JS Files & Params | `katana`, `gau` | `katana -u https://target.com` |

---
**Next Steps:** After completing these scans, move to vulnerability analysis for specific services found.