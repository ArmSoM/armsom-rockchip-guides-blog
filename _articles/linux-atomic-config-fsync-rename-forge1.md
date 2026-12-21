---
title: Linux boots but the settings are empty. Saving configuration on Forge1
description: If a Forge1 gateway mounts its data partition yet reads an empty settings file, check whether the application truncates the old file on open. Filesystem recovery can leave an unfinished application write.
excerpt: If a Forge1 gateway mounts its data partition yet reads an empty settings file, check whether the application truncates the old file on open. Filesystem recovery can leave an unfinished application write.
translation_key: linux-atomic-config-fsync-rename-forge1
slug: linux-atomic-config-fsync-rename-forge1
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Forge1
tags:
- Forge1
- Linux
- fsync
image: /assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp
social_image: /assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp
social_image_alt: File sync, atomic replacement and directory sync establish distinct guarantees.
---

## Separate mount and content errors

Work on a test copy. Save write results, boot logs and file size. Find out whether the path lives on persistent media, a temporary filesystem or an overlay reset on boot. Preserve the data first if the device reports I/O errors.

## Keep the old file until the new one is ready

The Python example uses a demo file in the working directory. One writer creates a temporary file in the target directory, flushes user-space buffers and syncs the file descriptor. It atomically replaces the name on the same filesystem, then syncs the parent directory before reporting success.

```python
import json
import os
from pathlib import Path
from tempfile import NamedTemporaryFile

def save_config(target, settings):
    tmp = None
    try:
        with NamedTemporaryFile(
            mode="w", encoding="utf-8", dir=target.parent, delete=False
        ) as f:
            tmp = Path(f.name)
            json.dump(settings, f, ensure_ascii=False, allow_nan=False)
            f.flush()
            os.fsync(f.fileno())
        os.replace(tmp, target)
        tmp = None
        fd = os.open(target.parent, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    finally:
        if tmp is not None:
            tmp.unlink(missing_ok=True)

save_config(Path("demo-settings.json"), {"revision": 2})
```

![File sync, atomic replacement and directory sync establish distinct guarantees.](/assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp)

*File sync, atomic replacement and directory sync establish distinct guarantees.*

## Check three boundaries

Start with an old configuration in a scratch directory. Stop the process before replacement and check the original. After replacement, reopen by name and verify the new revision. If directory sync fails, the name may already have changed and persistence remains uncertain. Report failure and inspect before retrying. Killing a process cannot simulate device power loss.

Change the example revision from 2 to 3 while another process holds the old file open. That reader may still see 2 while a fresh open sees 3. A reload notification should prompt long-running readers to reopen and validate the new content.

**Can this replace system configuration as written?**

The example inherits temporary file permissions. Account for ownership, mode, labels, concurrent writers and open readers. Validate power loss on recoverable test media.

## References and further reading

- Rockchip 文件系统 FAQ V1.2.0 · RK-PC-YF-025 · pp. 4–6, 8–10
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 Hardware documentation](https://docs.armsom.org/armsom-forge1)
- [Rockchip Power-Loss Protection: Complete eMMC/UFS, PMIC Threshold and Reset Guide](/articles/098-rockchip-power-loss-protection/)
- [fsync(2)](https://manpages.debian.org/trixie/manpages-dev/fsync.2.en.html)
- [rename(2)](https://manpages.debian.org/trixie/manpages-dev/rename.2.en.html)
