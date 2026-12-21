---
title: Peut-on additionner les compteurs AER du port racine et du périphérique PCIe ?
description: Prenez deux relevés à chaque point avant d’attribuer une erreur à une liaison Rockchip.
excerpt: Prenez deux relevés à chaque point avant d’attribuer une erreur à une liaison Rockchip.
translation_key: pcie-aer-endpoint-root-port-counts
slug: pcie-aer-endpoint-root-port-counts
lang: fr
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: storage
products: []
tags:
- PCIe
- AER
- Linux
image: /assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp
social_image: /assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp
social_image_alt: Les deux compteurs gagnent trois ; un même signalement peut contribuer aux deux.
---

## Dessiner la branche

Avec lspci -t, identifiez le périphérique testé et son port racine. Notez leurs adresses PCI et les autres périphériques de la branche. Lorsque Linux expose les statistiques AER, aer_dev_correctable et aer_rootport_total_err_cor ne comptent pas au même endroit : le second compte les messages reçus au port racine.

## Lire les deux écarts

Supposons que Receiver Error passe de 2 à 5 sur le périphérique et que les messages d’erreurs corrigibles reçus au port passent de 8 à 11. Les deux écarts valent trois. Un signalement en aval peut aussi atteindre le port. Leur somme ne démontre pas six incidents distincts et ne donne pas un taux de perte de paquets.

![Les deux compteurs gagnent trois ; un même signalement peut contribuer aux deux.](/assets/engineering-notes-d-20261208/pcie-aer-endpoint-root-port-counts-en.webp)

*Les deux compteurs gagnent trois ; un même signalement peut contribuer aux deux.*

```bash
lspci -t
ep=/sys/bus/pci/devices/0000:01:00.0
rp=/sys/bus/pci/devices/0000:00:01.0
cat "$ep/aer_dev_correctable"
cat "$rp/aer_rootport_total_err_cor"
```

## Localiser le problème

Comparez des fenêtres de repos et de charge de même durée au cours du même démarrage. Conservez les noms, adresses, vitesse, largeur et journaux du noyau. Si seul le port compte davantage de messages, examinez toute la branche en aval. Un fichier absent signifie que la mesure est inconnue.

Conservez le nom de chaque erreur. Le Receiver Error du périphérique et le total de tous les messages corrigibles du port couvrent des ensembles différents. Leur différence ne mesure pas les signalements perdus.

**Comment isoler deux points terminaux derrière le même port racine ?**

Relevez les compteurs des deux au repos. Chargez ensuite A seul, puis B seul. À chaque début et fin de fenêtre, relevez le port racine et les deux terminaux. Si la hausse revient uniquement pendant les essais sur A, examinez cette branche et ses journaux.

## Sources et lectures complémentaires

- [Linux · PCIe AER](https://docs.kernel.org/PCI/pcieaer-howto.html)
- [Linux · AER counter ABI](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-bus-pci-devices-aer_stats)
- [Performance PCIe Rockchip: DMA, BAR, Interrupts, NVMe Tests et Tuning Bus](/fr/articles/111-rockchip-pcie-performance/)
