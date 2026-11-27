# Kernel 6.6 port status

This branch contains an initial 6.6 compatibility port. It is not a release for a Xiaomi Moon device and has not been loaded on hardware.

## Changes in this branch

- The Energy Model API changed between the Moon 5.10 source and the Samsung 6.6 reference tree. Linux 5.10 exposes `em_perf_domain.table`; 6.6 keeps its performance-state array behind an RCU-managed `em_table` and provides `em_perf_state_from_pd()` for read-side access. The module now uses the RCU helper to read the top state on 6.6.
- The module does not modify the 6.6 Energy Model table. The kernel's new table is RCU-managed, and there is no public API for changing one state's frequency in place. The module reports this limitation instead of writing through the RCU pointer. The old 5.10 Energy Model path remains compiled for pre-6.6 kernels.
- Removed an unused local from the GPU kretprobe return handler that failed a warning-as-error build.

## Source comparison

The Samsung MT6768 6.6.50 reference tree contains MediaTek `cpufreq_v2` and a `v2_legacy` MT6768 GPU implementation. The `mt_cpu_dvfs` fields match the order in Moon's 5.10 driver. The GPU legacy driver contains the getter/commit symbols referenced by the module, and its MT6768 header has the same `MFGPLL_CON1` offset (`0x24C`). The OPP structure uses `margin` where the Moon source calls the same-position field `vaging`; the fields after it retain the same order, so the currently mirrored fields remain at matching offsets in these two sources.

These similarities make Samsung's tree useful as a 6.6 API reference, but do not prove that Samsung's device configuration, loaded vendor modules, GPU tables, clock setup, or runtime symbol addresses match Moon. In particular, the target Moon 6.6 kernel source/build tree is still needed to confirm that the relevant MTK drivers and symbols exist there.

## Compile check

A local compile-only check of `overclock_mt6768.o` succeeded against the Samsung tree's common kernel 6.6.50 headers; that earlier check did not produce a usable `.ko`. A later GitHub Actions build completed successfully on run `45983149718` (commit `8e013e9`): it built the GKI `Image` and in-tree modules, passed modpost, verified the external module, and uploaded the `overclock_mt6768.ko` artifact. The artifact vermagic is `6.6.143-4k-ge6c23f621ca6 SMP preempt mod_unload modversions aarch64`.

The GitHub Actions workflow selects `common-android15-6.6-2026-10` when run from branch `6.6`. It builds both the common GKI `Image` and in-tree modules; `modules_prepare` and `Image` alone did not create the `Module.symvers` required by external-module modpost. The successful artifact can be downloaded from the Actions run, but it is still a generic-GKI build, not a Moon vendor-kernel build.

## Still required before Moon support

1. Obtain the exact kernel 6.6 source and configured build output for the Moon ROM/kernel being targeted.
2. Verify the runtime driver implementations and symbol presence for `gpufreq_get_working_table`, `gpufreq_get_opp_num`, `gpufreq_get_signed_table`, `gpufreq_commit`, `id_to_cpu_dvfs`, `cpuhvfs_get_cur_dvfs_freq_idx`, `recordRef`, and the MediaTek FHCTL function pointer.
3. Build against that exact tree and its `Module.symvers`, compiler, CFI/KCFI, and module-signing configuration. Check the `.ko` metadata and all unresolved/CRC mismatches.
4. On a Moon test device, first verify read-only OPP diagnostics and module load/unload. Do not test overclock writes until the exact GPU PLL path, voltage rules, CPU CSRAM layout, and recovery path have been confirmed on that kernel/device combination.

No `.ko` from this branch should be installed on a device yet.
