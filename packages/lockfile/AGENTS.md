# bunlock-lockfile Agent Guide

## Overview

Private package with the `bun.lock` parsing, rendering, and dependency lookup that the published tools share.

## Architecture

- Before changing `src/`, read how it [reads lockfiles, dependencies, and overrides](../../contributing/architecture/lockfile.md).
- Check the effect of a change on both published packages, which bundle this one.
