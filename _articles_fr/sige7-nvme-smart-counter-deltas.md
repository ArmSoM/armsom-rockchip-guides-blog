---
title: Le SSD du Sige7 a-t-il subi une coupure ? Comparer deux relevés SMART
description: Enquêter sur un arrêt du NAS avec le numéro de série et les compteurs NVMe.
excerpt: Enquêter sur un arrêt du NAS avec le numéro de série et les compteurs NVMe.
translation_key: sige7-nvme-smart-counter-deltas
slug: sige7-nvme-smart-counter-deltas
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products:
- Sige7
tags:
- Sige7
- NVMe
- SMART
image: /assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas.webp
social_image: /assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas-share.webp
social_image_alt: Exemple de variation entre deux relevés SMART du même contrôleur NVMe
---

Un compteur à 17 peut dater d’avant l’installation du SSD. Pour étudier une période précise, relever l’état du disque au début puis à la fin.

## Identifier deux fois le même contrôleur

Avec nvme list, noter modèle et numéro de série. Joindre au journal SMART la date, le micrologiciel et l’alimentation. Le nom du périphérique peut changer après redémarrage. Apparier les relevés par numéro de série et garder les données JSON avec leurs unités.

```bash
nvme list
date -Is
sudo nvme smart-log /dev/nvme0 -o json > smart-before.json
# t1
nvme list
date -Is
sudo nvme smart-log /dev/nvme0 -o json > smart-after.json
jq '{unsafe_shutdowns,media_errors,num_err_log_entries}' smart-{before,after}.json
```

![Exemple de variation entre deux relevés SMART du même contrôleur NVMe](/assets/engineering-notes-20261208/sige7-nvme-smart-counter-deltas.webp)

## Interpréter la différence

Si unsafe_shutdowns passe de 17 à 18 et que media_errors reste à zéro, le disque a enregistré un arrêt irrégulier de plus sans augmentation des erreurs de support. La cause électrique et l’intégrité du système de fichiers demandent d’autres vérifications.

Exécuter les deux relevés à des moments différents et vérifier le contrôleur à chaque fois. Un relevé du disque externe de test et un autre du SSD interne ne forment pas une paire valide, même si leurs champs JSON coïncident.

## Reconstituer la chronologie

Chercher redémarrages et délais NVMe dépassés dans les journaux du noyau. Certaines entrées du journal d’erreurs concernent les commandes. Pour les fichiers importants, comparer avec des sommes de contrôle connues. Garder un nouveau relevé après un arrêt normal.

![NAS portable sur Sige7 du projet ArmSoMNAS](/assets/armsomnas-case/compact-desktop.webp)

## Références techniques et lectures complémentaires

- [ArmSoM Docs · Sige7](https://docs.armsom.org/armsom-sige7)
- [nvme-cli · nvme-smart-log](https://github.com/linux-nvme/nvme-cli/blob/master/Documentation/nvme-smart-log.txt)
- [libnvme · SMART / Health Information](https://github.com/linux-nvme/libnvme/blob/master/doc/rst/types.rst)
- [ArmSoM Sige7 : tests communautaires et projets pratiques RK3588](/fr/articles/armsom-sige7-community-linux-projects/)
