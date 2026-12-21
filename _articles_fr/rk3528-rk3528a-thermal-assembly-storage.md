---
title: 'Conception et production thermique RK3528 / RK3528A : refroidissement, réécoulement et contrôle de l''humidité'
description: 'RK3528 / RK3528A conception et production thermique: refroidissement, réécoulement et contrôle de l''humidité. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
excerpt: 'RK3528 / RK3528A conception et production thermique: refroidissement, réécoulement et contrôle de l''humidité. Lisez les deux guides V1.0 par tâches techniques, de la botte, de l''alimentation et du DDR aux interfaces, PCB, conception thermique et production.'
translation_key: rk3528-rk3528a-thermal-assembly-storage
slug: rk3528-rk3528a-thermal-assembly-storage
lang: fr
date: '2026-11-10'
author: Rédaction ArmSoM
category: production
products:
- Sige1
tags:
- RK3528
- RK3528A
- conception matérielle
image: /assets/rk3528-hardware-series/rk3528-p161.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Conception et production thermique RK3528 / RK3528A : refroidissement, réécoulement et contrôle de l'humidité

Ce sujet d'ingénierie est basé sur les guides matériels chinois RK3528 V1.0 (2023-05-25) et RK3528A V1.0 (2023-07-12) ; il ne s'agit pas d'une traduction textuelle des deux PDF. Les chapitres examinés sont étroitement alignés, ce qui n'établit pas la compatibilité des puces d'entrée. Le [document officiel de la carte Sige1](https://docs.armsom.org/armsom-sige1) identifie RK3528 dans ArmSoM [Sige1](https://www.armsom.org/sige1), fournissant un produit pour évaluer les applications connexes. Ceci ne permet pas d'identifier Sige1 comme une carte RK3528A ou d'établir l'interchangeabilité des puces. Les circuits de référence SoC ne sont pas le schéma Sige1. Confirmer les pins, le paquet, BSP/SDK, le noyau et la révision de la carte pour le produit réel. Les valeurs sont des références sources, pas des mesures matérielles ArmSoM.

**§4, §6-7; PDF 152-164**

## La simulation thermique n'est pas une mesure ArmSoM {#thermal-simulation-is-not-an-armsom-measurement}

La source utilise FEM sur un PCB 140×180mm, 1.6mm, quatre couches JEDEC sans dissipateur thermique. Les boîtiers réels, la surface en cuivre, le débit d'air et la charge de travail diffèrent; la résistance à la simulation ne peut pas établir la température réelle de jonction ni une performance soutenue. La section Linux énumère Power allocator, Step swise, Fair share et Userspace, avec Power_allocator comme valeur par défaut. Vérifier les seuils, les étranglements et la récupération dans le BSP réel, et enregistrer la fréquence soutenue, la température ambiante et les points chauds plutôt qu'une capture d'écran de température.

## La mise en page et le montage affectent la fiabilité {#layout-and-assembly-both-affect-reliability}

Le guide suggère environ 20–50mm entre SoC et DC/DC pour éviter la chaleur concentrée. Taille de cuivre à courant élevé pour sa charge; de préférence donner à chaque boule de terre un via, avec une référence minimale de un via par 1,5 boules. Les profils de réécoulement sont des références de processus de fournisseur et doivent être ajustés pour la masse thermique réelle, le four et la pâte. La source spécifie le stockage de la pâte à 2–10°C, le réchauffement pour 3–4h, puis le mélange manuel pour 3–5min ou le mélange mécanique pour 3min. Il ne s'agit pas de critères de libération universels pour chaque marque de pâte; les registres de fabrication doivent identifier le matériau réel et le procédé qualifié.

## Gérer MSL3 avec un temps d'exposition cumulé {#manage-msl3-with-cumulative-exposure-time}

