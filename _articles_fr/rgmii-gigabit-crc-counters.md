---
title: "Le RK3568 négocie le gigabit en RGMII mais perd des paquets : où lire les erreurs CRC ?"
description: "Comparer les compteurs des deux extrémités et le sens du trafic avant de modifier les délais du MAC ou du PHY sur une carte RK3568."
excerpt: "Comparer les compteurs des deux extrémités et le sens du trafic avant de modifier les délais du MAC ou du PHY sur une carte RK3568."
translation_key: "rgmii-gigabit-crc-counters"
slug: "rgmii-gigabit-crc-counters"
lang: "fr"
date: "2026-12-08"
author: "ArmSoM"
category: "interfaces"
products: []
tags: ["RK3568", "RGMII", "Ethernet", "PHY"]
image: "/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp"
social_image: "/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp"
social_image_alt: "Chronogramme TXC/TXD du guide RGMII de Rockchip"
---

Un port Ethernet RK3568 peut afficher 1000 Mbit/s en duplex intégral alors que les gros transferts se bloquent. La négociation confirme l’accord entre le PHY et son partenaire sur le mode de liaison. Pour vérifier l’intégrité sous charge, mesurez les nouvelles erreurs comptées par chacun des récepteurs pendant le même transfert.

## Mesurer la variation sur un intervalle commun

Gardez le même partenaire sur le réseau de test. Identifiez l’interface avec `ip -br link` et remplacez `eth0` ci-dessous. Enregistrez les sorties avant et après le transfert d’un fichier connu ou votre essai de débit. Notez sens, durée, vitesse négociée et compteurs du port distant.

```bash
ethtool eth0
ip -s link show dev eth0
ethtool -S eth0 | grep -Ei 'crc|fcs|align|drop|miss|fifo'
```

Les noms et les compteurs disponibles dépendent du pilote. Si `rx_crc_errors` manque, le pilote ne l’expose pas sous ce nom. Conservez la sortie complète et consultez la définition du pilote. Un redémarrage ou une réinitialisation du pilote peut remettre les compteurs à zéro et invalider la différence. [Statistiques réseau de Linux](https://docs.kernel.org/networking/statistics.html)

## Choisir le prochain essai d’après le sens des erreurs

| Quel compteur augmente ? | Essai suivant |
| --- | --- |
| CRC en réception sur la carte | Essayer un câble court éprouvé et un autre port distant, en conservant le sens du trafic. |
| FCS en réception sur le port distant lorsque la carte émet | Conserver les compteurs distants et essayer une seconde carte sur le même port. |
| Pertes logicielles ou débordements de file avec CRC stables | Examiner la charge CPU, les files, les tampons et le trafic. |
| Erreurs uniquement en gigabit ou après échauffement | Reproduire à alimentation et câble constants, puis examiner les délais et l’intégrité du signal. |

## Identifier qui introduit le délai RGMII

![Chronogramme TXC/TXD du guide RGMII de Rockchip](/docs/rockchip-rgmii-delayline/assets/en-p11-figure1.webp)

Retracez les chemins d’horloge du MAC, du PHY et du circuit imprimé dans chaque sens. Vérifiez les broches de configuration et les registres du PHY, le paramètre Linux `phy-mode` et les délais du MAC Rockchip. Les variantes `rgmii-id`, `rgmii-rxid` et `rgmii-txid` confient au PHY des délais différents. Vérifiez l’implémentation du pilote installé. Conservez la configuration initiale et appliquez la procédure de mesure de la fenêtre de délai propre à la carte avant de répéter le trafic dans les mêmes conditions thermiques. [Documentation PHY du noyau Linux](https://docs.kernel.org/networking/phy.html) · [Exemple Rockchip de fenêtre de délai RGMII](/fr/articles/066-rockchip-rgmii-delayline/)
