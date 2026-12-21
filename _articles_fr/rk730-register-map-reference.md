---
title: 'RK730 référence de registre: 65 adresses, réinitialises et groupes de contrôle'
description: Compléter le résumé du registre des fiches avec des vérifications de puissance analogique, ADC/DAC, volume et I2S.
excerpt: Compléter le résumé du registre des fiches avec des vérifications de puissance analogique, ADC/DAC, volume et I2S.
translation_key: rk730-register-map-reference
slug: rk730-register-map-reference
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

[![RK730 référence de registre: 65 adresses, réinitialises et groupes de contrôle](/assets/rk3572-hardware-20261119/rk730-v12-block.webp)](/assets/rk3572-hardware-20261119/rk730-v12-block.webp)

*RK730 référence de registre: 65 adresses, réinitialises et groupes de contrôle*

## Adresse du bus, champ offset et bit {#bus-address-register-offset-and-bit-field}

CE sélectionne l'adresse 0x16/0x17 I2C; les valeurs telles que 0x0000 ci-dessous sont des décalages d'enregistrement. B signifie données 8 bits; quatre chiffres offset hexadécimaux n'impliquent pas de données 16 bits. Les valeurs de réinitialisation ne sont pas des valeurs d'exploitation initiales. Vérifiez les attributs d'accès dans le chapitre bit-field et conservez les lacunes d'adresse plutôt que de supposer que chaque adresse intermédiaire est enregistrable.

## Résumé complet du registre {#complete-register-summary}



| S'inscrire | Décalage | Largeur | Valeur de remise |
|---|---|---|---|
| `CODEC_HK_TOP_0` | `0x0000` | `B` | `0x08` |
| `CODEC_HK_TOP_1` | `0x0001` | `B` | `0xC0` |
| `CODEC_HK_TOP_2` | `0x0002` | `B` | `0x20` |
| `CODEC_HK_TRIM` | `0x0003` | `B` | `0x00` |
| `CODEC_ADC_0` | `0x0004` | `B` | `0x03` |
| `CODEC_ADC_1` | `0x0005` | `B` | `0x42` |
| `CODEC_ADC_2` | `0x0006` | `B` | `0x02` |
| `CODEC_ADC_3` | `0x0007` | `B` | `0x05` |
| `CODEC_DAC_0` | `0x0008` | `B` | `0x07` |
| `CODEC_DAC_1` | `0x0009` | `B` | `0x70` |
| `CODEC_MIC_BOOST_0` | `0x000a` | `B` | `0x01` |
| `CODEC_MIC_BOOST_1` | `0x000b` | `B` | `0x01` |
| `CODEC_MIC_BOOST_2` | `0x000c` | `B` | `0x01` |
| `CODEC_MIC_BOOST_3` | `0x000d` | `B` | `0x01` |
| `CODEC_ADC_PGA_BLOCK_0` | `0x000e` | `B` | `0x01` |
| `CODEC_ADC_PGA_BLOCK_1` | `0x000f` | `B` | `0x01` |
| `CODEC_SYSPLL_0` | `0x0010` | `B` | `0xff` |
| `CODEC_SYSPLL_3` | `0x0013` | `B` | `0x04` |
| `CODEC_LDO` | `0x001f` | `B` | `0x11` |
| `CODEC_MIC_BIAS` | `0x0020` | `B` | `0x09` |
| `CODEC_HP_0` | `0x0021` | `B` | `0xAC` |
| `CODEC_HP_1` | `0x0022` | `B` | `0x80` |
| `CODEC_HP_2` | `0x0023` | `B` | `0x00` |
| `CODEC_SPK_0` | `0x0024` | `B` | `0xAC` |
| `CODEC_SPK_1` | `0x0025` | `B` | `0x80` |
| `CODEC_DTOP_DIGEN_CLKE` | `0x0040` | `B` | `0x00` |
| `CODEC_DTOP_SRT` | `0x0041` | `B` | `0x00` |
| `CODEC_DADC_SEL` | `0x0042` | `B` | `0x00` |
| `CODEC_DDAC_SEL` | `0x0043` | `B` | `0x88` |
| `CODEC_DTOP_VUCTL` | `0x0044` | `B` | `0x03` |
| `CODEC_DTOP_VUCTIME` | `0x0045` | `B` | `0xFF` |
| `CODEC_DADC_VOLL` | `0x0046` | `B` | `0x00` |
| `CODEC_DADC_VOLR` | `0x0047` | `B` | `0x00` |
| `CODEC_DDAC_VOLL` | `0x0048` | `B` | `0x00` |
| `CODEC_DDAC_VOLR` | `0x0049` | `B` | `0x00` |
| `CODEC_DADC_RVOLL` | `0x004a` | `B` | `0xFF` |
| `CODEC_DADC_RVOLR` | `0x004b` | `B` | `0xFF` |
| `CODEC_DDAC_RVOLL` | `0x004c` | `B` | `0xFF` |
| `CODEC_DDAC_RVOLR` | `0x004d` | `B` | `0xFF` |
| `CODEC_DADC_FILTER` | `0x004e` | `B` | `0x1E` |
| `CODEC_DDAC_FILTER` | `0x004f` | `B` | `0xF4` |
| `CODEC_DDAC_PREL` | `0x0050` | `B` | `0x00` |
| `CODEC_DDAC_PRER` | `0x0051` | `B` | `0x00` |
| `CODEC_DDAC_POSTL` | `0x0052` | `B` | `0x1F` |
| `CODEC_DDAC_POSTR` | `0x0053` | `B` | `0x1F` |
| `CODEC_DDAC_DRC0` | `0x005e` | `B` | `0x9A` |
| `CODEC_DDAC_DRC1` | `0x005f` | `B` | `0xCC` |
| `CODEC_DDAC_DRC2` | `0x0060` | `B` | `0x1F` |
| `CODEC_DDAC_DRC3` | `0x0061` | `B` | `0xCC` |
| `CODEC_DDAC_DRC4` | `0x0062` | `B` | `0x0E` |
| `CODEC_DDAC_DRC5` | `0x0063` | `B` | `0x08` |
| `CODEC_DDAC_DRC6` | `0x0064` | `B` | `0x06` |
| `CODEC_DDAC_DRC7` | `0x0065` | `B` | `0x02` |
| `CODEC_DDAC_DRC8` | `0x0066` | `B` | `0x05` |
| `CODEC_DDAC_DRC9` | `0x0067` | `B` | `0x01` |
| `CODEC_READ1` | `0x0068` | `B` | `0x00` |
| `CODEC_DI2S_CKM` | `0x0069` | `B` | `0x01` |
| `CODEC_DI2S_OFFSET` | `0x006a` | `B` | `0x00` |
| `CODEC_DI2S_RSD` | `0x006b` | `B` | `0x00` |
| `CODEC_DI2S_RXCR1` | `0x006c` | `B` | `0x00` |
| `CODEC_DI2S_RXCR2` | `0x006d` | `B` | `0x17` |
| `CODEC_DI2S_RXCMD_TSD` | `0x006e` | `B` | `0x00` |
| `CODEC_DI2S_TXCR1` | `0x006f` | `B` | `0x00` |
| `CODEC_DI2S_TXCR2` | `0x0070` | `B` | `0x17` |
| `CODEC_DI2S_TXCR3_TXCMD` | `0x0071` | `B` | `0x00` |



