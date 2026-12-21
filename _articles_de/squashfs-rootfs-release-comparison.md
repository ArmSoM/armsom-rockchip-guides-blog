---
title: 'Zwei SquashFS-Images, zwei Hashwerte: Was hat sich im Root-Dateisystem geändert?'
description: Superblöcke, Dateilisten und einzelne Dateien ohne Einhängen vergleichen.
excerpt: Superblöcke, Dateilisten und einzelne Dateien ohne Einhängen vergleichen.
translation_key: squashfs-rootfs-release-comparison
slug: squashfs-rootfs-release-comparison
lang: de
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
social_image_alt: Imagehash, Verzeichnismetadaten und Dateiinhalte beim Vergleich zweier Firmwarestände
---

Unterschiedliche Hashwerte zeigen, dass sich die komprimierten Images byteweise unterscheiden. Für die Freigabe lohnt eine engere Frage: Hat sich etwa die ausgelieferte Datei mit der Betriebssystemversion geändert?

## Das Dateisystem identifizieren

Mit unsquashfs -s Kompressor, Blockgröße und Erstellungsdaten je Image erfassen. Dann Pfade und Dateimodi auflisten. Bei einem vollständigen Datenträger, Android-Sparse-Image oder OTA-Paket zunächst das passende Dateisystem extrahieren.

```bash
set -e -o pipefail
sha256sum rootfs-{a,b}.sqfs
for img in rootfs-{a,b}.sqfs; do
  unsquashfs -s "$img"
  unsquashfs -ll "$img" > "$img.list"
done
diff -u rootfs-{a,b}.sqfs.list || test "$?" -eq 1
```

![Imagehash, Verzeichnismetadaten und Dateiinhalte beim Vergleich zweier Firmwarestände](/assets/engineering-notes-20261208/squashfs-rootfs-release-comparison.webp)

## Eine ausgelieferte Datei vergleichen

Eine reguläre Datei aus beiden Listen wählen. Mit -cat ihren Inhalt direkt an das Hashprogramm leiten. Bei einem symbolischen Link wie etc/os-release zuerst das Ziel bestimmen. Pipeline-Fehler prüfen: Auch ein leerer Datenstrom erzeugt einen plausiblen Hashwert.

Vor dem Beispiel den Pfad usr/lib/os-release in beiden Listen suchen. Fehlt er, eine bekannte Dienstdatei oder Konfiguration auswählen und in beiden Images denselben relativen Pfad prüfen.

```bash
set -e -o pipefail
for img in rootfs-{a,b}.sqfs; do
  printf '%s: ' "$img"
  unsquashfs -cat "$img" usr/lib/os-release | sha256sum
done
```

## Das Ergebnis festhalten

Imagehash, Metadaten und Hashwerte geprüfter Dateien getrennt dokumentieren. Gleiche Dateihashes belegen gleichen Inhalt dieser Datei. Rechte, Links, erweiterte Attribute und übrige Konfiguration bei Bedarf gesondert prüfen.

## Technische Quellen und weiterführende Lektüre

- [Squashfs tools · unsquashfs](https://github.com/plougher/squashfs-tools)
- [Linux_Diff_Firmware: differenzielle Rockchip-OTA-Pakete erstellen](/de/articles/rockchip-tool-diff-firmware/)
