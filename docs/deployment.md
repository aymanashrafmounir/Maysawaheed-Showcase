# Deployment

The production project targets Cloudflare Pages.

## Required Services

- Cloudflare Pages project
- D1 database
- R2 bucket
- Wrangler CLI

## Example Bindings

```toml
[[d1_databases]]
binding = "DB"
database_name = "maysa-d1"
database_id = "replace-with-d1-id"

[[r2_buckets]]
binding = "R2"
bucket_name = "maysa-media"
```

## Example Secrets

```env
ADMIN_PASSWORD=
ADMIN_SECRET=
PUBLIC_SITE_URL=
PUBLIC_R2_BASE=
```

