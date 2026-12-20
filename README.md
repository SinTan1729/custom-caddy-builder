# Caddy builder with modules

This repo builds a custom image for caddy with the modules that I use. This is for my personal
use, but feel free to use the image if it fits your needs.

The container is [available on GHCR](https://ghcr.io/sintan1729/caddy) for `linux/amd64` and `linux/arm64`. Just use the following container image.

```bash
ghcr.io/sintan1729/caddy:latest
```

It works with `podman`, `docker`, and any other OCI-compatibale container engine.

A workflow checks updates for `caddy` and the plugins daily, and builds new docker images whenever necessary.

[![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/sintan1729/custom-caddy-builder/update-and-release.yml)](https://github.com/SinTan1729/custom-caddy-builder/actions/workflows/update-and-release.yml)

## Modules

- [github.com/caddy-dns/cloudflare](https://pkg.go.dev/github.com/caddy-dns/cloudflare)
- [pkg.jsn.cam/caddy-defender](https://pkg.go.dev/pkg.jsn.cam/caddy-defender) (with `tor` ranges enabled)
- [github.com/mholt/caddy-ratelimit](https://pkg.go.dev/github.com/mholt/caddy-ratelimit)
- [github.com/caddy-dns/desec](https://pkg.go.dev/github.com/caddy-dns/desec)
- [github.com/SinTan1729/caddy-wikijs-metatags](https://pkg.go.dev/github.com/SinTan1729/caddy-wikijs-metatags)
- [github.com/SinTan1729/caddy-mib](https://pkg.go.dev/github.com/SinTan1729/caddy-mib)
