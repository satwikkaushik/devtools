# Python Hardened Dev Container

A security-conscious Python development container built on Microsoft's Python 3.13 Debian Trixie image, optimized for rootless Podman and VS Code.

## Toolchain

| Tool | Purpose |
| --- | --- |
| Python 3.13 | Runtime |
| uv | Dependency and virtual environment management |
| Ruff | Linting, formatting, and import sorting |
| ty | Type checking and language intelligence |
| debugpy | Python debugging |

All development tools are installed during the image build. Required VS Code extensions are installed automatically.

## Prerequisites

**Prerequisites:** Podman (rootless recommended) or Docker, and VS Code with the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).

- **Podman:** set `"dev.containers.dockerPath": "podman"` in your VS Code user settings.
- **Docker:** delete the `--userns=keep-id` line from `runArgs`.

Then copy `.devcontainer/` and `DOCKERFILE` into your project root and run **Dev Containers: Reopen in Container**.

If necessary, select `.venv/bin/python` using **Python: Select Interpreter**.

## Security hardening

- Non-root container and remote user.
- Rootless Podman user namespace isolation.
- All Linux capabilities dropped.
- Privilege escalation blocked.
- Default seccomp filtering retained.
- PID limit of 4096.
- Root-owned development toolchain.
- Project-specific persistent uv cache.
- Automatic Python downloads disabled.
- Automatic port forwarding disabled.
- No container-engine socket mounted.

Each security control and its associated trade-offs are documented in the configuration files.

## Configuration

| File | Responsibility |
| --- | --- |
| `.devcontainer/Dockerfile` | Base image and toolchain provisioning |
| `.devcontainer/devcontainer.json` | Runtime hardening and VS Code integration |

## Limitations

- Runtime `sudo` is intentionally disabled. Install system dependencies through the Dockerfile.
- Host Git credentials and SSH agent forwarding are retained.
- Some VS Code state may not persist across rebuilds due to dropped capabilities.

Runtime hardening reduces the attack surface but does not make the container a complete security boundary for untrusted code.

## Contributing

PRs welcome, especially hardening that keeps developer experience intact. Explain the threat mitigated and the cost to developers.

## License

See the repository's [LICENSE](../LICENSE).
