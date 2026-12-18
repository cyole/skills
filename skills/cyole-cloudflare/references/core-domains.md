---
name: core-domains
description: Manage Cloudflare zones (domains), DNS records, cache purging, SSL/TLS, and email routing with `cf`.
---

# Domains, DNS, Cache & SSL

Pass `-z <domain-or-zone-id>` (or set `CLOUDFLARE_ZONE_ID`) on all zone-scoped commands.

## Zones

```bash
cf zones list                                       # List all domains in the account
cf zones list -q | jq '.[] | {id, name, status}'    # Compact domain summary
cf zones get -z example.com                         # Zone details
cf zones settings get -z example.com                # Inspect zone settings
cf zones settings edit -z example.com --body '...'  # Edit a zone setting
cf zones activation-check -z example.com            # Re-check nameserver activation
```

## DNS Records

```bash
# List and inspect
cf dns records list -z example.com
cf dns records list -q -z example.com | jq '.[] | {id, type, name, content, proxied}'
cf dns records export -z example.com                # Export BIND zone file

# Create (use --body JSON; inspect schema with `cf schema dns records create`)
cf dns records create -z example.com --dry-run \
  --body '{"type":"A","name":"app","content":"203.0.113.10","proxied":true,"ttl":1}'

cf dns records create -z example.com \
  --body '{"type":"CNAME","name":"docs","content":"my-site.pages.dev","proxied":true,"ttl":1}'

cf dns records create -z example.com \
  --body '{"type":"TXT","name":"@","content":"v=spf1 include:_spf.mx.cloudflare.net ~all","ttl":1}'

# Partial update vs full overwrite vs delete
cf dns records edit <dns-record-id> -z example.com --body '{"proxied":false}'
cf dns records update <dns-record-id> -z example.com --body '{"type":"A","name":"app","content":"203.0.113.20","proxied":true,"ttl":1}'
cf dns records delete <dns-record-id> -z example.com

# Batch apply (adds/edits/deletes in one request)
cf schema dns records bulk-apply
cf dns records bulk-apply -z example.com --body '{"posts":[...],"patches":[...],"deletes":[...]}'
```

### DNS Rules to Watch

- `ttl: 1` means "Auto" in Cloudflare.
- A/AAAA records cannot share the same name as a CNAME record.
- Confirm before deleting or modifying MX / SPF / DKIM / apex A/CNAME records.

## Cache Purge

`cf cache purge` deletes cached content across all data centers (next request is a `MISS`). Use `cf cache invalidate` to keep serving cache while revalidating with origin.

```bash
# Purge specific URLs
cf cache purge -z example.com --body '{"files":["https://example.com/app.js"]}'

# Purge by prefix or host (plan-dependent)
cf cache purge -z example.com --body '{"prefixes":["example.com/assets/"]}'
cf cache purge -z example.com --body '{"hosts":["cdn.example.com"]}'

# Purge everything in a zone (-f skips interactive confirmation)
cf cache purge -z example.com --dry-run --body '{"purge_everything":true}'
cf cache purge -z example.com -f --body '{"purge_everything":true}'
```

Verify a purge by requesting the URL and checking the `CF-Cache-Status: MISS` response header.

## SSL/TLS & Email Routing

```bash
# SSL/TLS
cf ssl verification -z example.com                  # Check certificate validation status
cf ssl recommendations -z example.com               # Recommended encryption mode for origin
cf ssl universal settings get -z example.com        # Universal SSL settings
cf ssl certificate-packs list -z example.com        # List certificate packs

# Email Routing
cf email-routing rules list -z example.com          # List zone routing rules
cf email-routing rules create -z example.com --body '...'
cf schema email-routing rules create                # Inspect exact rule payload
```

<!--
Source references:
- https://github.com/cloudflare/cf
- https://developers.cloudflare.com/dns/
- https://developers.cloudflare.com/cache/how-to/purge-cache/
-->
