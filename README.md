# houji-sukisu-kernel (`OS4.0.2.0.XNCCNXM`)

Clean AOSP GKI (`6.1.157-android14-11-g14047afecd8b-ab16012876`, exact commit `14047afecd8bfcb7685edf2d88bb65bbffa31f25`) build workflow for Xiaomi 14 (`houji`, HyperOS `OS4.0.2.0.XNCCNXM`, Android 17), integrating:
- **SukiSU-Ultra** (`builtin` branch, `UAPI=6`, `KSU_PACKAGE_NAME=com.sukisu.ultra`)
- **SuSFS v2.4.0** (`simonpunk/susfs4ksu`, `gki-android14-6.1` branch, including `CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER=y` and `selinux_hide` dedicated handlers)
- **AOSP Kleaf / Bazel** (`--config=stamp --lto=none --page_size=4k`), strictly matching `OS4.0.2.0.XNCCNXM` stock IKCONFIG (`CONFIG_LTO_NONE=y`, `CONFIG_CFI_CLANG=y`, `CONFIG_TRIM_UNUSED_KSYMS=y`, `CONFIG_MODVERSIONS=y`), locking `UTS_RELEASE` (`6.1.157-android14-11-g14047afecd8b-ab16012876`) and `UTS_VERSION` (`#1 SMP PREEMPT Tue Aug  4 11:44:32 UTC 2026`), and verifying `module_layout` CRC (`0xea759d7f`).
