---
title: 'Le RK817 indique 1,8 V, mais le périphérique reçoit 0 V : où mesurer ?'
description: Distinguer consigne Linux, activation de la sortie et tension réelle au niveau du composant.
excerpt: Distinguer consigne Linux, activation de la sortie et tension réelle au niveau du composant.
translation_key: rk817-regulator-enable-versus-voltage
slug: rk817-regulator-enable-versus-voltage
lang: fr
date: '2026-12-08'
author: ArmSoM Editorial
category: power
products: []
tags:
- RK817
- PMIC
- regulator
image: /assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp
social_image: /assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp
social_image_alt: La consigne, la sortie du régulateur et la broche du périphérique renseignent des points distincts
---

## Identifier le rail concerné

Remonter du périphérique vers son réseau d’alimentation, l’interrupteur de charge et la sortie RK817. Vérifier la référence supply dans l’arbre de cette révision. Le numéro regulator.N peut varier ; identifier le rail par son nom et ses connexions.

## Lire consigne et activation

regulator_get_voltage peut retourner la consigne alors que la sortie est coupée. Si disponibles, relever le statut ou regulator_summary dans debugfs avec l’heure, le compteur d’utilisation et l’activité du périphérique. Un rail partagé peut rester actif lorsqu’un consommateur le libère.

```bash
for rail in /sys/class/regulator/regulator.*; do
  [ -r "$rail/name" ] || continue
  printf '%s: ' "$rail"
  cat "$rail/name"
done
# debugfs
cat /sys/kernel/debug/regulator/regulator_summary
```

![La consigne, la sortie du régulateur et la broche du périphérique renseignent des points distincts](/assets/engineering-notes-c-20261208/rk817-regulator-enable-versus-voltage-en.webp)

## Mesurer aux deux extrémités

Dans le même état, mesurer en sortie de régulateur puis sur la broche d’alimentation. Si la consigne et la sortie valent 1,8 V mais que la charge reçoit 0 V, examiner interrupteur, cavalier et continuité. Pour une chute brève au démarrage, déclencher l’oscilloscope sur l’événement.

Relevez séparément la veille et la reprise, avec la consigne, la demande d’activation, la tension de sortie et celle de la charge. Si le défaut survient à la reprise, alignez les traces sur le même déclenchement pour identifier le premier étage qui chute.

## Sources et lectures complémentaires

- [Linux · Regulator Consumer Driver Interface](https://docs.kernel.org/power/regulator/consumer.html)
- [Linux · Regulator API](https://docs.kernel.org/driver-api/regulator.html)
- [Guide complet de la puce à roche RK817 PMIC : broches, séquence de puissance, DTS et débogage](/fr/articles/123-rockchip-rk817-pmic/)
