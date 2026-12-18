---
name: core-storage
description: Manage Cloudflare R2 buckets and objects, D1 databases and migrations, and Workers KV namespaces and keys with `cf` (remote and `--local`).
---

# Storage: R2, D1 & KV

Add `--local` (and optionally `--persist-to <dir>`, default `.cloudflare/state`) to supported commands to operate on local Miniflare state instead of production.

## R2 (Object Storage)

Object commands require `--bucket-name <name>`. Keep literal slashes `/` in `<object-key>` (do not percent-encode as `%2F`).

```bash
# Buckets
cf r2 buckets list
cf r2 buckets create --body '{"name":"my-bucket"}'
cf r2 buckets get my-bucket
cf r2 buckets cors list --bucket-name my-bucket
cf r2 buckets domains custom list --bucket-name my-bucket
cf r2 buckets domains managed get --bucket-name my-bucket   # r2.dev public access status
cf r2 buckets delete my-bucket

# Objects (remote or --local)
cf r2 objects list --bucket-name my-bucket --prefix "uploads/"
cf r2 objects put path/to/file.png --bucket-name my-bucket --file ./file.png --content-type image/png
cf r2 objects put notes/hello.txt --bucket-name my-bucket --body "hello" --content-type text/plain
cf r2 objects get path/to/file.png --bucket-name my-bucket > ./file.png
cf r2 objects get notes/hello.txt --bucket-name my-bucket --text
cf r2 objects delete path/to/file.png --bucket-name my-bucket
cf r2 objects bulk-delete --bucket-name my-bucket --body '["a.txt","b.txt"]'

# Short-lived S3 credentials scoped to specific buckets
cf schema r2 temporary-credentials
```

## D1 (Serverless SQLite)

**Important:** `cf d1 query`, `cf d1 raw`, and `cf d1 migrations apply` require the **UUID `<database-id>`** (from `cf d1 list`), not the database name or binding name.

```bash
# Databases
cf d1 list
cf d1 list -q | jq '.[] | {uuid, name}'
cf d1 create --body '{"name":"my-db"}'
cf d1 get <database-id>
cf d1 delete <database-id>

# Queries (use --local for local Miniflare DB; omit for remote)
cf d1 query <database-id> --sql "SELECT * FROM users LIMIT 10"
cf d1 query <database-id> --sql "SELECT * FROM users WHERE id = ?" --params 42
cf d1 raw <database-id> --local --sql "SELECT name FROM sqlite_master WHERE type='table'"

# Migrations (wire-compatible with wrangler d1 migrations; default dir: ./migrations)
cf d1 migrations create init_schema                  # Local-only; creates numbered .sql file
cf d1 migrations list <database-id> --local          # List unapplied migrations as JSON
cf d1 migrations apply <database-id> --local         # Apply locally
cf d1 migrations apply <database-id> --dry-run       # Preview remote apply
cf d1 migrations apply <database-id>                 # Apply to production
# For Drizzle nested layout, pass: --pattern "<dir>/*/migration.sql"

# Point-in-time recovery
cf d1 time-travel --help
```

## Workers KV

Key commands require `--namespace-id <id>` (from `cf kv namespaces list`).

```bash
# Namespaces
cf kv namespaces list
cf kv namespaces create --body '{"title":"MY_KV"}'
cf kv namespaces update <namespace-id> --body '{"title":"NEW_NAME"}'
cf kv namespaces delete <namespace-id>

# Keys (remote or --local)
cf kv keys list --namespace-id <namespace-id> --prefix "cfg:"
cf kv keys put cfg:theme --namespace-id <namespace-id> --body "dark" --expiration-ttl 3600
cf kv keys put cfg:data --namespace-id <namespace-id> --file ./data.json --metadata '{"v":1}'
cf kv keys get cfg:theme --namespace-id <namespace-id> --text
cf kv keys delete cfg:theme --namespace-id <namespace-id>

# Bulk operations
cf kv keys bulk-get --namespace-id <namespace-id> --body '{"keys":["k1","k2"]}'
cf kv keys bulk-put --namespace-id <namespace-id> --body '[{"key":"k1","value":"v1"}]'
cf kv keys bulk-delete --namespace-id <namespace-id> --body '["k1","k2"]'
```

## Local Simulation Coverage (`--local`)

Supported without a running dev server (cold-state Miniflare):
- **KV**: `keys get`, `list`, `put`, `delete`, `bulk-get`
- **D1**: `raw`, `migrations list`, `migrations apply`
- **R2**: `objects get`, `put`, `list`, `bulk-delete`

Commands without a local equivalent error out rather than silently hitting production.

<!--
Source references:
- https://github.com/cloudflare/cf
- https://developers.cloudflare.com/r2/
- https://developers.cloudflare.com/d1/
- https://developers.cloudflare.com/kv/
-->
