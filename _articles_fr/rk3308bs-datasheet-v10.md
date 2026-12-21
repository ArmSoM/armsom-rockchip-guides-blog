---
title: 'RK3308B-S Fiche technique V1.0: téléchargement, architecture audio et guide électrique'
description: Téléchargez le manuel de 72 pages RK3308B-S V1.0 et examinez les différences B-S/H-S, les dessins de paquets, les données audio, électriques et thermiques.
excerpt: Téléchargez le manuel de 72 pages RK3308B-S V1.0 et examinez les différences B-S/H-S, les dessins de paquets, les données audio, électriques et thermiques.
translation_key: rk3308bs-datasheet-v10
slug: rk3308bs-datasheet-v10
lang: fr
date: '2026-11-02'
author: ArmSoM
category: production
products:
- P2pro
tags:
- RK3308B-S
- RK3308
- P2pro
- Audio
- IdO
- ArmSoM
image: /assets/rk3308bs/block-diagram.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

![Illustration originale — RK3308B-S](/assets/rk3308bs/block-diagram.webp)

Téléchargez la fiche technique V1.0, 2021-10-10, 72 pages**originale**RK3308B-S, avec ce guide technique sur l'architecture, l'audio, l'emballage, les limites électriques et les données thermiques. Ce n'est pas une traduction linéaire; des cartes complètes de boules, des tables de multiplexage et des tables électriques restent dans le PDF.

## Téléchargement et champ de variante {#download-and-variant-scope}

[Télécharger la fiche technique originale de RK3308B-S V1.0](/assets/rk3308bs/Rockchip-RK3308B-S-Datasheet-V1.0-20211010.pdf)

Le document couvre à la fois **RK3308B-S et RK3308H-S**. La 64MB DDR2 intégrée de H-S n'est pas une fonctionnalité B-S. Lisez les titres des variantes sur les tables paquet, bille-map et thermique. P2 Pro utilise B-S; le DDR installé et le stockage optionnel dépendent de sa configuration.

| Pages | Contenu |
|---|---|
| 7–14 | CPU, stockage, affichage, audio et connectivité |
| 15 / 16 | Diagrammes de blocs B-S/H-S |
| 17–20 | Marquage, colis et dimensions variables |
| 21–28 | Cartes de boules spécifiques aux variantes |
| 29–33 | Liste des numéros de broche B-S |
| 34–65 | Puissance, IO fonctionnelle, multiplexage et types IO |
| 66–71 | Limites absolues, conditions recommandées et données électriques interface/audio |
| 72 | Références thermiques pour les deux variantes |

## Calcul, mémoire et stockage {#compute-memory-and-storage}

Quatre cœurs Armv8-A Cortex-A35 supportent NEON. Le manuel énumère le cache d'instructions 32KB L1, le cache de données 32KB L1, 256KB L2 et 256KB SRAM. DDR2/DDR3/DDR3L/LPDDR2 adresse externe 16 bits jusqu'à 512MB.

eMMC prend en charge 4.41/4,51/5.0/5.1, 1/4/8-bit et jusqu'à HS200, explicitement sans que CMD ne soit demandé. NAND asynchrone, SPI NOR/NAND et SD sont également listés; cela ne signifie pas que chaque carte les peuple tous.

## Suivez le chemin de connexion audio {#follow-the-audio-connection-path}

| Fonction | V1.0 description et qualification |
|---|---|
| Codec | 24 bits ADC, jusqu'à huit canaux de microphone; 24 bits stéréo DAC |
| PDM | Jusqu'à huit micros mono ou quatre stéréo |
| I2S_8CH | Quatre composants : 0/1 se connectent à l'IO externe, 2/3 au codec interne |
| TDM | Partage les contrôleurs I2S correspondants; 192kHz@2CH, 48kHz@8CH listés |
| VAD | Détection d'activité monomicrophone avec options de stockage pré/post-événement multicanaux |
| SPDIF | Capacité TX/RX et HDMI ARC, pas un port vidéo HDMI embarqué |

Les contrôleurs, les liaisons internes et les ports de bord sont différents niveaux. Ne pas multiplier le nombre et les taux de canaux maximums ou ajouter chaque interface ensemble. VAD n'est pas un mot-symbole ou un algorithme de reconnaissance complet.

## Illustrations originales du paquet {#original-package-illustrations}

![Marquage RK3308B-S, page 17 originale](/assets/rk3308bs/marking.webp)

![RK3308B-S vues des paquets de haut, de côté et de bas, page originale 18](/assets/rk3308bs/package.webp)

Le manuel spécifie TFBGA355. Utiliser les dimensions et tolérances officielles pour les empreintes de BPC plutôt que pour mesurer les images Web. Les dessins de colis H-S adjacents ne doivent pas être remplacés.

## Préserver les conditions électriques et thermiques {#preserve-electrical-and-thermal-conditions}

| Paramètre | B-S V1.0 |
|---|---|
| Fréquence maximale A35, page 67 | 1.1GHz |
| Fourniture recommandée de CPU | Min à déterminer, type 0.90V, max à déterminer |
| TA ambiante recommandée | 0 / 25 / 85°C, min/typ/max |
| Température maximale de jonction | 125°C; chapitre thermique nécessite de rester en dessous |
| αJA / αJB / αJC | 45 / 35 / 15°C/W, valeurs de référence du fabricant |

Conditions thermiques: PCB à quatre couches, 101.6×114.3mm, 1.6mm épais, ambiant 25°C. Il ne s'agit pas de mesures de panneaux P2 Pro et ne prédisent pas directement la température des produits clos. Les courants Codec se réfèrent au domaine et au mode d'alimentation de codec spécifié, et non à la puissance de la carte entière.

## Différences par rapport aux pages Web publiques {#differences-from-public-webpages}

P2 Pro pages indique 1.2GHz/1.3GHz; cette table électrique indique 1.1GHz. La page générique RK3308 indique l'affichage 720P, tandis que B-S indique 1080p. Préserver les sources plutôt que de deviner ce qui s'applique au matériel livré. La plage 0–70°C documentée de P2 Pro ne doit pas devenir la plage 0–85°C de la puce.

Le fichier original et les filigranes sont inchangés. Vérifier la révision du silicium, les documents publiés, les BSP, l'approvisionnement, le schéma et les mesures avant la mise en oeuvre. Aucun essai matériel n'a été effectué pour cette série.

## Articles connexes et ressources officielles {#related-articles-and-official-resources}

- [RK3308B-S expliqué: appareils embarqués de communication vocale, audio et connecté](/fr/articles/rk3308bs-chip-guide/)
- [ArmSoM P2 Pro: capture de microphone, interaction vocale et audio réseau](/fr/articles/p2pro-voice-audio-applications/)
- [ArmSoM P2 Pro: acquisition IoT et développement de passerelle légère](/fr/articles/p2pro-iot-lightweight-gateway/)
- [Rockchip Audio](/fr/articles/023-rockchip-audio/)
- [Rockchip RK3308](https://www.rock-chips.com/a/cn/product/RK33xilie/2018/0614/908.html)
- [P2 Pro — Docs](https://docs.armsom.org/armsom-p2pro)
- [P2 Pro — ArmSoM](https://www.armsom.org/product-page/p2pro)
- [P2 Pro — BSP](https://github.com/ArmSoM/armsom-p2pro-bsp)
