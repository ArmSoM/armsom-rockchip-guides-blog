---
title: Pourquoi candump affiche-t-il des trames étendues avec le filtre 123 sur Sige3 ?
description: Comparez trois masques SocketCAN avec quatre trames CAN classique. Vérifiez le format conservé dans les journaux avant d’examiner l’émission sur RK3568.
excerpt: Comparez trois masques SocketCAN avec quatre trames CAN classique. Vérifiez le format conservé dans les journaux avant d’examiner l’émission sur RK3568.
translation_key: sige3-socketcan-standard-extended-id-filter
slug: sige3-socketcan-standard-extended-id-filter
lang: fr
date: '2026-12-26'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- RK3568B2
- Linux
- SocketCAN
- can-utils
- CAN
image: /assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp
social_image: /assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp
social_image_alt: Les quatre trames passent le filtre sur les 11 bits de poids faible. Les filtres stricts retiennent chacun une seule trame de données.
---

`candump can0,123:7FF` laisse passer `00000923#C3` car `7FF` compare uniquement les 11 bits de poids faible de l’identifiant. Pour retenir les trames de données standard d’ID `0x123`, utilisez `123:C00007FF`. Pour les trames de données étendues de même valeur, utilisez `00000123:DFFFFFFF`. Séparez ces flux avant de conclure à un changement de format pendant la transmission.

