---
title: Stromausfall an der Sige7-SSD? Zwei NVMe-SMART-Protokolle vergleichen
description: Unterbrechungen im Sige7-NAS über Seriennummer und Zählerdifferenzen untersuchen.
excerpt: Unterbrechungen im Sige7-NAS über Seriennummer und Zählerdifferenzen untersuchen.
translation_key: sige7-nvme-smart-counter-deltas
slug: sige7-nvme-smart-counter-deltas
lang: de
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
social_image_alt: Beispiel einer Differenz zwischen zwei SMART-Aufnahmen desselben Controllers
---

Ein Zählerstand von 17 kann noch aus einem früheren Rechner stammen. Für ein bestimmtes Ereignis braucht man daher eine Aufnahme vor und eine nach dem Beobachtungszeitraum.

## Denselben Controller identifizieren

Mit nvme list Modell und Seriennummer erfassen. Uhrzeit, Firmware und Stromversorgung zusammen mit dem SMART-Protokoll speichern. Nach einem Neustart kann sich der Gerätename ändern. Aufnahmen über die Seriennummer zuordnen und die Temperatureinheit mitführen.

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

![Beispiel einer Differenz zwischen zwei SMART-Aufnahmen desselben Controllers](/assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas.webp)

## Differenzen auswerten

Steigt unsafe_shutdowns von 17 auf 18 und bleibt media_errors bei null, hat das Laufwerk eine weitere unsaubere Abschaltung registriert. Der Medienfehlerzähler blieb unverändert. Ursache und Zustand des Dateisystems erfordern eigene Prüfungen.

Die beiden Abfragen zu verschiedenen Zeitpunkten ausführen und jeweils den Controllerpfad prüfen. Ein Messwert vom externen Testlaufwerk und einer von der internen SSD bilden trotz gleicher JSON-Felder kein gültiges Paar.

## Mit dem Systemprotokoll abgleichen

Im Zeitfenster nach Neustarts und NVMe-Zeitüberschreitungen suchen. Einträge im Fehlerprotokoll können auch Befehlsfehler betreffen. Wichtige Dateien gegen bekannte Prüfsummen prüfen. Nach einem regulären Herunterfahren einen neuen Ausgangswert festhalten.

![Tragbares Sige7-NAS aus der ArmSoMNAS-Fallstudie](/assets/armsomnas-case/compact-desktop.webp)

## Technische Quellen und weiterführende Lektüre

- [ArmSoM Docs · Sige7](https://docs.armsom.org/armsom-sige7)
- [nvme-cli · nvme-smart-log](https://github.com/linux-nvme/nvme-cli/blob/master/Documentation/nvme-smart-log.txt)
- [libnvme · SMART / Health Information](https://github.com/linux-nvme/libnvme/blob/master/doc/rst/types.rst)
- [ArmSoM Sige7: Community-Tests und praktische RK3588-Projekte](/de/articles/armsom-sige7-community-linux-projects/)
