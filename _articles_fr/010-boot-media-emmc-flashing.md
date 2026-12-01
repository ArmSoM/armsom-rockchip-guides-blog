---
title: Supports de démarrage et programmation sûre de l’eMMC sur les plateformes ArmSoM Rockchip
description: Établissez une procédure de programmation plus sûre, qui conserve les éléments de diagnostic et tient compte des limites des outils de récupération.
translation_key: 010-boot-media-emmc-flashing
slug: boot-media-emmc-flashing
date: 2026-10-12
author: Rédaction ArmSoM
category: linux
products:
- Sige5
- Sige7
tags:
- eMMC clignotant
- Support de démarrage Rockchip
- Déploiement ArmSoM
keywords: Flashing eMMC, Support de démarrage Rockchip, déploiement ArmSoM
canonical_url: ''
lang: fr
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Supports de démarrage et programmation sûre de l’eMMC sur les plateformes ArmSoM Rockchip

Établissez une procédure de programmation plus sûre, qui conserve les éléments de diagnostic et tient compte des limites des outils de récupération.

![Boot Media et eMMC Flashing Safety pour Rockchip ArmSoM Platforms diagramme de flux de travail](/assets/010-boot-media-emmc-flashing-flow.svg)

## Ce que cet article vous aide à décider {#what-this-article-helps-you-decide}

La provenance de l'image, la révision de la carte, la cible de démarrage et un plan de restauration appartiennent à chaque enregistrement flash de production. Ce guide est un flux de travail d'ingénierie et ne remplace pas le schéma, les notes de version ou les instructions de sécurité pour le produit ArmSoM exact et sa révision.

## Contexte de la plateforme {#platform-context}

ArmSoM fournit des ressources de système d'exploitation et de documentation spécifiques à la carte. Les dispositions des supports de démarrage et les instructions de récupération doivent être tirées du manuel du produit approprié.

Consignez dans un même dossier la carte, la version du BSP et de l’image, la révision des périphériques, l’alimentation et les commandes reproductibles. Vous pourrez ainsi diagnostiquer les problèmes sur le terrain et éviter qu’une configuration de laboratoire fonctionnelle reste une dépendance non documentée.

## Procédure de départ reproductible {#reproducible-starting-procedure}

Vérifiez les sommes de contrôle, étiquetez les supports amovibles, conservez un journal série et testez d'abord la récupération sur une unité hors production.

```bash
sha256sum image.img
lsblk
# Confirm the target device manually before using any flashing tool
```

Conservez la sortie des commandes, les versions du noyau et de l’image, la révision de la carte et les identifiants des périphériques. Avant toute écriture sur un support, modification du démarrage ou commande d’alimentation, vérifiez la procédure dans le manuel de la carte concernée.

![Boot Media et eMMC Flashing Safety pour Rockchip ArmSoM Platforms diagramme de boucle de validation](/assets/010-boot-media-emmc-flashing-validation.svg)

## Liste de vérification {#validation-checklist}

- [ ] Confirmez le modèle exact de carte ArmSoM, sa révision, sa configuration mémoire/stockage et son mode d’alimentation.
- [ ] Conservez la sortie de `uname -a`, la version de l’image ou du build et le journal série complet du démarrage.
- [ ] Vérifiez le nœud matériel ou le connecteur attendu avant d’optimiser les performances.
- [ ] Modifiez une seule variable à la fois et conservez les observations avant et après modification.
- [ ] Accompagnez chaque résultat de la charge, de l’environnement, des versions logicielles et de la méthode utilisée.

## Dépannage {#troubleshooting}

**Symptôme : le périphérique ou le comportement attendu est absent.** Comparez d’abord l’image et le Device Tree utilisés à la documentation produit, puis vérifiez l’alimentation, le sens des câbles, l’insertion des connecteurs et les journaux de démarrage.

**Symptôme : la commande existe mais donne un résultat inattendu.** Ne copiez jamais une commande d'écriture en bloc d'un article en production. Une cible erronée peut détruire les données de l'hôte ou du support amovible ; utiliser la procédure officielle spécifique au conseil.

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
