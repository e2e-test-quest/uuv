FROM node:26.14.0-trixie AS base

ENV PROJECT_WORKSPACE="/workspace"
ADD uuv-command-builder.sh /

RUN mkdir $PROJECT_WORKSPACE && \
    export DEBIAN_FRONTEND=noninteractive && \
    echo "\n. /uuv-command-builder.sh\n" >> ~/.bashrc

WORKDIR $PROJECT_WORKSPACE

FROM base AS chromium
RUN apt-get update && \
    apt-get -y install --no-install-recommends \
        chromium \
        xvfb \
        git && \
    npx playwright install-deps chromium && \
    chromium --version && \
    rm -rf /var/lib/apt/lists/*

FROM base AS chrome
RUN apt-get update && \
    apt-get -y install --no-install-recommends \
        libgtk-3-0t64 \
        libgbm-dev \
        libnotify-dev \
        libnss3 \
        libxss1 \
        libasound2t64 \
        libxtst6 \
        xauth \
        xvfb \
        wget \
        ca-certificates \
        fonts-liberation \
        libcurl3-gnutls \
        libu2f-udev \
        libvulkan1 \
        xdg-utils \
        git && \
    wget -q https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb && \
    rm -rf /var/lib/apt/lists/* && \
    dpkg -i google-chrome-stable_current_amd64.deb && \
    rm -f google-chrome-stable_current_amd64.deb && \
    google-chrome --version
