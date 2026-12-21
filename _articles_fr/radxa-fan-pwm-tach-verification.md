---
title: 'Le ventilateur Radxa tourne mais la carte chauffe : vérifier la PWM et le retour de vitesse'
description: Lorsque le ventilateur est alimenté et tourne, cela signifie uniquement que le moteur reçoit de l'énergie.
excerpt: Lorsque le ventilateur est alimenté et tourne, cela signifie uniquement que le moteur reçoit de l'énergie. Le contrôle de la vitesse dépend également du type de ventilateur, de la définition de l'interface, de la stratégie d'entraînement et de la direction du flux d'air. Lors de l'achat d'un ventilateur ROCK 5B ou Sige7, vous devez vérifier la tension, la séquence des broches de la prise et si le ventilateur prend en charge la mesure de la vitesse ou le réglage de la vitesse en fonction du type exact de carte.
translation_key: radxa-fan-pwm-tach-verification
slug: radxa-fan-pwm-tach-verification
lang: fr
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Le contrôle de la vitesse dépend également du type de ventilateur, de la définition de l'interface, de la stratégie d'entraînement et de la direction du flux d'air. Lors de l'achat d'un ventilateur ROCK 5B ou Sige7, vous devez vérifier la tension, la séquence des broches de la prise et si le ventilateur prend en charge la mesure de la vitesse ou le réglage de la vitesse en fonction du type exact de carte.

## Divisez le contrôle et le feedback en deux colonnes

Confirmez quels signaux de commande la carte peut émettre, quelles entrées le ventilateur peut accepter et s'il existe un retour de vitesse. Les ventilateurs à deux, trois et quatre fils ont différentes fonctions possibles et ne peuvent pas être jugés uniquement par la couleur des fils. Lorsqu'il n'y a pas de retour de vitesse, utilisez d'autres méthodes pour observer la réponse en vitesse ou en température.

## Vérifier les deux intervalles de la courbe de contrôle de température

Faites attention au comportement à basse vitesse du ventilateur lors d'un démarrage à froid, puis faites fonctionner une charge fixe pour observer si la vitesse de rotation change après le chauffage. Si la vitesse de rotation augmente mais que la température reste élevée, vérifier le contact du radiateur ainsi que les chemins d'entrée et de sortie d'air. Si la valeur de contrôle change mais que la vitesse reste inchangée, vérifiez les broches, les spécifications du ventilateur et le lecteur.

## Permettre de découvrir un décrochage

Lors de tests contrôlés, vérifiez comment le système signale une panne de ventilateur et faites attention à ce que la limitation de fréquence du processeur et les alarmes se produisent comme prévu. Le formulaire complet de test de la machine doit indiquer la température ambiante, l'état du boîtier, la charge et les preuves respectives de contrôle et de retour d'information.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Interface matérielle de la série Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Interface de contrôle de température du noyau Linux](https://docs.kernel.org/driver-api/thermal/sysfs-api.html)

## Questions connexes

- [Compilations de plus en plus lentes sur Rockchip : température, mémoire ou stockage ?](/fr/articles/rockchip-build-slowdown-thermal-io/)
- [Tester la tenue thermique d’une passerelle FriendlyELEC sans ventilateur en armoire](/fr/articles/nanopi-fanless-cabinet-derating/)
