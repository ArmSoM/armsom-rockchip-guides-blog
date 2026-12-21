---
title: Estimer le volume quotidien de journaux écrits sur l’eMMC d’un terminal Rockchip
description: Après avoir choisi une eMMC avec une capacité suffisante, vous devez toujours comprendre la charge de travail d'écriture continue.
excerpt: Après avoir choisi une eMMC avec une capacité suffisante, vous devez toujours comprendre la charge de travail d'écriture continue. Les journaux, les transactions de base de données, les fichiers temporaires et les caches de téléchargement peuvent tous être des sources d'écriture principales. Tout d'abord, échantillonnez la carte cible en fonction des décalages typiques, puis comparez-la avec les informations d'endurance du périphérique de mémoire spécifique.
translation_key: rockchip-emmc-log-write-budget
slug: rockchip-emmc-log-write-budget
lang: fr
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- CM5
tags:
- Rockchip
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Les journaux, les transactions de base de données, les fichiers temporaires et les caches de téléchargement peuvent tous être des sources d'écriture principales. Tout d'abord, échantillonnez la carte cible en fonction des décalages typiques, puis comparez-la avec les informations d'endurance du périphérique de mémoire spécifique.

## Trouvez d'abord le volume quotidien d'écriture commerciale

Si 4 Ko de journaux sont ajoutés chaque seconde, cela à lui seul écrira environ 346 Mo par jour, calculés en unités décimales. La compression et la rotation des journaux affectent l'espace réservé, tandis que les métadonnées du système de fichiers et l'amplification d'écriture interne affectent les écritures réelles sur le support. Les octets métier ne sont qu’un point de départ pour la budgétisation.

## Concevoir deux groupes d'échantillons significatifs

Observez respectivement la croissance du répertoire et le nombre d'écritures du périphérique bloqué lors d'une mise en réseau normale et d'une déconnexion du serveur. Fixez la durée d'échantillonnage et enregistrez l'heure de redémarrage de l'appareil. Si le service est déconnecté et que des erreurs complètes sont imprimées à plusieurs reprises, la limitation de la fréquence ou l'échantillonnage en premier est souvent plus efficace que le simple raccourcissement de la période de rétention.

## Conserver également des capacités de diagnostic

Préserver les exceptions de démarrage, les modifications de configuration clés et le dernier contexte de panne. Le suivi de débogage haute fréquence est activé sur demande. Vérifiez que l'entreprise continue de fonctionner lorsque les journaux sont pleins et soumis à une rotation, puis utilisez des rapports quotidiens pour ajuster les stratégies de partitionnement et de pièces de rechange.

## Documentation de la carte et références

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · Guide du matériel et des interfaces](https://docs.armsom.org/fr/armsom-cm5) · [CM5 · Fiche produit](https://www.armsom.org/cm5)
- [Concevoir une carte porteuse ArmSoM CM5 : du prototype Raspberry Pi au produit](https://blog.armsom.org/fr/articles/019-cm5-carrier-production/)
- [Dépendance de l'unité systemd et séquence de démarrage](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)

## Questions connexes

- [Éviter les doublons après la reprise des envois d’un tableau de mesures série sur Orange Pi](/fr/articles/orange-pi-serial-dashboard-offline-cache/)
- [Pourquoi un NAS NanoPi peut remplir son disque système si le disque USB manque](/fr/articles/nanopi-usb-nas-missing-mount/)
