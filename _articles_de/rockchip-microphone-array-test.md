---
title: 'ArmSoM-Mikrofonarrays testen: Lautsprecher, Kanalkonsistenz und Sprachfunktionen'
description: 'Rockchip-Mikrofonarrays auf Clipping, THD, SNR, Abdichtung, Kanalkonsistenz und Echo prüfen: neun Abbildungen, zwölf Abnahmepunkte und Hinweise für P2 Pro.'
excerpt: 'Rockchip-Mikrofonarrays auf Clipping, THD, SNR, Abdichtung, Kanalkonsistenz und Echo prüfen: neun Abbildungen, zwölf Abnahmepunkte und Hinweise für P2 Pro.'
translation_key: rockchip-microphone-array-test
slug: rockchip-microphone-array-test
lang: de
author: ArmSoM Editorial · Rockchip source documentation
category: media
products: []
reference_products:
- P2pro
tags:
- ArmSoM
- Rockchip
- Audio
- Microphone Array
- VQE
- RK3308
date: '2026-11-23'
last_modified_at: '2026-11-23'
image: /assets/microphone-array-test/figure-01.webp
---

Ton aufzunehmen ist erst der Anfang bei der Entwicklung eines Mikrofonarrays. Sprachterminals, Konferenzgeräte und Produkte mit Lautsprecher müssen weitere Fragen beantworten: Übersteuert die Aufnahme bei maximaler Wiedergabelautstärke? Stimmen Verstärkung und Verzögerung der Mikrofonkanäle überein? Entfernt die Verarbeitung das Wiedergabeecho, während die Sprache des Nutzers erhalten bleibt?

Dieser Leitfaden überträgt den vollständigen technischen Ablauf aus Rockchips Microphone Array Test Reference V1.1.0 (RK-KF-SF-002, 2025-05-08) in konkrete Prüfschritte. Er umfasst Umgebung, Lautsprecher, Mikrofone, Sprachfunktionen und Abnahmeprotokoll. Die Methode ist laut Quelle unabhängig von einer bestimmten Kernel-Version. Aufnahmekanäle, Treiber, Formate und Algorithmuskonfiguration müssen dennoch zum Projekt passen. Die Grenzwerte sind Referenzanforderungen der Quelle, die Abbildungen deren Beispiele; sie stellen keine von ArmSoM ausgeführten Hardwaremessungen dar.

## 1. Umgebung, Messgeräte und Audiodateien vorbereiten

### 1.1 Konstante Messbedingungen

Das lokale Hintergrundgeräusch muss unter **40 dB** liegen, die Nachhallzeit bei **200–500 ms**. Um das Prüfgerät dürfen sich keine Hindernisse befinden. Für THD und Signal-Rausch-Verhältnis ist, wie unten beschrieben, ein Halbfreifeldraum oder Vollfreifeldraum vorgesehen.

Für reproduzierbare Ergebnisse dokumentieren Sie Gerät und Hardwarestand, Mikrofontyp und Abstände, Gehäuse und Schallöffnungen, Firmware, Abtastrate, Bittiefe, Kanalzahl und Verstärkung. Halten Sie diese Bedingungen während einer Messreihe konstant. Speichern Sie unverarbeitete Mehrkanalaufnahmen und bei Funktionstests zusätzlich den Algorithmusausgang. Diese ergänzende Praxis hilft, Hardware- und Verarbeitungsfehler zu unterscheiden.

### 1.2 Messmittel

- Hochwertiger Lautsprecher: Die Quelle empfiehlt die Genelec-G-Serie als externe Schallquelle.
- Schallpegelmesser: Klasse 2 oder besser; gemessen wird an der Mikrofonposition.
- Adobe Audition: Analyse von Wellenformen, Spektren, RMS-Werten und Kanalverzögerungen.

Akustischer Schalldruckpegel und digitaler Pegel in dBFS sind unterschiedliche Größen. Eine A-Bewertung ist nur dort festgelegt, wo ausdrücklich **dBA** steht. Für die übrigen akustischen Grenzen bleibt die dB-Angabe der Quelle erhalten; dokumentieren Sie die tatsächlich verwendeten Geräteeinstellungen.

### 1.3 Testsignale

