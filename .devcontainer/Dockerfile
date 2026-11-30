# ZedSuite build container: debian:trixie-slim with Node 22, the Tauri v2
# build packages and a minimal Rust toolchain.

# Build stage only: the Node binary and npm are copied out of it below.
FROM node:22-trixie-slim AS node

FROM debian:trixie-slim

ARG DEBIAN_FRONTEND=noninteractive

# Tauri v2 prerequisites for Debian, plus the basics for building.
RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential pkg-config curl wget file ca-certificates git git-lfs xz-utils \
        libwebkit2gtk-4.1-dev libxdo-dev libssl-dev \
        libayatana-appindicator3-dev librsvg2-dev \
    && rm -rf /var/lib/apt/lists/*

# Node 22 + npm.
COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/npm
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
 && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

# Non-root user. The dev container CLI remaps its UID/GID to yours on start.
RUN useradd --create-home --uid 1000 --shell /bin/bash dev

USER dev
ENV CARGO_HOME=/home/dev/.cargo \
    RUSTUP_HOME=/home/dev/.rustup \
    PATH=/home/dev/.cargo/bin:$PATH

# Rust stable, minimal profile, plus what the editor needs for code intelligence.
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
      | sh -s -- -y --profile minimal --default-toolchain stable --no-modify-path \
 && rustup component add rust-src rust-analyzer rustfmt

# linuxdeploy (downloaded by Tauri when it bundles the AppImage) is itself an
# AppImage. Containers have no FUSE, so let it unpack itself and run instead.
ENV APPIMAGE_EXTRACT_AND_RUN=1
