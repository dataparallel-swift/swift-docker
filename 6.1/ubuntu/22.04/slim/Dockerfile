FROM nvcr.io/nvidia/l4t-cuda:12.6.11-runtime

RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true \
 && apt-get -q update \
 && apt-get -q install -y \
    libcurl4 \
    libxml2 \
    tzdata \
    && rm -r /var/lib/apt/lists/*

ARG SWIFT_PLATFORM=ubuntu22.04
ARG SWIFT_ARCH=aarch64
ARG SWIFT_BRANCH=swift-6.1.2-release
ARG SWIFT_VERSION=swift-6.1.2-RELEASE

ENV SWIFT_PLATFORM=${SWIFT_PLATFORM} \
    SWIFT_ARCH=${SWIFT_ARCH} \
    SWIFT_BRANCH=${SWIFT_BRANCH} \
    SWIFT_VERSION=${SWIFT_VERSION}

# TODO: Download package from the web at the correct version/architecture/etc.
# see non-slim package

ARG SWIFT2PTX_PACKAGE_PATH=swift+ptx-${SWIFT_PLATFORM}-${SWIFT_ARCH}.tar.gz
COPY ${SWIFT2PTX_PACKAGE_PATH} swift+ptx.tar.gz
RUN <<EOF
tar -xzf swift+ptx.tar.gz --directory / --strip-components=0 \
  usr/lib/swift/linux \
  usr/libexec/swift/linux

chmod -R o+r /usr/lib/swift /usr/libexec/swift
rm -f swift+ptx.tar.gz
EOF

ENV BENCHMARK_DISABLE_JEMALLOC=true