| Dateiname | Zweck |
| --- | --- |
| `swp_48k_16b.wav` | Sweep, THD, Frequenzgang, Übersteuerung und Amplitudenübereinstimmung |
| `white_noise.wav` | Abdichtung, Signal-Rausch-Verhältnis und Schalldruckprüfung |
| `Sine1k_48k_16b.wav` | 1-kHz-Sinus für Verzögerung und Phasenkonsistenz |
| `mute.wav` | Rauschpegel der Wiedergabereferenz bei stiller Wiedergabe |
| `human_voice_1_48k_2chan.wav` | Erstes Sprachsignal für Funktionstests |
| `human_voice_2_48k_2chan.wav` | Zweites Sprachsignal für Funktionstests |

Dies sind die Dateinamen aus der Quelle. Die WAV-Dateien sind nicht im PDF enthalten. Beschaffen Sie sie über das passende SDK oder den Support und prüfen Sie ihr Format. Die Namen sind keine Downloadlinks.

## 2. Lautsprechertests: den Aufnahmeweg vor Übersteuerung schützen

Bei einem Produkt ohne Wiedergabefunktion können die Lautsprechertests entfallen.

### 2.1 Maximale Leistung und Clipping

Bei maximaler Lautsprecherleistung dürfen die Mikrofondaten nicht clippen. Der Schalldruck an der Mikrofonposition darf **90 dB** nicht überschreiten.

1. Stellen Sie die Lautstärke auf **100%**, spielen Sie `swp_48k_16b.wav` ab und speichern Sie die Mikrofonaufnahme.
2. Prüfen Sie den gesamten Sweep in Audition auf abgeschnittene Spitzen in allen Frequenzbereichen.
3. Spielen Sie bei 100% Lautstärke `white_noise.wav` ab und bestätigen Sie höchstens 90 dB am Mikrofon.
4. Bei Clipping ermitteln Sie den Pegel, ab dem es auftritt, und reduzieren die Lautsprecherleistung bis zu einer unverzerrten Wellenform. Auch bei mehr als 90 dB ist die Leistung zu reduzieren und erneut zu messen.

[![Abbildung 1: übersteuerte Wellenform links und normale Wellenform rechts](/assets/microphone-array-test/figure-01.webp)](/assets/microphone-array-test/figure-01.webp)

*Abbildung 1: übersteuerte Wellenform links und normale Wellenform rechts*

Ein einzelner Prüfton oder eine reine Hörprobe kann eine frequenzabhängige Überlastung übersehen. Die Sweep-Abbildung zeigt die Amplitudenänderung bei verschiedenen Signalpegeln.

[![Abbildung 2: Sweep-Signale mit unterschiedlichen Pegeln](/assets/microphone-array-test/figure-02.webp)](/assets/microphone-array-test/figure-02.webp)

*Abbildung 2: Sweep-Signale mit unterschiedlichen Pegeln*

### 2.2 Gesamte harmonische Verzerrung THD

Die Quelle nennt für maximale Wiedergabelautstärke folgende Anforderungen:

| Prüffrequenz | THD-Anforderung |
| --- | --- |
| 100 Hz | Unter 10% |
| 200 Hz | Unter 6% |
| Ab 350 Hz | Unter 5% |

Bei mehr als 10% Verzerrung im Tieftonbereich empfiehlt die Quelle, eine Filterung tiefer Frequenzen zu erwägen. Prüfen Sie nach einer Änderung erneut Frequenzgang und Sprachqualität; eine niedrigere THD-Zahl allein reicht als Bewertung nicht aus.

Die Berechnung nutzt die RMS-Amplituden von Grundschwingung und Harmonischen:

```text
THD = sqrt(Σ(i=2…m) (Gi / G1)²)
THD(%) = THD × 100%
```

G1 ist die RMS-Amplitude der Grundschwingung, Gi die der Harmonischen i und m die höchste berücksichtigte Ordnung. Im Halbfreifeldraum oder Vollfreifeldraum spielt der Gerätelautsprecher den Sweep, ein externes Mikrofon zeichnet ihn auf. Bestimmen Sie Grundschwingung und Harmonische für jede Frequenz und berechnen Sie THD. Bei Überschreitung der Grenzen müssen Lautsprecher oder EQ angepasst und erneut geprüft werden.

Ohne professionelle Messtechnik lässt sich in Audition eine grobe Abschätzung über die ersten Harmonischen vornehmen. Das Quellenbeispiel verwendet **−30 dB** für die Grundschwingung, **−64 dB** für die zweite und **−46 dB** für die dritte Harmonische; weitere Harmonische werden vernachlässigt:

