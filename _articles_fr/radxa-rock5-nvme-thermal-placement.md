---
title: 'Base de données lente sur Radxa ROCK 5 : distinguer le ralentissement du SSD de celui du SoC'
description: La réponse de la base de données ralentit après le réchauffement du châssis.
excerpt: La réponse de la base de données ralentit après le réchauffement du châssis. La source de chaleur peut être le SoC ou le SSD NVMe proche du PCB. Les tests de stockage de ROCK 5 ou Sige7 doivent observer les changements de température et de débit du contrôleur de disque et du SoC respectivement. Le simple remplacement du refroidisseur de processeur ne résoudra pas nécessairement le problème d'écriture persistant.
translation_key: radxa-rock5-nvme-thermal-placement
slug: radxa-rock5-nvme-thermal-placement
lang: fr
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

La source de chaleur peut être le SoC ou le SSD NVMe proche du PCB. Les tests de stockage de ROCK 5 ou Sige7 doivent observer les changements de température et de débit du contrôleur de disque et du SoC respectivement. Le simple remplacement du refroidisseur de processeur ne résoudra pas nécessairement le problème d'écriture persistant.

## Compter sur la même chronologie

Si le SSD et le pilote le prennent en charge, utilisez nvme smart-log pour lire la température et les informations de santé associées, et enregistrer la température du SoC, la fréquence du processeur, l'attente de stockage et le temps de soumission de la base de données. Les types de capteurs et les seuils varient selon les appareils, et il n'est pas approprié d'utiliser directement les valeurs de température de différents appareils pour effectuer un classement.

## Séparation de l'épuisement du cache et des effets thermiques

Comparez l'écriture courte, l'écriture continue et le nouveau test après refroidissement sur des données de test propres. L'épuisement du cache rapide interne du disque peut également entraîner une baisse progressive de la vitesse. Conservez le même volume d'écriture et le même espace disque restant, et comparez après avoir remplacé le conduit d'air. La preuve sera plus claire que la première copie.

## Enregistrez le montant que l'utilisateur a réellement attendu

En prenant comme indicateurs la consommation de temps quantile élevée de la soumission des transactions et la réponse lors du nettoyage en arrière-plan, le modèle de disque, le micrologiciel et l'emplacement d'installation sont également enregistrés. Avec les deux températures indiquées dans le rapport, l'équipe de maintenance sait s'il faut remplacer les conduits d'air ou resélectionner la configuration de stockage.

## Utiliser deux ensembles de séries chronologiques pour diviser les goulots d'étranglement

| Combinaison d'observations | Contrôle prioritaire de suivi |
| --- | --- |
| Fréquence du SoC limitée et température du disque stable | Charge latérale du processeur et dissipation thermique globale de la machine |
| L'écriture sur disque continue de ralentir et la température du disque augmente | Dissipation thermique du disque et contrôle de la température |
| La température du disque est stable mais la vitesse d'écriture ralentit après avoir atteint un certain seuil. | Espace restant sur le cache et le disque |

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [FAQ officielle du Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/faq)
- [Outils et documentation de ligne de commande Linux NVMe](https://github.com/linux-nvme/nvme-cli)

## Questions connexes

- [Compilations de plus en plus lentes sur Rockchip : température, mémoire ou stockage ?](/fr/articles/rockchip-build-slowdown-thermal-io/)
- [NAS Orange Pi lent dans les albums photo : que mesurer avant de passer au Sige7 ?](/fr/articles/orange-pi-smb-fast-big-slow-small/)
