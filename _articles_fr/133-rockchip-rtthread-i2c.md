---
title: 'Guide de la puce de roche RT-Thread I2C: Configuration du pilote et IOMUX'
description: 'La configuration I2C comporte deux parties : le cadre du pilote et les réglages VENDOR. Activez les bus I2C requis comme ci-dessous. Tous les bus peuvent être activés, au prix d''un peu de mémoire supplémentaire.'
excerpt: 'La configuration I2C comporte deux parties : le cadre du pilote et les réglages VENDOR. Activez les bus I2C requis comme ci-dessous. Tous les bus peuvent être activés, au prix d''un peu de mémoire supplémentaire.'
translation_key: 133-rockchip-rtthread-i2c
slug: 133-rockchip-rtthread-i2c
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- Filetage RT
- I2C
- IOMUX
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Guide de la puce de roche RT-Thread I2C: Configuration du pilote et IOMUX

Contenu technique complet de la Chine RK-KF-YF-113 V1.0.2. La source couvre RK2108/Pisces avec RT-Thread 3.1.3. Aucune combinaison de cartes ArmSoM correspondante n'est confirmée, donc c'est une référence de plate-forme : vérifiez le SoC, RT-Thread BSP, numéros de bus, multiplexage de broches, domaine tension et pull-ups avant utilisation. Ce n'est pas la configuration de Linux I2C ou le support universel de la carte. Seule une source chinoise existe, sans chiffres techniques autonomes. L'anglais, le russe et l'allemand traduisent pleinement le texte tout en préservant la configuration et les commentaires originaux du code. Aucune validation matérielle n'a été effectuée.

[ArmSoM Docs](https://docs.armsom.org/)

## 1. Configuration fonctionnelle {#1-functional-configuration}

La configuration I2C comporte deux parties : le cadre du pilote et les réglages VENDOR. Activez les bus I2C requis comme ci-dessous. Tous les bus peuvent être activés, au prix d'un peu de mémoire supplémentaire.

```text
# I2C驱动框架
RT_USING_I2C [=y]
# VENDOR驱动，根据需求启用你需要的I2C总线，也可以全开，只是会浪费一点点的内存
RT_USING_I2C0 [=y]
RT_USING_I2C1 [=y]
RT_USING_I2C2 [=y]
```

## 2. Configuration du conseil {#2-board-configuration}

Les broches IO RK2108 et Poissons I2C sont multiplexées. Assurez-vous que IOMUX commute les broches pertinentes en mode I2C. Voir le chapitre IOMUX du guide de développement de Rockchip RT-Thread. Le lien PDF original vers ce guide est une adresse relative incomplète; aucun article de site Web URL n'a été inventé.

## 3. Guide du développement {#3-development-guide}

Le pilote Rockchip I2C suit le cadre standard du pilote RTT I2C. Se reporter directement au [guide de développement officiel RTT I2C](https://www.rt-thread.org/document/site/programming-manual/device/i2c/i2c/).

{% endraw %}
