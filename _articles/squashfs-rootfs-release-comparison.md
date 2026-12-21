---
title: Two SquashFS images have different hashes. What changed in the root filesystem?
description: Compare superblocks, directory listings and individual files offline before attributing a change to the application.
excerpt: Compare superblocks, directory listings and individual files offline before attributing a change to the application.
translation_key: squashfs-rootfs-release-comparison
slug: squashfs-rootfs-release-comparison
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- SquashFS
- rootfs
- firmware
image: /assets/engineering-notes-20261208/squashfs-rootfs-release-comparison.webp
social_image: /assets/engineering-notes-20261208/squashfs-rootfs-release-comparison-share.webp
social_image_alt: 'Three observations in a firmware comparison: image digest, directory metadata and file contents'
---

Different image hashes establish a byte difference in the compressed artifacts. For a release review, start with a narrower question, such as whether the shipped OS version file actually changed.

## Identify a standalone filesystem

Run unsquashfs -s on each image. Record compressor, block size and creation information, then inspect the listing for paths and modes. A whole disk, Android sparse image or OTA package needs the appropriate filesystem extracted first.

```bash
set -e -o pipefail
sha256sum rootfs-{a,b}.sqfs
for img in rootfs-{a,b}.sqfs; do
  unsquashfs -s "$img"
  unsquashfs -ll "$img" > "$img.list"
done
diff -u rootfs-{a,b}.sqfs.list || test "$?" -eq 1
```

![Three observations in a firmware comparison: image digest, directory metadata and file contents](/assets/engineering-notes-20261208/squashfs-rootfs-release-comparison.webp)

## Compare a shipped file

Choose a regular file present in both listings. Use -cat to stream its contents into a hash without mounting or writing a device. If etc/os-release is a symlink, locate the actual target first. Enable pipeline failure checks and confirm success; an empty stream also yields a valid-looking digest.

Confirm usr/lib/os-release exists in both listings before running the example. If the image omits it, choose a known service executable or configuration file and use the same relative path in both images.

```bash
set -e -o pipefail
for img in rootfs-{a,b}.sqfs; do
  printf '%s: ' "$img"
  unsquashfs -cat "$img" usr/lib/os-release | sha256sum
done
```

## Write the release finding

Keep the outer image digest, metadata changes and selected file digests in separate fields. Matching file digests support a conclusion about that file’s contents. Review permissions, symlinks, extended attributes and other configuration separately when they matter.

## Technical references and further reading

- [Squashfs tools · unsquashfs](https://github.com/plougher/squashfs-tools)
- [Linux_Diff_Firmware: build a Rockchip differential OTA package](/articles/rockchip-tool-diff-firmware/)
