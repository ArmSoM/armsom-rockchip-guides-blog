---
title: Comment réserver un seul port Ethernet du Sige7 à l’envoi UDP ?
description: Gardez la liaison SSH sur le réseau de gestion. Avec SO_BINDTODEVICE sous Linux, imposez une interface au socket UDP, puis vérifiez les deux ports et la réception.
excerpt: Gardez la liaison SSH sur le réseau de gestion. Avec SO_BINDTODEVICE sous Linux, imposez une interface au socket UDP, puis vérifiez les deux ports et la réception.
translation_key: sige7-linux-udp-bind-to-device
slug: sige7-linux-udp-bind-to-device
lang: fr
date: '2026-12-21'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
tags:
- RK3588
- Ethernet
- Linux
- UDP
- SO_BINDTODEVICE
image: /assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp
social_image: /assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp
social_image_alt: Sur le Sige7, SSH passe par eth0. Le socket UDP lié à eth1 envoie les données de 192.0.2.10 vers le port 5005 de 192.0.2.20.
---

Sous Linux, appliquez **`SO_BINDTODEVICE`** au socket UDP, puis liez ce socket à l’adresse IPv4 locale de l’interface de données. Interrompez l’envoi si l’une de ces opérations échoue. Vous imposez ainsi un port à ce programme tout en conservant la route par défaut du réseau de gestion et la session SSH.

## Associer chaque interface à son connecteur

L’[ArmSoM Sige7](https://www.armsom.org/sige7) équipé du RK3588 possède deux ports 2,5 GbE. Un câble rejoint le réseau de gestion et l’autre relie directement la carte au PC d’acquisition. Supposons que SSH fonctionne et que le programme affiche un nombre d’octets envoyés, mais que le PC ne reçoive rien. Pour localiser le problème, comparez la route choisie par Linux, le port où apparaît le paquet et les données lues par le processus distant.

![Sur le Sige7, SSH passe par eth0. Le socket UDP lié à eth1 envoie les données de 192.0.2.10 vers le port 5005 de 192.0.2.20.](/assets/fae-engineering-20261221/sige7-linux-udp-bind-to-device-en.webp)

*Exemple de câblage sur un réseau de test isolé. Vérifiez les noms sur votre carte avant d’attribuer un rôle à chaque prise.*

Prévoyez Linux, iproute2, tcpdump et Python 3.8 ou ultérieur avec cette option de socket disponible. Dans cet exemple, `eth0` sert à la gestion. L’interface `eth1` porte déjà l’adresse `192.0.2.10/24` et le PC utilise `192.0.2.20/24`. Adaptez les noms et les adresses à votre installation. Vérifiez d’abord l’état des liens et les adresses sur la carte. À distance, laissez le câble de gestion branché.

```bash
ip -br link
ip -br -4 addr
ip route get 192.0.2.20
ip route get 192.0.2.20 from 192.0.2.10 oif eth1
```

La première recherche indique la route habituelle vers la destination. La seconde impose l’adresse source et l’interface de sortie. Vérifiez que le résultat contient `dev eth1`. En cas d’échec, contrôlez l’adresse, la longueur du préfixe et les règles de routage. Lier le socket ne crée aucune route. Même si les deux résultats coïncident, la liaison empêche un changement de route ultérieur de détourner silencieusement les données vers le réseau de gestion.

## Lancer le récepteur et observer les deux ports

Exécutez ce code sur le PC de réception. Il attend un unique datagramme pendant 30 secondes au maximum. Préparez les terminaux de la carte à l’avance et relancez le récepteur si le délai expire.

```bash
python3 - <<'PY'
import socket

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as rx:
    rx.bind(("192.0.2.20", 5005))
    rx.settimeout(30)
    data, peer = rx.recvfrom(2048)
    print(peer, data)
PY
```

Sur le Sige7, lancez chaque commande dans un terminal distinct. Les filtres ne retiennent que les paquets UDP destinés à l’adresse et au port de test. Arrêtez les deux captures avec `Ctrl+C` à la fin de l’essai.

```bash
sudo tcpdump -nni eth0 'udp and dst host 192.0.2.20 and dst port 5005'
sudo tcpdump -nni eth1 'udp and dst host 192.0.2.20 and dst port 5005'
```

## Interrompre l’envoi en cas d’erreur

Enregistrez ce script sous le nom `send.py` sur la carte. L’option de périphérique attend le nom de l’interface terminé par un octet nul. L’appel distinct à `bind()` fixe l’adresse locale. La valeur 0 laisse le noyau attribuer un port source temporaire. La seule adresse source ne suffit pas à imposer l’interface de sortie.

```python
import socket
import sys

if len(sys.argv) != 2:
    sys.exit("Usage: python3 send.py INTERFACE")

iface = sys.argv[1]
if not (1 <= len(iface) <= 15) or "\0" in iface:
    sys.exit("Invalid interface name")
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as tx:
    tx.setsockopt(socket.SOL_SOCKET, socket.SO_BINDTODEVICE,
                  iface.encode("ascii") + b"\0")
    tx.bind(("192.0.2.10", 0))
    sent = tx.sendto(b"sige7:001", ("192.0.2.20", 5005))
    print(iface, tx.getsockname(), sent)
```

Exécutez `python3 send.py eth1`. Comparez le port local affiché par l’émetteur au port source indiqué par le récepteur. Le message `sige7:001` contient neuf octets. Un retour de 9 indique que la pile réseau locale a accepté le datagramme. Confirmez sa livraison en retrouvant le même message en provenance de `192.0.2.10` sur le PC.

## Interpréter les observations

| Observation | Vérification suivante |
| --- | --- |
| Paquet visible uniquement sur le port de données, contenu et port source identiques sur le PC | Cet essai dans un sens est concluant. Testez séparément le retour si une réponse est nécessaire. |
| `ENODEV` ou `EADDRNOTAVAIL` | Vérifiez que l’interface et l’adresse locale existent dans l’espace de noms réseau de l’application. |
| `EPERM` ou `EACCES` | Repérez l’appel en échec et vérifiez les droits du service. Évitez toute reprise de l’envoi par la route par défaut. |
| Paquet visible en sortie, délai de réception dépassé | Capturez le trafic sur le PC et contrôlez le câble, le VLAN, le pare-feu et l’adresse d’écoute. |

Pour tester le traitement des erreurs, assurez-vous qu’aucune interface ne s’appelle `noif999`. Gardez les deux captures actives et lancez `python3 send.py noif999`. Le script doit échouer avant l’envoi. Aucun port ne doit montrer le paquet de test. Cette vérification repère les applications qui se contentent de journaliser l’erreur et transmettent quand même.

Dans un conteneur, lancez les recherches de route et l’émetteur dans le même espace de noms réseau. L’interface `eth1` du conteneur peut être virtuelle. Vérifiez aussi le port physique sur l’hôte.

## Documentation et lectures complémentaires

- Rockchip Ethernet FAQ · 20240108 · p. 2, section 1 · SO_BINDTODEVICE
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Documentation matérielle du Sige7](https://docs.armsom.org/armsom-sige7)
- [Mesurer les deux sens de transmission avec iperf3](/fr/articles/rockchip-gmac-iperf3-tx-rx-signal-quality/)
- Linux · [socket(7)](https://man7.org/linux/man-pages/man7/socket.7.html) · [ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html) · [send(2)](https://man7.org/linux/man-pages/man2/send.2.html)
- [Python 3 · socket](https://docs.python.org/3/library/socket.html)
