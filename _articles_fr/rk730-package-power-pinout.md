---
title: 'Paquet, pinout et fournitures RK730 : un codec audio QFN28'
description: Toutes les 28 broches, tampon exposé, dimensions du paquet et conditions audio électriques, séparées de la validation de carte.
excerpt: Toutes les 28 broches, tampon exposé, dimensions du paquet et conditions audio électriques, séparées de la validation de carte.
translation_key: rk730-package-power-pinout
slug: rk730-package-power-pinout
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK730
- fiche technique
- conception matérielle
- ArmSoM
image: /assets/rk3572-hardware-20261119/rk730-v12-package.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Mis à jour en fonction de la fiche technique V1.2 de RK730. Les paramètres sont des spécifications du fournisseur, pas des mesures matérielles ArmSoM. Révision de silicium de correspondance, connexions de carte, SDK/BSP et pilote. Tous les chiffres proviennent de l'original anglais fourni.

[![Paquet, pinout et fournitures RK730 : un codec audio QFN28](/assets/rk3572-hardware-20261119/rk730-v12-package.webp)](/assets/rk3572-hardware-20261119/rk730-v12-package.webp)

*Paquet, pinout et fournitures RK730: un codec audio QFN28*

## Capacité et portée audio {#audio-capability-and-scope}

RK730 est un codec audio externe avec deux CDA, deux DAC et sorties casque. L'intégration dépend de I2S/I2C, des fournitures, des horloges et des pilotes, pas seulement de l'hôte SoC. La puissance maximale de sortie, la plage dynamique et la distorsion ont des conditions d'essai différentes et ne sont pas un seul point de fonctionnement combiné.

| Article | Spécification / note de source |
|---|---|
| ADC / DAC | 2 / 2 · 24 bits · 8–192 kHz |
| Puissance de sortie | 50 mW / 32 Ω; 100 mW / 16 Ω |
| Sortie différentielle | 4.8 Vpp à 3.3 V |
| Gain de microphone | ≤54 dB |



## Dimensions de l ' emballage (mm) {#package-dimensions-mm}



| Symbole | Valeur minimale / Typ / Max ou source |
|---|---|
| Forfait | QFN28 · 4 × 4 mm · 0.45 mm pas |
| A | 0.70 / 0.75 / 0.80 |
| A1 | 0 / 0.02 / 0.05 |
| b | 0.15 / 0.20 / 0.25 |
| b1 | 0,14 REF |
| c | 0.18 / 0.20 / 0.25 |
| D / E | 3.90 / 4.00 / 4.10 |
| D2 / E2 | 2.30 / 2.40 / 2.50 |
| e | 0,45 BSC |
| N° de référence | 2.70 BSC |
| L | 0.35 / 0.40 / 0.45 |
| h | 0.30 / 0.35 / 0.40 |



## Table de broche complète {#complete-pin-table}



| Numéro | Nom | Direction de la source | Fonction |
|---|---|---|---|
| 1 | MCLK | I | Entrée de l'horloge principale |
| 2 | NC | — | Laisser flotter |
| 3 | PVDD | Fourniture | Fourniture d'E/S numérique |
| 4 | DGND | Fourniture | Base numérique |
| 5 | BCLK | I/O | Horloge bit |
| 6 | SDI | I | Entrée de données audio |
| 7 | LRCLK | I/O | Horloge gauche/droite |
| 8 | SDO | O | Sortie de données audio |
| 9 | NC | — | Laisser flotter |
| 10 | VREF | O | Tension de référence |
| 11 | ROUT1 | O | Sortie droite 1 |
| 12 | LOUT1 | O | Sortie gauche 1 |
| 13 | HPGND | Fourniture | Casque |
| 14 | ROUT2 | O | Sortie droite 2 |
| 15 | LOUT2 | O | Sortie gauche 2 |
| 16 | HPVDD | Fourniture | Alimentation en casque |
| 17 | NC | — | Laisser flotter |
| 18 | AGND | Fourniture | Sol analogique |
| 19 | ADCVREF | O | Référence ADC |
| 20 | VMID | O | Référence médiane |
| 21 | MIC2P | I | Microphone 2 positif |
| 22 | MIC2N | I | Microphone 2 négatif |
| 23 | MIC1P | I | Microphone 1 positif |
| 24 | MIC1N | I | Microphone 1 négatif |
| 25 | MIC_BIAS | O | Porcelage du microphone |
| 26 | CE | I | Sélection de l'adresse I2C |
| 27 | SDA | I/O | Données I2C |
| 28 | SCL | O | I2C horloge; source dit O, vérifier |
| EPAD | EPAD | Fourniture | Plaquette exposée au sol |



