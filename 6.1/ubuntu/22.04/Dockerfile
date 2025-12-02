FROM nvcr.io/nvidia/12.6.11-devel:12.6.11-devel-aarch64-ubuntu22.04
LABEL org.opencontainers.image.source https://github.com/dataparallel-swift/swift

# Install utilities needed for execution
ARG DEBIAN_FRONTEND=noninteractive
ARG DEBCONF_NONINTERACTIVE_SEEN=true

RUN <<EOF
  set -xe
  apt-get -q update
  apt-get -q install -y \
    binutils \
    git \
    gnupg2 \
    libc6-dev \
    libcurl4-openssl-dev \
    libedit2 \
    libgcc-11-dev \
    libpython3-dev \
    libsqlite3-0 \
    libstdc++-11-dev \
    libxml2-dev \
    libz3-dev \
    pkg-config \
    python3-lldb-13 \
    tzdata \
    unzip \
    zlib1g-dev
  rm -r /var/lib/apt/lists/*
EOF

ARG SWIFT_PLATFORM=ubuntu22.04
ARG SWIFT_ARCH=aarch64
ARG SWIFT_BRANCH=swift-6.1.2-release
ARG SWIFT_VERSION=swift-6.1.2-RELEASE

ENV SWIFT_PLATFORM=${SWIFT_PLATFORM} \
    SWIFT_ARCH=${SWIFT_ARCH} \
    SWIFT_BRANCH=${SWIFT_BRANCH} \
    SWIFT_VERSION=${SWIFT_VERSION}

ARG SWIFT_PACKAGE_PATH=swift+ptx-${SWIFT_PLATFORM}-${SWIFT_ARCH}.tar.gz
COPY ${SWIFT_PACKAGE_PATH} swift+ptx.tar.gz
RUN <<EOF
  set -xe
  tar -xzf swift+ptx.tar.gz --directory / --strip-components=0
  chmod -R o+r /usr/lib/swift
  rm -f swift+ptx.tar.gz
EOF

ENV BENCHMARK_DISABLE_JEMALLOC=true

# Print the installed Swift version
RUN swift --version