```text
THD = sqrt(10^((-64 − (-30))/10) + 10^((-46 − (-30))/10))
    = sqrt(10^-3.4 + 10^-1.6)
    ≈ 0.16 ≈ 16%
```

Das ist ein Rechenbeispiel und kein bestandener Test. Wiederholen Sie die Berechnung für mehrere Frequenzen und verbinden Sie die Werte zu einer THD-Kurve, um kritische Bereiche zu erkennen.

[![Abbildung 3: Spektrum und Harmonische eines Sweeps](/assets/microphone-array-test/figure-03.webp)](/assets/microphone-array-test/figure-03.webp)

*Abbildung 3: Spektrum und Harmonische eines Sweeps*

### 2.3 Rauschpegel der Wiedergabereferenz

Die Wiedergabereferenz ist das Referenzsignal für die Echokompensation. Prüfen Sie beide Betriebszustände getrennt:

- `mute.wav` wiedergeben und den Referenzkanal aufzeichnen: Rauschpegel unter **−65 dBFS**.
- Wiedergabe stoppen und erneut aufzeichnen: ebenfalls unter **−65 dBFS**.

Getrennte Ergebnisse verhindern, dass Störungen übersehen werden, die erst mit aktivem Wiedergabepfad auftreten.

## 3. Mikrofon-Grundtests: Clipping, SNR und Abdichtung

### 3.1 Interne und externe Schallquelle

Beim Sweep über den internen Lautsprecher mit maximaler Lautstärke darf die Mikrofonaufnahme nicht clippen; am Mikrofon dürfen höchstens 90 dB anliegen. Stellen Sie anschließend einen externen Lautsprecher **1 m** vor das Array. Bei höchstens 90 dB an der Mikrofonposition muss auch diese Aufnahme ohne Clipping bleiben.

Beide Schallwege sind zu testen, da interne und externe Quellen Gehäuse und Aufnahmepfad unterschiedlich anregen können.

### 3.2 Breitbandiges Signal-Rausch-Verhältnis

Dieser Test bewertet die Aufnahmebedingungen des Gesamtsystems. Sein Ergebnis ist nicht unmittelbar mit dem SNR eines Mikrofonbauteils im Datenblatt gleichzusetzen.

1. Spielen Sie im Halbfreifeldraum oder Vollfreifeldraum weißes Rauschen über den hochwertigen Lautsprecher ab.
2. Stellen Sie an der Mikrofonposition **63 dBA** ein und zeichnen Sie **10 s** auf.
3. Stoppen Sie die Quelle und zeichnen Sie weitere **10 s** auf.
4. Vergleichen Sie in Audition die Energie des aktiven und stillen Abschnitts. Die Quelle verlangt ein breitbandiges SNR **über 20 dB**.

[![Abbildung 4: SNR-Analyse von aktivem und stillem Abschnitt](/assets/microphone-array-test/figure-04.webp)](/assets/microphone-array-test/figure-04.webp)

*Abbildung 4: SNR-Analyse von aktivem und stillem Abschnitt*

### 3.3 Akustische Abdichtung und Dämpfung

Gemessen wird, wie stark das Empfangssignal beim Verschließen der Mikrofonöffnung sinkt. So lässt sich die akustische Abdichtung beurteilen.

1. Stellen Sie den externen Lautsprecher **1 m** vom Mikrofon entfernt auf und spielen Sie weißes Rauschen ab.
2. Stellen Sie an der Mikrofonposition ungefähr **80 dB** ein.
3. Verschließen Sie bei laufender Wiedergabe jede MIC-Öffnung nacheinander mit schwarzem Klebe- oder Gummidichtmaterial, jeweils ungefähr **10 s** lang.
4. Vergleichen Sie die RMS-Pegel vor und nach dem Verschließen. Die Quelle verlangt **mindestens 15 dB** Schalldämpfung.

Ordnen Sie jede Öffnung dem zugehörigen Aufnahmekanal zu. Das Verschließen des gesamten Gehäuses mit nur einem Gesamtergebnis ersetzt keine Prüfung der einzelnen Mikrofone.

[![Abbildung 5: Abdichtungsprüfung mit nacheinander verschlossenen Mikrofonöffnungen](/assets/microphone-array-test/figure-05.webp)](/assets/microphone-array-test/figure-05.webp)

