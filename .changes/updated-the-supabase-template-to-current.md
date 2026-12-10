---
type: changed
breaking: true
---
Changed the Supabase template to use Envoy, PostgreSQL 17, current API keys, and RustFS

- Envoy serves HTTP internally on port 8000 through Coolify routing without publishing a host port; it does not provide Kong's HTTPS listener on port 8443
- The S3 backend now uses RustFS instead of Silo; objects in the previous storage volume are not copied automatically
- The S3 bucket can be configured with `GLOBAL_S3_BUCKET` and defaults to `stub`
- RustFS bucket initialization uses the same credentials as Storage; Supabase service images follow current upstream tags
- Coolify excludes the one-shot RustFS bucket initializer from the stack status
- Legacy HS256 keys remain supported, with optional JWKS signing and verification keys and opaque publishable/secret API keys
- Envoy translates opaque API keys for Storage, and Edge Functions preserve Supabase request metadata when forwarding requests
- The sample `hello` Edge Function uses Supabase's publishable/secret key authentication
- Optional SMTP/OpenAI settings default to empty
- Coolify's S3 storage and integrated log collection remain enabled
