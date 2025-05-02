FROM nvcr.io/nvidia/l4t-cuda:12.2.12-devel

RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true \
 && apt-get -q update \
 && apt-get -q install -y \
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
    zlib1g-dev \
    && rm -r /var/lib/apt/lists/*

ARG SWIFT_PLATFORM=ubuntu22.04
ARG SWIFT_BRANCH=swift-6.0.3-release
ARG SWIFT_VERSION=swift-6.0.3-RELEASE

ENV SWIFT_PLATFORM=${SWIFT_PLATFORM} \
    SWIFT_BRANCH=${SWIFT_BRANCH} \
    SWIFT_VERSION=${SWIFT_VERSION}

# TODO: Download package from the web at the correct version/architecture/etc.
# ARG SWIFT_PACKAGE_URL=https://pl.box.com/shared/static/6lkbla0nevx8m4anve9szkb1rpqqf9ud.gz
# RUN <<EOF
# set -e
# export DEBIAN_FRONTEND=noninteractive
# apt-get -q update \
#   && apt-get -q install -y curl \
#   && rm -rf /var/lib/apt/lists/*
#
# # Download the swift+ptx toolchain and verify signature (TODO)
# curl -fsSL ${SWIFT_PACKAGE_URL} -o swift+ptx.tar.gz
#
# # Unpack the toolchain, set libs permissions, and cleanup
# tar -xzf swift+ptx.tar.gz --directory / --strip-components=0
# chmod -R o+r /usr/lib/swift /usr/libexec/swift
# rm -f swift+ptx.tar.gz
# apt-get purge --auto-remove -y curl
# EOF

ARG SWIFT2PTX_PACKAGE_PATH=swift-to-ptx-v0.2-swift-6.0.3-ubuntu22.04-aarch64.tar.gz
COPY ${SWIFT2PTX_PACKAGE_PATH} swift+ptx.tar.gz
RUN <<EOF
tar -xzf swift+ptx.tar.gz --directory / --strip-components=0
chmod -R o+r /usr/lib/swift
rm -f swift+ptx.tar.gz
EOF

RUN swift --version

