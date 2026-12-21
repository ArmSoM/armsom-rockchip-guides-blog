---
title: 'Conception du codec audio RK730 : microphones, horloges I2S et sorties différentielles'
description: Lisez les chemins de signal, les fournitures, les exigences PLL et I2C de RK730 V1.2, avec des ambiguïtés de source et des vérifications d'intégration pour les projets audio CM1/Forge1.
excerpt: Lisez les chemins de signal, les fournitures, les exigences PLL et I2C de RK730 V1.2, avec des ambiguïtés de source et des vérifications d'intégration pour les projets audio CM1/Forge1.
translation_key: rk730-audio-codec-design
slug: rk730-audio-codec-design
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- CM1
- Forge1
tags:
- RK730
- conception matérielle
- ArmSoM
image: /assets/rk3572-hardware-20261119/rk730-v12-block.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

Mis à jour en fonction de la fiche technique V1.2 de RK730. Les paramètres sont des spécifications du fournisseur, pas des mesures matérielles ArmSoM. Révision de silicium de correspondance, connexions de carte, SDK/BSP et pilote. Tous les chiffres proviennent de l'original anglais fourni.

[![Conception du codec audio RK730 : microphones, horloges I2S et sorties différentielles](/assets/rk3572-hardware-20261119/rk730-v12-block.webp)](/assets/rk3572-hardware-20261119/rk730-v12-block.webp)

* Conception de codec audio RK730 : microphones, horloges I2S et sorties différentielles*

## Établir d'abord la relation codec-board {#establish-the-codec-to-board-relationship-first}

RK730 intègre deux canaux ADC, deux canaux DAC, l'amplification du microphone et des pilotes casque. C'est une option de référence pour les conceptions audio de la famille RK3506, mais cet article n'établit pas que chaque révision CM1 ou Forge1 contient RK730. Identifier le codec, l'interface SAI/I2S exposée, le bus de commande, la tension et le pilote BSP avant de planifier une extension.



[![Schéma de bloc RK730 et application de sortie normale](/assets/rk3572-hardware-20261119/rk730-v12-differential.webp)](/assets/rk3572-hardware-20261119/rk730-v12-differential.webp)


## Lire les spécifications comme une chaîne de signal {#read-the-specifications-as-a-signal-chain}

| Bloc | Paramètre source V1.0 | Interprétation technique |
| --- | --- | --- |
| ADC | 24 bits; 8–192kHz; SNR 100dB; THD+N typique −95dB | Microphone, fournitures et mise en page affectent le bruit du système |
| Gain de microphone | Jusqu'à +54dB; entrée différentielle/pseudo-différenciationnelle | Correspond à l'amplitude d'entrée avant d'attribuer le gain analogique et numérique |
| DAC | 24 bits; 8–192kHz; SNR 98dB; THD+N −85dB | Ce ne sont pas des spécifications pour un amplificateur externe et un système de haut-parleur |
| Sortie casque | 50mW dans 32; 100mW dans 16. | Maintenir l'état de charge avec la figure de puissance |
| Sortie différentielle | Jusqu'à 4.8Vpp avec une alimentation 3.3V | La charge différentielle n'est pas une connexion au sol à un seul extrémité |
| Contrôle / données | I2C jusqu'à 400kHz; audio I2S/PCM | La communication de contrôle ne prouve pas la justesse des horloges ou des données audio |

La liste des fonctionnalités à la p. 8 donne la plage dynamique ADC comme 100dB, tandis que la table analogique sur p. 14 donne 101dB avec des détails différents. Ce guide suit la liste des caractéristiques sans les fusionner en un résultat mesuré. Les chiffres de présentation RK3506 antérieurs ne remplacent pas non plus cette fiche technique ultérieure.

## Fournitures extérieures et broches NC en V1.2 {#external-supplies-and-nc-pins-in-v12}

En V1.2, `PVDD` fournit des E/S numériques et génère l'approvisionnement de base numérique en interne. `HPVDD` alimente la sortie casque et génère l'alimentation de base analogique. La DDPV recommandée est de 1,62–3.6 V, généralement 1,8/3.3 V; la DDPH est de 3,0–3.6 V, généralement 3.3 V. **Les Pins 2 et 17 sont maintenant NC et doivent flotter, comme le doit la broche 9.** Ne pas conserver le câblage V1.0 DVDD/AVDD. Découpler VREF, VMID et ADCVREF comme indiqué dans le circuit de référence; ce ne sont pas des sorties d'alimentation à usage général.

## Mise à jour de la sélection des LPL et ambiguïté restante {#updated-pll-selection-and-remaining-ambiguity}

