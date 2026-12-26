# Changelog

## 0.1.3 - 2026-12-26

### Fixed

- **WD102:** bindings under `ratelimits`, `send_email`, `assets`, `analytics_engine_datasets` and other sections are no longer reported as undeclared. Bindings are now discovered by their `binding` or `name` field, in JSONC and TOML.
- **WD103:** `interface Env extends __BaseEnv_Env` from `wrangler types` is now read correctly, so declared bindings are no longer reported as missing.
- **WD101:** now covers every binding type that named environments don't inherit, including `ratelimits` and `secrets.required`. Projects with named environments may see new, valid findings.

## 0.1.2 - 2026-10-24

- Added JSDoc coverage for JSR and fixed the license badge.

## 0.1.1 - 2026-10-24

- Release through the OIDC trusted publisher.

## 0.1.0 - 2026-10-24

- Initial release.
