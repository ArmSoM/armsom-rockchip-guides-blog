---
title: 'Stockage NVMe sur ArmSoM Sige5 et CM5 : un chemin de mise à niveau mesuré'
description: Comment le stockage RK3576 PCIe change le démarrage, les thermiques et la latence de l'application – et pourquoi ce n'est pas un remplacement garanti Raspberry Pi ou Jetson.
translation_key: 012-nvme-storage-on-sige5-cm5
slug: nvme-storage-on-sige5-cm5
date: 2026-10-14
author: Rédaction ArmSoM
category: storage
products:
- Sige5
- CM5
tags:
- RK3576
- NVMe
- Sige5
- CM5
- Alternative au Raspberry Pi
keywords: ArmSoM Sige5 NVMe, CM5 PCIe, RK3576 stockage
lang: fr
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Stockage NVMe sur ArmSoM Sige5 et CM5 : un chemin de mise à niveau mesuré

![Débit de décision de stockage NVMe pour Sige5 et CM5](/assets/012-nvme-storage.svg)

Une socket M.2 n'est utile que lorsque la charge de travail est liée au stockage. ArmSoM Sige5 documente une voie M-key PCIe 2.1, tandis que CM5 expose l'expansion PCIe à travers son support. C'est une proposition différente d'un écosystème accessoire Raspberry Pi et ne rend pas une application Jetson Nano compatible binaire.

## Quels changements dans une migration {#what-changes-in-a-migration}

Conserver eMMC ou microSD comme référence de récupération. Ajouter un appareil NVMe après les bottes de la carte de manière fiable, puis mesurer l'application I/O — pas seulement `fio`. Le processeur RK3576, le système de fichiers, l'enveloppe thermique et le contrôleur SSD influencent tous la latence. Un point de repère cool au ralenti peut cacher le grottling pendant les écrits soutenus.

```bash
lsblk -o NAME,MODEL,SIZE,TRAN,MOUNTPOINT
sudo fio --name=read4k --filename=/mnt/nvme/test.bin --size=512M \
  --rw=randread --bs=4k --iodepth=16 --direct=1 --runtime=30 --time_based
```

Enregistrez le noyau, le système de fichiers, le modèle SSD, la température ambiante et la source d'alimentation. Ne copiez pas une recette de stockage Raspberry Pi `config.txt`; vérifiez l'arborescence des périphériques RK3576 et l'ordre de démarrage dans le manuel de la carte.

## Décision de migration {#migration-decision}

Choisissez Sige5 si vous recherchez une carte complète avec deux ports Gigabit Ethernet et une entrée documentée de 5 à 23 V. Choisissez CM5 lorsque l’intérêt d’une carte porteuse personnalisée et d’une connectique adaptée au produit justifie son coût de validation. Aucune des deux solutions ne doit être présentée comme un remplacement direct du Jetson Nano : les logiciels CUDA/TensorRT doivent encore être portés vers l’environnement utilisateur Rockchip et, selon le cas, vers RKNN.

## Références {#references}

- [Documentation Sige5](https://docs.armsom.org/armsom-sige5)
- [Documentation CM5](https://docs.armsom.org/armsom-cm5)
- [Documentation pour développeurs ArmSoM](https://docs.armsom.org/)

## Vérifications avant publication {#pre-publication-check}

- [ ] Confirmez le câblage M.2 exact sur la carte ou la révision du support.
- [ ] Publiez des mesures soutenues et répétées avec une sortie fio brute.
- [ ] Indiquez que la compatibilité du stockage est spécifique à l’électricité/au logiciel et non universelle.
