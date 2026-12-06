# Fork release policy

This repository is a fork of [clusterzx/paperless-ai](https://github.com/clusterzx/paperless-ai).

**Releases and tags on this fork are version bookkeeping only.** Cutting a release
here means:

1. bumping `PAPERLESS_AI_VERSION` in `config/config.js`,
2. pushing a lightweight tag, and
3. publishing a GitHub Release.

**No container image is built or published from this fork.**

## Why

- The homelab that owns this fork consumes the upstream image
  (`clusterzx/paperless-ai`) in its deployment; it does not use a fork-specific
  image.
- The image-building workflows in the tree (`docker-build-push.yml`,
  `manualPush.yml`) are not registered or enabled on the fork. GitHub Actions on
  this fork runs only Dependabot's dynamic workflows, and no registry
  credentials (`DOCKER_USERNAME`, `DOCKER_PASSWORD`, `GHCR_PAT`) are configured,
  nor are they needed.
- Enabling them would mean handing registry secrets to a fork that nobody
  consumes, so the fork deliberately stays version-only.

## For integrators and dependency-maintenance runs

A release tag with no corresponding build run is **expected**, not an anomaly.
Do not enable workflows, create repository secrets, or treat the missing image
build as a failure to repair. If an image is ever needed, that is an owner
decision that changes this policy first.

Policy set 2026-12-06.
