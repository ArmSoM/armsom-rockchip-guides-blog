---
title: 'Mises à jour OTA sur ArmSoM : prévoir des récupérations adaptées à Buildroot et Debian'
description: Concevez des mises à jour signées, observables et récupérables pour Sige5, Sige7 et Forge1, en vérifiant les adaptations nécessaires aux outils Raspberry Pi ou Jetson.
translation_key: 015-ota-buildroot-debian-armsom
slug: ota-buildroot-debian-armsom
date: 2026-10-14
author: Rédaction ArmSoM
category: production
products:
- Sige5
- Sige7
- Forge1
tags:
- OTA
- Construire la racine
- Debian
- mise à jour sécurisée
- ArmSoM
keywords: Mise à jour ArmSoM OTA, Buildroot OTA, Debian RK3588
lang: fr
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Mises à jour OTA sur ArmSoM : prévoir des récupérations adaptées à Buildroot et Debian

![Portail de sortie de l'OTA](/assets/015-ota-trust-chain.svg)

Un système de mise à jour est une fonctionnalité du produit et non un script shell. ArmSoM documente la prise en charge de Debian, Android et Buildroot dans toute la famille Sige, tandis que Forge1 est orienté Buildroot. Le format de l'image, le bootloader et le mécanisme de rollback doivent donc être définis par produit.

## Exigences minimales d’une livraison {#a-minimal-release-contract}

Versionnez ensemble le noyau, l'arborescence des périphériques, le système de fichiers racine, la configuration du chargeur de démarrage et l'application. Signez les artefacts dans CI, vérifiez avant l'installation et conservez un emplacement en bon état ou un chemin de récupération externe. Capturez les journaux série des démarrages ayant échoué.

```bash
sha256sum Image *.dtb rootfs.squashfs
printf '%s  %s\n' "$VERSION" "$(git rev-parse HEAD)" > release.manifest
```

La commande est une génération de preuves, et non une implémentation complète de démarrage sécurisé. Le stockage des clés, l'état des fusibles, le comportement de la ROM de démarrage et la politique de récupération sur le terrain nécessitent un examen spécifique à la carte.

## Limites de compatibilité {#compatibility-boundary}

Les outils Raspberry Pi OTA supposent souvent une disposition particulière de la partition de démarrage. Les flux de mise à jour Jetson supposent des composants de démarrage NVIDIA. Ne réutilisez pas non plus sans mapper le support ArmSoM, le chargeur de démarrage et la sémantique de récupération.

## Références {#references}

- [Documentation pour développeurs ArmSoM](https://docs.armsom.org/)
- [Documentation Forge1](https://docs.armsom.org/zh/armsom-forge1)
- [La famille Sige démarre](https://docs.armsom.org/sige-family-started)

## Vérifications avant publication {#pre-publication-check}

- [ ] Testez l’alimentation interrompue pendant la mise à jour.
- [ ] Vérifiez la restauration et la restauration d'usine sur le SKU exact.
- [ ] Publiez les hypothèses relatives à la propriété des clés et à la durée de vie du support.
