# bun-nested-workspace Agent Guide

## Overview

CLI and API that embed a checkout of another Bun workspace repository into a subdirectory of a host Bun workspace and keep the host root `package.json` and `bun.lock` in sync with it.

## Scope

- Treat the CLI flags, the `bun-nested-workspace` config field, and the `synced` lists it maintains as public contracts.
- Keep consumer-specific conventions out of the package.

## Architecture

- Before changing `src/`, read how the tool [merges, installs, and compares the root files](../../contributing/architecture/nested-workspace.md).
