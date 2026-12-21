---
title: Was verrät der RK806-Suffix? Stücklisten für RK3576 und RK3588 prüfen
description: Die Angabe RK806 allein reicht für eine Bestellung kaum aus. Erfassen Sie den vollständigen SoC, die Reglervariante, Stückzahl und Zusatzbauteile gemeinsam.
excerpt: Die Angabe RK806 allein reicht für eine Bestellung kaum aus. Erfassen Sie den vollständigen SoC, die Reglervariante, Stückzahl und Zusatzbauteile gemeinsam.
translation_key: rk806-suffix-pmic-bom-review
slug: rk806-suffix-pmic-bom-review
lang: de
date: '2026-12-14'
author: ArmSoM Editorial
category: power
products:
- CM5
- Sige7
tags:
- RK806
- PMIC
- RK3576
- RK3588
image: /assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp
social_image: /assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp
social_image_alt: Jede Zeile ist ein einzelnes Beispiel für die Bauteilprüfung.
---

## Version und Typ prüfen

Das Dokument trägt V1.14, die Tabelle V4.26. Eine Zeile für RK3576/J/S nennt RK806S-5, bei RK3576M steht RK806M-5. Auch RK3572 führt RK806S-5 auf. Die Außenbeschaltung ist separat zu prüfen.

## Eine Zeile vollständig lesen

Eine RK3588-Variante verwendet zwei RK806-2. Eine weitere Zeile für RK3588/J/S kombiniert RK806-1 mit externen RK860. Wer nur die Stückzahl halbiert, übersieht die Versorgung einzelner Schienen durch externe Regler.

![Jede Zeile ist ein einzelnes Beispiel für die Bauteilprüfung.](/assets/fae-engineering-20261214/rk806-suffix-pmic-bom-review-en.webp)

*Jede Zeile ist ein einzelnes Beispiel für die Bauteilprüfung.*

## Ersatzteile belegen

Erfassen Sie je Schiene Kanal, Spannung, Spitzenstrom, Einschaltfolge und Softwareknoten. Vergleichen Sie Gehäuse, OTP-Vorgaben und Boot-Treiber. Prüfen Sie Kaltstart und Aufwachen, dann Spannung und Temperatur unter Last.

Fasst der Einkauf U12 und U13 zusammen, listen Sie die Netze je Bauteil separat auf. Verfolgen Sie jedes Netz bis zum Ausgangspin der neuen Variante. Für jede offene Zuordnung fehlt noch ein Nachweis.

**Braucht der CM5-Träger diese Schaltung?**

Markieren Sie die Modulgrenze. Am Träger zählen Moduleingang und Peripherielasten. Die internen Regler ergeben sich aus der Modulrevision.

## Quellen und weiterführende Artikel

- Rockchip SOC & PMIC Matching Solution V1.14 · V4.26 · S. 2–3
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Hardwaredokumentation](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardwaredokumentation](https://docs.armsom.org/armsom-sige7)
- [RK3576 und RK806S-5: PMIC-Auswahl, Steuerpins und Rückkopplung](/de/articles/rk3576-rk806s5-pmic-design/)
