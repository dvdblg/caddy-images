ARG CADDY_VERSION=2.11.9

FROM caddy:${CADDY_VERSION}-builder AS builder

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    xcaddy build \
      --with github.com/mholt/caddy-dynamicdns@v0.0.0-20260805195708-67d107a42c02 \
      --with github.com/caddy-dns/cloudflare@v0.2.4

RUN /usr/bin/caddy list-modules | grep -Fx dynamic_dns \
    && /usr/bin/caddy list-modules | grep -Fx dns.providers.cloudflare

FROM caddy:${CADDY_VERSION}

COPY --from=builder /usr/bin/caddy /usr/bin/caddy
