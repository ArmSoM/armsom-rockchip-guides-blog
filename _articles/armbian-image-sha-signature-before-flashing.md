---
title: Verify an Armbian image before flashing an ArmSoM board
description: Check the compressed download against its published digest and verify the signing key before handing it to the imager.
excerpt: Check the compressed download against its published digest and verify the signing key before handing it to the imager.
translation_key: armbian-image-sha-signature-before-flashing
slug: armbian-image-sha-signature-before-flashing
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- Armbian
- SHA-256
- OpenPGP
image: /assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp
social_image: /assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp
social_image_alt: One compressed image is checked against its digest and its detached signature
---

## Identify the exact artifact

Select the board model, kernel branch and release on the Armbian download page. Keep the matching .img.xz, .sha and .asc files together. If the manifest names the compressed image, hash those bytes. Unpacking first produces a different digest even when the download is intact.

## Interpret the two results

Substitute the downloaded filename in the Linux example. The checksum utility checks the file named inside the manifest. GnuPG checks the signature with a public key. Confirm the full signing-key fingerprint against Armbian’s official instructions. A checksum delivered alongside an image by an unknown mirror does not independently identify the publisher.

```bash
image='Armbian_EXAMPLE.img.xz'
sha256sum -c "$image.sha"
gpg --verify "$image.asc" "$image"
```

![One compressed image is checked against its digest and its detached signature](/assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp)

## Act on a mismatch

A missing-file error calls for checking names, releases and the working directory. If the file matches the manifest name but its digest differs, fetch that release again. Archive the filename, digest, fingerprint and date. A successful write-back verification by the flashing tool checks a different stage.

If the digest matches but GnuPG reports `No public key`, the publisher has yet to be verified. Obtain the signing key through the documented channel, check its fingerprint and rerun verification on the same compressed file.

## Sources and related reading

- [Armbian · Choosing an image](https://docs.armbian.com/getting-started/choosing-an-image/)
- [GnuPG · Verifying signatures](https://gnupg.org/documentation/manuals/gnupg24/gpg.1.html)
- [ArmSoM × Armbian: from image selection to your first Linux project](/articles/armsom-armbian-getting-started/)
