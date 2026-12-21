---
title: RK3568 indique 24 MHz mais la broche reste muette. Où mesurer ?
description: Sur une carte RK3568 comme la Sige3, la fréquence déclarée, la fonction de la broche et le signal à l’entrée du périphérique se vérifient séparément.
excerpt: Sur une carte RK3568 comme la Sige3, la fréquence déclarée, la fonction de la broche et le signal à l’entrée du périphérique se vérifient séparément.
translation_key: rk3568-reference-clock-pinmux-24mhz
slug: rk3568-reference-clock-pinmux-24mhz
lang: fr
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568
- CLK_WIFI
- Pinmux
image: /assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp
social_image: /assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp
social_image_alt: Suivez la fréquence, le multiplexage et la période jusqu’à la charge.
---

## Remonter depuis l’entrée de référence

Suivez le schéma jusqu’à la bille du SoC en relevant les composants intermédiaires et le multiplexage. L’exemple RK3568 utilise `CLK_WIFI` du PMUCRU. Vérifiez que cette ligne existe sur la carte et qu’aucune fonction concurrente ne la réserve. Seules certaines broches peuvent sortir une horloge.

## Comparer repos et activité

Sur un système de test autorisé à lire `debugfs`, relevez les deux états. Consultez la source, la fréquence et le compteur d’activation dans `clk_summary`. Cherchez le propriétaire dans `pinmux-pins`. En l’absence de résultat, parcourez les listes avec les noms et numéros du BSP.

```bash
cd /sys/kernel/debug || exit 1
grep -iE 'wifi|clkout|cifout' clk/clk_summary
grep -iE 'wifi|clkout|cifout' pinctrl/*/pinmux-pins
```

![Suivez la fréquence, le multiplexage et la période jusqu’à la charge.](/assets/fae-engineering-20261218/rk3568-reference-clock-pinmux-24mhz-en.webp)

*Suivez la fréquence, le multiplexage et la période jusqu’à la charge.*

## Mesurer la période

À 24 MHz, comptez environ 41,67 ns par cycle. Utilisez une sonde à faible charge et une masse courte au point de test puis au récepteur. Si seule la source oscille, examinez résistances série, activation du tampon et soudures. Si le signal disparaît au repos, vérifiez la gestion d’énergie.

Si la panne survient au démarrage, déclenchez sur la fin de la réinitialisation et repérez les premiers cycles stables. Comparez l’ordre et le délai aux exigences du périphérique. Une mesure tardive peut masquer ce défaut.

**`assigned-clock-rates` garantit-il une sortie permanente ?**

Il fixe la fréquence demandée. Identifiez le pilote qui active l’horloge, la configuration des broches et les phases nécessitant une horloge continue.

## Documentation et articles associés

- Rockchip · GPIO Output Clocks V1.1.0 · RK-KF-YF-174 · p. 17–18
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 Documentation matérielle](https://docs.armsom.org/armsom-sige3)
- [Horloges de sortie Rockchip GPIO : mappage des broches, DTS et procédures de test](/fr/articles/034-rockchip-gpio-output-clocks/)
- [Linux · Common Clock Framework](https://docs.kernel.org/driver-api/clk.html)
- [Linux · pinctrl](https://www.kernel.org/doc/html/latest/driver-api/pin-control.html)
