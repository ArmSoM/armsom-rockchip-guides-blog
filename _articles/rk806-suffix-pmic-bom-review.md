---
title: Does the RK806 suffix matter? Reviewing an RK3576 or RK3588 power BOM
description: An order for RK806 alone leaves important questions unanswered. Record the exact SoC, regulator suffix, quantity and companion parts on one line before reviewing a replacement.
excerpt: An order for RK806 alone leaves important questions unanswered. Record the exact SoC, regulator suffix, quantity and companion parts on one line before reviewing a replacement.
translation_key: rk806-suffix-pmic-bom-review
slug: rk806-suffix-pmic-bom-review
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: power
products:
- CM5
- Sige7
tags:
- RK806
- PMIC
- RK3576
- RK3588
image: /assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp
social_image: /assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp
social_image_alt: Read each example row independently before considering a replacement.
---

## Read the revision and full part number

The document is V1.14 and the matching table is V4.26. One RK3576/J/S row lists RK806S-5. RK3576M lists RK806M-5. RK3572 also lists RK806S-5. A shared part number alone says little about the surrounding circuit.

## Follow a row across the page

One RK3588 option uses two RK806-2 devices. A separate RK3588/J/S row combines RK806-1 with external RK860 regulators. Reducing the quantity to one without tracking the external rails loses a key part of that second design.

![Read each example row independently before considering a replacement.](/assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp)

*Read each example row independently before considering a replacement.*

## Document the substitution

Map each rail to its channel, voltage, peak current, power sequence and software node. Verify package, OTP defaults and boot driver. Exercise cold boot and resume, then log voltage and temperature under load.

Suppose U12 and U13 share one purchasing line. Ask the reviewer to list the nets from each device separately and trace every net to an output pin in the proposed design. Any unmapped rail leaves the review incomplete.

**Does a CM5 carrier need this PMIC arrangement?**

Draw the module boundary first. Review the carrier against the module input and peripheral loads. The module revision determines the internal regulators.

## References and further reading

- Rockchip SOC & PMIC Matching Solution V1.14 · V4.26 · pp. 2–3
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardware documentation](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardware documentation](https://docs.armsom.org/armsom-sige7)
- [RK3576 and RK806S-5: PMIC selection, control pins and feedback](/articles/rk3576-rk806s5-pmic-design/)
