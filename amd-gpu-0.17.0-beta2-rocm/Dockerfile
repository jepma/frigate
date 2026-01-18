FROM ghcr.io/blakeblackshear/frigate:0.17.0-beta2-rocm

ENV DEBIAN_FRONTEND=noninteractive

# ROCm environment
ENV ROCM_PATH=/opt/rocm
ENV LD_LIBRARY_PATH=/opt/rocm/lib:/opt/rocm/lib64
ENV PATH=/opt/rocm/bin:${PATH}

# Runtime dependencies useful for debugging and GPU visibility
RUN apt-get update && apt-get install -y --no-install-recommends \
    wget \
    libnuma1 \
    clinfo \
    pciutils \
    kmod \
    && rm -rf /var/lib/apt/lists/*
