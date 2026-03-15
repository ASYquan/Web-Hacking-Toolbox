# Github-Scraper

Pulls all repos from a GitHub org and runs Kingfisher secret scanning against each one. Handles pagination automatically so you don't miss anything, and logs results to a file.

Built for bug bounty recon where you need to quickly check an org's public repos for leaked secrets, API keys, and credentials.

## Requirements

- [Kingfisher](https://github.com/WithSecureLabs/kingfisher)
- `curl`
- `jq`

## Usage

```bash
# Basic usage
./github_secret_scan.sh -o TargetOrg -t ghp_yourtoken

# Use env var for token
export GITHUB_TOKEN=ghp_yourtoken
./github_secret_scan.sh -o TargetOrg

# Custom output file with rate limit delay
./github_secret_scan.sh -o TargetOrg -t ghp_yourtoken -f results.txt -d 2
```

## Options

| Flag | Description | Default |
|------|-------------|---------|
| `-o` | GitHub org name (required) | |
| `-t` | GitHub PAT (or set `GITHUB_TOKEN`) | |
| `-f` | Output file | `kingfisher_<org>_secretscan.txt` |
| `-p` | Repos per API page (max 100) | `100` |
| `-d` | Delay between scans in seconds | `0` |
| `-h` | Show help | |
