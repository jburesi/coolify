---
type: changed
breaking: true
---
Changed the Supabase template to use Envoy, PostgreSQL 17, current API keys, and RustFS

- Envoy serves HTTP internally on port 8000 through Coolify routing without publishing a host port; it does not provide Kong's HTTPS listener on port 8443
- The S3 backend now uses RustFS instead of Silo; objects in the previous storage volume are not copied automatically
- The S3 bucket can be configured with `GLOBAL_S3_BUCKET` and defaults to `stub`
- RustFS bucket initialization uses the same credentials as Storage; RustFS and Storage API use current upstream versions
- Legacy HS256 keys remain supported, with optional JWKS signing and verification keys and opaque publishable/secret API keys
- Optional SMTP/OpenAI settings default to empty
- Coolify's S3 storage and integrated log collection remain enabled