*Abbildung 5: Abdichtungsprüfung mit nacheinander verschlossenen Mikrofonöffnungen*

## 4. Array-Konsistenz: Amplitude, Verzögerung und Kanalreihenfolge

### 4.1 Amplitude und Frequenzgang

Mikrofone, die dasselbe Signal empfangen, sollten ungefähr gleiche Amplituden liefern. Spielen Sie `swp_48k_16b.wav` mit **100%** Lautstärke ab und vergleichen Sie alle MIC-Kanäle gleichzeitig. Abbildung 6 zeigt ein nicht bestandenes Beispiel.

[![Abbildung 6: Beispiel einer nicht bestandenen Amplitudenprüfung](/assets/microphone-array-test/figure-06.webp)](/assets/microphone-array-test/figure-06.webp)

*Abbildung 6: Beispiel einer nicht bestandenen Amplitudenprüfung*

Bei Unterschieden in bestimmten Frequenzbändern messen Sie den Frequenzgang jedes Mikrofons. Die Quelle fordert Unterschiede innerhalb von **±1 dB**. Gemeint ist die Übereinstimmung zwischen den Kanälen; die Beispielkurve unten definiert keinen vollständigen Sollfrequenzgang für jedes Produkt.

[![Abbildung 7: beispielhafter Mikrofonfrequenzgang](/assets/microphone-array-test/figure-07.webp)](/assets/microphone-array-test/figure-07.webp)

*Abbildung 7: beispielhafter Mikrofonfrequenzgang*

### 4.2 Phasen- und Verzögerungskonsistenz

Unterschiedliche Einfallswinkel führen zu unterschiedlichen Ankunftszeiten an den Mikrofonen. Bei festen Positionen von Quelle und Array müssen die Verzögerungen zwischen den Kanälen stabil bleiben.

Die Quelle betrachtet ein lineares Array mit zwei Mikrofonen und **3.5 cm** Abstand. Der Winkel bezieht sich auf die Array-Achse:

| Einfallsrichtung | Erwartete Zeitdifferenz | Verzögerung bei 48 kHz |
| --- | --- | --- |
| 90°, gegenüber der Array-Mitte | Ungefähr 0 ms | Ungefähr 0 Samples |
| 0°, von der Seite | Ungefähr 0.103 ms | Ungefähr 5 Samples |

Positionieren Sie die Quelle jeweils **1 m** entfernt vor der Mitte beziehungsweise seitlich. Spielen Sie einen **1-kHz**-Sinus ab und berechnen Sie die Verzögerung zwischen den MIC-Kanälen. Abbildung 8 zeigt die Ablesemethode; ihre Markierung von **4 Abtastintervallen** ist ein eigenes Beispiel und ersetzt nicht die Geometriewerte der Tabelle.

[![Abbildung 8: Phasenkonsistenz und Wellenformverzögerung](/assets/microphone-array-test/figure-08.webp)](/assets/microphone-array-test/figure-08.webp)

*Abbildung 8: Phasenkonsistenz und Wellenformverzögerung*

### 4.3 Kanalreihenfolge

Für die physische Anordnung MIC 1, 2, 3, 4 von links nach rechts und die Referenzkanäle 5, 6 erlaubt die Quelle die vorwärts oder rückwärts geordnete MIC-Gruppe sowie die Referenzgruppe davor oder dahinter:

```text
[MIC1, MIC2, MIC3, MIC4, REF5, REF6]
[MIC4, MIC3, MIC2, MIC1, REF5, REF6]
[REF5, REF6, MIC1, MIC2, MIC3, MIC4]
[REF5, REF6, MIC4, MIC3, MIC2, MIC1]
```

Wählen und dokumentieren Sie eine Anordnung und stimmen Sie die Algorithmuskonfiguration darauf ab. Sechs vorhandene Kanäle allein genügen nicht: MIC und Wiedergabereferenz müssen unterschieden und die physische Mikrofonreihenfolge muss erhalten werden.

[![Abbildung 9: Reihenfolge der Referenz- und MIC-Kanäle](/assets/microphone-array-test/figure-09.png)](/assets/microphone-array-test/figure-09.png)

*Abbildung 9: Reihenfolge der Referenz- und MIC-Kanäle*

## 5. Funktionstests: Aufnahme, Ortung, Aktivierung und Gespräch

