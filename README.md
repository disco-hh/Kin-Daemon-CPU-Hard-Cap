# Kin-Daemon CPU Hard Cap

This repository contains a small patch overlay and a GitHub Actions workflow for building an Android ARM64 Kin-Daemon binary with a user-defined CPU maximum frequency enforced as a hard ceiling.

## What it does

- Applies `cpu-hard-cap.patch` to the pinned upstream Kin-Daemon source.
- Builds the patched source for Android `arm64-v8a` with Android NDK r26d.
- Runs the upstream host regression suite (41 CTest cases).
- Publishes the standalone `Kinetic` binary as a GitHub Actions artifact.

## Upstream source

- Repository: https://github.com/kktwo2923-creator/Kin-Daemon
- Pinned commit: `22a487a33ee94d77906237f49b14d522aa192311`

The four source files modified by the patch were checked against the pinned upstream Git tree before this overlay was prepared.

## Build

A push to `main` or a manual `workflow_dispatch` starts the workflow.

Open **Actions → CPU Hard Cap - Android ARM64 → Artifacts** and download `Kin-CPU-Hard-Cap-arm64-v8a`.

The artifact is a raw Android ARM64 `Kinetic` daemon, not a Magisk module ZIP. Device-side validation is still required before deployment.

## Scope

Only CPU frequency ceiling enforcement is changed. The upstream repository is not modified.
