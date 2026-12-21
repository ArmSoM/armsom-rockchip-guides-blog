---
title: 'Choisir un SSD M.2 pour le NanoPi R5S : protocole, longueur et espace disponible'
description: M.2 fait partie de la spécification du facteur de forme, et vous ne pouvez pas juger si un disque est utilisable sur la seule base de la photo de l'emplacement.
excerpt: M.2 fait partie de la spécification du facteur de forme, et vous ne pouvez pas juger si un disque est utilisable sur la seule base de la photo de l'emplacement. Lors de l'ajout de stockage à NanoPi R5S, vérifiez d'abord la version révisée correspondante de la carte du protocole de slot, la taille prise en charge et la position fixe, puis vérifiez les informations matérielles du disque. Le passage à ArmSoM nécessite également une révision.
translation_key: friendlyelec-r5s-nvme-length-bus
slug: friendlyelec-r5s-nvme-length-bus
lang: fr
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Lors de l'ajout de stockage à NanoPi R5S, vérifiez d'abord la version révisée correspondante de la carte du protocole de slot, la taille prise en charge et la position fixe, puis vérifiez les informations matérielles du disque. Le passage à ArmSoM nécessite également une révision.

## Remplissez M.2 et NVMe séparément

Le tableau de compatibilité écrit respectivement la position clé, le protocole de bus, la longueur du disque, le trou de vis, le simple côté ou le double côté et la marge de dissipation thermique. M.2 SATA et PCIe NVMe ont des contrôleurs différents même s'ils se ressemblent. La capacité PCIe côté carte limitera également les résultats des négociations, et la vitesse séquentielle indiquée sur l'emballage du disque ne peut être utilisée qu'à titre de référence.

## Vérifiez d'abord l'identification, puis installez Business

Démarrez à partir du système disponible existant, lisez la liste des périphériques PCIe et bloqués, et confirmez le modèle de disque et l'état de la liaison. Si le nouveau disque ne dispose pas de système de fichiers, il ne deviendra pas automatiquement un répertoire partagé. Confirmez d'abord l'identité du disque de test à utiliser et conservez une sauvegarde indépendante des données commerciales d'origine.

## Retester l'arrêt et la mise sous tension

Exécutez des charges de lecture et d'écriture typiques dans le châssis final et enregistrez les températures et les anomalies. Arrêtez et éteignez normalement, puis confirmez que le disque est reconnu de manière stable. Si le redémarrage à chaud est visible et le redémarrage à froid est parfois invisible, l'alimentation électrique et la synchronisation doivent être vérifiées davantage.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Manuel FriendlyELEC NanoPi R5S](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R5S)
- [Interface de périphérique PCI du noyau Linux](https://docs.kernel.org/PCI/sysfs-pci.html)

## Questions connexes

- [Peut-on utiliser NVMe et SATA simultanément sur une carte RK3588 ?](/fr/articles/rk3588-combo-phy-concurrency/)
- [Démarrer un Radxa ROCK 5B sur NVMe : le rôle du chargeur en mémoire SPI](/fr/articles/radxa-rock5b-spi-nvme-boot-chain/)
