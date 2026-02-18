## 🛡️ Phase 1: Passive Intelligence & Scope Mapping

The goal of this phase is to find **every** possible asset belonging to the target without ever sending a packet directly to their servers.

### 1.1 ASN & Org Discovery
Before subdomains, find the IP space.
```bash
# Get ASN from domain and find all associated IP ranges
amass intel -org "Target Name"
asnmap -d target.com | dnsx -silent > ip_ranges.txt

# Run multiple tools and pipe to anew to avoid duplicates
subfinder -d target.com -all -recursive > sub1.txt
assetfinder --subs-only target.com > sub2.txt
amass enum -passive -d target.com > sub3.txt

cat sub1.txt sub2.txt sub3.txt | anew passive_subs.txt

# Fetch URLs from Wayback, OTX, and CommonCrawl
gau --subs target.com | anew historical_urls.txt
waymore -i target.com -mode U -oU waymore_urls.txt