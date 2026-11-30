# Caddy images

Custom [Caddy](https://caddyserver.com/) images with Cloudflare DNS support, published to GitHub Container Registry for `linux/amd64` and `linux/arm64`.

| Image | Use it for | Dockerfile |
| --- | --- | --- |
| `ghcr.io/dvdblg/caddy-dynamicdns` | Running Caddy with a Caddyfile and updating DNS records when your public IP changes with [caddy-dynamicdns](https://github.com/mholt/caddy-dynamicdns). | [DDNS](images/ddns-cloudflare/Dockerfile) |
| `ghcr.io/dvdblg/caddy-docker-proxy` | Configuring Caddy from Docker labels with [Caddy Docker Proxy](https://github.com/lucaslorentz/caddy-docker-proxy). | [Docker Proxy](images/docker-proxy-cloudflare/Dockerfile) |

Both images include the [Cloudflare DNS module](https://github.com/caddy-dns/cloudflare) for DNS-01 certificate challenges. To use it, configure a Cloudflare API token with access to the relevant DNS zone. The Docker Proxy image runs `caddy docker-proxy` by default and needs access to the Docker API to read labels.

## Pull an image

```sh
docker pull ghcr.io/dvdblg/caddy-dynamicdns:latest
docker pull ghcr.io/dvdblg/caddy-docker-proxy:latest
```

## Build locally

Run from the repository root:

```sh
docker build -f images/ddns-cloudflare/Dockerfile -t caddy-dynamicdns .
docker build -f images/docker-proxy-cloudflare/Dockerfile -t caddy-docker-proxy .
```

## CI and dependency updates

Pull requests into `main` build both images without publishing. **Docker build check** reports whether both builds passed. The [publish workflow](.github/workflows/docker-publish.yml) pushes images to GHCR on pushes to `main` and on `v*` tags.

[Renovate](renovate.json) tracks stable Caddy image tags and Go module versions pinned in the Dockerfiles. `caddy-dynamicdns` is pinned to a commit because it has no stable tags. Patch updates and minor updates to dependencies already at v1 or later are eligible for auto-merge. To enforce CI before auto-merging, require **Docker build check** on `main` and enable GitHub auto-merge.

## License

[Apache License 2.0](LICENSE).
