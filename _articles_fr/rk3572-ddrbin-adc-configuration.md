---
title: 'Configuration de RK3572 DDRBIN : modèles, sélection ADC et profils multiples'
description: Comprendre les indices RK3572 ADC Config et les flux de travail Linux, Windows et DDRBIN multiprofils.
excerpt: Comprendre les indices RK3572 ADC Config et les flux de travail Linux, Windows et DDRBIN multiprofils.
translation_key: rk3572-ddrbin-adc-configuration
slug: rk3572-ddrbin-adc-configuration
lang: fr
author: Rédaction ArmSoM
category: production
products: []
tags:
- RK3572
- conception matérielle
- ArmSoM
date: '2026-11-19'
last_modified_at: '2026-12-01'
image: /assets/rk3572-hardware-20261119/ddrbin-config-6.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## Applicabilité {#applicability}

Ce guide prend en charge la conception et l'évaluation de panneaux RK3572 pour le projet ArmSoM Zero5. Il utilise le guide de conception du matériel RK3572 V1.1 et le paquet matériel fourni. Les interfaces SoC ne sont pas nécessairement exposées sur une carte. Les configurations finales Zero5, les systèmes d'exploitation et les versions du noyau doivent être vérifiés en fonction de la documentation pour la révision matérielle spécifique. Aucune mesure matérielle ArmSoM n'a été effectuée pour cet article.

La configuration de DDRBIN n'est pas un paramètre unique pour toute la mémoire. Enregistrez le modèle DDR RK3572, la sélection ADC, le type DRAM et la version binaire ensemble. Cet article suit les instructions 2026-05-18 pour Linux et Windows et préserve la signification des paramètres de commande originaux.

## 1. Préparer trois entrées correspondantes {#1-prepare-three-matching-inputs}

Préparez le modèle de schéma de DDR/PCB, son `_ddrbin_tool_config.txt` et le `rk3572_ddr_*MHz_v*.*.bin` correspondant à votre SDK. Si le modèle n'a pas de fichier de configuration, suivez l'instruction d'utiliser la valeur par défaut de rkbin et enregistrez ce choix; ne inventez pas les paramètres à partir d'une capacité de mémoire similaire. Préserver le binaire original, la configuration, la version d'outil et le total de vérifications de sortie pour le retour et la reproductibilité.

## 2. ADC Config est un indice, et non la valeur échantillonnée {#2-adc-config-is-an-index-not-the-sampled-value}

| Config | Rup | Défaut | ADC | Sélection du modèle de DDR |
|---|---|---|---|---|
| 1 | NC | 10 kΩ | 0 | LPDDR4(X) 200-balle |
| 2 | 10 kΩ | 1.13 kΩ | 416 | Client réservé |
| 3 | 10 kΩ | 2.49 kΩ | 816 | LPDDR4(X) 376-ball |
| 4 | 10 kΩ | 4.3 kΩ | 1231 | LPDDR4(X) Balle 196 |
| 5 | 10 kΩ | 6.8 kΩ | 1658 | LPDDR4 342-ball |
| 6 | 10 kΩ | 10 kΩ | 2048 | LPDDR4(X) 556-balle (4 CS) |
| 7 | 10 kΩ | 14.7 kΩ | 2437 | LPDDR5(X) 496-ball (4 CS) / LPDDR4(X) 2 × 200-ball (4 CS) |
| 8 | 10 kΩ | 23.2 kΩ | 2862 | LPDDR5(X) 441-ball (4 CS) / LPDDR4(X) e/uMCP 254-ball |
| 9 | 10 kΩ | 40.2 kΩ | 3279 | LPDDR5(X) 245-balle / LPDDR4(X) 366-balle (15 × 15) |
| 10 | 10 kΩ | 88.7 kΩ | 3680 | RFU |
| 11 | 10 kΩ | NC | 4095 | LPDDR5(X) 315-ball |

Par exemple, ADC 416 correspond à Config 2, donc utilisez `adc_value_to_ddr_config=2`, pas `=416`. Config 2 est la fente client utilisée dans l'exemple source, pas un choix universel pour les cartes LPDDR4. La sélection de démarrage-médium utilise également une table de diviseur ADC, mais cette table décrit l'ordre de démarrage et ne peut pas remplacer la cartographie DDR ici.

## 3. flux de travail de configuration Linux {#3-linux-configuration-workflow}

Lisez d'abord `rkbin/tools/ddrbin_tool_user_guide.txt` depuis la version correspondante, puis lancez `ddrbin_tool.py` depuis son répertoire d'outils. La commande ci-dessous conserve le modèle source. Remplacer le nom du modèle et les joker de fréquence/version par des noms de fichiers exacts; ne pas permettre à une joker de sélectionner plusieurs binaires de DDR. Ceci modifie un fichier hôte, pas un flash de carte.

```text
./ddrbin_tool.py rk3572 模板名称_ddrbin_tool_config.txt rk3572_ddr_*MHz_v*.*.bin LPDDR4 adc_value_to_ddr_config=2
```

