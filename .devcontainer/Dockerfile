FROM ubuntu:22.04

ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=${USER_UID}

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    wget \
    unzip \
    expect \
    libncurses5 \
    libncursesw5 \
    libstdc++6 \
    libc6 \
    zip \
    sudo \
    dos2unix \
    screen \
    vim \
    lrzsz \
    build-essential \
    cmake \
    ninja-build \
    pkg-config \
    zlib1g-dev \
    libncurses-dev \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*

# Create non-root user
RUN groupadd --gid ${USER_GID} ${USERNAME} \
    && useradd --uid ${USER_UID} --gid ${USER_GID} -m ${USERNAME} \
    && echo "${USERNAME} ALL=(root) NOPASSWD:ALL" > /etc/sudoers.d/${USERNAME} \
    && chmod 0440 /etc/sudoers.d/${USERNAME}

WORKDIR /workspaces/wwiv

USER ${USERNAME}
