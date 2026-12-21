---
title: 'Horloges et chemins audio RK730: PLL, I2S, sidetone et I2C'
description: Les choix RK730 V1.2 PLL, le routage ADC, sidetone, I2C, SPI et cinq formats de chronométrage audio-numérique.
excerpt: Les choix RK730 V1.2 PLL, le routage ADC, sidetone, I2C, SPI et cinq formats de chronométrage audio-numérique.
translation_key: rk730-clocks-audio-i2c
slug: rk730-clocks-audio-i2c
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
image: /assets/rk3572-hardware-20261119/rk730-v12-block.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Mis à jour en fonction de la fiche technique V1.2 de RK730. Les paramètres sont des spécifications du fournisseur, pas des mesures matérielles ArmSoM. Révision de silicium de correspondance, connexions de carte, SDK/BSP et pilote. Tous les chiffres proviennent de l'original anglais fourni.

[![Horloges et chemins audio RK730: PLL, I2S, sidetone et I2C](/assets/rk3572-hardware-20261119/rk730-v12-block.webp)](/assets/rk3572-hardware-20261119/rk730-v12-block.webp)

*RK730 horloges et pistes audio: PLL, I2S, sidetone et I2C*

## Établir d'abord la propriété de l'horloge {#establish-clock-ownership-first}

Dessinez les directions MCLK, BCLK, LRCLK, SDI et SDO avant de programmer le Codec. La propriété de l'horloge, la famille de taux d'échantillonnage, la largeur des données et la largeur des fentes doivent être d'accord. Une réponse I2C ne prouve pas les horloges audio correctes. Pour le silence, vérifiez la puissance et les horloges avant la mute numérique, canal permet et routage analogique.

## Tableau de sélection PLL {#pll-selection-table}



| Sélection 4 bits | MHz de référence | Famille de taux d'échantillonnage | Source |
|---|---|---|---|
| 0000 | 12.288 | 48 kHz | MCLK |
| 0001 | 12.288 | 44.1 kHz | MCLK |
| 0010 | 12.288 | 32 kHz | MCLK |
| 0011 | 12 | 48 kHz | MCLK |
| 0100 | 12 | 44.1 kHz | MCLK |
| 0101 | 12 | 32 kHz | MCLK |
| 0110 | 3.072 | 48 kHz | BCLK |
| 0111 | 2.822 | 44.1 kHz | BCLK |
| 1000 | 2.048 | 32 kHz | BCLK |
| 1001 | 24 | 48 kHz | MCLK |
| 1010 | 24 | 44.1 kHz | MCLK |
| 1011 | 24 | 32 kHz | MCLK |
| 1100 | 6.144 | 48 kHz | MCLK |
| 1101 | 11.2896 | 44.1 kHz | MCLK |
| 1110 | 8.192 | 32 kHz | MCLK |
| 1111 | — | — | — |



## Mise à jour de la sélection des LPL et ambiguïté restante {#updated-pll-selection-and-remaining-ambiguity}

V1.2 Le tableau 4-2 attribue explicitement les entrées 24 MHz pour `1001–1011` à **MCLK**; cette page a été corrigée en conséquence. `0110/0111/1000` utiliser BCLK à 3,072/2.822/2.048 MHz. Les descriptions de 0x6–0x8 dans `CODEC_SYSPLL_3[7:4]` ont également changé. Le nouveau document imprime toujours 2.822 MHz pour `0111`; conservez cette valeur et vérifiez le pilote et les horloges plutôt que de supposer 2.8224 MHz. `1111` n'a pas de sélection valide. Les 48 kHz listes familiales 12/24/48/96/192 kHz; les 44,1 kHz listes familiales 11.025/22.05/441/88.2/176,4 kHz; les 32 kHz listes familiales 8/16/32/64/128 kHz.

## Réplication ADC et mélange sidetone {#adc-replication-and-sidetone-mixing}



