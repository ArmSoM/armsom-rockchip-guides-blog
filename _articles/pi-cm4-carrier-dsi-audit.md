---
title: Will a Raspberry Pi CM4 carrier’s DSI panel work with ArmSoM CM5?
description: An industrial touchscreen can be harder to replace than the compute module driving it.
excerpt: An industrial touchscreen can be harder to replace than the compute module driving it. If you already have a Raspberry Pi CM4 carrier, panel and ribbon cable, trace the active DSI interface on the carrier schematic. Map each signal to the ArmSoM CM5 connector to find missing connections before ordering a prototype.
translation_key: pi-cm4-carrier-dsi-audit
slug: pi-cm4-carrier-dsi-audit
lang: en
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- CM5
tags:
- Raspberry Pi
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

If you already have a Raspberry Pi CM4 carrier, panel and ribbon cable, trace the active DSI interface on the carrier schematic. Map each signal to the ArmSoM CM5 connector to find missing connections before ordering a prototype.

## Check the connector from the screen

Copy the accurate material number, channel number, power supply, reset and backlight control of the screen into a table. Fill in the network name, connector pin number and module side function on the carrier board schematic diagram one by one. Even if the cable can be plugged in, you still need to check the I²C bus and interrupt pin used by the touch.

## Divide lighting into three acceptance items

Confirm that the panel driver has bound on the target system. Display solid colours to check orientation, colour and edges, then calibrate the touch coordinates. If the backlight comes on but there is no image, check panel initialization and the display link. A working capacitive touch sensor verifies only the touch path.

## What to leave behind before purchasing

Record the verified carrier board revision number, screen material number, wiring direction and mirror version. Even if the third-party carrier board is nominally suitable for CM4, it must be confirmed according to this combination. The next time you change the screen supplier, you can re-verify only the changed links.

## Four lines of records for carrier board review

| Signal | Carrier board side check items | Installation acceptance |
| --- | --- | --- |
| DSI clock and data | Controller and number of channels | Stable display of color bars |
| Panel power and reset | Voltage and effective level | Normal initialization after cold start |
| Backlight | Enable and dimming modes | Brightness can be adjusted and flicker-free |
| Touch | I²C and interrupt pin | The four corner coordinates are correct |

## Board documentation and references

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · hardware and interface manual](https://docs.armsom.org/armsom-cm5) · [CM5 · product page](https://www.armsom.org/cm5)
- [Raspberry Pi computing module and carrier board documentation](https://www.raspberrypi.com/documentation/computers/compute-module.html)
- [ArmSoM CM5 as a Raspberry Pi CM4/CM5 alternative: selection and migration](https://blog.armsom.org/articles/cm5-raspberry-pi-cm4-cm5-alternative/)
- [Raspberry Pi official CM display interface description](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/compute-module/cmio-display.adoc)

## Related questions

- [Raspberry Pi touch terminals: DSI or HDMI with USB touch?](/articles/pi-dsi-hdmi-field-panel-choice/)
- [Which way do Radxa DSI cable contacts face? Checking an FPC at both ends](/articles/radxa-display-fpc-cable-orientation/)
