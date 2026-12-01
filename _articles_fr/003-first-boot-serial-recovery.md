---
title: Premier démarrage et récupération par console série sur les cartes ArmSoM RK3576 et RK3588
description: Mettez en place une procédure de mise en service reproductible, fondée sur la console série, pour les déploiements Sige5, CM5, Sige7, AIM5 et AIM7.
translation_key: 003-first-boot-serial-recovery
slug: first-boot-serial-recovery
date: 2026-10-12
author: Rédaction ArmSoM
category: linux
products:
- Sige5
- Sige7
- CM5
- AIM5
- AIM7
tags:
- console série
- diagnostic de démarrage
- Rockchip Linux
- ArmSoM Sige5 Sige7
keywords: console série, diagnostic de démarrage, Rockchip Linux, ArmSoM Sige5 Sige7
canonical_url: ''
lang: fr
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Premier démarrage et récupération par console série sur les cartes ArmSoM RK3576 et RK3588

Mettez en place une procédure de mise en service reproductible, fondée sur la console série, pour les déploiements Sige5, CM5, Sige7, AIM5 et AIM7.

![Première récupération de démarrage et de série sur le diagramme de flux de travail des cartes ArmSoM RK3576 et RK3588](/assets/003-first-boot-serial-recovery-flow.svg)

## Ce que cet article vous aide à décider {#what-this-article-helps-you-decide}

Considérez la console série comme la principale source de preuves ; capturez les journaux de démarrage avant de modifier les images ou le support de démarrage. Ce guide est un flux de travail d'ingénierie et ne remplace pas le schéma, les notes de version ou les instructions de sécurité pour le produit ArmSoM exact et sa révision.

## Contexte de la plateforme {#platform-context}

La documentation ArmSoM publie des manuels et des images spécifiques aux produits. Le multiplexage des broches UART diffère selon la carte, il ne faut donc jamais transplanter un brochage d'en-tête entre les produits.

Consignez dans un même dossier la carte, la version du BSP et de l’image, la révision des périphériques, l’alimentation et les commandes reproductibles. Vous pourrez ainsi diagnostiquer les problèmes sur le terrain et éviter qu’une configuration de laboratoire fonctionnelle reste une dépendance non documentée.

## Procédure de départ reproductible {#reproducible-starting-procedure}

Commencez par une alimentation électrique en bon état, une image documentée et la connexion UART spécifique à la carte.

```bash
sudo picocom -b 1500000 /dev/ttyUSB0
# Capture the complete boot log before resetting again
```

Conservez la sortie des commandes, les versions du noyau et de l’image, la révision de la carte et les identifiants des périphériques. Avant toute écriture sur un support, modification du démarrage ou commande d’alimentation, vérifiez la procédure dans le manuel de la carte concernée.

![Première récupération de démarrage et de série sur le diagramme de boucle de validation des cartes ArmSoM RK3576 et RK3588](/assets/003-first-boot-serial-recovery-validation.svg)

## Liste de vérification {#validation-checklist}

- [ ] Confirmez le modèle exact de carte ArmSoM, sa révision, sa configuration mémoire/stockage et son mode d’alimentation.
- [ ] Conservez la sortie de `uname -a`, la version de l’image ou du build et le journal série complet du démarrage.
- [ ] Vérifiez le nœud matériel ou le connecteur attendu avant d’optimiser les performances.
- [ ] Modifiez une seule variable à la fois et conservez les observations avant et après modification.
- [ ] Accompagnez chaque résultat de la charge, de l’environnement, des versions logicielles et de la méthode utilisée.

## Dépannage {#troubleshooting}

**Symptôme : le périphérique ou le comportement attendu est absent.** Comparez d’abord l’image et le Device Tree utilisés à la documentation produit, puis vérifiez l’alimentation, le sens des câbles, l’insertion des connecteurs et les journaux de démarrage.

**Symptôme : la commande existe mais donne un résultat inattendu.** Le débit en bauds et le périphérique UART ne sont que des exemples. Utilisez le manuel du produit ; une console silencieuse peut être liée au câblage, au niveau, au multiplexeur, à l'étape de démarrage ou à l'autorisation de l'hôte.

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
