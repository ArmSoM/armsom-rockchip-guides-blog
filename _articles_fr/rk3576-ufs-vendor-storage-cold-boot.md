---
title: RK3576 sur UFS perd une valeur Vendor Storage après extinction
description: Sur une carte RK3576 personnalisée avec UFS, la relecture par le noyau peut refléter la RAM. Comparez le même champ de part et d’autre d’un démarrage à froid.
excerpt: Sur une carte RK3576 personnalisée avec UFS, la relecture par le noyau peut refléter la RAM. Comparez le même champ de part et d’autre d’un démarrage à froid.
translation_key: rk3576-ufs-vendor-storage-cold-boot
slug: rk3576-ufs-vendor-storage-cold-boot
lang: fr
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- CM5
- Sige5
tags:
- RK3576
- UFS
- Vendor Storage
image: /assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp
social_image: /assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp
social_image_alt: La valeur B reste visible pendant la session. Au redémarrage à froid, la première lecture renvoie A.
---

## Identifier le trajet des données

Dans l’exemple Rockchip sous Linux 6.1 avec `ram-vendor-storage`, U-Boot copie les enregistrements UFS en mémoire réservée pour les pilotes. Vérifiez l’arbre de périphériques et la version du pilote. Pour les CM5 et Sige5, contrôlez séparément le stockage installé.

## Faire un essai avec deux valeurs

Sur une carte de test, réservez un champ libre attribué au projet. Conservez sa valeur A. Écrivez B par l’interface étudiée et notez le code de retour et la relecture. Arrêtez proprement la carte, coupez l’alimentation et relisez avant la synchronisation de l’application. Voici un exemple.

```text
Boot 1   UFS → RAM     read = A
         RAM ← B       read = B
Boot 2   UFS → RAM     read = A
```

![La valeur B reste visible pendant la session. Au redémarrage à froid, la première lecture renvoie A.](/assets/fae-engineering-20261215/rk3576-ufs-vendor-storage-cold-boot-en.webp)

*La valeur B reste visible pendant la session. Au redémarrage à froid, la première lecture renvoie A.*

## Comprendre le retour à A

Dans cette version, le noyau modifie uniquement la mémoire. Vérifiez le passage par le service de persistance du BSP en espace utilisateur. Refaites l’essai par ce service, écartez une réinitialisation au démarrage et rétablissez la valeur initiale.

Le cas inverse est instructif. Si la première lecture donne B puis A au lancement du logiciel, examinez la synchronisation de l’application.

**Écrire directement sur sdd ?**

La configuration de référence comporte quatre unités logiques modifiables. Évitez toute déduction fondée sur la lettre du disque. Préservez numéros de série, adresses et clés.

## Documentation et articles associés

- Rockchip · UFS V1.3.0 · RK-KF-YF-C15 · p. 5–6
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Documentation matérielle](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Documentation matérielle](https://docs.armsom.org/armsom-sige5)
- [Guide complet de l'UFS Rockchip RK3576 : DTS, LUN, stockage des fournisseurs et débogage](/fr/articles/106-rockchip-ufs/)
