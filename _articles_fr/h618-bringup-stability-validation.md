---
title: 'H618 apporte et stabilité: programmation, DDR et isolement des défauts'
description: 'H618 apporte et stabilité: programmation, DDR et isolation des défauts — contraintes, paramètres et validations de circuits basés sur la source.'
excerpt: 'H618 apporte et stabilité: programmation, DDR et isolement des défauts'
translation_key: h618-bringup-stability-validation
slug: h618-bringup-stability-validation
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products: []
tags:
- H618
- conception matérielle
- Allwinner
image: /assets/localized/figures/en/61f64d99e36d50511c40.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# H618 apporte et stabilité: programmation, DDR et isolement des défauts

Il s'agit d'un sujet de conception matérielle basé sur la source pour la référence de la plate-forme; aucun ArmSoM correspondant n'est confirmé. Les paramètres sont des références sources, pas des mesures ArmSoM. Vérifier la révision du silicium, PCB, SDK/BSP, noyau, firmware et spécifications périphériques avant la mise en œuvre.

**Débogue V1.1 PDF 4–17; liste de contrôle de stabilité F01 PDF 5–12**

## Localiser l'étape en panne {#locate-the-failing-stage}

Avec la puissance enlevée, vérifiez DCIN, CPU, GPU, SYS, DRAM et PLL pour les shorts et inspectez les joints de soudure. La source utilise 5V avec une limite 500mA pour l'inspection initiale, et non comme une puissance nominale à pleine charge. Si un rail est absent, isoler les défauts de détendeur par rapport à la charge avec la puissance enlevée et les mesures des deux côtés de l'inducteur. Ensuite, vérifiez la réinitialisation, l'oscillation 24MHz et le dénombrement USB0. Les tensions correctes passent à un point de contrôle; elles ne prouvent pas que l'ensemble du système fonctionne.

## Flashing et diagnostics en série {#flashing-and-serial-diagnostics}

La source utilise PhoenixSuit, jamais en même temps que PhoenixUSB Pro. Utilisez USB0 sans micrologiciel; avec micrologiciel, éteindre et maintenir UBOOT tout en connectant USB. Il décrit également une procédure de service qui tire Flash CLK au sol pour la FEL; identifie le bon point d'essai et l'état de puissance avant toute opération de ce type. Appels de clignotants automatiques répétés pour vérifier BOOT_Select et `need secure img` dans le journal. Avec le muxing série SDCARD0, D3 est la carte TX et CLK RX. Correspondance réelle des niveaux d'IO; l'adaptateur VCC n'est pas une source d'alimentation universelle.

## DDR et charge dynamique {#ddr-and-dynamic-load}

Les exemples DDRTest1_2.apk sélectionnent 256 pour la RAM 512M et 512 pour la RAM 1G. Écran avec de petites allocations, puis effectuer 20 à 30 cycles détaillés à 256/512. Préservez le chemin source `/MNT/SDCARD/MEMTESTER.LOG.TXT` et recherchez `FAILURE`; vérifiez la sensibilité des cas sur la cible. La source demande trois panneaux pour 12h à température ambiante pendant la conception et au moins dix panneaux de production pour l'évaluation de la fréquence. Ce sont des exigences, pas des résultats ArmSoM. Ajouter CRC pour les défauts de reprise; la récupération à basse fréquence suggère un problème de marge, et non la qualification de l'appareil.

## Mesures et problèmes de sources non résolus {#measurements-and-unresolved-source-issues}

Mesurer aux condensateurs près des goupilles de charge, avec une courte boucle au sol de la sonde; utiliser un couplage CA pour les déclencheurs à ondulation et à inclinaison pour les trémies. La liste de contrôle imprime `1.05/1.1` pour 1200000/1320000 sous un titre mV; la page suivante indique explicitement 1.05V/1.1V. N'utilisez pas la table mal formée comme valeurs de programmation. Son instruction Wi-Fi --réflexion supérieure à -20dB/-10dB--a-t-il besoin également de confirmation. Pour HDMI, USB, audio, SD et Ethernet, inspecter l'approvisionnement, activer, continuité, forme d'onde et soudure, puis enregistrer le nombre d'échantillons et la durée pour le redémarrage, le reprise et les tests de température.


## Exemple de commande source {#source-command-example}

Seulement pour le SDK source avec les nœuds cpufreq/debugfs correspondants. Consigner le gouverneur et la fréquence avant de les tester et les restaurer après. Ces commandes n'ont pas été exécutées pour cet article.

```sh
echo userspace > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
echo 1008000> /sys/devices/system/cpu/cpu0/cpufreq/scaling_setspeed
cat /sys/devices/system/cpu/cpu0/cpufreq/cpuinfo_cur_freq
cat /sys/kernel/debug/cpufreq_table
```

## Chiffres de référence {#reference-figures}

Ces captures de pages de référence conservent les étiquettes de figures chinoises originales. Aucune édition correspondante en anglais n'a été trouvée; les quatre langues utilisent les originaux chinois. Les paramètres et les étapes du texte restent copiables; capture la vérification de support. Les numéros de page sont des pages PDF physiques.

[![H618 apporte et stabilité: programmation, DDR et isolement des défauts · H618-18 · PDF 8](/assets/localized/figures/en/61f64d99e36d50511c40.webp)](/assets/localized/figures/en/61f64d99e36d50511c40.webp)

[![H618 apporte et stabilité : programmation, DDR et isolement des défauts · H618-12 · PDF 10](/assets/localized/figures/en/7c47a206885029fb7a4d.webp)](/assets/localized/figures/en/7c47a206885029fb7a4d.webp)

## Choisir une plateforme ArmSoM {#choosing-an-armsom-platform}

Pour un projet ArmSoM, sélectionnez une plateforme à travers des produits et de la documentation officiels, puis vérifiez le processeur, les interfaces et le support logiciel à nouveau. Les circuits A733/H618 ne sont pas transférés à un autre SoC par hypothèse.

- [ArmSoM](https://www.armsom.org/)
- [ArmSoM Docs](https://docs.armsom.org/)

## Lecture de séries {#series-reading}

- [Système minimum H618: AXP313A, 24MHz sélection d'horloge et de démarrage](/fr/articles/h618-power-clock-boot-design/)
- [H618 DDR et eMMC : modèles, impédance et examen des PCB](/fr/articles/h618-dram-emmc-pcb-design/)
- [Interfaces H618: mise en page USB, HDMI, Ethernet et ESD](/fr/articles/h618-interfaces-esd-layout/)
- [H618 · Indice de série](/fr/articles/h618-hardware-design-series/)

<!-- editable-source-tables -->

## Appendice: Tableau de fréquence/tension dynamique de l ' essai de la source {#appendix-source-dynamic-test-frequencyvoltage-table}

Liste de contrôle sur la stabilité F01 · PDF 9

Valeurs attendues du firmware d'essai source seulement, pas universelle H618 OPP. Comparez votre table de micrologiciel; ne pas copier les tensions manuellement. Le conflit de l'unité de la page précédente est enregistré ci-dessus.

| Fréquence kHz | Exemple de tension V |
| --- | --- |
| 480000 | 0.9 |
| 720000 | 0.9 |
| 936000 | 0.9 |
| 1008000 | 0.95 |
| 1104000 | 1.0 |
| 1200000 | 1.05 |
| 1320000 | 1.1 |
| 1416000 | 1.15 |