| Article | Spécification / note de source |
|---|---|
| ADC 00 | L → L; R → R |
| ADC 01 | L → L/R |
| ADC 10 | R → L/R |
| DCP 11 | L ↔ R |
| Sidérurgie 0000 | ADC 100% / I2S 0% |
| Sidetone 0001 | ADC 87,5% / I2S 12,5% |
| Sidérurgie 0010 | ADC 75 % / I2S 25 % |
| Sidérurgie 0011 | ADC 62,5 % / I2S 37,5 % |
| Sidérurgie 0100 | ADC 50 % / I2S 50 % |
| Sidéton 0101 | ADC 37,5% / I2S 62,5 % |
| Sidérurgie 0110 | ADC 25 % / I2S 75 % |
| Sidérurgie 0111 | ADC 12,5% / I2S 87,5% |
| Sidérurgie 1XXX (-)1111 | ADC 0% / I2S 100% |
| Sidérurgie 1111 | (I2S_L + I2S_R) / 2 |



## Trajectoire du signal latéral {#sidetone-signal-path}

[![Mélange numérique d'ADC et d'I2S](/assets/rk3572-hardware-20261119/rk730-v12-sidetone.webp)](/assets/rk3572-hardware-20261119/rk730-v12-sidetone.webp)

*Mêlage numérique de l'ADC et de l'I2S*

## Sélection de l'adresse I2C {#i2c-address-selection}

Les adresses utilisent la notation 7 bits avec le bit R/W séparé. CE sélectionne l'adresse de l'esclave du bus; les décalages d'enregistrement sont une couche d'adresse différente. Ne traitez pas 0x16/0x17 comme des indices d'enregistrement. I2C est limité à 400 kbit/s. Vérifier les niveaux d'entrée/sortie et le domaine de sortie de l'hôte, et coordonner avec le pilote du noyau avant l'accès manuel.

| Article | Spécification / note de source |
|---|---|
| CE = 0 | 0x16 |
| CE = 1 | 0x17 |



[![Calendrier de transfert des données I2C](/assets/rk3572-hardware-20261119/rk730-v12-i2c.webp)](/assets/rk3572-hardware-20261119/rk730-v12-i2c.webp)

*Temps de transfert des données I2C*

## SPI et cinq diagrammes de chronométrage numérique-audio {#spi-and-five-digital-audio-timing-diagrams}

V1.2 ajoute une description de l'esclave-contrôleur SPI : SPI_CSn sélectionne l'interface, l'hôte génère SPI_CLK et SPI_DIN est échantillonné sur le bord montant. Un écriture contient trois mots 8 bits : l'adresse de puce 7 bits plus le bits R/W, l'adresse de registre et les données de registre. Aucune correspondance complète SPI mux à la table 28-pin n'est fournie, de sorte que les noms d'interface seuls ne doivent pas être utilisés pour déduire le câblage. Confirmez d'abord le dispositif et le circuit de référence. Les formats audio sont I2S, gauche justifié, droit justifié et DSP/PCM, avec le calendrier A/B de PCM. Utilisez les diagrammes pour vérifier les bords du cadre, le délai de première bit par rapport à LRCLK et la largeur des données valide.

[![SPI](/assets/rk3572-hardware-20261119/rk730-v12-spi.webp)](/assets/rk3572-hardware-20261119/rk730-v12-spi.webp)

*SPI*

[![I2S](/assets/rk3572-hardware-20261119/rk730-v12-i2s.webp)](/assets/rk3572-hardware-20261119/rk730-v12-i2s.webp)

*I2S*

[![Gauche justifiée](/assets/rk3572-hardware-20261119/rk730-v12-left-justified.webp)](/assets/rk3572-hardware-20261119/rk730-v12-left-justified.webp)

*Caisse justifiée*

[![Droit justifié](/assets/rk3572-hardware-20261119/rk730-v12-right-justified.webp)](/assets/rk3572-hardware-20261119/rk730-v12-right-justified.webp)

*Droit justifié*

[![DSP/PCM A](/assets/rk3572-hardware-20261119/rk730-v12-pcm-a.webp)](/assets/rk3572-hardware-20261119/rk730-v12-pcm-a.webp)

*DSP/PCM A*

[![DSP/PCM B](/assets/rk3572-hardware-20261119/rk730-v12-pcm-b.webp)](/assets/rk3572-hardware-20261119/rk730-v12-pcm-b.webp)

*DSP/PCM B*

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
