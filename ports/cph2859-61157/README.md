# OPPO Reno 16F Vietnam (CPH2859) — 6.1.157 port

Status: **experimental**

```text
device     CPH2859 (OPPO Reno 16F Vietnam Edition, OP62F3L1)
build      CPH2859EX_14.0.0.701(EX01)
kernel     6.1.157-android14-11-o-g480d2ac7ac4f (4K pages)
security   2026-10-01
```

## How this port differs from OP12 (CVE61157)

The CPH2859 runs the same OPlus 6.1.157 kernel branch as the OnePlus 12
but with different static symbol addresses. `libk61157.so` passes the
`6.1.157-android14-11` prefix check but detects a timer-site low21 mismatch
(CPH2859: 0x19ab50 vs OP12: different) and falls back to the ic-syms dynamic
path.

The app bundles `assets/ic-syms/cph2859.txt` with the CPH2859 static symbol
addresses extracted from the boot image. This file is copied to
`filesDir/ic-syms-cph2859.txt` at run time and passed to `libk61157.so` via
`IC_SYMS_FILE`.

## Anti-root (oplus_kevent)

OPPO ships `oplus_kevent` — a kernel security daemon that sends SIGKILL to
any process that gains uid=0.  Enable the **Anti-root guard** toggle in Shark
before running (`PYB110_DISABLE_ANTIROOT=1`) so the ic-timer-lpe runner
terminates the daemon before the credential swap.

## Symbol extraction

All addresses were extracted from `boot_reno16f_vn.img` (CPH2859EX build).
The boot kernel blob is LZ4-legacy compressed with 8 MiB fixed block size.
Kallsyms layout is non-standard: s32 offsets precede `kallsyms_relative_base`
rather than following `kallsyms_num_syms`.

```
offsets[0..110953]        0x12379e8–0x12a3f90  (s32)
kallsyms_relative_base    0x12a3f90 = 0xffffffc008000000
kallsyms_num_syms         0x12a3f98 = 110954
kallsyms_names            0x12a3fa0
kallsyms_markers          0x1417e40  (434 entries)
kallsyms_token_table      0x1469948
kallsyms_token_index      0x1469ce8  (256 u16)
```

See `profile.h` for all profile constants.
