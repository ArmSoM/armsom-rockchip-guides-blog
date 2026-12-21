---
title: 'Alimenter un Radxa ROCK 5B en PoE : dimensionner le commutateur et le module'
description: Avoir une interface Ethernet ne signifie pas que le simple fait de brancher un câble réseau peut alimenter l'ensemble de la carte.
excerpt: Avoir une interface Ethernet ne signifie pas que le simple fait de brancher un câble réseau peut alimenter l'ensemble de la carte. Lors de la sélection d'accessoires PoE officiellement pris en charge, vous devez vérifier le numéro de carte, le module alimenté, la capacité d'alimentation du commutateur et l'emplacement d'installation des accessoires. Lorsque vous passez à une solution ArmSoM, vous devez également vérifier indépendamment si un répartiteur externe ou une autre conception alimentée est requis.
translation_key: radxa-rock5b-poe-supply-chain
slug: radxa-rock5b-poe-supply-chain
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

Lors de la sélection d'accessoires PoE officiellement pris en charge, vous devez vérifier le numéro de carte, le module alimenté, la capacité d'alimentation du commutateur et l'emplacement d'installation des accessoires. Lorsque vous passez à une solution ArmSoM, vous devez également vérifier indépendamment si un répartiteur externe ou une autre conception alimentée est requis.

## Confirmez d’abord la provenance de l’électricité

Marquez l'extrémité de l'alimentation électrique, le câble réseau, l'extrémité de réception de l'alimentation et l'entrée d'alimentation intégrée dans le schéma de connexion. Vérifiez les normes, les sorties de tension, les bilans de puissance et les définitions des connecteurs utilisés aux deux extrémités. L'alimentation du commutateur ne peut pas être directement connectée aux connecteurs à broches ordinaires sans confirmation de la documentation de la carte.

## Sélection basée sur la valeur de crête plutôt que sur le bureau sans charge

Superposez le démarrage SSD, les périphériques USB, les ventilateurs et la charge du processeur dans les conditions de test, et vérifiez avec le câble réseau final et le commutateur final. Lorsque plusieurs terminaux sont démarrés en même temps, le budget d'alimentation total de l'ensemble du commutateur doit être vérifié. Avoir une marge pour un seul port ne signifie pas qu'il existe une marge pour une configuration complète.

## Confirmer les méthodes de maintenance

Testez si le périphérique démarre tout seul après le redémarrage du commutateur et la restauration du port, et s'il peut lire le cache local et se reconnecter au réseau. Enregistrez les numéros de pièces des blocs d’alimentation et vérifiez les configurations des commutateurs pour permettre au personnel sur site de remplacer les pièces de manière indépendante.

## Documentation de la carte et références

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-sige7) · [Sige7 · Fiche produit](https://www.armsom.org/sige7)
- [Interface matérielle de la série Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [Notice d'alimentation du Radxa ROCK 5B](https://docs.radxa.com/en/rock5/rock5b/getting-started/power-supply)

## Questions connexes

- [Pourquoi un chargeur USB-C puissant peut ne pas suffire à un Orange Pi](/fr/articles/orange-pi-type-c-power-budget/)
- [Dimensionner l’autonomie d’un onduleur pour arrêter proprement un serveur NanoPi](/fr/articles/nanopi-ups-safe-shutdown-budget/)
