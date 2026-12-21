---
title: 'Date erronée au démarrage hors ligne d’une Radxa : distinguer RTC et NTP'
description: L'heure est correcte quelques secondes après la connexion de l'appareil à Internet, mais elle revient à l'ancienne date après un démarrage à froid sans réseau.
excerpt: L'heure est correcte quelques secondes après la connexion de l'appareil à Internet, mais elle revient à l'ancienne date après un démarrage à froid sans réseau. Le problème peut provenir du timing de mise hors tension ou de l’heure de lecture au démarrage. Lorsque vous examinez les cibles industrielles de la série ROCK ou ArmSoM, la synchronisation matérielle, la synchronisation système et la synchronisation réseau doivent être évaluées séparément.
translation_key: radxa-rtc-offline-cold-start
slug: radxa-rtc-offline-cold-start
lang: fr
date: '2026-12-03'
author: ArmSoM
category: system
products:
- Forge1
tags:
- Radxa
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

Le problème peut provenir du timing de mise hors tension ou de l’heure de lecture au démarrage. Lorsque vous examinez les cibles industrielles de la série ROCK ou ArmSoM, la synchronisation matérielle, la synchronisation système et la synchronisation réseau doivent être évaluées séparément.

## Faites quatre observations

Enregistrez l'heure du système et le RTC disponible lors de la connexion à Internet. Effectuez un arrêt progressif et débranchez l’alimentation externe. Tenir pendant une période de temps connue. Éteignez Internet, rallumez-le et lisez l'heure avant de vous connecter à Internet. Si l'horloge matérielle fonctionne mais que l'heure système est erronée, la clé est de la synchroniser au démarrage. L'horloge matérielle s'est également arrêtée. Vérifiez à nouveau la conception de l'alimentation.

## Vérifier le fuseau horaire et la conception de la batterie

Un décalage fixe de huit heures et un retour en arrière complet sont deux phénomènes. Vérifiez le fuseau horaire du système, si le RTC utilise l'heure UTC ou l'heure locale, ainsi que le type de batterie, la tension et la polarité autorisées par l'interface de batterie intégrée. Pour les interfaces pouvant disposer de circuits de charge, les accessoires spécifiés par le fabricant doivent être utilisés.

## Définir des indicateurs avec des conséquences business

L'enregistreur de température se soucie du tri des données après déconnexion, et le client TLS se soucie également de l'horloge de vérification du certificat. La condition d'acceptation peut s'écrire « Après une coupure de courant de plusieurs heures, l'erreur du premier enregistrement avant mise en réseau est inférieure à la limite du projet », et indiquer la source de la limite.

## Lecture de l'état sur un appareil utilisant systemd et fournissant RTC

~~~sh
timedatectl status
ls /sys/class/rtc/
cat /sys/class/rtc/rtc0/name
~~~

## Documentation de la carte et références

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-forge1) · [Forge1 · Fiche produit](https://www.armsom.org/product-page/forge1)
- [Interface matérielle de la série Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [systemd Outil de réglage et de synchronisation de l'heure](https://www.freedesktop.org/software/systemd/man/latest/timedatectl.html)

## Questions connexes

- [Retrouver une carte ArmSoM sans écran après une migration depuis Raspberry Pi](/fr/articles/pi-headless-first-boot-address/)
- [Dimensionner l’autonomie d’un onduleur pour arrêter proprement un serveur NanoPi](/fr/articles/nanopi-ups-safe-shutdown-budget/)