V1.2 Le tableau 4-2 attribue explicitement les entrées 24 MHz pour `1001–1011` à **MCLK**; cette page a été corrigée en conséquence. `0110/0111/1000` utiliser BCLK à 3,072/2.822/2.048 MHz. Les descriptions de 0x6–0x8 dans `CODEC_SYSPLL_3[7:4]` ont également changé. Le nouveau document imprime toujours 2.822 MHz pour `0111`; conservez cette valeur et vérifiez le pilote et les horloges plutôt que de supposer 2.8224 MHz. `1111` n'a pas de sélection valide. Les 48 kHz listes familiales 12/24/48/96/192 kHz; les 44,1 kHz listes familiales 11.025/22.05/441/88.2/176,4 kHz; les 32 kHz listes familiales 8/16/32/64/128 kHz.

## Après que I2C devienne accessible {#after-i2c-becomes-reachable}

La source sélectionne `0x16`/`0x17` en branchant CE bas/haut. Vérifiez la convention d'adresse du pilote; ne pas déplacer ou réécrire la valeur par hypothèse. Ensuite, vérifiez la puissance et les horloges, les routes ADC/DAC, l'état muet, le gain d'entrée et le mode de sortie. Aucun script de écriture-registre de niveau de tableau non vérifié n'est fourni ici.

La réplication mono ADC et le mélange latéral sont disponibles. Pour une interphone, identifiez explicitement les chemins de surveillance, de référence d'écho et de loopback. Une fonction de mélangeur n'est pas un algorithme d'écho-annulation acoustique complète.



[![Circuit de référence de sortie différentielle RK730](/assets/rk3572-hardware-20261119/rk730-v12-differential.webp)](/assets/rk3572-hardware-20261119/rk730-v12-differential.webp)


## Contrôles du circuit de référence et des révisions {#reference-circuit-and-revision-checks}

Cette mise à jour utilise RK730 Fiche technique V1.2 (2025-08-08, 47 pages). Plusieurs valeurs de circuit de référence ont changé : les sorties de 10 k- γ à 2,2 k- , les condensateurs de découplage de 10 μF sélectionnés à 4,7 μF, le couplage de sortie de 220 μF à 47 μF et les condensateurs de référence de 2,2 μF sélectionnés à 4,7 μF. Appliquer le nouveau nœud de dessin par noeud, pas un remplacement de couverture sur d'autres cartes. L'ancien paragraphe différentiel-sortie avec un nom ROUT2 répété est absent de la nouvelle révision. Pin 28 SCL a toujours la direction O dans la nouvelle table et doit vérifier par rapport à l'interface de contrôle réelle.

## Validation pour les projets CM1 et Forge1 {#validation-for-cm1-and-forge1-projects}

Commencez par déterminer si le matériel utilise réellement RK730 et obtenir des pilotes audio et une configuration de périphérique-tree correspondant. Tester la lecture, la capture, le duplex complet, les changements de taux d'échantillonnage et suspendre/reprendre en séquence. Sous la mise en réseau simultanée, la charge d'affichage et de stockage, enregistrer le bruit, la distorsion, pops et les échantillons déposés. Les liens de produit aident à sélectionner la plateforme hôte; ils n'établissent pas la compatibilité codec.


## Produits et ressources de développement {#products-and-development-resources}

- **CM1** — [Produit](https://www.armsom.org/cm1) · [Documentation](https://docs.armsom.org/armsom-cm1)
- **Forge1** — [Produit](https://www.armsom.org/armsom-forge1) · [Documentation](https://docs.armsom.org/armsom-forge1)

<!-- datasheet-series-20261110 -->

## Articles connexes RK730 {#related-rk730-articles}

- [RK730 aperçu](/fr/articles/rk730-audio-codec-design/)
- [Paquet, pinout et fournitures RK730: un codec audio QFN28](/fr/articles/rk730-package-power-pinout/)
- [RK730 horloges et pistes audio: PLL, I2S, sidetone et I2C](/fr/articles/rk730-clocks-audio-i2c/)
- [RK730 référence de registre: 65 adresses, réinitialises et groupes de contrôle](/fr/articles/rk730-register-map-reference/)
- [Démarrage et arrêt RK730 : puissance, enregistrement ADC et lecture DAC](/fr/articles/rk730-power-adc-dac-sequences/)

<!-- datasheet-related-20261110 -->
## Autres fiches techniques de puces {#other-chip-datasheets}

Ces liens supportent la lecture de la plate-forme croisée; les conditions électriques et les broches ne sont pas interchangeables.

- [RK3506B](/fr/articles/rk3506b-datasheet-v10/)
- [RK3576](/fr/articles/rk3576-datasheet-v10/)
- [RK3588](/fr/articles/rk3588-datasheet-v14/)
- [RK3528](/fr/articles/rk3528-datasheet-v10/)
- [RK3568](/fr/articles/rk3568-datasheet-v12/)
