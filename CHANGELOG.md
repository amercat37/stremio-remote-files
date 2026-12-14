# Changelog

All notable changes to this project will be documented here.

## [Unreleased]

### Security
- Outside door (`:443`, host port 11443) no longer trusts IP addresses: behind Docker's port publishing every
  request arrives from the Docker gateway (`172.x.0.1`), which `TRUSTED_NETWORKS` (`172.16.0.0/12`) counted as
  internal — so `/internal*` catalogs and media were open to the internet. `/admin*` and `/internal*` now answer
  `404` there; `/external*` is unchanged (token-checked in FastAPI)

### Changed
- **Breaking:** internal (LAN/VPN) access uses the inside door only — `MEDIA_BASE_URL_INTERNAL`, the internal
  configure page and the admin page move to `http://<lan-ip>:11080`
- Media files are served directly on the outside door (the former `forward_auth` to `/auth` never received a
  token — stream URLs carry none)
- Optional deployment-specific Caddy settings: `*.caddy` files in `volumes/stremio-remote-files-proxy/local/`
  (not committed) are loaded into the outside door, e.g. an access log to your monitoring

### Fixed
- Admin and configure pages returned HTTP 500 with Starlette 1.x: `TemplateResponse` now takes the
  request first (`TemplateResponse(request, name)`)

### Changed
- Scanner sidecar base image: Alpine 3.20 (end of life) → 3.23
- Python dependencies pinned to exact versions in `app/requirements.txt` (generated from the new
  `app/requirements.in`), so builds are reproducible and can be checked for known vulnerabilities

## [1.3.0] - 2026-01-06

### Added
- Support for custom stream provider display names via environment variables:
  - `STREAM_PROVIDER_NAME_INTERNAL`
  - `STREAM_PROVIDER_NAME_EXTERNAL`

### Changed
- Improved file size display in stream titles:
  - Files under 1 GB now display in MB
  - Files 1 GB and larger display in GB
- Refactored stream construction logic to use a shared helper for movies and series (no behavior change)
- Automatic library refresh via scheduled background scans:
  - New cron-based scan sidecar container
  - Configurable scan schedule using `SCAN_CRON`
  - Uses existing admin scan endpoint and `ADMIN_SCAN_TOKEN`
- Support for configurable media folder names:
  - Movie and series subfolder names under `/media` can now be customized
  - Controlled via `MOVIES_DIR_NAME` and `SERIES_DIR_NAME`
  - Defaults remain `movies` and `series` for backward compatibility
- Improved TV episode filename detection to support real-world naming formats

### Notes
- No breaking changes
- Existing configurations continue to work without modification

## 1.2.0
- Default prevention of duplicate catalogs when using internal + external access
- Clarified and enforced token-based security model
- Improved admin scanning behavior and documentation
- Hardened proxy / API responsibility boundaries

## 1.1.2
- Minor fixes and documentation updates
