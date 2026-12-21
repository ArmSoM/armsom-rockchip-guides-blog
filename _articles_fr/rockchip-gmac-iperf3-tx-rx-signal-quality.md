---
title: Quel port Ethernet émet ? Tester le GMAC Rockchip avec iperf3
description: Sur une Sige5 ou Sige7 à deux ports, vérifiez le trajet réel. Gardez la carte comme client iperf3 et changez uniquement le sens entre deux essais.
excerpt: Sur une Sige5 ou Sige7 à deux ports, vérifiez le trajet réel. Gardez la carte comme client iperf3 et changez uniquement le sens entre deux essais.
translation_key: rockchip-gmac-iperf3-tx-rx-signal-quality
slug: rockchip-gmac-iperf3-tx-rx-signal-quality
lang: fr
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products:
- Sige5
- Sige7
tags:
- GMAC
- iperf3
- RGMII
image: /assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp
social_image: /assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp
social_image_alt: Les flèches indiquent le sens des données utiles. La qualité du signal se mesure séparément.
---

## Du câble au contrôleur

Branchez un seul port à la fois. Gardez le même PC, le même câble et le même trajet réseau. Vérifiez route, interface, vitesse négociée et pilote. Remplacez l’adresse et `eth0` dans l’exemple. Le schéma distingue GMAC avec PHY RGMII externe et contrôleur indépendant. Les points de mesure diffèrent.

```bash
ip route get 192.0.2.10
ethtool -i eth0
ethtool eth0
ip -s link show dev eth0
```

## Identifier l’émetteur

Lancez le serveur sur le PC. Par défaut la carte émet les données utiles. Avec `-R` elle les reçoit. Relevez les écarts de paquets, erreurs et rejets aux deux extrémités pour chaque essai. Les acquittements TCP circulent en sens inverse, donc les deux compteurs d’octets évoluent.

**PC**

```bash
iperf3 -s
```

**ArmSoM**

```bash
ip -s link show dev eth0
iperf3 -c 192.0.2.10 -i 1 -t 30
ip -s link show dev eth0
iperf3 -c 192.0.2.10 -i 1 -t 30 -R
ip -s link show dev eth0
```

![Les flèches indiquent le sens des données utiles. La qualité du signal se mesure séparément.](/assets/fae-engineering-20261214/rockchip-gmac-iperf3-tx-rx-signal-quality-en.webp)

*Les flèches indiquent le sens des données utiles. La qualité du signal se mesure séparément.*

## Choisir la prochaine mesure

Si seule l’émission ralentit, essayez un câble éprouvé et inspectez charge CPU, files et réception du PC. Sur RGMII, TXC/TXD vont vers le PHY et RXC/RXD reviennent. Reproduisez le défaut avant les essais électriques du PHY.

Si les essais passent par eth1, zéro rejet sur `eth0` renseigne peu sur le port testé. Vérifiez dev pour l’interface et src pour l’adresse locale dans la sortie de la route.

**Un bon débit prouve-t-il la qualité du signal ?**

Il décrit la performance sous cette charge. La qualification exige vitesse, mode du PHY, montage et relevés adaptés.

## Documentation et articles associés

- Rockchip Developer Guide GMAC Ethernet SQ Test V1.0.0 · RK-KF-YF-130 · p. 4–5, 9–12
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 Documentation matérielle](https://docs.armsom.org/armsom-sige5)
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Documentation matérielle](https://docs.armsom.org/armsom-sige7)
- [Rockchip Linux GMAC : Guide complet de débogage PHY, adresse MAC, PTP et TX/RX](/fr/articles/063-rockchip-linux-gmac/)
- [ESnet · iperf3](https://software.es.net/iperf/invoking.html)
