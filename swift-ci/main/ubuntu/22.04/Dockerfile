FROM ubuntu:22.04

ENV DEBIAN_FRONTEND="noninteractive"

RUN apt-get -y update && apt-get -y install \
  build-essential       \
  curl                  \
  file                  \
  git                   \
  icu-devtools          \
  libc++-15-dev         \
  libc++abi-15-dev      \
  libcurl4-openssl-dev  \
  libedit-dev           \
  libicu-dev            \
  libncurses5-dev       \
  libpython3-dev        \
  libsqlite3-dev        \
  libxml2-dev           \
  ninja-build           \
  pkg-config            \
  python2               \
  python-six            \
  python2-dev           \
  python3-six           \
  python3-pip           \
  python3-distutils     \
  python3-pkg-resources \
  python3-psutil        \
  rsync                 \
  swig                  \
  systemtap-sdt-dev     \
  tzdata                \
  uuid-dev              \
  zip

# The version of cmake in jammy is too old, but also make sure it is not too new
ARG CMAKE_VERSION=3.31.7
RUN <<EOF
  set -xe
  ARCH_NAME="$(dpkg --print-architecture)"
  case "${ARCH_NAME##*-}" in
      'amd64')
          OS_ARCH_SUFFIX='x86_64';
          ;;
      'arm64')
          OS_ARCH_SUFFIX='aarch64';
          ;;
      *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;
  esac
  curl -fsSL "https://github.com/Kitware/CMake/releases/download/v${CMAKE_VERSION}/cmake-${CMAKE_VERSION}-linux-${OS_ARCH_SUFFIX}.tar.gz" -o cmake.tar.gz
  tar -xzf cmake.tar.gz --strip-components=1 -C /usr
  rm cmake.tar.gz
EOF

# A modern linker
ARG MOLD_VERSION=2.39.1
RUN <<EOF
  set -xe
  ARCH_NAME="$(dpkg --print-architecture)"
  case "${ARCH_NAME##*-}" in
      'amd64')
          OS_ARCH_SUFFIX='x86_64';
          ;;
      'arm64')
          OS_ARCH_SUFFIX='aarch64';
          ;;
      *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;
  esac
  curl -fsSL "https://github.com/rui314/mold/releases/download/v${MOLD_VERSION}/mold-${MOLD_VERSION}-${OS_ARCH_SUFFIX}-linux.tar.gz" -o mold.tar.gz
  tar -xzf mold.tar.gz --strip-components=1 -C /usr/local
  update-alternatives --install "/usr/bin/ld"       "ld"       "/usr/local/bin/ld.mold" 30
  update-alternatives --install "/usr/local/bin/ld" "ld.local" "/usr/local/bin/ld.mold" 30
EOF

COPY swift-ci/dependencies/requirements.txt /dependencies/
RUN pip3 install -r /dependencies/requirements.txt

ARG SWIFT_PLATFORM=ubuntu22.04
ARG SWIFT_VERSION=6.0.3
ARG SWIFT_BRANCH=swift-${SWIFT_VERSION}-release
ARG SWIFT_TAG=swift-${SWIFT_VERSION}-RELEASE
ARG SWIFT_WEBROOT=https://download.swift.org
ARG SWIFT_PREFIX=/opt/swift/${SWIFT_VERSION}

ENV SWIFT_PLATFORM=$SWIFT_PLATFORM \
    SWIFT_VERSION=$SWIFT_VERSION \
    SWIFT_BRANCH=$SWIFT_BRANCH \
    SWIFT_TAG=$SWIFT_TAG \
    SWIFT_WEBROOT=$SWIFT_WEBROOT \
    SWIFT_PREFIX=$SWIFT_PREFIX

RUN <<EOF
  set -xe
  ARCH_NAME="$(dpkg --print-architecture)"
  case "${ARCH_NAME##*-}" in
      'amd64')
          OS_ARCH_SUFFIX='';
          ;;
      'arm64')
          OS_ARCH_SUFFIX='-aarch64';
          ;;
      *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;
  esac

  SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"
  SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_TAG/$SWIFT_TAG-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"
  SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"

  # - Download the GPG keys, Swift toolchain, toolchain signature, and verify.
  export GNUPGHOME="$(mktemp -d)"
  curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz
  curl -fsSL "$SWIFT_SIG_URL" -o swift.tar.gz.sig
  curl -fsSL --compressed https://swift.org/keys/all-keys.asc | gpg --import -
  gpg --batch --verify swift.tar.gz.sig swift.tar.gz

  # - Unpack the toolchain, set libs permissions, and clean up.
  mkdir -p $SWIFT_PREFIX
  tar -xzf swift.tar.gz --directory $SWIFT_PREFIX --strip-components=1
  chmod -R o+r $SWIFT_PREFIX/usr/lib/swift
  rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz
EOF

RUN apt-get purge --auto-remove -y curl \
 && rm -rf /var/lib/apt/lists/*

COPY swift-ci/dependencies/build-presets.ini /root/.swift-build-presets

ENV PATH="${SWIFT_PREFIX}/usr/bin:${PATH}"

