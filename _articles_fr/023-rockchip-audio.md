---
title: 'ArmSoM Rockchip Audio : Guide complet du pilote, de la configuration et du débogage'
description: Guide audio Rockchip complet couvrant SAI, I2S, PDM, ASRC, ALSA, Device Tree, les commandes de capture/lecture et le débogage XRUN pour les développeurs ArmSoM.
translation_key: 023-rockchip-audio
slug: 023-rockchip-audio
lang: fr
date: '2026-10-15'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
reference_products:
- P2pro
products:
- Sige7
- Sige5
- CM5
- AIM7
- AIM5
tags:
- Audio
- ALSA
- ASoC
- I2S
- SAI
- ACodec
keywords: 'ArmSoM Rockchip Audio : pilote complet, guide de configuration et de débogage, Linux, Rockchip, audio, ALSA, ASoC'
excerpt: Guide audio Rockchip complet couvrant SAI, I2S, PDM, ASRC, ALSA, Device Tree, les commandes de capture/lecture et le débogage XRUN pour les développeurs ArmSoM.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# ArmSoM Rockchip Audio : Guide complet du pilote, de la configuration et du débogage

<style>.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:24px auto}.article-content table{font-size:14px}.article-content th{min-width:90px}</style>

Ce guide est pour le développement audio sur les plateformes de Rockchip ArmSoM, y compris Sige7 / AIM7 (RK3588) et Sige5 / CM5 / AIM5 (RK3576). Sélectionnez les sections pertinentes pour votre codec SoC, à bord ou à bord, câblage et SDK/BSP. Une capacité de contrôleur ne signifie pas que chaque carte expose cette interface. La source couvre Linux 4.4, 4.19, 5.10 et 6.1; vérifiez les pilotes et les propriétés de Device Tree par rapport au BSP correspondant. Les mesures et les exemples sont de Rockchip, pas des tests matériels ArmSoM.

Source : Rockchip_Developer_Guide_Audio_EN.pdf, V2.4.0. Les chapitres techniques sont conservés ; les déclarations de couverture, le public visé et l’historique des révisions sont omis. Voir les [notes éditoriales](/docs/rockchip-audio/EDITORIAL-NOTES.md) pour les corrections et les problèmes non résolus.

