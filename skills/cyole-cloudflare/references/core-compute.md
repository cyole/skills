---
name: core-compute
description: Develop, build, deploy, and observe Cloudflare Workers, Pages, Tunnels, and Images using `cf` and `cloudflare.config.ts`.
---

# Compute & Network: Workers, Pages, Tunnels & Images

## Project Lifecycle (`cloudflare.config.ts`)

`cf` replaces `wrangler.toml`/`wrangler.jsonc` with `cloudflare.config.ts` and integrates with Vite+.

```bash
# New project or migrate from Wrangler
cf init my-worker                  # Scaffolds Worker + cloudflare.config.ts + Vite+
cf init .                          # Set up existing project (offers Wrangler migration)
cf migrate                         # Migrate a Wrangler project to cf

# Local dev, typegen, build, deploy
cf workers types                   # Generate Worker binding types (.cloudflare/types/index.d.ts)
cf dev                             # Run local Cloudflare dev server
cf dev --profile work              # Run dev server with a specific auth profile
cf build                           # Build standardized Build Output
cf deploy --dry-run                # Build and validate without uploading
cf deploy                          # Build and deploy Worker / full-stack app
cf deploy --prebuilt               # Deploy existing Build Output without rebuilding
cf deploy ./dist                   # Deploy prebuilt static assets-only directory
```

## Workers Operations

```bash
# Inspect and manage Workers
cf workers list
cf workers get my-worker
cf workers check                   # Profile startup performance
cf workers delete my-worker

# Versions, previews, and triggers
cf workers versions create --tag v1 --message "release"   # Upload without promoting
cf workers deployments list --worker my-worker
cf workers triggers deploy         # Apply configured routes and cron triggers
cf previews deploy                 # Deploy a preview URL

# Secrets (prefer bulk-edit when updating multiple secrets)
cf workers secrets list --worker my-worker
cf workers secrets update API_KEY --worker my-worker --type secret_text --text "..."
cf workers secrets bulk-edit --worker my-worker --body '...'
cf workers secrets delete API_KEY --worker my-worker
# Or attach secrets during deploy: cf deploy --secrets-file .env.prod
```

## Live Logs (Observability Tail)

```bash
cf observability tail --worker my-worker
cf observability tail --all
cf observability tail --worker my-worker \
  --filters '{"filterCombination":"and","filters":[{"key":"$metadata.level","type":"string","operation":"eq","value":"error"}]}'
```

## Pages

```bash
cf pages list
cf pages create --body '{"name":"my-site","production_branch":"main"}'
cf pages get my-site
cf pages deploy ./dist             # Deploy static build output to Pages
cf pages deployments list --project-name my-site
cf pages domains list --project-name my-site
cf pages build-cache purge --project-name my-site
cf pages delete my-site
```

## Tunnels & Images

```bash
# Cloudflare Tunnels (uses cf-managed cloudflared binary)
cf tunnels list
cf tunnels quick-start http://localhost:3000   # Temporary trycloudflare.com URL
cf tunnels run <tunnel-name>                   # Run a named tunnel
cf tunnels tail <tunnel-id>                    # Stream remote cloudflared logs
cf tunnels create --body '{"name":"my-tunnel"}'

# Cloudflare Images
cf images list
cf cli search "cloudflare images upload"       # Discover exact upload/variant commands
```

<!--
Source references:
- https://github.com/cloudflare/cf
- https://developers.cloudflare.com/workers/
- https://developers.cloudflare.com/pages/
- https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/
-->
