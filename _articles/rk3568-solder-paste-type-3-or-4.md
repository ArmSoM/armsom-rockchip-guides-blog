---
title: Type 3 or Type 4 solder paste for RK3568 boards? Check the narrowest stencil aperture
description: A 0.65 mm ball pitch leaves two powder grades in play. Two example apertures, 200 µm and 185 µm wide, show when to trial Type 4 and when to review the stencil first.
excerpt: A 0.65 mm ball pitch leaves two powder grades in play. Two example apertures, 200 µm and 185 µm wide, show when to trial Type 4 and when to review the stencil first.
translation_key: rk3568-solder-paste-type-3-or-4
slug: rk3568-solder-paste-type-3-or-4
lang: en
date: '2026-12-29'
author: ArmSoM Editorial
category: production
products:
- Sige3
tags:
- RK3568
- RK3568B2
- SMT
- SAC305
- BGA
- SPI
image: /assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp
social_image: /assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp
social_image_alt: Across a 200 µm rectangular aperture, five upper-size Type 3 particles overhang by 25 µm. Five Type 4 particles leave 10 µm.
---

**If the narrowest rectangular aperture is 200 µm wide, start the print trial with Type 4.** If the same stencil has a 185 µm opening elsewhere, flag that opening for review with the stencil supplier first. The RK3568 ball pitch alone tells you little about either opening.

The [ArmSoM Sige3](https://www.armsom.org/sige3) uses the RK3568B2, as detailed in the [Sige3 hardware documentation](https://docs.armsom.org/armsom-sige3). This example concerns pilot production of a custom board in the same family. Both dimensions are hypothetical. They carry no information about the Sige3 production stencil or factory measurements. Buyers of assembled boards can skip this selection step.

## Which component sets the powder size for the board?

SAC305 identifies the alloy. Type 3 and Type 4 identify powder sizes. Two jars marked SAC305 can print differently. Match the full part number to its package drawing and check the [RK3568 package and ball map](/articles/rk3568-package-pin-reference/). The 0.65 mm pitch measures the distance between adjacent ball centers. The stencil drawing separately specifies aperture shape, width and local foil thickness.

Rockchip lists Type 3 through Type 4 for pitches of 0.80 mm and 0.65 mm, and Type 4 for 0.50 mm and 0.40 mm. A nearby connector with a 0.40 mm pitch can therefore make Type 4 the first candidate for a shared print pass. Check the most restrictive apertures on that side, including those for connectors and small passives.

## How much clearance does a 200 µm opening leave?

[Indium’s powder and stencil guide](https://www.indium.com/wp-content/uploads/2025/03/Powder-Choice-and-Stencil-Design-Guidelines-APPNOTE-97742-A4-R4-1.pdf) (Form 97742, R4, p. 1) suggests checking whether five particles at the top of the size range fit across the short side of a rectangular aperture. Subtract five times that diameter from the short side. All dimensions in the table are in µm.

| Grade | Range | 5 × max | Margin |
|---|---:|---:|---:|
| Type 3 | 25–45 | 225 | −25 |
| Type 4 | 20–38 | 190 | +10 |

![Across a 200 µm rectangular aperture, five upper-size Type 3 particles overhang by 25 µm. Five Type 4 particles leave 10 µm.](/assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp)

*Blue dashed lines mark the aperture edges. The circles use the upper end of each powder size range. Real particles vary in size and position.*

That 10 µm margin can disappear within manufacturing tolerances. If the stencil supplier quotes a minimum finished width of 188 µm, the calculation becomes 188 − 190 = −2 µm. Obtain the minimum finished aperture and its tolerance before relying on the nominal 200 µm. The guide gives separate guidance for round and square openings. Exclude both from this five-particle check.

## Check a stencil export with Python

Filter the export to rectangular openings on one side printed in one pass. Convert all dimensions to micrometres and put the short side first in `rect.csv`. Enter 0.200 mm as 200. The two reference designators below are fictitious.

```text
ref,short_um,long_um
J1,200,450
U2,185,400
```

Save this as `check_rect.py`. It uses the Python 3.9 or later standard library. A zero dimension, a square or reversed sides will stop the script at the offending reference. Correct the file and rerun it.

```python
import csv
from decimal import Decimal

with open("rect.csv", encoding="utf-8-sig", newline="") as f:
    for row in csv.DictReader(f):
        a = Decimal(row["short_um"])
        b = Decimal(row["long_um"])
        if not (a.is_finite() and b.is_finite() and 0 < a < b):
            raise ValueError(row["ref"])
        for grade, d in [(3, 45), (4, 38)]:
            margin = a - 5 * d
            print(row["ref"], f"T{grade}", f"{margin:+f}", "um")
```

Run this command in the folder containing both files.

```bash
python3 check_rect.py
```

The signed values below are margins in micrometres, written as `um`.

```text
J1 T3 -25 um
J1 T4 +10 um
U2 T3 -40 um
U2 T4 -5 um
```

Type 4 leaves 10 µm at J1 but falls short by 5 µm at U2. Check whether someone copied the copper pad width, check the units and look for a local step-down in the foil. Thinner foil changes paste release while the width margin stays at −5 µm. Once the width is confirmed, ask both suppliers to review it. Widening the aperture without checking the resulting deposit can introduce bridging.

## When can the next shift open a jar taken out at 09:00?

The RK3568 sheet lists SAC305, a flux fraction of 10%–11.5%, storage at 2–10 °C and 3–4 hours to reach room temperature. Check the specific paste’s technical data sheet (TDS), lot and storage history. For a 09:00 start, plan to check the jar between 12:00 and 13:00. Keep it sealed and let it warm naturally. Delay opening if it is still cool and avoid forced heating. Record removal, temperature confirmation, opening and application to the stencil. Track the open-container and stencil working times separately. See [Kester’s handling guidelines](https://www.kester.com/Portals/0/Documents/Knowledge%20Base/Kester-Solder-Paste-Handling-Guidelines-Solder-Paste-Americas-EN-24Jun21-RB.pdf?ver=2021-07-01-112336-357), p. 2.

## What evidence should accompany the print trial?

1. **Compare deposits by location.** Hold the stencil revision, squeegee settings and board support constant. Use solder paste inspection (SPI) to record volume, area and offset at J1, U2 and a control group. Compare a continuous run with the first print after a pause. Apply approved product limits. The particle check only screens candidates.
2. **Follow the defect pattern.** A consistently low deposit at U2 calls for an aperture, wall and release check. A common shift across many pads points first to alignment or support. Use the method in the [stencil thickness and transfer example](/articles/rk3588-stencil-paste-transfer-spi/) with the dimensions of your own board.
3. **Qualify reflow separately.** The RK3568 SAC305 reference gives 60–90 seconds above 220 °C and a peak of 245 ± 5 °C. Compare the measured board profile against the paste TDS and thermal limits of every component. Add the approved print records and profile to the [production checklist](/articles/rockchip-hardware-production-checklist/).

Device reference — Rockchip, *RK3568 Reflow*, public single-page process guide, no revision or date shown, p. 1, §1 on solder paste and §2 on SMT reflow. Verify the current package and process documents for the exact RK3568B2 ordering code before production.