[ArmSoM Docs](https://docs.armsom.org/) · [Sige7](https://docs.armsom.org/armsom-sige7) · [Sige5](https://docs.armsom.org/armsom-sige5) · [CM5](https://docs.armsom.org/armsom-cm5)

<!-- source-page: 8; block: en-0000 -->

## 1. Aperçu général {#1-overview}

<!-- source-page: 8; block: en-0001 -->

### 1.1 Fonctionnalités audio Rockchip {#11-rockchip-audio-features}

<!-- source-page: 8; block: en-0002 -->

Cette section décrit les fonctionnalités audio de la plateforme RK.

<!-- source-page: 9; block: en-0003 -->

|  | Fonction | Caractéristique | Descriptif |
| --- | --- | --- | --- |
| DAI | I2S | 8 CH ENTRÉE/SORTIE | Inter IC Son |
|  | TDM | 16 CH ENTRÉE/SORTIE | Multiplexage temporel |
|  | PCM | 2 canaux entrée/sortie | Modulation de code d'impulsion |
|  | PDM | 8 CH IN | Modulation de densité d'impulsion |
|  | DSM | 2 CH SORTIE | Modulation Delta-Sigma |
|  | DCODEC | 4 CH ENTRÉE / 2 CH SORTIE | Interface de codec numérique |
|  | SPDIF | 2 CH IN / OUT / 7.1 BITSTREAM | Interface numérique Sony/Philips |
|  | SAI | 128 CH ENTRÉE/SORTIE | Interface audio série |
|  | ASRC | 8 CH ENTRÉE/SORTIE | Convertisseur de fréquence d'échantillonnage asynchrone |
| COMBO DAI | I2S + I2S | 16 CH ENTRÉE/SORTIE | Par exemple Produit de la barre sonore |
|  | I2S + PDM | 16 CH ENTRÉE/SORTIE | Par exemple Produit maison intelligent |
|  | TDM + TDM | 32 CH ENTRÉE / 32 CH SORTIE |  |
|  | TDM + PDM | 24 CH ENTRÉE / 16 CH SORTIE |  |
|  | SAI + SAI | 256 CH IN / OUT ou plus | Par exemple Mic Array |
|  | ASRC + ASRC | 40 CH | par ex. rk2118 32 CH ENTRÉE / 8 CH SORTIE |
|  | ... | ... | ... |
| CODEC COMBINÉ | RÉSEAU DMIC + BOUCLE ANALOGIQUE | Pour l'annulation de l'écho acoustique | Par exemple Produit maison intelligent |
|  | HDMI + SORTIE ANALOGIQUE | Pour le multi-diffusion | Par exemple Produit OTT |
|  | CARD + VAD | Pour la reconnaissance vocale automatique | Par exemple Produit maison intelligent |
| SORTIE NUMÉRIQUE | SORTIE HDMI | 7.1 LPCM multicanal/bitstream | Par exemple Dolby / DTS Bitstream sans perte |
|  | DP | 7.1 LPCM multicanal | Par exemple Dolby / DTS Bitstream sans perte |
|  | OPTICAL | 2 canaux LPCM / flux binaire 7.1 | Par exemple 7.1 DD+ Bitstream |
|  | DCODEC | Lien avec une partie analogique externe | e.g. RK812 |
|  | DSM | Sortie différentielle stéréo | Par exemple Jouez de la musique sur DSM sur RV1126 |
| ENTRÉE NUMÉRIQUE | Entrée HDMI | ENTRÉE HDMI | Par exemple, avec la troisième partie IC, par exemple TC358749 |
|  | HDMI-ARC | Canal de retour audio | e.g. RK3308 |
|  | DMICS PDM | Tableau DMIC | Par exemple 8 Mics PDM omnidirectionnels |
|  | I2S DMICS | Tableau DMIC | Par exemple 8 Mics I2S omnidirectionnels |
|  | DCODEC | Lien avec une partie analogique externe | e.g. RK812 |
|  | VAD | Détection d'activité vocale | Réveiller le système si le seuil sonore est atteint |
|  | Entrée SPDIF | 2 CH LPCM | Par exemple ARC sur RK3308 |
| E/S ANALOGIQUES | CODECS INTERNES | 2 CH IN/OUT ou plus | 8CH IN sur RK3308 |
|  | CODECS EXTERNES | 2 CH IN/OUT ou plus | e.g. RK817 |
| OTHERS | ACC | Compensation Audio Clk (SW / HW) | Par exemple UAC pour dérive clk et compensation |
|  | DLP | Bouclage numérique (logiciel/matériel) | Par exemple 2 CH Mics avec loopback numérique |
|  | AUPLL-IO-IN | PLL audio avec maintien Clk | par ex. rk2116 ampli externe pour véhicule |

<!-- source-page: 10; block: en-0005 -->

Figure 1-1 Fonctionnalités audio Rockchip

<!-- source-page: 10; block: en-0006 -->

### 1.2 IAD {#12-dai}

<!-- source-page: 10; block: en-0007 -->

Ce chapitre décrit principalement la prise en charge des interfaces audio numériques sur la plateforme RK.

<!-- source-page: 10; block: en-0008 -->

#### 1.2.1 ISC {#121-sai}

<!-- source-page: 10; block: en-0009 -->

##### 1.2.1.1 Fonctionnalités du contrôleur SAI {#1211-sai-controller-features}

<!-- source-page: 10; block: en-0010 -->

Prend en charge des protocoles flexibles, y compris I2S/DSP/TDM communs, etc.

<!-- source-page: 10; block: en-0011 -->

Prend en charge la détection FSYNC ERR/LOST

<!-- source-page: 10; block: en-0012 -->

Prend en charge FSYNC/SCLK INV

<!-- source-page: 10; block: en-0013 -->

Prend en charge les formats FSYNC avec n'importe quel rapport cyclique

<!-- source-page: 10; block: en-0014 -->

Prise en charge de l'ajustement flexible du calendrier des données. L'unité de réglage SFT est la moitié de SCLK

<!-- source-page: 10; block: en-0015 -->

Prend en charge Mono : RX prend en charge l'emplacement en option, TX prend en charge Mono copié sur tous les emplacements

<!-- source-page: 10; block: en-0016 -->

Prend en charge le mode maître/esclave, le mode s'applique simultanément à la logique TX/RX

<!-- source-page: 10; block: en-0017 -->

Prend en charge 128 emplacements par voie (sous réserve de contraintes d'horloge, par exemple 50 M : TDM 32 emplacements à 48 000 32 bits)

<!-- source-page: 10; block: en-0018 -->

Prend en charge la largeur de bit d'emplacement configurable : 8 ~ 32 bits

<!-- source-page: 10; block: en-0019 -->

Prend en charge le masque de fente

<!-- source-page: 10; block: en-0020 -->

Prend en charge le mappage complet des lignes de données, peut remapper la relation entre la ligne de données et le chemin

<!-- source-page: 10; block: en-0021 -->

Prend en charge le mode d'arrêt automatique TX

<!-- source-page: 10; block: en-0022 -->

Prend en charge le bouclage TX-&gt;RX

<!-- source-page: 10; block: en-0023 -->

Prend en charge Multi SAI combiné (MSC)

<!-- source-page: 10; block: en-0024 -->

##### 1.2.1.2 Liste de support SAI des puces de la série RK {#1212-rk-series-chips-sai-support-list}

<!-- source-page: 10; block: en-0025 -->

Le tableau ci-dessous répertorie les SAI disponibles pour une utilisation périphérique :

<!-- source-page: 11; block: en-0026 -->

| SAIX | Voies RX | Voies TX | Version | Remarque |
| --- | --- | --- | --- | --- |
| RK1820 SAI-M0 | 4* | 4* | V4 | SDI0~3 et SDO3~0 multiplexés |
| RK1820 SAI-M1/M2 | 4 | 4 | V4 |  |
| RK2116 SAI0-RMIO | 4 | 4 | V5 | Matrice IO entièrement multiplexée |
| RK2116 SAI1/2/3-RMIO | 2 | 2 | V5 |  |
| RK2116 SAI4/5/6/7-RMIO | 1 | 1 | V5 |  |
| RK2118 SAI0/4-RMIO | 4 | 4 | V2 |  |
| RK2118 SAI1/2/3/5/6/7-RMIO | 2 | 2 | V2 |  |
| RK3528 SAI0 | 1 | 1 | V1 |  |
| RK3528 SAI1 | 4 | 4 | V1 |  |
| RK3506 SAI0-M0/RMIO | 4 | 1 | V2 |  |
| RK3506 SAI1-M0/RMIO | 1 | 4 | V2 |  |
| RK3506 SAI2-M0/M1 | 1 | 1 | V2 |  |
| RK3506 SAI3-M0 | 1 | 1 | V2 |  |
| RK3562 SAI0-M0 | 4* | 4* | V1 | SDI1~3 et SDO3~1 multiplexés |
| RK3562 SAI0-M1 | 4 | 4 | V1 |  |
| RK3562 SAI1-M0 | 4 | 4 | V1 |  |
| RK3562 SAI1-M1 | 4* | 4* | V1 | SDI1~3 et SDO3~1 multiplexés |
| RK3562 SAI2 | 1 | 1 | V1 |  |
| RK3576 SAI0-M0 | 4 | 4 | V1 |  |
| RK3576 SAI0-M1/M2 | 4* | 4* | V1 | SDI1~3 et SDO3~1 multiplexés |
| RK3576 SAI1-M0 | 4* | 4* | V1 | SDI1~3 et SDO3~1 multiplexés |
| RK3576 SAI1-M1 | 4 | 4 | V1 |  |
| RK3576 SAI2-M0/M1/M2 | 1 | 1 | V1 |  |
| RK3576 SAI3-M0/M1/M2/M3 | 1 | 1 | V1 |  |
| RK3576 SAI4-M0/M1/M2/M3 | 1 | 1 | V1 |  |
| RV1103B SAI | 1 | 1 | V3 |  |
| RV1126B SAI0-M0/M1 | 4* | 4* | V4 | SDI1~3 et SDO3~1 multiplexés |
| RV1126B SAI1-M0/M1/M2 | 1 | 1 | V4 |  |
| RV1126B SAI2-M0/M1 | 3 | 1 | V4 |  |

<!-- source-page: 12; block: en-0028 -->

Tableau 1-2 Liste de support SAI des puces de la série RK

<!-- source-page: 12; block: en-0029 -->

###### 1.2.1.2.1 Description de la version ISC {#12121-sai-version-description}

<!-- source-page: 12; block: en-0030 -->

| Version | Descriptif |
| --- | --- |
| V1 | 1, première version |
| V2 | 1, cadre de support Sync xN (FSXN) 2, cadre de support Sync Erreur Détecter (FSE) 3, cadre de support Sync Détecteur perdu (FSLOST) 4, soutien SAI Chained 5, support Transmettre le mode de porte automatique 6, support Timing Shift gauche pour TX |
| V3 | 1, Soutien Loopback LR Select (p. ex. L:MIC R:LP) |
| V4 | 1, améliore la robustesse de l'intégrité du cadre 2, prend en charge le Cfg entrelacé FIFO 3, prend en charge le débogage des données |
| V5 | 1, prise en charge de MSC V2 2, synchronisation de phase Fsync Clk avec MAC.pps 3, synchronisation Clk avec USB ou MAC par ACC 4, prise en charge du débogage des données par ID ch |

<!-- source-page: 12; block: en-0031 -->

Tableau 1-3 Description de la version SAI

<!-- source-page: 12; block: en-0032 -->

#### 1.2.2 ASRC {#122-asrc}

<!-- source-page: 12; block: en-0033 -->

##### 1.2.2.1 Caractéristiques du contrôleur ASRC {#1221-asrc-controller-features}

<!-- source-page: 12; block: en-0034 -->

Prend en charge la conversion de fréquence d'échantillonnage 8k ~ 384k

<!-- source-page: 12; block: en-0035 -->

Prend en charge la conversion de la fréquence d'échantillonnage d'entrée/sortie avec un rapport de 1:8 à 8:1.

<!-- source-page: 12; block: en-0036 -->

Prend en charge la synchronisation asynchrone de la source d'horloge.

<!-- source-page: 13; block: en-0037 -->

Prend en charge THD + N -120 dB ~ -140 dB à 24 bits

<!-- source-page: 13; block: en-0038 -->

Prend en charge le mode temps réel

<!-- source-page: 13; block: en-0039 -->

Prend en charge le mode fichier

<!-- source-page: 13; block: en-0040 -->

Prend en charge une faible latence

<!-- source-page: 13; block: en-0041 -->

Prend en charge plusieurs ASRC combinés

<!-- source-page: 13; block: en-0042 -->

##### 1.2.2.2 THD+N {#1222-thdn}

<!-- source-page: 13; block: en-0043 -->

Environnement de test : AP -&gt; SAI -&gt; ASRC -&gt; SAI -&gt; AP

<!-- source-page: 13; block: en-0044 -->

###### 1.2.2.2.1 16 bits {#12221-16bits}

<!-- source-page: 13; block: en-0045 -->

Le tableau ci-dessous montre THD+N(dB) pour 16bits. Il ne montre pas les performances optimales évidentes chez les multiples entiers comme dans 24bits, et la différence globale est faible.

<!-- source-page: 13; block: en-0046 -->

| SR\RSR | 8k | 11.025k | 12K | 16K | 22.05K | 24K | 32K | 44.1K | 48K | 64K |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 8K | -96.2 | -96.0 | -95.9 | -96.0 | -95.7 | -95.8 | -95.7 | -95.6 | -95.7 | -95.6 |
| 11.025K | -96.6 | -95.9 | -95.8 | -95.8 | -95.6 | -95.6 | -95.5 | -95.5 | -95.5 | -95.5 |
| 12K | -96.7 | -96.0 | -96.1 | -95.5 | -95.7 | -95.5 | -95.5 | -95.5 | -95.5 | -95.5 |
| 16K | -97.2 | -96.5 | -96.3 | -95.6 | -95.5 | -95.5 | -95.5 | -95.4 | -95.4 | -95.4 |
| 22.05K | -97.7 | -97.0 | -96.8 | -96.2 | -95.4 | -95.5 | -95.4 | -95.3 | -95.3 | -95.3 |
| 24K | -97.7 | -97.1 | -96.9 | -96.3 | -95.6 | -95.5 | -95.5 | -95.3 | -95.3 | -95.3 |
| 32K | -97.8 | -97.4 | -97.3 | -96.7 | -96.2 | -96.0 | -95.4 | -95.3 | -95.3 | -95.3 |
| 44.1K | -98.3 | -97.7 | -97.7 | -97.1 | -96.6 | -96.5 | -96.0 | -95.2 | -95.2 | -95.2 |
| 48K | -98.3 | -97.7 | -97.7 | -97.2 | -96.7 | -96.6 | -96.1 | -95.5 | -95.2 | -95.3 |
| 64K | -98.2 | -98.0 | -98.0 | -97.5 | -97.1 | -96.9 | -96.5 | -96.0 | -95.8 | -95.3 |

<!-- source-page: 13; block: en-0047 -->

Tableau 1-4 16bits THD+N (dB)

<!-- source-page: 13; block: en-0048 -->

###### 1.2.2.2.2 24 bits {#12222-24bits}

<!-- source-page: 13; block: en-0049 -->

Le tableau ci-dessous montre THD+N(dB) pour 24bits. Les résultats montrent que la conversion multiple entière donne les meilleures performances.

<!-- source-page: 14; block: en-0050 -->

| SR\RSR | 8k | 11.025k | 12K | 16K | 22.05K | 24K | 32K | 44.1K | 48K | 64K |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 8K | -141.3 | -132.4 | -133.6 | -139.8 | 132.4 | -135.0 | -137.1 | -132.1 | -133.7 | -133.1 |
| 11.025K | -131.8 | -140.8 | -134.0 | -133.0 | -137.3 | -131.3 | -133.0 | -138.2 | -131.1 | -132.2 |
| 12K | -138.4 | -131.0 | -140.9 | -131.5 | -131.4 | -129.5 | -132.4 | -131.1 | -131.6 | -131.1 |
| 16K | -143.0 | -130.0 | -138.1 | -140.0 | -133.3 | -134.0 | -140.7 | -133.0 | -135.0 | -133.6 |
| 22.05K | -129.8 | -142.9 | -132.0 | -131.5 | -140.5 | -129.5 | -128.7 | -140.3 | -129.4 | -129.8 |
| 24K | -144.0 | -127.3 | -142.8 | -136.3 | -130.5 | -140.7 | -132.7 | -129.8 | -140.1 | -132.6 |
| 32K | -142.0 | -136.5 | -141.7 | -141.8 | -127.7 | -133.8 | -140.5 | -132.6 | -134.5 | -131.7 |
| 44.1K | -139.8 | -144.7 | -139.3 | -128.6 | -142.8 | -132.3 | -132.2 | -140.5 | -129.0 | -129.2 |
| 48K | -142.6 | -122.5 | -144.4 | -143.3 | -126.1 | -142.7 | -138.8 | -130.2 | -140.5 | -137.3 |
| 64K | -142.8 | -141.9 | -142.2 | -143.0 | -139.0 | -139.2 | -142.5 | -128.5 | -134.9 | -140.4 |

<!-- source-page: 14; block: en-0051 -->

Tableau 1-5 24bits THD+N (dB)

<!-- source-page: 14; block: en-0052 -->

##### 1.2.2.3 Latence {#1223-latency}

<!-- source-page: 14; block: en-0053 -->

Latence = délai de phase + délai FIFO.

<!-- source-page: 14; block: en-0054 -->

###### 1.2.2.3.1 Retard de phase {#12231-phase-delay}

<!-- source-page: 14; block: en-0055 -->

RATIO = Fréquence d'échantillonnage (sortie) / Fréquence d'échantillonnage (entrée)

<!-- source-page: 14; block: en-0056 -->

| RATIO | Retard de phase |
| --- | --- |
| RATIO &lt;= 1 | 32 échantillons @ SR (entrée) |
| RATIO &gt; 1 | 32 * échantillons de rapport @ SR (entrée) |

<!-- source-page: 14; block: en-0057 -->

###### 1.2.2.3.2 Délai FIFO {#12232-fifo-delay}

<!-- source-page: 14; block: en-0058 -->

FIFO Retard = ASRC_IN_THRESH + ASRC_OUT_THRESH.

<!-- source-page: 14; block: en-0059 -->

Ce paramètre est configurable. La configuration actuelle du logiciel est celle qui apparaît dans le tableau:

<!-- source-page: 14; block: en-0060 -->

| Battre | Valeur |
| --- | --- |
| ASRC_IN_THRESH | 2 |
| ASRC_OUT_THRESH | 24 |

<!-- source-page: 15; block: en-0061 -->

###### 1.2.2.3.3 Exemple {#12233-example}

<!-- source-page: 15; block: en-0062 -->

| Cas | Latence |
| --- | --- |
| 48k -&gt; 16k | Latence = 32 + 2 + 24 = 58 échantillons à 48k, 1.2ms |
| 48k -&gt; 48k | Latence = 32 + 2 + 24 = 58 échantillons à 48k, 1.2ms |
| 48k -&gt; 96k | Latence = 32 * (96/48) + 2 + 24 = 90 échantillons à 48k, 1.9ms |

<!-- source-page: 15; block: en-0063 -->

Remarque : Pour optimiser la latence, ajustez le délai FIFO.

<!-- source-page: 15; block: en-0064 -->

##### 1.2.2.4 Liste de support ASRC des puces de la série RK {#1224-rk-series-chips-asrc-support-list}

<!-- source-page: 15; block: en-0065 -->

| Puce | ASRC | Capacité maximale | Version |
| --- | --- | --- | --- |
| RK2118 | ASRC_8CH x 2, ASRC_4CH x 6 | 40 CH | V1 |
| RK3506 | ASRC_4CH x 2 | 8 CH | V1 |
| RK3576 | ASRC_4CH x 2, ASRC_2CH x 2 | 12 CH | V1 |
| RV1126B | ASRC_2CH x 2 | 4CH | V1 |

<!-- source-page: 15; block: en-0066 -->

#### 1.2.3 I2S {#123-i2s}

<!-- source-page: 15; block: en-0067 -->

La plateforme RK dispose de deux types de contrôleurs I2S : I2S et I2S-TDM. Le contrôleur I2S prend en charge les protocoles I2S et PCM ; le contrôleur I2S-TDM prend en charge les protocoles I2S, PCM et TDM.

<!-- source-page: 15; block: en-0068 -->

##### 1.2.3.1 Caractéristiques du contrôleur I2S {#1231-i2s-controller-features}

<!-- source-page: 15; block: en-0069 -->

Prend en charge le protocole I2S à 8 canaux : standard, justifié à gauche, justifié à droite

<!-- source-page: 15; block: en-0070 -->

Prend en charge le protocole PCM stéréo : début, fin 1, fin 2, fin 3

<!-- source-page: 15; block: en-0071 -->

Prend en charge le mode maître/esclave, le mode s'applique simultanément à la logique TX/RX

<!-- source-page: 15; block: en-0072 -->

Prend en charge les taux d'échantillonnage de 8k à 192k, taux d'échantillonnage de 384k

<!-- source-page: 15; block: en-0073 -->

Prend en charge une largeur de bits de 16 à 32 bits

<!-- source-page: 15; block: en-0074 -->

Prend en charge le mode MSB/LSB

<!-- source-page: 15; block: en-0075 -->

Prend en charge le réglage de la phase d'horloge

<!-- source-page: 15; block: en-0076 -->

Prend en charge la compensation d'horloge

<!-- source-page: 15; block: en-0077 -->

Remarque :

<!-- source-page: 15; block: en-0078 -->

La fréquence d'échantillonnage de 384k nécessite un clk de haute précision, qui peut être importé depuis le code PIN MCLK en externe ou utiliser le mode esclave.

<!-- source-page: 15; block: en-0079 -->

Ne prend pas en charge le PCM mono. Si nécessaire, utilisez le PCM stéréo pour transmettre du PCM mono, avec des données valides placées dans l'emplacement 0.

<!-- source-page: 16; block: en-0080 -->

La compensation d'horloge est utilisée pour la compensation d'horloge dans les systèmes avec différentes sources, telles que l'UAC, mais comporte des restrictions de conditions d'utilisation. Reportez-vous au chapitre Compensation de l'horloge audio.

<!-- source-page: 16; block: en-0081 -->

##### 1.2.3.2 Caractéristiques du contrôleur I2S-TDM {#1232-i2s-tdm-controller-features}

<!-- source-page: 16; block: en-0082 -->

En plus des fonctions prises en charge par le contrôleur I2S, le contrôleur I2S-TDM ajoute la prise en charge des fonctions suivantes :

<!-- source-page: 16; block: en-0083 -->

Prend en charge le protocole TDM PCM à 8 emplacements : mode normal, décalage à gauche [0 ~ 3]

<!-- source-page: 16; block: en-0084 -->

Prend en charge le protocole TDM I2S à 8 emplacements : normal, justifié à gauche, justifié à droite

<!-- source-page: 16; block: en-0085 -->

Prend en charge la largeur de bit d'emplacement configurable : 16 ~ 32 bits

<!-- source-page: 16; block: en-0086 -->

Prend en charge le mappage complet des lignes de données, peut remapper la relation entre la ligne de données et le chemin

<!-- source-page: 16; block: en-0087 -->

Prend en charge le mode asynchrone TX/RX, les horloges indépendantes, peut prendre en charge les taux d'échantillonnage, les largeurs de bits et les protocoles indépendants.

<!-- source-page: 16; block: en-0088 -->

Prend en charge le mode synchrone TX/RX, horloge partagée

<!-- source-page: 16; block: en-0089 -->

Prend en charge la configuration de largeur PCM FSYNC : [1 ~ 7] cycle sclk ou un bloc de canal

<!-- source-page: 16; block: en-0090 -->

Prend en charge la configuration de largeur I2S FSYNC : demi-trame / trame entière

<!-- source-page: 16; block: en-0091 -->

Remarque :

<!-- source-page: 16; block: en-0092 -->

Les emplacements ne prennent en charge que la configuration uniforme.

<!-- source-page: 16; block: en-0093 -->

En mode trame longue TDM I2S, il peut prendre en charge la transmission à 16 canaux.

<!-- source-page: 16; block: en-0094 -->

Sous le protocole TDM, seul le chemin 0 est utilisé. Par conséquent, lorsque le code PIN de connexion physique ne correspond pas au canal, veuillez utiliser le remappage de la ligne de données sur le chemin 0.

<!-- source-page: 17; block: en-0095 -->

##### 1.2.3.3 Liste de support I2S des puces de la série RK {#1233-rk-series-chips-i2s-support-list}

<!-- source-page: 17; block: en-0096 -->

| Puce | I2S | I2S-TDM |
| --- | --- | --- |
| PX30/RK3326 | I2S1_2CH, I2S2_2CH | I2S0_8CH |
| RK1808 | I2S1 | I2S0 |
| RK3036 | I2S0 |  |
| RK3066 | I2S0, I2S1, I2S2 |  |
| RK312X | I2S_8CH, I2S_2CH |  |
| RK3188 | I2S0 |  |
| RK3288 | I2S0 |  |
| RK322X | I2S0, I2S1, I2S2 |  |
| RK3308 | I2S_2CH_0, I2S_2CH_1 | I2S_8CH_0, I2S_8CH_1, I2S_8CH_2, I2S_8CH_3 |
| RK3328 | I2S0, I2S1, I2S2 |  |
| RK3368 | I2S_8CH, I2S_2CH |  |
| RK3399 | I2S0, I2S1, I2S2 |  |
| RK3568/RK3566 |  | I2S0_8CH, I2S1_8CH, I2S2_2CH, I2S3_2CH |
| RK3588 | I2S2_2CH, I2S3_2CH | I2S0_8CH, I2S1_8CH |
| RV1108 | I2S0, I2S1, I2S2 |  |
| RV1126/RV1109 | I2S1_2CH, I2S2_2CH | I2S0_8CH |

<!-- source-page: 17; block: en-0097 -->

Tableau 1-6 Liste de support I2S des puces de la série RK

<!-- source-page: 17; block: en-0098 -->

#### 1.2.4 MPD {#124-pdm}

<!-- source-page: 17; block: en-0099 -->

La plateforme RK prend en charge les micros numériques ou ADC du protocole PDM. Les caractéristiques spécifiques sont les suivantes:

<!-- source-page: 17; block: en-0100 -->

##### 1.2.4.1 Fonctionnalités du contrôleur PDM {#1241-pdm-controller-features}

<!-- source-page: 17; block: en-0101 -->

Prend en charge le mode maître uniquement

<!-- source-page: 17; block: en-0102 -->

Prend en charge jusqu'à 8 matrices MIC

<!-- source-page: 17; block: en-0103 -->

Prend en charge une largeur de bits de 16 à 24 bits

<!-- source-page: 17; block: en-0104 -->

Prend en charge un taux d'échantillonnage de 8 à 48k

<!-- source-page: 17; block: en-0105 -->

Prend en charge l'échange de canaux

<!-- source-page: 17; block: en-0106 -->

Prend en charge le filtrage passe-haut : 3,79 Hz, 60 Hz, 243 Hz, 493 Hz

<!-- source-page: 18; block: en-0107 -->

Prend en charge l'alignement du stockage : aligné à gauche, aligné à droite

<!-- source-page: 18; block: en-0108 -->

Prend en charge le mappage complet des lignes de données

<!-- source-page: 18; block: en-0109 -->

Prend en charge le réglage de la phase d'horloge

<!-- source-page: 18; block: en-0110 -->

Prend en charge la compensation d'horloge

<!-- source-page: 18; block: en-0111 -->

Remarque :

<!-- source-page: 18; block: en-0112 -->

L'alignement du stockage concerne uniquement les formats dont la largeur de bits est supérieure à 16 bits. Pour les formats supérieurs à 16 bits, les données sont stockées par mot et les bits inférieurs sont complétés par 0 par défaut.

<!-- source-page: 18; block: en-0113 -->

La compensation d'horloge est utilisée pour la compensation d'horloge dans les systèmes avec différentes sources, telles que l'UAC, mais comporte des restrictions de conditions d'utilisation. Reportez-vous au chapitre Compensation de l'horloge audio.

<!-- source-page: 18; block: en-0114 -->

La fonction de cartographie complète de la ligne de données est uniquement prise en charge sur RV1126 et les puces suivantes: RV1126/RV1109, RK3568/RK3566...

<!-- source-page: 18; block: en-0115 -->

##### 1.2.4.2 Liste de prise en charge PDM des puces de la série RK {#1242-rk-series-chips-pdm-support-list}

<!-- source-page: 18; block: en-0116 -->

| Puce | Nom | Canal maximum | Version |
| --- | --- | --- | --- |
| PX30/RK3326 | PDM | 8 | V2 |
| RK1808 | PDM | 8 | V2 |
| RK2108 | PDM | 4 | V3 |
| RK3308 | PDM_8CH | 8 | V2 |
| RK3328 | PDM | 8 | V1 |
| RK3568/RK3566 | PDM | 8 | V3 |
| RV1126/RV1109 | PDM | 8 | V3 |

<!-- source-page: 18; block: en-0117 -->

Tableau 1-7 Liste de prise en charge PDM des puces de la série RK

<!-- source-page: 18; block: en-0118 -->

Description de la version

<!-- source-page: 19; block: en-0119 -->

| Version | Descriptif |
| --- | --- |
| V1 | 1. Prend en charge le mode standard, horloges correspondantes: 2.048/2.822/3.072 MHz. |
| V2 | 1. Ajout de la division fractionnelle. 2. Ajout du mode d'alignement de stockage. |
| V3 | CORRECTIF DE BOGUE : 1. Correction d'un problème de dépassement de bit de signe lorsque l'amplitude du signal d'entrée est proche de 0 dB avec HPF activé. 2. Correction du problème de cohérence de l'ondulation de la bande passante, l'ondulation de la bande passante de la nouvelle version est inférieure à 0,1 dB. 3. Correction d'un problème d'alias. Caractéristiques : 1. Ajout du mode basse consommation, horloges correspondantes 1.024/1.411/1.536 MHz. 2. Ajout du mode haute performance, horloges correspondantes 4.096/5.644/6.144 MHz. |

<!-- source-page: 19; block: en-0120 -->

Tableau 1-8 Description de la version PDM

<!-- source-page: 19; block: en-0121 -->

#### 1.2.5 DCODEC {#125-dcodec}

<!-- source-page: 19; block: en-0122 -->

La plateforme RK prend en charge l'interface numérique CODEC, qui peut s'interfacer avec des CODEC analogiques qui prennent en charge ce protocole, comme RK812, pour former un CODEC complet.

<!-- source-page: 19; block: en-0123 -->

De plus, lorsque le contrôleur fonctionne en mode DSM, il peut piloter un système de sonorisation externe pour répondre aux besoins des produits de qualité sonore ordinaires, réduisant ainsi les coûts.

<!-- source-page: 19; block: en-0124 -->

Prend en charge l'ADC à 3 canaux

<!-- source-page: 19; block: en-0125 -->

Prend en charge le DAC stéréo

<!-- source-page: 19; block: en-0126 -->

Prend en charge le mode asynchrone : les fréquences d'échantillonnage de lecture et d'enregistrement peuvent être différentes.

<!-- source-page: 19; block: en-0127 -->

Prend en charge le mode synchrone : les fréquences d'échantillonnage de lecture et d'enregistrement doivent être les mêmes.

<!-- source-page: 19; block: en-0128 -->

Prend en charge PGA/ALC

<!-- source-page: 19; block: en-0129 -->

Prend en charge la sortie DSM, pilotant directement PA

<!-- source-page: 19; block: en-0130 -->

Prend en charge le filtrage passe-haut

<!-- source-page: 19; block: en-0131 -->

#### 1.2.6 VAD {#126-vad}

<!-- source-page: 19; block: en-0132 -->

Détection d'activité vocale (VAD). La VAD reçoit les données de l'IDA, effectue une analyse statistique et déclenche une interruption pour réveiller le système lorsqu'un seuil prédéfini est atteint. Un bref diagramme de flux de données est présenté à la figure 1-1:

<!-- source-page: 20; block: en-0133 -->

![Source: illustration technique: 1.2.6 VAD (p. 20)](/docs/rockchip-audio/assets/en-p020-fig01.webp)

<!-- source-page: 20; block: en-0134 -->

Figure 1-1 Flux de données RK VAD

<!-- source-page: 20; block: en-0135 -->

1. Lorsque le système est suspendu, DAI -&gt; VAD -&gt; SRAM continue de fonctionner. VAD reçoit en permanence des données, des filtres et du bruit d'auto-apprentissage et stocke les données audio dans le tampon circulaire SRAM.

<!-- source-page: 20; block: en-0136 -->

2. Lorsque VAD détecte que le son dépasse le seuil prédéfini, il génère une interruption pour réveiller le CPU. Le processeur désactive le VAD. Lorsque VAD est désactivé, le flux de données bascule automatiquement vers le chemin DMAC, c'est-à-dire le chemin d'enregistrement standard : DAI -&gt; DMAC -&gt; DDR -&gt; CPU.

<!-- source-page: 20; block: en-0137 -->

3. Le CPU remplit de manière transparente les données de la SRAM dans le tampon d'enregistrement. Le traitement des données est transparent pour le mode utilisateur.

<!-- source-page: 20; block: en-0138 -->

4. Après le réveil, le programme ASR analyse les données capturées pour le traitement, la détection de mots clés, etc.

<!-- source-page: 20; block: en-0139 -->

#### 1.2.7 SPDIF {#127-spdif}

<!-- source-page: 20; block: en-0140 -->

La plate-forme RK prend en charge le protocole d'interface de l'émetteur SPDIF. Plus précisément, RK3308 prend également en charge le récepteur SPDIF.

<!-- source-page: 20; block: en-0141 -->

Prend en charge une largeur de 16 à 24 bits

<!-- source-page: 20; block: en-0142 -->

Prend en charge un taux d'échantillonnage de 192k

<!-- source-page: 20; block: en-0143 -->

Prend en charge l'audio stéréo non compressé, c'est-à-dire LPCM

<!-- source-page: 21; block: en-0144 -->

Prend en charge l'audio compressé 5.1/7.1, par exemple DD, DD+

<!-- source-page: 21; block: en-0145 -->

Prend en charge optique, coaxial

<!-- source-page: 21; block: en-0146 -->

Remarque :

<!-- source-page: 21; block: en-0147 -->

Lors d'une sortie à une fréquence d'échantillonnage de 192k, des composants optiques prenant en charge 192k sont requis.

<!-- source-page: 21; block: en-0148 -->

### 1.3 DAI combinée {#13-combo-dai}

<!-- source-page: 21; block: en-0149 -->

La plate-forme RK prend en charge l'utilisation combinée de n'importe quel DAI, en réorganisant le DAI pour générer le Combo DAI, comme le montre la figure 1-2 :

<!-- source-page: 21; block: en-0150 -->

![Figure technique de la source: 1.3 Combo DAI (p. 21)](/docs/rockchip-audio/assets/en-p021-fig01.webp)

<!-- source-page: 21; block: en-0151 -->

Figure 1-2 DAI combinée

<!-- source-page: 21; block: en-0152 -->

## 2. Développement de pilotes audio {#2-audio-driver-development}

<!-- source-page: 21; block: en-0153 -->

Ce chapitre décrit la prise en charge audio sur la plateforme RK, le développement des pilotes et le débogage.

<!-- source-page: 21; block: en-0154 -->

### 2.1 Composition de base de la carte son {#21-basic-sound-card-composition}

<!-- source-page: 21; block: en-0155 -->

Cette section présente la composition de base d'une carte son, comme le montre la figure 2-1 :

<!-- source-page: 22; block: en-0156 -->

![Source: Illustration technique: 2.1 Composition de base des cartes sonores (p. 22)](/docs/rockchip-audio/assets/en-p022-fig01.webp)

<!-- source-page: 22; block: en-0157 -->

Figure 2-1 Composition de la carte son ALSA

<!-- source-page: 22; block: en-0158 -->

DAI : Interface audio numérique.

<!-- source-page: 22; block: en-0159 -->

MACHINE : Liez le dai et le codec pour constituer une nouvelle carte son.

<!-- source-page: 22; block: en-0160 -->

DMAENGINE : Transférer des données entre la mémoire et le fifo de Dai.

<!-- source-page: 22; block: en-0161 -->

En général, l'ajout d'une carte son basée sur le SDK publié nécessite uniquement le portage ou l'écriture d'un pilote de codec. Dans certains cas, il faudra peut-être également ajouter un pilote de machine. Pour plus de détails, consultez le chapitre Développement de pilotes de machine.

<!-- source-page: 22; block: en-0162 -->

### 2.2 Liste des pilotes {#22-driver-list}

<!-- source-page: 22; block: en-0163 -->

La liste et la description des pilotes sont les suivantes :

<!-- source-page: 22; block: en-0164 -->

```text
kernel/sound/soc/rockchip$ tree -I "*.o|*.h"
.
├── rockchip_asrc.c                             # asynchronous sample rate converter
├── rockchip_dlp.c                              # digital audio loopback
├── rockchip_dlp_pcm.c                          # for single dai dlp
├── rockchip_dummy_dai.c                        # used for multi-dais as channel map
├── rockchip_hdmi_analog.c                      # hdmi and codec share the same i2s
├── rockchip_hdmi.c                             # hdmi with jack det
├── rockchip_hdmi_dp.c                          # hdmi and dp share the same i2s
├── rockchip_i2s.c                              # old i2s which support i2s/pcm
├── rockchip_i2s_tdm.c                          # new i2s-tdm which support i2s/pcm/tdm
├── rockchip_multicodecs.c                      # support multi-streaming
├── rockchip_multi_dais.c                       # support combo-dais
├── rockchip_multi_dais_pcm.c                   # co-work with combo-dais
├── rockchip_pdm.c                              # pdm dai driver
├── rockchip_pdm_v2.c                           # pdmv2 dai driver
├── rockchip_sai.c                              # sai dai driver
├── rockchip_spdif.c                            # spdif tx dai driver
├── rockchip_spdifrx.c                          # spdif rx dai driver
├── rockchip_trcm.c                             # used for i2s-tdm
├── rockchip_utils.c                            # common utils
kernel/sound/soc/codecs$ tree -P "rk*.c|h*.c|d*.c"
.
├── dmic.c                                      # dmic, e.g. i2s dmics, pdm dmics
├── dummy-codec.c                               # dummy codec
├── hdmi-codec.c                                # hdmi codec driver
├── rk312x_codec.c                              # internal codec
├── rk3228_codec.c                              # internal codec
├── rk3308_codec.c                              # internal codec 8ch adc
├── rk3328_codec.c                              # internal codec
├── rk3506_codec.c                              # internal codec
├── rk3528_codec.c                              # internal codec
├── rk730.c                                     # rk730 audio codec
├── rk817_codec.c                               # codec in rk817 pmic ic
└── rk_dsm.c                                    # audio dsm
```

<!-- source-page: 23; block: en-0166 -->

### 2.3 Développement de pilotes DAI {#23-dai-driver-development}

<!-- source-page: 23; block: en-0167 -->

Les pilotes DAI du SDK publié sont déjà terminés. Les développeurs doivent uniquement configurer les propriétés en fonction du scénario d'application pour activer les fonctions correspondantes.

<!-- source-page: 23; block: en-0168 -->

#### 2.3.1 ISC {#231-sai}

<!-- source-page: 23; block: en-0169 -->

##### 2.3.1.1 Paramètres de format de protocole {#2311-protocol-format-settings}

<!-- source-page: 23; block: en-0170 -->

SAI prend en charge une synchronisation de protocole flexible, comme le montre la figure :

<!-- source-page: 23; block: en-0171 -->

Prend en charge les formats FSYNC avec n'importe quel rapport cyclique

<!-- source-page: 23; block: en-0172 -->

Prise en charge de la transmission des données dans n'importe quel état de travail. Déplacement en unités de la moitié de la CLAC (FTS)

<!-- source-page: 23; block: en-0173 -->

Prend en charge FSYNC/SCLK INV

<!-- source-page: 23; block: en-0174 -->

Exemple 1 : FSYNC = 1 x SCLK, SFT = 2 x 0,5 SCLK, front montant des données de réception, front descendant des données d'envoi

<!-- source-page: 23; block: en-0175 -->

![Exemple technique de la source : 2.3.1.1 Paramètres du format du protocole (p. 23)](/docs/rockchip-audio/assets/en-p023-vector04.webp)

<!-- source-page: 23; block: en-0176 -->

Figure 2-2 Génération de synchronisation

<!-- source-page: 23; block: en-0177 -->

Exemple 2 : FSYNC = 1 x SCLK, SFT = 2 x 0,5 SCLK, front descendant des données de réception, front montant des données d'envoi

<!-- source-page: 24; block: en-0178 -->

![Exemple technique de la source : 2.3.1.1 Paramètres du format du protocole (p. 24)](/docs/rockchip-audio/assets/en-p024-vector01.webp)

<!-- source-page: 24; block: en-0179 -->

Figure 2-3 Synchronisation de la génération SCLK INV

<!-- source-page: 24; block: en-0180 -->

Les formats courants répertoriés ci-dessous sont tous construits à partir du timing indiqué dans les figures ci-dessus.

<!-- source-page: 24; block: en-0181 -->

###### 2.3.1.1.1 AUDIO_FMT_I2S {#23111-audio_fmt_i2s}

<!-- source-page: 24; block: en-0182 -->

![Source: illustration technique: 2.3.1.1.1 AUDIO_FMT_I2S (p. 24)](/docs/rockchip-audio/assets/en-p024-vector02.webp)

<!-- source-page: 24; block: en-0183 -->

###### 2.3.1.1.2 AUDIO_FMT_LEFT_J {#23112-audio_fmt_left_j}

<!-- source-page: 24; block: en-0184 -->

![Source: illustration technique: 2.3.1.1.2 AUDIO_FMT_LEFT_J (p. 24)](/docs/rockchip-audio/assets/en-p024-vector03.webp)

<!-- source-page: 25; block: en-0185 -->

###### 2.3.1.1.3 AUDIO_FMT_RIGHT_J {#23113-audio_fmt_right_j}

<!-- source-page: 25; block: en-0186 -->

![Figure technique de la source: 2.3.1.1.3 AUDIO_FMT_RIGHT_J (p. 25)](/docs/rockchip-audio/assets/en-p025-vector01.webp)

<!-- source-page: 25; block: en-0187 -->

###### 2.3.1.1.4 AUDIO_FMT_DSP_A {#23114-audio_fmt_dsp_a}

<!-- source-page: 25; block: en-0188 -->

![Figure technique de la source: 2.3.1.1.4 AUDIO_FMT_DSP_A (p. 25)](/docs/rockchip-audio/assets/en-p025-vector02.webp)

<!-- source-page: 25; block: en-0189 -->

###### 2.3.1.1.5 AUDIO_FMT_DSP_B {#23115-audio_fmt_dsp_b}

<!-- source-page: 25; block: en-0190 -->

![Illustration technique de la source: 2.3.1.1.5 AUDIO_FMT_DSP_B (p. 25)](/docs/rockchip-audio/assets/en-p025-vector03.webp)

<!-- source-page: 25; block: en-0191 -->

###### 2.3.1.1.6 AUDIO_FMT_TDM_I2S {#23116-audio_fmt_tdm_i2s}

<!-- source-page: 25; block: en-0192 -->

![Source: illustration technique: 2.3.1.1.6 AUDIO_FMT_TDM_I2S (p. 25)](/docs/rockchip-audio/assets/en-p025-vector04.webp)

<!-- source-page: 26; block: en-0193 -->

###### 2.3.1.1.7 AUDIO_FMT_TDM_I2S_INV {#23117-audio_fmt_tdm_i2s_inv}

<!-- source-page: 26; block: en-0194 -->

![Source: illustration technique: 2.3.1.1.7 AUDIO_FMT_TDM_I2S_INV (p. 26)](/docs/rockchip-audio/assets/en-p026-vector01.webp)

<!-- source-page: 26; block: en-0195 -->

###### 2.3.1.1.8 AUDIO_FMT_TDM_LEFT_J {#23118-audio_fmt_tdm_left_j}

<!-- source-page: 26; block: en-0196 -->

![Figure technique de la source: 2.3.1.1.8 AUDIO_FMT_TDM_LEFT_J (p. 26)](/docs/rockchip-audio/assets/en-p026-vector02.webp)

<!-- source-page: 26; block: en-0197 -->

###### 2.3.1.1.9 AUDIO_FMT_TDM_DSP_A {#23119-audio_fmt_tdm_dsp_a}

<!-- source-page: 26; block: en-0198 -->

![Source: illustration technique: 2.3.1.1.9 AUDIO_FMT_TDM_DSP_A (p. 26)](/docs/rockchip-audio/assets/en-p026-vector03.webp)

<!-- source-page: 26; block: en-0199 -->

###### 2.3.1.1.10 AUDIO_FMT_TDM_DSP_B {#231110-audio_fmt_tdm_dsp_b}

<!-- source-page: 26; block: en-0200 -->

![Source: illustration technique: 2.3.1.1.10 AUDIO_FMT_TDM_DSP_B (p. 26)](/docs/rockchip-audio/assets/en-p026-vector04.webp)

<!-- source-page: 27; block: en-0201 -->

##### 2.3.1.2 Voies multiples {#2312-multi-lanes}

<!-- source-page: 27; block: en-0202 -->

Dans les scénarios Multi Lanes, la disposition des canaux est entrelacée, avec une granularité de 2 CH comme unité. Pour les scénarios avec plus de 2 voies, si les données homologues sont sorties dans l'ordre des voies, un désentrelacement est requis. Vous pouvez appeler directement l'API pour la gérer.

<!-- source-page: 27; block: en-0203 -->

La description suivante décrit la relation de configuration des canaux de Multi Lanes en utilisant TDM16 comme exemple. Il en va de même pour les autres formats.

<!-- source-page: 27; block: en-0204 -->

###### 2.3.1.2.1 TDM16 x 1 {#23121-tdm16-x-1}

<!-- source-page: 27; block: en-0205 -->

![Source: illustration technique: 2.3.1.2.1 TDM16 x 1 (p. 27)](/docs/rockchip-audio/assets/en-p027-vector01.webp)

<!-- source-page: 27; block: en-0206 -->

###### 2.3.1.2.2 TDM16 x 2 {#23122-tdm16-x-2}

<!-- source-page: 27; block: en-0207 -->

![Exemple technique de la source: 2.3.1.2.2 TDM16 x 2 (p. 27)](/docs/rockchip-audio/assets/en-p027-vector02.webp)

<!-- source-page: 27; block: en-0209 -->

###### 2.3.1.2.3 TDM16 x 3 {#23123-tdm16-x-3}

<!-- source-page: 27; block: en-0210 -->

![Source: illustration technique: 2.3.1.2.3 TDM16 x 3 (p. 27)](/docs/rockchip-audio/assets/en-p027-vector05.webp)

<!-- source-page: 28; block: en-0212 -->

###### 2.3.1.2.4 TDM16 x 4 {#23124-tdm16-x-4}

<!-- source-page: 28; block: en-0213 -->

![Illustration technique de la source: 2.3.1.2.4 TDM16 x 4 (p. 28)](/docs/rockchip-audio/assets/en-p028-vector01.webp)

<!-- source-page: 28; block: en-0215 -->

###### 2.3.1.2.5 Ordre vs Entrelacé {#23125-order-vs-interleaved}

<!-- source-page: 28; block: en-0216 -->

La relation correspondante lors de l'interface avec un format commandé est décrite en utilisant TDM16 x 2. Il en va de même pour les autres.

<!-- source-page: 28; block: en-0217 -->

Comme le montre la figure, le signal transmis par le pair est disposé séquentiellement sur la voie. SAI le reçoit de manière entrelacée. La disposition des données reçues est comme indiqué sur la figure et doit être désentrelacée pour être sortie dans un format ordonné.

<!-- source-page: 28; block: en-0218 -->

![Exemple technique de la source : 2.3.1.2.5 Ordre par rapport à Interleaved (p. 28)](/docs/rockchip-audio/assets/en-p028-vector06.webp)

<!-- source-page: 28; block: en-0220 -->

Figure 2-4 Ordre vs Entrelacé

<!-- source-page: 28; block: en-0221 -->

| CH0 | CH1 | CH2 | CH3 | CH4 | CH5 | CH6 | CH7 | CH8 | CH9 | CH10 | CH11 | CH12 | CH13 | CH14 | CH15 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CH16 | CH17 | CH18 | CH19 | CH20 | CH21 | CH22 | CH23 | CH24 | CH25 | CH26 | CH27 | CH28 | CH29 | CH30 | CH31 |

<!-- source-page: 28; block: en-0222 -->

![Exemple technique de la source : 2.3.1.2.5 Ordre par rapport à Interleaved (p. 28)](/docs/rockchip-audio/assets/en-p028-vector11.webp)

<!-- source-page: 28; block: en-0223 -->

| CH0 | CH1 | CH16 | CH17 | CH2 | CH3 | CH18 | CH19 | CH4 | CH5 | CH20 | CH21 | CH6 | CH7 | CH22 | CH23 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CH8 | CH9 | CH24 | CH25 | CH10 | CH11 | CH26 | CH27 | CH12 | CH13 | CH28 | CH29 | CH14 | CH15 | CH30 | CH31 |

<!-- source-page: 28; block: en-0224 -->

Figure 2-5 Désentrelacé

<!-- source-page: 29; block: en-0225 -->

##### 2.3.1.3 Multi-ISC combinées {#2313-multi-sai-combined}

<!-- source-page: 29; block: en-0226 -->

Prend en charge la fusion de plusieurs SAI en un seul SAI pour une utilisation, élargissant ainsi la capacité des voies.

<!-- source-page: 29; block: en-0227 -->

Basé sur un mécanisme à un maître et à plusieurs esclaves, le SoC assure en interne le partage du signal d'horloge.

<!-- source-page: 29; block: en-0228 -->

Seul le maître SAI fournit l'horloge de l'interface. Faites attention à la disposition du matériel.

<!-- source-page: 29; block: en-0229 -->

SAI V5 prend en charge la fusion de flux audio (les versions précédentes fusionnaient les flux audio via DMA)

<!-- source-page: 29; block: en-0230 -->

Exemple : SAI0 + SAI1 + SAI2 formulaire I2S 8TX

<!-- source-page: 29; block: en-0231 -->

![Figure technique de la source: 2.3.1.3 Multi SAI Combiné (p. 29)](/docs/rockchip-audio/assets/en-p029-vector04.webp)

<!-- source-page: 29; block: en-0232 -->

##### 2.3.1.4 Masque de fente {#2314-slot-mask}

<!-- source-page: 29; block: en-0233 -->

SAI prend en charge le masque de slot. Vous pouvez ignorer les données de l'emplacement correspondant en configurant le bit de masque.

<!-- source-page: 29; block: en-0234 -->

Exemple 1: TDM16 x 1 avec masque dernier 2 emplacement

<!-- source-page: 29; block: en-0235 -->

![Illustration technique de la source: 2.3.1.4 Masque à fente (p. 29)](/docs/rockchip-audio/assets/en-p029-vector05.webp)

<!-- source-page: 29; block: en-0236 -->

Exemple 2: TDM16 x 2 avec masque dernier 2 emplacement

<!-- source-page: 29; block: en-0237 -->

![Illustration technique de la source: 2.3.1.4 Masque à fente (p. 29)](/docs/rockchip-audio/assets/en-p029-vector06.webp)

<!-- source-page: 29; block: en-0238 -->

Remarque :

<!-- source-page: 29; block: en-0239 -->

Le masque d'emplacement agit simultanément sur toutes les voies, alors soyez prudent lorsque vous l'utilisez dans des scénarios multi-voies.

<!-- source-page: 30; block: en-0240 -->

##### 2.3.1.5 Paramètres de largeur de fente {#2315-slot-width-settings}

<!-- source-page: 30; block: en-0241 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip, largeur de fente | int | La largeur de l'emplacement par défaut est de 32 bits |

<!-- source-page: 30; block: en-0242 -->

Exemple : la largeur de l'emplacement est de 16 bits, généralement utilisée dans les scénarios BT, équivalente à la propriété bclk-fs d'I2S.

<!-- source-page: 30; block: en-0243 -->

```text
&sai0 {
        rockchip,slot-width = <16>;
};
```

<!-- source-page: 30; block: en-0244 -->

##### 2.3.1.6 Paramètres de mappage complet de la ligne de données {#2316-data-line-full-mapping-settings}

<!-- source-page: 30; block: en-0245 -->

Le matériel peut se connecter à n’importe quelle ligne de données. Configurez les propriétés correspondantes pour corriger l'ordre des canaux ou utilisez path sel pour sélectionner ou vérifier l'exactitude.

<!-- source-page: 30; block: en-0246 -->

| propriété | valeur | Descriptif |
| --- | --- | --- |
| rockchip, sai-tx-route |  | Ordre par défaut : SDO0 &#124; SDO1 &#124; SDO2 &#124; SDO3 |
| rockchip,sai-rx-route |  | Ordre par défaut : SDI0&#124; SDI1 &#124; SDI2 &#124; SDI3 |

<!-- source-page: 30; block: en-0247 -->

Exemple : L'ordre de la chaîne de lecture est "SDO3 &#124; SDO2 &#124; SDO1 &#124; SDO0"

<!-- source-page: 30; block: en-0248 -->

```text
&sai0 {
        rockchip,sai-tx-route = <3 2 1 0>;
};
```

<!-- source-page: 30; block: en-0249 -->

##### 2.3.1.7 paramètres multi-voies {#2317-multi-lanes-settings}

<!-- source-page: 30; block: en-0250 -->

Cette propriété est principalement utilisée pour le TDM à voies multiples. Il peut également être sélectionné ou vérifié pour son exactitude via Lanes Sel.

<!-- source-page: 30; block: en-0251 -->

| propriété | valeur | Descriptif |
| --- | --- | --- |
| rockchip, tdm-tx-lanes | int | Par défaut 1 voie |
| rockchip, tdm-rx-lanes | int | Par défaut 1 voie |

<!-- source-page: 30; block: en-0252 -->

Exemple : tdm-tx x 4, tdm-rx x 2

<!-- source-page: 30; block: en-0253 -->

```text
&sai0 {
        rockchip,tdm-tx-lanes = <4>;
        rockchip,tdm-rx-lanes = <2>;
};
```

<!-- source-page: 31; block: en-0254 -->

##### 2.3.1.8 temps d'attente {#2318-wait-time}

<!-- source-page: 31; block: en-0255 -->

Cette propriété est principalement utilisée pour le mécanisme de timeout en mode esclave. Lorsque l'horloge périphérique est perdue, le framework ASoC expire par défaut après 10 secondes et revient. Cette propriété peut être configurée pour raccourcir le temps d'attente et optimiser l'expérience. Il est recommandé de le définir supérieur ou égal au temps tampon.

<!-- source-page: 31; block: en-0256 -->

| propriété | valeur | Descriptif |
| --- | --- | --- |
| rockchip, sai-tx-temps d'attente-ms | int | 10 s par défaut |
| rockchip, sai-rx-temps d'attente-ms | int | 10 s par défaut |

<!-- source-page: 31; block: en-0257 -->

Exemple : temps de tampon 40ms, temps d'attente 50ms

<!-- source-page: 31; block: en-0258 -->

```text
&sai0 {
        rockchip,sai-tx-wait-time-ms = <50>;
        rockchip,sai-rx-wait-time-ms = <50>;
};
```

<!-- source-page: 31; block: en-0259 -->

##### 2.3.1.9 mclkout / mclkin {#2319-mclkout--mclkin}

<!-- source-page: 31; block: en-0260 -->

mclk prend en charge les fonctions mclkout et mclkin, partageant des broches. Combiné avec le mode sai maître/esclave, les scénarios d'utilisation sont décrits. Si le périphérique n'a pas besoin de mlkk, la connexion peut être omise.

<!-- source-page: 31; block: en-0261 -->

| sai | mlk | Descriptif |
| --- | --- | --- |
| maître | dehors | Le SoC fournit une horloge au périphérique |
| maître | dans | sai utilise une horloge mclkin externe, application typique : horloge audio de même source |
| esclave | dehors | Les périphériques fonctionnent en mode maître, mlkk fourni par SoC |
| esclave | dans | Aucun scénario d'application |

<!-- source-page: 31; block: en-0262 -->

Exemple : mlkout

<!-- source-page: 31; block: en-0263 -->

```text
rk817_codec: codec {
        #sound-dai-cells = <0>;
        compatible = "rockchip,rk817-codec";
        clocks = <&mclkout_sai0>;
        clock-names = "mclk";
        assigned-clocks = <&mclkout_sai0>;
        assigned-clock-rates = <12288000>;
        pinctrl-names = "default";
        pinctrl-0 = <&i2s0m0_mclk>;
        hp-volume = <20>;
        spk-volume = <3>;
        mic-in-differential;
        status = "okay";
};
```

<!-- source-page: 32; block: en-0265 -->

Exemple : mclkin

<!-- source-page: 32; block: en-0266 -->

```text
&sai0 {
        assigned-clocks = <&cru CLK_SAI0>;
        assigned-clock-parents = <&mclkin_i2s0>;
        pinctrl-0 = <&sai0_sdi
                     &sai0_sdo
                     &sai0_lrck
                     &sai0_sclk
                     &sai0_mclk>;
};
&mclkin_sai0 {
        clock-frequency = <24576000>;
        status = "okay";
};
```

<!-- source-page: 32; block: en-0267 -->

##### 2.3.1.10 contrôles {#23110-controls}

<!-- source-page: 32; block: en-0268 -->

Vous pouvez facilement visualiser et définir les modes, protocoles, fonctions, etc., via amixer ou tinymix.

<!-- source-page: 32; block: en-0269 -->

```text
# amixer  -c 0 controls
numid=34,iface=MIXER,name='SAI2 Clk Auto Switch'
numid=5,iface=MIXER,name='SAI2 Receive Mono Slot Select'
numid=6,iface=MIXER,name='SAI2 Receive Mono Switch'
numid=29,iface=MIXER,name='SAI2 Receive PATH0 Source Select'
numid=28,iface=MIXER,name='SAI2 Receive PATH1 Source Select'
numid=27,iface=MIXER,name='SAI2 Receive PATH2 Source Select'
numid=26,iface=MIXER,name='SAI2 Receive PATH3 Source Select'
numid=4,iface=MIXER,name='SAI2 Receive SDIx Select'
numid=2,iface=MIXER,name='SAI2 Receive Start Mode Sel'
numid=11,iface=MIXER,name='SAI2 SDI0 Loopback I2S LR Channel Sel'
numid=15,iface=MIXER,name='SAI2 SDI0 Loopback I2S LR Switch'
numid=19,iface=MIXER,name='SAI2 SDI0 Loopback Src Select'
numid=23,iface=MIXER,name='SAI2 SDI0 Loopback Switch'
numid=10,iface=MIXER,name='SAI2 SDI1 Loopback I2S LR Channel Sel'
numid=14,iface=MIXER,name='SAI2 SDI1 Loopback I2S LR Switch'
numid=18,iface=MIXER,name='SAI2 SDI1 Loopback Src Select'
numid=22,iface=MIXER,name='SAI2 SDI1 Loopback Switch'
numid=9,iface=MIXER,name='SAI2 SDI2 Loopback I2S LR Channel Sel'
numid=13,iface=MIXER,name='SAI2 SDI2 Loopback I2S LR Switch'
numid=17,iface=MIXER,name='SAI2 SDI2 Loopback Src Select'
numid=21,iface=MIXER,name='SAI2 SDI2 Loopback Switch'
numid=8,iface=MIXER,name='SAI2 SDI3 Loopback I2S LR Channel Sel'
numid=12,iface=MIXER,name='SAI2 SDI3 Loopback I2S LR Switch'
numid=16,iface=MIXER,name='SAI2 SDI3 Loopback Src Select'
numid=20,iface=MIXER,name='SAI2 SDI3 Loopback Switch'
numid=25,iface=MIXER,name='SAI2 Sync In Switch'
numid=24,iface=MIXER,name='SAI2 Sync Out Switch'
numid=7,iface=MIXER,name='SAI2 Transmit Mono Switch'
numid=33,iface=MIXER,name='SAI2 Transmit SDO0 Source Select'
numid=32,iface=MIXER,name='SAI2 Transmit SDO1 Source Select'
numid=31,iface=MIXER,name='SAI2 Transmit SDO2 Source Select'
numid=30,iface=MIXER,name='SAI2 Transmit SDO3 Source Select'
numid=3,iface=MIXER,name='SAI2 Transmit SDOx Select'
numid=1,iface=MIXER,name='SAI2 Transmit Start Mode Sel'
numid=35,iface=PCM,name='SAI2 PCM Read Wait Time MS'
numid=36,iface=PCM,name='SAI2 PCM Write Wait Time MS'
```

<!-- source-page: 33; block: en-0271 -->

###### 2.3.1.10.1 sélection de chemin {#231101-path-sel}

<!-- source-page: 33; block: en-0272 -->

sai transmet les données dans l'ordre PATH0~3: quand 1 voie est activée, PATH0 est utilisé; lorsque 2 voies sont activées, PATH0/1 sont utilisés; et ainsi de suite.

<!-- source-page: 33; block: en-0273 -->

PATHx et SDx sont entièrement mappés. Vous pouvez sélectionner SDIx/SDOx pour acheminer les données, offrant ainsi des connexions matérielles flexibles.

<!-- source-page: 33; block: en-0274 -->

```text
numid=29,iface=MIXER,name='SAI2 Receive PATH0 Source Select'
numid=28,iface=MIXER,name='SAI2 Receive PATH1 Source Select'
numid=27,iface=MIXER,name='SAI2 Receive PATH2 Source Select'
numid=26,iface=MIXER,name='SAI2 Receive PATH3 Source Select'
numid=33,iface=MIXER,name='SAI2 Transmit SDO0 Source Select'
numid=32,iface=MIXER,name='SAI2 Transmit SDO1 Source Select'
numid=31,iface=MIXER,name='SAI2 Transmit SDO2 Source Select'
numid=30,iface=MIXER,name='SAI2 Transmit SDO3 Source Select'
```

<!-- source-page: 33; block: en-0275 -->

Exemple : sortie de données au format SAI2 4CH I2S de SDO2/3

<!-- source-page: 33; block: en-0276 -->

```text
# amixer cset iface=MIXER,name='SAI2 Transmit SDO2 Source Select' "From PATH0"
numid=31,iface=MIXER,name='SAI2 Transmit SDO2 Source Select'
  ; type=ENUMERATED,access=rw------,values=1,items=4
  ; Item #0 'From PATH0'
  ; Item #1 'From PATH1'
  ; Item #2 'From PATH2'
  ; Item #3 'From PATH3'
  : values=0
# amixer cset iface=MIXER,name='SAI2 Transmit SDO3 Source Select' "From PATH1"
numid=30,iface=MIXER,name='SAI2 Transmit SDO3 Source Select'
  ; type=ENUMERATED,access=rw------,values=1,items=4
  ; Item #0 'From PATH0'
  ; Item #1 'From PATH1'
  ; Item #2 'From PATH2'
  ; Item #3 'From PATH3'
  : values=1
```

<!-- source-page: 33; block: en-0277 -->

Exemple : entrée de données de format 2CH I2S SAI2 de SDI3

<!-- source-page: 34; block: en-0278 -->

```text
# amixer cset iface=MIXER,name='SAI2 Receive PATH0 Source Select' "From SDI3"
numid=29,iface=MIXER,name='SAI2 Receive PATH0 Source Select'
  ; type=ENUMERATED,access=rw------,values=1,items=4
  ; Item #0 'From SDI0'
  ; Item #1 'From SDI1'
  ; Item #2 'From SDI2'
  ; Item #3 'From SDI3'
  : values=3
```

<!-- source-page: 34; block: en-0279 -->

###### 2.3.1.10.2 sélection des voies {#231102-lanes-sel}

<!-- source-page: 34; block: en-0280 -->

Sélectionnez le nombre de voies SDO et SDI pour utiliser N voies. La valeur par défaut est le mode « Auto ». Au format I2S, il est automatiquement activé en fonction de 2 canaux par voie. En mode TDM, une seule voie sera utilisée dans ce mode. Lorsque le TDM à plusieurs voies est nécessaire, configurez N voies avant que le contrôleur ne fonctionne.

<!-- source-page: 34; block: en-0281 -->

```text
numid=4,iface=MIXER,name='SAI2 Receive SDIx Select'
numid=3,iface=MIXER,name='SAI2 Transmit SDOx Select'
```

<!-- source-page: 34; block: en-0282 -->

Exemple : TDM-TX : 2 voies TDM-RX : 4 voies

<!-- source-page: 34; block: en-0283 -->

```text
# amixer -c 0 cset iface=MIXER,name='SAI2 Transmit SDOx Select' "SDOx2"
numid=3,iface=MIXER,name='SAI2 Transmit SDOx Select'
  ; type=ENUMERATED,access=rw------,values=1,items=5
  ; Item #0 'Auto'
  ; Item #1 'SDOx1'
  ; Item #2 'SDOx2'
  ; Item #3 'SDOx3'
  ; Item #4 'SDOx4'
  : values=2
# amixer -c 0 cset iface=MIXER,name='SAI2 Receive SDIx Select' "SDIx4"
numid=4,iface=MIXER,name='SAI2 Receive SDIx Select'
  ; type=ENUMERATED,access=rw------,values=1,items=5
  ; Item #0 'Auto'
  ; Item #1 'SDIx1'
  ; Item #2 'SDIx2'
  ; Item #3 'SDIx3'
  ; Item #4 'SDIx4'
  : values=4
```

<!-- source-page: 34; block: en-0284 -->

###### 2.3.1.10.3 sélection de bouclage {#231103-loopback-sel}

<!-- source-page: 34; block: en-0285 -->

Prend en charge le bouclage numérique au niveau de la voie. Sélectionnez la source de SDIx à partir de SDOx. Aucune connexion matérielle n'est requise.

<!-- source-page: 35; block: en-0286 -->

```text
numid=19,iface=MIXER,name='SAI2 SDI0 Loopback Src Select'
numid=23,iface=MIXER,name='SAI2 SDI0 Loopback Switch'
numid=18,iface=MIXER,name='SAI2 SDI1 Loopback Src Select'
numid=22,iface=MIXER,name='SAI2 SDI1 Loopback Switch'
numid=17,iface=MIXER,name='SAI2 SDI2 Loopback Src Select'
numid=21,iface=MIXER,name='SAI2 SDI2 Loopback Switch'
numid=16,iface=MIXER,name='SAI2 SDI3 Loopback Src Select'
numid=20,iface=MIXER,name='SAI2 SDI3 Loopback Switch'
```

<!-- source-page: 35; block: en-0287 -->

Exemple : Le signal loopback pour SDI1 provient de SDO3

<!-- source-page: 35; block: en-0288 -->

```text
# amixer -c 0 cset iface=MIXER,name='SAI2 SDI0 Loopback Src Select' "From SDO3"
numid=19,iface=MIXER,name='SAI2 SDI0 Loopback Src Select'
  ; type=ENUMERATED,access=rw------,values=1,items=4
  ; Item #0 'From SDO0'
  ; Item #1 'From SDO1'
  ; Item #2 'From SDO2'
  ; Item #3 'From SDO3'
  : values=3
```

<!-- source-page: 35; block: en-0289 -->

À partir de SAI-V3, la combinaison de bouclage i2s 1mic + 1lp est prise en charge. La prise en charge des puces fait référence à la liste de support SAI.

<!-- source-page: 35; block: en-0290 -->

```text
numid=11,iface=MIXER,name='SAI2 SDI0 Loopback I2S LR Channel Sel'
numid=15,iface=MIXER,name='SAI2 SDI0 Loopback I2S LR Switch'
numid=10,iface=MIXER,name='SAI2 SDI1 Loopback I2S LR Channel Sel'
numid=14,iface=MIXER,name='SAI2 SDI1 Loopback I2S LR Switch'
numid=9,iface=MIXER,name='SAI2 SDI2 Loopback I2S LR Channel Sel'
numid=13,iface=MIXER,name='SAI2 SDI2 Loopback I2S LR Switch'
numid=8,iface=MIXER,name='SAI2 SDI3 Loopback I2S LR Channel Sel'
numid=12,iface=MIXER,name='SAI2 SDI3 Loopback I2S LR Switch'
```

<!-- source-page: 35; block: en-0291 -->

Exemple : données MIC du canal gauche I2S + données de bouclage du canal droit

<!-- source-page: 35; block: en-0292 -->

```text
# amixer -c 0 cset iface=MIXER,name='SAI2 SDI0 Loopback I2S LR Channel Sel' "L:M IC R:LP"
numid=11,iface=MIXER,name='SAI2 SDI0 Loopback I2S LR Channel Sel'
  ; type=ENUMERATED,access=rw------,values=1,items=2
  ; Item #0 'L:MIC R:LP'
  ; Item #1 'L:LP R:MIC'
  : values=0
```

<!-- source-page: 35; block: en-0293 -->

#### 2.3.2 ASRC {#232-asrc}

<!-- source-page: 35; block: en-0294 -->

Utilise actuellement le pilote multicodec pour intégrer ASRC dans le flux audio.

<!-- source-page: 36; block: en-0295 -->

##### 2.3.2.1 Configuration de la carte son {#2321-sound-card-configuration}

<!-- source-page: 36; block: en-0296 -->

1. Activer la configuration

<!-- source-page: 36; block: en-0297 -->

```text
CONFIG_SND_SOC_ROCKCHIP_ASRC=y
```

<!-- source-page: 36; block: en-0298 -->

2. Une fois la carte son configurée avec succès, deux appareils seront générés. Prenez la carte sonore 0 comme exemple:

<!-- source-page: 36; block: en-0299 -->

| Périphérique de carte son | Descriptif |
| --- | --- |
| comment:0,0 | sans asrc |
| comment:0,1 | avec asrc |

<!-- source-page: 36; block: en-0300 -->

Exemple 1 : SAI (esclave) -&gt; ASRC -&gt; MEM

<!-- source-page: 36; block: en-0301 -->

```text
sai0-asrc-sound {
    compatible = "rockchip,multicodecs-card";
    rockchip,card-name = "rockchip,sai0-asrc";
    rockchip,mclk-fs = <256>;
    rockchip,format = "i2s";
    rockchip,cpu = <&sai0>;
    rockchip,asrc = <&asrc0>;
    rockchip,codec = <&dummy_codec>;
    rockchip,bitclock-master = <&dummy_codec>;
    rockchip,frame-master = <&dummy_codec>;
    rockchip,audio-routing =
        "Dummy Playback", "SAI0 Playback",
        "SAI0 Capture", "Dummy Capture",
        "SAI0 Playback", "ASRC0 Playback",
        "ASRC0 Capture", "SAI0 Capture";
};
```

<!-- source-page: 36; block: en-0302 -->

Exemple 2 : SPDIFRX -&gt; ASRC -&gt; MEM

<!-- source-page: 36; block: en-0303 -->

```text
spdifrx0-asrc-sound {
    compatible = "rockchip,multicodecs-card";
    rockchip,card-name = "spdifrx0-asrc";
    rockchip,cpu = <&spdif_rx0>;
    rockchip,asrc = <&asrc0>;
    rockchip,codec = <&dummy_codec>;
    rockchip,audio-routing =
        "Dummy Capture", "Dummy Capture",
        "ASRC0 Capture", "SPDIF_RX0 Capture";
};
```

<!-- source-page: 37; block: en-0304 -->

##### 2.3.2.2 Paramètres de rééchantillonnage {#2322-resample-settings}

<!-- source-page: 37; block: en-0305 -->

Réglez l'horloge de rééchantillonnage sur 48K comme suit :

<!-- source-page: 37; block: en-0306 -->

```text
amixer -c 0 sset 'ASRC0 SET RESAMPLE RATE' 48000
```

<!-- source-page: 37; block: en-0307 -->

##### 2.3.2.3 Paramètres de source d'horloge {#2323-clock-source-settings}

<!-- source-page: 37; block: en-0308 -->

Définissez la source d'horloge de suivi SRC/DST pour ASRC. SRC/DST peut être n’importe quelle combinaison d’horloge locale et d’horloge externe.

<!-- source-page: 37; block: en-0309 -->

Exemple 1: L'horloge SRC d'ASRC vient de SAI0, l'horloge DST vient de ASRC. ASRC gère l'asynchrone entre SAI0 et l'horloge locale.

<!-- source-page: 37; block: en-0310 -->

```text
amixer -c 0 sset 'ASRC0 RX LINK DAI Select' 'sai0'
amixer -c 0 sset 'ASRC0 TX LINK DAI Select' 'asrc0'
```

<!-- source-page: 37; block: en-0311 -->

Exemple 2: L'horloge SRC d'ASRC vient de SAI0, l'horloge DST vient de SAI2. ASRC gère l'asynchrone entre SAI0 et SAI2.

<!-- source-page: 37; block: en-0312 -->

```text
amixer -c 0 sset 'ASRC0 RX LINK DAI Select' 'sai0'
amixer -c 0 sset 'ASRC0 TX LINK DAI Select' 'sai2'
```

<!-- source-page: 37; block: en-0313 -->

##### 2.3.2.4 Enregistrement {#2324-recording}

<!-- source-page: 37; block: en-0314 -->

```text
amixer -c 0 sset 'ASRC0 SET RESAMPLE RATE' 48000
amixer -c 0 sset 'ASRC0 RX LINK DAI Select' 'sai0'
amixer -c 0 sset 'ASRC0 TX LINK DAI Select' 'asrc0'
arecord -D hw:0,1 --period-size=1024 --buffer-size=4096 -r 48000 -c 2 -f s16_le r.wav
```

<!-- source-page: 37; block: en-0315 -->

##### 2.3.2.5 Lecture {#2325-playback}

<!-- source-page: 37; block: en-0316 -->

```text
amixer -c 0 sset 'ASRC0 SET RESAMPLE RATE' 48000
amixer -c 0 sset 'ASRC0 RX LINK DAI Select' 'asrc0'
amixer -c 0 sset 'ASRC0 TX LINK DAI Select' 'sai0'
aplay -D hw:0,1 --period-size=1024 --buffer-size=4096 r.wav
```

<!-- source-page: 38; block: en-0317 -->

#### 2.3.3 I2S {#233-i2s}

<!-- source-page: 38; block: en-0318 -->

##### 2.3.3.1 Configuration du format du protocole {#2331-protocol-format-configuration}

<!-- source-page: 38; block: en-0319 -->

La configuration du format de protocole est réalisée en analysant le DTS par le pilote de machine, puis en invoquant l'API set_fmt pour définir le format de protocole du contrôleur. Pour la carte simple, veuillez consulter la section Carte simple.

<!-- source-page: 38; block: en-0320 -->

##### 2.3.3.2 Configuration Maître / Esclave {#2332-master--slave-configuration}

<!-- source-page: 38; block: en-0321 -->

La configuration maître / esclave est réalisée en analysant le DTS par le pilote de machine, puis en invoquant l'API set_fmt pour définir le format de protocole du contrôleur. Pour la carte simple, veuillez consulter la section Carte simple.

<!-- source-page: 38; block: en-0322 -->

##### 2.3.3.3 Configuration d'inversion de phase d'horloge {#2333-clock-phase-inversion-configuration}

<!-- source-page: 38; block: en-0323 -->

La configuration d'inversion de phase d'horloge est réalisée en analysant le DTS par le pilote de machine, puis en invoquant l'API set_fmt pour définir le format de protocole du contrôleur. Pour la carte simple, veuillez consulter la section Carte simple.

<!-- source-page: 38; block: en-0324 -->

##### 2.3.3.4 Configuration de blacklk-fs {#2334-bclk-fs-configuration}

<!-- source-page: 38; block: en-0325 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip,bclk-fs | int | La valeur par défaut de bclk est 64 fois le taux d'échantillonnage |

<!-- source-page: 38; block: en-0326 -->

Exemple : bclk est 32 fois le taux d'échantillonnage

<!-- source-page: 38; block: en-0327 -->

```text
&i2s0 {
        rockchip,bclk-fs = <32>;
};
```

<!-- source-page: 38; block: en-0328 -->

##### 2.3.3.5 Configuration d'horloge de haute précision {#2335-high-precision-clock-configuration}

<!-- source-page: 38; block: en-0329 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| Rockchip, Mclk-calibrer | booléen | Prend en charge l'horloge de haute précision et la compensation d'horloge, veuillez vous référer à la compensation d'horloge audio |

<!-- source-page: 39; block: en-0330 -->

##### 2.3.3.6 temps d'attente {#2336-wait-time}

<!-- source-page: 39; block: en-0331 -->

Cette propriété est principalement utilisée pour le mécanisme de timeout en mode esclave. Lorsque l'horloge périphérique est perdue, le framework ASoC expire par défaut après 10 secondes et revient. Cette propriété peut être configurée pour raccourcir le temps d'attente et optimiser l'expérience. Il est recommandé de le définir supérieur ou égal au temps tampon.

<!-- source-page: 39; block: en-0332 -->

| propriété | valeur | Descriptif |
| --- | --- | --- |
| rockchip, i2s-tx-temps d'attente-ms | int | 10 s par défaut |
| rockchip,i2s-rx-temps d'attente-ms | int | 10 s par défaut |

<!-- source-page: 39; block: en-0333 -->

Exemple : temps de tampon 40ms, temps d'attente 50ms

<!-- source-page: 39; block: en-0334 -->

```text
&i2s0 {
        rockchip,i2s-tx-wait-time-ms = <50>;
        rockchip,i2s-rx-wait-time-ms = <50>;
};
```

<!-- source-page: 39; block: en-0335 -->

##### 2.3.3.7 Autres {#2337-others}

<!-- source-page: 39; block: en-0336 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip, sans moteur DMA | booléen | Utilisé pour Multi-DAI, veuillez vous référer au pilote Combo DAI |
| rockchip, lecture uniquement | booléen | Prend uniquement en charge la fonction de lecture |
| rockchip, capture uniquement | booléen | Prend uniquement en charge la fonction de capture |

<!-- source-page: 39; block: en-0337 -->

##### 2.3.3.8 mclkout / mclkin {#2338-mclkout--mclkin}

<!-- source-page: 39; block: en-0338 -->

mclk prend en charge les fonctions mclkout et mclkin, partageant des broches. Combiné avec le mode maître/esclave du i2s, les scénarios d'utilisation sont décrits. Si le périphérique n'a pas besoin de mlkk, la connexion peut être omise.

<!-- source-page: 39; block: en-0339 -->

| i2s | mlk | Descriptif |
| --- | --- | --- |
| maître | dehors | Le SoC fournit une horloge au périphérique |
| maître | dans | i2s utilise une horloge mclkin externe, application typique : horloge audio de même source |
| esclave | dehors | Les périphériques fonctionnent en mode maître, mlkk fourni par SoC |
| esclave | dans | Aucun scénario d'application |

<!-- source-page: 39; block: en-0340 -->

Exemple : mlkout

<!-- source-page: 39; block: en-0341 -->

```text
rk817_codec: codec {
        #sound-dai-cells = <0>;
        compatible = "rockchip,rk817-codec";
        clocks = <&mclkout_i2s0>;
        clock-names = "mclk";
        assigned-clocks = <&mclkout_i2s0>;
        assigned-clock-rates = <12288000>;
        pinctrl-names = "default";
        pinctrl-0 = <&i2s0m0_mclk>;
        hp-volume = <20>;
        spk-volume = <3>;
        mic-in-differential;
        status = "okay";
};
```

<!-- source-page: 40; block: en-0343 -->

Exemple : mclkin

<!-- source-page: 40; block: en-0344 -->

```text
&i2s3_2ch {
        assigned-clocks = <&cru CLK_I2S3_2CH>;
        assigned-clock-parents = <&mclkin_i2s3>;
        pinctrl-0 = <&i2s3_sdi
                     &i2s3_sdo
                     &i2s3_lrck
                     &i2s3_sclk
                     &i2s3_mclk>;
};
&mclkin_i2s3 {
        clock-frequency = <24576000>;
        status = "okay";
};
```

<!-- source-page: 40; block: en-0345 -->

Pour plus de détails, veuillez consulter : kernel/Documentation/devicetree/bindings/sound/rockchip-i2s.txt

<!-- source-page: 40; block: en-0346 -->

#### 2.3.4 I2S-TDM {#234-i2s-tdm}

<!-- source-page: 40; block: en-0347 -->

En plus des fonctions prises en charge par le contrôleur I2S, le contrôleur I2S-TDM ajoute également la prise en charge des fonctionnalités suivantes

<!-- source-page: 41; block: en-0348 -->

##### 2.3.4.1 Configuration du partage d'horloge TX/RX {#2341-txrx-clock-sharing-configuration}

<!-- source-page: 41; block: en-0349 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip,clk-trcm | 0 | TX/RX sont logiquement indépendants et utilisent leurs propres horloges, et il existe deux ensembles d'horloges sur IO |
| rockchip,clk-trcm | 1 | TX/RX sont logiquement synchronisés et partagent l'horloge de TX. Il n'y a que l'horloge de TX sur l'IO |
| rockchip,clk-trcm | 2 | TX/RX sont logiquement synchronisés et partagent l'horloge de RX. Il n'y a que l'horloge de RX sur l'IO |

<!-- source-page: 41; block: en-0350 -->

Exemple : définir pour partager le mode d'horloge TX.

<!-- source-page: 41; block: en-0351 -->

```text
&i2s0 {
        rockchip,clk-trcm = <1>;
};
```

<!-- source-page: 41; block: en-0352 -->

##### 2.3.4.2 Configuration du remappage des voies de données {#2342-data-lane-remapping-configuration}

<!-- source-page: 41; block: en-0353 -->

La conception matérielle peut se connecter à n'importe quel SDOx/SDIx, et le logiciel peut remapper la relation entre le PATHx et le SDOx/SDIx.

<!-- source-page: 41; block: en-0354 -->

| propriété | valeur | Descriptif |
| --- | --- | --- |
| rockchip,i2s-tx-route | &lt;int int int int&gt; | Ordre par défaut : SDO0 &#124; SDO1 &#124; SDO2 &#124; SDO3 |
| rockchip, i2s-rx-route | &lt;int int int int&gt; | Ordre par défaut : SDI0&#124; SDI1 &#124; SDI2 &#124; SDI3 |

<!-- source-page: 41; block: en-0355 -->

Exemple : L'ordre des canaux de lecture est organisé comme suit : « SDO3 &#124; SDO2 &#124; SDO1 &#124; SDO0 ».

<!-- source-page: 41; block: en-0356 -->

```text
&i2s0 {
        rockchip,i2s-tx-route = <3 2 1 0>;
};
```

<!-- source-page: 41; block: en-0357 -->

##### 2.3.4.3 Configuration du mode demi-trame TDM {#2343-tdm-half-frame-mode-configuration}

<!-- source-page: 41; block: en-0358 -->

| propriété | valeur | Descriptif |
| --- | --- | --- |
| rockchip, tdm-fsync-demi-cadre | booléen | En mode TDM I2S, l'horloge d'image prend en charge les formats demi-image et image longue, format d'image longue par défaut. |

<!-- source-page: 41; block: en-0359 -->

Exemple : format demi-image

<!-- source-page: 42; block: en-0360 -->

```text
&i2s0 {
        rockchip,tdm-fsync-half-frame;
};
```

<!-- source-page: 42; block: en-0361 -->

##### 2.3.4.4 Configuration des emplacements TDM {#2344-tdm-slots-configuration}

<!-- source-page: 42; block: en-0362 -->

Le pilote a implémenté l'API set_tdm_slot , et le pilote de machine analyse les propriétés DTS et appelle l'API set_tdm_slot pour définir les fentes correspondantes du contrôleur. Pour la carte simple, veuillez consulter la section Carte simple.

<!-- source-page: 42; block: en-0363 -->

##### 2.3.4.5 mclkout / mclkin {#2345-mclkout--mclkin}

<!-- source-page: 42; block: en-0364 -->

mclk prend en charge les fonctions mclkout et mclkin, partageant des broches. Combiné avec le mode maître/esclave d'i2stdm, les scénarios d'utilisation sont décrits. Si le périphérique n'a pas besoin de mlkk, la connexion peut être omise.

<!-- source-page: 42; block: en-0365 -->

| i2stdm | mlk | Descriptif |
| --- | --- | --- |
| maître | dehors | Le SoC fournit une horloge au périphérique |
| maître | dans | i2stdm utilise une horloge mclkin externe, application typique : horloge audio de même source |
| esclave | dehors | Les périphériques fonctionnent en mode maître, mlkk fourni par SoC |
| esclave | dans | Aucun scénario d'application |

<!-- source-page: 42; block: en-0366 -->

Exemple : mlkout

<!-- source-page: 42; block: en-0367 -->

```text
rk817_codec: codec {
        #sound-dai-cells = <0>;
        compatible = "rockchip,rk817-codec";
        clocks = <&mclkout_i2s0>;
        clock-names = "mclk";
        assigned-clocks = <&mclkout_i2s0>;
        assigned-clock-rates = <12288000>;
        pinctrl-names = "default";
        pinctrl-0 = <&i2s0m0_mclk>;
        hp-volume = <20>;
        spk-volume = <3>;
        mic-in-differential;
        status = "okay";
};
```

<!-- source-page: 42; block: en-0368 -->

Exemple : mclkin

<!-- source-page: 42; block: en-0369 -->

```text
&i2s0_8ch {
        assigned-clocks = <&cru CLK_I2S0_8CH_TX>, <&cru CLK_I2S0_8CH_RX>;
        assigned-clock-parents = <&mclkin_i2s0>, <&mclkin_i2s0>;
        pinctrl-0 = <&i2s0_sdi0
                     &i2s0_sdo0
                     &i2s0_lrck
                     &i2s0_sclk
                     &i2s0_mclk>;
};
&mclkin_i2s0 {
        clock-frequency = <24576000>;
        status = "okay";
};
```

<!-- source-page: 43; block: en-0371 -->

Pour plus de détails, veuillez consulter: noyau/Documentation/devicetree/bindings/sound/rockchip,i2s-tdm.txt

<!-- source-page: 43; block: en-0372 -->

#### 2.3.5 MPD {#235-pdm}

<!-- source-page: 43; block: en-0373 -->

##### 2.3.5.1 Configuration du remappage des voies de données {#2351-data-lane-remapping-configuration}

<!-- source-page: 43; block: en-0374 -->

La conception matérielle peut se connecter à n’importe quel SDIx et le logiciel peut remapper la relation entre PATHx et SDIx.

<!-- source-page: 43; block: en-0375 -->

| propriété | valeur | Descriptif |
| --- | --- | --- |
| rockchip, carte du chemin | &lt;int int int int&gt; | Ordre par défaut : SDI0 &#124; SDI1 &#124; SDI2 &#124; SDI3 |

<!-- source-page: 43; block: en-0376 -->

Exemple : Ordre de canal d'enregistrement organisé comme "SDI3 &#124; SDI2 &#124; SDI1 &#124; SDI0"

<!-- source-page: 43; block: en-0377 -->

```text
&pdm_8ch {
        rockchip,path-map = <3 2 1 0>;
};
```

<!-- source-page: 43; block: en-0378 -->

##### 2.3.5.2 Configuration d'horloge de haute précision {#2352-high-precision-clock-configuration}

<!-- source-page: 43; block: en-0379 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| Rockchip, Mclk-calibrer | booléen | Prend en charge l'horloge de haute précision et la compensation d'horloge, veuillez vous référer à la compensation d'horloge audio |

<!-- source-page: 43; block: en-0380 -->

##### 2.3.5.3 Autres {#2353-others}

<!-- source-page: 43; block: en-0381 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip, sans moteur DMA | booléen | Utilisé pour Multi-DAI, veuillez vous référer au pilote Combo DAI |

<!-- source-page: 43; block: en-0382 -->

Pour plus de détails, veuillez consulter: noyau/Documentation/devicetree/bindings/sound/rockchip,pdm.txt

<!-- source-page: 44; block: en-0383 -->

#### 2.3.6 DCODEC {#236-dcodec}

<!-- source-page: 44; block: en-0384 -->

##### 2.3.6.1 Mode de synchronisation de l'horloge {#2361-clock-synchronization-mode}

<!-- source-page: 44; block: en-0385 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip, mode clk-sync | booléen | Par défaut, il fonctionne en mode asynchrone, ce qui signifie que les horloges ADC/DAC sont indépendantes. |

<!-- source-page: 44; block: en-0386 -->

Exemple : définir le mode de synchronisation de l'horloge, partager l'horloge ADC

<!-- source-page: 44; block: en-0387 -->

```text
&dig_acodec {
        rockchip,clk-sync-mode;
};
```

<!-- source-page: 44; block: en-0388 -->

##### 2.3.6.2 Mode de sortie DSM {#2362-dsm-output-mode}

<!-- source-page: 44; block: en-0389 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip, mode de sortie PWM | booléen | Conduisez PA directement avec un circuit RC |

<!-- source-page: 44; block: en-0390 -->

Exemple : définir le mode de sortie DSM PWM et basculer IOMUX sur la sortie différentielle PWM.

<!-- source-page: 44; block: en-0391 -->

```text
&dig_acodec {
        rockchip,pwm-output-mode;
        pinctrl-names = "default";
        pinctrl-0 = <&audiopwmoutdiff_pins>;
};
```

<!-- source-page: 44; block: en-0392 -->

La référence matérielle est indiquée dans la figure 2-2 :

<!-- source-page: 44; block: en-0393 -->

![Illustration technique de la source: 2.3.6.2 Mode de sortie DSM (p. 44)](/docs/rockchip-audio/assets/en-p044-fig01.webp)

<!-- source-page: 44; block: en-0394 -->

Figure 2-6 Référence de sortie DSM PWM

<!-- source-page: 45; block: en-0395 -->

Pour plus de détails, veuillez consulter :

<!-- source-page: 45; block: en-0396 -->

noyau/Documentation/devicetree/liants/sound/rockchip,codec-digital.txt

<!-- source-page: 45; block: en-0397 -->

#### 2.3.7 VAD {#237-vad}

<!-- source-page: 45; block: en-0398 -->

##### 2.3.7.1 Configuration des sources audio {#2371-audio-source-configuration}

<!-- source-page: 45; block: en-0399 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip,audio-src | poignée | Définir la source audio pour la détection vocale |

<!-- source-page: 45; block: en-0400 -->

La source audio utilisée pour la détection vocale provient de DAI, et les sources audio prises en charge par les différentes puces sont différentes, comme le montre le tableau suivant :

<!-- source-page: 45; block: en-0401 -->

| SoC | Source audio |
| --- | --- |
| RK1808 | I2S0, I2S1, PDM |
| RK3308 | I2S_8CH_0, I2S_8CH_1, I2S_8CH_2, I2S_8CH_3, PDM_8CH |
| RK3568/RK3566 | I2S1_8CH, I2S2_2CH, I2S3_2CH |

<!-- source-page: 45; block: en-0402 -->

Exemple : VAD utilise PDM_8CH comme source audio sur RK3308

<!-- source-page: 45; block: en-0403 -->

```text
&vad {
        rockchip,audio-src = <&pdm_8ch>;
};
```

<!-- source-page: 45; block: en-0404 -->

##### 2.3.7.2 Détecter la configuration du canal {#2372-detect-channel-configuration}

<!-- source-page: 45; block: en-0405 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip, canal det | int | Définir le canal utilisé pour la détection, canal par défaut 0 |

<!-- source-page: 45; block: en-0406 -->

Exemple : VAD utilise le canal 2 comme canal de détection sur RK3308

<!-- source-page: 45; block: en-0407 -->

```text
&vad {
        rockchip,det-channel = <2>;
};
```

<!-- source-page: 46; block: en-0408 -->

##### 2.3.7.3 Configuration du mode de stockage des données {#2373-data-storage-mode-configuration}

<!-- source-page: 46; block: en-0409 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip, mode | 0 | Les données audio sont mises en mémoire tampon uniquement après que le VAD ait détecté un signal vocal. |
| rockchip, mode | 1 | Une fois le VAD activé, les données audio sont immédiatement mises en mémoire tampon. |
| rockchip, mode | 2 | Ne mettez aucune donnée audio en mémoire tampon. |

<!-- source-page: 46; block: en-0410 -->

Exemple : VAD utilise le mode 1 sur RK3308

<!-- source-page: 46; block: en-0411 -->

```text
&vad {
        rockchip,mode = <1>;
};
```

<!-- source-page: 46; block: en-0412 -->

Remarque :

<!-- source-page: 46; block: en-0413 -->

Afin de garantir que l'application post-ASR puisse obtenir les données audio complètes, il est recommandé d'utiliser le mode 1. Les données mises en mémoire tampon sont stockées dans le tampon circulaire de la SRAM. Une fois que le VAD a réveillé le système, les données audio mises en mémoire tampon sur la SRAM sont fusionnées dans le flux audio, et cette partie du traitement des données est transparente pour l'application.

<!-- source-page: 46; block: en-0414 -->

##### 2.3.7.4 Configuration de la taille du tampon {#2374-buffer-size-configuration}

<!-- source-page: 46; block: en-0415 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip, tampon-temps-ms | int | Définissez la taille du tampon VAD, la taille est égale à : fréquence d'échantillonnage * largeur de bit * canal * temps. |

<!-- source-page: 46; block: en-0416 -->

Exemple : définissez la durée du tampon sur 100ms, soit 204 800 octets dans des conditions de 16 k, 16 bits, 8 ch.

<!-- source-page: 46; block: en-0417 -->

```text
&vad {
        rockchip,buffer-time-ms = <100>;
};
```

<!-- source-page: 46; block: en-0418 -->

Remarque : L'augmentation de la taille du tampon augmentera en conséquence la latence de l'application ASR. De plus, la SRAM du système est limitée, alors ajustez-la avec prudence. La stratégie d'ajustement consiste à « garantir l'intégrité des données », c'est-à-dire que la taille du tampon doit couvrir le temps de « prise de contrôle de l'application de réveil -&gt; ». Si cette partie du temps est trop longue, merci de l'optimiser.

<!-- source-page: 46; block: en-0419 -->

Pour plus de détails, veuillez consulter: noyau/Documentation/devicetree/bindings/sound/rockchip,vad.txt

<!-- source-page: 47; block: en-0420 -->

### 2.4 Développement de pilotes DAI combinés {#24-combo-dai-driver-development}

<!-- source-page: 47; block: en-0421 -->

#### 2.4.1 Configuration du sous-Dai {#241-sub-dai-configuration}

<!-- source-page: 47; block: en-0422 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| estrade | &lt;handle&gt;... | Le Sub-DAI est utilisé pour se combiner avec d’autres Sub-DAI pour former un DAI combiné. La propriété "rockchip,no-dmaengine" est utilisée par Sub-DAI pour supprimer le moteur DMA associé, puis unifier l'enregistrement et la liaison par le framework Combo DAI. |

<!-- source-page: 47; block: en-0423 -->

Exemple : Combiner i2s_8ch_2 et pdm_8ch en Combo DAI

<!-- source-page: 47; block: en-0424 -->

```text
&i2s_8ch_2 {
        status = "okay";
        rockchip,no-dmaengine;
};
&pdm_8ch {
        status = "okay";
        rockchip,no-dmaengine;
};
&multi-dais {
        dais = <&i2s_8ch_2>, <&pdm_8ch>;
};
```

<!-- source-page: 47; block: en-0425 -->

#### 2.4.2 Configuration du mappage des canaux {#242-channel-mapping-configuration}

<!-- source-page: 47; block: en-0426 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| capture, mappage de canaux | &lt;int ...&gt; | Le nombre de canaux de capture pour chaque sous-DAI utilisé pour la combinaison |
| lecture, mappage de canaux | &lt;int ...&gt; | Le nombre de canaux de lecture pour chaque sous-DAI utilisé pour la combinaison |

<!-- source-page: 47; block: en-0427 -->

Exemple : Lecture stéréo et capture 8 canaux (microphone 6 canaux + bouclage 2 canaux).

<!-- source-page: 47; block: en-0428 -->

```text
&multi-dais {
        dais = <&i2s_8ch_2>, <&pdm_8ch>;
        playback,channel-mapping = <2 0>;
        capture,channel-mapping = <2 6>;
};
```

<!-- source-page: 48; block: en-0429 -->

#### 2.4.3 Configuration Maître / Esclave {#243-master--slave-configuration}

<!-- source-page: 48; block: en-0430 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| bitclock-maître | &lt;int ...&gt; | Définissez le périphérique qui fournit l'horloge binaire, 1 indiquant que le périphérique fournit l'horloge, c'est-à-dire le maître. |
| maître du cadre | &lt;int ...&gt; | Définissez le périphérique qui fournit l'horloge de trame, 1 indiquant que le périphérique fournit l'horloge, c'est-à-dire le maître. |

<!-- source-page: 48; block: en-0431 -->

Exemple 1: Combiner i2s_8ch_2 et pdm_8ch pour former une carte son 8 canaux (réseau de microphones et de boucles). i2s_8ch_2 peut être configuré en mode maître/esclave, et dans cet exemple, il est défini comme le maître alors que pdm ne prend en charge que le mode maître.

<!-- source-page: 48; block: en-0432 -->

```text
&multi-dais {
        dais = <&i2s_8ch_2>, <&pdm_8ch>;
        capture,channel-mapping = <2 6>;
        playback,channel-mapping = <2 0>;
        bitclock-master = <1 1>;
        frame-master = <1 1>;
};
```

<!-- source-page: 48; block: en-0433 -->

Exemple 2 : Combiner deux I2S pour former 16 canaux, un comme maître et un comme esclave. Le matériel externe doit connecter le DAI qui fournit l'horloge à chaque DAI esclave.

<!-- source-page: 48; block: en-0434 -->

```text
&multi-dais {
        dais = <&i2s_8ch_0>, <&i2s_8ch_1>;
        capture,channel-mapping = <8 8>;
        playback,channel-mapping = <8 8>;
        bitclock-master = <1 0>;
        frame-master = <1 0>;
};
```

<!-- source-page: 48; block: en-0435 -->

Exemple 3 : Combinaison de deux interfaces I2S pour former 16 canaux, tous deux réglés en mode esclave, et l'horloge est fournie par le codec qui fait office de maître.

<!-- source-page: 48; block: en-0436 -->

```text
&multi-dais {
        dais = <&i2s_8ch_0>, <&i2s_8ch_1>;
        capture,channel-mapping = <8 8>;
        playback,channel-mapping = <8 8>;
        bitclock-master = <0 0>;
        frame-master = <0 0>;
};
```

<!-- source-page: 49; block: en-0437 -->

#### 2.4.4 Configuration d'inversion de phase d'horloge {#244-clock-phase-inversion-configuration}

<!-- source-page: 49; block: en-0438 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| inversion bitclock | &lt;int ...&gt; | 1 indique une horloge binaire inversée |
| inversion de trame | &lt;int ...&gt; | 1 indique une horloge de trame inversée |

<!-- source-page: 49; block: en-0439 -->

Exemple : inversez les horloges de tous les sous-DAI.

<!-- source-page: 49; block: en-0440 -->

```text
&multi-dais {
        dais = <&i2s_8ch_0>, <&i2s_8ch_1>;
        bitclock-inversion = <1 1>;
        frame-inversion = <1 1>;
};
```

<!-- source-page: 49; block: en-0441 -->

#### 2.4.5 Exemples {#245-examples}

<!-- source-page: 49; block: en-0442 -->

Exemple 1: Microphone PDM PDM RK3308 + capture stéréo + lecture stéréo + détection vocale VAD

<!-- source-page: 49; block: en-0443 -->

```text
multi_dais: multi-dais {
        status = "okay";
        compatible = "rockchip,multi-dais";
        dais = <&i2s_8ch_2>, <&pdm_8ch>;
        capture,channel-mapping = <2 6>;
        playback,channel-mapping = <2 0>;
        bitclock-master = <1 1>;
        frame-master = <1 1>;
        bitclock-inversion = <0 0>;
        frame-inversion = <0 0>;
        rockchip,grf = <&grf>;
};
&i2s_8ch_2 {
        status = "okay";
        rockchip,no-dmaengine;
};
&pdm_8ch {
        status = "okay";
        rockchip,no-dmaengine;
};
vad-sound {
        status = "okay";
        compatible = "rockchip,multicodecs-card";
        rockchip,card-name = "rockchip,rk3308-vad";
        rockchip,cpu = <&multi_dais>;
        rockchip,codec = <&acodec>, <&vad>;
};
```

<!-- source-page: 50; block: en-0445 -->

Exemple 2: RK3308 SoundBar I2S_8CH_0 + I2S_8CH_1 combiné pour une sortie 16 canaux

<!-- source-page: 50; block: en-0446 -->

```text
&i2s_8ch_0 {
        #sound-dai-cells = <0>;
        rockchip,no-dmaengine;
};
&i2s_8ch_1 {
        #sound-dai-cells = <0>;
        rockchip,no-dmaengine;
        pinctrl-names = "default";
        pinctrl-0 = <&i2s_8ch_1_m0_sdo0
                     &i2s_8ch_1_m0_sdo1_sdi3
                     &i2s_8ch_1_m0_sdo2_sdi2
                     &i2s_8ch_1_m0_sdo3_sdi1
                     &i2s_8ch_1_m0_sdi0>;
};
i2s_16ch_dais: i2s-16ch-dais {
        compatible = "rockchip,rk3308-multi-dais", "rockchip,multi-dais";
        dais = <&i2s_8ch_0>, <&i2s_8ch_1>;
        capture,channel-mapping = <8 8>;
        playback,channel-mapping = <8 8>;
        bitclock-master = <1 0>;
        frame-master = <1 0>;
        rockchip,grf = <&grf>;
};
```

<!-- source-page: 50; block: en-0447 -->

Pour plus de détails, veuillez consulter: noyau/Documentation/devicetree/bindings/sound/rockchip,multidais.txt

<!-- source-page: 50; block: en-0448 -->

### 2.5 Développement de pilotes CODEC {#25-codec-driver-development}

<!-- source-page: 50; block: en-0449 -->

Veuillez vous référer à : Documentation du sous-système Linux Sound

<!-- source-page: 50; block: en-0450 -->

### 2.6 Développement de pilotes de machine {#26-machine-driver-development}

<!-- source-page: 50; block: en-0451 -->

L'objectif principal de cette section est de décrire les étapes d'ajout d'une carte son avec des exemples pratiques.

<!-- source-page: 50; block: en-0452 -->

#### 2.6.1 Pilote de carte simple {#261-simple-card-driver}

<!-- source-page: 50; block: en-0453 -->

Simple Card est un pilote machine à usage général pour ASoC qui peut être adapté à la plupart des cartes son standard.

<!-- source-page: 51; block: en-0454 -->

##### 2.6.1.1 Configuration du format de protocole {#2611-protocol-format-configuration}

<!-- source-page: 51; block: en-0455 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| carte audio simple, format | chaîne | Définir le format du protocole |

<!-- source-page: 51; block: en-0456 -->

| Formater | Descriptif |
| --- | --- |
| i2s | format standard i2s |
| right_j | format i2s justifié à droite |
| left_j | format i2s justifié à gauche |
| dsp_a | délai pcm 1 bit |
| dsp_b | pcm sans délai |
| pdm | format PDM |

<!-- source-page: 51; block: en-0457 -->

Exemple : définir le format i2s justifié à gauche

<!-- source-page: 51; block: en-0458 -->

```text
audiopwmout_diff: audiopwmout-diff {
        compatible = "simple-audio-card";
        ....
        simple-audio-card,format = "left_j";
        simple-audio-card,cpu {
                sound-dai = <&i2s3_2ch>;
        };
        master: simple-audio-card,codec {
                sound-dai = <&dig_acodec>;
        };
};
```

<!-- source-page: 51; block: en-0459 -->

##### 2.6.1.2 Configuration mlk-fs {#2612-mclk-fs-configuration}

<!-- source-page: 51; block: en-0460 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| carte-audio simple, mlk-fs | int | Par défaut, mlkk est 256 fois la fréquence d'échantillonnage |

<!-- source-page: 51; block: en-0461 -->

Exemple : mlkk est 512 fois la fréquence d'échantillonnage.

<!-- source-page: 52; block: en-0462 -->

```text
audiopwmout_diff: audiopwmout-diff {
        compatible = "simple-audio-card";
        ....
        simple-audio-card,mclk-fs = <512>;
        simple-audio-card,cpu {
                sound-dai = <&i2s3_2ch>;
        };
        master: simple-audio-card,codec {
                sound-dai = <&dig_acodec>;
        };
};
```

<!-- source-page: 52; block: en-0463 -->

##### 2.6.1.3 Configuration Maître / Esclave {#2613-master--slave-configuration}

<!-- source-page: 52; block: en-0464 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| carte audio simple, bitclock-master | poignée | Définissez l'appareil qui fournit l'horloge binaire, par défaut DAI fournit l'horloge |
| carte-audio simple, frame-master | poignée | Définissez l'appareil qui fournit l'horloge de trame, par défaut, DAI fournit l'horloge |

<!-- source-page: 52; block: en-0465 -->

Exemple : DAI agit en mode esclave, CODEC agit en mode maître

<!-- source-page: 52; block: en-0466 -->

```text
audiopwmout_diff: audiopwmout-diff {
        compatible = "simple-audio-card";
        ....
        simple-audio-card,bitclock-master = <&master>;
        simple-audio-card,frame-master = <&master>;
        simple-audio-card,cpu {
                sound-dai = <&i2s3_2ch>;
        };
        master: simple-audio-card,codec {
                sound-dai = <&dig_acodec>;
        };
};
```

<!-- source-page: 52; block: en-0467 -->

##### 2.6.1.4 Configuration d'inversion de phase d'horloge {#2614-clock-phase-inversion-configuration}

<!-- source-page: 52; block: en-0468 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| carte audio simple, inversion bitclock | booléen | Horloge binaire inversée |
| carte audio simple, inversion de trame | booléen | Horloge à cadre inversé |

<!-- source-page: 52; block: en-0469 -->

Exemple : bclk et lrck sont tous deux inversés.

<!-- source-page: 53; block: en-0470 -->

```text
audiopwmout_diff: audiopwmout-diff {
        compatible = "simple-audio-card";
        ...
        simple-audio-card,bitclock-inversion;
        simple-audio-card,frame-inversion;
        simple-audio-card,cpu {
                sound-dai = <&i2s3_2ch>;
        };
        simple-audio-card,codec {
                sound-dai = <&dig_acodec>;
        };
};
```

<!-- source-page: 53; block: en-0471 -->

##### 2.6.1.5 Configuration des emplacements TDM {#2615-tdm-slots-configuration}

<!-- source-page: 53; block: en-0472 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| dai-tdm-slot-num | int | Définir le nombre d'emplacements |
| dai-tdm-slot-largeur | int | Définir la largeur de bits de l'emplacement |

<!-- source-page: 53; block: en-0473 -->

Exemple : la largeur de bits de l'emplacement est de 32 bits, 8 emplacements

<!-- source-page: 53; block: en-0474 -->

```text
i2s-dmic-array {
        compatible = "simple-audio-card";
        ...
        simple-audio-card,mclk-fs = <256>;
        simple-audio-card,cpu {
                sound-dai = <&i2s_8ch_0>;
                dai-tdm-slot-num = <8>;
                dai-tdm-slot-width = <32>;
        };
        simple-audio-card,codec {
                sound-dai = <&dummy_codec>;
        };
};
```

<!-- source-page: 53; block: en-0475 -->

Remarque : mclk-fs est égal à [slot num] * [slot-width], ou un multiple pair de celui-ci.

<!-- source-page: 53; block: en-0476 -->

Pour plus de détails, veuillez consulter : kernel/Documentation/devicetree/bindings/sound/simple-card.txt

<!-- source-page: 53; block: en-0477 -->

##### 2.6.1.6 Exemple d'ajout d'une carte son {#2616-example-of-adding-a-sound-card}

<!-- source-page: 53; block: en-0478 -->

1. Portez ou écrivez un pilote de codec.

<!-- source-page: 53; block: en-0479 -->

```text
sound/soc/codecs/Kconfig
sound/soc/codecs/Makefile
sound/soc/codecs/tas571x.c
sound/soc/codecs/tas571x.h
```

<!-- source-page: 54; block: en-0480 -->

2. Activer la configuration

<!-- source-page: 54; block: en-0481 -->

```text
CONFIG_SND_SIMPLE_CARD
CONFIG_SND_SOC_ROCKCHIP_I2S
CONFIG_SND_SOC_ROCKCHIP_I2S_TDM
CONFIG_SND_SOC_TAS571X
```

<!-- source-page: 54; block: en-0482 -->

3. Ajouter un nœud de carte son DTS

<!-- source-page: 54; block: en-0483 -->

Activer le nœud i2s correspondant en fonction de la connexion matérielle

<!-- source-page: 54; block: en-0484 -->

```text
&i2s_8ch_1 {
        status = "okay";
        #sound-dai-cells = <0>;
        pinctrl-names = "default";
        pinctrl-0 = <&i2s_8ch_1_m0_sclktx
                     &i2s_8ch_1_m0_lrcktx
                     &i2s_8ch_1_m0_sdo0
                     &i2s_8ch_1_m0_mclk>;
};
```

<!-- source-page: 54; block: en-0485 -->

Ajoutez le nœud de codec sous l'I2C ou le SPI correspondant en fonction de la connexion matérielle.

<!-- source-page: 54; block: en-0486 -->

```text
&i2c1 {
        clock-frequency = <400000>;
        status = "okay";
        tas5731: tas5731@1a {
                #sound-dai-cells = <0>;
                compatible = "ti,tas5731";
                reg = <0x1a>;
                clocks = <&cru SCLK_I2S1_8CH_TX_OUT>;
                clock-names = "mclk";
                pinctrl-names = "default";
                pinctrl-0 = <&i2s_8ch_1_m0_mclk>;
                pdn-gpios = <&gpio0 RK_PA5 GPIO_ACTIVE_LOW>;
                reset-gpios = <&gpio1 RK_PA1 GPIO_ACTIVE_LOW>;
        };
};
```

<!-- source-page: 54; block: en-0487 -->

Ajouter et activer le nœud de la carte son

<!-- source-page: 55; block: en-0488 -->

```text
tas5731_sound: tas5731-sound {
        status = "okay";
        compatible = "simple-audio-card";
        simple-audio-card,format = "i2s";
        simple-audio-card,name = "rockchip,tas5731";
        simple-audio-card,mclk-fs = <256>;
        simple-audio-card,cpu {
                sound-dai = <&i2s_8ch_1>;
        };
        simple-audio-card,codec {
                sound-dai = <&tas5731>;
        };
};
```

<!-- source-page: 55; block: en-0489 -->

Confirmez que la carte son a été créée avec succès

<!-- source-page: 55; block: en-0490 -->

```text
# cat /proc/asound/cards
 0 [rockchiptas5731]: rockchip_tas5731 - rockchip,tas5731
```

<!-- source-page: 55; block: en-0491 -->

Remarque :

<!-- source-page: 55; block: en-0492 -->

La mclk suit le principe de "qui utilise, qui applique". Lorsque le codec doit utiliser une mclk externe, le pilote doit demander et gérer la mclk. Dans cet exemple, le codec mclk provient du RK3308 SCLK_I2S1_8CH_TX_OUT.

<!-- source-page: 55; block: en-0493 -->

#### 2.6.2 Pilote de machine multi-codecs {#262-multi-codecs-machine-driver}

<!-- source-page: 55; block: en-0494 -->

Lorsque la carte simple ne répond pas aux exigences, il est nécessaire d'écrire le pilote de machine correspondant. Cette section présente le pilote de machines Multi Codecs de RK, qui est utilisé dans des scénarios où un DAI correspond à plusieurs CODEC ou un DAI Combo correspond à plusieurs CODEC, comme le montre la figure 2-3:

<!-- source-page: 55; block: en-0495 -->

![Source illustration technique: 2.6.2 pilote de machines multicodecs (p. 55)](/docs/rockchip-audio/assets/en-p055-fig01.webp)

<!-- source-page: 55; block: en-0496 -->

Figure 2-3 Pilote de machine multi-codecs

<!-- source-page: 56; block: en-0497 -->

##### 2.6.2.1 Configuration dai/codec {#2621-dai--codec-configuration}

<!-- source-page: 56; block: en-0498 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| puce rock, processeur | poignée | régler l'appareil Dai |
| Rockchip, codec | poignée... | Définir les codecs associés |

<!-- source-page: 56; block: en-0499 -->

Exemple : i2s0_8ch appliqué à la fois au codec et à la vad

<!-- source-page: 56; block: en-0500 -->

```text
&sound {
        compatible = "rockchip,multicodecs-card";
        rockchip,cpu = <&i2s0_8ch>;
        rockchip,codec = <&codec>, <&vad>;
};
```

<!-- source-page: 56; block: en-0501 -->

##### 2.6.2.2 Configuration du format de protocole {#2622-protocol-format-configuration}

<!-- source-page: 56; block: en-0502 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip,format | chaîne | définir le format du protocole |

<!-- source-page: 56; block: en-0503 -->

| Formater | Descriptif |
| --- | --- |
| i2s | format standard i2s |
| right_j | i2s format justifié à droite |
| left_j | format i2s justifié à gauche |
| dsp_a | délai pcm 1 bit |
| dsp_b | pcm sans délai |
| pdm | pdm |

<!-- source-page: 56; block: en-0504 -->

Exemple : définir le format i2s justifié à gauche

<!-- source-page: 56; block: en-0505 -->

```text
&sound {
        rockchip,format = "left_j";
};
```

<!-- source-page: 56; block: en-0506 -->

##### 2.6.2.3 Configuration mlk-fs {#2623-mclk-fs-configuration}

<!-- source-page: 56; block: en-0507 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip,mclk-fs | int | Par défaut, mlkk est 256 fois la fréquence d'échantillonnage |

<!-- source-page: 57; block: en-0508 -->

Exemple : mlkk est 512 fois la fréquence d'échantillonnage

<!-- source-page: 57; block: en-0509 -->

```text
&sound {
        rockchip,mclk-fs = <512>;
};
```

<!-- source-page: 57; block: en-0510 -->

##### 2.6.2.4 Configuration Maître / Esclave {#2624-master--slave-configuration}

<!-- source-page: 57; block: en-0511 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip, frame-master | poignée | Définissez l'appareil qui fournit l'horloge binaire, par défaut DAI fournit l'horloge |
| rockchip, bitclock-master | poignée | Définissez l'appareil qui fournit l'horloge de trame, par défaut, DAI fournit l'horloge |

<!-- source-page: 57; block: en-0512 -->

Exemple : DAI agit en mode esclave, CODEC agit en mode maître

<!-- source-page: 57; block: en-0513 -->

```text
&sound {
        compatible = "rockchip,multicodecs-card";
        rockchip,frame-master = <&codec>;
        rockchip,bitclock-master = <&codec>;
        rockchip,cpu = <&i2s0_8ch>;
        rockchip,codec = <&codec>, <&vad>;
};
```

<!-- source-page: 57; block: en-0514 -->

##### 2.6.2.5 Configuration d'inversion de phase d'horloge {#2625-clock-phase-inversion-configuration}

<!-- source-page: 57; block: en-0515 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip, inversion bitclock | booléen | Horloge binaire inversée |
| rockchip, inversion de cadre | booléen | Horloge à cadre inversé |

<!-- source-page: 57; block: en-0516 -->

Exemple : bclk et lrck sont tous deux inversés

<!-- source-page: 57; block: en-0517 -->

```text
&sound {
        compatible = "rockchip,multicodecs-card";
        rockchip,bitclock-inversion;
        rockchip,frame-inversion;
        rockchip,cpu = <&i2s0_8ch>;
        rockchip,codec = <&codec>, <&vad>;
};
```

<!-- source-page: 58; block: en-0518 -->

##### 2.6.2.6 configuration verrouillée par carte d'attente {#2626-wait-card-locked-configuration}

<!-- source-page: 58; block: en-0519 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| rockchip, carte d'attente verrouillée | int | Attendez qu'un identifiant de carte son spécifique soit enregistré avant de vous inscrire, en vous assurant que l'identifiant de la carte son actuelle est après l'identifiant spécifié. |

<!-- source-page: 58; block: en-0520 -->

Exemple : j'espère que le son Bluetooth actuel s'enregistre sous le nom de card1, il faut que card0 s'enregistre avant que la carte actuelle ne s'enregistre.

<!-- source-page: 58; block: en-0521 -->

```text
bluetooth_sound: bluetooth-sound {
    status = "disabled";
    compatible = "rockchip,multicodecs-card";
    rockchip,card-name = "rockchip,rk3308-pcm";
    rockchip,mclk-fs = <128>;
    rockchip,cpu = <&i2s_2ch_0>;
    rockchip,codec = <&dummy_codec>;
    rockchip,format = "dsp_b";
    rockchip,bitclock-inversion = <0>;
    rockchip,wait-card-locked = <0>;
};
```

<!-- source-page: 58; block: en-0522 -->

##### 2.6.2.7 Autres {#2627-others}

<!-- source-page: 58; block: en-0523 -->

| Propriété | Valeur | Descriptif |
| --- | --- | --- |
| hp-det-gpio | poignée | Broche de détection du casque |
| spk-con-gpio | poignée | Broche de commande du haut-parleur de l'amplificateur |
| hp-con-gpio | poignée | Broche de commande du casque |
| canaux io | poignée | canal de détection adc pour distinguer les écouteurs 3/4 pôles |
| intervalle d'interrogation | int | l'intervalle de temps adc pour le scrutin. 100 ms par défaut |
| keyup-seuil-microvolt | int | tension du bouton adc |
| touche lecture-pause | poignée | Touche pause lecture |
| rockchip, routage audio | chaîne | Routage de la carte son |

<!-- source-page: 58; block: en-0524 -->

Exemple :

<!-- source-page: 58; block: en-0525 -->

ADC3 utilisé pour distinguer les écouteurs 3/4 pôles, ainsi que pour les boutons de lecture/pause sur le câble casque.

<!-- source-page: 58; block: en-0526 -->

Casque correspond à la LROUT1 d'es8388, contrôlée par Headphone Power gpio1_d2.

<!-- source-page: 58; block: en-0527 -->

Haut-parleur correspond à la LROUT2 d'es8388, contrôlée par Speaker Power gpio1_d3.

<!-- source-page: 58; block: en-0528 -->

LINPUT correspond au micro principal du es8388, RINPUT correspond au micro casque.

<!-- source-page: 59; block: en-0529 -->

```text
es8388_sound: es8388-sound {
    status = "okay";
    compatible = "rockchip,multicodecs-card";
    rockchip,card-name = "rockchip-es8388";
    hp-det-gpio = <&gpio1 RK_PD5 GPIO_ACTIVE_LOW>;
    io-channels = <&saradc 3>;
    io-channel-names = "adc-detect";
    keyup-threshold-microvolt = <1800000>;
    poll-interval = <100>;
    spk-con-gpio = <&gpio1 RK_PD3 GPIO_ACTIVE_HIGH>;
    hp-con-gpio = <&gpio1 RK_PD2 GPIO_ACTIVE_HIGH>;
    rockchip,format = "i2s";
    rockchip,mclk-fs = <256>;
    rockchip,cpu = <&i2s0_8ch>;
    rockchip,codec = <&es8388>;
    rockchip,audio-routing =
        "Headphone", "LOUT1",
        "Headphone", "ROUT1",
        "Speaker", "LOUT2",
        "Speaker", "ROUT2",
        "Headphone", "Headphone Power",
        "Headphone", "Headphone Power",
        "Speaker", "Speaker Power",
        "Speaker", "Speaker Power",
        "LINPUT1", "Main Mic",
        "LINPUT2", "Main Mic",
        "RINPUT1", "Headset Mic",
        "RINPUT2", "Headset Mic";
    pinctrl-names = "default";
    pinctrl-0 = <&hp_det>;
    play-pause-key {
        label = "playpause";
        linux,code = <KEY_PLAYPAUSE>;
        press-threshold-microvolt = <2000>;
    };
};
```

<!-- source-page: 59; block: en-0530 -->

Pour plus de détails, veuillez vous référer à: noyau/Documentation/devicetree/liants/sound/rockchip,multicodecs.txt

<!-- source-page: 59; block: en-0531 -->

#### 2.6.3 Audio HDMI {#263-hdmi-audio}

<!-- source-page: 59; block: en-0532 -->

Le noyau HDMI RK 4.4 contient deux frameworks : le framework RK HDMI et le framework DRM. Par conséquent, il existe également deux implémentations audio correspondantes.

<!-- source-page: 59; block: en-0533 -->

À partir de la version du noyau RK 4.19, seul le framework DRM standard est utilisé.

<!-- source-page: 59; block: en-0534 -->

Exemple 1: Configuration audio pour le cadre HDMI de RK sur RK3399

<!-- source-page: 59; block: en-0535 -->

```text
dw_hdmi_audio: dw-hdmi-audio {
        compatible = "rockchip,dw-hdmi-audio";
        #sound-dai-cells = <0>;
};
hdmi_sound: hdmi-sound {
        compatible = "simple-audio-card";
        simple-audio-card,format = "i2s";
        simple-audio-card,mclk-fs = <128>;
        simple-audio-card,name = "rockchip,hdmi";
        simple-audio-card,cpu {
                sound-dai = <&i2s2>;
        };
        simple-audio-card,codec {
                sound-dai = <&dw_hdmi_audio>;
        };
};
```

<!-- source-page: 60; block: en-0537 -->

Exemple 2 : Configuration audio pour le cadre DRM HDMI sur RK3399

<!-- source-page: 60; block: en-0538 -->

```text
hdmi: hdmi@ff940000 {
        compatible = "rockchip,rk3399-dw-hdmi";
        ......
        #address-cells = <1>;
        #size-cells = <0>;
        #sound-dai-cells = <0>;
};
hdmi_sound: hdmi-sound {
        compatible = "simple-audio-card";
        simple-audio-card,format = "i2s";
        simple-audio-card,mclk-fs = <128>;
        simple-audio-card,name = "rockchip,hdmi";
        simple-audio-card,cpu {
                sound-dai = <&i2s2>;
        };
        simple-audio-card,codec {
                sound-dai = <&hdmi>;
        };
};
```

<!-- source-page: 60; block: en-0539 -->

### 2.7 Compensation de l'horloge audio {#27-audio-clock-compensation}

<!-- source-page: 60; block: en-0540 -->

La plate-forme RK permet un réglage fin de l'horloge audio pour résoudre les problèmes d'asynchronisation audio dans des systèmes hétérogènes, tels que UAC, HDMI IN, voix BT, etc. La plage de réglage est de ± 1 000 ppm (parties par million).

<!-- source-page: 60; block: en-0541 -->

1. Activer la configuration

<!-- source-page: 60; block: en-0542 -->

```text
CONFIG_ROCKCHIP_CLK_COMPENSATION
```

<!-- source-page: 60; block: en-0543 -->

2. Ajout de la fréquence du mode fractionnel PLL (la fonction de compensation de réglage fin d'une heure n'est valable qu'en mode fractionnel PLL), suivant le principe de "PLL est un multiple de mclk". Le schéma de puces est décrit en deux catégories:

<!-- source-page: 61; block: en-0544 -->

Les puces avec PLL audio indépendant n'ont besoin que de suivre le principe même multiple. Par exemple, RK3308 VPLL0 est réglé à 1179648000 Hz, et VPLL1 est réglé à 903168000 Hz.

<!-- source-page: 61; block: en-0545 -->

Lorsque les modules audio et autres partagent la PLL, le produit doit évaluer l'impact du réglage fin de l'horloge sur le module partagé, décrit comme suit :

<!-- source-page: 61; block: en-0546 -->

une. Si le réglage de ± 1 000 ppm a un impact sur le fonctionnement du module, par exemple : Ethernet nécessite une horloge précise, tandis que le contrôleur d'encodage vidéo n'a pas d'exigence précise.

<!-- source-page: 61; block: en-0547 -->

b. Si la condition a est remplie, ajuster la fréquence PLL à la fréquence fractionnelle appropriée. Par exemple, sur RV1126, il faut le contrôleur d'encodage vidéo qui fonctionne autour de 500 MHz et le support de lecture audio pour la compatibilité du débit d'échantillonnage de 48k. Vous pouvez choisir une fréquence PLL fractionnelle proche de 500 MHz, comme 491520000 Hz.

<!-- source-page: 61; block: en-0548 -->

Exemple : Modifier la fréquence de CPLL de RV1126 en une fréquence fractionnelle.

<!-- source-page: 61; block: en-0549 -->

```text
diff --git a/drivers/clk/rockchip/clk-rv1126.c b/drivers/clk/rockchip/clk-rv1126.c
index 9ba0bff..1b95aed 100644
--- a/drivers/clk/rockchip/clk-rv1126.c
+++ b/drivers/clk/rockchip/clk-rv1126.c
@@ -74,6 +74,8 @@ static struct rockchip_pll_rate_table rv1126_pll_rates[] = {
        RK3036_PLL_RATE(594000000, 1, 99, 4, 1, 1, 0),
        RK3036_PLL_RATE(504000000, 1, 84, 4, 1, 1, 0),
        RK3036_PLL_RATE(500000000, 1, 125, 6, 1, 1, 0),
+       RK3036_PLL_RATE(496742400, 1, 124, 6, 1, 0, 3113851),
+       RK3036_PLL_RATE(491520000, 1, 40, 2, 1, 0, 16106127),
```

<!-- source-page: 61; block: en-0550 -->

Configuration DTS : configurez uniquement 491520000 Hz, prend en charge la fréquence d'échantillonnage 8k, 16k, 24k, 48k, 96k, 192k

<!-- source-page: 61; block: en-0551 -->

```text
&cru {
        assigned-clocks =
                <&pmucru CLK_RTC32K>, <&pmucru PLL_GPLL>,
                <&pmucru PCLK_PDPMU>, <&cru PLL_CPLL>,
                <&cru PLL_HPLL>, <&cru ARMCLK>,
                <&cru ACLK_PDBUS>, <&cru HCLK_PDBUS>,
                <&cru PCLK_PDBUS>, <&cru ACLK_PDPHP>,
                <&cru HCLK_PDPHP>, <&cru HCLK_PDAUDIO>,
                <&cru HCLK_PDCORE_NIU>;
        assigned-clock-rates =
                <32768>, <1188000000>,
                <100000000>, <491520000>,
                <1400000000>, <600000000>,
                <500000000>, <200000000>,
                <100000000>, <300000000>,
                <200000000>, <150000000>,
                <200000000>;
};
```

<!-- source-page: 61; block: en-0552 -->

3. Activer la fonction de compensation d'horloge DAI, configurer root pll

<!-- source-page: 61; block: en-0553 -->

Contrôleur I2S

<!-- source-page: 62; block: en-0554 -->

```text
&i2s1_2ch {
        clocks = <&cru MCLK_I2S1>, <&cru HCLK_I2S1>, <&cru PLL_CPLL>;
        clock-names = "i2s_clk", "i2s_hclk", "i2s_clk_root";
        rockchip,mclk-calibrate;
};
```

<!-- source-page: 62; block: en-0555 -->

Contrôleur I2S-TDM

<!-- source-page: 62; block: en-0556 -->

```text
&i2s0_8ch {
        clocks = <&cru MCLK_I2S0_TX>, <&cru MCLK_I2S0_RX>, <&cru HCLK_I2S0>,
                 <&cru MCLK_I2S0_TX_DIV>, <&cru MCLK_I2S0_RX_DIV>,
                 <&cru PLL_CPLL>, <&cru PLL_CPLL>;
        clock-names = "mclk_tx", "mclk_rx", "hclk",
                      "mclk_tx_src", "mclk_rx_src",
                      "mclk_root0", "mclk_root1";
        rockchip,mclk-calibrate;
};
```

<!-- source-page: 62; block: en-0557 -->

Contrôleur PDM

<!-- source-page: 62; block: en-0558 -->

```text
&pdm {
        status = "okay";
        clocks = <&cru MCLK_PDM>, <&cru HCLK_PDM>, <&cru PLL_CPLL>;
        clock-names = "pdm_clk", "pdm_hclk", "pdm_clk_root";
        rockchip,mclk-calibrate;
};
```

<!-- source-page: 62; block: en-0559 -->

4. Vérification du fonctionnement

<!-- source-page: 62; block: en-0560 -->

Une fois la fonction activée, l'horloge peut être réglée avec précision par un mixeur.

<!-- source-page: 62; block: en-0561 -->

Exemple : Fréquence audio de réglage fin de la carte son rk809 sur RV1126

<!-- source-page: 62; block: en-0562 -->

```text
# cat /proc/asound/cards
 0 [rockchiprk809co]: rockchip_rk809- - rockchip,rk809-codec
                      rockchip,rk809-codec
# aplay -D hw:0,0 --period-size=1024 --buffer-size=4096 -f dat /dev/zero &
Playing raw data '/dev/zero' : Signed 16 bit Little Endian, Rate 48000 Hz, Stereo
# cat /sys/kernel/debug/clk/clk_summary | egrep "i2s0|cpll"
pll_cpll                          1        1        0   491519999
  cpll                            6       11        0   491519999
    mclk_i2s0_rx_div              1        1        0    12288000
      mclk_i2s0_rx_mux            1        1        0    12288000
        mclk_i2s0_rx              1        1        0    12288000
      mclk_i2s0_rx_fracdiv        0        0        0    12288000
    mclk_i2s0_tx_div              1        1        0    12288000
      mclk_i2s0_tx_mux            1        1        0    12288000
        mclk_i2s0_tx              2        2        0    12288000
          mclk_i2s0_tx_out2io     2        2        0    12288000
      mclk_i2s0_tx_fracdiv        0        0        0    12288000
# amixer contents
...
numid=3,iface=PCM,name='PCM Clk Compensation In PPM'
  ; type=INTEGER,access=rw------,values=1,min=-1000,max=1000,step=1
  : values=0
# amixer -- cset numid=3 10
numid=3,iface=PCM,name='PCM Clk Compensation In PPM'
  ; type=INTEGER,access=rw------,values=1,min=-1000,max=1000,step=1
  : values=10
# cat /sys/kernel/debug/clk/clk_summary | egrep "i2s0|cpll"
pll_cpll                          1        1        0   491524892
  cpll                            6       11        0   491524892
    mclk_i2s0_rx_div              1        1        0    12288123
      mclk_i2s0_rx_mux            1        1        0    12288123
        mclk_i2s0_rx              1        1        0    12288123
      mclk_i2s0_rx_fracdiv        0        0        0    12288123
    mclk_i2s0_tx_div              1        1        0    12288123
      mclk_i2s0_tx_mux            1        1        0    12288123
        mclk_i2s0_tx              2        2        0    12288123
          mclk_i2s0_tx_out2io     2        2        0    12288123
      mclk_i2s0_tx_fracdiv        0        0        0    12288123
# amixer -- cset numid=3 -10
numid=3,iface=PCM,name='PCM Clk Compensation In PPM'
  ; type=INTEGER,access=rw------,values=1,min=-1000,max=1000,step=1
  : values=-10
pll_cpll                          1        1        0   491515106
  cpll                            6       11        0   491515106
    mclk_i2s0_rx_div              1        1        0    12287878
      mclk_i2s0_rx_mux            1        1        0    12287878
        mclk_i2s0_rx              1        1        0    12287878
      mclk_i2s0_rx_fracdiv        0        0        0    12287878
    mclk_i2s0_tx_div              1        1        0    12287878
      mclk_i2s0_tx_mux            1        1        0    12287878
        mclk_i2s0_tx              2        2        0    12287878
          mclk_i2s0_tx_out2io     2        2        0    12287878
      mclk_i2s0_tx_fracdiv        0        0        0    12287878
```

<!-- source-page: 63; block: en-0564 -->

### 2.8 DLP {#28-dlp}

<!-- source-page: 63; block: en-0565 -->

Prend en charge le bouclage audio numérique dans les scénarios mono-dai et multi-dai. Prend en charge les contrôleurs I2S/I2STDM/SAI.

<!-- source-page: 64; block: en-0566 -->

#### 2.8.1 Mode de bouclage {#281-loopback-mode}

<!-- source-page: 64; block: en-0567 -->

Prend actuellement en charge les modes de bouclage suivants, qui peuvent être étendus.

<!-- source-page: 64; block: en-0568 -->

```text
Mode List:
# amixer contents
numid=2,iface=MIXER,name='Software Digital Loopback Mode'
  ; type=ENUMERATED,access=rw------,values=1,items=7
  ; Item #0 'Disabled'
  ; Item #1 '2CH: 1 Loopback + 1 Mic'
  ; Item #2 '2CH: 1 Mic + 1 Loopback'
  ; Item #3 '2CH: 1 Mic + 1 Loopback-mixed'
  ; Item #4 '2CH: 2 Loopbacks'
  ; Item #5 '4CH: 2 Mics + 2 Loopbacks'
  ; Item #6 '4CH: 2 Mics + 1 Loopback-mixed'
  ; Item #7 "4CH: 4 Loopbacks",
  ; Item #8 "6CH: 4 Mics + 2 Loopbacks",
  ; Item #9 "6CH: 4 Mics + 1 Loopback-mixed",
  ; Item #10 "6CH: 6 Loopbacks",
  ; Item #11 "8CH: 6 Mics + 2 Loopbacks",
  ; Item #12 "8CH: 6 Mics + 1 Loopback-mixed",
  ; Item #13 "8CH: 8 Loopbacks",
  ; Item #14 "10CH: 8 Mics + 2 Loopbacks",
  ; Item #15 "10CH: 8 Mics + 1 Loopback-mixed",
  ; Item #16 "16CH: 8 Mics + 8 Loopbacks",
  : values=0
```

<!-- source-page: 64; block: en-0569 -->

Exemple : i2s active le bouclage numérique

<!-- source-page: 64; block: en-0570 -->

```text
Enable:
CONFIG_SND_SOC_ROCKCHIP_DLP
&i2s {
    rockchip,digital-loopback;
};
```

<!-- source-page: 64; block: en-0571 -->

### 2.9 Canal DMA dynamique {#29-dynamic-dma-channel}

<!-- source-page: 64; block: en-0572 -->

La plate-forme RK prend en charge les contrôleurs PL330 et RKDMA. PL330 ne peut fonctionner qu'avec 8 canaux en même temps, alors que RKDMA n'a pas ces restrictions.

<!-- source-page: 64; block: en-0573 -->

Le noyau ASoC utilise des canaux DMA appliqués statiquement. Si PL330 est utilisé, il ne pourra pas être partagé dans le temps pour plus de périphériques. Sur la base de ce fond, la requête dynamique audio et la sortie des canaux DMA sont fournies.

<!-- source-page: 64; block: en-0574 -->

```text
CONFIG_SND_SOC_DYNAMIC_DMA_CHAN
```

<!-- source-page: 65; block: en-0575 -->

### 2.10 DÉBOGAGE DE MOTIF {#210-pattern-debug}

<!-- source-page: 65; block: en-0576 -->

Prend en charge la lecture des données PATTERN pour une analyse facile des problèmes de synchronisation. Une fois activées, les données de lecture seront remplacées par une séquence fixe, comprenant la vérification des bits MSB, l'identifiant du canal, etc.

<!-- source-page: 65; block: en-0577 -->

```text
commit 0083e5a0ce9fe6654e586c9021b7b3cf90b5bf3c
Author: Sugar Zhang <sugar.zhang@rock-chips.com>
Date:   Tue Aug 13 22:09:29 2024 +0800
    ALSA: pcm: Add support for pcm pattern playback
    CONFIG_SND_PCM_PATTERN_DEBUG
    * MSB check
    * channel id
    * as much as more 0/1 stress
    PATTERN8(x)     (0xa0 | (x))
    PATTERN16(x)    (0xab00 | (x))
    PATTERN32(x)    (0xabcabc00 | (x))
    e.g. 16bit 4ch pattern:
    0xab01 0xab02 0xab03 0xab04 0xab01 ...
    This pattern is only used for IOCTL_READ/WRITE, not
    suitable for MMAP.
```

<!-- source-page: 65; block: en-0578 -->

## 3. Déboguement {#3-debugging}

<!-- source-page: 65; block: en-0579 -->

Introduction et application d'outils de débogage courants.

<!-- source-page: 65; block: en-0580 -->

### 3.1 Instruments matériels {#31-hardware-instruments}

<!-- source-page: 65; block: en-0581 -->

#### 3.1.1 Multimètre {#311-multimeter}

<!-- source-page: 65; block: en-0582 -->

Mesurez l'alimentation électrique du matériel et confirmez que la tension de fonctionnement est normale en fonction du manuel de la puce. Côté SoC, confirmez que la tension du domaine IO est cohérente avec la configuration logicielle, et côté CODEC, confirmez que l'alimentation électrique de chaque chemin répond aux exigences manuelles.

<!-- source-page: 65; block: en-0583 -->

Exemple : RV1126 EVB, RK817 connecté à I2S0, CODEC fonctionne à 1.8V; le multimètre mesure la tension matérielle à 1.8V, comme le montre la figure 3-2.

<!-- source-page: 66; block: en-0584 -->

![Illustration technique de la source: 3.1.1 Multimètre (p. 66)](/docs/rockchip-audio/assets/en-p066-fig01.webp)

<!-- source-page: 66; block: en-0585 -->

Figure 3-1 Alimentation I2S IO

<!-- source-page: 66; block: en-0586 -->

La configuration du domaine d'alimentation correspondant dans le DTS est définie sur 1,8 V, comme indiqué ci-dessous :

<!-- source-page: 66; block: en-0587 -->

```text
&pmu_io_domains {
        status = "okay";
        ...
        vccio7-supply = <&vcc_1v8>;
};
```

<!-- source-page: 66; block: en-0588 -->

Avertissement : Si l'alimentation matérielle et la configuration logicielle sont incohérentes, cela peut entraîner des anomalies fonctionnelles, des dommages à la puce et d'autres risques.

<!-- source-page: 66; block: en-0589 -->

#### 3.1.2 Oscilloscopes {#312-oscilloscope}

<!-- source-page: 66; block: en-0590 -->

L'utilisation d'un oscilloscope pour mesurer les signaux matériels tels que l'horloge et les données est importante pour le débogage. Il est nécessaire de mesurer la fréquence d'horloge, l'amplitude, le rapport cyclique, la gigue, etc. pour confirmer s'ils sont conformes aux spécifications du protocole. Par exemple, si la tension de fonctionnement est de 3.3V mais que le signal d'horloge réel n'est que de 2V, cela peut être dû à un périphérique externe qui abaisse le signal, à un court-circuit à la masse ou à une configuration de tension logicielle incorrecte. Il est également important de capturer les signaux d'horloge et de données et de les analyser avec des modèles de données spécifiques pour confirmer s'ils sont corrects. Un analyseur logique peut également être utilisé à cette fin. Le mode de déclenchement peut être utilisé pour capturer la scène problématique, par exemple s'il y a une gigue ou des problèmes dans le signal CLK lors de coupures audio.

<!-- source-page: 66; block: en-0591 -->

#### 3.1.3 Générateur de signaux {#313-signal-generator}

<!-- source-page: 66; block: en-0592 -->

Les générateurs de signaux peuvent être utilisés pour générer différentes formes d'onde telles que des ondes carrées, triangulaires et sinusoïdales. Dans le contexte des tests CAN, un générateur de signaux peut être utilisé pour produire un signal d'entrée connu, tel qu'une onde sinusoïdale, qui peut ensuite être introduit dans le CAN. La sortie de l'ADC peut ensuite être comparée au signal d'entrée pour évaluer le niveau de distorsion et la précision de l'ADC.

<!-- source-page: 67; block: en-0593 -->

#### 3.1.4 Analyseur AP {#314-ap-analyzer}

<!-- source-page: 67; block: en-0594 -->

L'analyseur de performances CODEC est utilisé pour tester et analyser divers paramètres de performances d'un convertisseur analogique-numérique ou numérique-analogique (ADC/DAC) dans un système CODEC. Il peut être utilisé pour tester les signaux d'interface numérique et mesurer les paramètres du signal analogique, tels que le rapport signal/bruit (SNR), la distorsion harmonique totale (THD), la plage dynamique et d'autres mesures de performances. Avec cet outil, les ingénieurs peuvent identifier tout problème lié aux performances du CODEC et optimiser le système en conséquence.

<!-- source-page: 67; block: en-0595 -->

### 3.2 Commandes de débogage {#32-debug-commands}

<!-- source-page: 67; block: en-0596 -->

#### 3.2.1 procfs {#321-procfs}

<!-- source-page: 67; block: en-0597 -->

Confirmez que la carte son a été enregistrée avec succès, vous pouvez vérifier le système de fichiers /proc.

<!-- source-page: 67; block: en-0598 -->

Vous pouvez accéder au répertoire /proc/asound et vérifier le contenu du fichier de cartes. Le fichier cartes contient une liste de toutes les cartes son enregistrées sur le système.

<!-- source-page: 67; block: en-0599 -->

Vous pouvez utiliser la commande suivante pour afficher le contenu du fichier de cartes :

<!-- source-page: 67; block: en-0600 -->

```text
# cat /proc/asound/cards
 0 [rockchiprk809co]: rockchip_rk809- - rockchip,rk809-codec
                      rockchip,rk809-codec
 7 [Loopback       ]: Loopback - Loopback
                      Loopback 1
# ls /dev/snd/
by-path    controlC7  pcmC0D0p  pcmC7D0p  pcmC7D1p
controlC0  pcmC0D0c   pcmC7D0c  pcmC7D1c  timer
```

<!-- source-page: 67; block: en-0601 -->

Si la carte son a été enregistrée avec succès, vous devriez voir son nom et son numéro répertoriés dans la sortie.

<!-- source-page: 67; block: en-0602 -->

#### 3.2.2 Résumé du clic {#322-clk-summary}

<!-- source-page: 67; block: en-0603 -->

Interrogez l’horloge audio pour vous assurer qu’elle est correctement réglée

<!-- source-page: 67; block: en-0604 -->

Exemple : Interroger la fréquence du mlk i2s0 et sa PLL correspondante, résultat : le mlk est de 12288000 Hz, et la source est cpll

<!-- source-page: 68; block: en-0605 -->

```text
# cat /sys/kernel/debug/clk/clk_summary | egrep "i2s0|pll"
pll_cpll                          1        1        0   500000000
  cpll                            5       10        0   500000000
    mclk_i2s0_rx_div              0        0        0   500000000
      mclk_i2s0_rx_fracdiv        0        0        0    12288000
        mclk_i2s0_rx_mux          0        0        0    12288000
          mclk_i2s0_rx            0        0        0    12288000
    mclk_i2s0_tx_div              1        1        0   500000000
      mclk_i2s0_tx_fracdiv        1        1        0    12288000
        mclk_i2s0_tx_mux          1        1        0    12288000
          mclk_i2s0_tx            1        1        0    12288000
            mclk_i2s0_tx_out2io   2        2        0    12288000
```

<!-- source-page: 68; block: en-0606 -->

#### 3.2.3 S'inscrire {#323-register}

<!-- source-page: 68; block: en-0607 -->

##### 3.2.3.1 Commande io {#3231-io-command}

<!-- source-page: 68; block: en-0608 -->

Vous pouvez utiliser la commande « io » pour afficher ou modifier les registres (adaptés à la requête de registre SOC) et confirmer la configuration et l'état de fonctionnement avec le manuel de la puce.

<!-- source-page: 68; block: en-0609 -->

```text
# cat /proc/iomem | grep i2s
ff800000-ff800fff : i2s@ff800000
#
# io -4 -l 0x40 0xff800000
ff800000:  7200000f 004e000f 10003f3f 00000010
ff800010:  000f0110 01f00000 00000000 00000003
ff800020:  00000000 00000000 00000000 0000001f
ff800030:  00003eff 00003eff 00000303 20150001
```

<!-- source-page: 68; block: en-0610 -->

##### 3.2.3.2 carte de registre {#3232-regmap}

<!-- source-page: 68; block: en-0611 -->

Affichez les registres via le nœud regmap (lecture seule).

<!-- source-page: 68; block: en-0612 -->

```text
# ls /sys/kernel/debug/regmap/
0-0020-rk817-codec
ff800000.i2s
...
# cat /sys/kernel/debug/regmap/0-0020-rk817-codec/registers
12: 03
13: f4
14: 00
15: ff
16: 00
17: 40
18: 48
19: 00
1a: 00
1b: ff
1c: 00
1d: 00
1e: 02
1f: 00
...
```

<!-- source-page: 69; block: en-0614 -->

Remarque : Le regmap est basé sur un mécanisme de cache. Si le registre est directement modifié via la commande io, le nœud regmap ne reflétera pas le registre mis à jour à moins que le pilote ne définisse le type de registre sur volatile ou ne désactive le cache regmap.

<!-- source-page: 69; block: en-0615 -->

Exemple : désactivez le cache regmap et obtenez la valeur de registre correcte.

<!-- source-page: 69; block: en-0616 -->

```text
# cd /sys/kernel/debug/regmap/ff800000.i2s/
# cat registers /* dump register by regmap */
00: 7200000f
04: 004e000f
08: 10003f3f
0c: XXXXXXXX
10: 000f0010
14: 01f00000
18: XXXXXXXX
1c: 00000000
20: XXXXXXXX
24: XXXXXXXX
2c: XXXXXXXX
30: 00003eff
34: 00003eff
38: 00000303
# io -4 0xff800000 0x0  /* set 0xff800000 to 0 */
# io -4 -l 0x40 0xff800000  /* dump to check value of 0xff800000, now it's 0 */
ff800000:  00000000 004e000f 10003f3f 00000000
ff800010:  000f0010 01f00000 00000000 00000000
ff800020:  00000000 00000000 00000000 00000000
ff800030:  00003eff 00003eff 00000303 20150001
# cat registers /* dump register by regmap */
00: 7200000f    /* it's still old value */04: 004e000f
08: 10003f3f
0c: XXXXXXXX
10: 000f0010
14: 01f00000
18: XXXXXXXX
1c: 00000000
20: XXXXXXXX
24: XXXXXXXX
2c: XXXXXXXX
30: 00003eff
34: 00003eff
38: 00000303
# echo N > cache_only
[148833.374641] rockchip-i2s-tdm ff800000.i2s: debugfs cache_only=N forced: syncing cache
# echo Y > cache_bypass
[148834.760274] rockchip-i2s-tdm ff800000.i2s: debugfs cache_bypass=Y forced
# cat registers /* dump again, now it's correct */
00: 00000000
04: 004e000f
08: 10003f3f
0c: 00000000
10: 000f0010
14: 01f00000
18: 00000000
1c: 00000000
20: 00000000
24: 00000000
2c: 00000000
30: 00003eff
34: 00003eff
38: 00000303
```

<!-- source-page: 70; block: en-0618 -->

##### 3.2.3.3 Outils i2c {#3233-i2c-tools}

<!-- source-page: 70; block: en-0619 -->

Affichez ou modifiez le registre du codec (adapté aux appareils codecs de type i2c) via l'outil i2c, et confirmez la configuration et l'état de fonctionnement avec le manuel du codec.

<!-- source-page: 70; block: en-0620 -->

###### 3.2.3.3.1 i2cdétecter {#32331-i2cdetect}

<!-- source-page: 70; block: en-0621 -->

Détecter les appareils sur le bus i2c

<!-- source-page: 70; block: en-0622 -->

```text
Usage: i2cdetect [-y] [-a] [-q|-r] I2CBUS [FIRST LAST]
       i2cdetect -F I2CBUS
       i2cdetect -l
  I2CBUS is an integer or an I2C bus name
  If provided, FIRST and LAST limit the probing range.
```

<!-- source-page: 70; block: en-0623 -->

Exemple : interrogation d'appareils sur le bus i2c0

<!-- source-page: 70; block: en-0624 -->

```text
# i2cdetect -y 0
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --20: UU -- -- -- -- -- -- -- -- -- -- -- -- -- -- --30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --70: -- -- -- -- -- -- -- --
```

<!-- source-page: 71; block: en-0625 -->

###### 3.2.3.3.2 i2cdump {#32332-i2cdump}

<!-- source-page: 71; block: en-0626 -->

vider tous les registres de l'appareil

<!-- source-page: 71; block: en-0627 -->

```text
Usage: i2cdump [-f] [-y] [-r first-last] I2CBUS ADDRESS [MODE [BANK [BANKREG]]]
  I2CBUS is an integer or an I2C bus name
  ADDRESS is an integer (0x03 - 0x77)
  MODE is one of:
    b (byte, default)
    w (word)
    W (word on even register addresses)
    s (SMBus block)
    i (I2C block)
    c (consecutive byte)
    Append p for SMBus PEC
```

<!-- source-page: 71; block: en-0628 -->

Exemple : interrogez les registres de rk817 (adresse de l'appareil : 0x20) sous le bus i2c0, où 0x12 ~ 0x4f sont des registres de codec.

<!-- source-page: 71; block: en-0629 -->

```text
# i2cdump -f -y 0 0x20 b
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00: 03 35 18 10 08 17 04 00 00 00 01 01 00 80 02 00
10: 00 00 03 f4 00 ff 00 40 48 00 00 ff 00 00 02 00
20: 00 00 00 00 ff 00 00 1f 00 99 00 00 00 00 00 03
30: 04 03 03 00 a5 02 00 00 11 03 03 00 00 e0 0f 09
40: a5 7f 04 58 2d 0c a5 00 00 00 00 0f 20 00 0f 88
50: 8c 00 01 00 01 b0 44 1e 00 60 16 6a 16 6a ff f8
60: ff f8 00 00 00 00 00 00 00 00 00 16 66 01 d7 00
70: 00 00 00 00 ff ed d6 58 16 6a ff f9 00 00 00 00
80: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
90: 60 81 d5 7f fb df ca 81 d2 ff 00 00 00 00 00 00
a0: 00 00 00 00 b8 00 00 00 00 00 00 00 00 00 00 00
b0: 00 0f 0f 0f 0f ad 0e ff ff 00 64 18 18 64 12 18
c0: 64 00 00 64 62 62 64 ff ff ff ff ff 08 08 30 30
d0: 08 08 30 30 30 30 18 14 58 58 6c 6c 6c 6c 0b 33
e0: 00 00 00 55 a2 c8 c5 40 00 ff 22 03 0a 80 94 0b
f0: c0 8c a0 40 18 10 00 86 00 dc 00 ff 00 ff 60 00
```

<!-- source-page: 71; block: en-0630 -->

###### 3.2.3.3.3 i2cset {#32333-i2cset}

<!-- source-page: 71; block: en-0631 -->

Modifier une seule valeur de registre

<!-- source-page: 71; block: en-0632 -->

```text
Usage: i2cset [-f] [-y] [-m MASK] [-r] I2CBUS CHIP-ADDRESS DATA-ADDRESS [VALUE] ... [MODE]
  I2CBUS is an integer or an I2C bus name
  ADDRESS is an integer (0x03 - 0x77)
  MODE is one of:
    c (byte, no value)
    b (byte data, default)
    w (word data)
    i (I2C block data)
    s (SMBus block data)
    Append p for SMBus PEC
```

<!-- source-page: 72; block: en-0633 -->

Exemple : définissez la valeur du registre-0x12 sur 0

<!-- source-page: 72; block: en-0634 -->

```text
# i2cset -f -y -r 0 0x20 0x12 0x0 b
Value 0x00 written, readback matched
```

<!-- source-page: 72; block: en-0635 -->

###### 3.2.3.3.4 i2cget {#32334-i2cget}

<!-- source-page: 72; block: en-0636 -->

Interroger une seule valeur de registre

<!-- source-page: 72; block: en-0637 -->

```text
Usage: i2cget [-f] [-y] I2CBUS CHIP-ADDRESS [DATA-ADDRESS [MODE]]
  I2CBUS is an integer or an I2C bus name
  ADDRESS is an integer (0x03 - 0x77)
  MODE is one of:
    b (read byte data, default)
    w (read word data)
    c (write byte/read byte)
    Append p for SMBus PEC
```

<!-- source-page: 72; block: en-0638 -->

Exemple : obtenir la valeur du registre-0x12

<!-- source-page: 72; block: en-0639 -->

```text
# i2cget -f -y 0 0x20 0x12 b
0x00
```

<!-- source-page: 72; block: en-0640 -->

Pour plus de détails, veuillez vous référer à : i2c-tools

<!-- source-page: 72; block: en-0641 -->

#### 3.2.4 alsa-utils {#324-alsa-utils}

<!-- source-page: 72; block: en-0642 -->

Le SDK RK Linux est fourni par défaut avec les outils alsa-utils.

<!-- source-page: 72; block: en-0643 -->

##### 3.2.4.1 lecture {#3241-aplay}

<!-- source-page: 72; block: en-0644 -->

```text
Usage: aplay [OPTION]... [FILE]...
-h, --help              help
    --version           print current version
-l, --list-devices      list all soundcards and digital audio devices
-L, --list-pcms         list device names
-D, --device=NAME       select PCM by name
-q, --quiet             quiet mode
-t, --file-type TYPE    file type (voc, wav, raw or au)
-c, --channels=#        channels
-f, --format=FORMAT     sample format (case insensitive)
-r, --rate=#            sample rate
-d, --duration=#        interrupt after # seconds
-s, --samples=#         interrupt after # samples per channel
-M, --mmap              mmap stream
-N, --nonblock          nonblocking mode
-F, --period-time=#     distance between interrupts is # microseconds
-B, --buffer-time=#     buffer duration is # microseconds
    --period-size=#     distance between interrupts is # frames
    --buffer-size=#     buffer duration is # frames
-A, --avail-min=#       min available space for wakeup is # microseconds
-R, --start-delay=#     delay for automatic PCM start is # microseconds
                        (relative to buffer size if <= 0)
-T, --stop-delay=#      delay for automatic PCM stop is # microseconds from xrun
-v, --verbose           show PCM structure and setup (accumulative)
-V, --vumeter=TYPE      enable VU meter (TYPE: mono or stereo)
-I, --separate-channels one file for each channel
-i, --interactive       allow interactive operation from stdin
-m, --chmap=ch1,ch2,..  Give the channel map to override or follow
    --disable-resample  disable automatic rate resample
    --disable-channels  disable automatic channel conversions
    --disable-format    disable automatic format conversions
    --disable-softvol   disable software volume control (softvol)
    --test-position     test ring buffer position
    --test-coef=#       test coefficient for ring buffer position (default 8)
                        expression for validation is: coef * (buffer_size / 2)
    --test-nowait       do not wait for ring buffer - eats whole CPU
    --max-file-time=#   start another output file when the old file has recorded
                        for this many seconds
    --process-id-file   write the process ID here
    --use-strftime      apply the strftime facility to the output file name
    --dump-hw-params    dump hw_params of the device
    --fatal-errors      treat all errors as fatal
```

<!-- source-page: 73; block: en-0646 -->

Exemple : lire des données muettes avec une fréquence d'échantillonnage de 48kHz, 2 canaux et 16 bits via la carte son 0

<!-- source-page: 73; block: en-0647 -->

```text
# aplay -D hw:0,0 --period-size=1024 --buffer-size=4096 -r 48000 -c 2 -f s16_le /dev/zero
```

<!-- source-page: 73; block: en-0648 -->

##### 3.2.4.2 un enregistrement {#3242-arecord}

<!-- source-page: 73; block: en-0649 -->

```text
Usage: arecord [OPTION]... [FILE]...
-h, --help              help
    --version           print current version
-l, --list-devices      list all soundcards and digital audio devices
-L, --list-pcms         list device names
-D, --device=NAME       select PCM by name
-q, --quiet             quiet mode
-t, --file-type TYPE    file type (voc, wav, raw or au)
-c, --channels=#        channels
-f, --format=FORMAT     sample format (case insensitive)
-r, --rate=#            sample rate
-d, --duration=#        interrupt after # seconds
-s, --samples=#         interrupt after # samples per channel
-M, --mmap              mmap stream
-N, --nonblock          nonblocking mode
-F, --period-time=#     distance between interrupts is # microseconds
-B, --buffer-time=#     buffer duration is # microseconds
    --period-size=#     distance between interrupts is # frames
    --buffer-size=#     buffer duration is # frames
-A, --avail-min=#       min available space for wakeup is # microseconds
-R, --start-delay=#     delay for automatic PCM start is # microseconds
                        (relative to buffer size if <= 0)
-T, --stop-delay=#      delay for automatic PCM stop is # microseconds from xrun
-v, --verbose           show PCM structure and setup (accumulative)
-V, --vumeter=TYPE      enable VU meter (TYPE: mono or stereo)
-I, --separate-channels one file for each channel
-i, --interactive       allow interactive operation from stdin
-m, --chmap=ch1,ch2,..  Give the channel map to override or follow
    --disable-resample  disable automatic rate resample
    --disable-channels  disable automatic channel conversions
    --disable-format    disable automatic format conversions
    --disable-softvol   disable software volume control (softvol)
    --test-position     test ring buffer position
    --test-coef=#       test coefficient for ring buffer position (default 8)
                        expression for validation is: coef * (buffer_size / 2)
    --test-nowait       do not wait for ring buffer - eats whole CPU
    --max-file-time=#   start another output file when the old file has recorded
                        for this many seconds
    --process-id-file   write the process ID here
    --use-strftime      apply the strftime facility to the output file name
    --dump-hw-params    dump hw_params of the device
    --fatal-errors      treat all errors as fatal
```

<!-- source-page: 74; block: en-0651 -->

Exemple : Enregistrez de l'audio avec une fréquence d'échantillonnage de 16kHz, 8 canaux et 32 bits via la carte son 0

<!-- source-page: 74; block: en-0652 -->

```text
# arecord -D hw:0,0 --period-size=1024 --buffer-size=4096 -r 16000 -c 8 -f s32_le r.wav
```

<!-- source-page: 74; block: en-0653 -->

##### 3.2.4.3 un enregistrement | jouer {#3243-arecord--aplay}

<!-- source-page: 74; block: en-0654 -->

Les deux peuvent être connectés via un pipeline pour obtenir une fonction de bouclage, ce qui est pratique pour le débogage des pilotes et les tests de métriques.

<!-- source-page: 74; block: en-0655 -->

Exemple : capture de la carte son 0 -&gt; lecture de la carte son 1

<!-- source-page: 74; block: en-0656 -->

```text
# arecord -D hw:0,0 --period-size=1024 --buffer-size=4096 -r 48000 -c 2 -f s16_le -t raw |
aplay -D hw:1,0 --period-size=1024 --buffer-size=4096 -r 48000 -c 2 -f s16_le -t raw
```

<!-- source-page: 74; block: en-0657 -->

##### 3.2.4.4 mélangeur {#3244-amixer}

<!-- source-page: 74; block: en-0658 -->

Contrôler les commutateurs internes du chemin du codec, et mettre en œuvre le routage audio, le contrôle du volume, etc. en se référant au diagramme de topologie audio dans le manuel du codec (comme la figure 3-2 RK3308 codec)

<!-- source-page: 75; block: en-0659 -->

![Exemple technique de la source: 3.2.4.4 amixeur (p. 75)](/docs/rockchip-audio/assets/en-p075-fig01.webp)

<!-- source-page: 75; block: en-0660 -->

Figure 3-2 Codec RK3308

<!-- source-page: 75; block: en-0661 -->

```text
Usage: amixer <options> [command]
Available options:
  -h,--help       this help
  -c,--card N     select the card
  -D,--device N   select the device, default 'default'
  -d,--debug      debug mode
  -n,--nocheck    do not perform range checking
  -v,--version    print version of this program
  -q,--quiet      be quiet
  -i,--inactive   show also inactive controls
  -a,--abstract L select abstraction level (none or basic)
  -s,--stdin      Read and execute commands from stdin sequentially
  -R,--raw-volume Use the raw value (default)
  -M,--mapped-volume Use the mapped volume
Available commands:
  scontrols       show all mixer simple controls
  scontents       show contents of all mixer simple controls (default command)
  sset sID P      set contents for one mixer simple control
  sget sID        get contents for one mixer simple control
  controls        show all controls for given card
  contents        show contents of all controls for given card
  cset cID P      set control contents for one control
  cget cID        get control contents for one control
```

<!-- source-page: 76; block: en-0663 -->

Exemple : interrogez les commandes de la carte son et basculez le chemin de lecture sur SPK.

<!-- source-page: 76; block: en-0664 -->

```text
# amixer -c 0 contents
numid=1,iface=MIXER,name='Playback Path'
  ; type=ENUMERATED,access=rw------,values=1,items=11
  ; Item #0 'OFF'
  ; Item #1 'RCV'
  ; Item #2 'SPK'
  ; Item #3 'HP'
  ; Item #4 'HP_NO_MIC'
  ; Item #5 'BT'
  ; Item #6 'SPK_HP'
  ; Item #7 'RING_SPK'
  ; Item #8 'RING_HP'
  ; Item #9 'RING_HP_NO_MIC'
  ; Item #10 'RING_SPK_HP'
  : values=0
...
# amixer -c 0 cset numid=1 2
numid=1,iface=MIXER,name='Playback Path'
  ; type=ENUMERATED,access=rw------,values=1,items=11
  ; Item #0 'OFF'
  ; Item #1 'RCV'
  ; Item #2 'SPK'
  ; Item #3 'HP'
  ; Item #4 'HP_NO_MIC'
  ; Item #5 'BT'
  ; Item #6 'SPK_HP'
  ; Item #7 'RING_SPK'
  ; Item #8 'RING_HP'
  ; Item #9 'RING_HP_NO_MIC'
  ; Item #10 'RING_SPK_HP'
  : values=2
```

<!-- source-page: 76; block: en-0665 -->

##### 3.2.4.5 alsaloop {#3245-alsaloop}

<!-- source-page: 76; block: en-0666 -->

Prise en charge du routage entre n'importe quelle carte son

<!-- source-page: 76; block: en-0667 -->

Prise en charge de la synchronisation d'horloge adaptative

<!-- source-page: 76; block: en-0668 -->

Prise en charge du rééchantillonnage auto-adaptatif

<!-- source-page: 76; block: en-0669 -->

Prise en charge de la redirection des contrôles du mixeur

<!-- source-page: 76; block: en-0670 -->

```text
Usage: alsaloop [OPTION]...
-h,--help      help
-g,--config    configuration file (one line = one job specified)
-d,--daemonize daemonize the main process and use syslog for errors
-P,--pdevice   playback device
-C,--cdevice   capture device
-X,--pctl      playback ctl device
-Y,--cctl      capture ctl device
-l,--latency   requested latency in frames
-t,--tlatency  requested latency in usec (1/1000000sec)
-f,--format    sample format
-c,--channels  channels
-r,--rate      rate
-n,--resample  resample in alsa-lib
-A,--samplerate use converter (0=sincbest,1=sincmedium,2=sincfastest,
                               3=zerohold,4=linear)
-B,--buffer    buffer size in frames
-E,--period    period size in frames
-s,--seconds   duration of loop in seconds
-b,--nblock    non-block mode (very early process wakeup)
-S,--sync      sync mode(0=none,1=simple,2=captshift,3=playshift,4=samplerate,
                         5=auto)
-a,--slave     stream parameters slave mode (0=auto, 1=on, 2=off)
-T,--thread    thread number (-1 = create unique)
-m,--mixer  redirect mixer, argument is:
            SRC_SLAVE_ID(PLAYBACK)[@DST_SLAVE_ID(CAPTURE)]
-O,--ossmixer   rescan and redirect oss mixer, argument is:
            ALSA_ID@OSS_ID  (for example: "Master@VOLUME")
-e,--effect    apply an effect (bandpass filter sweep)
-v,--verbose   verbose mode (more -v means more verbose)
-w,--workaround use workaround (serialopen)
-U,--xrun      xrun profiling
-W,--wake      process wake timeout in ms
-z,--syslog    use syslog for errors
Recognized sample formats are: S8 U8 S16_LE S16_BE U16_LE U16_BE S24_LE S24_BE U24_LE U24_BE
S32_LE S32_BE U32_LE U32_BE FLOAT_LE FLOAT_BE FLOAT64_LE FLOAT64_BE IEC958_SUBFRAME_LE
IEC958_SUBFRAME_BE MU_LAW A_LAW IMA_ADPCM MPEG GSM SPECIAL S24_3LE S24_3BE U24_3LE U24_3BE
S20_3LE S20_3BE U20_3LE U20_3BE S18_3LE S18_3BE U18_3LE U18_3BE G723_24 G723_24_1B G723_40
G723_40_1B DSD_U8 DSD_U16_LE DSD_U32_LE DSD_U16_BE
Tip #1 (usable 500ms latency, good CPU usage, superb xrun prevention):
  alsaloop -t 500000
Tip #2 (superb 1ms latency, but heavy CPU usage):
  alsaloop -t 1000
Sync mode specification for capture to playback stream:
 0 or none       - do not touch the stream
 1 or simple     - add or remove samples to keep
                   both streams synchronized
 2 or captshift  - use driver for the capture device
                   (if supported) to compensate
                   the rate shift
 3 or playshift  - use driver for the playback device
                   (if supported) to compensate
                   the rate shift
 4 or samplerate - use samplerate library to do rate resampling
 5 or auto       - automatically selects the best method
                   in this order: captshift, playshift,
                   samplerate, simple
```

<!-- source-page: 78; block: en-0673 -->

Exemple : l'audio enregistré par la carte son 0 est lu via la carte son 1 et le mode de synchronisation utilise la stratégie 1 (ajout ou suppression d'échantillons).

<!-- source-page: 78; block: en-0674 -->

```text
# alsaloop -C hw:0,0 -P hw:1,0 -t 10000  -A 3 -S 1 -b -v
```

<!-- source-page: 78; block: en-0675 -->

Remarque :

<!-- source-page: 78; block: en-0676 -->

Si les sources d'horloge des cartes son 0 et 1 sont les mêmes (par exemple, le même OSC), il n'y a pas d'erreur cumulative asynchrone. Si la carte son 0 est une UAC (source d'horloge du PC) et la carte son 1 est une carte son système (source d'horloge du périphérique), étant donné que les sources d'horloge sont différentes, des erreurs cumulatives se produiront inévitablement au fil du temps, entraînant une perte audio. Dans ce cas, une compensation logicielle (telle que l'ajout ou la soustraction d'échantillons) ou une compensation matérielle (telle qu'une compensation d'horloge audio) est requise.

<!-- source-page: 78; block: en-0677 -->

#### 3.2.5 minuscule-alsa {#325-tiny-alsa}

<!-- source-page: 78; block: en-0678 -->

RK Android SDK est livré par défaut avec les outils Tiny-Alsa.

<!-- source-page: 78; block: en-0679 -->

##### 3.2.5.1 tinypcminfo {#3251-tinypcminfo}

<!-- source-page: 78; block: en-0680 -->

Recherchez le taux d'échantillonnage, le format, le nombre de canaux, etc. pris en charge par la carte son.

<!-- source-page: 78; block: en-0681 -->

```text
Usage: tinypcminfo [-D card] [-d device]
```

<!-- source-page: 78; block: en-0682 -->

Exemple :

<!-- source-page: 78; block: en-0683 -->

```text
# tinypcminfo -D 0
Info for card 0, device 0:
PCM out:
Access: 0x000009
Format0: 0x000044
Format1: 0x000010
Format Name: S16_LE, S24_LE, S32_LE
Subformat: 0x000001
Rate: min=16000Hz max=48000Hz
Channels: min=2 max=2
Sample bits: min=16 max=32
Period size: min=4 max=65536
Period count: min=2 max=4096
PCM in:
Access: 0x000009
Format0: 0x000044
Format1: 0x000010
Format Name: S16_LE, S24_LE, S32_LE
Subformat: 0x000001
Rate: min=16000Hz max=48000Hz
Channels: min=2 max=2
Sample bits: min=16 max=32
Period size: min=4 max=65536
Period count: min=2 max=4096
```

<!-- source-page: 79; block: en-0685 -->

##### 3.2.5.2 petit jeu {#3252-tinyplay}

<!-- source-page: 79; block: en-0686 -->

```text
Usage: tinyplay file.wav [-D card] [-d device] [-p period_size] [-n n_periods]
```

<!-- source-page: 79; block: en-0687 -->

Exemple : lire un fichier audio 1k0

<!-- source-page: 79; block: en-0688 -->

```text
# tinyplay /sdcard/1k0.wav -D 0 -d 0 -p 1024 -n 3
Playing sample: 2 ch, 44100 hz, 32 bit
```

<!-- source-page: 79; block: en-0689 -->

##### 3.2.5.3 petite casquette {#3253-tinycap}

<!-- source-page: 79; block: en-0690 -->

```text
Usage: tinycap file.wav [-D card] [-d device] [-c channels] [-r rate] [-b bits] [-p
period_size] [-n n_periods]
```

<!-- source-page: 79; block: en-0691 -->

Exemple : enregistrement audio à une fréquence d'échantillonnage de 44,1k

<!-- source-page: 79; block: en-0692 -->

```text
# tinycap /sdcard/rec.wav -D 0 -d 0 –c 2 –r 44100 –b 16 –p 1024 –n 3
```

<!-- source-page: 79; block: en-0693 -->

##### 3.2.5.4 petit mélange {#3254-tinymix}

<!-- source-page: 79; block: en-0694 -->

Contrôler le commutateur de chemin interne du codec, contrôle du volume, etc. L'effet est équivalent à l'amixeur

<!-- source-page: 79; block: en-0695 -->

```text
usage: tinymix [-D card]
```

<!-- source-page: 79; block: en-0696 -->

Exemple : activez le commutateur de chemin Mono

<!-- source-page: 80; block: en-0697 -->

```text
# tinymix
Mixer name: 'rockchip,rt5640-codec'
Number of controls: 123
ctl     type    num    name                                    value
0       BOOL    1      Mono Playback Switch                    Off
1       INT     2      Mono DAC Playback Volume                175 175
2       BOOL    2      Speaker Channel Switch                  Off Off
3       INT     2      Speaker Playback Volume                 31 31
4       BOOL    2      HP Channel Switch                       Off Off
...
# tinymix "Mono Playback Switch" 1
Mono Playback Switch: On
```

<!-- source-page: 80; block: en-0698 -->

#### 3.2.6 Profilage xrun {#326-xrun-profiling}

<!-- source-page: 80; block: en-0699 -->

Dans le contexte du traitement audio, un xrun est une condition d'erreur qui se produit lorsque le flux de données audio est interrompu ou perturbé, entraînant une perte de synchronisation entre la sortie et l'entrée audio. Il existe deux types de xrun : les sous-exécutions et les dépassements.

<!-- source-page: 80; block: en-0700 -->

Les sous-utilisations se produisent lorsque le tampon audio n'est pas rempli de données à temps pour que le périphérique audio puisse les lire, ce qui entraîne un espace ou un silence dans la sortie audio. Des dépassements se produisent lorsque le tampon audio n'est pas lu à temps, ce qui entraîne la suppression par le périphérique audio d'une partie des données audio entrantes.

<!-- source-page: 80; block: en-0701 -->

Dans le noyau Linux, le framework ALSA (Advanced Linux Sound Architecture) prend en charge la gestion des xruns. ALSA fournit un système de gestion de tampon pour garantir un flux continu de données audio et empêcher les xruns de se produire. Lorsqu'un xrun se produit, ALSA génère une interruption pour informer le pilote du périphérique audio que le tampon est vide ou plein, permettant au pilote de remplir ou de vider le tampon si nécessaire pour empêcher le xrun de se reproduire.

<!-- source-page: 80; block: en-0702 -->

Pour gérer efficacement les xruns, les pilotes de périphériques audio doivent être conçus pour prendre en charge le traitement audio en temps réel avec une faible latence et un débit élevé. Cela implique l'utilisation de techniques de mise en mémoire tampon efficaces, telles que la prélecture et la double mise en mémoire tampon, pour garantir que les données audio sont toujours disponibles pour la lecture ou l'enregistrement. De plus, les pilotes de périphériques audio doivent être optimisés pour minimiser la latence de la transmission des données audio et doivent implémenter des routines de gestion des erreurs pour récupérer des xruns le plus rapidement possible.

<!-- source-page: 80; block: en-0703 -->

##### 3.2.6.1 xrun kmsg {#3261-xrun-kmsg}

<!-- source-page: 80; block: en-0704 -->

1. Activer la configuration XRUN

<!-- source-page: 80; block: en-0705 -->

```text
CONFIG_SND_DEBUG
CONFIG_SND_PCM_XRUN_DEBUG
CONFIG_SND_VERBOSE_PROCFS
```

<!-- source-page: 80; block: en-0706 -->

Les commutateurs de débogage xrun sont présentés dans le tableau 3-1 ci-dessous. Si vous devez prendre en charge tous les commutateurs, prenez simplement la somme.

<!-- source-page: 81; block: en-0707 -->

| Valeur binaire | Descriptif |
| --- | --- |
| 1 | Débogage de base - afficher xruns dans l'interface ksyslog |
| 2 | Dump stack - dump stack pour le débogage de base |
| 4 | Vérification des jiffies - comparez la position avec les jiffies (une sorte d'horloge monotone dans le noyau), affichez ce qui a changé lorsque le débogage de base est activé |

<!-- source-page: 81; block: en-0708 -->

Tableau 3-1 Commutateur de débogage xrun

<!-- source-page: 81; block: en-0709 -->

2. Activer tous les commutateurs de débogage xrun pour les appareils de lecture de carte son 0

<!-- source-page: 81; block: en-0710 -->

```text
# echo 7 > /proc/asound/card0/pcm0p/xrun_debug
```

<!-- source-page: 81; block: en-0711 -->

3. Lorsque le tampon annulaire DMA de lecture est sous-utilisé, des exemples de journaux similaires sont les suivants :

<!-- source-page: 81; block: en-0712 -->

```text
asoc-simple-card rk809-sound: XRUN: pcmC0D0p:0
CPU: 3 PID: 657 Comm: sh Not tainted 4.19.161 #509
Hardware name: Generic DT based system
[<b010f47c>] (unwind_backtrace) from [<b010b9a8>] (show_stack+0x10/0x14)
[<b010b9a8>] (show_stack) from [<b0850b58>] (dump_stack+0x90/0xa4)
[<b0850b58>] (dump_stack) from [<b06a39c4>] (__snd_pcm_xrun+0xa0/0x114)
[<b06a39c4>] (__snd_pcm_xrun) from [<b069dac4>] (snd_pcm_stop_xrun+0x64/0x68)
[<b069dac4>] (snd_pcm_stop_xrun) from [<b0695c4c>](snd_info_text_entry_release+0x34/0x7c)
[<b0695c4c>] (snd_info_text_entry_release) from [<b02694a4>] (close_pdeo+0x54/0x100)
[<b02694a4>] (close_pdeo) from [<b02695c0>] (proc_reg_release+0x70/0x78)
[<b02695c0>] (proc_reg_release) from [<b0210ac8>] (__fput+0x88/0x1c4)
[<b0210ac8>] (__fput) from [<b01412d4>] (task_work_run+0x94/0xb4)
[<b01412d4>] (task_work_run) from [<b010b48c>] (do_work_pending+0xc8/0xd0)
[<b010b48c>] (do_work_pending) from [<b0101064>] (slow_work_pending+0xc/0x20)
```

<!-- source-page: 81; block: en-0713 -->

##### 3.2.6.2 Trace xrun {#3262-xrun-ftrace}

<!-- source-page: 81; block: en-0714 -->

En plus des informations de débogage du journal du noyau, l'événement trace de xrun fournit des informations de débogage plus détaillées, telles que hwptr et applptr. Cette section nécessite l'activation du débogage de la trace du noyau. Les événements de trace du noyau pris en charge par ALSA sont présentés dans le tableau 3-2.

<!-- source-page: 81; block: en-0715 -->

| Événement de suivi | Descriptif |
| --- | --- |
| snd_pcm:applptr | Mettre à jour le pointeur de l'application |
| snd_pcm:hw_ptr_error | Erreur de pointeur DMA |
| snd_pcm:xrun | xrun |
| snd_pcm:hwptr | Mettre à jour le pointeur DMA |

<!-- source-page: 81; block: en-0716 -->

1. Activer la configuration FTRACE

<!-- source-page: 82; block: en-0717 -->

```text
CONFIG_FUNCTION_TRACER
CONFIG_FUNCTION_GRAPH_TRACER
CONFIG_STACK_TRACER
CONFIG_DYNAMIC_FTRACE
```

<!-- source-page: 82; block: en-0718 -->

2. Lire l'audio en arrière-plan

<!-- source-page: 82; block: en-0719 -->

```text
# aplay -D hw:0,0 --period-size=128 --buffer-size=256 -r 48000 -f dat /dev/zero &
```

<!-- source-page: 82; block: en-0720 -->

3. L'activation des événements de trace audio peut analyser les informations détaillées de lecture/écriture des producteurs et des consommateurs de mémoire tampon, ce qui facilite la localisation des problèmes.

<!-- source-page: 82; block: en-0721 -->

```text
# cd /sys/kernel/debug/tracing
# echo "snd_pcm:applptr" >> set_event
# echo "snd_pcm:hwptr" >> set_event
# echo "snd_pcm:xrun" >> set_event
# cat trace | head -20
...
178.109942: applptr: pcmC0D0p/sub0: prev=0, curr=128, avail=128, period=128, buf=256
178.109981: applptr: pcmC0D0p/sub0: prev=128, curr=256, avail=0, period=128, buf=256
178.110224: hwptr:   pcmC0D0p/sub0: POS: pos=24, old=0, base=0, period=128, buf=256
178.110234: applptr: pcmC0D0p/sub0: prev=256, curr=280, avail=0, period=128, buf=256
178.112441: hwptr:   pcmC0D0p/sub0: IRQ: pos=128, old=24, base=0, period=128, buf=256
178.112510: applptr: pcmC0D0p/sub0: prev=280, curr=384, avail=0, period=128, buf=256
178.112553: hwptr:   pcmC0D0p/sub0: POS: pos=136, old=128, base=0, period=128, buf=256
178.112556: applptr: pcmC0D0p/sub0: prev=384, curr=392, avail=0, period=128, buf=256
178.115176: hwptr:   pcmC0D0p/sub0: IRQ: pos=0, old=136, base=0, period=128, buf=256
178.115270: applptr: pcmC0D0p/sub0: prev=392, curr=512, avail=0, period=128, buf=256
178.115321: hwptr:   pcmC0D0p/sub0: POS: pos=8, old=256, base=256, period=128, buf=256
178.115327: applptr: pcmC0D0p/sub0: prev=512, curr=520, avail=0, period=128, buf=256
```

<!-- source-page: 82; block: en-0722 -->

Pour plus de détails, veuillez vous référer à : kernel/Documentation/trace/*

<!-- source-page: 82; block: en-0723 -->

##### 3.2.6.3 trace-cmd {#3263-trace-cmd}

<!-- source-page: 82; block: en-0724 -->

trace-cmd est l'application frontale de ftrace, qui simplifie les étapes de fonctionnement de ftrace , comme le montre l'exemple suivant :

<!-- source-page: 82; block: en-0725 -->

```text
# trace-cmd record -e snd_pcm:hwptr -e snd_pcm:applptr -e snd_pcm:xrun
# trace-cmd report
```

<!-- source-page: 82; block: en-0726 -->

Pour plus de détails, veuillez vous référer à : trace-cmd

<!-- source-page: 83; block: en-0727 -->

##### 3.2.6.4 Requin-noyau {#3264-kernelshark}

<!-- source-page: 83; block: en-0728 -->

KernelShark est l'application frontale de trace-cmd , qui présente graphiquement les données de trace-cmd . Veuillez vous référer à: KernelShark

<!-- source-page: 83; block: en-0729 -->

### 3.3 Outils informatiques {#33-pc-tools}

<!-- source-page: 83; block: en-0730 -->

Audacity et Audition sont tous deux des outils d'analyse et de traitement audio pour la plate-forme PC, qui peuvent être utilisés pour analyser les problèmes audio tels que les pertes, le bruit, la distorsion et les interférences à fréquence constante.

<!-- source-page: 83; block: en-0731 -->

## 4. FAQ {#4-faq}

<!-- source-page: 83; block: en-0732 -->

### 4.1 Prise en charge des interfaces audio {#41-audio-interface-support}

<!-- source-page: 83; block: en-0733 -->

Veuillez vous référer aux fonctionnalités audio de Rockchip et à la fiche technique de la puce.

<!-- source-page: 83; block: en-0734 -->

### 4.2 Échec de l'enregistrement des cartes son {#42-failed-to-register-sound-cards}

<!-- source-page: 83; block: en-0735 -->

Confirmez que la configuration du pilote de la carte son est compilée dans le système conformément à Exemple d'ajout d'une carte son

<!-- source-page: 83; block: en-0736 -->

Selon kmsg pour localiser le problème : DAI, CODEC ou Machine, par exemple, le journal suivant indique que DAI n'est pas enregistré

<!-- source-page: 83; block: en-0737 -->

[ 0.584114] rk-multicodecs vad-sound : ASoC : CPU DAI (null) non enregistré

<!-- source-page: 83; block: en-0738 -->

Pour vérifier s'il s'agit d'un échec DAI : lorsque les ressources du canal DMA sont insuffisantes, l'enregistrement DAI échoue, fermez les autres modules qui utilisent DMA et confirmez à nouveau.

<!-- source-page: 83; block: en-0739 -->

Pour vérifier s'il s'agit d'un échec du CODEC : utilisez un multimètre et un oscilloscope pour mesurer la tension et l'horloge du CODEC, tout en confirmant si la communication du périphérique i2c est normale avec les outils i2c.

<!-- source-page: 83; block: en-0740 -->

### 4.3 La lecture n'a pas de son {#43-playback-has-no-sound}

<!-- source-page: 83; block: en-0741 -->

Confirmez que la source audio n'est pas un fichier mis en sourdine.

<!-- source-page: 83; block: en-0742 -->

Utilisez aplay ou tinyplay pour jouer, déterminez si le problème se produit dans l'espace utilisateur ou dans le noyau.

<!-- source-page: 83; block: en-0743 -->

Attendre plus de 10 secondes pendant la lecture pour déterminer s'il s'agit d'un problème d'erreur d'E/S provoqué par un délai d'attente.

<!-- source-page: 83; block: en-0744 -->

Utilisez amixer ou tinymix pour vérifier si le chemin DAC interne du CODEC est activé et si le volume est coupé.

<!-- source-page: 83; block: en-0745 -->

Vérifiez la configuration du registre et confirmez si la configuration est correcte avec le manuel de la puce ou le manuel du CODEC : IOMUX, DAI, CODEC.

<!-- source-page: 84; block: en-0746 -->

Utilisez un multimètre et un oscilloscope pour mesurer la tension, l'horloge et les données. Confirmez la tension, l'horloge est normale et il y a une forme d'onde sur la ligne de données ; mesurez si le signal de sortie analogique à l'extrémité proche du CODEC est normal, mesurez le niveau du gpio activé par le PA et localisez le problème étape par étape.

<!-- source-page: 84; block: en-0747 -->

### 4.4 Distorsion de lecture {#44-playback-distortion}

<!-- source-page: 84; block: en-0748 -->

Utilisez aplay ou tinyplay pour lire des fichiers audio 1k0.

<!-- source-page: 84; block: en-0749 -->

Ajustez le volume pour voir si la distorsion est liée au niveau de volume.

<!-- source-page: 84; block: en-0750 -->

Utilisez un oscilloscope pour vérifier le signal de sortie du CODEC pour déceler tout écrêtage ou tout autre phénomène de distorsion. Vérifiez si l’horloge du CODEC ou de la source d’entrée est stable.

<!-- source-page: 84; block: en-0751 -->

Utilisez un multimètre pour vérifier si l'alimentation est normale et assurez-vous qu'elle répond aux spécifications d'alimentation décrites dans le manuel de la puce.

<!-- source-page: 84; block: en-0752 -->

Ajustez le nombre de cycles et la taille du tampon DMA pour voir s’il y a une amélioration.

<!-- source-page: 84; block: en-0753 -->

Étape par étape pour inspecter les nœuds susceptibles de contribuer à la distorsion.

<!-- source-page: 84; block: en-0754 -->

### 4.5 L'enregistrement n'a pas de son {#45-record-has-no-sound}

<!-- source-page: 84; block: en-0755 -->

Générez un signal de forme d'onde 1kHz à l'aide du générateur de signaux, puis introduisez-le dans le CODEC.

<!-- source-page: 84; block: en-0756 -->

Utilisez arecord ou tinycap pour enregistrer et localisez si le problème se produit dans l'espace utilisateur ou dans le noyau.

<!-- source-page: 84; block: en-0757 -->

Attendre plus de 10 secondes pendant la capture pour déterminer s'il s'agit d'un problème d'erreur d'E/S provoqué par un délai d'attente.

<!-- source-page: 84; block: en-0758 -->

Utilisez amixer ou tinymix pour vérifier si le chemin ADC interne du CODEC est activé et si le volume est coupé

<!-- source-page: 84; block: en-0759 -->

Vérifiez la configuration du registre et confirmez si la configuration est correcte avec le manuel de la puce ou le manuel du CODEC : IOMUX, DAI, CODEC.

<!-- source-page: 84; block: en-0760 -->

Utilisez un multimètre et un oscilloscope pour mesurer la tension, l'horloge et les données. Confirmez la tension, l'horloge est normale et il y a une forme d'onde sur la ligne de données ; mesurez si le signal d'entrée analogique près du CODEC est normal et localisez le problème par niveau.

<!-- source-page: 84; block: en-0761 -->

### 4.6 Distorsion d'enregistrement {#46-record-distortion}

<!-- source-page: 84; block: en-0762 -->

Générez un signal de forme d'onde 1kHz à l'aide du générateur de signaux, puis introduisez-le dans le CODEC.

<!-- source-page: 84; block: en-0763 -->

Enregistrez avec arecord ou tinycap, sortez des données avec bouclage, mesurez avec un oscilloscope ; ou analysez avec PC Tool.

<!-- source-page: 84; block: en-0764 -->

Ajustez le gain numérique ou analogique, observez la forme d'onde de bouclage et comparez les données mesurées aux données de test pour voir si elles correspondent.

<!-- source-page: 84; block: en-0765 -->

Étape par étape pour inspecter les nœuds susceptibles de contribuer à la distorsion.

<!-- source-page: 85; block: en-0766 -->

### 4.7 Vitesse de lecture excessive ou insuffisante {#47-excessive-or-insufficient-playback-rate}

<!-- source-page: 85; block: en-0767 -->

Vérifiez le résumé de clk pour confirmer si les horloges (MCLK, BCLK, LRCK) sont exactes.

<!-- source-page: 85; block: en-0768 -->

Utilisez l'oscilloscope pour confirmer que le signal d'horloge est précis.

<!-- source-page: 85; block: en-0769 -->

Utilisez PC Tool pour enregistrer le signal de sortie et confirmer s'il y a une perte ou un ajout de données.

<!-- source-page: 85; block: en-0770 -->

Utilisez l'analyseur logique pour vider les données de sortie de la puce afin de confirmer s'il y a une perte ou un ajout de données.

<!-- source-page: 85; block: en-0771 -->

### 4.8 Décrocheurs réguliers {#48-regular-dropouts}

<!-- source-page: 85; block: en-0772 -->

Des problèmes d'abandon réguliers se produisent généralement dans des systèmes hétérogènes, tels que les scénarios d'application UAC, les scénarios d'application vocale BT, le streaming audio réseau, etc.

<!-- source-page: 85; block: en-0773 -->

La raison fondamentale est que l’horloge est asynchrone et que des erreurs accumulées se produisent au fil du temps. Ce type de problème peut être résolu par la compensation de l'horloge audio.

<!-- source-page: 85; block: en-0774 -->

Un traitement anormal des limites de la mémoire tampon peut également provoquer des interruptions et du bruit réguliers. Le problème peut être analysé via le profilage xrun.

<!-- source-page: 85; block: en-0775 -->

### 4.9 Bruit {#49-noise}

<!-- source-page: 85; block: en-0776 -->

Il existe de nombreuses raisons à l'origine du bruit, et certaines méthodes couramment utilisées pour localiser le bruit sont les suivantes :

<!-- source-page: 85; block: en-0777 -->

Vérifiez si le signal d'horloge est précis et si la gigue est trop importante. Par exemple, pour l'audio HDA, la gigue doit être inférieure à 0.5 ns.

<!-- source-page: 85; block: en-0778 -->

Confirmez s'il y a des problèmes sur le signal de l'horloge, en particulier dans la plage de jugement de valeur efficace du bord. Si des problèmes se produisent, ils seront reconnus par la puce comme l'horloge, causant des problèmes de chronométrage. L'IO sur la plate-forme RK a une fonction de déclenchement Schmitt (veuillez consulter le manuel de la puce pour le support, comme RV1126), qui peut effectivement filtrer les problèmes de glissades et résoudre le problème de bruit causé par les problèmes aléatoires.

<!-- source-page: 85; block: en-0779 -->

Confirmez l'alimentation électrique et la masse du CODEC. Le CODEC est sensible au bruit de l'alimentation, et tout bruit couplé à l'alimentation ou à la masse entraînera une dégradation des performances du CODEC, augmentera le bruit de fond et provoquera du bruit.

<!-- source-page: 85; block: en-0780 -->

Utilisez des circuits différentiels dans le matériel pour supprimer le bruit de mode commun.

<!-- source-page: 85; block: en-0781 -->

Vérifiez la disposition du PCB matériel et recherchez la source du bruit.

<!-- source-page: 85; block: en-0782 -->

### 4.10 XRUN {#410-xrun}

<!-- source-page: 85; block: en-0783 -->

Pour le noyau xrun, reportez-vous à la section de profilage xrun et répertoriez les autres points de profilage comme suit :

<!-- source-page: 85; block: en-0784 -->

Utilisez une programmation multithread côté application, séparez les threads de lecture/écriture des threads de traitement audio et assurez-vous que l'interaction des données avec le noyau n'est pas interrompue.

<!-- source-page: 85; block: en-0785 -->

Les problèmes de planification du système peuvent être analysés via systrace ou ftrace.

<!-- source-page: 85; block: en-0786 -->

Le blocage de l'IO de stockage peut provoquer le blocage de la lecture des données. Lecture d'un fichier de périphérique RAM (comme /dev/zero)

<!-- source-page: 86; block: en-0787 -->

peut aider à déterminer si c'est le cas. Vérifiez si l'horloge est précise, ce qui peut entraîner une consommation excessive de données. Se reporter au taux de lecture excessif ou insuffisant, Les abandons réguliers

<!-- source-page: 86; block: en-0788 -->

### 4.11 Erreur d'E/S {#411-io-error}

<!-- source-page: 86; block: en-0789 -->

Lorsqu'il n'y a pas de réponse après une lecture ou un enregistrement pendant plus de 10 secondes, le journal du noyau affiche : erreur de lecture/capture d'écriture (problème DMA ou IRQ ?) .

<!-- source-page: 86; block: en-0790 -->

Vérifiez le registre FIFO COUNT du contrôleur DAI à l'aide de Register pour voir si le comptage s'est arrêté.

<!-- source-page: 86; block: en-0791 -->

Vérifiez si l'interruption DMA est mise à jour à l'aide de procfs : cat /proc/interrupts &#124; grep dma .

<!-- source-page: 86; block: en-0792 -->

Vérifiez si le registre d'état du canal du contrôleur DMA (adresse de décalage : 0x100) est anormalement arrêté à l'aide du registre.

<!-- source-page: 86; block: en-0793 -->

Lorsque le DAI fonctionne en tant qu'esclave, assurez-vous que l'horloge du périphérique externe fonctionne en continu pendant tout le cycle de vie du DAI. Si cela ne peut pas être garanti, gardez-le toujours allumé.

{% endraw %}