Beginnen Sie mit den Algorithmen erst nach den Lautsprecher- und Mikrofontests. Nutzen Sie `human_voice_1_48k_2chan.wav` und `human_voice_2_48k_2chan.wav`: Der externe Lautsprecher simuliert die lokale Person, der Gerätelautsprecher den entfernten Gesprächspartner.

### 5.1 Aufnahmebereich und AGC

Dieser Test bestimmt den nutzbaren Aufnahmebereich und die automatische Verstärkungsregelung. Der externe Lautsprecher spielt Sprache oder das vorgesehene Aktivierungssignal ab. Prüfen Sie bei den für das Produkt festgelegten Entfernungen, Pegeln und Winkeln, ob die Verarbeitung die gewünschte Sprachverstärkung liefert.

Diese Bedingungen werden durch die Produktanforderungen festgelegt; die Quelle nennt keine allgemeingültige Aufnahmereichweite. Wird Sprache innerhalb des vorgesehenen Bereichs unterdrückt oder nicht ausreichend verstärkt, passen Sie `agc` anhand der passenden Algorithmusdokumentation an. Stellen Sie Rockchip bei Supportanfragen die Rohaufnahmen bereit.

### 5.2 Schallquellenortung mit DOA

Wenn das Produkt Ortung benötigt, prüfen Sie diese gemeinsam mit der Sprachaufnahme. Spielen Sie Sprache oder ein Aktivierungssignal bei vorgegebenem Abstand, Pegel und Winkel ab und vergleichen Sie die ausgegebene Richtung mit der tatsächlichen Position.

Bei deutlich falscher Richtung prüfen Sie zunächst Mikrofonabmessungen, Abstände, Montage und Kanalzuordnung. Stimmt die Richtung grundsätzlich, aber nicht die Genauigkeit, optimieren Sie `DOA` anhand der entsprechenden Dokumentation. Die Quelle beschränkt diesen Test auf **mindestens zwei Mikrofone**. Bewahren Sie Rohdaten für die Diagnose auf.

### 5.3 Erkennung des Aktivierungsworts

Falls diese Funktion benötigt wird, spielt externer Lautsprecher eins das Aktivierungswort und Lautsprecher zwei ein Störsignal. Prüfen Sie die Erkennungsrate bei den geforderten Entfernungen, Pegeln und Winkeln. Beide Quellen dürfen nicht im selben Azimut stehen, da sonst die hier untersuchte räumliche Trennung entfällt.

Für die in der Quelle beschriebene Implementierung sieht dieses Verfahren keine einstellbaren Aktivierungsparameter vor; problematische Rohaufnahmen gehen an Rockchip. Diese Aussage betrifft diese Implementierung und nicht jedes Wake-Word-SDK.

### 5.4 Single-Talk und Double-Talk

Nach dem Aufnahmetest führen Sie diese drei Stufen in derselben Sitzung nacheinander durch:

| Stufe | Externer Lautsprecher | Gerätelautsprecher | Prüfziel |
| --- | --- | --- | --- |
| Nur lokale Sprache | Reines Sprachsignal eins | Stumm; Gerät nimmt nur auf | Erhalt und Verstärkung lokaler Sprache |
| Nur entfernter Gesprächspartner | Stumm | Reines Sprachsignal zwei | Beseitigung des Wiedergabeechos |
| Gleichzeitiges Sprechen | Sprachsignal eins | Gleichzeitig Sprachsignal zwei | Lokale Sprache erhalten und Echo unterdrücken |

Die Quelle priorisiert eine saubere Echokompensation bei Single-Talk und anschließend den größtmöglichen Erhalt der Sprache bei Double-Talk. Beseitigt werden soll das Echo der entfernten Wiedergabe, nicht die lokale Stimme. Bei unterdrückter Sprache oder unzureichender Verstärkung im vorgesehenen Bereich passen Sie `aes` gemäß Begleitdokumentation an und sichern Rohdaten zur Fehlersuche.

## 6. Wiederverwendbare Abnahmetabelle mit 12 Punkten

Die Tabelle übernimmt alle zwölf Prüfpunkte und die Signalzuordnung der Quelle. Ergebnisse bleiben bis zur Messung leer; anschließend tragen Sie PASS/FAIL ein. Eine Beispielabbildung oder ein nicht ausgeführter Test belegt kein Bestehen.

