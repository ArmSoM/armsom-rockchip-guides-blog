---
title: L’UART reçoit mais TX reste inactif. Vérifier RTS, CTS et le contrôle de flux
description: Sur une Sige3, l’application remplit la file d’émission et TX reste inactif. Vérifiez si le périphérique autorise l’envoi.
excerpt: Sur une Sige3, l’application remplit la file d’émission et TX reste inactif. Vérifiez si le périphérique autorise l’envoi.
translation_key: rockchip-uart-tx-rts-cts-stall
slug: rockchip-uart-tx-rts-cts-stall
lang: fr
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige3
tags:
- UART
- RTS
- CTS
image: /assets/fae-engineering-20261218/rockchip-uart-tx-rts-cts-stall-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-uart-tx-rts-cts-stall-en.webp
social_image_alt: Les lignes de contrôle se croisent pour autoriser chaque émetteur.
---

## Suivre les signaux

Reliez TX au RX distant et CTS au RTS distant. Vérifiez le retour, la masse commune et les niveaux logiques. Un module à deux fils de données ne fournit pas CTS. Adaptez les deux extrémités au protocole. Évitez de relier une broche de contrôle à l’alimentation.

## Séparer câblage et activation

L’arbre de périphériques affecte RTS et CTS. L’application active `CRTSCTS` via termios. Remplacez `/dev/ttyS4` par un port libre de toute console. Consultez `stty` après initialisation. Un signe moins devant `crtscts` indique que le contrôle est désactivé.

```bash
dev=/dev/ttyS4
stty -F "$dev" -a
cat /proc/cmdline
cat /proc/tty/driver/serial
```

![Les lignes de contrôle se croisent pour autoriser chaque émetteur.](/assets/fae-engineering-20261218/rockchip-uart-tx-rts-cts-stall-en.webp)

*Les lignes de contrôle se croisent pour autoriser chaque émetteur.*

## Observer la reprise

Faites suspendre puis reprendre la réception par le périphérique. Enregistrez CTS et TX. Dans l’exemple, le niveau bas autorise l’envoi. Un octet en cours peut se terminer. Si TX reste inactif, vérifiez la file, le groupe de broches et le sens du convertisseur de niveau.

L’ouverture du port peut modifier les lignes de commande. Si l’une d’elles réinitialise le module, consultez les réglages dans l’application active sans ouvrir le port une seconde fois.

**Pourquoi le réglage change-t-il au redémarrage ?**

Le logiciel peut modifier termios à chaque ouverture. Relisez les paramètres après configuration. Vérifiez les noms du guide Linux 4.4 et 4.19 dans votre BSP.

## Documentation et articles associés

- Rockchip · UART Developer Guide V1.3.0 · RK-KF-YF-088 · p. 4, 7, 12–13
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 Documentation matérielle](https://docs.armsom.org/armsom-sige3)
- [Rockchip Linux UART: Ports série, console, DMA et contrôle de débit](/fr/articles/155-rockchip-linux-uart/)
- [Linux · CRTSCTS](https://man7.org/linux/man-pages/man3/termios.3.html)
