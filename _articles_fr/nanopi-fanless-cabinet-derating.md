---
title: Tester la tenue thermique d’une passerelle FriendlyELEC sans ventilateur en armoire
description: Le fait que la coque métallique puisse dissiper la chaleur ne signifie pas qu'il existe encore suffisamment de différence de température pour évacuer la chaleur dans l'armoire électrique fermée.
excerpt: Le fait que la coque métallique puisse dissiper la chaleur ne signifie pas qu'il existe encore suffisamment de différence de température pour évacuer la chaleur dans l'armoire électrique fermée. Lorsque vous choisissez des terminaux industriels NanoPi ou ArmSoM, comprenez d'abord la température à l'intérieur de l'armoire, les sources de chaleur adjacentes, le sens d'installation et le temps de travail continu, puis configurez un test de charge à long terme.
translation_key: nanopi-fanless-cabinet-derating
slug: nanopi-fanless-cabinet-derating
lang: fr
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Forge1
tags:
- FriendlyELEC
- Forge1
- RK3506J
image: /assets/rk3506/forge1.webp
---

Lorsque vous choisissez des terminaux industriels NanoPi ou ArmSoM, comprenez d'abord la température à l'intérieur de l'armoire, les sources de chaleur adjacentes, le sens d'installation et le temps de travail continu, puis configurez un test de charge à long terme.

## Que le test soit proche de la source de chaleur réelle

Préservez les effets de la chaleur générée par les alimentations électriques et autres équipements à proximité avec les boîtiers finaux, les supports de montage et les câbles. Enregistrez séparément l’environnement de l’armoire, le SoC et la température de stockage nécessaire. La température de jonction des puces, la température de la surface du boîtier et la température ambiante nominale du produit sont des quantités différentes et ne peuvent pas être directement remplacées.

## Stabiliser la charge métier

Exécutez avec une combinaison d'applications réelles de transfert, de journalisation, de chiffrement ou natives et observez les changements de fréquence, de nombre d'erreurs et de réponse logicielle au fil du temps. Les scores élevés à court terme et la capacité de traitement stable à long terme doivent être enregistrés séparément. Si l'environnement continue à se réchauffer, le test doit être prolongé ou la dissipation thermique doit être réorganisée.

## Décider où changer en fonction de l'observation

Si la température globale dans l'armoire est trop élevée, la priorité doit être donnée à l'amélioration de la ventilation de l'armoire ou à l'emplacement de la source de chaleur. Si le boîtier est froid et le SoC chaud, vérifiez à nouveau les contacts thermiques. Lors de l'annonce des conditions d'acceptation, la configuration réelle mesurée et les conditions de travail sont répertoriées, et l'ensemble de la plage de température industrielle ne peut pas être promise sur la base d'un seul test.

## Documentation de la carte et références

![ArmSoM Forge1](/assets/rk3506/forge1.webp)

- [ArmSoM Forge1 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-forge1) · [Forge1 · Fiche produit](https://www.armsom.org/product-page/forge1)
- [Manuel FriendlyELEC NanoPi R6S](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R6S)
- [Interface de contrôle de température du noyau Linux](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## Questions connexes

- [Compilations de plus en plus lentes sur Rockchip : température, mémoire ou stockage ?](/fr/articles/rockchip-build-slowdown-thermal-io/)
- [Le ventilateur Radxa tourne mais la carte chauffe : vérifier la PWM et le retour de vitesse](/fr/articles/radxa-fan-pwm-tach-verification/)
