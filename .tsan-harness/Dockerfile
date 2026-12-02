# slime-tsan:clang23 - Clang 23 (apt.llvm.org, signed) + common C/C++ build tools, for tsan-run. (santa, bug-hunt)
FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl gnupg git build-essential cmake ninja-build \
      autoconf automake libtool pkg-config meson python3 python3-pip binutils util-linux file googletest && \
    curl -fsSL https://apt.llvm.org/llvm-snapshot.gpg.key | gpg --dearmor -o /usr/share/keyrings/llvm.gpg && \
    echo "deb [signed-by=/usr/share/keyrings/llvm.gpg] http://apt.llvm.org/noble/ llvm-toolchain-noble-23 main" > /etc/apt/sources.list.d/llvm.list && \
    apt-get update && apt-get install -y --no-install-recommends clang-23 libclang-rt-23-dev llvm-23 && \
    ln -s /usr/bin/clang-23 /usr/local/bin/clang && ln -s /usr/bin/clang++-23 /usr/local/bin/clang++ && \
    ln -s /usr/bin/llvm-symbolizer-23 /usr/local/bin/llvm-symbolizer && rm -rf /var/lib/apt/lists/*
