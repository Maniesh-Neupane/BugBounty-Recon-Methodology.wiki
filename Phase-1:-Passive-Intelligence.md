## 🛡️ Phase 1: Passive Intelligence & Scope Mapping

The goal of this phase is to find **every** possible asset belonging to the target without ever sending a packet directly to their servers.

### 1.1 ASN & Org Discovery
Before subdomains, find the IP space.
```bash
# Get ASN from domain and find all associated IP ranges
amass intel -org "Target Name"
asnmap -d target.com | dnsx -silent > ip_ranges.txt