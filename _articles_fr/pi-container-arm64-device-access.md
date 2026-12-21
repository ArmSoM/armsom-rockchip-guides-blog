---
title: 'Porter une image Docker du Raspberry Pi sur Sige7 : trois vérifications'
description: Un service Web peut être démarré sur deux cartes ARM64, mais cela ne signifie pas que l'acquisition par caméra dans la même image peut également fonctionner.
excerpt: Un service Web peut être démarré sur deux cartes ARM64, mais cela ne signifie pas que l'acquisition par caméra dans la même image peut également fonctionner. Lors de la vérification de la migration du conteneur Raspberry Pi, vérifiez séparément l'architecture de l'image, le périphérique hôte et le volume des données d'entreprise pour localiser le problème sur une limite claire.
translation_key: pi-container-arm64-device-access
slug: pi-container-arm64-device-access
lang: fr
date: '2026-12-03'
author: ArmSoM
category: development
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Lors de la vérification de la migration du conteneur Raspberry Pi, vérifiez séparément l'architecture de l'image, le périphérique hôte et le volume des données d'entreprise pour localiser le problème sur une limite claire.

## Déterminer quelle image est extraite

Utilisez docker buildx imagetools inspect pour afficher la plate-forme incluse dans la balise d'image, puis vérifiez l'architecture d'image réellement exécutée sur la carte. Les balises peuvent pointer vers plusieurs annonces et peuvent être mises à jour à des moments différents. Les enregistrements de déploiement doivent conserver un résumé des détails ainsi que la version du système hôte.

## Cartographier uniquement les appareils dont l'application a réellement besoin

Vérifiez d'abord la caméra ou l'accélérateur avec un exemple minimal sur l'hôte, puis vérifiez les nœuds de périphérique, les bibliothèques partagées et les groupes d'utilisateurs requis par le conteneur. Commencez par celui-ci lorsque votre application n’a besoin que d’un seul nœud vidéo. Après avoir ajouté les autorisations une par une, vous pouvez faire la distinction entre l'équipement manquant, les interfaces de pilote manquantes et les bibliothèques d'espace utilisateur manquantes.

## Utiliser les résultats commerciaux pour l'acceptation

Laissez le service traiter une entrée fixe, comparez la sortie à l'ancien déploiement et vérifiez que les données persistantes sont toujours là après la reconstruction du conteneur. Être capable de renvoyer HTTP 200 indique uniquement que le processus est à l'écoute et ne peut pas remplacer la vérification des chemins matériels et du stockage des données.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Description d'image multiplateforme Docker](https://docs.docker.com/build/building/multi-platform/)
- [Documentation du logiciel du système d'exploitation Raspberry Pi](https://www.raspberrypi.com/documentation/computers/os.html)

## Questions connexes

- [Quelles dépendances Python réinstaller en passant du Raspberry Pi à ArmSoM ?](/fr/articles/pi-python-venv-native-extensions/)
- [Porter une image orangepi-build personnalisée : distinguer application et prise en charge matérielle](/fr/articles/orange-pi-build-board-file-diff/)
