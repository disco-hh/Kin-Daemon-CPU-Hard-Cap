# Kin CPU Hard Cap — Full Module Build

This repository builds the **complete Kin Magisk / KernelSU module ZIP** with the CPU hard-cap source patch applied. It does not modify the upstream repository.

## What the workflow builds

1. Checks out the pinned upstream Kin-Daemon source.
2. Applies the CPU hard-cap patch and verifies the patch checksum.
3. Runs the upstream host regression tests.
4. Builds the Android `arm64-v8a` `Kinetic` daemon with Android NDK r26d.
5. Uses the upstream `build_pack.py pack` packaging process to assemble the full module ZIP from the original `magisk/` module tree, the rebuilt daemon and the SoC configurations.
6. Validates the module ID, ARM64 ELF, ZIP integrity, required installer/service files, SoC configuration files, executable permissions and bundled APK.

The full module package includes the upstream Kin App APK. The upstream installer checks for the existing `com.ktwo.kin` package and **keeps an already-installed Kin App and its data**; it only attempts the bundled APK installation when the app is not already installed.

## Upstream source

- Repository: https://github.com/kktwo2923-creator/Kin-Daemon
- Pinned commit: `22a487a33ee94d77906237f49b14d522aa192311`

The original upstream repository and its main branch are not changed.

## Download

A push to `main` or a manual `workflow_dispatch` starts the build.

Open **Actions → CPU Hard Cap - Full Kin Module (Android ARM64)**, select the latest successful run, then download:

`Kin-CPU-Hard-Cap-Full-Module-arm64-v8a`

The artifact contains:

- `Kin-v3.2-YYYYMMDD.zip` — complete Magisk / KernelSU module ZIP (primary installation file)
- `Kinetic` — standalone Android ARM64 daemon (diagnostics/manual replacement only)
- `SHA256SUMS.txt` — checksums
- `BUILD-INFO.txt` — source and toolchain provenance

## Installation notes

- In Magisk / KernelSU, update the existing module with the **complete ZIP**, not the standalone `Kinetic` file.
- Back up the current module and user configuration before installation.
- The module ID remains `Kin`; the package is designed as an in-place module update.
- Keep the existing Kin App installed. The installer is designed to preserve an existing `com.ktwo.kin` installation and app data.
- Reboot if the manager or device does not complete the module's hot-update path.
- This cloud build and host regression suite do not replace device-side verification. After installation, verify CPU `scaling_max_freq` under idle, touch/scroll, app switching and Auto/FSM workloads.

## Scope

Only CPU maximum-frequency enforcement is intended to change. The upstream app, module installer, SoC configuration set, startup scripts and optional third-party Scene handoff are carried forward from the pinned upstream source.
