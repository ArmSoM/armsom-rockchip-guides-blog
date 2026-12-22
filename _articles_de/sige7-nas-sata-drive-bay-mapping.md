---
title: Sige7-NAS meldet Lesefehler auf /dev/sdb. Welcher SATA-Schacht ist betroffen?
description: Mit WWN, Seriennummer und ID_PATH lassen sich SATA-Laufwerke am ArmSoM Sige7 auch nach einem Neustart dem richtigen Einschub zuordnen. Zwei Bestandslisten zeigen, was sich geändert hat.
excerpt: Mit WWN, Seriennummer und ID_PATH lassen sich SATA-Laufwerke am ArmSoM Sige7 auch nach einem Neustart dem richtigen Einschub zuordnen. Zwei Bestandslisten zeigen, was sich geändert hat.
translation_key: sige7-nas-sata-drive-bay-mapping
slug: sige7-nas-sata-drive-bay-mapping
lang: de
date: '2026-12-22'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- RK3588
- NAS
- Linux
- PCIe
- SATA
- udev
image: /assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp
social_image: /assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp
social_image_alt: In Schacht 03 des Sige7-NAS mit vier Einschüben bleiben WWN W7 und Pfad P2 beim Neustart gleich, der Gerätename wechselt von sdb zu sdc
---

Letzte Nacht meldete die Überwachung Lesefehler auf `/dev/sdb`. Inzwischen ist das NAS neu gestartet. **Suchen Sie die WWN oder eindeutige Seriennummer zum Zeitpunkt der Meldung heraus. Gleichen Sie dann den aktuellen Anschlusspfad mit dem Belegungsplan ab.** Liegt nur der alte Gerätename vor, warten Sie mit dem Austausch. Hinter `/dev/sdb` kann heute ein anderer Datenträger stehen.

