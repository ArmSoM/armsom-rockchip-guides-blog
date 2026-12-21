---
title: "Wo liegt das laufende Armbian-System auf dem ArmSoM Sige5?"
description: "Das eingehängte Root-Dateisystem bis zu microSD, eMMC oder NVMe verfolgen und den Start ohne SD-Karte gesondert prüfen."
excerpt: "Das eingehängte Root-Dateisystem bis zu microSD, eMMC oder NVMe verfolgen und den Start ohne SD-Karte gesondert prüfen."
translation_key: "sige5-identify-root-filesystem"
slug: "sige5-identify-root-filesystem"
lang: "de"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: ["Sige5"]
tags: ["Armbian", "Sige5", "eMMC", "NVMe"]
image: "/assets/rk3576/sige5.webp"
social_image: "/assets/rk3576/sige5.webp"
social_image_alt: "Einplatinencomputer ArmSoM Sige5"
---

Sie stecken eine frisch beschriebene microSD-Karte in den Sige5, schalten ihn ein und sehen Ihre alten Anwendungen. Prüfen Sie zuerst, welches Gerät unter `/` eingehängt ist. Dass der Dateimanager die Karte oder eine SSD anzeigt, belegt nur, dass Linux sie erkennt.


![Einplatinencomputer ArmSoM Sige5](/assets/rk3576/sige5.webp)

## Das Root-Dateisystem zum Datenträger zurückverfolgen

```bash
findmnt -no SOURCE,FSTYPE,OPTIONS /
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS,MODEL,UUID,PARTUUID
cat /proc/cmdline
```

Lesen Sie die erste Ausgabe und suchen Sie die angezeigte Partition im Gerätebaum des zweiten Befehls. Bei `/dev/nvme0n1p2` liegt das Root-Dateisystem auf dem betreffenden NVMe-Laufwerk. Bei `mmcblk0p2` klären Sie zuerst, welches Gerät bei diesem Start `mmcblk0` heißt. Die Nummerierung hängt von Kernel und Erkennungsreihenfolge ab. Verfolgen Sie bei Verschlüsselung oder LVM die Zuordnung bis zum physischen Laufwerk. Steht dort `overlay`, prüfen Sie, ob die Shell in einem Container läuft.

## SD-Karte und eMMC unterscheiden

```bash
for dev in /sys/block/mmcblk[0-9]*; do
  [ -r "$dev/device/type" ] || continue
  printf '%s  ' "${dev##*/}"
  cat "$dev/device/type"
done
```

Suchen Sie nach `SD` oder `MMC` und gleichen Sie Gerätename, Kapazität und Bestückung mit der eingehängten Partition ab. Beim Klonen eines ganzen Datenträgers können UUID und PARTUUID doppelt vorkommen. Verweist die Kernel-Kommandozeile auf eine solche Kennung, kontrollieren Sie das tatsächlich eingehängte Gerät.

## Den gewünschten Betriebsfall nachweisen

Sollen nur Anwendungsdaten auf der SSD liegen, führen Sie `findmnt -T /var/lib` mit dem tatsächlichen Datenverzeichnis aus. Für den Nachweis eines Starts ohne SD-Karte halten Sie eine funktionierende Rettungskarte bereit, fahren das System herunter, nehmen die Karte heraus und starten mit demselben Netzteil kalt. Speichern Sie das serielle Startprotokoll und wiederholen Sie die drei Befehle. Der Ort des Root-Dateisystems und die Fähigkeit zum eigenständigen Start sind zwei getrennte Prüfergebnisse. [Sige5-Hardwarehandbuch](https://docs.armsom.org/armsom-sige5) · [Einstieg in Armbian](https://docs.armbian.com/User-Guide_Getting-Started/)