Vérifiez la plate-forme rk3572, la configuration réelle du modèle PCB, le type DRAM prévu et l'ADC Config sélectionné par les résistances matérielles. Emplacement de sortie et nom suivez les instructions d'outil installé. Inspectez son résultat et son fichier modifié avant d'utiliser le flux d'emballage SDK correspondant. La source dit d'omettre les arguments DRAM-type et ADC sur les plateformes sans table ADC ; n'appliquez pas cet exemple RK3572 à chaque plateforme.

[![Outil DDRBIN et champs de configuration](/assets/rk3572-hardware-20261119/ddrbin-config-5.webp)](/assets/rk3572-hardware-20261119/ddrbin-config-5.webp)

*Champs d'outil et de configuration de l'outil DDRBIN*

## 4. Workflow de configuration Windows {#4-windows-configuration-workflow}

La source utilise `rk_ddrBin_tool_windows`. Sélectionnez la plateforme, DramType (LPDDR4 dans l'exemple) et ADC Config (2 dans l'exemple), importez le DDRBIN cible, puis entrez le champ de paramètres de gabarit par champ. Ne pas déduire la cartographie de champ Linux-à-GUI uniquement à partir d'une capture d'écran; utiliser la documentation d'outil correspondant, le modèle et les vérifications de sortie. Les capacités et les timings de capture d'écran ne sont pas par défaut pour différentes parties DRAM.

[![Configuration des paramètres de DDR de Windows](/assets/rk3572-hardware-20261119/ddrbin-config-6.webp)](/assets/rk3572-hardware-20261119/ddrbin-config-6.webp)

* Configuration des paramètres de DDR Windows*

## 5. accumuler plusieurs profils dans un binaire résultant {#5-accumulate-multiple-profiles-in-one-resulting-binary}

Une opération ne change que le type DRAM et le profil ADC sélectionnés. Pour plusieurs profils, utilisez le premier binaire modifié comme deuxième entrée, puis continuez à partir de ce résultat. Réouvrir le binaire original à chaque fois n'accumule pas de changements antérieurs. Enregistrez l'entrée, la sortie, le type DRAM et l'index Config pour chaque étape, puis validez chaque sélection de matériel prévue.

## 6. Enregistrement d'acceptation avant la publication du firmware {#6-acceptance-record-before-firmware-release}

| Article | Besoins |
|---|---|
| Matériel | Révision des PCB, pièce DRAM complète, capacité, grades et résistances ADC ajustées |
| Fichiers | Modèle, configuration, version d'outil et nombres de vérifications binaires originaux/final |
| Validation | Registres de démarrage, capacité, stress mémoire et CV pour chaque profil |

Les outils de configuration n'ont pas été exécutés pour cet article, et les fichiers générés n'ont pas été testés sur Zero5. Avant la production, les propriétaires du matériel et du SDK doivent valider le binaire final. Un démarrage EVB de référence ne qualifie pas toutes les options de mémoire.

## Produits ArmSoM et prochaines étapes {#armsom-products-and-next-steps}

Pour un produit compact RK3572, commencez par le plan de facteur de forme zéro ArmSoM. Vous trouverez la liste des interfaces d'affichage, de stockage, de réseau et de puissance dont vous avez besoin. L'article de planification n'est pas une spécification de modèle publiée ou un schéma final. Utilisez le catalogue officiel des produits et Docs lors de la sélection d'une plateforme disponible et de la vérification de ses interfaces.

- [RK3572 / ArmSoM Zero product plan](/fr/articles/rockchip-rk3572-armsom-zero-preview/)
- [ArmSoM](https://www.armsom.org/category/all-products) · [ArmSoM Docs](https://docs.armsom.org/)

## Chemin de lecture dans cette série {#reading-path-through-this-series}

- [RK3572 fiche technique V1.1: spécifications, interfaces et modifications de révision](/fr/articles/rk3572-datasheet-v10/)
- [RK3572 conception matérielle: de la sélection de référence à la validation de premier plan](/fr/articles/rk3572-hardware-design-series/)
- [Système minimum RK3572 : horloge 24 MHz, réinitialisation, démarrage et up UART](/fr/articles/rk3572-minimum-system-bringup/)
- [RK3572 : domaines, options RK806-5 et double-PMIC](/fr/articles/rk3572-power-domains-pmic/)
- [Conception de la DDR RK3572: circuits LPDDR4X et LPDDR5 et contraintes en matière de PCB](/fr/articles/rk3572-ddr-circuit-pcb/)
- [Configuration DDRBIN RK3572 : modèles, sélection ADC et profils multiples](/fr/articles/rk3572-ddrbin-adc-configuration/)
- [RK3572 stockage et démarrage: câblage et alimentation eMMC, UFS et FSPI](/fr/articles/rk3572-storage-boot-design/)
- [RK3572 USB et Type-C: programmation, rôles et détection de puissance](/fr/articles/rk3572-usb-typec-power-design/)
- [RK3572 PCIe et SATA: multiplexage, horloges et routage Combo PHY](/fr/articles/rk3572-high-speed-interface-design/)
- [RK3572 affiche et caméras: HDMI, eDP, MIPI et correspondance de tension](/fr/articles/rk3572-display-camera-design/)
