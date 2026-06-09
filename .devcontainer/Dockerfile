FROM mcr.microsoft.com/devcontainers/base:bookworm

RUN apt-get update \
    && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y firefox-esr \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
    
