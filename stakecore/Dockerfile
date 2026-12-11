# syntax=docker/dockerfile:1
# check=skip=UndefinedVar,UserExist # setpriv in the entrypoint replaces the USER directive

# A headless zebrad built from this monorepo, for running a Crosslink node as a
# service. Not upstream's: zebra-crosslink/docker/Dockerfile is inherited from
# Zebra and takes zebra-crosslink/ as its build context, which cannot see the
# sibling crates the workspace depends on (../wallet, ../librustzcash, ../zebra-gui,
# ../clay-rs, ../tenderlink, ../patches). This one takes the REPOSITORY ROOT as its
# context and reuses upstream's runtime layout and entrypoint unchanged.
#
#   docker build -f stakecore/Dockerfile -t zebra-crosslink:dev .
#
# The context is cut down by stakecore/Dockerfile.dockerignore, which BuildKit picks
# up because it sits next to this file under the same name.

# Keep in sync with zebra-crosslink/rust-toolchain.toml: a mismatch is not an error,
# rustup just downloads the pinned toolchain on top of the image's.
ARG RUST_VERSION=1.94.0

ARG UID=10001
ARG GID=${UID}
ARG USER="zebra"
ARG HOME="/home/${USER}"

# ── build ────────────────────────────────────────────────────────────────────
FROM rust:${RUST_VERSION}-trixie AS build
SHELL ["/bin/bash", "-xo", "pipefail", "-c"]

# libclang for bindgen (rocksdb, zcash_script), protoc for the gRPC and BFT protos:
# the same two packages upstream's Dockerfile adds. Nothing in zebrad's Linux
# dependency tree asks for cmake (`cargo tree -p zebrad -i cmake` prints nothing).
RUN apt-get -qq update && \
    apt-get -qq install -y --no-install-recommends \
    libclang-dev \
    protobuf-compiler \
    && rm -rf /var/lib/apt/lists/*

# The workspace's release profile is `debug = "full"`, for upstream's own server
# debugging: a ~1 GB binary and a target directory that does not fit a hosted CI
# runner. Line tables keep file:line in the backtrace a `panic = "abort"` build
# prints on its way down, which is the part an operator reads.
ARG CARGO_PROFILE_RELEASE_DEBUG=line-tables-only
ENV CARGO_PROFILE_RELEASE_DEBUG=${CARGO_PROFILE_RELEASE_DEBUG}
# From v19 the release profile is fat LTO with one codegen unit. v14 to v18 shipped
# thin LTO with 16 units, which is what every image we have run was built with and
# what fits a hosted runner's time and memory; keep it, and say so here rather than
# inherit a several-times-longer link by accident.
ARG CARGO_PROFILE_RELEASE_LTO=thin
ENV CARGO_PROFILE_RELEASE_LTO=${CARGO_PROFILE_RELEASE_LTO}
ARG CARGO_PROFILE_RELEASE_CODEGEN_UNITS=16
ENV CARGO_PROFILE_RELEASE_CODEGEN_UNITS=${CARGO_PROFILE_RELEASE_CODEGEN_UNITS}
ENV CARGO_INCREMENTAL=0

# Baked into `zebrad --version` (option_env!("SHORT_SHA")). The context carries no
# .git, so vergen's own git lookup finds nothing and says so in the build log.
ARG SHORT_SHA

WORKDIR /src
COPY . .

# Default features, as upstream's release builds use: the GUI is compiled into every
# zebrad and --headless is what keeps it closed. Plus `prometheus`: v19 (8b11070b)
# dropped it from the defaults, and without it ZEBRA_METRICS__ENDPOINT_ADDR serves
# nothing, so the dashboard and every crosslink alert that reads zebrad's metrics
# go dark. The target directory is a cache mount, so only the binary lands in a layer.
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    --mount=type=cache,target=/usr/local/cargo/git \
    --mount=type=cache,target=/src/zebra-crosslink/target \
    cd zebra-crosslink && \
    cargo build --locked --release --package zebrad --bin zebrad --features prometheus && \
    cp target/release/zebrad /usr/local/bin/zebrad

# ── runtime ──────────────────────────────────────────────────────────────────
FROM debian:trixie-slim AS runtime

ARG UID
ENV UID=${UID}
ARG GID
ENV GID=${GID}
ARG USER
ENV USER=${USER}
ARG HOME
ENV HOME=${HOME}

# curl for poking the health and RPC ports from inside the container.
#
# The upgrade takes Debian's security fixes that debian:trixie-slim has not been
# rebuilt with yet (glibc 2.41-12+deb13u6, 2026-12-11). CI builds with a layer
# cache, and this RUN does not change when Debian publishes a fix, so a rebuild
# would reuse the old packages. DEBIAN_UPDATES is echoed in the RUN: set it to
# the day a scan flags a Debian package to rebuild this layer. Only the runtime
# stage changes, so the zebrad build stays a cache hit.
ARG DEBIAN_UPDATES=2026-12-11
RUN echo "Debian updates as of ${DEBIAN_UPDATES}" && \
    apt-get -q update && \
    DEBIAN_FRONTEND=noninteractive apt-get -q upgrade -y && \
    apt-get -q install -y --no-install-recommends \
    adduser \
    ca-certificates \
    curl \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/log/* /var/cache/ldconfig/aux-cache

RUN addgroup --quiet --gid ${GID} ${USER} && \
    adduser --quiet --gid ${GID} --uid ${UID} --home ${HOME} ${USER} --disabled-password --gecos ""

WORKDIR ${HOME}
RUN chown -R ${UID}:${GID} ${HOME}

COPY --from=build /usr/local/bin/zebrad /usr/local/bin/zebrad

# Upstream's entrypoint, as is: it starts as root, creates and chowns
# ZEBRA_STATE__CACHE_DIR (default ${HOME}/.cache/zebra) for the user above, then
# drops to it with setpriv. A mounted data directory therefore only has to exist.
COPY --chmod=0755 zebra-crosslink/docker/entrypoint.sh /usr/local/bin/entrypoint.sh

# A missing shared library fails the build here instead of the first deploy.
RUN zebrad --version

ENTRYPOINT [ "entrypoint.sh" ]
# --headless: without it `start` tries to open the visualizer window first.
CMD [ "zebrad", "--headless", "start" ]