| Prüfpunkt | Testsignal | Ergebnis PASS/FAIL |
| --- | --- | --- |
| Leistungsprüfung | `swp_48k_16b.wav`<br>`white_noise.wav` |  |
| Lautsprecher-THD | `swp_48k_16b.wav` |  |
| Clipping der MIC-Kanäle | `swp_48k_16b.wav` |  |
| Signal-Rausch-Verhältnis | `white_noise.wav` |  |
| Akustische Abdichtung | `white_noise.wav` |  |
| Amplitudenübereinstimmung | `swp_48k_16b.wav` |  |
| Phasenkonsistenz | `Sine1k_48k_16b.wav` |  |
| Mikrofon-Kanalreihenfolge |  |  |
| Gleichanteil von MIC- und Referenzkanälen |  |  |
| Rauschpegel der Wiedergabereferenz |  |  |
| Störungen bei festen Frequenzen |  |  |
| Vibration, Resonanz und ungewöhnliche Geräusche des Geräts |  |  |

Gleichanteil, Störungen bei festen Frequenzen sowie Vibration, Resonanz und ungewöhnliche Geräusche stehen in der Originaltabelle ohne numerische Grenzwerte. Definieren Sie dafür Kriterien im Projektprüfplan. Beim Rauschen des Referenzkanals ist das Signalfeld im Original leer; führen Sie die zwei Zustände aus Abschnitt 2.3 aus: stille Wiedergabe und gestoppte Wiedergabe.

Erfassen Sie zusätzlich Bedingungen, Messwerte je Kanal, Aufnahmedateien, Fehlerbild, Änderungen und Wiederholungsprüfung. Die erwähnte Datei `需求模板语音算法rk3xxx_xx客户.xlsx` ist nicht im PDF enthalten; die editierbare Tabelle oben ist ein Ausgangspunkt für eigene Protokolle.

## 7. Umsetzung in einem ArmSoM-Projekt

ArmSoM P2 Pro basiert auf RK3308B-S. Die Dokumentation nennt MIC- und PDM/I2S-Anschlüsse am 40-Pin-Header; damit ist die Platine eine Referenzplattform für Audioaufnahmeprojekte. Prüfen Sie vor dem Array-Anschluss die [offizielle Pinbelegung](https://docs.armsom.org/armsom-p2pro), elektrischen Anforderungen und Aufnahmekonfiguration.

Teilen Sie die Entwicklung in drei Stufen: Aufnahme und Kanalzuordnung an der angeschlossenen Platine prüfen; nach Einbau von Array und Gehäuse Abdichtung, Frequenzgang und mechanische Geräusche testen; anschließend Lautsprecher und Algorithmen für Referenzkanal, AEC, AGC, Ortung und Double-Talk hinzufügen. Wiederholen Sie betroffene Tests nach Änderungen an Mikrofonen, Verstärker, Gehäuse oder Gain. Dies ist eine Umsetzungsempfehlung und keine Aussage, dass die Platine diese Grenzwerte bereits nachweislich erfüllt.

Produktunterlagen und nächste Entwicklungsschritte:

- [P2 Pro: Sprachinteraktion und Netzwerkaudio](/de/articles/p2pro-voice-audio-applications/)
- [RK3308: Hardware für Audio und Mikrofonarrays](/de/articles/rk3308-audio-array-hardware-design/)
- [Rockchip VQE: Module, Schnittstellen und Parameter](/de/articles/178-rockchip-audio-vqe/)
- [Rockchip Android: Entwicklung des 3A-Moduls](/de/articles/231-rockchip-android-3a-module/)
- [P2 Pro — ArmSoM](https://www.armsom.org/product-page/p2pro)
- [P2 Pro — Docs](https://docs.armsom.org/armsom-p2pro)

Für Algorithmusparameter verweist die Quelle außerdem auf `Rockchip_Developer_Guide_Audio_Algorithm_Effect_Tuning_CN.pdf` und `Rockchip_Developer_Guide_Audio_Algorithm_VQE_Introduction_CN.pdf`. Gleichen Sie diese Angaben mit Schnittstellen und Version Ihres SDK ab. Dieser Leitfaden beschreibt, was gemessen wird, wie die Messung erfolgt und wie das Ergebnis dokumentiert wird.

- [ArmSoM-Audiotuning: Gain-Kalibrierung, Loopback und Rockit VQE](/de/articles/rockchip-audio-algorithm-effect-tuning/)
