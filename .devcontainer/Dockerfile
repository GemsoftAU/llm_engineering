FROM mcr.microsoft.com/devcontainers/base:debian-12

# Install system-level tools needed by pydub and compilation steps
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    curl \
    git \
    ffmpeg \
    && rm -rf /var/lib/apt/lists/*

# Install uv directly from the official standalone distribution
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

# Default to the non-root 'vscode' user provided by the base image
USER vscode
ENV PATH="/home/vscode/.local/bin:${PATH}"
