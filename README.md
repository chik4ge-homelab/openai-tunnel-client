# openai/tunnel-client image builder

This repository builds Docker images from `openai/tunnel-client` release tags and publishes them to GHCR.

## Flow

1. OpenAI publishes a release tag in `openai/tunnel-client`.
2. GitHub Actions runs hourly.
3. The workflow resolves the latest upstream GitHub Release tag.
4. If `ghcr.io/<owner>/tunnel-client:<tag>` already exists, it skips.
5. Otherwise it checks out that upstream tag, builds the upstream `Dockerfile`, and pushes:
   - `ghcr.io/<owner>/tunnel-client:<tag>`
   - `ghcr.io/<owner>/tunnel-client:latest`

For this repository the image name is:

```text
ghcr.io/chik4ge-homelab/tunnel-client
```

## Manual build

Run **Build tunnel-client image** from GitHub Actions.

Leave `tag` empty to build the latest upstream release, or pass a specific upstream tag such as:

```text
v0.0.9--context-conduit-topaz
```

## Required repository setting

GitHub Actions needs package write permission:

```text
Settings -> Actions -> General -> Workflow permissions -> Read and write permissions
```

The workflow also declares:

```yaml
permissions:
  contents: read
  packages: write
```
