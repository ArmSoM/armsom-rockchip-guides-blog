---
title: Gilt die Freigabe einer 64-GB-eMMC für den RK3576 auch beim RK3572?
description: Zwei eMMC-5.1-Bausteine mit 64 GB im 11,5 × 13 mm großen Gehäuse zeigen gegenläufige Testergebnisse. So prüfen Sie Bestellnummer, Linux-Muster und Imagegröße.
excerpt: Zwei eMMC-5.1-Bausteine mit 64 GB im 11,5 × 13 mm großen Gehäuse zeigen gegenläufige Testergebnisse. So prüfen Sie Bestellnummer, Linux-Muster und Imagegröße.
translation_key: rk3576-rk3572-emmc-alternate-qualification
slug: rk3576-rk3572-emmc-alternate-qualification
lang: de
date: '2026-12-30'
author: ArmSoM Editorial
category: storage
products:
- CM5
tags:
- RK3576
- RK3572
- eMMC
- AVL
- Linux
- BOM
image: /assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp
social_image: /assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp
social_image_alt: HIKSEMI trägt beim RK3576 den Status T/A und beim RK3572 S/A. Beim Baustein von GRSILICAN ist die Zuordnung umgekehrt.
---

**Nein. Prüfen Sie beim Wechsel vom RK3576 zum RK3572 die vollständige Bestellnummer in der Spalte RK3572.** Wechselt der Eintrag von T/A auf S/A, steht vor dem Serienstart noch der Kompatibilitätstest für die neue Plattform aus. Ein erfolgreicher Start eines Musters reicht dafür nicht aus.

