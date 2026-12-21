---
title: SPI sous Linux renvoie 0xFF au lieu de l’identifiant. Quand CS remonte-t-il ?
description: Un capteur relié à la Sige7 reçoit la bonne commande mais renvoie uniquement des bits à 1. La lecture d’un identifiant fixe aide à isoler le défaut.
excerpt: Un capteur relié à la Sige7 reçoit la bonne commande mais renvoie uniquement des bits à 1. La lecture d’un identifiant fixe aide à isoler le défaut.
translation_key: linux-spidev-register-read-cs-gap
slug: linux-spidev-register-read-cs-gap
lang: fr
date: '2026-12-18'
author: ArmSoM Editorial
category: interfaces
products:
- Sige7
- CM5
tags:
- SPI
- spidev
- CS
image: /assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp
social_image: /assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp
social_image_alt: CS reste actif entre la commande et la réponse.
---

## Tracer la séquence attendue

Prenons un capteur sélectionné à l’état bas qui reçoit un octet de commande et répond sur un octet, sans cycle d’attente. Déclenchez la capture de CS, SCLK, MOSI et MISO sur le front descendant de CS. Les 16 cycles doivent tenir dans un seul intervalle bas. Vérifiez les paramètres dans la fiche du capteur.

## Grouper les transferts

Le pilote spidev relâche CS entre `write()` et `read()`. Certains capteurs oublient alors la commande. La fonction suppose un descripteur ouvert, la bonne fréquence, le bon mode et des mots de huit bits. `SPI_IOC_MESSAGE(2)` regroupe les transferts avec `cs_change` à zéro.

```c
#include <linux/spi/spidev.h>
#include <stdint.h>
#include <sys/ioctl.h>

int read_id(int fd, uint8_t cmd, uint8_t *id)
{
    struct spi_ioc_transfer x[2] = {0};
    x[0].tx_buf = (uintptr_t)&cmd;
    x[0].len = 1;
    x[1].rx_buf = (uintptr_t)id;
    x[1].len = 1;
    int n = ioctl(fd, SPI_IOC_MESSAGE(2), x);
    return n == 2 ? 0 : -1;
}
```

![CS reste actif entre la commande et la réponse.](/assets/fae-engineering-20261218/linux-spidev-register-read-cs-gap-en.webp)

*CS reste actif entre la commande et la réponse.*

## Observer les cycles huit et neuf

Répétez à fréquence identique. Si l’impulsion disparaît et que l’identifiant est correct, conservez la trace. Si MISO reste haut, contrôlez alimentation, sélection et bit de lecture. Si le ralentissement aide, mesurez la marge autour du front d’échantillonnage.

Si le capteur exige huit cycles d’attente, intercalez le transfert de l’octet de remplissage prescrit et utilisez `SPI_IOC_MESSAGE(3)`. Prévoyez 24 cycles sous CS et contrôlez un retour de trois octets.

**Un retour de deux valide-t-il la réponse ?**

Il indique le nombre d’octets transférés. Comparez les bits fixes à la fiche technique après avoir masqué les bits de révision variables.

## Documentation et articles associés

- Rockchip · Linux SPI V3.8.0 · RK-KF-YF-020 · p. 6, 9–10, 18
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Documentation matérielle](https://docs.armsom.org/armsom-sige7)
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 Documentation matérielle](https://docs.armsom.org/armsom-cm5)
- [Guide de développement SPI Linux Rockchip: Master/Slave, Pilotes et Performance](/fr/articles/144-rockchip-linux-spi/)
- [Linux · SPI userspace API](https://docs.kernel.org/spi/spidev.html)
