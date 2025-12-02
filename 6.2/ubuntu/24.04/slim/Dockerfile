FROM nvcr.io/nvidia/cuda:12.6.3-runtime-ubuntu24.04
LABEL org.opencontainers.image.source https://github.com/dataparallel-swift/swift

ARG DEBIAN_FRONTEND=noninteractive
ARG DEBCONF_NONINTERACTIVE_SEEN=true

RUN <<EOF
  set -xe
  apt-get -q update
  apt-get -q install -y \
    libcurl4 \
    libxml2 \
    tzdata \
    libcupti12
  rm -r /var/lib/apt/lists/*
EOF

ARG SWIFT_PLATFORM=ubuntu24.04
ARG SWIFT_ARCH=aarch64
ARG SWIFT_BRANCH=swift-6.2-release
ARG SWIFT_VERSION=swift-6.2-RELEASE

ENV SWIFT_PLATFORM=${SWIFT_PLATFORM} \
    SWIFT_ARCH=${SWIFT_ARCH} \
    SWIFT_BRANCH=${SWIFT_BRANCH} \
    SWIFT_VERSION=${SWIFT_VERSION}

ARG SWIFT_PACKAGE_PATH=swift+ptx-${SWIFT_PLATFORM}-${SWIFT_ARCH}.tar.gz
COPY ${SWIFT_PACKAGE_PATH} swift+ptx.tar.gz
RUN <<EOF
  set -xe
  tar -xzf swift+ptx.tar.gz --directory / --strip-components=0 \
    usr/lib/swift/linux \
    usr/libexec/swift/linux
  chmod -R o+r /usr/lib/swift /usr/libexec/swift
  rm -f swift+ptx.tar.gz
EOF

ENV BENCHMARK_DISABLE_JEMALLOC=true
