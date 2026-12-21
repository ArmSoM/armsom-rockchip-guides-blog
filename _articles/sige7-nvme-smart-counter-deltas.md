---
title: Did the SSD in your Sige7 lose power? Compare two NVMe SMART snapshots
description: Use controller identity and counter changes to investigate interruptions on a Sige7 NAS.
excerpt: Use controller identity and counter changes to investigate interruptions on a Sige7 NAS.
translation_key: sige7-nvme-smart-counter-deltas
slug: sige7-nvme-smart-counter-deltas
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products:
- Sige7
tags:
- Sige7
- NVMe
- SMART
image: /assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas.webp
social_image: /assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas-share.webp
social_image_alt: Illustrative changes between two SMART snapshots of one NVMe controller
---

An unsafe-shutdown count of 17 might predate installation in the NAS. To investigate an incident, take a baseline before the observation period and a second reading after it.

## Identify the same controller twice

Use nvme list to capture the model and serial number. Record time, firmware and power source with the SMART log. A controller name can change after a reboot. Pair samples by serial number and keep the original JSON, including the temperature units reported by your tool.

```bash
nvme list
date -Is
sudo nvme smart-log /dev/nvme0 -o json > smart-before.json
# t1
nvme list
date -Is
sudo nvme smart-log /dev/nvme0 -o json > smart-after.json
jq '{unsafe_shutdowns,media_errors,num_err_log_entries}' smart-{before,after}.json
```

![Illustrative changes between two SMART snapshots of one NVMe controller](/assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas.webp)

## Read counter changes

Suppose unsafe_shutdowns rises from 17 to 18 while media_errors stays at zero. The drive recorded one more unsafe shutdown and no increase in its media error counter. This does not identify the electrical cause or establish filesystem integrity.

Run the before and after reads at two distinct times. Check the controller path on each occasion. A first snapshot from a USB test enclosure and a second from the internal SSD cannot form a valid pair simply because their JSON fields match.

## Correlate with the host

Check the interval for shutdowns, restarts and kernel NVMe timeouts. An error-log count can include command errors, so inspect the entries. Compare important files against known checksums separately. Save the next snapshot after an orderly shutdown as a new baseline.

![Sige7 portable NAS from the ArmSoMNAS case study](/assets/armsomnas-case/compact-desktop.webp)

## Technical references and further reading

- [ArmSoM Docs · Sige7](https://docs.armsom.org/armsom-sige7)
- [nvme-cli · nvme-smart-log](https://github.com/linux-nvme/nvme-cli/blob/master/Documentation/nvme-smart-log.txt)
- [libnvme · SMART / Health Information](https://github.com/linux-nvme/libnvme/blob/master/doc/rst/types.rst)
- [ArmSoM Sige7: community testing and practical RK3588 projects](/articles/armsom-sige7-community-linux-projects/)
