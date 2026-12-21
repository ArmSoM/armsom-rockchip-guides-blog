---
title: Combien de temps le RK3588 passe-t-il réellement à haute fréquence ?
description: Deux relevés CPUFreq encadrant la charge donnent la part du temps passée à chaque fréquence.
excerpt: Deux relevés CPUFreq encadrant la charge donnent la part du temps passée à chaque fréquence.
translation_key: rk3588-cpufreq-residency-window
slug: rk3588-cpufreq-residency-window
lang: fr
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: power
products:
- Sige7
tags:
- RK3588
- CPUFreq
- Linux
image: /assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp
social_image: /assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp
social_image_alt: Un rapport de temps de 1 à 4 donne une moyenne pondérée de 1,56 GHz.
---

## Trouver la bonne politique

Sur une carte RK3588 comme la Sige7, lisez related_cpus pour déterminer quels CPU partagent une politique de fréquence. Notez la politique, le gouverneur, les limites et les CPU où tourne la tâche. Une lecture de scaling_cur_freq ne couvre qu’un instant.

## Soustraire les compteurs

Lorsque time_in_state est disponible, enregistrez la table juste avant et après la charge. Alignez les lignes par fréquence. Si 600 MHz gagne 200 unités et 1,8 GHz en gagne 800, ces deux états représentent 20% et 80% de l’intervalle. Leur moyenne pondérée vaut 1,56 GHz. L’unité des compteurs s’annule dans le rapport.

![Un rapport de temps de 1 à 4 donne une moyenne pondérée de 1,56 GHz.](/assets/engineering-notes-d-20261208/rk3588-cpufreq-residency-window-en.webp)

*Un rapport de temps de 1 à 4 donne une moyenne pondérée de 1,56 GHz.*

```bash
for p in /sys/devices/system/cpu/cpufreq/policy*; do
  printf '%s: ' "$p"
  cat "$p/related_cpus"
done
cat /sys/devices/system/cpu/cpufreq/policy0/stats/time_in_state
```

## Interpréter les proportions

Ajoutez toutes les autres fréquences au dénominateur. Comparez la même politique au cours du même démarrage. Le temps de résidence comprend aussi des périodes inactives. Conservez à côté le temps de la tâche, la température et les migrations entre CPU. Sans le répertoire stats, cette interface ne permet pas de reconstituer la mesure.

Si la somme des écarts vaut zéro, aucune répartition ne peut être calculée sur cette fenêtre. Plusieurs CPU peuvent partager les mêmes statistiques. Ne comptez la politique qu’une fois dans le bilan.

**Deux cœurs ont exactement les mêmes écarts. Faut-il les additionner ?**

Vérifiez s’ils partagent la même politique CPUFreq. Si les compteurs sont communs et qu’une fréquence gagne 40 unités sur les 100 de la politique, sa part sur l’intervalle est de 40 %. Inscrivez une ligne par politique et indiquez les cœurs concernés.

## Sources et lectures complémentaires

- [Linux · CPUFreq statistics](https://docs.kernel.org/cpu-freq/cpufreq-stats.html)
- [Linux · CPU performance scaling](https://docs.kernel.org/admin-guide/pm/cpufreq.html)
- [ArmSoM · Sige7](https://docs.armsom.org/armsom-sige7)
- [Guide complet Rockchip CPUFreq : CPU DVFS, OPP, PVTM et dépannage](/fr/articles/057-rockchip-cpufreq/)
