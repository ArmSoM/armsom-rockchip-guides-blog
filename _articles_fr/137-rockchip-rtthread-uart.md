---
title: 'Rockchip RT-Thread UART: Ports série, tests termios et console'
description: 'Rockchip RT-Thread UART: Ports série, tests termios et console — V1.2.0, lts-v3.1.x / lts-v4.1.x'
excerpt: 'Rockchip RT-Thread UART: Ports série, tests termios et console'
translation_key: 137-rockchip-rtthread-uart
slug: 137-rockchip-rtthread-uart
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- Filetage RT
- UART
- termios
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RT-Thread UART: Ports série, tests termios et console

Texte technique complet de la version chinoise RK-KF-YF-90 V1.2.0, pages 5 à 7. La table de produit source dit tout, avec RT-Thread lts-v3.1.x/master et lts-v4.1.x/master; exemples de chemins utilisent des pics-piches de rockchip. -All , ne confirme pas le support de chaque panneau ArmSoM. Référence de la plate-forme: vérifier SoC/BSP, pins UART, tension, arbre d'horloge et console. Ce n'est pas un guide Linux de pilote série. Seule une source chinoise existe, sans chiffres autonomes; tous les codes sont conservés en quatre langues. Aucun test de série ou matériel n'a été exécuté.

> La configuration source sélectionne UART0 et UART2, tandis que list_device liste uart0–uart7. Ce sont des exemples distincts, ne pas prouver qu'une configuration crée chaque périphérique. La limite de 8M 4M/facultatif et la nécessité de tester au-dessus de 1,5M sont conservés; la source ne spécifie pas la limite exacte de 1,5M.

[ArmSoM Docs](https://docs.armsom.org/) · [RT-Thread](https://github.com/RT-Thread/rt-thread)

## 1. Caractéristiques UART Rockchip {#1-rockchip-uart-features}

UART (Récepteur/transmetteur universel asynchrone):

- Compatible avec 16550A.
- Certains ports prennent en charge le contrôle automatique du flux matériel, d'autres pas. Consultez la fiche technique.
- Modes de transfert Interrupt et DMA.
- Jusqu'à 4M baud; certains supportent 8M. Consultez la fiche technique.
- Certains puces supportent le matériel RS485 ; consultez la fiche technique.

## 2. Logiciels {#2-software}

### 2.1 Chemins de départ {#21-source-paths}

Cadre de série : serial.c est le pilote du périphérique ; posix_termios.c fournit une configuration similaire à Linux tty.

```text
components/drivers/include/drivers/serial.h
components/drivers/serial/serial.c 设备驱动
components/libc/termios/posix_termios.c 类似linux的tty配置
components/libc/termios/posix_termios.h
```

Couche d'adaptation du pilote sériel:

```text
bsp/rockchip-pisces/drivers/drv_uart.c
bsp/rockchip-pisces/drivers/drv_uart.h
```

Commandes de test série : les applications utilisateur peuvent suivre cet exemple de pilote.

```text
bsp/rockchip-common/tests/termios_test.c
```

### 2.2 Configuration {#22-configuration}

Activer la configuration de port série; /dev/uart0.9 les périphériques sont générés.

```text
RT-Thread rockchip RKxxxx drivers  --->
    [*] Enable UART
    [*]   Enable UART0
    [ ]   Enable UART1
    [*]   Enable UART2
    [ ]   Enable UART3
    [ ]   Enable UART4
    [ ]   Enable UART5
    [ ]   Enable UART6
    [ ]   Enable UART7
    [ ]   Enable UART8
    [ ]   Enable UART9
```

Lister les périphériques série générés avec:

```text
msh >list_device
device         type         ref count
------ -------------------- ----------
uart7  Character Device     0
uart6  Character Device     0
uart5  Character Device     0
uart4  Character Device     2
uart3  Character Device     0
uart2  Character Device     0
uart1  Character Device     0
uart0  Character Device     0
```

### 2.3 Essais de port en série {#23-serial-port-tests}

Activer le programme de test série & #160;:

```text
lts-v3.1.x:
RT-Thread Components  --->
    Device virtual file system  --->
        [*] Using device virtual file system
        -*- Using devfs for device objects
    POSIX layer and C standard library  --->
        [*] Enable termios feature

RT-Thread bsp test case  --->
    RT-Thread Common Test case  --->
        [*] Enable BSP Common TEST
            [*]   Enable BSP Common UART TEST

lts-v4.1.x:
RT-Thread Components  --->
    [*] DFS: device virtual file system  --->
        [*]   Using devfs for device objects
    C/C++ and POSIX layer  --->
        POSIX (Portable Operating System Interface) layer  --->
           [*] Enable POSIX file system and I/O
               [*]   Enable I/O Multiplexing select() <sys/select.h>
               [*]   Enable Terminal I/O <termios.h>

RT-Thread bsp test case  --->
    RT-Thread Common Test case  --->
        [*] Enable BSP Common TEST
            [*]   Enable BSP Common UART TEST
```

Testez les commandes de réception, d'envoi, de réception puis d'envoi et de retour en boucle externe :

```text
receive data:
termtest r /dev/uart4 115200
send data:
termtest s /dev/uart4 115200
receive then send:
termtest t /dev/uart4 115200
externel loopback:
termtest l /dev/uart4 115200
```

### 2.4 Soutien au taux de baudrier {#24-baud-rate-support}

La source indique que les taux inférieurs à 1,5 M sont supportés. Les taux supérieurs à 1,5 M nécessitent des tests réels car le support dépend de l'arborescence d'horloge CLK.

### 2.5 Configuration de la console {#25-console-configuration}

```text
RT-Thread Kernel  --->
    Kernel Device Object  --->
    [*] Using console for rt_kprintf
        (128) the buffer size for console log printf
        (uart2) the device name for console
```

{% endraw %}
