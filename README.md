# swift-docker

<img src="https://swift.org/assets/images/swift.svg" alt="Swift logo" height="70" >
<img src="https://www.nvidia.com/content/dam/en-zz/Solutions/about-nvidia/logo-and-brand/01-nvidia-logo-horiz-500x200-2c50-d.png" alt="NVIDIA logo" height="70">

## Introduction

This repository contains Docker images for compiling and running
[Swift](https://swift.org) applications, built on top of the NVIDIA container
runtime.

## Usage

Pull (optionally) and run the container:

```sh
podman pull registry.gitlab.com/passivelogic/swift
podman run --rm -it registry.gitlab.com/passivelogic/swift /bin/bash
```

If you want to run the Swift REPL you will need to run the container with additional privileges:

```bash
# If running Docker on Linux:
docker run --security-opt seccomp=unconfined --rm -it registry.gitlab.com/passivelogic/swift

# If running Docker on macOS:
docker run --privileged --rm -it registry.gitlab.com/passivelogic/swift
```

We also provide a "slim" image. Slim images are images designed just for running
an already built Swift program. Consequently, they do not contain the Swift
compiler.

The normal and slim images can be combined via a multi-stage Dockerfile to
produce a lighter-weight image ready for deployment. For example:

```dockerfile
FROM registry.gitlab.com/passivelogic/swift:latest as builder
WORKDIR /root
COPY . .
RUN swift build -c release

FROM registry.gitlab.com/passivelogic/swift:slim
WORKDIR /root
COPY --from=builder /root .
CMD [".build/release/nvidia-device-query"]
```

The [user guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/user-guide.html)
for the NVIDIA container toolkit provides additional information on the
configuration and command line options available when running GPU containers
with Docker.

