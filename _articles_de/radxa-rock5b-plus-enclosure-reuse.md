---
title: Passen Radxa ROCK 5B und 5B+ in dasselbe Gehäuse? Anschlüsse richtig vermessen
description: Der Platinenname unterscheidet sich nur durch ein Pluszeichen, aber die Gehäuseöffnung kann darüber entscheiden, ob das gesamte Design wiederverwendet werden kann.
excerpt: Der Platinenname unterscheidet sich nur durch ein Pluszeichen, aber die Gehäuseöffnung kann darüber entscheiden, ob das gesamte Design wiederverwendet werden kann. Wenn Sie ROCK 5B, 5B+ überprüfen oder dasselbe Industriegehäuse in ein ArmSoM-Terminal umwandeln, bestimmen Sie zunächst die PCB-Revision, besorgen Sie sich das entsprechende mechanische Diagramm und Schnittstellenlayout und entscheiden Sie dann, ob Sie die Form verwenden möchten.
translation_key: radxa-rock5b-plus-enclosure-reuse
slug: radxa-rock5b-plus-enclosure-reuse
lang: de
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Wenn Sie ROCK 5B, 5B+ überprüfen oder dasselbe Industriegehäuse in ein ArmSoM-Terminal umwandeln, bestimmen Sie zunächst die PCB-Revision, besorgen Sie sich das entsprechende mechanische Diagramm und Schnittstellenlayout und entscheiden Sie dann, ob Sie die Form verwenden möchten.

## Bestimmen Sie das Koordinatendatum der Lochposition

Nehmen Sie die Mitte eines freien Montagelochs als Ausgangspunkt und messen Sie die Mitte des Netzwerkanschlusses, des USB-Anschlusses, des Display-Anschlusses und der Kante der Leiterplatte. Die Blickwinkel verschiedener Zeichnungen können Spiegelbilder voneinander sein. Beim Vergleich der Zeichnungen werden gleichzeitig der erste Pin und die Bauteiloberfläche markiert. Ob die Löcher fluchten, hängt davon ab, ob der Stecker vollständig eingeführt werden kann.

## Überprüfen Sie die Lautstärke nach der Installation von Zubehör

Integrieren Sie Biegeradien für SSDs, Kühlkörper, Lüfter, Antennenenden sowie Strom- und HDMI-Kabel. Wenn das Kabel von der Seite des Gehäuses zurückgefaltet werden muss, zeichnen Sie den tatsächlichen Pfad ein. Ebenso wichtig ist der Montagevorgang, bei dem geprüft werden muss, ob sich die letzte Schraube festziehen lässt.

## Treffen Sie ein überprüfbares Urteil

Verwenden Sie für die Testinstallation eine Lochschablone mit gleichen Proportionen oder die erste Version des Gehäuses und notieren Sie die Ergebnisse des Einsteckens, Herausziehens, Verriegelns und Zerlegens jeder Schnittstelle. Bei einheitlichen Befestigungslöchern kann nur ein Teil der Halterung wiederverwendet werden. Ob die gesamte Hülle wiederverwendet werden kann, hängt weiterhin von allen externen Schnittstellen und Wärmeableitungsbedingungen ab.

## Board-Dokumentation und Quellen

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Handbuch zu Hardware und Schnittstellen](https://docs.armsom.org/de/armsom-sige7) · [Sige7 · Produktseite](https://www.armsom.org/sige7)
- [Beschreibung der Radxa ROCK 5B-Serie](https://docs.radxa.com/en/rock5/rock5b/getting-started/introduction)
- [Hardware-Schnittstelle der Radxa ROCK 5B-Serie](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)

## Verwandte Fragen

- [Passt ein 40-Pin-HAT für den Raspberry Pi auf ArmSoM? Vier Maße prüfen](/de/articles/pi-hat-standoff-pin-clearance/)
- [Warum ein passender Orange-Pi-Kühlkörper im Gehäuse an die SSD stoßen kann](/de/articles/orange-pi-heatsink-case-clearance/)