## Fournitures et température {#supplies-and-temperature}

En V1.2, `PVDD` fournit des E/S numériques et génère l'approvisionnement de base numérique en interne. `HPVDD` alimente la sortie casque et génère l'alimentation de base analogique. La DDPV recommandée est de 1,62–3.6 V, généralement 1,8/3.3 V; la DDPH est de 3,0–3.6 V, généralement 3.3 V. **Les Pins 2 et 17 sont maintenant NC et doivent flotter, comme le doit la broche 9.** Ne pas conserver le câblage V1.0 DVDD/AVDD. Découpler VREF, VMID et ADCVREF comme indiqué dans le circuit de référence; ce ne sont pas des sorties d'alimentation à usage général.

| Article | Spécification / note de source |
|---|---|
| PVDD | Min 1.62 V · Typ 1.8 / 3.3 V · Max 3.6 V |
| HPVDD | Min 3.0 V · Typ 3.3 V · Max 3.6 V |
| Fourchette d'approvisionnement/d'entrée absolue | −0.3…3.6 V |
| Entrée de température de fonctionnement de la source | −40…85 °C |
| Température de stockage | −65…150 °C |



## Conditions d'essai audio et écarts de source {#audio-test-conditions-and-source-discrepancies}

La gamme dynamique ADC est 100 dB dans la liste des fonctionnalités et 101 dB pondéré A dans la table électrique. Préserver les conditions de ces derniers plutôt que de les fusionner silencieusement. La broche 28 est nommée SCL avec la direction O dans le tableau, tandis que la description de l'interface l'appelle l'horloge I2C; vérifier la direction par rapport à la conception réelle et la documentation actuelle. Ces chiffres de qualité sont des données de fournisseurs, pas des mesures CM1 ou Forge1.

| Article | Spécification / note de source |
|---|---|
| ADC | 1 Vrms à pleine échelle; SNR 100 dB; plage dynamique 101 dB pondéré en A; THD − 95 dB typ; entrée 20 k. |
| Filtre ADC | Bande passante 0,4917 Fs; bande arrêt 0,5479 Fs; ondulation 0,05 dB; atténuation 100 dB |
| DAC normal | 1 Vrms; SNR 98 dB; plage dynamique 100 dB; THD −85 dB |
| Différence DAC | 2 Vrms; SNR 98 dB; plage dynamique 103 dB; THD −88 dB |



## Chiffres de sources supplémentaires {#additional-source-figures}


[![Paquet, pinout et fournitures RK730 : un codec audio QFN28](/assets/rk3572-hardware-20261119/rk730-v12-pinout.webp)](/assets/rk3572-hardware-20261119/rk730-v12-pinout.webp)


## Produits ArmSoM et limites d'application {#armsom-products-and-application-limits}

CM1 et Forge1 sont des références de plate-forme pour les conceptions périphériques audio. Cet article ne réclame pas de support de pilote à bord RK730 ou vérifié. Vérifiez d'abord si les niveaux requis I2S, I2C, horloges et tension sont exposés.

- [CM1](https://www.armsom.org/cm1) · [Docs](https://docs.armsom.org/armsom-cm1)
- [Forge1](https://www.armsom.org/armsom-forge1) · [Docs](https://docs.armsom.org/armsom-forge1)

## Articles connexes RK730 {#related-rk730-articles}

- [RK730 aperçu](/fr/articles/rk730-audio-codec-design/)
- [Paquet, pinout et fournitures RK730: un codec audio QFN28](/fr/articles/rk730-package-power-pinout/)
- [RK730 horloges et pistes audio: PLL, I2S, sidetone et I2C](/fr/articles/rk730-clocks-audio-i2c/)
- [RK730 référence de registre: 65 adresses, réinitialises et groupes de contrôle](/fr/articles/rk730-register-map-reference/)
- [Démarrage et arrêt RK730 : puissance, enregistrement ADC et lecture DAC](/fr/articles/rk730-power-adc-dac-sequences/)
