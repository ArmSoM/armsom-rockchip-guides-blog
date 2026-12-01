---
title: Budgétisation de l'énergie pour les déploiements ArmSoM Sige5 et Sige7
description: Une méthode reproductible pour valider la tension d'entrée, le courant de crête, le refroidissement et la chute de câble lors du remplacement du matériel Raspberry Pi ou Jetson Nano.
translation_key: 014-power-budget-sige5-sige7
slug: power-budget-sige5-sige7
date: 2026-10-14
author: Rédaction ArmSoM
category: power
products:
- Sige5
- Sige7
- CM5
tags:
- puissance
- thermique
- Sige5
- Sige7
- RK3576
- RK3588
keywords: Consommation électrique ArmSoM, puissance Sige5, thermique Sige7
lang: fr
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Budgétisation de l'énergie pour les déploiements ArmSoM Sige5 et Sige7

![Chaîne de validation de puissance](/assets/014-power-budget.svg)

ArmSoM documente une large gamme d'entrées 5–23 V pour Sige5 et Sige7. L'entrée de module CM5 recommandée est 4 V et ne doit pas dépasser 5.5 V. La note vous indique ce que la carte accepte; elle ne vous indique pas le pic actuel d'un SSD, d'une caméra, d'un périphérique USB ou d'un ventilateur.

## Mesurer le système complet {#measure-the-complete-system}

Utilisez un compteur en ligne ou un oscilloscope au niveau du connecteur de la carte. Testez simultanément le démarrage à froid, la charge du processeur, la charge du NPU, l'affichage, le trafic réseau et le stockage. Enregistrez la tension sur la carte, pas seulement sur l'adaptateur.

```bash
for z in /sys/class/thermal/thermal_zone*/temp; do
  printf '%s ' "$z"; cat "$z"; done
cat /sys/devices/system/cpu/cpufreq/policy*/scaling_cur_freq
```

Sélectionnez une alimentation avec une marge pour la résistance du câble et la charge transitoire. Une négociation PD qui fonctionne sur le banc peut échouer avec un long câble ou un ventilateur de boîtier démarrant en même temps.

## Frontière de migration {#migration-boundary}

Les hypothèses de puissance du Raspberry Pi HAT et les attentes de la prise cylindrique Jetson Nano ne sont pas interchangeables avec les connecteurs ArmSoM. Considérez le brochage du connecteur, le profil PD, l'interface thermique et le flux d'air du boîtier comme de nouvelles entrées de conception.

## Références {#references}

- [Documentation Sige5](https://docs.armsom.org/armsom-sige5)
- [Documentation Sige7](https://docs.armsom.org/armsom-sige7)
- [Guide d’alimentation de la gamme Sige](https://docs.armsom.org/sige-family-started)

## Vérifications avant publication {#pre-publication-check}

- [ ] Signaler l'alimentation, le câble, la charge périphérique et les conditions ambiantes.
- [ ] Testez la charge de travail combinée la plus défavorable.
- [ ] Ne transformez pas une plage de tension d’entrée en une allégation de consommation.
