---
title: Pourquoi un chargeur USB-C puissant peut ne pas suffire à un Orange Pi
description: La puissance nominale maximale du chargeur n'est pas égale à la tension et au courant que la borne de la carte peut obtenir.
excerpt: La puissance nominale maximale du chargeur n'est pas égale à la tension et au courant que la borne de la carte peut obtenir. Lors de la configuration d'une alimentation de terminal industriel pour Orange Pi ou Sige7, vous devez confirmer les exigences d'entrée du modèle exact, les capacités du câble et s'il y a une négociation d'alimentation, puis prendre en compte la charge de démarrage des périphériques.
translation_key: orange-pi-type-c-power-budget
slug: orange-pi-type-c-power-budget
lang: fr
date: '2026-12-03'
author: ArmSoM
category: power
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Lors de la configuration d'une alimentation de terminal industriel pour Orange Pi ou Sige7, vous devez confirmer les exigences d'entrée du modèle exact, les capacités du câble et s'il y a une négociation d'alimentation, puis prendre en compte la charge de démarrage des périphériques.

## Vérifier selon le niveau de tension

Lisez d'abord le manuel de la version correspondante et la plaque signalétique de l'alimentation de la carte pour vérifier si l'alimentation fournit un courant suffisant dans la plage de tension requise par la carte. Les alimentations étiquetées 65 W ont tendance à placer leur puissance la plus élevée dans la plage de tension la plus élevée. N'appliquez pas de tensions plus élevées aux entrées fixes sans justification de conception.

## Les fils sont également utilisés comme conditions expérimentales

La même alimentation est équipée respectivement de fils courts et d'un câblage final, et les performances d'alimentation de l'extrémité de la carte sont enregistrées lorsque l'affichage, le stockage et le sans fil fonctionnent simultanément. Utilisez un instrument ou un point de test du fabricant qui répond aux exigences d’interface pour mesurer et évitez de sonder des connecteurs denses avec de l’électricité. Mesurer uniquement la sortie à vide de l’alimentation électrique a une signification limitée.

## Mettre l'acceptation dans la liste des matériaux

Enregistrez le modèle d'alimentation électrique, l'engrenage de sortie, la longueur de ligne et la configuration périphérique de la combinaison. Si le chargeur peut être remplacé sur site, les exigences minimales d'entrée et les câbles désignés doivent également être inclus dans la fiche d'installation afin de réduire le risque de redémarrages accidentels du même matériel dans différents magasins.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Configuration officielle au niveau de la carte Orange Pi 5 Plus](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [Interface USB Type-C du noyau Linux](https://docs.kernel.org/driver-api/usb/typec.html)

## Questions connexes

- [Raspberry Pi 5 qui redémarre avec un disque USB : alimentation ou boîtier ?](/fr/articles/pi5-usb-ssd-power-transients/)
- [Alimenter un Radxa ROCK 5B en PoE : dimensionner le commutateur et le module](/fr/articles/radxa-rock5b-poe-supply-chain/)
