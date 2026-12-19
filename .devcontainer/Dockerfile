FROM mcr.microsoft.com/devcontainers/base:noble

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        build-essential \
        clang-format \
        clang-tidy \
        clangd \
        cmake \
        gdb \
        git \
        iproute2 \
        netcat-openbsd \
        ninja-build \
        procps \
        python3 \
        strace \
    && rm -rf /var/lib/apt/lists/*
