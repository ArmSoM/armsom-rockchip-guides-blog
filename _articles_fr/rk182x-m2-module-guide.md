---
title: 'Module RK182X M.2: modèles 20 TOPS, 3B/7B et entrées de double puissance'
description: 'Module RK182X M.2: modèles 20 TOPS, 3B/7B et entrées de double puissance'
excerpt: 'Module RK182X M.2: modèles 20 TOPS, 3B/7B et entrées de double puissance'
translation_key: rk182x-m2-module-guide
slug: rk182x-m2-module-guide
lang: fr
date: '2026-11-02'
author: ArmSoM
category: ai
tags:
- RK182X
- RK1820
- RK1828
- RKNN3
- AI
image: /assets/rk182x/m2-dimensions.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RM182XMC0 est la famille de coprocesseurs RK182X M.2 Key M AI: RM1820MC0 et RM1828MC0. Cet article organise les spécifications du dossier Rev1.0, tableau de performances, puissance, chiffres et données de commande fournies pour l'évaluation de la plateforme ArmSoM. Les mesures de la source ne sont pas des tests ArmSoM.

[Télécharger le mémoire original de deux pages M.2](/assets/rk182x/RK182X-M2-Brief-V1.0.pdf)

## 1. Modèles et calcul {#1-models-and-compute}

| Modèle de commande | Puce | DRAM intégré | Positionnement de la source | Interface |
|---|---|---|---|---|
| RM1820MC0 | RK1820 | 2.5GB | 3B | M.2 Clé M, PCIe2.1 |
| RM1828MC0 | RK1828 | 5GB | 7B | M.2 Clé M, PCIe2.1 |

La cote est20TOPS@INT8 avec INT4/INT8/INT16/FP8/FP16/BF16. Le mémoire chinois décrit DRAM intégré comme ayant des centaines de GB , une bande passante élevée sans une unité explicite par seconde, un nombre exact ou des conditions d'essai. Aucun chiffre GB/s n'est inventé ici. La taille du modèle ne permet pas à elle seule d'établir la quantification, la longueur du contexte ou l'adéquation de la mémoire d'exécution.

## 2. Modèles et logiciels classés {#2-listed-models-and-software}

Les noms de la liste sont Qwen2,5 0,5B/1.5B/3B, Qwen3 0,6B/1.7B, FastVLM, MobilnetV1, MobilnetV2, Resnet50V2, yolov5s, yolov6s, yolov8. `Mobilnet` conserve l'orthographe de la source. Qwen2.5 7B apparaît séparément dans le tableau de performance, bien qu'il n'y ait pas de liste; les deux sont conservés.

Le logiciel comprend l'hôte de développement RKNN3 Toolkit, les exemples de conversion/déploiement RKNN3 côté carte et RKNN3 Model Zoo. Le brief ne donne pas de versions exactes, de commandes d'installation, de matrice d'exploitation hôte ou de configuration de quantification. Obtenir des paquets et des documents correspondants pour le déploiement.

## 3. Performance et puissance de la source {#3-source-performance-and-power}

Les deux modes spécifient **Jetons d'entrée : 128**. TTFT est le moment de commencer à jeton; TPS est le taux de production. Les valeurs ci-dessous reproduisent la source.

| Modèle | Mode | TTFT (ms) | TPS (jetons/s) | Puissance moyenne (W) | Puissance maximale (W) |
|---|---|---|---|---|---|
| Qwen2,5 3B | Économie d'énergie | 144.455 | 54.537 | 5.35 | 15.14 |
| Qwen2,5 3B | Norme | 96.05 | 77.945 | 7.2 | 24.86 |
| Qwen2,5 7B | Économie d'énergie | 288.255 | 35.044 | 7.02 | 16.11 |
| Qwen2,5 7B | Norme | 186.435 | 51.476 | 10.4 | 27.28 |

Les limites de l'hôte, du firmware, de la quantification, de la longueur de sortie, de l'échantillonnage, du refroidissement et de la mesure de la puissance ne sont pas entièrement divulguées. Ces chiffres ne promettent pas de vitesse pour les modèles arbitraires3B/7B; la puissance moyenne n'est pas la demande d'offre maximale.

## 4. Câblage de puissance et d'hôte {#4-power-and-host-wiring}

![Connexion module et hôte, brève page2](/assets/rk182x/m2-host.webp)

**Une entrée supplémentaire de 12V est requise aux côtés du lot M.23.3V.** Le diagramme relie PCIe0 EP à RC pour héberger par PCIe2.1 x1, avec CLKREQ, WAKE optionnel, RESETN_IN/0-, SMBus/I2C optionnel, et ventilateur PWM/tachymètre. La clé M ne fait pas de cela un SSD NVMe ou de garantir la compatibilité de puissance/logiciel à transfert arbitraire.

## 5. Déplacement mécanique {#5-mechanical-clearance}

![Dimensions du module à barres et de l'assemblage de refroidissement](/assets/rk182x/m2-dimensions.webp)

Le module nu est22×80mm avec 6mm marqué en vue latérale. L'ensemble refroidi est marqué 81mm de long, 25mm large et 21.75mm haute. Permet de câblage, montage et débit d'air au-delà du contour du panneau2280. Cette illustration n'est pas un dessin complet de tolérance à la fabrication.

## 6. Différence par rapport au SO-DIMM {#6-difference-from-so-dimm}

Les codes de commande M.2 sont RM1820MC0/RM1828MC0; les codes SO-DIMM sont RM1820SA0/RM1828SA0. Une famille de puces partagées n'implique pas de correspondances, de puissance, de mécanique ou de micrologiciel. Ne pas transférer la gamme SO-DIMM8–14.4V, les définitions de 260 broches ou les limites thermiques à M.2 sans confirmation.

## 7. Séquence d'évaluation ArmSoM {#7-armsom-evaluation-sequence}

Confirmer le câblage RC et fente de l'hôte → vérifier3.3V, marge additionnelle12V et pic → vérifier la compensation de refroidissement → match pilote, firmware et RKNN3 → valider la précision, TTFT/TPS et la stabilité. Ces PDF ne permettent pas à eux seuls d'établir un support direct sur une carte ArmSoM particulière ; validez la révision matérielle réelle.


## Documentation connexe {#related-documentation}

- [Module RK182X SO-DIMM: architecture, sortie de 260 broches, puissance et intégration](/fr/articles/rk182x-sodimm-module-datasheet/)
- [ArmSoM Docs](https://docs.armsom.org/)
