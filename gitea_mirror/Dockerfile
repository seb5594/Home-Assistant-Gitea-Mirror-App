ARG BUILD_FROM=ghcr.io/seb5594/home-assistant-base:3.25

# Keep the upstream OCI tag as the release feed for the shared follower and Renovate.
# The same version is a Git tag: from 3.88.0 the OCI image no longer contains the JS layout
# required by the Supervisor ingress wrapper, so build release sources instead.
# renovate: datasource=docker depName=ghcr.io/raylabshq/gitea-mirror
ARG GITEA_MIRROR_VERSION=v3.88.0
# Build and run with the same Alpine (musl) Bun.
# renovate: datasource=docker depName=docker.io/oven/bun
ARG BUN_VERSION=1.5.0-alpine

FROM docker.io/oven/bun:${BUN_VERSION} AS bun

FROM bun AS gitea-mirror
ARG GITEA_MIRROR_VERSION
WORKDIR /app
RUN apk add --no-cache git \
    && git clone --depth 1 --branch "${GITEA_MIRROR_VERSION}" https://github.com/RayLabsHQ/gitea-mirror.git .
RUN bun install --frozen-lockfile \
    && bun run build \
    && mkdir -p dist/scripts \
    && for script in scripts/*.ts; do \
         if [ "$script" != scripts/runtime-server.ts ]; then \
           name="${script##*/}"; \
           bun build "$script" --target=bun --outfile="dist/scripts/${name%.ts}.js" || exit 1; \
         fi; \
       done \
    && rm -rf node_modules \
    && bun install --production --omit=peer --frozen-lockfile \
    && test -s dist/server/entry.mjs \
    && test -s dist/scripts/startup-env-config.js \
    && test -s dist/scripts/startup-recovery.js \
    && test -d drizzle \
    && test -d node_modules

FROM ${BUILD_FROM}

# Alpine's busybox is built without the httpd applet and sqlite3; git and git-lfs are what the
# application shells out to (pre-sync backups, push targets, LFS). bun needs the C++ runtime.
# APK resolves package versions from BUILD_FROM's repositories, keeping them aligned with its Alpine release.
# Previous git pin (disabled): git=2.54.0-r0
RUN apk add --no-cache \
    # Disabled Renovate marker (inactive): datasource=repology depName=alpine_3_25/libstdc++
    # Disabled package version: libstdc++=15.2.0-r9
    libstdc++ \
    # Disabled Renovate marker (inactive): datasource=repology depName=alpine_3_25/libgcc
    # Disabled package version: libgcc=15.2.0-r9
    libgcc \
    # Disabled Renovate marker (inactive): datasource=repology depName=alpine_3_25/git
    # Disabled package version: git=2.56.1-r0
    git \
    # Disabled Renovate marker (inactive): datasource=repology depName=alpine_3_25/git-lfs
    # Disabled package version: git-lfs=3.8.1-r1
    git-lfs \
    # Disabled Renovate marker (inactive): datasource=repology depName=alpine_3_25/sqlite
    # Disabled package version: sqlite=3.54.1-r1
    sqlite \
    # Disabled Renovate marker (inactive): datasource=repology depName=alpine_3_25/curl
    # Disabled package version: curl=8.24.0-r0
    curl \
    # Disabled Renovate marker (inactive): datasource=repology depName=alpine_3_25/jq
    # Disabled package version: jq=1.8.2-r0
    jq \
    && git lfs install --system \
    && addgroup -S -g 1001 gitea-mirror \
    && adduser -S -D -H -u 1001 -G gitea-mirror -h /data/home gitea-mirror

COPY --from=bun /usr/local/bin/bun /usr/local/bin/bun
RUN bun --version

WORKDIR /app
COPY --from=gitea-mirror /app/node_modules ./node_modules
COPY --from=gitea-mirror /app/dist ./dist
COPY --from=gitea-mirror /app/drizzle ./drizzle
COPY --from=gitea-mirror /app/package.json ./package.json
# The application keeps its database and secrets in data/; Home Assistant keeps /data.
RUN ln -s /data /app/data

COPY rootfs/ /
COPY licenses/ /usr/share/licenses/gitea-mirror/
COPY LICENSE THIRD_PARTY_NOTICES.md /usr/share/licenses/gitea-mirror/

# Git does not keep the executable bit when files are uploaded through the GitHub API.
RUN chmod a+x /usr/lib/gitea-mirror/*.sh \
    && find /etc/s6-overlay/s6-rc.d -type f \( -name run -o -name finish \) -exec chmod a+x {} +

ENV NODE_ENV=production \
    HOST=0.0.0.0 \
    PORT=8099 \
    DATABASE_URL=file:data/gitea-mirror.db

# Replaced independent app version: ARG BUILD_VERSION=1.0.0-alpha.6
ARG BUILD_VERSION=3.88.1
ARG BUILD_ARCH=amd64
RUN mkdir -p /etc/gitea-mirror && echo "${BUILD_VERSION}" >/etc/gitea-mirror/version
LABEL io.hass.version="${BUILD_VERSION}" \
    io.hass.type="addon" \
    io.hass.arch="${BUILD_ARCH}" \
    org.opencontainers.image.source="https://github.com/seb5594/Home-Assistant-Gitea-Mirror-App"

HEALTHCHECK --interval=1m --timeout=10s --start-period=1m --retries=3 \
    CMD ["/usr/lib/gitea-mirror/healthcheck.sh"]