## Carte du pilote par groupe de contrôle {#map-the-driver-by-control-group}



| Article | Spécification / note de source |
|---|---|
| HK_TOP / 0x0000–0x0003 | Références, oscillateur, biais et contrôles analogiques |
| ADC / 0x0004–0x0007 | Puissance et commandes ADC analogiques |
| DAC / 0x0008–0x0009 | Puissance et commandes analogiques DAC |
| CMI/PGA/0x000a–0x000f | Gain de micro et préamplification |
| 0x0010 / 0x0013 / 0x001f | Système PLL, contrôle PLL, biais; non contigu |
| 0x0020–0x0025 | Contrôles analogiques des sorties de l'écouteur |
| 0x0040–0x0053 | ADC numérique/CAD, taux, volume et filtrage |
| 0x005e–0x0071 | AGC, mélange et I2S; utiliser uniquement les adresses dans le résumé |



## Exemple : HK_TOP_0 n'est pas un seul interrupteur à octet {#example-hk_top_0-is-not-a-single-byte-wide-switch}



| Article | Spécification / note de source |
|---|---|
| 0x0000[7] / [6] | VREF / commandes d'essai OSC |
| 0x0000[5:4] | VAG: 0x0=1.6 V; 0x1=1.52 V; 0x2=1.7 V; 0x3=1.8 V |
| 0x0000[3] | Activer l'oscillateur; réinitialiser 1 |
| 0x0000[2] | Commande du mode demi-courant |
| 0x0000[1:0] | Hache DAC: 0 / 200 / 400 / 800 kHz |
| 0x0001[7] / [6] | VAG / DAC-buffer bits de puissance-down; réinitialiser 1 |



## Changements importants dans le registre V1.2 {#important-register-changes-in-v12}

Les offsets d'enregistrement conservent la cartographie source; ne pas écrire de nouvelles valeurs de réinitialisation dans le silicium ancien comme s'il s'agissait d'un patch logiciel. `CODEC_HK_TOP_2` réinitialise maintenant `0x20`; `[7:4]` est CHIP VERSION avec la valeur de réinitialisation `0x02`. Le codage `11` de `CODEC_DAC_1[1:0]` passe de l'ancien +2 dB à −1,4 dB. LSB_RX dans `CODEC_DI2S_RXCR1[0]` et LSB_TX dans `CODEC_DI2S_TXCR1[0]` deviennent tous deux `0=MSB, 1=LSB`. Vérifiez ces champs, la sélection de PLL et l'identification de la version silicium lors de l'adaptation d'un pilote plus âgé.

## Utiliser correctement la référence {#using-the-reference-correctly}

Vérifiez les attributs d'accès avant de mettre à jour les bits cibles à travers la logique de mise à jour masquée du pilote, en conservant d'autres bits. Les valeurs de réinitialisation des pages 20 à 21 ne remplacent pas les définitions de bits complets des pages 21 à 44. L'encodage de gain de microphone n'est pas une étape uniforme dB; PLL, filtrage et AGC nécessitent également leurs définitions. Comparer les états de registre après la remise à zéro de puissance, initialisation du pilote et démarrage/arrêt pour localiser quelle couche de contrôle a changé d'état. Aucun script d'écriture non vérifié de tout le dispositif n'est fourni.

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
