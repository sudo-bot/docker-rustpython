# Build arguments must be declared before the first FROM to be global: a global
# argument is visible to every stage, whereas one declared inside a stage is
# scoped to that stage only. Declaring these after the FROM below left the
# labels and the SBOM version empty, because their defaults never escaped the
# builder stage.
ARG RUST_PYTHON_VERSION="2026-11-30-main-110"
ARG BUILD_DATE
ARG VCS_REF

FROM alpine:edge AS builder

# TODO: go back to a released Alpine for the builder as soon as one ships rust
# >= 1.100.0. The RustPython snapshot below declares that MSRV (malachite-*,
# rustpython-vm and rustpython-stdlib all require rustc 1.100.0), and Alpine
# 3.24 only has rust 1.96.1, so `cargo build` aborts with "rustc 1.96.1 is not
# supported by the following packages". Only alpine:edge and the not-yet-released
# 3.25 carry rust 1.100.0. Switch this line back to the same tag as the runtime
# stage below (or to alpine:3.25) once that tag exists on Docker Hub, and drop
# this TODO.

WORKDIR /workdir

# Re-declared so the global argument above is usable in this stage.
ARG RUST_PYTHON_VERSION

ENV CARGO_HOME="/workdir"
ENV CARGO_INSTALL_ROOT="/workdir"
# armv6 and armv7 fix
# See: https://github.com/rust-lang/cargo/issues/6513#issuecomment-1440029221
ENV CARGO_NET_GIT_FETCH_WITH_CLI=true

# TODO: remove this workaround once armv6 can fetch the ruff fork on its own.
# The snapshot depends on git forks of ruff/pymath, and cloning ruff dies under
# QEMU on armv6 before a single file is compiled:
#   fatal: cannot pread pack file: Bad address
#   fatal: fetch-pack: invalid index-pack output
#   error: failed to get `rustpython-ruff_python_parser` ... exit code: 101
# Serialising the pack work keeps it inside the emulated 32-bit process, which
# is the same class of emulation fix as the CARGO_NET_GIT_FETCH_WITH_CLI line
# above. Injected through GIT_CONFIG_* so no config file is written; drop all
# three lines once the fetch succeeds without them (or once the dependency is
# vendored / pre-fetched on a native builder).
ENV GIT_CONFIG_COUNT=1
ENV GIT_CONFIG_KEY_0=pack.threads
ENV GIT_CONFIG_VALUE_0=1

ADD https://github.com/RustPython/RustPython/archive/refs/tags/$RUST_PYTHON_VERSION.tar.gz /tmp/v$RUST_PYTHON_VERSION.tar.gz

RUN tar --strip-components=1 -C /workdir -xzf /tmp/v$RUST_PYTHON_VERSION.tar.gz

RUN apk add --no-cache rust cargo musl-dev git

RUN cargo fetch

RUN cargo build --features freeze-stdlib --release --locked --offline --bin rustpython

FROM alpine:3.24

# Re-declared so the global build arguments can be used by the metadata labels
# and the SBOM below.
ARG RUST_PYTHON_VERSION
ARG BUILD_DATE
ARG VCS_REF

# libatomic is required on armv6 only: that architecture has no lower-level
# 64-bit atomic instructions, so the builder links rustpython against
# libatomic.so.1 and the binary then dies at startup with "Error loading shared
# library libatomic.so.1: No such file or directory (needed by
# /usr/local/bin/rustpython)" and "Error relocating ... __atomic_load_8: symbol
# not found", exiting 127. The previous image did not reference libatomic at
# all, so this came in with the current builder toolchain. armv7, 386, arm64,
# ppc64le, riscv64 and amd64 resolve those atomics themselves and build without
# it, but the package is 20 KB and installing it unconditionally keeps the
# Dockerfile free of architecture conditionals.
RUN apk --no-cache add musl libgcc libatomic

COPY --from=builder /workdir/target/release/rustpython /usr/local/bin/rustpython
# The heredoc marker is deliberately unquoted so that it interpolates: a quoted
# marker ("EOT") would leave ${RUST_PYTHON_VERSION} in the SBOM verbatim.
COPY <<-EOT /usr/local/share/sbom/rustpython.spdx.json
{
    "spdxVersion": "SPDX-2.3",
    "dataLicense": "CC0-1.0",
    "SPDXID": "SPDXRef-DOCUMENT",
    "name": "docker-rustpython",
    "packages": [
        {
            "name": "rustpython",
            "SPDXID": "SPDXRef-Package-binary-rustpython-${RUST_PYTHON_VERSION}",
            "versionInfo": "${RUST_PYTHON_VERSION}",
            "downloadLocation": "https://github.com/RustPython/RustPython",
            "sourceInfo": "Built from source at: https://github.com/RustPython/RustPython",
            "licenseConcluded": "MIT",
            "licenseDeclared": "MIT",
            "copyrightText": "NOASSERTION",
            "description": "rustpython"
        }
    ],
    "files": [
        {
            "SPDXID": "SPDXRef-rustpython-${RUST_PYTHON_VERSION}",
            "licenseConcluded": "MIT",
            "fileName": "/usr/local/bin/rustpython",
            "fileType": "BINARY"
        }
    ],
    "relationships": [
        {
            "spdxElementId": "SPDXRef-Package-binary-rustpython-${RUST_PYTHON_VERSION}",
            "relationshipType": "CONTAINS",
            "relatedSpdxElement": "SPDXRef-rustpython-${RUST_PYTHON_VERSION}"
        }
    ]
}
EOT

RUN rustpython --version && \
    echo -e "import json\nprint(json.dumps([{'server': [{'tls': False}]}]))" | rustpython -q

# Metadata
LABEL org.label-schema.vendor="Sudo-Bot" \
    org.label-schema.url="https://github.com/sudo-bot/docker-rustpython#readme" \
    org.label-schema.name="docker-rustpython" \
    org.label-schema.description="RustPython into Docker" \
    org.label-schema.version=${RUST_PYTHON_VERSION} \
    org.label-schema.vcs-url="https://github.com/sudo-bot/docker-rustpython.git" \
    org.label-schema.vcs-ref=${VCS_REF} \
    org.label-schema.build-date=${BUILD_DATE} \
    org.label-schema.docker.schema-version="1.0" \
    \
    com.docker.extension.publisher-url="https://github.com/sudo-bot" \
    \
    org.opencontainers.image.title="RustPython into Docker" \
    org.opencontainers.image.description="RustPython into Docker" \
    org.opencontainers.image.authors="williamdes@wdes.fr" \
    org.opencontainers.image.url="https://github.com/sudo-bot/docker-rustpython#readme" \
    org.opencontainers.image.documentation="https://github.com/sudo-bot/docker-rustpython#readme" \
    org.opencontainers.image.source="https://github.com/sudo-bot/docker-rustpython" \
    org.opencontainers.image.vendor="Sudo-Bot" \
    org.opencontainers.image.licenses="MPL-2.0" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.version=${RUST_PYTHON_VERSION} \
    org.opencontainers.image.revision=${VCS_REF} \
    org.opencontainers.image.ref.name="${RUST_PYTHON_VERSION}"

ENTRYPOINT [ "/usr/local/bin/rustpython" ]
