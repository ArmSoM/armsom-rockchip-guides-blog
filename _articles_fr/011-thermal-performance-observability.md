---
title: Observer la température et les performances des systèmes embarqués RK3576 et RK3588
description: Évaluez le comportement du système ArmSoM selon la température et la charge, au-delà d’un seul résultat de benchmark.
translation_key: 011-thermal-performance-observability
slug: thermal-performance-observability
date: 2026-10-12
author: Rédaction ArmSoM
category: power
products:
- Sige5
- Sige7
tags:
- conception thermique
- Télémétrie Linux
- RK3576 RK3588
- ArmSoM
keywords: conception thermique, télémétrie Linux, RK3576 RK3588, ArmSoM
canonical_url: ''
lang: fr
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Observer la température et les performances des systèmes embarqués RK3576 et RK3588

Évaluez le comportement du système ArmSoM selon la température et la charge, au-delà d’un seul résultat de benchmark.

![Observabilité thermique et performance pour le diagramme de flux de travail RK3576 et RK3588 Edge Systems](/assets/011-thermal-performance-observability-flow.svg)

## Ce que cet article vous aide à décider {#what-this-article-helps-you-decide}

Température de l'instrument, politique de fréquence, charge de travail, conditions ambiantes et configuration de refroidissement avant de comparer les versions logicielles. Ce guide est un flux de travail d'ingénierie et ne remplace pas le schéma, les notes de version ou les instructions de sécurité pour le produit ArmSoM exact et sa révision.

## Contexte de la plateforme {#platform-context}

Les pages produits ArmSoM spécifient les plages de fonctionnement pour des cartes particulières. Ils ne remplacent pas la mesure de l’ensemble du boîtier, de l’alimentation électrique et de la charge de travail.

Consignez dans un même dossier la carte, la version du BSP et de l’image, la révision des périphériques, l’alimentation et les commandes reproductibles. Vous pourrez ainsi diagnostiquer les problèmes sur le terrain et éviter qu’une configuration de laboratoire fonctionnelle reste une dépendance non documentée.

## Procédure de départ reproductible {#reproducible-starting-procedure}

Enregistrez les capteurs et les données de politique ainsi que les horodatages des applications, puis rapportez la méthodologie avec chaque résultat.

```bash
watch -n 1 "cat /sys/class/thermal/thermal_zone*/temp 2>/dev/null; cat /sys/devices/system/cpu/cpufreq/policy*/scaling_cur_freq 2>/dev/null"
```

Conservez la sortie des commandes, les versions du noyau et de l’image, la révision de la carte et les identifiants des périphériques. Avant toute écriture sur un support, modification du démarrage ou commande d’alimentation, vérifiez la procédure dans le manuel de la carte concernée.

![Observabilité thermique et performance pour le diagramme de boucle de validation des systèmes RK3576 et RK3588 Edge](/assets/011-thermal-performance-observability-validation.svg)

## Liste de vérification {#validation-checklist}

- [ ] Confirmez le modèle exact de carte ArmSoM, sa révision, sa configuration mémoire/stockage et son mode d’alimentation.
- [ ] Conservez la sortie de `uname -a`, la version de l’image ou du build et le journal série complet du démarrage.
- [ ] Vérifiez le nœud matériel ou le connecteur attendu avant d’optimiser les performances.
- [ ] Modifiez une seule variable à la fois et conservez les observations avant et après modification.
- [ ] Accompagnez chaque résultat de la charge, de l’environnement, des versions logicielles et de la méthode utilisée.

## Dépannage {#troubleshooting}

**Symptôme : le périphérique ou le comportement attendu est absent.** Comparez d’abord l’image et le Device Tree utilisés à la documentation produit, puis vérifiez l’alimentation, le sens des câbles, l’insertion des connecteurs et les journaux de démarrage.

**Symptôme : la commande existe mais donne un résultat inattendu.** L'ordre des zones thermiques et les nœuds de fréquence varient. Convertissez les unités de température uniquement après avoir inspecté la plate-forme ; ne comparez pas les lectures brutes des images sans identifier le capteur.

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
