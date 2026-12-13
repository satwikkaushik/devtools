# SUPPLY CHAIN: pin image digests after verification.
FROM ghcr.io/astral-sh/uv:latest AS uv

FROM mcr.microsoft.com/devcontainers/python:3.13-trixie

# Build-time privileges only.
USER root

# Install uv and uvx from Astral's official container image.
COPY --from=uv /uv /uvx /usr/local/bin/

# Install development tools in an isolated, root-owned environment.
# Do not pollute the system Python or project virtual environment.
RUN uv venv --no-python-downloads /opt/python-tools \
    && uv pip install \
        --python /opt/python-tools/bin/python \
        --no-cache \
        ruff \
        ty \
    && ln -s /opt/python-tools/bin/ruff /usr/local/bin/ruff \
    && ln -s /opt/python-tools/bin/ty /usr/local/bin/ty \
    && chmod -R go-w /opt/python-tools

# Prepare writable cache directories for the unprivileged user.
# Explicitly set ownership on the parent and uv cache directories
# so VS Code and other development tools can create their own caches.
RUN install -d -o vscode -g vscode -m 0755 \
    /home/vscode/.cache \
    /home/vscode/.cache/uv

# Verify the installed toolchain at build time.
RUN python --version \
    && uv --version \
    && ruff --version \
    && ty --version

# Never run the development environment as root.
USER vscode