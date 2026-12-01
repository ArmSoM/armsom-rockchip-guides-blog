---
title: Conteneurs adaptés à la production pour les applications ArmSoM Edge
description: Paquetez un service de bord ARM64 avec accès à l'appareil explicite, provenance de l'image, et un chemin de mise à jour pratique.
translation_key: 009-containers-on-armsom-edge
slug: containers-on-armsom-edge
date: 2026-10-12
author: Rédaction ArmSoM
category: linux
products:
- Sige5
- Sige7
tags:
- Conteneurs Docker
- ARM64 bord Linux
- ArmSoM RK3576 RK3588
keywords: Conteneurs Docker, ARM64 bord Linux, ArmSoM RK3576 RK3588
canonical_url: ''
lang: fr
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Conteneurs adaptés à la production pour les applications ArmSoM Edge

Paquetez un service de bord ARM64 avec accès à l'appareil explicite, provenance de l'image, et un chemin de mise à jour pratique.

![Conteneurs adaptés à la production pour les applications ArmSoM Edge](/assets/009-containers-on-armsom-edge-flow.svg)

## Ce que cet article vous aide à décider {#what-this-article-helps-you-decide}

Les conteneurs isolent les dépendances de l'espace utilisateur mais ne rendent pas les pilotes du noyau, les nœuds de périphérique ou les accélérateurs portables par eux-mêmes. Ce guide est un flux de travail d'ingénierie et ne remplace pas le schéma, les notes de version ou les instructions de sécurité pour le produit ArmSoM exact et sa révision.

## Contexte de la plateforme {#platform-context}

Les cartes ArmSoM exécutent des images orientées Linux ; le noyau hôte et la pile média/NPU du fournisseur font toujours partie du contrat de déploiement.

Consignez dans un même dossier la carte, la version du BSP et de l’image, la révision des périphériques, l’alimentation et les commandes reproductibles. Vous pourrez ainsi diagnostiquer les problèmes sur le terrain et éviter qu’une configuration de laboratoire fonctionnelle reste une dépendance non documentée.

## Procédure de départ reproductible {#reproducible-starting-procedure}

Créez des images multi-architectures, épinglez des résumés d'images de base et déclarez uniquement les nœuds de périphérique requis par le service.

```bash
docker buildx build --platform linux/arm64 -t example/edge:dev --load .
docker run --rm --device /dev/video0 example/edge:dev
```

Conservez la sortie des commandes, les versions du noyau et de l’image, la révision de la carte et les identifiants des périphériques. Avant toute écriture sur un support, modification du démarrage ou commande d’alimentation, vérifiez la procédure dans le manuel de la carte concernée.

![Conteneurs adaptés à la production pour les applications ArmSoM Edge](/assets/009-containers-on-armsom-edge-validation.svg)

## Liste de vérification {#validation-checklist}

- [ ] Confirmez le modèle exact de carte ArmSoM, sa révision, sa configuration mémoire/stockage et son mode d’alimentation.
- [ ] Conservez la sortie de `uname -a`, la version de l’image ou du build et le journal série complet du démarrage.
- [ ] Vérifiez le nœud matériel ou le connecteur attendu avant d’optimiser les performances.
- [ ] Modifiez une seule variable à la fois et conservez les observations avant et après modification.
- [ ] Accompagnez chaque résultat de la charge, de l’environnement, des versions logicielles et de la méthode utilisée.

## Dépannage {#troubleshooting}

**Symptôme : le périphérique ou le comportement attendu est absent.** Comparez d’abord l’image et le Device Tree utilisés à la documentation produit, puis vérifiez l’alimentation, le sens des câbles, l’insertion des connecteurs et les journaux de démarrage.

**Symptôme : la commande existe mais donne un résultat inattendu.** L'indicateur de périphérique n'est qu'un exemple. Validez le groupe de contrôle, les autorisations, la politique SELinux/AppArmor, les bibliothèques et la compatibilité ABI sur l'image ArmSoM prévue.

**Symptôme : la configuration fonctionne une fois, puis échoue après redémarrage.** Déterminez si la modification doit figurer dans l’image, la configuration de démarrage, le Device Tree, la définition du service ou si elle provenait d’une commande temporaire. Conservez le journal série et un cas de reproduction minimal.

## Précautions pour la publication des résultats {#publishing-notes}

Cet article ne présente aucun benchmark, compatibilité ou résultat de laboratoire inventé. Tout résultat ajouté doit préciser l’unité testée, la révision logicielle, la charge, les conditions ambiantes, le nombre de répétitions et les données brutes.

## Références {#references}

- [Centre de développement de matériel Open Source ArmSoM](https://docs.armsom.org/)
- [Documentation ArmSoM Sige5 RK3576](https://docs.armsom.org/armsom-sige5)
- [Documentation ArmSoM Sige7 RK3588](https://docs.armsom.org/armsom-sige7)
- [Documentation ArmSoM AIM5 RK3576](https://docs.armsom.org/armsom-aim5)
- [Documentation ArmSoM AIM7 RK3588](https://docs.armsom.org/armsom-aim7)
- [Documentation DeviceTree du noyau Linux](https://docs.kernel.org/devicetree/)
- [Feuille de données succincte de la puce RK3588](https://www.rock-chips.com/uploads/pdf/2022.8.26/191/RK3588%20Brief%20Datasheet.pdf)


## Vérifications avant publication {#pre-publication-check}

- [ ] Vérifiez chaque capacité, broche et interface dans la documentation actuelle de la carte.
- [ ] Si nécessaire, remplacez les commandes génériques par celles validées pour l’image ou la version concernée.
- [ ] Vérifiez que les captures, schémas et textes alternatifs correspondent à la carte et à la procédure finales.
- [ ] Ajoutez l’URL canonique et l’attribution de l’auteur ou de la rédaction dans les métadonnées de la page.
- [ ] Faites vérifier par le responsable technique les informations de sécurité, de programmation, d’électricité et de disponibilité.
