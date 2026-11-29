# android_kernel_google_wahoo — nekoOS kernel source

Kernel source corresponding to **nekoOS 1.0** for the Google Pixel 2 XL (taimen).

- Base: LineageOS 22.2 `android_kernel_google_wahoo` (Linux 4.4, wahoo)
- Modifications for nekoOS: KernelSU-Next (legacy, manual hooks) integrated, SELinux/exec adjustments required by that integration, nekoOS defconfig changes.

The Linux kernel is licensed under GPLv2; see `COPYING`. KernelSU-Next is included under its own GPL license terms (see `KernelSU/`).

This repository is published to provide the corresponding source for the kernel shipped in nekoOS builds, as required by the GPL.
