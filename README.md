# Web Hacking Toolbox

Collection of bash scripts for bug bounty recon and enumeration. Each script works standalone with CLI flags, but also reads from stdin so you can chain them together in a pipeline.

All scripts follow the same pattern: pass a target with a flag for manual use, or pipe targets in for automation.

## Scripts

- [github_secret_scan.sh](#github-secret-scan) - Scan a GitHub org's repos for leaked secrets
- [crtsh_subs.sh](#crtsh-subdomain-scraper) - Pull subdomains from certificate transparency logs
- [puredns_brute.sh](#puredns-brute-force) - DNS brute-force subdomain discovery
- [alterx_permute.sh](#alterx-permutations) - Generate subdomain permutations from a known list
- [scope_filter.sh](#scope-filter) - Filter domain lists to keep only in-scope targets
- [subfinder_httpx.sh](#subfinder--httpx-probe) - Discover subdomains and probe for live hosts
- [vhost_fuzz.sh](#vhost-fuzzing) - Find virtual hosts via Host header fuzzing
- [ferox_enum.sh](#feroxbuster-directory-enumeration) - Recursive directory and file brute-forcing

## Requirements

Different scripts need different tools. Install what you need:

| Tool | Install | Used by |
|------|---------|---------|
| [Kingfisher](https://github.com/WithSecureLabs/kingfisher) | `pipx install kingfisher` | github_secret_scan |
| [pureDNS](https://github.com/d3mondev/puredns) | `go install github.com/d3mondev/puredns/v2@latest` | puredns_brute |
| [subfinder](https://github.com/projectdiscovery/subfinder) | `go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest` | subfinder_httpx |
| [httpx](https://github.com/projectdiscovery/httpx) | `go install github.com/projectdiscovery/httpx/cmd/httpx@latest` | subfinder_httpx |
| [alterx](https://github.com/projectdiscovery/alterx) | `go install github.com/projectdiscovery/alterx/cmd/alterx@latest` | alterx_permute |
| [ffuf](https://github.com/ffuf/ffuf) | `go install github.com/ffuf/ffuf/v2@latest` | vhost_fuzz |
| [feroxbuster](https://github.com/epi052/feroxbuster) | `sudo apt install feroxbuster` | ferox_enum |
| curl, jq | `sudo apt install curl jq` | crtsh_subs, github_secret_scan |

Wordlists: most scripts default to paths under `/usr/share/wordlists/SecLists-master/`. Grab SecLists if you don't have it:

```bash
sudo git clone https://github.com/danielmiessler/SecLists.git /usr/share/wordlists/SecLists-master
```

---

## GitHub Secret Scan

Pulls every repo from a GitHub org and runs Kingfisher against each one. Handles API pagination automatically.

```bash
# Manual
./github_secret_scan.sh -o TargetOrg -t ghp_yourtoken

# With env var
export GITHUB_TOKEN=ghp_yourtoken
./github_secret_scan.sh -o TargetOrg

# Custom output and rate limit delay
./github_secret_scan.sh -o TargetOrg -t ghp_yourtoken -f results.txt -d 2
```

| Flag | Description | Default |
|------|-------------|---------|
| `-o` | GitHub org name (required) | |
| `-t` | GitHub personal access token | `$GITHUB_TOKEN` |
| `-f` | Output file | `kingfisher_<org>_secretscan.txt` |
| `-p` | Repos per API page (max 100) | `100` |
| `-d` | Delay between scans (seconds) | `0` |

---

## crt.sh Subdomain Scraper

Queries certificate transparency logs on crt.sh to find subdomains. Has two modes: regular (non-wildcard) and wildcard extraction.

```bash
# Get non-wildcard subdomains
./crtsh_subs.sh -d example.com

# Get wildcard subdomains (strips the *. prefix)
./crtsh_subs.sh -d example.com -w

# Pipe multiple domains
cat domains.txt | ./crtsh_subs.sh

# Save to file while also outputting to stdout
./crtsh_subs.sh -d example.com -o subs.txt
```

| Flag | Description | Default |
|------|-------------|---------|
| `-d` | Target domain | |
| `-w` | Wildcard mode (extract wildcard subs) | off |
| `-o` | Output file | stdout only |

---

## pureDNS Brute Force

Brute-forces subdomains using pureDNS with configurable rate limits and resolver lists.

```bash
# Manual
./puredns_brute.sh -d example.com

# Custom rate limits
./puredns_brute.sh -d example.com -R 500 -T 150

# Pipe domains
cat targets.txt | ./puredns_brute.sh -R 500
```

| Flag | Description | Default |
|------|-------------|---------|
| `-d` | Target domain | |
| `-w` | DNS wordlist | `dns-Jhaddix.txt` |
| `-r` | Resolvers file | `/usr/share/wordlists/resolvers.txt` |
| `-R` | Rate limit (public resolvers) | `1000` |
| `-T` | Rate limit (trusted resolvers) | `300` |
| `-o` | Output file | `<domain>.puredns.txt` |

---

## alterx Permutations

Takes a list of known subdomains and generates permutations to find ones you might have missed.

```bash
# From file
./alterx_permute.sh -i known_subs.txt

# Piped from another script
./crtsh_subs.sh -d example.com | ./alterx_permute.sh

# Save output
./alterx_permute.sh -i subs.txt -o permutations.txt
```

| Flag | Description | Default |
|------|-------------|---------|
| `-i` | Input file with subdomains | |
| `-o` | Output file | stdout only |
| `-e` | Enrich mode | on |

---

## Scope Filter

Filters a domain list using a regex pattern. By default it keeps matching lines (in-scope). Use `-v` to invert and drop matches instead.

```bash
# Keep only in-scope domains
cat all_subs.txt | ./scope_filter.sh -s "example\.com"

# From file, save output
./scope_filter.sh -s "example\.com" -i all_subs.txt -o inscope.txt

# Invert: remove specific domains
cat subs.txt | ./scope_filter.sh -s "staging\.example\.com" -v
```

| Flag | Description | Default |
|------|-------------|---------|
| `-s` | Regex pattern for scope (required) | |
| `-i` | Input file | stdin |
| `-o` | Output file | stdout only |
| `-v` | Invert match (keep non-matching) | off |

---

## Subfinder + httpx Probe

Discovers subdomains with subfinder and immediately probes them with httpx to get status codes, titles, web servers, ASN info, and more. Based on the jhaddix recon one-liner.

```bash
# Single domain
./subfinder_httpx.sh -d example.com

# From a file of apex domains
./subfinder_httpx.sh -f apex_domains.txt

# Pipe targets
cat apexes.txt | ./subfinder_httpx.sh

# Custom ports and output directory
./subfinder_httpx.sh -d example.com -p "80,443,8080" -o ./results/
```

| Flag | Description | Default |
|------|-------------|---------|
| `-d` | Target domain | |
| `-f` | File with apex domains | |
| `-o` | Output directory | current dir |
| `-p` | Ports to probe | `80,8080,443,8443,4443,8888` |
| `-t` | httpx threads | `15` |
| `-a` | Use all subfinder sources | on |

---

## VHost Fuzzing

Fuzzes the Host header with ffuf to discover virtual hosts that aren't publicly listed in DNS.

```bash
# Manual
./vhost_fuzz.sh -u https://example.com

# With filtering
./vhost_fuzz.sh -u https://example.com -fc 404,302

# Pipe targets
cat live_hosts.txt | ./vhost_fuzz.sh -t 20
```

| Flag | Description | Default |
|------|-------------|---------|
| `-u` | Target URL (required) | |
| `-w` | Wordlist | `subdomains-top1million-5000.txt` |
| `-o` | Output file | `<hostname>.vhosts.json` |
| `-fc` | Filter status codes | |
| `-fs` | Filter response size | |
| `-t` | Threads | `40` |
| `-r` | Rate limit (req/sec) | unlimited |

---

## Feroxbuster Directory Enumeration

Recursive directory and file brute-forcing with feroxbuster. Good for finding hidden endpoints, admin panels, and backup files.

```bash
# Manual
./ferox_enum.sh -u https://example.com

# With extensions and rate limiting
./ferox_enum.sh -u https://example.com -t 5 -r 10 -e php,html

# Pipe targets
cat live_hosts.txt | ./ferox_enum.sh -t 3 -r 5

# Disable recursion
./ferox_enum.sh -u https://example.com -n
```

| Flag | Description | Default |
|------|-------------|---------|
| `-u` | Target URL | |
| `-w` | Wordlist | `DirBuster small lowercase` |
| `-t` | Threads | `1` |
| `-r` | Rate limit (req/sec) | `1` |
| `-s` | Max concurrent scans | `5` |
| `-o` | Output file | `<hostname>.ferox.txt` |
| `-e` | File extensions | |
| `-x` | Filter status codes | |
| `-n` | Disable recursion | off |
| `-A` | Random User-Agent | on |
| `-g` | Collect links from responses | on |

---

## Chaining Scripts

The real power is piping these together. Here are some example workflows:

**Full subdomain discovery pipeline:**
```bash
# crt.sh -> permutations -> resolve -> probe
./crtsh_subs.sh -d example.com \
  | ./alterx_permute.sh \
  | ./scope_filter.sh -s "example\.com" \
  > candidates.txt

cat candidates.txt | ./puredns_brute.sh -d example.com
```

**Discover and scan:**
```bash
# Find subdomains, probe live ones, then directory brute-force each
./subfinder_httpx.sh -d example.com \
  | grep -oP 'https?://[^\s]+' \
  | ./ferox_enum.sh -t 3 -r 5
```

**Multi-domain recon from a scope file:**
```bash
cat scope.txt | ./crtsh_subs.sh | sort -u > all_subs.txt
cat all_subs.txt | ./subfinder_httpx.sh -p "80,443"
```
