---
title: Ein Armbian-Image vor dem Flashen eines ArmSoM-Boards prüfen
description: Den komprimierten Download anhand der Prüfsumme und des Signaturschlüssels verifizieren.
excerpt: Den komprimierten Download anhand der Prüfsumme und des Signaturschlüssels verifizieren.
translation_key: armbian-image-sha-signature-before-flashing
slug: armbian-image-sha-signature-before-flashing
lang: de
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- Armbian
- SHA-256
- OpenPGP
image: /assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp
social_image: /assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp
social_image_alt: Dasselbe komprimierte Image wird anhand von Hashwert und separater Signatur geprüft
---

## Die richtige Datei auswählen

Auf der Armbian-Seite Boardmodell, Kernelzweig und Release festlegen. Die zugehörigen Dateien .img.xz, .sha und .asc zusammen ablegen. Steht im Manifest das komprimierte Image, müssen genau diese Bytes geprüft werden. Nach dem Entpacken ergibt sich ein anderer Hashwert.

## Beide Ergebnisse lesen

Im Linux-Beispiel den tatsächlichen Dateinamen einsetzen. Das Prüfprogramm liest den Namen aus dem Manifest. GnuPG prüft die Signatur mit dem öffentlichen Schlüssel. Den vollständigen Fingerabdruck mit der offiziellen Armbian-Anleitung abgleichen. Eine Prüfsumme vom selben unbekannten Spiegel belegt die Herkunft allein nicht.

```bash
image='Armbian_EXAMPLE.img.xz'
sha256sum -c "$image.sha"
gpg --verify "$image.asc" "$image"
```

![Dasselbe komprimierte Image wird anhand von Hashwert und separater Signatur geprüft](/assets/engineering-notes-c-20261208/armbian-image-sha-signature-before-flashing-en.webp)

## Abweichungen untersuchen

Bei einer fehlenden Datei zuerst Name, Arbeitsverzeichnis und Release prüfen. Weicht bei richtigem Namen der Hashwert ab, das Release erneut laden. Dateiname, Hash, Fingerabdruck und Datum dokumentieren. Die Kontrolle nach dem Schreiben prüft anschließend den Datenträger.

Stimmt die Prüfsumme, meldet GnuPG aber `No public key`, ist die Herkunft noch offen. Den Signaturschlüssel über den dokumentierten Weg beziehen, den Fingerabdruck abgleichen und dieselbe komprimierte Datei erneut prüfen.

## Quellen und weiterführende Lektüre

- [Armbian · Choosing an image](https://docs.armbian.com/getting-started/choosing-an-image/)
- [GnuPG · Verifying signatures](https://gnupg.org/documentation/manuals/gnupg24/gpg.1.html)
- [ArmSoM × Armbian: vom passenden Image zum ersten Linux-Projekt](/de/articles/armsom-armbian-getting-started/)
