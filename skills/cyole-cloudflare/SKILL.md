---
name: cyole-cloudflare
description: Manage Cloudflare resources and deploy Workers/Pages using the unified `cf` CLI (v1.1.0+). Use when working with Cloudflare domains/zones, DNS records, SSL/TLS, cache purging, R2 buckets/objects, D1 databases/migrations, KV namespaces/keys, Workers, Pages, Tunnels, or `cloudflare.config.ts`.
metadata:
  author: Cyole
  version: "2026.12.18"
  source: https://github.com/cloudflare/cf
---

# Cloudflare (`cf` CLI)

> Based on `cf` v1.1.0 (Cloudflare's unified CLI replacing legacy `wrangler` workflows).

## Agent Workflow & Discovery Rules

1. **Discover unknown commands with `cf cli search`**, not nested `--help` chains:
   ```bash
   cf cli search "purge cache by url"
   cf <discovered command> --help
   cf schema <command>               # Exact OpenAPI request/response JSON schema
   ```
2. **Search live docs without logging in**:
   ```bash
   cf docs search "d1 migrations"    # Returns JSON with title, description, url
   # Fetch a result URL with header `Accept: text/markdown` to read the full page
   ```
3. **Keep search queries strictly anonymous**: Never put real domain names, account/zone/resource IDs, emails, or tokens into `cf cli search` or `cf docs search`. Describe only the action and resource type.
4. **Preview mutations first**: Most mutating commands support `--dry-run` to validate arguments and inspect the request without executing. Confirm destructive actions (deleting zones, DNS records, buckets, D1 databases, or production Workers) with the user first.
5. **Handle stdout vs stderr cleanly**:
   - Structured API responses are JSON on `stdout` — pipe to `jq` and pass `-q` in scripts.
   - Prompts, progress, warnings, and notices go to `stderr`.
   - Binary retrieval commands (`cf r2 objects get`, `cf kv keys get`) write raw bytes to `stdout`; pass `--text` for UTF-8 text output.

## Global Flags

| Flag | Purpose |
|------|---------|
| `-z, --zone <domain\|id>` | Target zone by domain name or Zone ID (overrides `CLOUDFLARE_ZONE_ID`) |
| `-q, --quiet` | Suppress non-essential notices on stderr (keeps warnings and prompts) |
| `--profile <name>` | Use a named OAuth profile (overrides `CLOUDFLARE_AUTH_PROFILE`) |
| `-m, --mode <mode>` | Mode used to evaluate `cloudflare.config.ts` |
| `--local` | Run against local Miniflare state instead of production (KV, D1, R2) |
| `--persist-to <dir>` | Custom local state directory with `--local` (default: `.cloudflare/state`) |
| `--dry-run` | Validate and preview request without executing (on supported commands) |
| `--body '<json>'` | Pass raw JSON request body directly (bypasses individual flags) |

## Authentication

Credentials resolve in order: `CLOUDFLARE_API_TOKEN` env var -> `--profile` / `CLOUDFLARE_AUTH_PROFILE` / nearest directory profile binding -> default OAuth profile.

```bash
cf auth whoami                     # Check current user and active profile
cf auth login                      # Authenticate default profile
cf auth create work                # Create a named profile
cf auth activate work              # Bind profile to current directory
cf auth list                       # List all profiles
cf auth scopes [product]           # Inspect granted OAuth scopes
```

## References

| Topic | Covers | Reference |
|-------|--------|-----------|
| Domains & Edge | Zones, DNS records (CRUD/batch/export), Cache purge, SSL/TLS, Email Routing | [core-domains](references/core-domains.md) |
| Storage | R2 buckets & objects, D1 SQL & migrations, KV namespaces & keys, `--local` state | [core-storage](references/core-storage.md) |
| Compute & Network | Workers & Pages (`init`/`dev`/`build`/`deploy`/`migrate`), secrets, live tail, Tunnels, Images | [core-compute](references/core-compute.md) |
