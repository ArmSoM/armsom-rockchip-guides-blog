---
title: Rockchip Android build failed at hidl-gen. Which file did it want?
description: When the log ends with “hidl-gen compilation failed check above errors”, find the failed command and reconstruct the path from its -r options and interface name.
excerpt: When the log ends with “hidl-gen compilation failed check above errors”, find the failed command and reconstruct the path from its -r options and interface name.
translation_key: android-hidl-gen-package-root-build-error
slug: android-hidl-gen-package-root-build-error
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- HIDL
- Rockchip
image: /assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp
social_image: /assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp
social_image_alt: The package root and version determine where to look for ICapture.hal.
---

## Read within one build task

On a Rockchip Android branch that still uses HIDL, parallel jobs can interleave diagnostics. Locate the output named by FAILED and read the first diagnostic for that invocation of `hidl-gen`. Save the package, version, line number and every root mapping.

## Expand one name by hand

Suppose the interface is `vendor.demo.camera@1.0::ICapture` and the command includes `-r vendor.demo:vendor/demo/interfaces`. Replace `vendor.demo` with the directory on the right. Append camera, 1.0 and `ICapture.hal`. Substitute the real path for this fictional example and inspect the declarations from the source root.

![The package root and version determine where to look for ICapture.hal.](/assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp)

*The package root and version determine where to look for ICapture.hal.*

```bash
grep -nE -C 3 'hidl-gen|ERROR:|FAILED:' build.log
grep -nE '^[[:space:]]*(package|import)[[:space:]]' \
  vendor/demo/interfaces/camera/1.0/ICapture.hal
```

## Separate resolution from hash checks

If the file exists, compare case and package declarations. If an import fails, repeat the exercise with the imported package’s own mapping. For a frozen interface hash mismatch, compare both the interface file and `current.txt` with the release branch.

For example, the checkout contains camera/1.1 but the error mentions camera/1.0. Find the importer still requesting 1.0 and check the product manifest. Renaming the 1.1 directory cannot restore the declarations and contract of the old interface.

**Can I just append the new hash to `current.txt`?**

Check compatibility first. An incompatible change to a published interface needs a new version. Adding a hash can hide a mixed checkout.

## References and further reading

- [Rockchip Android GMS configuration, certification tests and troubleshooting](/articles/265-rockchip-android-gms-configuration/)
- [AOSP · Interfaces and packages](https://source.android.com/docs/core/architecture/hidl/interfaces)
- [AOSP · Interface hashing](https://source.android.com/docs/core/architecture/hidl/hashing)