Les deux guides classent la puce comme MSL3. Le temps cumulé entre l'ouverture du sac et le réécoulement est de 168h à ≤30°C/60% HR; la source spécifie également un stockage sec inférieur à 10% HR. La référence de stockage sous vide est ≤40°C et <90%RH pendant 12 mois. Pour une exposition dépassée ou une carte d'humidité anormale, utilisez la table de ré-cuisson et l'étiquette de l'emballage. La ligne MSL1 contient l'anomalie --300°C; elle est conservée dans les notes de révision et n'est pas utilisée comme guide de stockage. Le tableau ci-dessous indique les temps minimums de cuisson pour l'épaisseur ≤1.4mm, MSL3, non les tableaux ou batteries assemblés arbitrairement.

## Paramètres de référence {#reference-parameters}

| Article | Valeur de la source |
| --- | --- |
| Cuisson 125°C +10/−0°C: dépassé >72h / ≤72h | 9h / 7h |
| Cuisson 90°C +8/−0°C: dépassé > 72h / ≤ 72h | 33h / 23h |
| Cuisson 40°C +5/−0°C: dépassé > 72h / ≤ 72h | 13 jours / 9 jours |


## Illustrations et lieux de provenance {#source-illustrations-and-locations}

Aucun original anglais correspondant n'a été fourni. Les quatre langues utilisent les chiffres PDF chinois ci-dessous, étiquetés séparément par puce et page physique; les images RK3528 ne sont pas présentées sous forme d'images RK3528A.

[![RK3528 · RK3528 / RK3528A conception et production thermiques : refroidissement, réécoulement et contrôle de l'humidité · PDF 161](/assets/rk3528-hardware-series/rk3528-p161.webp)](/assets/rk3528-hardware-series/rk3528-p161.webp)

RK3528 · CN · PDF 161

[![RK3528 · RK3528 / RK3528A conception et production thermiques : refroidissement, réécoulement et contrôle de l'humidité · PDF 163](/assets/rk3528-hardware-series/rk3528-p163.webp)](/assets/rk3528-hardware-series/rk3528-p163.webp)

RK3528 · CN · PDF 163

[![RK3528 · RK3528 / RK3528A conception et production thermiques : refroidissement, réécoulement et contrôle de l'humidité · PDF 160](/assets/localized/figures/en/8363324d425f4f899a21.webp)](/assets/localized/figures/en/8363324d425f4f899a21.webp)

RK3528 · CN · PDF 160

[![RK3528A · RK3528 / RK3528A conception et production thermiques : refroidissement, réécoulement et contrôle de l'humidité · PDF 161](/assets/rk3528-hardware-series/rk3528a-p161.webp)](/assets/rk3528-hardware-series/rk3528a-p161.webp)

RK3528A · CN · PDF 161

[![RK3528A · RK3528 / RK3528A conception et production thermiques : refroidissement, réécoulement et contrôle de l'humidité · PDF 163](/assets/rk3528-hardware-series/rk3528a-p163.webp)](/assets/rk3528-hardware-series/rk3528a-p163.webp)

RK3528A · CN · PDF 163

[![RK3528A · RK3528 / RK3528A conception et production thermiques : refroidissement, réécoulement et contrôle de l'humidité · PDF 160](/assets/localized/figures/en/9b5071209ce85dd1ebb6.webp)](/assets/localized/figures/en/9b5071209ce85dd1ebb6.webp)

RK3528A · CN · PDF 160

## Élaboration et documentation {#development-and-documentation}

Choisissez les produits ArmSoM dans leur propre documentation; cette série ne prétend pas qu'ArmSoM offre une carte RK3528/RK3528A. L'expérience d'interface et de logiciel des cartes ArmSoM existantes peut informer votre workflow, mais ne rend pas ces règles tension, pin ou PCB interchangeables.

- [ArmSoM](https://www.armsom.org/) · [ArmSoM Docs](https://docs.armsom.org/)
- [RK3528 / RK3528A conception matérielle: neuf sujets techniques](/fr/articles/rk3528-rk3528a-hardware-design-series/)
- [RK3528 / RK3528A Examen des PCB : empilement, fanout, chemins de retour et protection](/fr/articles/rk3528-rk3528a-pcb-stackup-signal-integrity/)
