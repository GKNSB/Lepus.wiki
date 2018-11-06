# New things in 2.2.5:

### ==== New Features ====
1. Entrust Certificates collector
2. CertSpotter collector
3. SSL identification on portscan & url generation
4. Reverse DNS submodule
5. Diff on resolved domains from previous run

### ==== Bug Fixes ====
1. Rewrite of the wildcard identification mechanism
2. Exception handling on Censys collector
3. Convert to lowercase and unique after final list is merged
4. ASN and WHOIS checks are only performed on public resolved IPs

### ==== Misc ====
1. Updated requirements.txt
2. Updated README.md
3. Removed --show-wildcards option
4. Small additions to permutation wordlist
5. Added top ~100k subdomains list under lists/
6. Added functionality to save results from collectors
7. Now saving project folders under results/
8. Showing total parts while progress-bar is loading