Die [Hardwaredokumentation](https://docs.armsom.org/armsom-cm5) des [ArmSoM CM5](https://www.armsom.org/cm5) nennt eine Variante mit RK3576 und 64 GB eMMC auf dem Modul. Wenn Sie bestückte Module beziehen, klären Sie Bauteiländerungen anhand der Modulnummer, Platinenrevision und Charge mit dem Lieferanten. Hier prüfen wir die Stückliste (BOM) einer kundenspezifischen RK3572-Platine anhand der Unterlagen eines RK3576-Projekts. Die beiden Bausteine sind Auswahlbeispiele und geben keine Auskunft über die tatsächliche Bestückung des CM5. Am Modul sind keine Lötarbeiten erforderlich.

## Warum brauchen zwei Bausteine mit gleichen Daten getrennte Freigaben?

Auf Seite 19 der Rockchip-Freigabeliste (AVL) stehen in zwei aufeinanderfolgenden Zeilen 64 GB, 3D TLC, eMMC 5.1 und 11,5 × 13 mm Gehäusegröße. Übernehmen Sie die vollständige Bestellnummer einschließlich aller Suffixe aus dem Angebot in das Prüfprotokoll.

- **A** steht für HIKSEMI `HSEMSDY9S2B64G`.
- **B** steht für GRSILICAN `SCEMMC064GYW96`.

| Teil | RK3576 | RK3572 |
|---|---|---|
| A | T/A | S/A |
| B | S/A | T/A |

![HIKSEMI trägt beim RK3576 den Status T/A und beim RK3572 S/A. Beim Baustein von GRSILICAN ist die Zuordnung umgekehrt.](/assets/fae-engineering-20261230/rk3576-rk3572-emmc-alternate-qualification-en.webp)

*Suchen Sie die vollständige Bestellnummer und lesen Sie die Spalte des Ziel-SoC. Nennkapazität, Schnittstellenversion und Gehäusemaße stimmen in beiden Beispielen überein.*

**T/A** kennzeichnet laut Seite 2 einen auf der Plattform vollständig geprüften und für die Serie geeigneten Baustein. Bei **S/A** haben die Muster den Zuverlässigkeitstest bestanden. Die Plattformkompatibilität muss noch geprüft werden. Für laufende Serienproduktion gibt es die eigene Markierung **√**. Aus S/A allein lässt sich kein fehlgeschlagener Test ableiten.

Soll A weiterverwendet werden, legen Sie fest, wer den Kompatibilitätsbericht für RK3572 beschafft. Erfassen Sie Platinenrevision und Boot-Firmware des Tests. Bei engem Zeitplan bietet sich B für den ersten Versuch auf der Zielplatine an. Prüfen Sie bei beiden Kandidaten Ballbelegung, Versorgung und Timing. Vergleichen Sie die [eMMC-Versorgung und Leiterbahnführung beim RK3576](/de/articles/rk3576-emmc-hardware-design/) mit dem [Speicher- und Bootkonzept für RK3572](/de/articles/rk3572-storage-boot-design/) und halten Sie die Änderungen fest.

## Welches Laufwerk lesen Sie auf der Musterplatine aus?

Die folgenden Lesezugriffe setzen Linux 6.1 mit sysfs, Bash, util-linux und GNU coreutils voraus. Ermitteln Sie mit [lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html) die Blockgeräte und mit [findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html) die Quelle des aktuellen Root-Dateisystems.

```bash
uname -r
lsblk -b -o NAME,TYPE,SIZE,MOUNTPOINT
findmnt -n -o SOURCE --target /
```

Liegt das Root-Dateisystem auf einer SD-Karte, einer NVMe-SSD oder einem virtuellen Blockgerät, vermerken Sie das gesondert. Der Einhängepunkt `/` zeigt die aktuelle Quelle des Root-Dateisystems. Woher der Bootloader geladen wurde, prüfen Sie zusätzlich im seriellen Startprotokoll. Die eMMC muss nicht `mmcblk0` heißen.

```bash
for dev in /sys/block/mmcblk*; do
    id=${dev##*/mmcblk}
    case "$id" in ''|*[!0-9]*) continue ;; esac
    card="$dev/device"
    [ "$(cat "$card/type" 2>/dev/null)" = MMC ] || continue
    printf '%s\n' "${dev##*/}"
    for key in name manfid oemid; do
        value=$(cat "$card/$key" 2>/dev/null) || value='?'
        printf '  %s=%s\n' "$key" "$value"
    done
done
```

Die Schleife akzeptiert nur Gerätenamen aus `mmcblk` und Ziffern und überspringt SD, Partitionen, `boot0`, `boot1` und `rpmb`. Laut [Linux-Dokumentation der MMC-Attribute](https://docs.kernel.org/6.1/driver-api/mmc/mmc-dev-attrs.html) stehen `name`, `manfid` und `oemid` für Produktname, Herstellerkennung und OEM-Kennung. Archivieren Sie diese zusammen mit Platinenrevision, Charge und Startprotokoll. Ermitteln Sie die vollständige Bestellnummer anhand des Lieferetiketts und der Bestückungsdaten. Die Kurzbezeichnung allein reicht zur sicheren Unterscheidung von A und B nicht aus.

Bleibt die Ausgabe leer, prüfen Sie die MMC-Geräte in `lsblk` und die Leserechte für `device/type`. Ein Fragezeichen weist auf ein nicht lesbares Attribut hin. Klären Sie solche Lücken vor der Bewertung des Ersatzteils.

## Warum passt ein 64-GB-Abbild nicht immer auf eine 64-GB-eMMC?

Die folgenden Zahlen sind frei gewählt und beziehen sich weder auf A noch auf B. Verwenden Sie ein **unkomprimiertes, bytegenaues Abbild des gesamten Datenträgers für die Zielplatine**. Ermitteln Sie die Dateilänge auf dem Host mit `stat -c %s board.img`. Lesen Sie auf der Platine den Wert SIZE des eMMC-Hauptgeräts aus `lsblk -b` ab. Partitionsgröße, freier Speicherplatz und Archivgröße sind dafür ungeeignet.

Das erste Argument ist die Abbildgröße, das zweite die Gerätegröße, jeweils in Bytes. Dieses Beispiel für Python 3 führt nur die Berechnung aus.

```bash
python3 - 62914560000 62537072640 <<'PY'
import sys
image, target = map(int, sys.argv[1:])
if min(image, target) <= 0:
    raise SystemExit("Check both sizes")
gap = target - image
print(f"{gap:+d} bytes ({gap / 2**20:+.2f} MiB)")
print("TOO LARGE" if gap < 0 else "SIZE ONLY: OK")
PY
```

```text
-377487360 bytes (-360.00 MiB)
TOO LARGE
```

Im Benutzerbereich fehlen **360 MiB**. Auch freie Blöcke des Quelldateisystems zählen bei einer bytegenauen Kopie mit. Erstellen Sie Partitionierung und Abbild für das kleinste Zielgerät neu und prüfen Sie das Ende der letzten Partition sowie die Position der Sicherungskopie der GPT. Schneiden Sie das Abbild nicht ab. Ein Wert ab null bestätigt nur die passende Länge. Die Bootfähigkeit ist separat zu prüfen. Bei Sparse-Images und Update-Paketen zählen die Schreibbereiche der einzelnen Partitionen nach dem Entpacken.

## Welche Nachweise braucht die Vorserie?

1. **Vergleichsaufbau.** Verwenden Sie dieselbe Zielplatinenrevision, Boot-Firmware, denselben Kernel, Gerätebaum und dasselbe Abbild. Halten Sie ein Muster mit freigegebenem Baustein als Referenz bereit. Erfassen Sie Bestellnummern, Chargen, Größe des Benutzerbereichs und ausgehandelten Busmodus.
2. **Fehlerzeitpunkt.** Bei sporadischer Nichterkennung nach einem Kaltstart prüfen Sie Spannungsreihenfolge, Reset und Geräteerkennung im Bootloader. Treten Zeitüberschreitungen oder CRC-Fehler erst unter Linux auf, vergleichen Sie Busmodus und Last und prüfen Sie Versorgung und Signale. [Lebensdauerdaten aus EXT_CSD](/de/articles/emmc-ext-csd-life-estimate-bands/) beschreiben den Verschleiß. Sie belegen keine Plattformkompatibilität.
3. **Abnahmekriterien.** Legen Sie Stichprobengröße, Temperaturbereich, Anzahl der Kalt- und Warmstarts, Last und Datenprüfung fest. Alle geplanten Starts müssen gelingen und alle Datenvergleiche übereinstimmen. Keine Zeitüberschreitung und kein CRC-Fehler darf ungeklärt bleiben. Legen Sie bei S/A den Kompatibilitätsbericht für die Zielplattform bei. Dokumentieren Sie die freigebende Person und die betroffenen Chargen.

## Welcher Stand der Liste gilt für das Beispiel?

Quelle — *Rockchip EMMC Approved Vendor List*, Ver 1.98 (2026-08-28). Seite 1 enthält Stand und Datum, Seite 2 die Legende. Seite 7 dokumentiert die Aufnahme des RK3572 in Version 1.95. Seite 19 enthält beide Einträge. Fehlt in einer älteren Liste die Plattformspalte, ziehen Sie eine neuere Ausgabe heran. Die fehlende Spalte belegt keine Inkompatibilität. Für diesen Beitrag wurden keine Hardwaretests der beiden Bausteine durchgeführt. Prüfen Sie vor dem Einkauf die aktuelle Liste und die Projektberichte.
