---
title: Limites de sécurité sur RK3576, RK3588 et RK3506J
description: Comment rédiger une déclaration de sécurité précise pour les produits ArmSoM en séparant les fonctionnalités du silicium, la politique du chargeur de démarrage et les contrôles de fabrication.
translation_key: 016-secure-boot-boundary-rk35-rk3588
slug: secure-boot-boundary-rk35-rk3588
date: 2026-10-14
author: Rédaction ArmSoM
category: production
products:
- Sige5
- Sige7
- Forge1
tags:
- démarrage sécurisé
- RK3576
- RK3588
- Forge1
- sécurité
keywords: Démarrage sécurisé de Rockchip ArmSoM, sécurité RK3588, Forge1
lang: fr
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Limites de sécurité sur RK3576, RK3588 et RK3506J

![Chaîne de démarrage sécurisée](/assets/016-secure-boot.svg)

« Prend en charge le démarrage sécurisé » est incomplet à moins qu'il ne nomme la chaîne vérifiée. La ROM, le chargeur de premier étage, l'U-Boot, le noyau, l'arborescence des périphériques et le système de fichiers racine peuvent chacun avoir un comportement de signature et de récupération différent.

## Construire un tableau de preuves {#build-an-evidence-table}

Pour chaque SKU ArmSoM, enregistrez le SoC, le support de démarrage, la version du chargeur, la hiérarchie des clés, l'état du fusible, la politique de débogage et la procédure de récupération. Ne déduisez jamais une propriété de sécurité de la documentation Raspberry Pi ou Jetson Nano ; leurs ancrages de confiance et leurs outils diffèrent.

```bash
cat /proc/cmdline
cat /proc/device-tree/compatible
dmesg | grep -iE 'verified|secure|rollback|avb'
```

Ces lectures identifient le contexte d'exécution ; ils ne prouvent pas une configuration de fusibles de production. Utilisez le manuel de la carte et la documentation de sécurité Rockchip pour le provisionnement.

## Positionnement du produit {#product-positioning}

Sige5 (RK3576) et Sige7 (RK3588) ciblent le développement flexible Linux/Android. Forge1 (RK3506J) cible le contrôle industriel avec Buildroot. La conception de la bonne sécurité dépend de la mise à jour de la propriété, de l'accès physique et de la durée de vie – pas du nombre de connecteurs ou de TOPS.

## Références {#references}

- [Sige5](https://docs.armsom.org/armsom-sige5)
- [Sige7](https://docs.armsom.org/armsom-sige7)
- [Forge1](https://docs.armsom.org/zh/armsom-forge1)

## Vérifications avant publication {#pre-publication-check}

- [ ] Nommez la chaîne de démarrage exacte et le propriétaire de la clé.
- [ ] Séparez le débogage en laboratoire de la politique de fusible de production.
- [ ] Démontrer la récupération après une image rejetée.
