---
title: UART Rockchip à haut débit. Lecture partielle, retard ou débordement ?
description: Si une passerelle Forge1 lit une demi-trame, gardez aussi le bloc suivant. La longueur d’une seule lecture ne suffit pas à établir une perte.
excerpt: Si une passerelle Forge1 lit une demi-trame, gardez aussi le bloc suivant. La longueur d’une seule lecture ne suffit pas à établir une perte.
translation_key: rockchip-uart-rx-burst-loss
slug: rockchip-uart-rx-burst-loss
lang: fr
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Forge1
tags:
- UART
- 8N1
- FIFO
image: /assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp
social_image_alt: Deux lectures partielles restituent toute la séquence.
---

## Numéroter les trames

Sur un port libre, envoyez des trames avec numéro, longueur et somme de contrôle. Comparez le journal d’émission, la capture sur RX et les octets avant analyse. Conservez la fin incomplète et reconstituez les trames selon le protocole. Écartez tout autre lecteur du port.

## Estimer le volume pendant une pause

En 8N1, chaque octet occupe dix bits. À 1,5 Mbaud, une écriture bloquante de 20 ms laisse arriver environ 3 000 octets. Plusieurs files matérielles et logicielles les absorbent. Ce calcul seul ne dimensionne pas la FIFO. Les deux lectures de l’exemple livrent les cinq numéros.

```text
8N1         1 + 8 + 1 = 10 bit
115200      11520 B/s × 0.020 s = 230.4 B
1500000    150000 B/s × 0.020 s = 3000 B

TX          40  41  42  43  44
RX          40  41  42  43  44
read #1     40  41
read #2             42  43  44
```

![Deux lectures partielles restituent toute la séquence.](/assets/fae-engineering-20261218/rockchip-uart-rx-burst-loss-en.webp)

*Deux lectures partielles restituent toute la séquence.*

## Localiser la première rupture

Si la trame manque sur RX, examinez l’émetteur et la liaison. Si elle manque dans le journal brut, comparez les compteurs de débordement avant et après et recherchez un lecteur concurrent. Si le journal est complet, rejouez-le avec des découpages différents.

Si le pilote fournit des compteurs, sauvegardez `/proc/tty/driver/serial` avant et après. Comparez les variations de rx, oe et fe du port. Des champs absents ne prouvent pas que le test est sans erreur. Gardez les traces.

**Le débit réduit résout tout. Le tampon est-il trop petit ?**

La marge électrique change aussi. Rétablissez le débit, déportez les écritures disque et comparez les pertes et les plus longs intervalles de lecture.

## Documentation et articles associés

- Rockchip · UART FAQ V1.0.0 · RK-PC-YF-164 · p. 10–13
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 Documentation matérielle](https://docs.armsom.org/armsom-forge1)
- [FAQ UART Rockchip: Taux de baud, broches, interruptions, DMA et diagnostics de démarrage](/fr/articles/156-rockchip-uart-faq/)
- [Linux · termios(3)](https://man7.org/linux/man-pages/man3/termios.3.html)
