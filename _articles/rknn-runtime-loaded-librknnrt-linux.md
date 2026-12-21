---
title: Which librknnrt.so did Linux load after an RKNN Runtime update?
description: On an ArmSoM Sige7, both the application and the system may ship RKNN Runtime. Run one inference and inspect the file mapped by the process that did the work.
excerpt: On an ArmSoM Sige7, both the application and the system may ship RKNN Runtime. Run one inference and inspect the file mapped by the process that did the work.
translation_key: rknn-runtime-loaded-librknnrt-linux
slug: rknn-runtime-loaded-librknnrt-linux
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: ai
products:
- Sige7
tags:
- RKNN
- librknnrt.so
- RK3588
image: /assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp
social_image: /assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp
social_image_alt: Two segments map the same file. The replacement on disk has a new inode.
---

## Pick the worker

A launcher may spawn a worker that loads the model. Enter the PID of a worker you are allowed to inspect. In a container, run the checks in the same PID and mount namespaces. Note its start time so a restart cannot silently change the subject.

## Read mappings and dependencies separately

Each maps line shows permissions, device, inode and path. Group by device and inode because code and data often occupy separate mappings. `readelf` shows dependencies and search paths declared by the executable. A plugin can open the runtime later with `dlopen` without a `NEEDED` entry in the main executable.

![Two segments map the same file. The replacement on disk has a new inode.](/assets/engineering-notes-e-20261214/rknn-runtime-loaded-librknnrt-linux-en.webp)

*Two segments map the same file. The replacement on disk has a new inode.*

```bash
read -r -p 'PID: ' pid
grep -F 'librknnrt.so' "/proc/$pid/maps"
readelf -d "/proc/$pid/exe" | grep -E 'NEEDED|RPATH|RUNPATH'
read -r -p 'Library path: ' lib
stat -Lc '%Hd %Ld %i' -- "$lib" |
  while read -r major minor inode; do
    printf 'dev=%02x:%02x inode=%s\n' "$major" "$minor" "$inode"
  done
```

At the second prompt, enter the absolute path from maps without the trailing `(deleted)` marker. The GNU stat command converts device numbers to hexadecimal for comparison. If the pathname no longer exists, record that finding.

## Explain an old mapping

After file replacement, an existing process can retain the old mapping. If you see `(deleted)`, record it and compare device and inode with the current file at that path. During a planned restart, repeat the same input and capture the new mappings and runtime version.

**Does an identical path prove the same version?**

Paths can be reused. Compare release checksums and the RKNN API version reported by the application. Record the driver version separately.

## References and further reading

- [ArmSoM Sige7 · Product page](https://www.armsom.org/sige7) · [Hardware documentation](https://docs.armsom.org/armsom-sige7)
- [RKNN Runtime C API V2.5.0 — Platforms, headers and linking](/articles/rknn-v250-runtime-api-overview-linking/)
- [Linux · proc_pid_maps](https://manpages.debian.org/trixie/manpages/proc_pid_maps.5.en.html)
- [glibc · ld.so](https://manpages.debian.org/trixie/manpages/ld.so.8.en.html)
- [GNU coreutils · stat](https://manpages.debian.org/trixie/coreutils/stat.1.en.html)