L’exercice prend pour exemple la carte [ArmSoM Sige3](https://www.armsom.org/sige3) (RK3568B2) sous Linux 6.1 avec SocketCAN, `vcan`, iproute2 et can-utils. Les quatre trames relèvent du CAN classique. L’essai virtuel fonctionne en local sans émetteur-récepteur ni port CAN physique activé.

## 1. Comment un état se retrouve sur une courbe de température

Imaginons une passerelle qui associe la trame standard `123#A1` à une température et la trame étendue `00000123#B2` à un état. Un export CSV qui regroupe les identifiants par valeur décimale place les deux messages dans le canal 291. Un changement d’état peut alors créer un pic de température fictif. Conservez séparément l’interface, la valeur de l’ID, son format, le drapeau RTR et les données.

Un filtre positif SocketCAN applique la règle `(received_can_id & mask) == (filter_id & mask)`. Le troisième message montre un autre cas. Comme `0x923 = 0x800 + 0x123`, on obtient `0x923 & 0x7FF = 0x123`. Même un identifiant de valeur différente passe le filtre. Celui-ci détermine les trames livrées à l’application sans les modifier.

![Les quatre trames passent le filtre sur les 11 bits de poids faible. Les filtres stricts retiennent chacun une seule trame de données.](/assets/fae-engineering-20261226/sige3-socketcan-standard-extended-id-filter-en.webp)

*Chaque colonne correspond à un filtre. La trame émise figure à gauche et l’identifiant du filtre en bas. A1 et B2 ont la même valeur d’identifiant dans deux formats différents.*

## 2. Comparer les résultats dans quatre terminaux

Commencez dans le terminal 4 avec un nom `vcan26` disponible. Ne poursuivez que si la création réussit et si la sortie indique le type `vcan` et le drapeau `UP`. Si le type est inconnu, vérifiez `CONFIG_CAN_VCAN` et `CONFIG_CAN_RAW`. Pour une compilation en modules, essayez `sudo modprobe vcan` et `sudo modprobe can_raw`. Gardez cet essai à l’écart de tout bus en service.

```bash
uname -r
sudo ip link add dev vcan26 type vcan &&
  sudo ip link set dev vcan26 up &&
  ip -details link show dev vcan26
```

**Exécutez une ligne par terminal dans les terminaux 1, 2 et 3.** Laissez tourner les trois captures. L’option `-L` affiche le journal dans le terminal avec les zéros initiaux. Si vous collez les trois lignes dans un seul terminal au premier plan, la première commande restera en attente.

```bash
candump -L vcan26,123:7FF
candump -L vcan26,123:C00007FF
candump -L vcan26,00000123:DFFFFFFF
```

Dans le terminal 4, envoyez cette séquence une seule fois. Un octet distinct identifie chaque trame de données. `R1` demande un octet dans une trame de requête qui ne transporte aucune donnée.

```bash
cansend vcan26 '123#A1'
cansend vcan26 '00000123#B2'
cansend vcan26 '00000923#C3'
cansend vcan26 '123#R1'
```

## 3. Pourquoi attendre 4, 1 et 1 trames

| Envoi | Terminaux en réception |
|---|---|
| `123#A1` | 1, 2 |
| `00000123#B2` | 1, 3 |
| `00000923#C3` | 1 |
| `123#R1` | 1 |

Le tableau donne les résultats calculés. `CAN_EFF_FLAG` (`0x80000000`) distingue le format étendu sur 29 bits du format standard sur 11 bits. `CAN_RTR_FLAG` (`0x40000000`) distingue les requêtes des trames de données. Ces deux bits donnent `0xC0000000`. Un OU bit à bit avec `0x7FF` ou `0x1FFFFFFF` produit les deux masques stricts. Le masque choisit les positions à comparer et l’ID du filtre fixe leur valeur attendue. Avec can-utils, trois chiffres hexadécimaux désignent le format standard et huit le format étendu. Supprimer les zéros initiaux change donc la commande.

Si le filtre standard accepte la requête, vérifiez le bit RTR du masque. Si le filtre étendu accepte C3, vérifiez que les 29 bits sont comparés. Si le premier terminal reçoit moins de quatre trames, lancez les trois captures dans le même espace de noms réseau avant de renvoyer la séquence. Arrêtez-les avec Ctrl+C et supprimez uniquement l’interface créée pour cet essai avec `sudo ip link del dev vcan26`.

## 4. Quand examiner l’émetteur RK3568

Le trafic virtuel ne traverse pas le contrôleur CAN de la carte. Si le symptôme apparaît uniquement sur le matériel, consultez la [documentation Sige3](https://docs.armsom.org/armsom-sige3) et le schéma de votre montage pour identifier le contrôleur, le multiplexage des broches et l’émetteur-récepteur. Un adaptateur USB CAN possède son propre contrôleur. La référence du SoC hôte ne suffit pas à lui appliquer un erratum du CAN intégré.

Sur un banc isolé, rassemblez trois traces d’un même envoi. Enregistrez le `can_id` brut et un numéro de séquence unique juste avant l’envoi par l’application. Sur un récepteur indépendant, capturez les trames avec `candump -L can0` sans filtre d’ID. Retrouvez la même séquence dans l’export métier. Remplacez `can0` par l’interface vérifiée sur chaque machine. L’écho local de l’émetteur ne prouve pas ce qui a traversé le bus.

```bash
ip -details -statistics link show dev can0
ethtool -i can0
ethtool -S can0
```

Comparez ces relevés sur l’émetteur avant et après l’essai. Le pilote Linux amont `rockchip_canfd` peut exposer `tx_extended_as_standard_errors`. Un passage de 7 à 9 sans remise à zéro correspond à deux détections supplémentaires du pilote. Le nombre de trames perdues par l’application reste inconnu. Si le BSP ne fournit pas le compteur, indiquez « indisponible ».

Si la capture du récepteur indique une trame étendue mais que l’export ne garde que `123`, corrigez d’abord l’export. Si la demande d’émission est étendue et que le récepteur indépendant voit le même numéro en format standard, vérifiez la révision du silicium, le pilote actif et l’applicabilité de l’erratum 6. Gardez les deux journaux bruts et cherchez une passerelle susceptible de reformater les trames. Le seul résultat d’un filtre large ne permet pas de diagnostiquer une panne matérielle.

## 5. Références et vérifications complémentaires

- Rockchip, *RK3568 CAN Errata Notice*, IC-EN-001, V2.0 (2023-08-26), p. 1–2, 4 et 11, section 6. La couverture porte Ver1.0. La version et la date suivent l’historique de la page 2. Voir la [discussion publique Linux](https://lists.infradead.org/pipermail/linux-rockchip/2024-September/050807.html) et les [statistiques du pilote](https://github.com/torvalds/linux/blob/master/drivers/net/can/rockchip/rockchip_canfd-ethtool.c).
- [Filtres SocketCAN](https://docs.kernel.org/networking/can.html) et [commandes can-utils](https://github.com/linux-can/can-utils).
- [Configuration CAN de Rockchip](/fr/articles/031-rockchip-can/) · [Écho local et réception distante](/fr/articles/socketcan-local-echo-peer-reception/) · [Interfaces de commande du RK3568](/fr/articles/rk3568-audio-control-interfaces-hardware/)
