# Kin CPU Hard Cap — Full Module Build

This repository builds the **complete Kin Magisk / KernelSU module ZIP** with the CPU hard-cap patch and the R2-inspired CPUFreq permission-lock layer. It does not modify the upstream repository.

## What the workflow builds

1. Checks out the pinned upstream Kin-Daemon source.
2. Applies the CPU hard-cap patch and verifies its checksum.
3. Applies the R2-style permission-lock patch and verifies its checksum.
4. Runs the host regression suite (42 CTest cases).
5. Builds the Android `arm64-v8a` `Kinetic` daemon with Android NDK r26d.
6. Uses the upstream `build_pack.py pack` process to assemble the full module ZIP from the original `magisk/` module tree, rebuilt daemon and SoC configurations.
7. Validates the module ID, ARM64 ELF, ZIP integrity, installer/service files, SoC configuration files, executable permissions and bundled APK.

## R2-inspired protection design

- Kin continues to clamp every internal CPU frequency request to the user's configured hard ceiling.
- While a ceiling is configured, Kin changes each relevant `scaling_max_freq` node to mode `0444`, following R2's permission-lock idea.
- When Kin itself needs to change a bounded maximum, it opens a short controlled write window, writes the already-clamped value, immediately restores `0444`, and reads the value back.
- Kin reasserts the permission lock through its existing CPU enforcement path and restores the captured baseline permission when the daemon exits or the cap is disabled.
- The existing correction path remains as a fallback for out-of-band writes. No new high-frequency polling loop is added.
- The lock applies whenever a user ceiling is configured, including manual modes and Auto; it is not restricted to one performance preset.

**Important limitation:** `chmod 0444` is a discretionary-access-control barrier. It can block ordinary processes that lack permission to change the node, but a sufficiently privileged root/vendor process may bypass the mode bits or change them back. This is not equivalent to a kernel CPUFreq QoS request or a kernel-enforced immutable ceiling. The device test must confirm whether the MTK/OPlus writer on the target ROM is actually blocked. If it is not, the logs will report permission-lock failures or repeated external corrections; do not treat a successful build as proof of a hard kernel guarantee.

The design deliberately does not disable the whole MTK/OPlus Power HAL, thermal management, PPM or other platform services. Thermal safety and normal platform control remain under the ROM/kernel.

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
- Keep the existing Kin App installed. The upstream installer is designed to preserve an existing `com.ktwo.kin` installation and app data.
- Reboot after updating.
- After installation, inspect the Kin log for `CPU硬上限权限锁` messages and verify `scaling_max_freq` during idle, touch/scroll, app switching and Auto/FSM workloads.
- A successful cloud build and host test suite do not replace device-side verification.

## Scope

Only CPU maximum-frequency enforcement is intended to change. The upstream app, module installer, SoC configuration set, startup scripts and optional third-party Scene handoff are carried forward from the pinned upstream source.
