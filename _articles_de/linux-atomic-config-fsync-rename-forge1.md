---
title: Linux startet mit leerer Konfiguration. Einstellungen auf Forge1 speichern
description: Bindet ein Forge1-Gateway die Datenpartition ein, liest aber eine leere Datei, prüfen Sie das Kürzen beim Öffnen. Nach der Dateisystemwiederherstellung kann ein Schreibvorgang unvollständig sein.
excerpt: Bindet ein Forge1-Gateway die Datenpartition ein, liest aber eine leere Datei, prüfen Sie das Kürzen beim Öffnen. Nach der Dateisystemwiederherstellung kann ein Schreibvorgang unvollständig sein.
translation_key: linux-atomic-config-fsync-rename-forge1
slug: linux-atomic-config-fsync-rename-forge1
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Forge1
tags:
- Forge1
- Linux
- fsync
image: /assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp
social_image: /assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp
social_image_alt: Dateisynchronisation, Namenswechsel und Verzeichnissynchronisation wirken getrennt.
---

## Einhängen und Inhalt getrennt prüfen

Sichern Sie an einer Testkopie Schreibergebnisse, Bootprotokoll und Dateigröße. Liegt der Pfad auf dauerhaftem Speicher, in einem temporären Dateisystem oder einer beim Start geleerten Schicht? Bei E/A-Fehlern zuerst Daten sichern.

## Die alte Datei erhalten

Das Python-Beispiel nutzt eine Demodatei im Arbeitsverzeichnis. Ein Schreiber erzeugt daneben eine temporäre Datei, leert den Anwendungspuffer und synchronisiert den Dateideskriptor. Dann ersetzt er den Namen im selben Dateisystem atomar und synchronisiert vor der Erfolgsmeldung das übergeordnete Verzeichnis.

```python
import json
import os
from pathlib import Path
from tempfile import NamedTemporaryFile

def save_config(target, settings):
    tmp = None
    try:
        with NamedTemporaryFile(
            mode="w", encoding="utf-8", dir=target.parent, delete=False
        ) as f:
            tmp = Path(f.name)
            json.dump(settings, f, ensure_ascii=False, allow_nan=False)
            f.flush()
            os.fsync(f.fileno())
        os.replace(tmp, target)
        tmp = None
        fd = os.open(target.parent, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    finally:
        if tmp is not None:
            tmp.unlink(missing_ok=True)

save_config(Path("demo-settings.json"), {"revision": 2})
```

![Dateisynchronisation, Namenswechsel und Verzeichnissynchronisation wirken getrennt.](/assets/fae-engineering-20261214/linux-atomic-config-fsync-rename-forge1-en.webp)

*Dateisynchronisation, Namenswechsel und Verzeichnissynchronisation wirken getrennt.*

## Drei Zeitpunkte prüfen

Stoppen Sie den Prozess im Testverzeichnis vor dem Ersetzen und lesen Sie die alte Datei. Öffnen Sie nach dem Ersetzen die Datei erneut und prüfen Sie die Version. Schlägt die Verzeichnissynchronisation fehl, kann der Name bereits gewechselt haben. Melden Sie den Fehler und prüfen Sie den Zustand. Ein Prozessabbruch simuliert keinen Stromausfall.

Ändern Sie die Version von 2 auf 3, während ein Prozess die alte Datei offen hält. Er kann noch 2 lesen, während ein neues Öffnen 3 liefert. Lassen Sie Dienste beim Neuladen die Datei erneut öffnen und prüfen.

**Direkt für Systemdateien geeignet?**

Beachten Sie Rechte der temporären Datei, Eigentümer, Labels, parallele Schreiber und offene Leser. Testen Sie Stromausfälle auf wiederherstellbaren Medien.

## Quellen und weiterführende Artikel

- Rockchip 文件系统 FAQ V1.2.0 · RK-PC-YF-025 · S. 4–6, 8–10
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 Hardwaredokumentation](https://docs.armsom.org/armsom-forge1)
- [Rockchip-Schutz bei plötzlichem Stromausfall: eMMC/UFS, PMIC-Schwellen und Reset](/de/articles/098-rockchip-power-loss-protection/)
- [fsync(2)](https://manpages.debian.org/trixie/manpages-dev/fsync.2.en.html)
- [rename(2)](https://manpages.debian.org/trixie/manpages-dev/rename.2.en.html)