Als Beispiel dient der [ArmSoM Sige7](https://www.armsom.org/sige7) mit RK3588. Laut [Board-Dokumentation](https://docs.armsom.org/armsom-sige7) stellt der M.2-Steckplatz mit Key M PCIe 3.0 ×4 bereit. Vorausgesetzt sind ein separat geprüfter PCIe-SATA-Controller samt Treiber, passende Kabel und eine geprüfte Stromversorgung der Laufwerke. Ein passives Kabel kann die Protokolle nicht umsetzen. Das Beispiel benötigt Linux mit systemd-udev, util-linux und Python ab 3.8. Der Controller muss die einzelnen Laufwerke sichtbar machen.

## 1. Laufwerk und Schacht getrennt erfassen

Rockchip beschreibt SATA-Chips an mehreren PCIe-Controllern. Bei paralleler Initialisierung kann sich die Reihenfolge ändern, in der die Controller bereit sind. Dadurch bekommen mitunter ganze Laufwerksgruppen andere Namen. Ein Belegungsplan lohnt sich auch bei einer einzelnen Karte. Ein neuer Gerätename allein belegt keinen Controllerfehler.

![In Schacht 03 des Sige7-NAS mit vier Einschüben bleiben WWN W7 und Pfad P2 beim Neustart gleich, der Gerätename wechselt von sdb zu sdc](/assets/fae-engineering-20261222/sige7-nas-sata-drive-bay-mapping-en.webp)

*W7 und P2 sind hier abgekürzt. Die 03 steht am Gehäuse. Erst die Prüfung der Verkabelung ordnet diesem Schacht den Pfad P2 zu.*

Prüfen Sie vor dem Aufbau des Arrays jeden Schacht mit einem Reservelaufwerk mit gut lesbarer Seriennummer. Fahren Sie das System vor jedem Umsetzen herunter und trennen Sie die Stromversorgung. Beschriften Sie den Einschub und beide Kabelenden mit der Schachtnummer. Halten Sie nach dem Einbau der endgültigen Laufwerke die vollständigen Seriennummern, WWNs, Pfade und Schachtnummern zusammen mit einem Foto der Verkabelung auf einem anderen Rechner fest.

- **Welches Laufwerk?** Prüfen Sie `ID_WWN` und die Verknüpfung unter `/dev/disk/by-id/`. Fehlt die WWN, muss `ID_SERIAL_SHORT` eindeutig sein und mit dem Aufdruck übereinstimmen. Beim Klonen eines Dateisystems kann dessen UUID mitkopiert werden.
- **Welcher Anschluss?** Prüfen Sie `ID_PATH` und `/dev/disk/by-path/` nach jedem Wechsel von Steckplatz, Karte oder Kabel. Vertauschte Kabelenden am Gehäuse können die Schachtbelegung ändern, obwohl die Pfade gleich bleiben.

## 2. Pro Systemstart eine Bestandsliste auslesen

Warten Sie, bis alle erwarteten Laufwerke Strom haben und erkannt wurden. Ersetzen Sie `sdb` durch den aktuellen Namen des ganzen Laufwerks. Die Befehle listen Geräte auf, zeigen udev-Eigenschaften und führen über sysfs zum übergeordneten Controller.

```bash
udevadm settle && lsblk -d -o NAME,TYPE,SIZE,MODEL,SERIAL,WWN,TRAN
udevadm info --query=property --name=/dev/sdb
readlink -f /sys/class/block/sdb
```

`udevadm settle` wartet, bis die aktuelle Ereigniswarteschlange leer ist. Weitere Laufwerke können später erscheinen. Speichern Sie das Skript als `bays.py`. Es erfasst ganze Laufwerke nach dem Muster `sdX`, überspringt also Partitionen und NVMe. Auch USB- und SAS-Geräte können auftauchen. Wählen Sie bei der Auswertung die passenden Controllerpfade aus. Zeigt ein Hardware-RAID nur logische Volumes, benötigen Sie die Schachtliste des Controllers.

```python
from datetime import datetime, timezone
from pathlib import Path
import re
import subprocess

subprocess.run(["udevadm", "settle"], check=True)
boot = Path("/proc/sys/kernel/random/boot_id").read_text().strip()
stamp = datetime.now(timezone.utc).isoformat()
rows = []
for node in Path("/sys/class/block").glob("sd*"):
    if not re.fullmatch(r"sd[a-z]+", node.name):
        continue
    dev = "/dev/" + node.name
    raw = subprocess.check_output(
        ["udevadm", "info", "--query=property", "--name=" + dev],
        text=True
    )
    props = dict(s.split("=", 1) for s in raw.splitlines() if "=" in s)
    keys = ("ID_PATH", "ID_WWN", "ID_SERIAL_SHORT")
    rows.append([props.get(k) or "-" for k in keys] + [dev])

if not rows:
    raise SystemExit("No sd disks found")
print("#", stamp, boot)
print("PATH", "WWN", "SERIAL", "DEVICE", sep="\t")
for row in sorted(rows):
    print(*row, sep="\t")
```

Verwenden Sie neue Dateinamen in einem vertrauenswürdigen Verzeichnis. Sichern Sie die erste Liste außerhalb des NAS. In der ersten Zeile stehen die UTC-Zeit und die Boot-ID für den Abgleich mit der Meldung.

```bash
python3 bays.py > boot-A.tsv && cat boot-A.tsv
```

Lassen Sie die Verkabelung beim nächsten geplanten Neustart unverändert. Erfassen Sie den Bestand erneut, sobald alle Laufwerke bereit sind. Werden währenddessen Geräte angeschlossen oder getrennt oder schlägt ein Befehl fehl, verwerfen Sie die Aufnahme.

```bash
python3 bays.py > boot-B.tsv && diff -u boot-A.tsv boot-B.tsv
```

Die erste Zeile unterscheidet sich bei beiden Aufnahmen. Der Rückgabewert 1 von `diff` bedeutet, dass Unterschiede vorliegen. Vergleichen Sie die Datenzeilen. Ein Strich steht für einen fehlenden Wert und eignet sich nicht zum Abgleich.

## 3. Was hat sich seit der Meldung geändert?

Nehmen wir an, zum Fehlerzeitpunkt war `03 / P2 / W7 / sdb` verzeichnet. Suchen Sie zuerst W7 und prüfen Sie anschließend, welches Laufwerk jetzt an P2 hängt.

| Aktueller Befund | Nächster Schritt |
|---|---|
| W7 an P2, jetzt sdc | Bei unveränderter Verkabelung und eindeutiger Kennung den Fehlerverlauf für Schacht 03 prüfen. Der Namenswechsel behebt keinen Lesefehler. |
| W7 an P4 | Änderungen an Kabeln und Controller nachvollziehen und die Anschlüsse erneut den Schächten zuordnen. |
| W9 an P2 | Austauschprotokoll prüfen und W7 auf allen Pfaden suchen. |
| W7 fehlt oder Kennungen kommen mehrfach vor | Austausch aussetzen. Stromversorgung, Verbindung, Weitergabe der Kennungen und Aufdrucke prüfen. |

Auch wenn vier Laufwerke sichtbar sind, kann ein ursprüngliches Mitglied fehlen. Aus W1, W3, W5, W7 wurde W1, W3, W5, W9. Zieht man die neue Menge von der alten ab, bleibt W7. Umgekehrt fällt W9 auf. Die Anzahl allein verrät beides nicht.

## 4. Letzte Prüfung vor dem Ausbau

Ordnen Sie Zeitstempel und Boot-ID dem damaligen Gerätenamen zu. Eine unterbrochene Verbindung kann auch während des laufenden Betriebs eine neue Zuordnung auslösen. Lassen Sie WWN, Seriennummer und Pfad mit jeder Meldung speichern. Gleichen Sie Beschriftung, Wartungsprotokoll und aktuellen Pfad ab. Ist das Laufwerk offline, ziehen Sie zusätzlich die Mitgliedsliste des Arrays und die Beschriftung des Einschubs heran.

Prüfen Sie vor dem Ausbau Datensicherung, Redundanz und laufende Wiederherstellungen. Folgen Sie dem Wartungsablauf der Speicherlösung. Ist der Austausch im Betrieb nicht für die gesamte Verbindung freigegeben, fahren Sie das System herunter und trennen Sie die Stromversorgung.

## 5. Quellen und weiterführende Hinweise

- Rockchip, *Rockchip Linux PCIe Trouble Shooting Guide*, RK-KF-YF-C63, V1.0.0 (2026-03-05), §2.6.1, S. 50–51. Die Anleitung behandelt die Erkennungsreihenfolge. Belegungsplan und Skript sind Beispiele für diesen Beitrag.
- Linux-Handbücher zu [lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html) und [udevadm](https://man7.org/linux/man-pages/man8/udevadm.8.html).
- [Rockchip PCIe und Fehlersuche](/de/articles/107-rockchip-pcie/) · [Verkabelung eines Sige7-NAS mit zwei Laufwerken](/de/articles/pi5-sige7-nas-wiring/).
