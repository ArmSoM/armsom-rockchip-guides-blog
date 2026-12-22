---
title: Sige7 NAS reported an error on /dev/sdb. Which SATA bay should you check?
description: Map SATA drives on an ArmSoM Sige7 by WWN, serial number and udev ID_PATH. Compare two Linux inventories to find the drive behind an old alert after a reboot.
excerpt: Map SATA drives on an ArmSoM Sige7 by WWN, serial number and udev ID_PATH. Compare two Linux inventories to find the drive behind an old alert after a reboot.
translation_key: sige7-nas-sata-drive-bay-mapping
slug: sige7-nas-sata-drive-bay-mapping
lang: en
date: '2026-12-22'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- RK3588
- NAS
- Linux
- PCIe
- SATA
- udev
image: /assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp
social_image: /assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp
social_image_alt: Bay 03 in a four-bay Sige7 NAS keeps WWN W7 and path P2 across two boots while its Linux name changes from sdb to sdc
---

Last night the monitor reported read errors on `/dev/sdb`. The NAS has since rebooted. **Look up the WWN or unique serial number recorded at the time of the alert, then check the current connection path against your bay map.** If all you have is the old device name, put the replacement on hold. Today's `/dev/sdb` could hold someone else's data.

This example uses an [ArmSoM Sige7](https://www.armsom.org/sige7) with the RK3588. The [board documentation](https://docs.armsom.org/armsom-sige7) lists PCIe 3.0 ×4 on the M.2 Key M slot. We assume you have separately qualified a PCIe-to-SATA controller, its driver, the cables and the drive power supply. A passive cable cannot translate the protocol. You need Linux with systemd-udev, util-linux and Python 3.8 or later, and a controller that exposes individual drives.

## 1. Give each drive and each bay a separate identity

Rockchip describes a system with SATA chips on multiple PCIe controllers. Initialisation runs in parallel, so the order in which controllers finish can change the names of entire groups of drives. A bay map is also useful with one card. A name change alone tells you little about the health of the controller.

![Bay 03 in a four-bay Sige7 NAS keeps WWN W7 and path P2 across two boots while its Linux name changes from sdb to sdc](/assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp)

*W7 and P2 are short labels for this example. The enclosure says 03. Only a wiring check connects that bay to P2.*

Before building the array, use a spare with a legible serial number to check each bay in turn. Shut down cleanly and disconnect power before moving it. Label the tray and both ends of each cable with the enclosure number. With the production drives installed, save their full serials, WWNs, paths, bay numbers and a photo of the wiring on another machine.

- **Which drive?** Check `ID_WWN` and its link under `/dev/disk/by-id/`. If WWN is absent, verify that `ID_SERIAL_SHORT` is unique and matches the physical label. Cloning a filesystem can duplicate its UUID.
- **Where is it connected?** Check `ID_PATH` and `/dev/disk/by-path/`. Recheck after a slot, card or cable change. Swapping the enclosure ends of two cables can change the bay map even when the software paths stay the same.

## 2. Capture a read-only inventory for each boot

Wait for all expected drives to power up and appear. Replace `sdb` below with the current whole-disk name. The commands list devices, show the udev properties and trace the parent controller through sysfs.

```bash
udevadm settle && lsblk -d -o NAME,TYPE,SIZE,MODEL,SERIAL,WWN,TRAN
udevadm info --query=property --name=/dev/sdb
readlink -f /sys/class/block/sdb
```

`udevadm settle` waits for the current event queue to drain. More drives may still appear. Save the following as `bays.py`. It reads whole disks named like `sdX`, skipping partitions and NVMe. USB and SAS disks may also appear, so select the relevant controller paths when reviewing the list. If hardware RAID exposes only logical volumes, use its own bay inventory.

```python
from datetime import datetime, timezone
from pathlib import Path
import re
import subprocess

subprocess.run(["udevadm", "settle"], check=True)
boot = Path("/proc/sys/kernel/random/boot_id").read_text().strip()
stamp = datetime.now(timezone.utc).isoformat()
rows = []
for node in Path("/sys/class/block").glob("sd*"):
    if not re.fullmatch(r"sd[a-z]+", node.name):
        continue
    dev = "/dev/" + node.name
    raw = subprocess.check_output(
        ["udevadm", "info", "--query=property", "--name=" + dev],
        text=True
    )
    props = dict(s.split("=", 1) for s in raw.splitlines() if "=" in s)
    keys = ("ID_PATH", "ID_WWN", "ID_SERIAL_SHORT")
    rows.append([props.get(k) or "-" for k in keys] + [dev])

if not rows:
    raise SystemExit("No sd disks found")
print("#", stamp, boot)
print("PATH", "WWN", "SERIAL", "DEVICE", sep="\t")
for row in sorted(rows):
    print(*row, sep="\t")
```

Use fresh filenames in a trusted directory. Copy the first inventory off the NAS. Its header records UTC time and the boot ID so you can match it to the alert log.

```bash
python3 bays.py > boot-A.tsv && cat boot-A.tsv
```

After the next planned reboot, keep the wiring unchanged and wait for all drives to settle. Avoid hot-plug events during capture. Discard the result if a command fails or a device connects or disappears during the scan.

```bash
python3 bays.py > boot-B.tsv && diff -u boot-A.tsv boot-B.tsv
```

The first lines will differ. Exit status 1 from `diff` means it found differences. Compare the rows below the header. A dash marks missing information and cannot identify a drive.

## 3. Read the changes in both directions

Suppose the record at alert time was `03 / P2 / W7 / sdb`. Find W7 first, then check what occupies P2.

| Current observation | Next check |
|---|---|
| W7 on P2, now sdc | With unchanged wiring and a unique ID, check the health history of the drive in bay 03. Renaming does not clear a fault. |
| W7 on P4 | Check the cabling and controller change log. Map the ports to the trays again. |
| W9 on P2 | Check replacement records and look for W7 on all paths. |
| W7 absent or IDs duplicated | Pause replacement. Check power, links, ID passthrough and physical labels. |

Four visible drives can still hide a missing member. If the original set was W1, W3, W5, W7 and the new set is W1, W3, W5, W9, subtracting the new set from the old leaves W7. Reversing the comparison reveals W9. A count alone misses both changes.

## 4. Before handing the bay number to a technician

Match the timestamp and boot ID to the device name at that instant. A disconnect and reconnect can reassign a name even within one boot. Configure monitoring to log the WWN, serial and path with each alert. Check the physical label, maintenance record and current path together. For an offline drive, cross-check array membership records and tray labels separately.

Before removing a disk, verify backups, redundancy and rebuild status and follow the array's maintenance procedure. Unless the complete storage path is qualified for hot swapping, shut down cleanly and disconnect power first.

## 5. References and further reading

- Rockchip, *Rockchip Linux PCIe Trouble Shooting Guide*, RK-KF-YF-C63, V1.0.0 (2026-03-05), §2.6.1, pp. 50–51. The guide covers controller enumeration. The bay map and inventory script are examples for this article.
- Linux manuals for [lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html) and [udevadm](https://man7.org/linux/man-pages/man8/udevadm.8.html).
- [Rockchip PCIe resources and troubleshooting](/articles/107-rockchip-pcie/) · [Wiring a two-drive Sige7 NAS](/articles/pi5-sige7-nas-wiring/).
