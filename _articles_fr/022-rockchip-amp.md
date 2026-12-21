---
title: 'ArmSoM Rockchip AMP : Guide du développeur complet'
description: 'Guide AMP complet pour les plateformes ArmSoM RK3588 et RK3576 : Linux, RT-Thread, RK HAL, RPMsg, mémoire et configuration d''interruption.'
translation_key: 022-rockchip-amp
slug: 022-rockchip-amp
lang: fr
date: '2026-10-14'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products:
- Sige7
- AIM7
- Sige5
- CM5
- AIM5
tags:
- AMP
- RK3588
- RK3576
- Filetage RT
- RK HAL
- Message RPM
keywords: ArmSoM, Rockchip AMP, RK3588, RK3576, RT-Thread, RPMsg
excerpt: 'Guide AMP complet pour les plateformes ArmSoM RK3588 et RK3576 : Linux, RT-Thread, RK HAL, RPMsg, mémoire et configuration d''interruption.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# ArmSoM Rockchip AMP : Guide du développeur complet

<style>.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:24px auto}.article-content th{min-width:100px}.article-content h3,.article-content h4{overflow-wrap:anywhere}</style>

Ce guide prend en charge l'adaptation AMP sur les plateformes ArmSoM en utilisant les SoC Rockchip correspondants, y compris Sige7 / AIM7 (RK3588) et Sige5 / CM5 / AIM5 (RK3576). Utilisez les projets AMP SDK, U-Boot, noyau, arborescence de périphériques et RT-Thread / RK HAL correspondants. Adapter la configuration au schéma de la carte, à la disposition réelle du DDR et à la propriété périphérique. Les 11 chapitres sources, exemples de configuration, données de référence originales et illustrations sont conservés. Les figures de référence sont de Rockchip, pas des mesures faites sur ArmSoM.

Note éditoriale : le dernier fichier chinois constitue la base technique ; L'anglais est vérifié par rapport au document officiel de la même version. Les tableaux et l'indentation des codes ont été reconstitués. Les tableaux de prise en charge du RK3588 32/64 bits diffèrent entre la préface et la section 1.2.1 ; les deux valeurs d'origine restent. Confirmez la traduction de l'adresse MCU et la relation GPIO0 / GPIO1_IRQn par rapport au BSP/TRM réel. Les constantes matérielles n'ont pas été devinées. Voir [EDITORIAL-NOTES.md](/docs/rockchip-amp/EDITORIAL-NOTES.md) pour les corrections.

[Sige7](https://docs.armsom.org/armsom-sige7) · [Sige5](https://docs.armsom.org/armsom-sige5) · [CM5](https://docs.armsom.org/armsom-cm5) · [AIM7](https://docs.armsom.org/armsom-aim7) · [AIM5](https://docs.armsom.org/armsom-aim5)

### Guide du développeur Rockchip AMP {#rockchip-amp-developer-guide}

ID : RK-KF-YF-160

Version de sortie : V1.2.0

Préface

Aperçu

Ce document guide principalement les ingénieurs dans le développement de projets basés sur les systèmes Rockchip AMP (Asymétrique Multiprocessing).

Plateforme prise en charge

| Modèle de puce | Noyau du processeur | Linux | RTOS | Métal nu |
| --- | --- | --- | --- | --- |
| RK3588 | 4 x ARM Cortex-A76 | Noyau 5.10 | N/A | N/A |
| RK3588 | 4 x BRAS Cortex-A55 | Noyau 5.10 | RTT 3.1-32 RTT 4.1-64 | HAL-32 HAL-64 |
| RK3588 | 1 x BRAS Cortex-M0 | N/A | RTT 3.1 RTT 4.1 | HAL |
| RK3576 | 4 x BRAS Cortex-A72 | Noyau 6.1 | N/A | N/A |
| RK3576 | 4 x BRAS Cortex-A53 | Noyau 6.1 | RTT 4.1-32 | HAL-32 |
| RK3576 | 1 x BRAS Cortex-M0 | N/A | RTT 4.1 | HAL |
| RK3568 | 4 x BRAS Cortex-A55 | Amandes 4.19 Amandes 5.10 | RTT 3.1-32 | HAL-32 |
| RK3568 | 1 x RISC-V | N/A | RTT 3.1 | HAL |
| RK3562 | 4 x BRAS Cortex-A53 | Noyau 5.10 | RTT 4.1-32 | HAL-32 |
| RK3562 | 1 x BRAS Cortex-M0 | N/A | RTT 4.1 | HAL |
| RK3358 | 4 x ARM Cortex-A35 | N/A | RTT 3.1-32 | HAL-32 |
| RK3308 | 4 x ARM Cortex-A35 | Noyau 5.10 | RTT 3.1-32 RTT 4.1-32 | HAL-32 |

## 1. Chapitre 1 Systèmes hétérogéniques multi-cœurs {#1-chapter-1-heterogeneous-multi-core-systems}

### 1.1 Aperçu {#11-overview}

#### 1.1.1 Introduction aux systèmes multicœurs hétérogènes {#111-introduction-to-heterogeneous-multi-core-systems}

Les systèmes multicœurs hétérogènes sont des systèmes informatiques qui exploitent indépendamment différentes plates-formes sur différents cœurs de processeur au sein du même SoC. Ils prennent en charge à la fois SMP (Symmetric Multi-Processing) pour les systèmes multi-traitements symétriques et AMP (Asymétrique Multi-Processing) pour les systèmes multi-traitements asymétriques.

Dans les systèmes multicœurs hétérogènes, les deux systèmes des plates-formes traditionnelles sont fusionnés en un seul. Sur les plates-formes traditionnelles, les systèmes Linux et les systèmes temps réel sont généralement deux systèmes complètement distincts, nécessitant deux processeurs complets et deux ensembles de circuits périphériques. Cependant, dans les systèmes multicœurs hétérogènes, en allouant correctement les cœurs de processeur, les périphériques et autres ressources, la même puce SoC peut exécuter indépendamment à la fois Linux et les systèmes temps réel. Cela répond aux exigences en matière de fonctionnalités logicielles système riches et de périphériques matériels tout en répondant aux exigences en temps réel du système.

![Illustration originale de Rockchip AMP: 1.1.1 Introduction aux systèmes hétérogéniques multi-cœurs — 9](/docs/rockchip-amp/assets/en-p009-fig01.webp)

Les systèmes multicœurs hétérogènes prennent également en charge le fonctionnement indépendant et simultané de plusieurs systèmes en temps réel sur la même puce SoC.

![Illustration originale de l'AMP Rockchip: 1.1.1 Introduction aux systèmes multicœurs hétérogéniques — 10](/docs/rockchip-amp/assets/en-p010-fig01.webp)

De plus, les systèmes multicœurs hétérogènes prennent en charge le fonctionnement de la même puce SoC dans les deux modes SMP + AMP.

![Illustration originale de l'AMP Rockchip: 1.1.1 Introduction aux systèmes multicœurs hétérogéniques — 10](/docs/rockchip-amp/assets/en-p010-fig02.webp)

Lorsqu'ils sont appliqués à la conception de produits, les systèmes multicœurs hétérogènes offrent des avantages significatifs en termes de rentabilité et de taille du produit. Ils sont désormais largement utilisés dans des produits de divers secteurs tels que l’énergie, le contrôle industriel, l’électronique grand public et l’électronique automobile.

#### 1.1.2 Système multicœur hétérogène Rockchip {#112-rockchip-heterogeneous-multi-core-system}

Le système multicœur hétérogène Rockchip est une solution de système hétérogène multicœur à usage général fournie par Rockchip. Il s'appuie sur le système de multitraitement symétrique SMP existant en ajoutant la prise en charge des systèmes de multitraitement asymétriques AMP. Ce document présente principalement la solution AMP, qui comprend principalement la solution de démarrage AMP et la solution de communication AMP. Les principes de mise en œuvre détaillés sont référencés dans les sections pertinentes de ce document.

En termes de plate-forme d'exploitation, Linux propose un noyau Linux standard, RTOS fournit le RT-Thread open source et Bare-metal propose une bibliothèque de développement bare-metal basée sur la couche d'abstraction matérielle RK HAL. Dans le même temps, le système multicœur hétérogène Rockchip aide les clients à s'adapter eux-mêmes à davantage de plates-formes d'exploitation, par exemple en adaptant un RTOS spécifié basé sur la couche d'abstraction matérielle RK HAL.

![Illustration originale de Rockchip AMP: 1.1.2 Rockchip Système multicœur hétérogénique — 11](/docs/rockchip-amp/assets/en-p011-fig01.webp)

En termes de cœur de processeur, le système multicœur hétérogène Rockchip prend en charge chaque cœur de processeur ARM Cortex-A homogène du SoC pour fonctionner indépendamment. Il prend également en charge les cœurs de processeur ARM Cortex-M ou RISC-V hétérogènes dans le SoC pour fonctionner de manière indépendante. Grâce à une allocation raisonnable des ressources du cœur du processeur, le système hétérogène multicœur Rockchip attribue des tâches spécifiques au cœur du processeur le plus approprié pour le traitement, permettant ainsi au SoC d'afficher des performances et une efficacité énergétique supérieures.

![Illustration originale de Rockchip AMP: 1.1.2 Rockchip Système multicœur hétérogénique — 11](/docs/rockchip-amp/assets/en-p011-fig02.webp)

Actuellement, le système hétérogène multicœur Rockchip adopte principalement un schéma AMP non supervisé. Il n'utilise pas de gestion de virtualisation, ce qui permet d'obtenir une réponse aux interruptions plus rapide lors de l'exécution de systèmes en temps réel afin de répondre aux exigences strictes en temps réel des applications industrielles telles que l'alimentation et le contrôle industriel.

À l’avenir, Rockchip Multi-core Heterogeneous System proposera également la gestion de la virtualisation en option. Basé sur les frameworks RPMsg et RemoteProc, il supportera le standard OpenAMP. Pour les applications de l’industrie du contrôle industriel, il prendra en charge l’hyperviseur Jailhouse de type 1. Dans les SoC que Rockchip lancera ultérieurement, une prise en charge supplémentaire de l'isolation des ressources matérielles sera ajoutée pour améliorer la flexibilité et la fiabilité du système hétérogène multicœur Rockchip.

### 1.2 Prise en charge de la plateforme {#12-platform-support}

#### 1.2.1 RK3588 {#121-rk3588}

##### 1.2.1.1 Cœurs de processeur {#1211-processor-cores}

| Type de processeur | Cœurs de processeur |
| --- | --- |
| AP | 4 x ARM Cortex-A76 + 4 x ARM Cortex-A55 |
| MCU | 1 x BRAS Cortex-M0 |

##### 1.2.1.2 Prise en charge de la plate-forme d'exécution {#1212-running-platform-support}

| Cœurs de processeur | BRAS Cortex-A76 | BRAS Cortex-A55 | BRAS Cortex-M0 |
| --- | --- | --- | --- |
| Prise en charge de Linux | Noyau 5.10 | Noyau 5.10 | N/A |
| Prise en charge des RTOS | N/A | RT-Thread 3.1-32 RT-Thread 4.1-32 | RT-Thread 3.1 RT-Thread 4.1 |
| Prise en charge sans système d'exploitation | N/A | HAL-32 | HAL |

#### 1.2.2 RK3576 {#122-rk3576}

##### 1.2.2.1 Cœurs de processeur {#1221-processor-cores}

```text
Processor Cores
```

| Type de processeur | Cœurs de processeur |
| --- | --- |
| AP | 4 x ARM Cortex-A72 + 4 x ARM Cortex-A53 |
| MCU | 1 x BRAS Cortex-M0 |

```text
1 x ARM Cortex-M0
```

##### 1.2.2.2 Prise en charge de la plate-forme d'exécution {#1222-running-platform-support}

| Noyau du processeur | BRAS Cortex-A72 | BRAS Cortex-A53 | BRAS Cortex-M0 |
| --- | --- | --- | --- |
| Prise en charge de Linux | Noyau 6.1 | Noyau 6.1 | N/A |
| Prise en charge des RTOS | N/A | RTT 4.1-32 | RTT 4.1 |
| Prise en charge sans système d'exploitation | N/A | HAL-32 | HAL |

#### 1.2.3 RK3568 {#123-rk3568}

##### 1.2.3.1 Cœurs de processeur {#1231-processor-cores}

| Type de processeur | Configuration de base |
| --- | --- |
| AP | 4 x BRAS Cortex-A55 |
| MCU | 1 x RISC-V |

##### 1.2.3.2 Prise en charge de la plate-forme d'exploitation {#1232-operating-platform-support}

```text
Processor Cores
```

| Cœurs de processeur | BRAS Cortex-A55 | RISC-V |
| --- | --- | --- |
| Prise en charge de Linux | Amandes 4.19 Amandes 5.10 | N/A |
| Prise en charge des RTOS | RTT 3.1-32 | RTT 3.1 |
| Prise en charge sans système d'exploitation | HAL-32 | HAL |

#### 1.2.4 RK3562 {#124-rk3562}

##### 1.2.4.1 Cœurs de processeur {#1241-processor-cores}

```text
Processor Type
```

| Type de processeur | Cœurs de processeur |
| --- | --- |
| AP | 4 x BRAS Cortex-A53 |
| MCU | 1 x BRAS Cortex-M0 |

```text
MCU
```

##### 1.2.4.2 Plateformes d'exploitation prises en charge {#1242-supported-operating-platforms}

| Cœurs de processeur | BRAS Cortex-A53 | BRAS Cortex-M0 |
| --- | --- | --- |
| Prise en charge de Linux | Noyau 5.10 | N/A |
| Prise en charge des RTOS | RTT 4.1-32 | RTT 4.1 |
| Prise en charge sans système d'exploitation | HAL-32 | HAL |

#### 1.2.5 RK3358 {#125-rk3358}

##### 1.2.5.1 Cœur du processeur {#1251-processor-core}

| Type de processeur | Cœurs de processeur |
| --- | --- |
| AP | 4 x ARM Cortex-A35 |

##### 1.2.5.2 Prise en charge de la plate-forme d'exploitation {#1252-operating-platform-support}

| Cœurs de processeur | BRAS Cortex-A35 |
| --- | --- |
| Prise en charge de Linux | N/A |
| Prise en charge des RTOS | RTT 3.1-32 |
| Prise en charge sans système d'exploitation | HAL-32 |

#### 1.2.6 RK3308 {#126-rk3308}

##### 1.2.6.1 Cœurs de processeur {#1261-processor-cores}

| Type de processeur | Cœurs de processeur |
| --- | --- |
| AP | 4 x ARM Cortex-A35 |

##### 1.2.6.2 Plateformes d'exploitation prises en charge {#1262-supported-operating-platforms}

| Noyau du processeur | BRAS Cortex-A35 |
| --- | --- |
| Prise en charge de Linux | Noyau 5.10 |
| Prise en charge des RTOS | RTT 3.1-32 RTT 4.1-32 |
| Prise en charge sans système d'exploitation | HAL-32 |

### 1.3 Présentation du cas de produit {#13-product-case-introduction}

#### 1.3.1 Cas AP + AP : dispositif de protection du relais de puissance {#131-ap--ap-case-power-relay-protection-device}

Dans les dispositifs de protection de relais de puissance, il existe des exigences à la fois pour les capacités en temps réel du système, telles que la collecte et l'analyse de données en temps réel de diverses grandeurs électriques, et pour la réponse en temps réel aux signaux de commande de protection. Il existe également une demande pour la richesse du système, nécessitant l'utilisation de fonctions logicielles complexes et de périphériques matériels, tels que des périphériques d'affichage, des périphériques USB, des périphériques Ethernet, etc. En utilisant le système hétérogène multicœur de Rockchip, les deux systèmes de la plate-forme traditionnelle sont fusionnés en un seul, et une seule carte peut exécuter indépendamment le système Linux et le système en temps réel simultanément, réalisant ainsi toutes les fonctions susmentionnées.

![Illustration originale de l'AMP Rockchip: 1.3.1 AP + AP Case: Power Relay Protection Device — 15](/docs/rockchip-amp/assets/en-p015-fig01.webp)

De plus, grâce aux caractéristiques de haute performance de l'AP, lorsqu'il est utilisé pour des tâches de traitement système en temps réel, un fonctionnement plus efficace et une expérience de puissance de calcul plus forte peuvent également être obtenus.

#### 1.3.2 Boîtier AP + MCU : Robot Aspirateur {#132-ap--mcu-case-robot-vacuum-cleaner}

Pour les robots aspirateurs, il est nécessaire d'exploiter un système Linux et d'utiliser des périphériques complexes tels que le WiFi, la caméra et l'audio pour obtenir des fonctionnalités telles que la connectivité réseau, le stockage de cartes et le traitement d'algorithmes. De plus, un système en temps réel doit fonctionner avec des périphériques simples tels que PWM, SPI, UART, ADC et GPIO pour mettre en œuvre la perception environnementale, le contrôle de mouvement et la surveillance de l'état. En utilisant le système hétérogène multicœur Rockchip, les deux systèmes de la plate-forme traditionnelle sont fusionnés en un seul, éliminant ainsi le besoin d'un MCU externe et réalisant toutes les fonctions susmentionnées.

![Illustration originale de Rockchip AMP: 1.3.2 AP + boîtier MCU: Robot Vacuum Cleaner — 16](/docs/rockchip-amp/assets/en-p016-fig01.webp)

De plus, l'utilisation du MCU interne du SoC comme processeur ou coprocesseur temps réel permet également au système Linux d'obtenir une version de performances plus complète.

## 2. Chapitre 2 AMP SDK {#2-chapter-2-amp-sdk}

### 2.1 Structure du répertoire {#21-directory-structure}

La structure du code source du SDK AMP fourni par le système hétérogène multicœur de Rockchip est la suivante. Les parties marquées d'un * dans les commentaires sont les répertoires principaux du SDK AMP.

```text
.
├── app        # Linux system user interface example
├── buildroot  # Buildroot system compilation directory
├── debian     # Debian system compilation directory
├── device     # * AMP SDK compilation scripts and configuration files
├── docs       # * AMP SDK documentation
├── external   # Supplementary applications for Buildroot system
├── hal        # * Bare-metal system compilation directory
├── kernel-*   # * Compilation directories for different versions of the Linux Kernel
├── prebuilts  # * Pre-installed compilation toolchains
├── rkbin      # * Binary files used by the AMP SDK
├── rtos       # * RTOS system compilation directory
├── tools      # Tool set used by the AMP SDK
├── u-boot     # * U-Boot compilation directory
├── uefi       # UEFI compilation directory
└── yocto      # Yocto system compilation directory
```

### 2.2 Répertoire des appareils {#22-device-directory}

Le répertoire de périphériques contient les scripts de compilation et les configurations par défaut pour le SDK AMP. En prenant RK3562 comme exemple, les fichiers principaux incluent:

```text
device/rockchip
├── common
│   ├── build.sh                       # Common compilation script for AMP SDK
│   └── scripts
│       └── mk-amp.sh                  # Common compilation script for RTOS / Bare-metal
└── rk3562
    ├── amp.its                        # Firmware packaging configuration file for RTOS + Bare-metal
    ├── amp_linux.its                  # Firmware packaging configuration file for Linux +
RTOS / Bare-metal
    ├── amp_mcu.its                    # Firmware packaging configuration file for Linux +
RTOS / Bare-metal MCU
    └── rockchip_rk3562_xxx_defconfig  # Board-level compilation configuration file
```

Rubriques connexes :

Chapitre 3 Configuration de la compilation

### 2.3 Répertoire du noyau {#23-kernel-directory}

Le répertoire du noyau contient le code source du système Linux. Le SDK AMP fournit un noyau Linux standard.

L'état de prise en charge de chaque plateforme SOC est le suivant :

| SOC | Noyau 4.19 | Noyau 5.10 | Noyau 6.1 |
| --- | --- | --- | --- |
| RK3588 |  | ✔ |  |
| RK3576 |  |  | ✔ |
| RK3568 | ✔ | ✔ |  |
| RK3562 |  | ✔ |  |
| RK3308 |  | ✔ |  |

En prenant le RK3562 comme exemple, les fichiers principaux incluent:

```text
kernel
├── arch/arm64/boot/dts/rockchip
│   ├── rk3562-amp.dtsi                # AMP dtsi file
│   └── rk3562-xxx-amp.dts             # AMP dts board-level configuration file
├── drivers
│   ├── mailbox                        # Mailbox inter-core communication solution
│   ├── rpmsg                          # RPMsg inter-core communication solution
│   ├── soc/rockchip
│   │   └── rockchip_amp.c             # Resource partitioning, lifecycle management of the
slave core, etc.
└── include
```

Pour le mode de fonctionnement Linux + RTOS / Bare-metal, le cœur exécutant le système Linux doit faire office de cœur maître, responsable du partitionnement des ressources et de la gestion du cœur esclave (Remote Core) de l'ensemble du système hétérogène multicœur.

Rubriques associées :

Chapitre 3 Configuration de la compilation

Chapitre 4 Partitionnement des ressources

Chapitre 5 Solution de démarrage

Chapitre 6 Solution de communication

### 2.4 Répertoire HAL {#24-hal-directory}

Le répertoire hal contient le code source des systèmes Bare-metal. Le SDK AMP fournit une bibliothèque de développement sans système d'exploitation basée sur la couche d'abstraction matérielle RK HAL.

RK HAL est une couche d'abstraction matérielle basée sur ARM CMSIS (Cortex Microcontroller Software Interface Standard) pour les normes d'interface logicielle des microcontrôleurs. Les utilisateurs peuvent utiliser directement RK HAL pour le développement de systèmes Bare-metal, ou adapter RK HAL pour un RTOS spécifié.

L'état de prise en charge de chaque plateforme SOC est le suivant :

| SOC | AP HAL-32 | MCU HAL |
| --- | --- | --- |
| RK3588 | ✔ | ✔ |
| RK3576 | ✔ | ✔ |
| RK3568 | ✔ | ✔ |
| RK3562 | ✔ | ✔ |
| RK3358 | ✔ | N/A |
| RK3308 | ✔ | N/A |

En prenant RK3562 comme exemple, les fichiers principaux incluent:

```text
├── doc
│   └── Rockchip_User_Guide_HAL_CN.md    # RK HAL Development Documentation
├── lib
│   ├── bsp                              # Board Support Package
│   ├── CMSIS                            # ARM Microcontroller Software Interface Standard Library
│   ├── Core                             # MCU Related Files
│   ├── Core_A                           # AP 32-bit Related Files
│   ├── Core_A_64                        # AP 64-bit Related Files
│   ├── Device/RK3562
│   │   ├── Include
│   │   │   ├── rk3562.h                 # RK3562 Register Definition
│   │   │   ├── soc.h                    # RK3562 SOC Related Definition
│   │   │   └── system_rk3562.h
│   │   └── Source/Templates
│   │       ├── GCC                      # Using GCC Cross-Compilation Toolchain
│   │       │   ├── gcc_arm.ld           # Linker Script Example
│   │       │   ├── start_m0.S           # MCU Startup File
│   │       │   └── startup_rk3562.c     # AP Startup File
│   │       ├── mmu_rk3562.c             # AP MMU Map Configuration File
│   │       ├── system_rk3562.c
│   │       └── system_rk3562_mcu.c
│   ├── DSP                              # DSP Related Files
│   └── RISCV                            # RISC-V Related Files
│   └── hal
│       ├── inc                          # Module Driver Header Files
│       └── src                          # Module Driver Files
├── middleware                           # Bare-metal System Middleware
│   ├── benchmark                        # Performance Testing
│   ├── rpmsg-lite                       # RPMsg Inter-Processor Communication Solution
│   └── simple_console                   # Console
├── project                              # Bare-metal System Project Examples
│   ├── common
│   │   └── GCC
│   │       ├── Cortex-A.mk              # AP Common Compilation File
│   │       ├── Cortex-M.mk              # MCU Common Compilation File
│   │       └── riscv.mk                 # RISC-V Common Compilation File
│   ├── rk3562
│   │   ├── GCC
│   │   │   ├── build.sh                 # AP Compilation Script
│   │   │   ├── gcc_arm.ld.S             # AP Linker Script
│   │   │   └── Makefile                 # AP Compilation File
│   │   ├── Image
│   │   │   ├── amp.img                  # Packaged Bare-metal System Firmware
│   │   │   ├── amp.its                  # RTOS + Bare-metal Firmware Packaging Configuration File
│   │   │   ├── amp_linux.its            # Linux + RTOS / Bare-metal Firmware Packaging Configuration File
│   │   │   ├── halx.bin
│   │   │   ├── halx.elf
│   │   │   └── parameter.txt            # Partition Table Configuration File
│   │   ├── mkimage.sh                   # AP Firmware Packaging Script
│   │   └── src
│   │       ├── hal_conf.h               # RK HAL Configuration File
│   │       ├── main.c                   # Bare-metal System Example
│   │       └── test_demo.c              # Bare-metal System Module and Function Example
│   └── rk3562-mcu
│       ├── GCC
│       │   ├── gcc_bus_m0.ld            # MCU Linker Script
│       │   └── Makefile                 # MCU Compilation File
│       ├── Image
│       │   ├── amp.img                  # Packaged Bare-metal System Firmware
│       │   ├── amp_mcu.its              # Linux + RTOS / Bare-metal MCU Firmware Packaging Configuration File
│       │   ├── mcu.bin
│       │   ├── mcu.elf
│       │   └── parameter.txt            # Partition Table Configuration File
│       ├── mkimage.sh                   # MCU Firmware Packaging Script
│       └── src
│           ├── hal_conf.h               # RK HAL Configuration File
│           ├── main.c                   # Bare-metal System Example
│           └── test_demo.c              # Bare-metal System Module and Function Example
├── test                                 # Bare-metal System Module Test Files
└── tools                                # Bare-metal System Tool Set
```

Rubriques connexes :

Chapitre 3 Configuration de la compilation

Chapitre 4 Allocation des ressources

Chapitre 5 Solutions de démarrage

Chapitre 6 Solutions de communication

### 2.5 Répertoire RTOS {#25-rtos-directory}

Le répertoire rtos contient le code source du système RTOS. Le SDK AMP fournit le RT-Thread open source.

RT-Thread est un RTOS open source mature et stable développé indépendamment en Chine, avec la plus grande base installée du pays. La plateforme RT-Thread est une plateforme technique qui intègre un noyau de système d'exploitation en temps réel, des composants middleware et une communauté de développeurs open source. Vous pouvez visiter le centre de documentation RT-Thread pour consulter la documentation technique en ligne.

Le RT-Thread fourni dans le système hétérogène multicœur Rockchip est adapté sur la base de RK HAL. Les fichiers RK HAL se trouvent dans bsp/rockchip/common/hal/lib . Les fichiers du pilote de périphérique RTOS se trouvent dans bsp/rockchip/common/drivers .

L'état de prise en charge de chaque plateforme SOC est le suivant :

| SOC | AP RTT 3.1-32 | AP RTT 4.1-32 | AP RTT 4.1-64 | MCU RTT 3.1 | MCU RTT 4.1 |
| --- | --- | --- | --- | --- | --- |
| RK3588 | ✔ |  | ✔ | ✔ | ✔ |
| RK3576 |  |  | ✔ |  | ✔ |
| RK3568 | ✔ |  |  | ✔ |  |
| RK3562 |  | ✔ |  |  | ✔ |
| RK3358 | ✔ |  |  | N/A | N/A |
| RK3308 | ✔ | ✔ |  | N/A | N/A |

En prenant RK3562 comme exemple, les principaux fichiers de RT-Thread V4.1 incluent:

```text
├── applications                         # Common application files
├── bsp/rockchip                         # Board Support Package
│   ├── common                           # Common modules and feature-related files
│   │   ├── drivers                      # RTOS Device Driver files
│   │   ├── fwmgr                        # Firmware management related files
│   │   ├── hal                          # RK HAL files
│   │   └── test                         # Module and feature test files
│   ├── rk3562-32                        # RK3562 AP 32-bit
│   │   ├── applications                 # Application files
│   │   ├── board                        # Board configuration files
│   │   ├── driver                       # Driver files
│   │   ├── Image
│   │   │   ├── amp.img                  # Packaged RTOS / Bare-metal firmware
│   │   │   ├── amp.its                  # RTOS + Bare-metal firmware packaging configuration file
│   │   │   ├── amp_linux.its            # Linux + RTOS / Bare-metal firmware packaging configuration file
│   │   │   ├── rttx.bin
│   │   │   ├── rttx.elf
│   │   │   ├── parameter.txt            # Partition table configuration file
│   │   │   └── smp.its                  # RTOS SMP firmware packaging configuration file
│   │   ├── test                         # Test files
│   │   ├── build.sh                     # AP compilation script
│   │   ├── gcc_arm.ld.S                 # AP linking script
│   │   ├── hal_conf.h                   # RK HAL configuration file
│   │   ├── Kconfig
│   │   ├── mkimage.sh                   # AP firmware packaging script
│   │   ├── rtconfig.h
│   │   ├── rtconfig.py
│   │   ├── SConscript
│   │   └── SConstruct
│   ├── rk3562-mcu                       # RK3562 MCU
│   │   ├── applications                 # Application files
│   │   ├── board                        # Board configuration files
│   │   ├── driver                       # Driver files
│   │   ├── Image
│   │   │   ├── amp.img                  # Packaged RTOS system firmware
│   │   │   ├── amp_mcu.its              # Linux + RTOS / Bare-metal MCU firmware packaging configuration file
│   │   │   ├── mcu.bin
│   │   │   └── mcu.elf
│   │   ├── gcc_arm.ld.S                 # MCU linking script
│   │   ├── hal_conf.h                   # RK HAL configuration file
│   │   ├── Kconfig
│   │   ├── mkimage.sh                   # MCU firmware packaging script
│   │   ├── rtconfig.h
│   │   ├── rtconfig.py
│   │   ├── SConscript
│   │   └── SConstruct
│   └── tools                            # Toolset
├── components
├── examples
├── include
├── libcpu
├── src
├── third_party
└── tools
```

Rubriques connexes :

Chapitre 3 Configuration de la compilation

Chapitre 4 Allocation des ressources

Chapitre 5 Schéma de démarrage

Chapitre 6 Schéma de communication

### 2.6 Répertoire U-Boot {#26-u-boot-directory}

Le répertoire u-boot contient le code source U-Boot. Le SDK AMP nécessite l'ajout de rk-amp.config pour activer les configurations suivantes:

```text
CONFIG_AMP=y
CONFIG_ROCKCHIP_AMP=y
```

En prenant le RK3562 comme exemple, les principaux fichiers liés au SDK AMP comprennent :

```text
arch/arm/mach-rockchip/rk3562/rk3562.c   # SOC initialization file
drivers/cpu/rockchip_amp.c               # AMP startup solution
include/configs/rk3562_common.h          # Common chip configuration file
```

Rubriques associées :

Chapitre 3 Configuration de la compilation

Chapitre 5 Schéma de démarrage

### 2.7 Répertoire rkbin {#27-rkbin-directory}

Le répertoire rkbin contient les fichiers binaires utilisés par le SDK AMP et doit être utilisé conjointement avec le répertoire.

En prenant le RK3562 comme exemple, les principaux fichiers liés au SDK AMP comprennent :

```text
bin/rk35/rk3562_bl31_xxx.elf             # Common bl31 file
bin/rk35/rk3562_bl31_cpu3_xxx.elf        # bl31 file for pre-level running on CPU3
RKTRUST/RK3562TRUST.ini                  # Common configuration file
RKTRUST/RK3562TRUST_CPU3.ini             # Configuration file for pre-level running on CPU3
```

Rubriques connexes :

Chapitre 3 Configuration de la compilation

Chapitre 5 Solutions de démarrage

## 3. Chapitre 3 Configuration de compilation {#3-chapter-3-compilation-configuration}

### 3.1 Fichier de configuration {#31-configuration-file}

Avant de compiler le SDK AMP, veuillez d'abord sélectionner et modifier les fichiers de configuration pertinents.

#### 3.1.1 Fichier de configuration de compilation commune {#311-common-compilation-configuration-file}

Configuration de compilation AMP SDK : Informe principalement le script de compilation des emplacements du projet pour RTOS et Bare-metal, ainsi que des configurations spécifiques pour les projets d'accompagnement. La configuration par défaut pour AMP SDK est située à &lt;AMP_SDK&gt;/device/rockchip/.chip/rockchip_xxx_defconfig , avec les configurations suivantes:

```text
RK_AMP=y                                          # Support for AMP RTOS / Bare-metal
RK_AMP_ARCH="arm"                                 # 32-bit is used for RTOS / Bare-metal
                                                  # Use "arm64" for 64-bit
RK_AMP_HAL_TARGET="rk3562"                        # The project directory name corresponding to AP Bare-metal
RK_AMP_RTT_TARGET="rk3562-32"                     # The project directory name corresponding to AP RTOS
RK_AMP_MCU_HAL_TARGET="rk3562-mcu"                # The project directory name corresponding to MCU Bare-metal
RK_AMP_MCU_RTT_TARGET="rk3562-mcu"                # The project directory name corresponding to MCU RTOS
RK_AMP_CFG is not set                             # Auxiliary configuration file
RK_AMP_FIT_ITS="amp_linux.its"                    # Configuration file for AMP firmware packaging
RK_UBOOT_CFG_FRAGMENTS="rk-amp"                   # Add configuration file for AMP U-Boot config
RK_UBOOT_TRUST_INI is not set                     # Configuration file required when using a special rkbin
RK_PARAMETER="parameter.txt"                      # Partition table configuration file
```

Il est recommandé d'utiliser la méthode make menuconfig pour configurer le SDK AMP, car cette méthode peut organiser automatiquement les relations de dépendance entre les macros de compilation, empêchant ainsi la génération de configurations de compilation non valides.

![Illustration originale de Rockchip AMP: 3.1.1 Fichier de configuration de compilation commune — 25](/docs/rockchip-amp/assets/en-p025-fig01.webp)

#### 3.1.2 Fichier de configuration du packaging du micrologiciel AMP {#312-amp-firmware-packaging-configuration-file}

Les emballages firmware AMP utilisent le format FIT standard, qui est nativement pris en charge et fortement recommandé par U-Boot. En modifiant le fichier de configuration ITS, une variété de configurations peut être prise en charge pour chaque noyau de processeur AMP utilisant un RTOS ou Bare-metal. En prenant RK3562 comme exemple, RK3562 a trois schémas de configuration AMP par défaut:

amp_linux.its : Un schéma de déploiement hybride de Linux + RTOS / Bare-metal.

amp.its : Un schéma de déploiement hybride de RTOS + Bare-metal.

amp_mcu.its : Un schéma de déploiement hybride de Linux + MCU RTOS / Bare-metal.

##### 3.1.2.1 amp_linux.its {#3121-amp_linuxits}

Linux + RTOS / Bare-metal Hybrid Deployment Scheme. L'exemple suivant montre le RK3562 CPU3 fonctionnant indépendamment du RTOS, avec les autres cœurs de processeur fonctionnant sous Linux SMP.

```text
/dts-v1/;
/ {
    description = "FIT source file for Rockchip AMP";
    #address-cells = <1>;
    images {
        // amp3 node configures CPU3, other processor cores are similar.
        amp3 {
            description  = "RTOS core3";          // Firmware description information
            data         = /incbin/("rtt3.bin"); // Specifies the firmware location to be
packaged (with path)
            type         = "firmware";           // AP is set to firmware
            compression  = "none";               // Keep the default none
            arch         = "arm";                // Specifies the processor architecture
            cpu          = <0x3>;                // Specifies the processor's hardware ID
            thumb        = <0>;                  // Specifies the processor's instruction set
            hyp          = <0>;                  // Specifies whether the processor runs the Hypervisor
            load         = <0x01800000>;         // Specifies the firmware load and run address
            compile {                            // Configuration at compile time, automatically cleared after compilation
                size     = <0x00800000>;         // Running memory size
                sys      = "rtt";                // RTOS (rtt) or Bare-metal (hal)
                core     = "ap";                 // Processor core type: ap or mcu
                rtt_config   = "board/rk3562_evb1_lp4x/amp_defconfig";
            };
            udelay       = <10000>;              // Delay to start the next processor core
            hash {
                algo = "sha256";                 // Specifies the algorithm for firmware integrity check
            };
        };
    };
    share {                                           // Shared memory configuration at
compile time, automatically cleared after compilation
        shm_base         = <0x07800000>;          // Shared memory start address
        shm_size         = <0x00400000>;          // Shared memory size
        rpmsg_base       = <0x07c00000>;          // RPMsg shared memory start address
        rpmsg_size       = <0x00500000>;          // RPMsg shared memory size
    };
    configurations {
        default = "conf";
        conf {
            description = "Rockchip AMP images";
            rollback-index = <0x0>;
            loadables = "amp3";                   // Specifies the firmware to be loaded, as well as the loading and startup order
            signature {
                algo = "sha256,rsa2048";
                padding = "pss";
                key-name-hint = "dev";
                sign-images = "loadables";
            };
            /* - run linux on cpu0 * - it is brought up by amp(that run on U-Boot) * - it is boot entry depends on U-Boot */
            linux {                               // Supports Linux hybrid deployment
                description  = "linux-os";
                arch         = "arm64";
                cpu          = <0x000>;
                thumb        = <0>;
                hyp          = <0>;
                udelay       = <0>;
                // If the AMP firmware load location conflicts with the Linux Kernel load location, it needs to be adjusted
                load         = <0x2000000>;        // Linux Kernel load location
                load_c       = <0x4880000>;        // Compressed Linux Kernel load location
            };
        };
    };
};
```

##### 3.1.2.2 ampères {#3122-ampits}

RTOS + Bare-metal Hybrid Deployment Scheme. L'exemple suivant montre RK3562 CPU1 fonctionnant indépendamment RTOS, les autres cœurs de processeur exécutant trois instances Bare-metal indépendantes.

```text
/dts-v1/;
/ {
    description = "FIT source file for Rockchip AMPAK";
    #address-cells = <1>;
    images {
        amp0 {
            description  = "Bare-metal-core0";
            data         = /incbin/("rtt0.bin");
            type         = "firmware";
            compression  = "none";
            arch         = "arm";
            cpu          = <0x0>;
            thumb        = <0>;
            hyp          = <0>;
            load         = <0x02000000>;
            udelay       = <10000>;
            compile {
                size    = <0x00800000>;
                sys     = "hal";
            };
            hash {
                algo = "sha256";
            };
        };
        amp1 {
            description  = "RTOS-core1";
            data         = /incbin/("rtt1.bin");
            type         = "firmware";
            compression  = "none";
            arch         = "arm";
            cpu          = <0x1>;
            thumb        = <0>;
            hyp          = <0>;
            load         = <0x00800000>;
            udelay       = <10000>;
            compile {
                size    = <0x00800000>;
                sys     = "rtos";
            };
            hash {
                algo = "sha256";
            };
        };
        amp2 {
            description  = "Bare-metal-core2";
            data         = /incbin/("rtt2.bin");
            type         = "firmware";
            compression  = "none";
            arch         = "arm";
            cpu          = <0x2>;
            thumb        = <0>;
            hyp          = <0>;
            load         = <0x01000000>;
            udelay       = <10000>;
            compile {
                size    = <0x00800000>;
                sys     = "hal";
            };
            hash {
                algo = "sha256";
            };
        };
        amp3 {
            description  = "Bare-metal-core3";
            data         = /incbin/("rtt3.bin");
            type         = "firmware";
            compression  = "none";
            arch         = "arm";
            cpu          = <0x3>;
            thumb        = <0>;
            hyp          = <0>;
            load         = <0x01800000>;
            udelay       = <10000>;
            compile {
                size    = <0x00800000>;
                sys     = "hal";
            };
            hash {
                algo = "sha256";
            };
        };
    }
    share {
        shm_base         = <0x07800000>;
        shm_size         = <0x00400000>;
    };
    configurations {
        default = "conf";
        conf {
            description = "Rockchip AMPAK images";
            rollback-index = <0x0>;
            loadables = "amp0", "amp1", "amp2", "amp3";
            signature {
                algo = "sha256,rsa2048";
                padding = "pss";
                key-name-hint = "dev";
                sign-images = "loadables";
            };
        };
    };
};
```

##### 3.1.2.3 amp_mcu.it {#3123-amp_mcuits}

Linux + MCU RTOS / Bare-metal Hybrid Deployment Scheme. L'exemple suivant montre RK3562 AP exécutant Linux SMP, et MCU fonctionnant indépendamment Bare-metal AMP.

```text
/dts-v1/;
/ {
    description = "Rockchip AMP FIT Image";
    #address-cells = <1>;
    images {
        mcu {
            description  = "mcu";
            data         = /incbin/("./rtt.bin");
            type         = "standalone";          // MCU is set to standalone
            compression  = "none";
            arch         = "arm";
            load         = <0x08200000>;
            udelay       = <1000000>;
            compile {
                size     = <0x00800000>;
                sys      = "hal";
                core     = "mcu";                 // Processor core type: ap or mcu
            };
            hash {
                algo = "sha256";
            };
        };
    };
    share {
        shm_base         = <0x07800000>;
        shm_size         = <0x00400000>;
        rpmsg_base       = <0x07c00000>;
        rpmsg_size       = <0x00500000>;
    };
    configurations {
        default = "conf";
        conf {
            description = "Rockchip AMP images";
            rollback-index = <0x0>;
            loadables = "mcu";
            signature {
                algo = "sha256,rsa2048";
                padding = "pss";
                key-name-hint = "dev";
                sign-images = "loadables";
            };
        };
    };
};
```

Remarque : lors de l'utilisation du système hétérogène multicœur de Rockchip, il est nécessaire de planifier raisonnablement la mémoire d'exécution et la mémoire partagée pour éviter les conflits.

Rubriques connexes :

Chapitre 4 Allocation des ressources

#### 3.1.3 Fichier de configuration auxiliaire {#313-auxiliary-configuration-file}

Certaines plateformes SoC nécessitent l'utilisation supplémentaire du fichier de configuration auxiliaire &lt;AMP_SDK&gt;device/rockchip/.chip/RK_AMP_CFG$. Les paramètres du fichier de configuration auxiliaire sont directement exportés vers les variables d'environnement pour faciliter la compilation.

Par exemple, dans RK3308, pour utiliser la fonction partagée LOG, la configuration suivante doit être ajoutée :

```text
## Chapter-3 RTT config
## Chapter-3 Share Memory config
RTT_SHLOG0_SIZE=0x00001000
RTT_SHLOG1_SIZE=0x00001000
RTT_SHLOG2_SIZE=0x00001000
RTT_SHLOG3_SIZE=0x00001000
## Chapter-3 HAL config
## Chapter-3 Share Memory config same as RTT
SHLOG0_SIZE=$RTT_SHLOG0_SIZE
SHLOG1_SIZE=$RTT_SHLOG1_SIZE
SHLOG2_SIZE=$RTT_SHLOG2_SIZE
SHLOG3_SIZE=$RTT_SHLOG3_SIZE
```

#### 3.1.4 Fichier de configuration de la table de partition {#314-partition-table-configuration-file}

Au cours du processus de développement, il est nécessaire d'ajuster la configuration de la table de partition en fonction de la capacité réelle du support de stockage utilisé et de la taille du firmware AMP.

Modifier manuellement le fichier de configuration de la table de partition parameter.txt. Le fichier de configuration de la table de partition est situé à : &lt;AMP_SDK&gt;/device/rockchip/.chip/$RK_PARAMETER . Le format pour ajouter une partition est size@start(part_name), l'unité étant secteur (512 Bytes). Par exemple, pour ajouter une partition 2M ampli :

```text
CMDLINE:
mtdparts=:0x00002000@0x00004000(uboot),0x00002000@0x00006000(misc),0x00020000@0x00008000(boot),0x00001000@0x00028000(amp),0x00040000@0x00029000(recovery),0x00010000@0x00069000(backup),0x01c00000@0x00079000(rootfs),0x00040000@0x01c79000(oem),-@0x01cb9000(userdata:grow)
```

Utilisez le script pour insérer la nouvelle partition amp :

```text
./build.sh list-parts
==========================================
          Partition table
==========================================
1:        uboot at 0x00004000 size=0x00002000(4M)
2:         misc at 0x00006000 size=0x00002000(4M)
3:         boot at 0x00008000 size=0x00020000(64M)
4:     recovery at 0x00028000 size=0x00040000(128M)
5:       backup at 0x00068000 size=0x00010000(32M)
6:       rootfs at 0x00078000 size=0x01c00000(14G)
7:          oem at 0x01c78000 size=0x00040000(128M)
8:     userdata at 0x01cb8000 size=-(grow)
./build.sh insert-part:4:amp:2M
./build.sh list-parts
==========================================
          Partition table
==========================================
1:        uboot at 0x00004000 size=0x00002000(4M)
2:         misc at 0x00006000 size=0x00002000(4M)
3:         boot at 0x00008000 size=0x00020000(64M)
4:          amp at 0x00028000 size=0x00001000(2M)
5:     recovery at 0x00029000 size=0x00040000(128M)
6:       backup at 0x00069000 size=0x00010000(32M)
7:       rootfs at 0x00079000 size=0x01c00000(14G)
8:          oem at 0x01c79000 size=0x00040000(128M)
9:     userdata at 0x01cb9000 size=-(grow)
```

### 3.2 Commandes de compilation {#32-compilation-commands}

#### 3.2.1 Commande de compilation commune {#321-common-compilation-command}

La commande de compilation courante pour le SDK AMP est la suivante, prenant en charge les fonctions de compilation et d'empaquetage en un clic :

```text
./build.sh chip         # Select the SoC platform
./build.sh lunch        # Select the default configuration file
./build.sh              # One-click compilation and packaging
./build.sh uboot        # Compile U-Boot separately
./build.sh kernel       # Compile the Linux Kernel separately
./build.sh amp          # Compile RTOS / Bare-metal separately
./build.sh cleanall     # Clean all
./build.sh help         # Get help
```

./build.sh amp lira le fichier de configuration de l'empaquetage du micrologiciel AMP et terminera automatiquement la compilation et l'empaquetage de amp.img .

#### 3.2.2 Commandes de compilation individuelles {#322-individual-compilation-commands}

Des commandes de compilation individuelles pour différents composants peuvent être obtenues à partir du build_info.txt dans le firmware de base qui vient avec le SDK AMP.

##### 3.2.2.1 Commandes de compilation du noyau Linux {#3221-linux-kernel-compilation-commands}

Lors de la compilation du noyau Linux en tant que composant autonome, en prenant le RK3562 AP comme exemple, les commandes de référence sont les suivantes:

```text
cd <AMP_SDK>/kernel
export ARCH=arm64                              # Specify the architecture of the processor
export CROSS_COMPILE="path to compiler"        # Specify the cross-compilation toolchain
## Chapter-3 For example:
export CROSS_COMPILE=../prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-
make rockchip_linux_defconfig                  # Specify the compilation configuration
make rk3562-evb1-lp4x-v10-linux-amp.img -j8    # Compile the specified dts board-level configuration
```

##### 3.2.2.2 Commande de compilation RT-Thread {#3222-rt-thread-compilation-command}

Lors de la compilation du RT-Thread en tant que composant autonome, en prenant le RK3562 AP comme exemple, la commande de référence est la suivante:

```text
cd <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/
./build.sh <cpu_id 0~3 or all>
./mkimage.sh
scons -j8
scons -c
```

##### 3.2.2.3 Commande de compilation RK HAL {#3223-rk-hal-compilation-command}

Lors de la compilation du RK HAL en tant que composant autonome, en prenant le RK3562 AP comme exemple, la commande de référence est la suivante:

```text
cd <AMP_SDK>/hal/project/rk3562/GCC
./build.sh <cpu_id 0~3 or all>
cd ..
./mkimage.sh
make -j8
make clean
```

##### 3.2.2.4 Commande de compilation U-Boot {#3224-u-boot-compilation-command}

Lors de la compilation d'U-Boot en tant que composant autonome, en prenant RK3562 comme exemple, la commande de référence est la suivante:

```text
cd <AMP_SDK>/u-boot/
make rk3562_defconfig rk-amp.config
./make.sh
```

Si une rkbin spéciale est requise, par exemple, une rkbin qui fonctionne sur CPU3 dans l'étape précédente, la commande de référence est la suivante:

```text
cd <AMP_SDK>/u-boot/
make rk3562_defconfig rk-amp.config
./make.sh ../rkbin/RKTRUST/RK3562TRUST_CPU3.ini
```

Rubriques connexes :

Chapitre 5 Solutions de démarrage

## 4. Chapitre 4 Affectation des ressources {#4-chapter-4-resource-allocation}

### 4.1 Architecture du système {#41-system-architecture}

#### 4.1.1 Architecture du système AP + AP {#411-ap--ap-system-architecture}

Dans le système hétérogène multicœur Rockchip, l'architecture système AP + AP est divisée en deux types : Linux + RTOS / Bare-metal et RTOS + Bare-metal. Dans l'architecture système Linux + RTOS / Bare-metal, le cœur du processeur exécutant Linux fait office de Master Core. Le cœur du processeur exécutant RTOS/Bare-metal fait office de cœur distant. Dans l'architecture système RTOS + Bare-metal, le premier cœur de processeur à démarrer fait office de Master Core. D'autres cœurs de processeur font office de Remote Core. Le noyau maître est responsable de la division et de la gestion des ressources partagées dans l'ensemble du système hétérogène multicœur et exécute le programme de service de la station principale.

![Illustration originale de la puce de roche AMP: 4.1.1 AP + AP Architecture système — 34](/docs/rockchip-amp/assets/en-p034-fig01.webp)

![Illustration originale de la puce de roche AMP: 4.1.1 AP + AP Architecture système — 35](/docs/rockchip-amp/assets/en-p035-fig01.webp)

#### 4.1.2 Architecture du système AP + MCU {#412-ap--mcu-system-architecture}

Dans le système hétérogène multicœur Rockchip, l'architecture système AP + MCU est Linux + MCU RTOS / Bare-metal. Le cœur du processeur AP exécutant Linux sert de cœur maître. Le cœur du processeur MCU exécutant RTOS/Bare-metal sert de cœur distant. Le cœur maître est responsable de l'allocation et de la gestion des ressources partagées dans l'ensemble du système hétérogène multicœur et exécute le programme de service de la station maître.

![Illustration originale de la puce de roche AMP: 4.1.2 AP + Architecture système MCU — 36](/docs/rockchip-amp/assets/en-p036-fig01.webp)

### 4.2 Configuration des ressources du noyau Linux {#42-resource-configuration-of-the-linux-kernel}

#### 4.2.1 Fichiers de configuration du noyau Linux {#421-linux-kernel-configuration-files}

##### 4.2.1.1 Fichiers associés au DTS {#4211-dts-related-files}

La configuration des ressources du noyau Linux est dans les fichiers DTS. Les fichiers DTS pour le système hétérogène multi-core Rockchip sont nommés rkxxxx-evbxxxxx-amp.dts et incluent rkxxxx-amp.dtsi , par exemple:

```text
arch/arm64/boot/dts/rockchip/rk3562-amp.dtsi
arch/arm64/boot/dts/rockchip/rk3562-evb1-lp4x-v10-linux-amp.dts
```

rk3562-amp.dtsi est utilisé par le noyau Linux pour gérer de manière centralisée les ressources partagées du système hétérogène multicœur.

```text
/ {
        rockchip_amp: rockchip-amp {
                compatible = "rockchip,amp";
                /* Clock resources used by AMP */
                clocks = <&cru FCLK_BUS_CM0_CORE>, <&cru CLK_BUS_CM0_RTC>,
                        <&cru PCLK_MAILBOX>, <&cru PCLK_INTC>,
                        <&cru SCLK_UART7>, <&cru PCLK_UART7>,
                        <&cru PCLK_TIMER>, <&cru CLK_TIMER4>, <&cru CLK_TIMER5>;
                /* Pin resources used by AMP */
                pinctrl-names = "default";
                pinctrl-0 = <&uart7m1_xfer>;
                /* Interrupt resources used by AMP */
                amp-cpu-aff-maskbits = /bits/ 64 <0x0 0x1 0x1 0x2 0x2 0x4 0x3 0x8>;
                amp-irqs = /bits/ 64 <GIC_AMP_IRQ_CFG_ROUTE(147, 0xd0, CPU_GET_AFFINITY(3, 0))>;
                status = "okay";
        };
};
```

##### 4.2.1.2 Fichiers associés au pilote AMP {#4212-amp-driver-related-files}

Fichiers liés au pilote AMP: &lt;AMP_SDK&gt;/kernel/drivers/soc/rockchip/rockchip_amp.c

```text
// ...
// Centralized management of AMP's interrupt resources, called by the GIC driver
static void amp_gic_get_irqs_config(struct device_node *np, struct amp_gic_ctrl_s *amp_ctrl)
{
    // ....
}
static int rockchip_amp_probe(struct platform_device *pdev)
{
    // ...
    // Centralized management of AMP's clock resources
    rkamp_dev->num_clks = devm_clk_bulk_get_all(&pdev->dev, &rkamp_dev->clks);
    // Centralized management of AMP's power supply resources
    rkamp_dev->num_pds =
        of_count_phandle_with_args(pdev->dev.of_node, "power-domains",
                                   "#power-domain-cells");
    // Centralized management of AMP's core resources, lifecycle management of the core, such as open, close, restart, etc.
    cpus_node = of_get_child_by_name(pdev->dev.of_node, "amp-cpus");
    // ...
}
// Pin resources, processed by the pinctrl driver before calling rockchip_amp_probe.
static const struct of_device_id rockchip_amp_match[] = {
    { .compatible = "rockchip,amp" }, // Corresponds to the property in the DTS file
    // ...
};
```

#### 4.2.2 Configuration des cœurs Linux {#422-linux-cores-configuration}

Le nœud Core en cours d'exécution HAL/RTOS doit être protégé, de sorte que le noeud pertinent doit être supprimé dans DTS. Le noyau de chaque plate-forme a été défini dans 'rkxxxx.dtsi'. Il suffit donc d'inclure le DTSI configuré dans le DTS de AMP et de supprimer les cœurs que vous devez utiliser, par exemple, en utilisant le Core3 de RK3588 pour A55 comme HAL/RTOS:

```text
/ {
    model = "Rockchip RK3588 EVB1 LP4 V10 Board";
    compatible = "rockchip,rk3588-evb1-lp4-v10", "rockchip,rk3588";
    cpus {
        cpu-map {
            cluster0 {
                /delete-node/ core3;
            };
        };
    };
    reserved-memory {
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        amp_reserved: amp@800000 {
            reg = <0x0 0x00800000 0x0 0x01800000>;
            no-map;
        };
    };
};
&arm_pmu {
    interrupt-affinity = <&cpu_l0>, <&cpu_l1>, <&cpu_l2>,
                 <&cpu_b0>, <&cpu_b1>, <&cpu_b2>, <&cpu_b3>;
};
/delete-node/ &cpu_l3;
```

Utilisez le Core3 de RK3588 pour A76 comme HAL/RTOS:

```text
/ {
    model = "Rockchip RK3588 EVB1 LP4 V10 Board";
    compatible = "rockchip,rk3588-evb1-lp4-v10", "rockchip,rk3588";
    cpus {
        cpu-map {
            cluster2 {
                /delete-node/ core1;
            };
        };
    };
    reserved-memory {
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        amp_reserved: amp@800000 {
            reg = <0x0 0x00800000 0x0 0x01800000>;
            no-map;
        };
    };
};
&arm_pmu {
    interrupt-affinity = <&cpu_l0>, <&cpu_l1>, <&cpu_l2>, <&cpu_l3>,
                 <&cpu_b0>, <&cpu_b1>, <&cpu_b2>;
};
/delete-node/ &cpu_b3;
```

#### 4.2.3 Ressources mémoire du noyau Linux {#423-linux-kernel-memory-resources}

##### 4.2.3.1 Exécution de la configuration de la mémoire {#4231-running-memory-configuration}

La DRAM est la mémoire de fonctionnement privée du système. Le noyau Linux utilise par défaut toutes les ressources DDR comme DRAM. Par conséquent, dans un système hétérogène multicœur, il est nécessaire de réserver l'espace de la DRAM des autres systèmes sur le DTS du noyau Linux.

Prendre RK3562 comme exemple:

```text
/ {
    reserved-memory {
        /* rk3588-amp.dtsi */
        /* MCU address */
        mcu_reserved: mcu@8200000 {
            reg = <0x0 0x8200000 0x0 0x100000>;
            no-map;
        };
        /* rk3588-evb1-lp4-v10-linux-amp.dts */
        /* AP address */
        amp_reserved: amp@800000 {
            reg = <0x0 0x01800000 0x0 0x00800000>;
            no-map;
        };
    };
};
```

##### 4.2.3.2 Configuration de la mémoire partagée {#4232-share-memory-configuration}

La mémoire partagée sert d'espace d'échange d'informations entre plusieurs systèmes. Le noyau Linux, par défaut, utilise toutes les ressources DDR comme DRAM. Par conséquent, dans un système hétérogène multicœur, il est nécessaire de réserver la mémoire partagée sur le noyau Linux DTS.

L'opération de configuration de réservation est cohérente avec la configuration DRAM du noyau Linux, tant que les noms sont différents.

Prendre RK3562 comme exemple:

```text
/ {
    reserved-memory {
        /* rk3588-amp.dtsi */
        rpmsg_reserved: rpmsg@7c00000 {
            reg = <0x0 0x07c00000 0x0 0x400000>;
            no-map;
        };
    };
};
```

#### 4.2.4 Ressources périphériques du noyau Linux {#424-peripheral-resources-of-the-linux-kernel}

Le noyau Linux, par défaut, définit toutes les ressources SoC dans la Device Tree Source (DTS). Par conséquent, lorsque AMP doit utiliser des ressources périphériques en dehors du noyau Linux, il est nécessaire de désactiver les modules correspondants dans le DTS pour allouer des ressources aux autres systèmes utilisés par AMP.

L'exemple suivant montre comment transférer la ressource I2C1 du noyau Linux au système d'exploitation en temps réel (RTOS) pour utilisation sur le RK3562 EVB1 :

Tout d’abord, localisez la définition de I2C1 dans rk3562.dtsi .

```text
i2c1: i2c@ffa00000 {                                                 /* Module Name */
        compatible = "rockchip,rk3562-i2c", "rockchip,rk3399-i2c";
        reg = <0x0 0xffa00000 0x0 0x1000>;
        clocks = <&cru CLK_I2C1>, <&cru PCLK_I2C1>;                  /* Clock References */
        clock-names = "i2c", "pclk";
        interrupts = <GIC_SPI 13 IRQ_TYPE_LEVEL_HIGH>;               /* Interrupt Reference */
        pinctrl-names = "default";
        pinctrl-0 = <&i2c1m0_xfer>;                                  /* Pin Reference */
        #address-cells = <1>;
        #size-cells = <0>;
        status = "disabled";
};
```

À partir du DTS, la configuration des ressources pour I2C1 indique qu'I2C1 nécessite :

Interrompre les ressources

Épingler les ressources

Ressources d'horloge

Tout d'abord, désactivez les ressources I2C1 dans le DTS :

```text
&i2c1 {
       status = "disabled";
};
```

##### 4.2.4.1 Configuration des interruptions {#4241-interrupt-configuration}

Ajoutez la ressource d'interruption de I2C1 au nœud amp-irqs de rockchip-amp :

```text
/ {
        rockchip_amp: rockchip-amp {
                compatible = "rockchip,amp";
                // ......
                /* Interrupt resources used by AMP */
-               amp-irqs = /bits/ 64 <GIC_AMP_IRQ_CFG_ROUTE(147, 0xd0, CPU_GET_AFFINITY(3, 0))>;
+               amp-irqs = /bits/ 64 <GIC_AMP_IRQ_CFG_ROUTE(147, 0xd0, CPU_GET_AFFINITY(3, 0))
+                                     GIC_AMP_IRQ_CFG_ROUTE(45, 0xd0, CPU_GET_AFFINITY(3, 0))>;
                                      // Add I2C1: 45 = I2C1 interrupt 13 + fixed offset 32
                // ......
        };
};
```

Remarque : Le numéro d'interruption du module et le numéro d'interruption référencé par amp-irqs ont un décalage fixe de 32.

##### 4.2.4.2 Configuration des broches {#4242-pin-configuration}

Ajoutez les ressources de broche I2C1 au nœud rockchip-amp :

```text
/ {
        rockchip_amp: rockchip-amp {
                compatible = "rockchip,amp";
                // ......
                /* Pin resources used by AMP */
                pinctrl-names = "default";
-               pinctrl-0 = <&uart7m1_xfer>;
+               pinctrl-0 = <&uart7m1_xfer>, <&i2c1m0_xfer>;
                // ......
        };
};
```

Remarque : Le module peut utiliser plusieurs ensembles de ressources de broches ; sélectionnez le groupe qui est réellement utilisé pour l'ajout.

##### 4.2.4.3 Configuration de l'horloge {#4243-clock-configuration}

Ajoutez les ressources d'horloge I2C1 au nœud rockchip-amp :

```text
/ {
        rockchip_amp: rockchip-amp {
                compatible = "rockchip,amp";
                // ......
                /* Clock resources used by AMP */
                clocks = <&cru FCLK_BUS_CM0_CORE>, <&cru CLK_BUS_CM0_RTC>,
                        <&cru PCLK_MAILBOX>, <&cru PCLK_INTC>,
                        <&cru SCLK_UART7>, <&cru PCLK_UART7>,
-                       <&cru PCLK_TIMER>, <&cru CLK_TIMER4>, <&cru CLK_TIMER5>;
+                       <&cru PCLK_TIMER>, <&cru CLK_TIMER4>, <&cru CLK_TIMER5>,
+                       <&cru CLK_I2C1>, <&cru PCLK_I2C1>;
                // ......
        };
};
```

### 4.3 Configuration des ressources RTOS {#43-rtos-resource-configuration}

#### 4.3.1 Fichier de configuration RT-Thread {#431-rt-thread-configuration-file}

En général, dans les projets au niveau SoC, plusieurs configurations de plan sont prédéfinies. Lors de l'utilisation du projet, la configuration CONFIG_RT_BOARD_NAME est modifiée via la commande scons --menuconfig pour répondre au besoin d'adapter le même projet à plusieurs plans.

Par conséquent, le contenu de la configuration RT-Thread comprend :

```text
<AMP_SDK>/internal/rk3588/rtos/bsp/rockchip/rk3562-32/
├── applications
├── board
│   ├── common                  # Common configuration
│   ├── Kconfig
│   ├── rk3562_evb1_lp4x        # Board-level configuration
│   └── SConscript
├── build.sh                    # Build script, containing some build configurations
└── ...
```

Partie de configuration commune : La configuration de base de la puce, qui est un code obligatoire pour le projet et sert à tous les projets au niveau de la carte.

Partie configuration au niveau de la carte : configuration au niveau de la carte, qui configure les fonctions associées pour une carte spécifique, telle que GPIO, UART, I2C, etc.

Commande Build : la commande build peut réaliser le passage des paramètres système lors de la compilation, fournissant ainsi des instructions de compilation flexibles. Lorsqu'il existe un script build.sh, les paramètres peuvent y être directement définis. Alternativement, des paramètres de construction spécifiques peuvent être exportés puis compilés à l'aide de la commande scons.

##### 4.3.1.1 Fichiers associés au niveau de la carte {#4311-board-level-related-files}

Configuration des ressources du projet RT-Thread, y compris les configurations générales et les configurations au niveau de la carte.

Les fichiers de configuration générale incluent :

```text
## Chapter-4 General Configuration
<AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/common/board_base.c
<AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/common/iomux_base.c
```

Les configurations générales définissent la séquence d'initialisation pour le démarrage du matériel et les ressources matérielles par défaut tout en fournissant un grand nombre de définitions RT_WEAK, ce qui permet aux utilisateurs de les remplacer dans la configuration de niveau de la carte.

```text
RT_WEAK const struct clk_init clk_inits[];            // Weak definition of structure, can
be redefined in board-level configuration
RT_WEAK  void rt_hw_iomux_config(void);               // Weak definition of function, can be
redefined in board-level configuration
// ...                                                // Weak definition resources vary with different SoCs, not listed one by one
void rt_hw_board_init(void)
{
    // ... Initialization sequence, do not modify
}
```

Les fichiers de configuration au niveau de la carte incluent :

```text
## Chapter-4 Board-Level Configuration
<AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/rk3562_evb1_lp4x/board.c
<AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/rk3562_evb1_lp4x/iomux.c
```

Dans la configuration de niveau du conseil, les ressources RT_WEAK devraient être redéfinies.

```text
// <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/rk3562_evb1_lp4x/iomux.c
void rt_hw_iomux_config(void)
{
    // ...
}
```

##### 4.3.1.2 Fichiers associés à la compilation {#4312-compilation-related-files}

RT-Thread utilise SCONS pour la compilation, et les fichiers impliqués dans la compilation sont :

```text
cd <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/
rk3562-32/rtconfig.h               # Configuration file used for compilation
rtconfig.py                        # Compilation script, determining the location of the
compilation chain, and the input parameters of the compilation command, etc.
SConscript                         # SCONS link file
SConstruct                         # SCONS link file
build.sh                           # RT-Thread AP Core quick compilation script, MCU Core does not have this script
```

L'AP Core utilise le script ./build.sh pour terminer la compilation, tandis que le MCU Core utilise la commande make pour terminer la compilation.

#### 4.3.2 Ressources mémoire RT-Thread {#432-rt-thread-memory-resources}

L'allocation de mémoire de RT-Thread est attribuée par les fichiers de script de l'éditeur de liens compilés.

```text
<AMP_SDK>/rtos/bsp/rockchip/rk3562-32/gcc_arm.ld.S
<AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/gcc_link.ld.S
```

##### 4.3.2.1 Configuration de la mémoire d'exécution du point d'accès {#4321-ap-runtime-memory-configuration}

```text
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/gcc_arm.ld.S */
MEMORY
{
    SRAM  (rxw) : ORIGIN = 0xfe480000, LENGTH = 64K            /* SYSTEM SRAM */
    DRAM  (rxw) : ORIGIN = FIRMWARE_BASE, LENGTH = DRAM_SIZE   /* DRAM */
    SHMEM (rxw) : ORIGIN = SHMEM_BASE, LENGTH = SHMEM_SIZE     /* shared memory for all cpu */
    LINUX_RPMSG (rxw) : ORIGIN = LINUX_RPMSG_BASE, LENGTH = LINUX_RPMSG_SIZE
}
## Chapter-4 cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/rtconfig.py
## Chapter-4 variable conversion, connecting the build.sh script and gcc_arm.ld.S file
CFLAGS += ' -DFIRMWARE_BASE={a} -DDRAM_SIZE={b} -DSHMEM_BASE={c} -DSHMEM_SIZE={d} -DLINUX_RPMSG_BASE={e} -DLINUX_RPMSG_SIZE={f}'.format(a=PRMEM_BASE, b=PRMEM_SIZE, c=SHMEM_BASE, d=SHMEM_SIZE, e=LINUX_RPMSG_BASE, f=LINUX_RPMSG_SIZE)
## Chapter-4 cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/build.sh
export RTT_PRMEM_BASE=$(eval echo \$CPU$1_MEM_BASE)            /* DRAM start location */
export RTT_PRMEM_SIZE=$(eval echo \$CPU$1_MEM_SIZE)            /* DRAM capacity size */
export RTT_SHMEM_BASE=0x07800000                               /* shared memory start location */
export RTT_SHMEM_SIZE=0x00400000                               /* shared memory capacity size */
export LINUX_RPMSG_BASE=0x07c00000                             /* rpmsg start location */
export LINUX_RPMSG_SIZE=0x00500000                             /* rpmsg capacity size */
```

La configuration mémoire du RT-Thread AP Core est située dans gcc_arm.ld.S . Pour la commodité de la configuration de compilation, certains paramètres sont transformés par rtconfig.py en build.sh pour une modification facile de la compilation.

Les informations d'adresse configurées dans l'AP Core correspondent aux informations d'adresse physique réelles du DDR.

La DRAM peut être configurée via les paramètres en build.sh :

```text
CPU3_MEM_BASE=0x01800000
CPU3_MEM_SIZE=0x00800000
export RTT_PRMEM_BASE=$(eval echo \$CPU$1_MEM_BASE)             /* DRAM start location */
export RTT_PRMEM_SIZE=$(eval echo \$CPU$1_MEM_SIZE)             /* DRAM capacity size */
```

Les différents noms de variables sont transformés via rtconfig.py .

##### 4.3.2.2 Configuration de la mémoire partagée AP {#4322-ap-shared-memory-configuration}

En prenant la mémoire partagée LINUX_RPMSG comme exemple, le contenu suivant doit être défini dans gcc_arm.ld.S :

```text
MEMORY {
    LINUX_RPMSG (rxw) : ORIGIN = LINUX_RPMSG_BASE, LENGTH = LINUX_RPMSG_SIZE
}
.linux_share_rpmsg (NOLOAD):
{
    PROVIDE(__linux_share_rpmsg_start__ = .);
    . += LINUX_RPMSG_SIZE;
    PROVIDE(__linux_share_rpmsg_end__ = .);
} > LINUX_RPMSG
```

Le pointeur d'adresse physique de LINUX_RPMSG peut être directement obtenu dans le code:

```text
/* [AMP_SDK]/rtos/bsp/rockchip/rk3562-32/board/common/rpmsg_base.h */
/* RPMSG shared memory information */
extern uint32_t __share_rpmsg_start__[];
extern uint32_t __share_rpmsg_end__[];
#define RPMSG_MEM_BASE      ((uint32_t)&__share_rpmsg_start__)
#define RPMSG_MEM_END       ((uint32_t)&__share_rpmsg_end__)
```

##### 4.3.2.3 Configuration de la mémoire d'exécution du MCU {#4323-mcu-runtime-memory-configuration}

```text
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/gcc_link.ld.S */
MEMORY
{
    DDR   (rxw) : ORIGIN = 0x00000000, LENGTH = 512K               /* DRAM */
}
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/Image/amp.its */
/ {
    images {
        mcu {
            //...
            load         = <0x08200000>;
            //...
        };
    };
};
```

La configuration de mémoire du cœur MCU RT-Thread est complétée conjointement par gcc_link.ld.S et amp.its .

La différence entre le MCU Core et l'AP Core est que l'emplacement de démarrage du MCU Core est l'adresse 0 du MCU Core lui-même. Par conséquent, il existe un décalage fixe entre l’adresse vue par le MCU Core et l’adresse physique réelle.

```text
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/gcc_link.ld.S */
MEMORY
{
    DDR   (rxw) : ORIGIN = 0x00000000, LENGTH = 512K               /* DRAM */
}
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/Image/amp.its */
/ {
    images {
        mcu {
            //...
            load         = <0x08200000>;
            //...
        };
    };
};
```

L'exemple ci-dessus montre le réglage de la DRAM MCU RT-Thread à l'adresse physique 0x08200000 , avec une capacité de 512 Ko.

##### 4.3.2.4 Configuration de la mémoire partagée du MCU {#4324-mcu-shared-memory-configuration}

Pour exemple d'ajout de la mémoire partagée LINUX_RPMSG au MCU-Thread RT RK3562, le contenu suivant doit être défini dans gcc_arm.ld.S :

```text
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/gcc_link.ld.S */
MEMORY {
    // ...
    LINUX_RPMSG (rxw) : ORIGIN = 0x00100000, LENGTH = 0x00500000
}
//...
.linux_share_rpmsg (NOLOAD):
{
    PROVIDE(__linux_share_rpmsg_start__ = .);
    . += LINUX_RPMSG_SIZE;
    PROVIDE(__linux_share_rpmsg_end__ = .);
} > LINUX_RPMSG
/* cat <AMP_SDK>/rtos/bsp/rockchip/rk3562-mcu/Image/amp.its */
/ {
    images {
        mcu {
            //...
            load         = <0x08200000>;
            //...
        };
    };
};
0x08300000 = 0x08200000 + 0x00100000
```

Dans cet exemple, l'adresse physique de LINUX_RPMSG est 0x08300000 = 0x08200000 + 0x00100000. L'adresse relative visible MCU est 0x00100000. Sa taille est 0x00500000 octets (5 MiB).

Dans le code, les informations de LINUX_RPMSG peuvent également être obtenues. Il est à noter que dans le MCU, toutes les informations d'adresse sont compensées par sa propre adresse de chargement.

```text
/* RPMSG share memory information */
extern uint32_t __share_rpmsg_start__[];
extern uint32_t __share_rpmsg_end__[];
#define RPMSG_MEM_BASE      ((uint32_t)&__share_rpmsg_start__)      /* 0x00100000 */
#define RPMSG_MEM_END       ((uint32_t)&__share_rpmsg_end__)        /* 0x00500000 */
```

#### 4.3.3 Ressources périphériques du RT-Thread {#433-peripheral-resources-of-rt-thread}

Par exemple, en ajoutant la ressource I2C1 à RK3562, cette section introduit comment ajouter un module périphérique dans RT-Thread.

##### 4.3.3.1 Configuration des interruptions du point d'accès {#4331-ap-interrupt-configuration}

Si vous utilisez le noyau MCU, veuillez ignorer cette section. Le MCU utilise un contrôleur NVIC distinct et ne nécessite pas cette configuration.

Déclarez la nécessité de répondre aux interruptions I2C1 dans irqsConfig .

```text
// <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/common/board_base.c
// The system runs on CPU3, so CPU3 needs to respond to I2C1 interrupts.
#define CUR_CPU       3
static struct GIC_AMP_IRQ_INIT_CFG irqsConfig[] =
{
    // ...
    GIC_AMP_IRQ_CFG_ROUTE(I2C1_IRQn, 0xd0, CPU_GET_AFFINITY(CUR_CPU, 0)),
    // ...
}
```

##### 4.3.3.2 Configuration des interruptions du MCU {#4332-mcu-interrupt-configuration}

Les interruptions directement connectées au MCU passent par l'interface NVIC et toutes les autres interruptions doivent passer par l'interface INTMUX.

```text
<AMP_SDK>/hal/project/rk3562/src/test_demo.c
// NVIC interface example
/************************************************/
/*                                              */
/*                SOFTIRQ_TEST                  */
/*                                              */
/************************************************/
#ifdef SOFTIRQ_TEST
static void soft_isr(void)
{
    printf("softirq_test: enter isr\n");
}
static void softirq_test(void)
{
    printf("softirq_test start\n");
    HAL_NVIC_SetIRQHandler(RSVD0_MCU_IRQn, soft_isr);
    HAL_NVIC_EnableIRQ(RSVD0_MCU_IRQn);
    HAL_DelayMs(4000);
    HAL_NVIC_SetPendingIRQ(RSVD0_MCU_IRQn);
}
#endif
// INTMUX interface example
/************************************************/
/*                                              */
/*                  GPIO_TEST                   */
/*                                              */
/************************************************/
#ifdef GPIO_TEST
    //......
static void gpio_test(void)
{
    //......
    /* Test GPIO interrupt */
    HAL_GPIO_SetPinDirection(GPIO1, GPIO_PIN_B7, GPIO_IN);
    HAL_INTMUX_SetIRQHandler(GPIO1_IRQn, gpio1_isr, NULL);
    HAL_IRQ_HANDLER_SetGpioIRQHandler(GPIO_BANK1, GPIO_PIN_B7, b7_call_back, NULL);
    HAL_INTMUX_EnableIRQ(GPIO1_IRQn);
    HAL_GPIO_SetIntType(GPIO1, GPIO_PIN_B7, GPIO_INT_TYPE_EDGE_BOTH);
    HAL_GPIO_EnableIRQ(GPIO1, GPIO_PIN_B7);
    printf("test_gpio interrupt ready\n");
}
#endif
```

##### 4.3.3.3 Configuration des broches {#4333-pin-configuration}

Initialiser la configuration de la broche I2C1 dans rt_hw_iomux_config .

```text
// <AMP_SDK>/rtos/bsp/rockchip/rk3562-32/board/rk3562_evb1_lp4x/iomux.c
void i2c1_m0_iomux_config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK0,
                         GPIO_PIN_B3 | GPIO_PIN_B4,
                         PIN_CONFIG_MUX_FUNC1);
}
void rt_hw_iomux_config(void)
{
    // ...
    i2c1_m0_iomux_config();
    // ...
}
```

##### 4.3.3.4 Configuration de l'horloge {#4334-clock-configuration}

Le RT-Thread est livré avec un module CRU intégré, éliminant la configuration supplémentaire du commutateur d'horloge.

À partir de ce point, vous pouvez utiliser l'interface I2C de RT-Thread pour fonctionner sur I2C1.

### 4.4 Allocation des ressources nues {#44-bare-metal-resource-allocation}

#### 4.4.1 Fichier de configuration RK HAL {#441-rk-hal-configuration-file}

##### 4.4.1.1 Fichiers associés au niveau de la carte {#4411-board-level-related-files}

Toutes les ressources RK HAL sont directement définies dans main.c et les utilisateurs peuvent configurer eux-mêmes la méthode d'allocation.

##### 4.4.1.2 Fichiers associés à la compilation {#4412-compilation-related-files}

Les fichiers impliqués dans la construction de RK HAL sont répertoriés ci-dessous :

```text
cd <AMP_SDK>/hal/project/rk3562/GCC
Makefile                           # Configuration file used for compilation
build.sh                           # Quick compilation script for RT-Thread AP Core, MCU Core does not have this script
```

AP Core utilise le script ./build.sh pour terminer la compilation, tandis que MCU Core termine la compilation à l'aide de la commande make.

#### 4.4.2 Ressources de mémoire RK_HAL {#442-rk_hal-memory-resources}

L'allocation de mémoire pour HAL est attribuée par le script de l'éditeur de liens compilé.

```text
<AMP_SDK>/hal/project/rk3562/GCC/gcc_arm.ld.S
<AMP_SDK>/hal/project/rk3562-mcu/GCC/gcc_bus_m0.ld
```

##### 4.4.2.1 Configuration de la mémoire d'exécution AP {#4421-ap-runtime-memory-configuration}

```text
/* cat <AMP_SDK>/hal/project/rk3562/GCC/gcc_arm.ld.S */
MEMORY
{
    SRAM  (rxw) : ORIGIN = SRAM_BASE, LENGTH = SRAM_SIZE            /* SYSTEM SRAM */
    DRAM  (rxw) : ORIGIN = FIRMWARE_BASE, LENGTH = DRAM_SIZE   /* DRAM */
    SHMEM (rxw) : ORIGIN = SHMEM_BASE, LENGTH = SHMEM_SIZE     /* shared memory for all cpu */
    LINUX_RPMSG (rxw) : ORIGIN = LINUX_RPMSG_BASE, LENGTH = LINUX_RPMSG_SIZE
}
## Chapter-4 cat <AMP_SDK>/hal/lib/CMSIS/Device/RK3562/Source/Templates/mmu_rk3562.c
## Chapter-4 Memory mapping, connect build.sh script and gcc_arm.ld.S file
## Chapter-4 if defined(NC_MEM_BASE) && defined(NC_MEM_SIZE)
    MMU_TTSection(MMUTable, FIRMWARE_BASE, (DRAM_SIZE - NC_MEM_SIZE) >> 20, Sect_Normal);
    MMU_TTSection(MMUTable, NC_MEM_BASE, NC_MEM_SIZE >> 20, Sect_Normal_NC);
#else
    MMU_TTSection(MMUTable, FIRMWARE_BASE, DRAM_SIZE >> 20, Sect_Normal);
#endif
    MMU_TTSection(MMUTable, SHMEM_BASE, SHMEM_SIZE >> 20, Sect_Normal_SH);
//    MMU_TTSection(MMUTable, SHMEM_BASE, SHMEM_SIZE >> 20, Sect_Normal_NC_SH);
#ifdef LINUX_RPMSG_BASE
    MMU_TTSection(MMUTable, LINUX_RPMSG_BASE, LINUX_RPMSG_SIZE >> 20, Sect_Normal_NC_SH);
#endif
## Chapter-4 cat <AMP_SDK>/hal/project/rk3562/GCC/build.sh
export FIRMWARE_CPU_BASE=$(eval echo \$CPU$1_MEM_BASE)            /* DRAM start position */
export DRAM_SIZE=$(eval echo \$CPU$1_MEM_SIZE)                    /* DRAM capacity size */
export SHMEM_BASE=0x07800000                                      /* shared memory start position */
export SHMEM_SIZE=0x00400000                                   /* shared memory capacity size */
export LINUX_RPMSG_BASE=0x07c00000                             /* rpmsg start position */
export LINUX_RPMSG_SIZE=0x00500000                             /* rpmsg capacity size */
```

La configuration de mémoire du HAL AP Core est située dans gcc_arm.ld.S . Pour la commodité de la configuration de compilation, certains paramètres sont transformés en build.sh via mmu_rk3562.c, facilitant ainsi les modifications de compilation.

Les informations d'adresse configurées dans l'AP Core correspondent aux informations d'adresse physique réelles du DDR.

La DRAM peut être configurée via les paramètres en build.sh :

```text
CPU3_MEM_BASE=0x01800000
CPU3_MEM_SIZE=0x00800000
export FIRMWARE_CPU_BASE=$(eval echo \$CPU$1_MEM_BASE)             /* DRAM start position */
export DRAM_SIZE=$(eval echo \$CPU$1_MEM_SIZE)                     /* DRAM capacity size */
```

Les variables ci-dessus correspondent à la zone DRAM dans gcc_arm.ld.S :

```text
DRAM  (rxw) : ORIGIN = FIRMWARE_BASE, LENGTH = DRAM_SIZE    /* DRAM */
```

Les différents noms de variables sont transformés en mmu_rk3562.c.

##### 4.4.2.2 Configuration de la mémoire partagée AP {#4422-ap-shared-memory-configuration}

En prenant la mémoire partagée LINUX_RPMSG comme exemple, le contenu suivant doit être défini dans gcc_arm.ld.S :

```text
MEMORY {
    LINUX_RPMSG (rxw) : ORIGIN = LINUX_RPMSG_BASE, LENGTH = LINUX_RPMSG_SIZE
}
.linux_share_rpmsg (NOLOAD):
{
    PROVIDE(__linux_share_rpmsg_start__ = .);
    . += LINUX_RPMSG_SIZE;
    PROVIDE(__linux_share_rpmsg_end__ = .);
} > LINUX_RPMSG
```

Vous pouvez obtenir directement le pointeur d'adresse physique de LINUX_RPMSG dans le code:

```text
/* <AMP_SDK>/hal/project/rk3562/src/test_demo.c */
extern uint32_t __linux_share_rpmsg_start__[];
extern uint32_t __linux_share_rpmsg_end__[];
#define RPMSG_LINUX_MEM_BASE ((uint32_t)&__linux_share_rpmsg_start__)
#define RPMSG_LINUX_MEM_END  ((uint32_t)&__linux_share_rpmsg_end__)
#define RPMSG_LINUX_MEM_SIZE (2UL * RL_VRING_OVERHEAD)
```

##### 4.4.2.3 Configuration de la mémoire d'exécution du MCU {#4423-mcu-runtime-memory-configuration}

```text
/* cat <AMP_SDK>/hal/project/rk3562-mcu/GCC/gcc_bus_m0.ld */
MEMORY
{
    DDR   (rxw) : ORIGIN = 0x00000000, LENGTH = 512K               /* DRAM */
}
/* cat <AMP_SDK>/hal/project/rk3562-mcu/Image/amp.its */
/ {
    images {
        mcu {
            //...
            load         = <0x08200000>;
            //...
        };
    };
};
```

La configuration de la mémoire du noyau MCU HAL est définie conjointement par gcc_bus_m0.ld et amp.its.

La différence entre le MCU Core et l'AP Core est que l'emplacement de démarrage du MCU Core est l'adresse 0 du MCU Core lui-même. Par conséquent, il existe un décalage fixe entre les adresses vues par le MCU Core et les adresses physiques réelles.

##### 4.4.2.4 Configuration de la mémoire partagée du MCU {#4424-mcu-shared-memory-configuration}

En prenant comme exemple l'ajout de la mémoire partagée LINUX_RPMSG au RK3562 HAL MCU, le contenu suivant doit être défini dans gcc_bus_m0.ld:

```text
/* cat <AMP_SDK>/hal/project/rk3562-mcu/GCC/gcc_bus_m0.ld */
MEMORY {
    // ...
    LINUX_RPMSG (rxw) : ORIGIN = 0x00100000, LENGTH = 0x00500000
}
//...
.linux_share_rpmsg (NOLOAD):
{
    PROVIDE(__linux_share_rpmsg_start__ = .);
    . += LINUX_RPMSG_SIZE;
    PROVIDE(__linux_share_rpmsg_end__ = .);
} > LINUX_RPMSG
/* cat <AMP_SDK>/hal/project/rk3562-mcu/Image/amp.its */
/ {
    images {
        mcu {
            //...
            load         = <0x08200000>;
            //...
        };
    };
};
0x08300000 = 0x08200000 + 0x00100000
```

Dans cet exemple, l'adresse physique de LINUX_RPMSG est 0x08300000 = 0x08200000 + 0x00100000. L'adresse relative visible MCU est 0x00100000. Sa taille est 0x00500000 octets (5 MiB).

Dans le code, les informations de LINUX_RPMSG peuvent également être obtenues. Il convient de noter que dans le MCU, toutes les informations d'adresse sont compensées par l'adresse d'autochargement.

#### 4.4.3 Ressources périphériques RK HAL {#443-rk-hal-peripheral-resources}

##### 4.4.3.1 Configuration des interruptions du point d'accès {#4431-ap-interrupt-configuration}

Toutes les ressources RK HAL sont directement définies dans main.c . Cet exemple montre comment ajouter un module périphérique dans RK HAL en ajoutant la ressource I2C1 à RK3562.

```text
/* ------------------ I2C1 Interrupt Configuration --------------------*/
/* RK HAL bare CORE*/
static struct GIC_AMP_IRQ_INIT_CFG irqsConfig[] = {
    GIC_AMP_IRQ_CFG_ROUTE(I2C1_IRQn, 0xd0, CPU_GET_AFFINITY(3, 0)),
    GIC_AMP_IRQ_CFG_ROUTE(0, 0, CPU_GET_AFFINITY(1, 0)), /* sentinel */
};
static struct GIC_IRQ_AMP_CTRL irqConfig = {
    .cpuAff = CPU_GET_AFFINITY(1, 0),
    .defPrio = 0xd0,
    .defRouteAff = CPU_GET_AFFINITY(1, 0),
    .irqsCfg = &irqsConfig[0],
};
/* ------------------ I2C1 Pin Resources --------------------*/
static void HAL_IOMUX_I2C1M0_Config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK0,
                         GPIO_PIN_B3 | GPIO_PIN_B4,
                         PIN_CONFIG_MUX_FUNC1);
}
void main(void)
{
    uint32_t freq;
    struct I2C_HANDLE instance;
    /* HAL BASE Init */
    HAL_Init();
    /* BSP Init */
    BSP_Init();
    /* Interrupt Init */
    HAL_GIC_Init(&irqConfig);
    HAL_IOMUX_I2C1M0_Config();
    freq = HAL_CRU_ClkGetFreq(g_i2c1dev.clkID);
    HAL_I2C_Init(&instance, g_i2c1dev.pReg, freq, I2C_100K);
    // i2c operations ...
    while (1);
}
```

##### 4.4.3.2 Configuration des interruptions du MCU {#4432-mcu-interrupt-configuration}

Toutes les ressources RK HAL sont directement définies dans main.c . En prenant comme exemple l'ajout de la ressource I2C1 dans le MCU RK3562, cette section montre comment ajouter un module périphérique dans RK HAL.

```text
/* ------------------ I2C1 Pin Resources --------------------*/
static void HAL_IOMUX_I2C1M0_Config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK0,
                         GPIO_PIN_B3 | GPIO_PIN_B4,
                         PIN_CONFIG_MUX_FUNC1);
}
void main(void)
{
    uint32_t freq;
    struct I2C_HANDLE instance;
    /* HAL BASE Init, MCU Core uses NVIC controller, HAL_Init completes NVIC initialization */
    HAL_Init();
    /* BSP Init */
    BSP_Init();
    HAL_IOMUX_I2C1M0_Config();
    freq = HAL_CRU_ClkGetFreq(g_i2c1dev.clkID);
    HAL_I2C_Init(&instance, g_i2c1dev.pReg, freq, I2C_100K);
    // i2c operations ...
    while (1);
}
```

##### 4.4.3.3 Configuration des broches {#4433-pin-configuration}

La configuration de la broche I2C1 est la même sur les MCU et AP, et la fonction de broche requise est configurée en utilisant la fonction HAL_PINCTRL_SetIOMUX.

```text
/* ------------------ I2C1 Pin Resources --------------------*/
static void HAL_IOMUX_I2C1M0_Config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK0,
                         GPIO_PIN_B3 | GPIO_PIN_B4,
                         PIN_CONFIG_MUX_FUNC1);
}
void main(void)
{
    //......
    HAL_IOMUX_I2C1M0_Config();
    //......
}
```

##### 4.4.3.4 Configuration de l'horloge {#4434-clock-configuration}

La configuration de l'horloge I2C1 est la même sur les MCU et AP, en utilisant les fonctions HAL_CRU_ClkGetFreq et HAL_I2C_Init pour obtenir la fréquence de l'horloge et initialiser le périphérique I2C.

```text
void main(void)
{
   uint32_t freq;
   struct I2C_HANDLE instance;
   //......
   HAL_CRU_ClkGetFreq(g_i2c1dev.clkID);
   HAL_I2C_Init(&instance, g_i2c1dev.pReg, freq, I2C_100K);
   //......
}
```

### 4.5 Cohérence du cache {#45-cache-coherence}

#### 4.5.1 Trois façons de maintenir la cohérence du cache {#451-three-ways-to-maintain-cache-coherence}

Il existe trois manières de maintenir la cohérence du cache :

1. La désactivation du cache est la méthode la plus simple, mais elle peut réduire considérablement les performances du processeur.

2. La cohérence gérée par logiciel est la solution traditionnelle aux problèmes de partage de données, où le logiciel efface ou actualise les données sales dans le cache et invalide les anciennes données pour maintenir la cohérence du cache. Mais les appels fréquents aux interfaces logicielles consommeront des ressources système.

3. La cohérence gérée par le matériel fournit une solution logicielle simplifiée. Grâce au matériel, toutes les données du cache marquées comme « partagées » seront toujours automatiquement mises à jour. Tous les processeurs du domaine partagé et les périphériques qui ont rejoint le bus de cohérence matérielle du cache CPU (tels que l'ACP) verront exactement les mêmes données.

#### 4.5.2 Entre les cœurs AP et les cœurs MCU {#452-between-ap-cores-and-mcu-cores}

Il n'y a pas de cohérence gérée par le matériel entre le cœur AP et le cœur MCU. Seules les méthodes 1 et 2 peuvent être utilisées.

#### 4.5.3 Entre les cœurs AP {#453-between-ap-cores}

Pour les cœurs AP, les processeurs de la série ARM Cortex-A prennent largement en charge la cohérence du cache maintenue par le matériel. Vous pouvez le vérifier dans le manuel. Les trois méthodes sont utilisables.

Pour la cohérence gérée par le matériel, au sein d'un même cluster, la cohérence du cache entre plusieurs cœurs est maintenue par le DSU (DynamIQ System Unit) pour l'architecture DynamIQ et par le SCU (Snoop Control Unit) pour l'architecture big.LITTLE. La cohérence du cache entre les différents clusters est maintenue par le CCI (Cache Coherent Interconnect). Ils suivent les protocoles MOESI/MESI.

Lors de l'utilisation de matériel pour maintenir la cohérence du cache, le logiciel doit uniquement configurer les attributs partageables et pouvant être mis en cache dans la table des pages MMU correspondant à l'adresse de mémoire partagée, sans aucune autre configuration.

Résumant l'impact des attributs partageables et pouvant être mis en cache sur la cohérence du cache :

|  | non partageable | partageable en interne | partageable à l'extérieur |
| --- | --- | --- | --- |
| non-câblé | Les données ne seront pas mises en cache | Les données ne seront pas mises en cache | Les données ne seront pas mises en cache |
| ciselage de retour d'écriture | Le matériel ne maintient pas la cohérence du cache | Le matériel maintient la cohérence du cache au sein du même cluster entre les cœurs | Le matériel maintient la cohérence du cache entre les différents clusters |
| crite-through cacheable | Comme ci-dessus | Comme ci-dessus | Comme ci-dessus |

## 5. Chapitre 5 Solution de démarrage {#5-chapter-5-booting-solution}

### 5.1 Architecture du processeur Rockchip SoC {#51-rockchip-soc-processor-architecture}

Dans le système hétérogène multicœur Rockchip, l'architecture du processeur Rockchip SoC peut être résumée comme le montre la figure ci-dessous.

Cœurs AP (processeur d'application), généralement des cœurs de processeur ARM Cortex-A.

MCU Core (Micro Controller Unit), généralement des cœurs de processeur ARM Cortex-M ou RISC-V.

![Illustration originale de Rockchip AMP: 5.1 Architecture du processeur SoC Rockchip — 58](/docs/rockchip-amp/assets/en-p058-fig01.webp)

### 5.2 Solution de démarrage double AP {#52-dual-ap-boot-solution}

En prenant le RK3562 comme exemple, le RK3562 est un processeur quad-core ARM Cortex-A53, que nous abstractionnons dans CPU0, CPU1, CPU2 et CPU3. Lors de l'exécution du système hétérogène multi-core de Rockchip, il prend en charge différentes combinaisons de modes d'exploitation.

#### 5.2.1 Linux + RTOS ou Bare-metal {#521-linux--rtos-or-bare-metal}

##### 5.2.1.1 Exemple de firmware : noyau + RT-Thread / HAL {#5211-example-firmware-kernel--rt-thread--hal}

Lorsque vous utilisez la solution de démarrage Kernel + RT-Thread / HAL, le RTOS par défaut fonctionne sur CPU3. Pendant le démarrage, le Bootloader fonctionne sur CPU0, en chargeant d'abord dans U-Boot. Dans U-Boot, il lit et démarre le firmware AMP sous CPU3. U-Boot continue à fonctionner sur CPU0, en chargeant et en commençant le noyau Linux, qui démarre à son tour CPU1 et CPU2. Le diagramme de processus est le suivant:

![Illustration originale de la puce de roche AMP: 5.2.1.1 Exemple de logiciel: Amandes + RT-Thread / HAL — 59](/docs/rockchip-amp/assets/en-p059-fig01.webp)

Le fichier d'emballage amp_linux.its pour Kernel + RT-Thread / HAL, est configuré comme suit:

```text
/dts-v1/;
/ {
    description = "FIT source file for Rockchip AMP";
    #address-cells = <1>;
    images {
        amp3 {
            description  = "bare-metal-core3";
            data         = /incbin/("cpu3.bin");
            type         = "firmware";
            compression  = "none";
            arch         = "arm";         // arm or arm64, it is arm by default
            cpu          = <0x3>;         // CPU ID
            thumb        = <0>;
            hyp          = <0>;
            load         = <0x01800000>;  // DRAM start address
            // Compilation configuration, automatically cleared by the compilation script after compilation
            compile {
                size         = <0x00800000>; // DRAM size
                srambase     = <0xfe480000>; // SRAM start address
                sramsize     = <0x00010000>; // SRAM size
                sys          = "rtt"; // CPU running system: HAL or RT-Thread
                // RT-Thread compilation configuration file
                rtt_config   = "board/rk3562_evb1_lp4x/defconfig";
            };
            udelay       = <10000>; // CPU startup delay, the delay time when multiple CPUs start in sequence
            hash {
                algo = "sha256";
            };
        };
        // An images can contain multiple sub-nodes, SDK will traverse all nodes under images and compile and package automatically according to node information
    };
    // Shared memory information, compilation configuration, automatically cleared by the compilation script after compilation
    share {
        shm_base         = <0x07800000>; // Multi-core CPU shared SDRAM memory start address
        shm_size         = <0x00400000>; // Multi-core CPU shared SDRAM memory allocation size
        rpmsg_base       = <0x07C00000>; // RPMSG shared memory start address
        rpmsg_size       = <0x00500000>; // RPMSG shared memory allocation size
        // Main system core ID, when multiple AMPs contain multiple systems, this parameter sets the CPU ID of the main system
        // In pure RTOS AMP, it defaults to "0x01"
        // When an AMP system includes linux, the linux cpu0 is configured as the main core by default
        primary = <0x0>;
    };
    configurations {
        default = "conf";
        conf {
            description = "Rockchip AMP images";
            rollback-index = <0x0>;
            loadables = "amp3"; // Loadable image, only "amp3" in this example
            signature {
                algo = "sha256,rsa2048";
                padding = "pss";
                key-name-hint = "dev";
                sign-images = "loadables";
            };
            /* - run linux on cpu0 * - it is brought up by amp (that run on U-Boot) * - it is boot entry depends on U-Boot */
            linux {
                description  = "linux-os";
                arch         = "arm64";
                cpu          = <0x000>;
                thumb        = <0>;
                hyp          = <0>;
                udelay       = <0>;
                // If the AMP system conflicts with the Kernel loading position, adjust the Kernel loading position
                load         = <0x2000000>; // Kernel loading position
                load_c       = <0x4880000>; // Compressed Kernel loading position
            };
        };
    };
};
```

##### 5.2.1.2 Exemple de firmware : noyau + 3 HAL {#5212-example-firmware-kernel--3-hal}

Lorsque vous utilisez la solution de démarrage Kernel + 3 * HAL, Linux fonctionne par défaut sur CPU0. Pendant le démarrage, le Bootloader fonctionne sur CPU0 et se charge d'abord dans U-Boot. Dans U-Boot, il lit le firmware amp.img et charge le firmware Bare-metal dans l'ordre des charges = "amp1", "amp2", "amp3" ; , et démarre les noyaux CPU1, CPU2 correspondants et CPU3. U-Boot continue à fonctionner sur CPU0 et continue de charger le noyau Linux. Le diagramme de processus est le suivant:

![Illustration originale de la puce de roche AMP: 5.2.1.2 Exemple de logiciel firmware: Amandes + 3 HAL — 61](/docs/rockchip-amp/assets/en-p061-fig01.webp)

La configuration du fichier d'emballage amp_linux.its du noyau + 3 * HAL / RT-Thread est la suivante:

```text
description = "FIT source file for Rockchip AMP";
#address-cells = <1>;
images {
    amp1 {
    // ......
    }
    amp2 {
    // ......
    }
    amp3 {
        description  = "bare-metal-core3";
        data         = /incbin/("cpu3.bin");
        type         = "firmware";
        compression  = "none";
        arch         = "arm";         // arm or arm64, default arm
        cpu          = <0x3>;         // CPU ID
        thumb        = <0>;
        hyp          = <0>;
        load         = <0x01800000>;  // DRAM start address
        // Compile configuration, automatically cleared by the compile script after compilation
        compile {
            size         = <0x00800000>; // DRAM size
            srambase     = <0xfe480000>; // SRAM start address
            sramsize     = <0x00010000>; // SRAM size
            sys          = "hal"; // CPU running system: HAL or RT-Thread
            // RT-Thread compilation configuration file
            rtt_config   = "board/rk3562_evb1_lp4x/defconfig";
        };
        udelay       = <10000>; // CPU startup delay, delay time when multiple CPUs start in sequence
        hash {
            algo = "sha256";
        };
    };
    // An images can contain multiple sub-nodes, and the SDK will traverse all nodes under images, automatically compiling and packaging based on node information
};
## Chapter-5 Shared memory information, compile configuration, automatically cleared by the
compile script after compilation
share {
    shm_base         = <0x07800000>; // Multi-core CPU shared SDRAM memory start address
    shm_size         = <0x00400000>; // Multi-core CPU shared SDRAM memory allocation size
    rpmsg_base       = <0x07C00000>; // RPMSG shared memory start address
    rpmsg_size       = <0x00500000>; // RPMSG shared memory allocation size
    // Master system core ID, when multiple AMPs contain multiple systems, this parameter sets the CPU ID of the main system
    // In pure RTOS AMP, it is default to "0x01"
    // When the AMP system contains Linux, the Linux cpu0 is configured as the main core by default
    primary = <0x0>;
};
configurations {
    default = "conf";
    conf {
        description = "Rockchip AMP images";
        rollback-index = <0x0>;
        // Image load list: When there are multiple amp images,
        // For example: loadables = "amp0", "amp1", "amp2", "amp3"...
        // When CPU0 is the boot core, the actual loading order is: amp1-->amp2-->amp3->...-
>amp0
        // And so on, the boot core is occupied during the boot phase and will be the last to start
        // Load the image, in this example, there are "amp1", "amp2", "amp3"
        loadables = "amp1", "amp2", "amp3";
        signature {
            algo = "sha256,rsa2048";
            padding = "pss";
            key-name-hint = "dev";
            sign-images = "loadables";
        };
        /* - run linux on cpu0 * - it is brought up by amp(that run on U-Boot) * - it is boot entry depends on U-Boot */
        linux {
            description  = "linux-os";
            arch         = "arm64";
            cpu          = <0x000>;
            thumb        = <0>;
            hyp          = <0>;
            udelay       = <0>;
            // If the AMP system conflicts with the Kernel loading position, adjust the Kernel loading position
            load         = <0x2000000>; // Kernel loading position
            load_c       = <0x4880000>; // Compressed Kernel loading position
        };
    };
};
```

#### 5.2.2 RTOS + Bare Metal {#522-rtos--bare-metal}

##### 5.2.2.1 Exemple de micrologiciel : HAL + HAL {#5221-example-firmware-hal--hal}

Lorsque l'on utilise la solution de démarrage HAL + HAL, le chargeur de démarrage primaire fonctionne sur CPU0, charge d'abord en U-Boot, lit le firmware amp.img, charge les firmwares métalliques nus cpu1.bin, cpu2.bin, cpu3.bin, et démarre les noyaux correspondants CPU1, CPU2, et les noyaux CPU3. U-Boot continue à fonctionner sur CPU0, en chargeant le firmware cpu0.bin en métal nu restant. Le diagramme de processus est le suivant:

![Illustration originale de la puce de roche AMP: 5.2.2.1 Exemple de logiciel: HAL + HAL — 63](/docs/rockchip-amp/assets/en-p063-fig01.webp)

Le fichier d'emballage amp_linux.its pour HAL + HAL est configuré comme suit:

```text
description = "FIT source file for Rockchip AMP";
        #address-cells = <1>;
        images {
                amp0 {
                // ......
                }
                amp1 {
                        description  = "Bare-metal core3";
                        data         = /incbin/("cpu1.bin");
                        type         = "firmware";
                        compression  = "none";
                        arch         = "arm";         // arm or arm64, default arm
                        cpu          = <0x1>;         // CPU ID
                        thumb        = <0>;
                        hyp          = <0>;
                        load         = <0x00800000>;  // DRAM start address
                        // Compilation configuration, automatically cleared by the compilation script after Compilation
                        compile {
                                size         = <0x00800000>; // DRAM size
                                srambase     = <0xfe480000>; // SRAM start address
                                sramsize     = <0x00010000>; // SRAM size
                                sys          = "hal"; // CPU running system: HAL or RT-Thread
                                // RT-Thread compilation configuration file
                                rtt_config   = "board/rk3562_evb1_lp4x/defconfig";
                        };
                        udelay       = <10000>; // CPU startup delay, delay time when multiple CPUs start in sequence
                        hash {
                                algo = "sha256";
                        };
                }
                amp2 {
                // ......
                }
                amp3 {
                // ......
                };
                // Multiple sub-nodes can be included under one images, SDK will traverse all nodes under images, and automatically compile and package according to the node information
        };
        // Shared memory information, compilation configuration, automatically cleared by the compilation script after compilation
        share {
                shm_base         = <0x07800000>; // Multi-core CPU shared SDRAM memory start address
                shm_size         = <0x00400000>; // Multi-core CPU shared SDRAM memory allocation size
                rpmsg_base       = <0x07C00000>; // RPMSG shared memory start address
                rpmsg_size       = <0x00500000>; // RPMSG shared memory allocation size
                // Master system core ID, when multiple AMPs contain multiple systems, this parameter sets the CPU ID of the primary system
                // In pure RTOS AMP, it is defaulted to "0x01"
                // When the AMP system contains Linux, the Linux cpu0 is configured as the primary core by default
                primary = <0x0>;
        };
        configurations {
                default = "conf";
                conf {
                        description = "Rockchip AMP images";
                        rollback-index = <0x0>;
                        // Image load list: when there are multiple amp images,
                        // For example: loadables = "amp0", "amp1", "amp2", "amp3"...
                        // When CPU0 is the boot core, the actual loading order is: amp1--
>amp2-->amp3-->...-->amp0
                        // And so on, the boot core is occupied during the boot phase and will be the last to start in the AMP
                        // Load image, in this example there are "amp1", "amp2", "amp3"
                        loadables = "amp0", "amp1", "amp2", "amp3";
                        signature {
                                algo = "sha256,rsa2048";
                                padding = "pss";
                                key-name-hint = "dev";
                                sign-images = "loadables";
                        };
                };
        };
```

##### 5.2.2.2 Exemple de micrologiciel : RT-Thread + HAL {#5222-example-firmware-rt-thread--hal}

Lorsque vous utilisez la solution de démarrage RTOS + Bare-metal, le chargeur de démarrage préliminaire fonctionne sur CPU0, charge d'abord en U-Boot, lit le firmware amp.img, charge le firmware cpu1.bin (firmware RTOS) et cpu2.bin, cpu3.bin 2 Bare-metal firmwares, et démarre le firmware correspondant CPU1, CPU2, Noyaux CPU3. U-Boot continue de fonctionner sur CPU0, continuant à charger et à démarrer le firmware Bare-metal, c'est-à-dire cpu0.bin. Le diagramme de flux est le suivant:

![Illustration originale de la puce de roche AMP: 5.2.2.2 Exemple de logiciel: RT-Thread + HAL — 66](/docs/rockchip-amp/assets/en-p066-fig01.webp)

Le fichier d'emballage pour RT-Thread + HAL, amp_linux.its, est configuré comme suit:

```text
description = "FIT source file for Rockchip AMP";
        #address-cells = <1>;
        images {
                amp0 {
                // ......
                }
                amp1 {
                        description  = "Bare-metal core3";
                        data         = /incbin/("cpu1.bin");
                        type         = "firmware";
                        compression  = "none";
                        arch         = "arm";         // arm or arm64, default arm
                        cpu          = <0x1>;         // CPU ID
                        thumb        = <0>;
                        hyp          = <0>;
                        load         = <0x00800000>;  // DRAM start address
                        // Compilation configuration, automatically cleared by the compilation script after compilation
                        compile {
                                size         = <0x00800000>; // DRAM size
                                srambase     = <0xfe480000>; // SRAM start address
                                sramsize     = <0x00010000>; // SRAM size
                                sys          = "rtt"; // CPU running system: HAL or RT-Thread
                                // RT-Thread compilation configuration file
                                rtt_config   = "board/rk3562_evb1_lp4x/defconfig";
                        };
                        udelay       = <10000>; // CPU startup delay, delay time when multiple CPUs start in sequence
                        hash {
                                algo = "sha256";
                        };
                }
                amp2 {
                // ......
                }
                amp3 {
                // ......
                };
                // Under one images, multiple sub-nodes can be included, and the SDK will traverse all nodes under images, automatically compiling and packaging based on node information
        };
        // Shared memory information, compilation configuration, automatically cleared by the compilation script after compilation
        share {
                shm_base         = <0x07800000>; // Multi-core CPU shared SDRAM memory start address
                shm_size         = <0x00400000>; // Multi-core CPU shared SDRAM memory allocation size
                rpmsg_base       = <0x07C00000>; // RPMSG shared memory start address
                rpmsg_size       = <0x00500000>; // RPMSG shared memory allocation size
                // Master system core ID, when multiple AMPs contain multiple systems, this parameter sets the CPU ID of the main system
                // In pure RTOS AMP, it is defaulted to "0x01"
                // When the AMP system contains Linux, the Linux cpu0 is configured as the main core by default
                primary = <0x0>;
        };
        configurations {
                default = "conf";
                conf {
                        description = "Rockchip AMP images";
                        rollback-index = <0x0>;
                        // Image load list: when there are multiple amp images,
                        // For example: loadables = "amp0", "amp1", "amp2", "amp3"...
                        // When CPU0 is the boot core, the actual load order is: amp1-->amp2-
->amp3-->...-->amp0
                        // And so on, the boot core is occupied during the boot phase and will be the last to start in the AMP
                        // Load image, this example has "amp1", "amp2", "amp3"
                        loadables = "amp0", "amp1", "amp2", "amp3";
                        signature {
                                algo = "sha256,rsa2048";
                                padding = "pss";
                                key-name-hint = "dev";
                                sign-images = "loadables";
                        };
                };
        };
```

### 5.3 Solution de démarrage AP + MCU {#53-ap--mcu-boot-solution}

#### 5.3.1 Linux + MCU RTOS ou Bare-metal {#531-linux--mcu-rtos-or-bare-metal}

##### 5.3.1.1 Exemple de micrologiciel : noyau + MCU RT-Thread ou HAL {#5311-example-firmware-kernel--mcu-rt-thread-or-hal}

En utilisant une solution de démarrage Linux + 1 MCU, au démarrage, le Bootloader fonctionne sur CPU0, d'abord en chargeant dans U-Boot. En U-Boot, il lit et lance le micrologiciel AMP du MCU. U-Boot continue à fonctionner sur CPU0, continue à charger et démarrer le noyau Linux, et le noyau Linux démarre ensuite CPU1, CPU2 et CPU3. Le diagramme de processus est le suivant:

![Illustration originale de la puce de roche AMP: 5.3.1.1 Exemple de logiciel: Amandes + MCU RT-fil ou HAL — 68](/docs/rockchip-amp/assets/en-p068-fig01.webp)

Le fichier d'emballage pour Kernel + MCU RT-Thread / HAL, amp_linux.its, est configuré comme suit:

```text
/dts-v1/;
/ {
        description = "Rockchip AMP FIT Image";
        #address-cells = <1>;
        images {
                mcu {
                        description  = "mcu"; // The firmware compiled from the hal, rtt
system is unified as mcu.bin
                        data         = /incbin/("./mcu.bin");
                        type         = "standalone"; // must be "standalone"
                        compression  = "none";
                        arch         = "arm"; // "arm64" or "arm", the same as U-Boot state
                        load         = <0x08200000>; // MCU program RAM start address
                        udelay       = <1000000>; // Boot delay time
                        hash {
                                algo = "sha256";
                        };
                };
        };
        configurations {
                default = "conf";
                conf {
                        description = "Rockchip AMP images";
                        rollback-index = <0x0>;
                        // Load image, only "mcu" in this example
                        loadables = "mcu";
                        signature {
                                algo = "sha256,rsa2048";
                                padding = "pss";
                                key-name-hint = "dev";
                                sign-images = "loadables";
                        };
                };
        };
};
```

### 5.4 Solutions de démarrage pour différentes mémoires {#54-boot-solutions-for-different-memory}

Le SDK prend en charge les solutions de démarrage pour différents supports de stockage, tels que eMMC, Flash, cartes SD, etc. Cela permet aux développeurs de mieux utiliser les avantages des différents périphériques de stockage et de choisir la solution de stockage la plus appropriée selon les exigences spécifiques du projet.

#### 5.4.1 Démarrage à partir de eMMC / Flash {#541-booting-from-emmc--flash}

Les solutions Rockchip utilisent généralement eMMC / Flash comme périphérique de démarrage principal pour lancer le démarrage du système. Le firmware du noyau du système de démarrage et du système d'exploitation est stocké dans la puce eMMC/Flash. Le processus principal est le suivant :

1. Démarrage à la mise sous tension :

Lorsque la puce est allumée, elle exécute le code ROM de démarrage interne de l'appareil.

La ROM de démarrage est responsable du chargement du chargeur de démarrage en mémoire.

2. Chargeur de démarrage :

Le bootloader est un segment spécial de code situé dans la partition de démarrage du périphérique de stockage eMMC / Flash.

Le chargeur de démarrage est généralement U-Boot ou un chargeur de démarrage personnalisé fourni par Rockchip.

Le chargeur de démarrage est responsable de l'initialisation du matériel système, du chargement du noyau et du système de fichiers et du transfert du contrôle au noyau.

3. Chargement du noyau :

Le chargeur d'amorçage charge l'image du noyau Linux depuis la partition de démarrage du eMMC / Flash dans la mémoire.

Le chargeur de démarrage peut également charger le Device Tree Blob (DTB) et d’autres fichiers nécessaires.

4. Démarrage du noyau :

L'image du noyau chargée est décompressée en mémoire et commence son exécution.

Le noyau initialise le matériel, configure les interruptions, démarre le planificateur, etc.

Le noyau configure et identifie les périphériques matériels en fonction des informations provenant du Device Tree Blob (DTB).

Le noyau monte le système de fichiers racine pendant le démarrage. 5. Montage du système de fichiers :

Le noyau monte le système de fichiers racine à partir du eMMC / Flash selon les indications du bloc de périphériques (DTB).

Le système de fichiers racine peut être de types tels que ext4, FAT, etc.

Une fois le système de fichiers monté, le système peut accéder aux fichiers et répertoires du système de fichiers.

6. Initialisation de l'espace utilisateur :

Les scripts d'initialisation ou les services système sont responsables du démarrage des processus et des services de l'espace utilisateur.

Les processus et services de l'espace utilisateur peuvent démarrer des applications, des services réseau, etc., selon les besoins.

Pour plus de détails et de configurations, veuillez vous référer à la section Stockage du document intitulé « Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf ».

### 5.5 Guide de démarrage rapide {#55-quick-start-guide}

#### 5.5.1 Démarrage de la carte SD {#551-sd-card-boot}

Le démarrage de la carte SD est facilité par les outils de RK pour permettre le démarrage direct à partir d'une carte SD, ce qui facilite grandement le processus permettant aux utilisateurs de mettre à jour le micrologiciel de démarrage sans avoir besoin de reflasher le micrologiciel sur la mémoire interne de l'appareil. Les étapes détaillées de mise en œuvre sont les suivantes : graver le micrologiciel sur la carte SD et utiliser la carte SD comme stockage principal. Lorsque le contrôleur démarre à partir de la carte SD, le micrologiciel et les fichiers temporaires sont stockés sur la carte SD, permettant un fonctionnement normal quelle que soit la présence d'un stockage principal local.

Pour le processus de démarrage détaillé et les détails associés, veuillez vous référer aux descriptions de la section de démarrage de la carte SD dans les documents « Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf » et « Rockchip_Developer_Guide_SD_Boot_CN.pdf ».

### 5.6 Solution de démarrage rapide {#56-fast-boot-solution}

Le SDK prend en charge la solution de démarrage rapide du système. En utilisant un MCU hautes performances intégré au SoC, il aide le côté AP à effectuer certaines opérations de thread simples pendant la phase de démarrage, permettant ainsi l'exécution rapide des tâches opérationnelles.

#### 5.6.1 Solution de démarrage SPL {#561-spl-boot-solution}

La solution SPL fait référence à l'approche consistant à publier et à charger à l'avance le micrologiciel du MCU au stade SPL, réduisant ainsi le temps écoulé entre la mise sous tension et le chargement du micrologiciel du MCU.

En prenant le RK3562 comme exemple, le temps entre la puissance et la première opération de contrôle de la MCU peut être aussi rapide que 200mS.

La configuration détaillée de la solution de démarrage SPL est la suivante :

Le démarrage à l'étape SPL nécessite de modifier le RKTRUST/RK3562TRUST.ini sous le dépôt rkbin pour activer le MCU. Le firmware par défaut fonctionne à 0x08200000.

```text
MCU=bin/rk35/rk3562_mcu_v1.00.bin,0x08200000,okay
```

Sous le référentiel uboot, compilez avec la commande suivante :

```text
./make.sh rk3562 --spl-new
```

Le micrologiciel du MCU est regroupé dans le uboot.img, qui est responsable du chargement et de la publication par le SPL.

#### 5.6.2 Solution de démarrage à double stockage {#562-dual-storage-boot-solution}

La solution de stockage double se réfère à une configuration qui associe NOR avec eMMC, où le firmware MCU est stocké dans une petite mémoire Flash, et le firmware AP est placé dans le firmware eMMC. En raison du temps d'initialisation significativement plus court de Flash lors de la mise en puissance par rapport à eMMC, le firmware MCU peut être chargé plus rapidement.

Pour les configurations détaillées de la solution de double stockage, veuillez vous référer au document Rockchip Developer Guide Dual Storage CN.pdf.

## 6. Chapitre 6 Stratégie de communication {#6-chapter-6-communication-strategy}

### 6.1 Déclenchement d'interruptions inter-processeurs {#61-inter-processor-interrupt-triggering}

La stratégie de communication Rockchip AMP est mise en œuvre en utilisant des interruptions combinées à une mémoire partagée. Une fois que l'expéditeur a mis à jour les données dans la mémoire partagée, il déclenche une interruption pour informer le destinataire de les traiter. Actuellement, trois méthodes de déclenchement d'interruptions inter-processeurs sont proposées : le déclenchement d'interruptions de boîte aux lettres, le déclenchement d'interruptions logicielles et le déclenchement SGI. De plus, les systèmes hétérogènes multicœurs Rockchip fournissent également du matériel Spinlock pour des opérations atomiques fiables.

#### 6.1.1 Déclencheur d'interruption de boîte aux lettres {#611-mailbox-interrupt-trigger}

En utilisant le module RK Mailbox pour la communication inter-cœurs, il est possible de transmettre des données de registre de commande 32 bits et des données de registre de données 32 bits tout en déclenchant une interruption de boîte aux lettres.

```text
#ifdef PRIMARY_CPU
// Master interrupt handling, the function will be callback here
static void mbox_master_isr(int vector, void *param)
{
    HAL_MBOX_IrqHandler(vector, pMBox);
    HAL_GIC_EndOfInterrupt(vector);
}
//  Interrupt Callback in the Mailbox
static void mbox_master_cb(struct MBOX_CMD_DAT *msg, void *args)
{
    uint32_t cpu_id;
    struct MBOX_CMD_DAT rx_msg = *msg;
    cpu_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    // Process the received 32-bit Command data and a 32-bit Data
    printf("mbox master: receive cpu-%ld cmd=0x%lx data=0x%lx\n", cpu_id, rx_msg.CMD, rx_msg.DATA);
}
#else
// Remote interrupt handling, the function will be callback here
static void mbox_remote_isr(int vector, void *param)
{
    HAL_MBOX_IrqHandler(vector, pMBox);
    HAL_GIC_EndOfInterrupt(vector);
}
static void mbox_remote_cb(struct MBOX_CMD_DAT *msg, void *args)
{
    uint32_t cpu_id;
    struct MBOX_CMD_DAT rx_msg = *msg;
    cpu_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    // Process the received 32-bit Command data and a 32-bit Data
    printf("mbox remote: receive cpu-%ld cmd=0x%lx data=0x%lx\n", cpu_id, rx_msg.CMD, rx_msg.DATA);
}
#endif
#ifdef PRIMARY_CPU
// Master side channel registration
static struct MBOX_CLIENT mbox_client2_m = { "mbox-cl2m", MBOX0_CH2_B2A_IRQn,
mbox_master_cb, (void *)MBOX_CH_2 };
static void mbox_master_test(void)
{
    struct MBOX_CLIENT *mbox_cl2m;
    struct MBOX_CMD_DAT tx_msg;
    uint32_t cpu_id;
    int ret = 0;
    cpu_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    mbox_cl2m = &mbox_client2_m;
    tx_msg.CMD = cpu_id & 0xFU;
    tx_msg.DATA = 0x12345678;
    /* Master core uses MBOX_A2B and remote core uses MBOX_B2A */
    HAL_MBOX_Init(pMBox, MBOX_A2B);
    ret = HAL_MBOX_RegisterClient(pMBox, MBOX_CH_2, mbox_cl2m);
    if (ret) {
        printf("mbox_cl2m register failed, ret=%d\n", ret);
    }
    HAL_IRQ_HANDLER_SetIRQHandler(MBOX0_CH2_B2A_IRQn, mbox_master_isr, NULL);
    HAL_GIC_Enable(MBOX0_CH2_B2A_IRQn);
    HAL_DelayMs(4000);
    printf("mbox master: send cmd=0x%lx data=0x%lx\n", tx_msg.CMD, tx_msg.DATA);
    // Send data, 32-bit Command data and a 32-bit Data
    HAL_MBOX_SendMsg(pMBox, MBOX_CH_2, &tx_msg);
}
#endif
#ifdef CPU2
// Remote side channel registration
static struct MBOX_CLIENT mbox_client2_r = { "mbox-cl2r", MBOX0_CH2_A2B_IRQn,
mbox_remote_cb, (void *)MBOX_CH_2 };
static void mbox_remote_test(void)
{
    struct MBOX_CLIENT *mbox_cl2r;
    struct MBOX_CMD_DAT tx_msg;
    uint32_t cpu_id;
    int ret = 0;
    cpu_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    mbox_cl2r = &mbox_client2_r;
    tx_msg.CMD = cpu_id & 0xFU;
    tx_msg.DATA = 0x98765432;
    /* Master core uses MBOX_A2B and remote core uses MBOX_B2A */
    HAL_MBOX_Init(pMBox, MBOX_B2A);
    ret = HAL_MBOX_RegisterClient(pMBox, MBOX_CH_2, mbox_cl2r);
    if (ret) {
        printf("mbox_cl2r register failed, ret=%d\n", ret);
    }
    HAL_IRQ_HANDLER_SetIRQHandler(MBOX0_CH2_A2B_IRQn, mbox_remote_isr, NULL);
    HAL_GIC_Enable(MBOX0_CH2_A2B_IRQn);
    HAL_DelayMs(2000);
    printf("mbox remote: send cmd=0x%lx data=0x%lx\n", tx_msg.CMD, tx_msg.DATA);
    // Send data, 32-bit Command data and a 32-bit Data
    HAL_MBOX_SendMsg(pMBox, MBOX_CH_2, &tx_msg);
}
#endif
```

#### 6.1.2 Déclenchement d'une interruption logicielle {#612-software-interrupt-triggering}

Utilisation de l'interruption GIC SPI, qui est l'irq réservé dans les interruptions périphériques partagées, en envoyant activement un déclencheur en attente.

```text
static void soft_isr(int vector, void *param)
{
    printf("soft_isr, vector = %d\n", vector);
    HAL_GIC_EndOfInterrupt(vector);
}
static void softirq_test(void)
{
    HAL_IRQ_HANDLER_SetIRQHandler(RSVD0_IRQn, soft_isr, NULL);
    HAL_GIC_Enable(RSVD0_IRQn);
    // Trigger the software interrupt
    HAL_GIC_SetPending(RSVD0_IRQn);
}
```

#### 6.1.3 Déclenchement SGI {#613-sgi-triggering}

Utilisation de GIC SGI, c'est-à-dire déclenchement d'interruption logicielle. Étant donné que Linux SMP occupe 8 numéros d'interruption SGI non sécurisés, les 8 autres numéros d'interruption SGI sécurisés nécessitent une application spéciale. Par conséquent, la méthode de déclenchement SGI est couramment utilisée pour la synchronisation entre plusieurs cœurs esclaves.

```text
#define IPI_CPU0               0x01
#define IPI_CPU1               0x02
#define IPI_CPU2               0x04
#define IPI_CPU3               0x08
#define IPI_TO_TARGETLIST      0
#define IPI_TO_ALL_EXCEPT_SELF 1
static void ipi_sgi_isr(int vector, void *param)
{
    uint32_t cpu_id;
    cpu_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    if (cpu_id == 2) {
        HAL_DelayMs(1000);
    } else if (cpu_id == 3) {
        HAL_DelayMs(2000);
    }
    printf("ipi sgi: cpu_id=%ld vector = %d\n", cpu_id, vector);
    HAL_GIC_EndOfInterrupt(vector);
}
static void ipi_sgi_test(void)
{
    uint32_t cpu_id;
    cpu_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    HAL_IRQ_HANDLER_SetIRQHandler(IPI_SGI7, ipi_sgi_isr, NULL);
    HAL_GIC_Enable(IPI_SGI7);
    if (cpu_id == 1) {
        printf("ipi sgi: cpu_id=%ld test start\n", cpu_id);
        HAL_DelayMs(2000);
        // Trigger CPU0 SGI7 interrupt
        HAL_GIC_SendSGI(IPI_SGI7, 0, IPI_TO_ALL_EXCEPT_SELF);
        HAL_DelayMs(4000);
        HAL_GIC_SendSGI(IPI_SGI7, IPI_CPU3, IPI_TO_TARGETLIST);
        HAL_DelayMs(4000);
        HAL_GIC_SendSGI(IPI_SGI7, IPI_CPU3 | IPI_CPU2, IPI_TO_TARGETLIST);
        HAL_DelayMs(4000);
        HAL_GIC_SendSGI(IPI_SGI7, IPI_CPU3 | IPI_CPU2 | IPI_CPU0, IPI_TO_TARGETLIST);
    }
}
```

### 6.2 Solution d'interface de bas niveau {#62-low-level-interface-solution}

Le système hétérogène multicœur Rockchip fournit aux clients des interruptions intercœurs ouvertes + une interface de pilote sous-jacente à mémoire partagée. Pour les clients qui utilisent déjà des systèmes hétérogènes multicœurs, ils peuvent directement remplacer l'interface du pilote sous-jacent correspondante pour terminer le travail de portage de la plateforme.

RK AMP prend actuellement en charge les méthodes de déclenchement d'interruptions inter-cœurs telles que les interruptions de boîte aux lettres et logicielles, Linux ne prenant en charge que la suppression du cache pour la mémoire partagée, et le reste prend par défaut en charge la mise en cache.

Pour la méthode d'interruption de boîte aux lettres sous Linux, reportez-vous au code au chemin suivant : drivers/rpmsg/rockchip_rpmsg_mbox.c

Pour la méthode d'interruption logicielle sous Linux, reportez-vous au code au chemin suivant : drivers/rpmsg/rockchip_rpmsg_softirq.c

Pour RPMsg-Lite sous Bare-metal, reportez-vous au code au chemin suivant : hal/middleware/rpmsg-lite/lib/rpmsg_lite/porting/platform/RKXX/rpmsg_platform.c

Pour RPMsg-Lite sous RTOS, reportez-vous au code au chemin suivant : rtos/rockchip/common/drivers/rpmsg-lite/lib/rpmsg_lite/porting/platform/RKXX/rpmsg_platform.c

### 6.3 Solution du protocole RPMsg {#63-rpmsg-protocol-solution}

#### 6.3.1 Cadre standard {#631-standard-framework}

Rockchip fournit une solution de cadre standard pour le protocole RPMsg dans les systèmes hétérogènes multicœurs, avec le noyau Linux s'adaptant à RPMsg, RTOS et Bare-metal s'adaptant à RPMsg-Lite. Il définit l'interface binaire standard utilisée pour la communication entre les cœurs d'un système AMP.

RPMsg est un mécanisme de messagerie implémenté sur VirtIO, qui est une architecture générale d'implémentation d'E/S virtualisées, similaire aux cartes réseau virtuelles, aux disques virtuels, etc., qui utilisent tous cette technologie. Dans VirtIO, il est basé sur VirtIO-Ring, qui implémente la transmission/réception de données via la mémoire partagée, vring étant unidirectionnel ; un vring est uniquement utilisé pour envoyer des données au Remote Core, et un autre vring est utilisé pour recevoir des données du Remote Core.

Par conséquent, du point de vue global du framework, RPMsg est composé d'interruptions inter-cœurs entre le Master Core et le Remote Core, ainsi que de trois segments de mémoire partagée : vring0, vring1 et le tampon vdev.

![Illustration originale de la PMO Rockchip: 6.3.1 Cadre standard — 76](/docs/rockchip-amp/assets/en-p076-fig01.webp)

#### 6.3.2 Processus de communication {#632-communication-process}

Dans RPMsg, les cœurs maître et distant communiquent via des interruptions et de la mémoire partagée, le cœur maître étant responsable de la gestion de la mémoire. Il existe deux tampons, USED et AVAIL, pour chaque sens de communication, qui peuvent être divisés en segments selon le format du message RPMsg, et ces blocs mémoire peuvent être liés pour former un anneau.

![Illustration originale de la PMO Rockchip: 6.3.2 Processus de communication — 77](/docs/rockchip-amp/assets/en-p077-fig01.webp)

Ainsi, lorsque le coeur maître et le coeur distant communiquent :

1. Le Master Core, lors de l'envoi, obtient un tampon de vring0(USED), puis remplit le message selon le protocole RPMsg.

2. La mémoire tampon traitée est liée à vring1(AVAIL).

3. Une interruption est déclenchée pour informer le Remote Core qu'il y a des données à traiter.

![Illustration originale de la PMO Rockchip: 6.3.2 Processus de communication — 77](/docs/rockchip-amp/assets/en-p077-fig02.webp)

De même, lorsque le core distant a besoin de communiquer avec le core maître :

1. Le cœur distant obtient un tampon de vring1(AVAIL) en fonction de la file d'attente, puis remplit le message selon le protocole RPMsg.

2. La mémoire tampon traitée est liée à vring0(USED).

3. Une interruption est déclenchée pour informer le Master Core qu'il y a des données à traiter.

![Illustration originale de la PMO Rockchip: 6.3.2 Processus de communication — 78](/docs/rockchip-amp/assets/en-p078-fig01.webp)

Une fois le transfert du message terminé, le tampon utilisé est libéré et attend l'envoi des données suivantes. Lorsque le core distant envoie, le processus est à l'opposé du processus d'envoi du core maître. Les données partagées pendant la communication sont placées dans le tampon vdev.

La longueur maximale des données que RPMsg peut envoyer à la fois dépend de la longueur de la charge utile, qui est de 512 octets par défaut dans le SDK. Étant donné que RPMsg dispose également d'un en-tête de données de 16 octets, le volume de données maximum pouvant être transféré en une seule fois est de 496 octets. Pour plus de détails, reportez-vous à drivers/rpmsg/virtio_rpmsg_bus.c.

![Illustration originale de la PMO Rockchip: 6.3.2 Processus de communication — 78](/docs/rockchip-amp/assets/en-p078-fig02.webp)

#### 6.3.3 Adaptation des messages RPM {#633-rpmsg-adaptation}

##### 6.3.3.1 Adaptation RPMsg du noyau Linux {#6331-linux-kernel-rpmsg-adaptation}

La structure principale du code de Linux Kernel RPMsg est la suivante :

![Illustration originale de Rockchip AMP: 6.3.3.1 Adaptation du noyau Linux RPMsg — 79](/docs/rockchip-amp/assets/en-p079-fig01.webp)

kernel/drivers/rpmsg/rockchip_rpmsg_mbox.c est un pilote enregistré sur le Platform Bus, enregistrant également un périphérique sur le VirtIO Bus. Il implémente la couche physique basée sur l'interruption intercœur de la boîte aux lettres et l'interface du pilote sous-jacente à la mémoire partagée.

kernel/drivers/rpmsg/rockchip_rpmsg_softirq.c est également un pilote enregistré sur le Platform Bus, enregistrant également un périphérique sur le VirtIO Bus. Il implémente la couche physique basée sur l'interruption inter-cœur softirq et l'interface du pilote sous-jacente à la mémoire partagée.

kernel/drivers/rpmsg/virtio_rpmsg_bus.c est un pilote enregistré sur le bus VirtIO, enregistrant un périphérique sur le bus RPMsg. VirtIO et Virtqueue sont la couche MAC (MAC Layer) choisie pour le protocole général RPMsg.

kernel/drivers/rpmsg/rpmsg_core.c crée le bus RPMsg et fournit l'interface de la couche de transport (Transport Layer).

kernel/drivers/rpmsg/rockchip_rpmsg_test.c fournit un exemple simple de création de canaux de communication inter-cœurs et de transmission et de réception de données.

Prise en charge des ATS RPMsg

Le noyau Linux prend également en charge le montage de RPMsg en tant que périphérique TTY. Le principe et la structure logicielle sont cohérents avec Linux susmentionné. Le RPMsg côté Linux fait généralement office de maître. Lors de la connexion avec Remote, un point de terminaison doit être créé. Un canal permet la création de plusieurs points de terminaison, et différents points de terminaison sont créés via le nom du serveur (nom du service) envoyé par le nom du serveur (nom du service). Autrement dit, lorsque le nom du serveur local (nom du service local) sous Linux (Maître) correspond au nom du serveur envoyé par le Remote distant, deux terminaux pouvant communiquer entre eux sont créés aux deux extrémités du canal (canal).

Comme indiqué en kernel/drivers/rpmsg/rockchip_rpmsg_test.c :

```text
static struct rpmsg_device_id rockchip_rpmsg_test_id_table[] = {
    { .name = "rpmsg-ap3-ch0" },
    { .name = "rpmsg-mcu0-test" },
    { .name = "rpmsg-perf-bw-test" },
    { .name = "rpmsg-perf-pingpong-bw-test" },
    { .name = "rpmsg-latency-test" },
    { /* sentinel */ },
};
```

Dans kernel/drivers/rpmsg/rockchip_rpmsg_test.c, les noms de serveur (noms de service) ci-dessus sont déclarés, et une fois l'extrémité distante liée, un lien peut être créé en envoyant le nom de serveur correspondant. Lorsque le nom correspond, la fonction de sonde est appelée.

Le principe de RPMsg TTY est également le même. Après avoir activé la configuration, la fin distante envoie un nom de serveur correspondant, et la fonction de sonde est appelée par le Linux RPMsg après avoir reçu le nom correspondant, et en même temps, enregistre RPMsg comme un périphérique TTY. Une fois l'enregistrement réussi, le nœud /dev/ttyRPMSG peut être trouvé.

L'exemple de création de TTY est le suivant :

Après la création du terminal par Remote en bout, il envoie le nom du serveur "rpmsg-tty" en utilisant rpmsg_ns_announce:

```text
ept = rpmsg_lite_create_ept(instance, RPMSG_HAL_REMOTE_TEST3_EPT, remote_ept_cb, info);
rpmsg_ns_announce(instance, ept, "rpmsg-tty", RL_NS_CREATE);
```

kernel/drivers/tty/rpmsg_tty.c

```text
static struct rpmsg_device_id rpmsg_driver_tty_id_table[] = {
    { .name = "rpmsg-tty" },
    { },
};
```

##### 6.3.3.2 Adaptation RPMsg-Lite {#6332-rpmsg-lite-adaptation}

RPMsg-Lite est une solution open source tierce avec une structure similaire à Linux RPMsg.

La structure principale du code de RPMsg-Lite est la suivante :

![Illustration originale de la puce de roche AMP: 6.3.3.2 Adaptation RPMsg-Lite — 81](/docs/rockchip-amp/assets/en-p081-fig01.webp)

L'implémentation de RPMsg-Lite peut être divisée en trois composants, dont deux sont facultatifs. Le composant principal est situé en rpmsg_lite.c. Les deux composants facultatifs sont utilisés pour implémenter l'API de blocage de réception (dans rpmsg_queue.c) et le point de terminaison du service de noms, qui est utilisé pour créer et déclarer des nœuds de point de terminaison (dans rpmsg_ns.c).

L'accès mémoire réel est implémenté en virtqueue.c, qui définit principalement les structures de données utilisées pour gérer l'utilisation de la mémoire partagée, comme vring ou virtqueue.

La partie portage se compose de deux couches : environnement et plate-forme. L'environnement sera mis en œuvre séparément pour chaque environnement, comme l'environnement de métaux nus dans rpmsg_env_bm.c et l'environnement RT-Thread dans rpmsg_env_rt_thread.c. Bien sûr, les développeurs peuvent également se référer à cette partie du code pour mettre en œuvre le support d'un RTOS spécifié. La plate-forme est implémentée en rpmsg_platform.c, principalement pour interrompre la configuration et le déclenchement, comme introduit ci-dessus, différentes interruptions (MailBox ou soft interruptions) peuvent être utilisées à ce stade. S'il y a des décalages d'adresses cache ou mémoire partagée, des opérations spécifiques doivent également être effectuées dans la plateforme. RPMsg-Lite peut se référer à:

![Illustration originale de la puce de roche AMP: 6.3.3.2 Adaptation RPMsg-Lite — 82](/docs/rockchip-amp/assets/en-p082-fig01.webp)

##### 6.3.3.3 Adaptation RPMsg-Lite du MCU {#6333-mcu-rpmsg-lite-adaptation}

Les MCU utilisent également RPMsg-Lite, et il est important de noter qu'en raison de la cartographie de la mémoire sur les MCU, si vous souhaitez changer l'adresse de la mémoire partagée, vous devrez reconfigurer uboot et rpmsg_platform.c. Actuellement, la mémoire partagée pour RPMsg est entièrement sous unCache, donc il n'est pas nécessaire de rafraîchir la cache pour assurer la cohérence des données de mémoire. Pour les plateformes avec MCUs, il suffit de faire attention à la cartographie de l'adresse mémoire partagée, qui est typiquement initialisée dans Uboot.

L'adresse de départ de la RAM du MCU est transmise par la configuration ITS et présente un décalage par rapport à l'adresse physique réelle. Par conséquent, l'adresse de mémoire partagée vue par le MCU et l'adresse physique réelle présentent également un décalage. Il est recommandé de placer l'adresse de mémoire partagée après le MCU pour faciliter les opérations ultérieures.

En prenant RK3562 comme exemple, la description du registre peut se référer à la documentation de la MLT. La configuration actuelle de l'adresse partagée SDK est à 0x07C00000, avec une taille de 0x500000. L'adresse de démarrage de la RAM MCU est passée par ITS à Uboot et configurée comme 0x7b00000. Par conséquent, dans le fichier u-boot/arch/arm/mach- rockchip/rk3562/rk3562.c:

```text
int fit_standalone_release(char *id, uintptr_t entry_point)
{
    /* bus m0 configuration: */
    /* open hclk_dcache / hclk_icache / clk_bus m0 rtc / fclk_bus_m0_core */
    writel(0x03180000, TOP_CRU_BASE + TOP_CRU_GATE_CON23);
    /* open bus m0 sclk / bus m0 hclk / bus m0 dclk */
    writel(0x00070000, TOP_CRU_BASE + TOP_CRU_CM0_GATEMASK);
    /* * mcu_cache_peripheral_addr * The uncache area ranges from 0x7c00000 to 0xffb400000 * and contains rpmsg shared memory */
    /* Here, 0x07c00000 to 0xffb40000 are all set to uncache to ensure shared memory is in uncache */
    writel(0x07c00000, SYS_GRF_BASE + SYS_GRF_SOC_CON5);
    writel(0xffb40000, SYS_GRF_BASE + SYS_GRF_SOC_CON6);
    /* Configure the starting address of MCU RAM */
    sip_smc_mcu_config(ROCKCHIP_SIP_CONFIG_BUSMCU_0_ID,
               ROCKCHIP_SIP_CONFIG_MCU_CODE_START_ADDR,
               0xffff0000 | (entry_point >> 16));
    /* release dcache / icache / bus m0 jtag / bus m0 */
    writel(0x03280000, TOP_CRU_BASE + TOP_CRU_SOFTRST_CON23);
    /* release pmu m0 jtag / pmu m0 */
    /* writel(0x00050000, PMU1_CRU_BASE + PMU1_CRU_SOFTRST_CON02); */
    return 0;
}
```

Dans les amp.its du MCU :

```text
/* * Copyright (C) 2023 Rockchip Electronics Co., Ltd * * SPDX-License-Identifier: GPL-2.0 */
/dts-v1/;
/ {
    description = "Rockchip AMP FIT Image";
    #address-cells = <1>;
    images {
        mcu {
            description  = "mcu";
            data         = /incbin/("./mcu.bin");
            type         = "standalone";    // must be "standalone"
            compression  = "none";
            arch         = "arm";        // "arm64" or "arm", the same as U-Boot state
            load         = <0x07b00000>; //MCU RAM starting address
            udelay       = <1000000>;
            hash {
                algo = "sha256";
            };
        };
    };
    configurations {
        default = "conf";
        conf {
            description = "Rockchip AMP images";
            rollback-index = <0x0>;
            loadables = "mcu";
            signature {
                algo = "sha256,rsa2048";
                padding = "pss";
                key-name-hint = "dev";
                sign-images = "loadables";
            };
        };
    };
};
```

Dans la configuration gcc_bus_m0.ld, on peut voir que l'adresse mémoire partagée est une adresse offset :

```text
/* SPDX-License-Identifier: BSD-3-Clause */
/* * Copyright (c) 2023 Rockchip Electronics Co., Ltd. */
MEMORY
{
    # RAM starting address, actual physical address 0x07b00000
    RAM(rxw) : ORIGIN = 0x00000000, LENGTH = 0x100000
    # RPMsg shared memory address, actual physical address 0x07c00000
    LINUX_RPMSG (rxw) : ORIGIN = 0x00100000, LENGTH = 0x00500000
}
```

Dans le même temps, le maître est responsable de la gestion de la mémoire, le MCU faisant office d'extrémité distante. L'adresse tampon obtenue à partir du vring est l'adresse physique réelle, donc un traitement de décalage est requis lors de l'envoi/réception. veuillez vous référer à rpmsg_platform.c.

```text
#ifdef HAL_MCU_CORE
/* MCU offset address */
#ifdef HAL_CACHE_DECODED_ADDR_BASE
#define RL_PHY_MCU_OFFSET HAL_CACHE_DECODED_ADDR_BASE
#else
#define RL_PHY_MCU_OFFSET (0U)
#endif
#endif
/** * platform_patova * * Dummy implementation * */
void *platform_patova(uint32_t addr)
{
#ifdef HAL_MCU_CORE
    addr -= RL_PHY_MCU_OFFSET;
#endif
    return ((void *)(char *)addr);
}
```

### 6.4 Configuration de la compilation RPMsg {#64-rpmsg-compilation-configuration}

#### 6.4.1 Noyau + RT-Thread {#641-kernel--rt-thread}

Configuration du noyau :

```text
## Chapter-6 Enable MailBox support
CONFIG_MAILBOX=y
CONFIG_ROCKCHIP_MBOX=y
## Chapter-6 MailBox interrupt triggering
CONFIG_RPMSG_ROCKCHIP_MBOX=y
CONFIG_RPMSG_VIRTIO=y
```

Activer la prise en charge TTY :

```text
CONFIG_RPMSG_TTY=y
```

Configuration RT-Thread : Exécutez scons --menuconfig

```text
## Chapter-6 Enable RPMsg-Lite support
CONFIG_RT_USING_RPMSG_LITE=y
## Chapter-6 Enable Linux+RTT RPMsg
CONFIG_RT_USING_LINUX_RPMSG=y
```

#### 6.4.2 Noyau + HAL {#642-kernel--hal}

Configuration du noyau :

```text
## Chapter-6 Enable MailBox support
CONFIG_MAILBOX=y
CONFIG_ROCKCHIP_MBOX=y
## Chapter-6 MailBox interrupt trigger
CONFIG_RPMSG_ROCKCHIP_MBOX=y
CONFIG_RPMSG_VIRTIO=y
```

Configuration HAL : HAL active par défaut la prise en charge de RPMSG. Pour plus de détails sur la façon d'activer la démo de test à l'aide de HAL, reportez-vous à la section Exemple de test RPMsg.

```text
// Enable in test_demo.c
#define RPMSG_LINUX_TEST
```

#### 6.4.3 RT-Thread + HAL {#643-rt-thread--hal}

Configuration RT-Thread : Exécuter scons --menuconfig

```text
## Chapter-6 Enable RPMsg-Lite support
CONFIG_RT_USING_RPMSG_LITE=y
```

### 6.5 Exemple de test RPMsg {#65-rpmsg-testing-example}

#### 6.5.1 Noyau + RT-Thread {#651-kernel--rt-thread}

Le cadre de communication entre processeurs RPMSG du noyau, avec l'adaptation sous-jacente à l'approche VirtIO. Les principaux chemins de code sont les suivants:

```text
kernel/drivers/rpmsg/rpmsg_core.c
kernel/drivers/rpmsg/virtio_rpmsg_bus.c
kernel/drivers/rpmsg/rockchip_rpmsg_softirq.c
kernel/include/linux/rpmsg/rockchip_rpmsg.h
```

##### 6.5.1.1 Mémoire partagée {#6511-shared-memory}

En prenant la démo fournie par le SDK comme exemple, allouez 5 M de mémoire partagée pour RPMSG, où 4 M sont pour VRING BUFFER et 1 M pour VDEV BUFFER.

Étant donné que le code rpmsg actuel du noyau est configuré pour partager la mémoire comme non mis en cache par défaut, les deux extrémités sont définies comme non mises en cache par défaut.

Chemin du noyau : SDK/kernel/arch/arm64/boot/dts/rockchip/rkxxxx-amp.dtsi

```text
reserved-memory {
    #address-cells = <2>;
    #size-cells = <2>;
    ranges;
    /* remote amp core address */
    amp_reserved: amp@2e00000 {
        reg = <0x0 0x2e00000 0x0 0x1200000>;
        no-map;
    };
    rpmsg_reserved: rpmsg@7c00000 {
        reg = <0x0 0x07c00000 0x0 0x400000>;
        no-map;
    };
    rpmsg_dma_reserved: rpmsg-dma@8000000 {
        compatible = "shared-dma-pool";
        reg = <0x0 0x08000000 0x0 0x100000>;
        no-map;
    };
};
```

Chemin RTT : SDK/rtos/bsp/rockchip/rk3308-32/board/common/board_base.c

```text
1.MMU is mapped as unCache
    {LINUX_SHMEM_BASE, LINUX_SHMEM_BASE + LINUX_SHMEM_SIZE - 1, LINUX_SHMEM_BASE,
UNCACHED_MEM},
```

S'il existe une exigence concernant la vitesse de transmission des données de rpmsg, la mémoire partagée peut être configurée comme pouvant être mise en cache. Par exemple, à condition que tous les processeurs du rk3576 soient fixés à 1416 MHz et que la fréquence DDR soit 2112 MHz, lorsque la mémoire partagée est configurée comme non mise en cache, la bande passante mesurée du côté noyau envoyant au côté rtt recevant est 77 MB/s. Lorsque la mémoire partagée est configurée comme pouvant être mise en cache, la bande passante mesurée est de 1880 MB/s.

Préférez des attributs de cache cohérents aux deux extrémités. Si Linux utilise de la mémoire pouvant être mise en cache et que RTT utilise de la mémoire non mise en cache, Linux doit nettoyer ses données écrites avant que RTT ne les consomme. Avant que Linux ne lise les données écrites en RTT, Linux doit invalider les lignes de cache obsolètes. Coordonnez ces opérations avec la propriété du tampon et la mise en œuvre réelle du SDK.

Si la mémoire partagée doit être configurée comme pouvant être mise en cache, le code de la structure du pilote rpmsg doit être modifié.

Chemin du noyau : SDK/kernel/drivers/rpmsg/virtio_rpmsg_bus.c

Remplacer le dma_alloc_coherent par le ioremap_cache. Parmi eux, addr est l'adresse de rpmsg_dma_reserved.

```text
--- a/drivers/rpmsg/virtio_rpmsg_bus.c
+++ b/drivers/rpmsg/virtio_rpmsg_bus.c
@@ -913,9 +913,7 @@ static int rpmsg_probe(struct virtio_device *vdev)
        total_buf_space = vrp->num_bufs * vrp->buf_size;
        /* allocate coherent memory for the buffers */
-       bufs_va = dma_alloc_coherent(vdev->dev.parent,
-                                    total_buf_space, &vrp->bufs_dma,
-                                    GFP_KERNEL);
+       bufs_va = ioremap_cache(addr, total_buf_space);
```

Chemin RTT : SDK/rtos/bsp/rockchip/rkxxxx/board/common/board_base.c

```text
struct mem_desc platform_mem_desc[] =
{
#if (defined(LINUX_RPMSG_VRING_BASE) && defined(LINUX_RPMSG_BUFF_BASE))
    {LINUX_RPMSG_VRING_BASE, LINUX_RPMSG_VRING_BASE + LINUX_RPMSG_VRING_SIZE,
LINUX_RPMSG_VRING_BASE, NORMAL_NOCACHE_MEM},
    {LINUX_RPMSG_BUFF_BASE, LINUX_RPMSG_BUFF_BASE + LINUX_RPMSG_BUFF_SIZE,
LINUX_RPMSG_BUFF_BASE, NORMAL_MEM},
#endif
}
```

La mémoire partagée rpmsg est divisée en la zone vring et la zone buff_pool. La zone buff_pool stocke les paquets de données réels, et la zone vring stocke les adresses des paquets de données pour la gestion. L'accès aux données se produit principalement dans la zone buff_pool. Ici seule la zone buff_pool est configurée comme cacheable. Dans le code, LINUX_RPMSG_VRING_BASE correspond à l'adresse rpmsg_reserved du noeud arborescente de périphérique, c'est-à-dire la zone vring, et LINUX_RPMSG_BUFF_BASE correspond à l'adresse rpmsg_dma_reserved, c'est-à-dire la zone buff_pool.

##### 6.5.1.2 Démo de test {#6512-testing-demo}

###### 6.5.1.2.1 Démo du noyau {#65121-kernel-demo}

Modifier le fichier de configuration dans le projet Kernel au noyau/arch/arm64/configs/xxxx_defconfig .

```text
CONFIG_RPMSG_ROCKCHIP_TEST
```

Ou configurez via l'interface menuconfig :

```text
## Chapter-6 Open the configuration interface
make ARCH=arm64 rkxxxx_linux_defconfig
make ARCH=arm64 menuconfig
    # Enable the following macro switch
    CONFIG_RPMSG_ROCKCHIP_TEST
## Chapter-6 Save the configuration
make ARCH=arm64 savedefconfig
cp defconfig arch/arm64/configs/rkxxxx_linux_defconfig
```

Chemin de démonstration du noyau : kernel/drivers/rpmsg/rockchip_rpmsg_test.c

```text
1. Main process of the demo
static struct rpmsg_driver rockchip_rpmsg_test = {
    .drv.name   = KBUILD_MODNAME,
    .drv.owner  = THIS_MODULE,
    .id_table   = rockchip_rpmsg_test_id_table,
    .probe      = rockchip_rpmsg_test_probe,
    .callback   = rockchip_rpmsg_test_cb,
    .remove     = rockchip_rpmsg_test_remove,
};
2. rockchip_rpmsg_test_id_table
/* Wait for remote core announce a new ept name from the master core, and if it matches the name in the following list, enter the probe function */
static struct rpmsg_device_id rockchip_rpmsg_test_id_table[] = {
    { .name = "rpmsg-ap3-ch0" },
    { .name = "rpmsg-mcu0-test" },
    { /* sentinel */ },
};
3. rockchip_rpmsg_test_probe
static int rockchip_rpmsg_test_probe(struct rpmsg_device *rp)
{
    int ret, size;
    uint32_t master_ept_id, remote_ept_id;
    struct instance_data *idata;
    master_ept_id = rp->src;
    remote_ept_id = rp->dst;
    dev_info(&rp->dev, "new channel: 0x%x -> 0x%x!\n", master_ept_id,
             remote_ept_id);
    /* probe send a message to the remote to let it know the master ept id */
    ret = rpmsg_send(rp->ept, LINUX_TEST_MSG_1, strlen(LINUX_TEST_MSG_1));
    if (ret) {
        dev_err(&rp->dev, "rpmsg_send failed: %d\n", ret);
        return ret;
    }
    /* Run the test */
    ret = rpmsg_sendto(rp->ept, LINUX_TEST_MSG_2, strlen(LINUX_TEST_MSG_2),
                       remote_ept_id);
    if (ret) {
        dev_err(&rp->dev, "rpmsg_send failed: %d\n", ret);
        return ret;
    }
    return 0;
}
4. rockchip_rpmsg_test_cb
static int rockchip_rpmsg_test_cb(struct rpmsg_device *rp, void *payload,
                                  int payload_len, void *priv, u32 src)
{
    int ret, size;
    uint32_t remote_ept_id;
    struct instance_data *idata = dev_get_drvdata(&rp->dev);
    /* After the master sends a message to the remote, the remote will also send a message back */
    remote_ept_id = src;
    dev_info(&rp->dev, "rx msg %s rx_count %d(remote_ept_id: 0x%x)\n",
            (char *)payload, ++idata->rx_count, remote_ept_id);
    /* Test to stop after receiving and sending 10000 messages */
    if (idata->rx_count >= MSG_LIMIT) {
        dev_info(&rp->dev, "Rockchip rpmsg test exit!\n");
        return 0;
    }
    /* After receiving data, send another message to the remote */
    ret = rpmsg_sendto(rp->ept, LINUX_TEST_MSG_2, strlen(LINUX_TEST_MSG_2),
                       remote_ept_id);
    if (ret)
        dev_err(&rp->dev, "rpmsg_send failed: %d\n", ret);
        return ret;
    }
```

La description détaillée des fonctions de l'interface est la suivante :

| Fonction | Descriptif |
| --- | --- |
| rpmsg_send() | Envoyer un message au processeur distant |
| rpmsg_sendto() | Envoyer un message au processeur distant avec un identifiant ept distant spécifié |

src identifie le point de terminaison local ; dst identifie le point de terminaison distant. Pour Master, src est le point de terminaison maître et dst est le point de terminaison distant ; pour Remote, les rôles sont inversés.

###### 6.5.1.2.2 Démo RTT {#65122-rtt-demo}

Configuration du menu de configuration : scons --menuconfig

```text
CONFIG_RT_USING_RPMSG_LITE=y
CONFIG_RT_USING_LINUX_RPMSG=y
CONFIG_RT_USING_COMMON_TEST_LINUX_RPMSG_LITE=y
```

Chemin de démonstration RTT : rtos/bsp/rockchip/common/tests/rpmsg_test.c

```text
static void rpmsg_linux_test(void)
{
    int j;
    uint32_t master_id, remote_id;
    struct rpmsg_info_t *info;
    struct rpmsg_block_t *block;
    rpmsg_queue_handle remote_queue;
    char *rx_msg = (char *)rt_malloc(RL_BUFFER_PAYLOAD_SIZE);
    uint32_t master_ept_id;
    uint32_t ept_flags;
    void *ns_cb_data;
    rpmsg_share_mem_check();
    master_id = MASTER_ID;
    remote_id = HAL_CPU_TOPOLOGY_GetCurrentCpuId();
    rt_kprintf("rpmsg remote: remote core cpu_id-%ld\n", remote_id);
    rt_kprintf("rpmsg remote: shmem_base-0x%lx shmem_end-%lx\n",
    RPMSG_LINUX_MEM_BASE, RPMSG_LINUX_MEM_END);
    info = malloc(sizeof(struct rpmsg_info_t));
    if (info == NULL) {
        rt_kprintf("info malloc error!\n");
        while (1) {
            ;
        }
    }
    info->private = malloc(sizeof(struct rpmsg_block_t));
    if (info->private == NULL) {
        rt_kprintf("info malloc error!\n");
        while (1) {
            ;
        }
    }
    /* Initialize rpmsg endpoint */
    info->instance = rpmsg_lite_remote_init((void *)RPMSG_LINUX_MEM_BASE,
    RL_PLATFORM_SET_LINK_ID(master_id, remote_id), RL_NO_FLAGS);
    rpmsg_lite_wait_for_link_up(info->instance);
    rt_kprintf("rpmsg remote: link up! link_id-0x%lx\n",
               info->instance->link_id);
    rpmsg_ns_bind(info->instance, rpmsg_ns_cb, &ns_cb_data);
    remote_queue  = rpmsg_queue_create(info->instance);
    info->ept = rpmsg_lite_create_ept(info->instance,
    RPMSG_RTT_REMOTE_TEST3_EPT_ID, rpmsg_queue_rx_cb, remote_queue);
    /* The remote core announce a new ept name corresponding to the master end */
    ept_flags = RL_NS_CREATE;
    rpmsg_ns_announce(info->instance, info->ept,
    RPMSG_RTT_REMOTE_TEST_EPT3_NAME, ept_flags);
    /****************** rpmsg test run **************/
    for (j = 0; j < 100; j++)
    {
        rpmsg_queue_recv(info->instance, remote_queue,
                         (uint32_t *)&master_ept_id, rx_msg,
                         RL_BUFFER_PAYLOAD_SIZE, RL_NULL, RL_BLOCK);
    //    rpmsg_queue_recv_nocopy(remote_rpmsg, remote_queue, (uint32_t *)&src,
                                  (char **)&rx_msg, RL_NULL, RL_BLOCK);
        rt_kprintf("rpmsg remote: master_ept_id-0x%lx rx_msg: %s\n",
                   master_ept_id, rx_msg);
        rpmsg_lite_send(info->instance, info->ept, master_ept_id,
        RPMSG_RTT_TEST_MSG, strlen(RPMSG_RTT_TEST_MSG), RL_BLOCK);
    }
}
```

Description détaillée de la fonction d'interface :

| Fonction | Descriptif |
| --- | --- |
| rpmsg_lite_remote_init() | Initialisez l'extrémité distante RPMsg-lite. |
| rpmsg_queue_create() | Créez une file d'attente dans RPMsg-lite. |
| rpmsg_lite_create_ept() | Créez un point de terminaison. |
| rpmsg_queue_recv() | Les données reçues sont automatiquement copiées dans la zone tampon. |
| rpmsg_ns_bind() | Reliure à l'ept de service de nom (ept id 0x35 est spécifiquement pour le service de nom de passer les noms de nouveaux canaux). |
| rpmsg_ns_announce() | Annoncez le nouveau nom de l'ept distant. |
| rpmsg_lite_send() | Envoyez un message. |

###### 6.5.1.2.3 Journal de test réussi {#65123-successful-test-log}

Le noyau maître Linux RPMSG est monté avec succès et les impressions suivantes peuvent être observées :

```text
[    1.105178] rockchip-rpmsg 7c00000.rpmsg: Rockchip RPMSG platform probe.
[    1.105228] rockchip-rpmsg 7c00000.rpmsg: assigned reserved memory node rpmsg_dma@8000000
[    1.105239] rockchip-rpmsg 7c00000.rpmsg: rpdev vdev0: vring0 0x7c00000, vring1 0x7c08000
[    1.105720] virtio_rpmsg_bus virtio0: RPMSG host is online
```

Une fois que le noyau distant a lancé l'annonce du service de noms, le noyau maître Linux peut observer les impressions suivantes :

```text
[    1.105808] virtio_rpmsg_bus virtio0: creating channel rpmsg-ap3-ch0 addr 0xc3
[    1.105980] rockchip_rpmsg_test virtio0.rpmsg-ap3-ch0.-1.195: RPMSG master: new channel:
0x400 -> 0xc3!
```

Ici, rpmsg-ap3-ch0 est le nom de l'ept, 0x400 est l'identifiant de l'ept maître et 0xc3 est l'identifiant de l'ept distant.

Les résultats du test RT-Thread affichent les informations suivantes du journal de démarrage :

```text
[(3)0.101.712] rpmsg remote: remote core cpu_id-3
[(3)0.101.890] rpmsg remote: shmem_base-0x7c00000 shmem_end-8100000
[(3)0.506.840] rpmsg remote: link up! link_id-0x3
```

Les définitions du FLAG RPMSG sont les suivantes :

```text
/* RPMSG flag bit definition * bit 0: Set 1 to indicate remote processor is ready * bit 1: Set 1 to use reserved memory region as shared DMA pool * bit 2: Set 1 to use cached share memory as vring buffer */
#define RPMSG_REMOTE_IS_READY            BIT(0)
#define RPMSG_SHARED_DMA_POOL            BIT(1)
#define RPMSG_CACHED_VRING                BIT(2)
```

#### 6.5.2 RT-Thread + HAL {#652-rt-thread--hal}

La communication inter-cœurs RPMsg-lite dans RTOS est basée sur des interruptions inter-cœurs et une mémoire partagée. Un cadre standardisé est utilisé pour réaliser la communication entre plusieurs cœurs. Par défaut, le CPU 1 est configuré comme maître et les autres processeurs sont configurés comme distants.

##### 6.5.2.1 Mémoire partagée {#6521-shared-memory}

L'adresse de départ et la taille de la mémoire partagée RT-Thread

Allocation détaillée de la zone mémoire partagée

Voie: rtos/bsp/rockchip/rkxxxx-32/gcc_arm.ld.S

```text
.share_lock (NOLOAD):
    {
        . = ALIGN(64);
        PROVIDE(__spinlock_mem_start__ = .);
        . += __SPINLOCK_MEM_SIZE;
        PROVIDE(__spinlock_mem_end__ = .);
        . = ALIGN(64);
    } > SHMEM
   .share_rpmsg (NOLOAD):
    {
        . = ALIGN(0x1000);
        PROVIDE(__share_rpmsg_start__ = .);
        . += __SHARE_RPMSG_SIZE;
        PROVIDE(__share_rpmsg_end__ = .);
        . = ALIGN(0x1000);
    } > SHMEM
    .share_data :
    {
        . = ALIGN(64);
        PROVIDE(__share_data_start__ = .);
        KEEP(*(.share_data))
        PROVIDE(__share_data_end__ = .);
        . = ALIGN(64);
    } > SHMEM AT > DRAM
```

L'adresse de départ et la taille de la mémoire partagée HAL :

Allocation détaillée de la zone mémoire partagée

Voie: hal/project/rkxxxx/GCC/gcc_arm.ld.S

```text
.share_lock (NOLOAD) :
     {
         . = ALIGN(64);
         PROVIDE(__spinlock_mem_start__ = .);
         . += __SPINLOCK_MEM_SIZE;
         PROVIDE(__spinlock_mem_end__ = .);
         . = ALIGN(64);
     } > SHMEM
     .share_rpmsg (NOLOAD):
     {
         . = ALIGN(0x1000);
         PROVIDE(__share_rpmsg_start__ = .);
         . += SHRPMSG_SIZE; // Assuming SHRPMSG_SIZE is a typo and should be
__SHARE_RPMSG_SIZE
         PROVIDE(__share_rpmsg_end__ = .);
         . = ALIGN(0x1000);
     } > SHMEM
     .share_ramfs (NOLOAD):
     {
         . = ALIGN(0x1000);
         PROVIDE(__share_ramfs_start__ = .);
         . += SHRAMFS_SIZE;
         PROVIDE(__share_ramfs_end__ = .);
         . = ALIGN(0x1000);
     } > SHMEM
     .share_log (NOLOAD):
     {
         . = ALIGN(64);
         PROVIDE(__share_log0_start__ = .);
         . += SHLOG0_SIZE;
         PROVIDE(__share_log0_end__ = .);
         . = ALIGN(64);
         PROVIDE(__share_log1_start__ = .);
         . += SHLOG1_SIZE;
         PROVIDE(__share_log1_end__ = .);
         . = ALIGN(64);
         PROVIDE(__share_log2_start__ = .);
         . += SHLOG2_SIZE;
         PROVIDE(__share_log2_end__ = .);
         . = ALIGN(64);
         PROVIDE(__share_log3_start__ = .);
         . += SHLOG3_SIZE;
         PROVIDE(__share_log4_end__ = .); // Assuming there was a typo and the correct
symbol should be __share_log4_end__
         . = ALIGN(64);
     } > SHMEM
```

##### 6.5.2.2 Démo de test {#6522-testing-demo}

###### 6.5.2.2.1 Démo RTT {#65221-rtt-demo}

Chemin : SDK/rtos/bsp/rockchip/rkxxxx-32

Configuration du menu : scons --menuconfig

```text
CONFIG_RT_USING_RPMSG_LITE=y
CONFIG_RT_USING_COMMON_TEST_RPMSG_LITE=y
```

Chemin de démonstration RTT : rtos/bsp/rockchip/common/tests/rpmsg_test.c

Le code de base de RPMsg-lite est situé dans le répertoire : rtos/bsp/rockchip/common/drivers/rpmsg-lite. Les descriptions détaillées des fonctions d'interface sont les suivantes:

| Fonction | Descriptif |
| --- | --- |
| rpmsg_lite_master_init() | Initialisez l'extrémité principale RPMsg-lite |
| rpmsg_lite_remote_init() | Initialiser l'extrémité distante RPMsg-lite |
| rpmsg_lite_wait_for_link_up() | La fin de la télécommande RPMsg-lite attend que le lien d'initialisation soit réussi |
| rpmsg_queue_create() | Créer une file d'attente pour RPMsg-lite |
| rpmsg_lite_create_ept() | Créer un point de terminaison |
| rpmsg_queue_recv() | Copiez les données reçues dans le tampon local |
| rpmsg_queue_recv_nocopy() | Passer directement le pointeur des données reçues |
| rpmsg_lite_send() | Envoyer un message |

```text
Send a message
```

###### 6.5.2.2.2 Démo HAL {#65222-hal-demo}

Fichier : SDK/hal/project/rkxxxx/src/main.c

```text
#define TEST_DEMO
#define TEST_USE_RPMSG_INIT
```

Fichier : SDK/hal/project/rkxxxx/src/test_demo.c

```text
#define RPMSG_TEST
```

Chemin de démonstration HAL : hal/project/rkxxxx/src/test_demo.c

Le code de base de RPMsg-lite est situé dans le répertoire: hal/middleware/rpmsg-lite/. Voici les descriptions détaillées des fonctions d'interface :

| Fonction | Descriptif |
| --- | --- |
| rpmsg_lite_master_init() | Initialiser le côté maître RPMsg-lite |
| rpmsg_lite_remote_init() | Initialiser le côté distant RPMsg-lite |
| rpmsg_lite_wait_for_link_up() | L'extrémité distante RPMsg-lite attend que le lien d'initialisation réussisse |
| rpmsg_lite_create_ept() | Créer un point de terminaison |
| rpmsg_lite_send() | Envoyer un message |

###### 6.5.2.2.3 Résultats des tests {#65223-test-results}

Entrez la commande du port série dans le terminal série pour afficher les informations du journal.

```text
## Chapter-6 RPMSG Test Command
msh >rpmsg_master_test
## Chapter-6 Test Results
[(1)21.952.622] rpmsg probe remote cpu(0) ept(0x80008000) success!
[(1)22.031.235] rpmsg probe remote cpu(2) ept(0x80008002) success!
[(1)22.086.368] rpmsg probe remote cpu(3) ept(0x80008003) success!
[(1)22.086.410] rpmsg_master_send: master[1]-->remote[0], remote ept addr = 0x80008000
[(0)22.152.780]rpmsg_remote_recv: remote[0]<--master[1], master ept addr = 0x80000000
[(0)22.152.959]rpmsg_remote_send: remote[0]-->master[1], master ept addr = 0x80000000
[(1)22.153.616] rpmsg_master_recv: master[1]<--remote[0], remote ept addr = 0x80008000
[(1)22.154.272] rpmsg_master_send: master[1]-->remote[2], remote ept addr = 0x80008002
[(2)22.231.397]rpmsg_remote_recv: remote[2]<--master[1], master ept addr = 0x80000002
[(2)22.231.580]rpmsg_remote_send: remote[2]-->master[1], master ept addr = 0x80000002
[(1)22.232.237] rpmsg_master_recv: master[1]<--remote[2], remote ept addr = 0x80008002
[(1)22.232.893] rpmsg_master_send: master[1]-->remote[3], remote ept addr = 0x80008003
[(3)22.286.525]rpmsg_remote_recv: remote[3]<--master[1], master ept addr = 0x80000003
[(3)22.286.706]rpmsg_remote_send: remote[3]-->master[1], master ept addr = 0x80000003
[(1)22.287.363] rpmsg_master_recv: master[1]<--remote[3], remote ept addr = 0x80008003
[(1)22.288.017] rpmsg test OK!
```

## 7. Chapitre 7 Interruptions {#7-chapter-7-interrupts}

### 7.1 CPG Cortex-A {#71-cortex-a-gic}

Le Cortex-A GIC (Generic Interrupt Controller) est un module conçu pour gérer les demandes d'interruption. Sa fonction est de gérer et de distribuer différents types d'interruptions et de les envoyer au cœur du processeur pour exécuter les routines de service d'interruption correspondantes.

GIC peut être divisé en versions GICv2 et GICv3, et la situation de prise en charge des plates-formes de puces couramment utilisées est la suivante :

```text
SoC
```

| SoC | GICv2 | GICv3 |
| --- | --- | --- |
| RK3588 |  | ✔ |
| Rk3576 | ✔ |  |
| RK3568 |  | ✔ |
| RK3562 | ✔ |  |
| RK3358 | ✔ |  |
| RK3308 | ✔ |  |

```text
RK3308
```

Il existe trois types d'interruptions contenues dans le GIC :

1. SGI : numéros d'interruption 0 à 15, interruptions générées par logiciel, propres à chaque processeur.

2. PPI : numéros d'interruption 16 à 31, interruptions périphériques privées, privées à chaque processeur.

3. SPI : numéros d'interruptions à partir de 32, interruptions périphériques communes, partagées par tous les processeurs.

La combinaison des trois interruptions permet d'obtenir une variété d'applications riches. Dans le même temps, dans divers fichiers de configuration, différents groupes d'interruptions reçoivent également différents décalages de regroupement.

Les étapes d'utilisation des interruptions incluent les aspects suivants :

1. Configuration d'interruption GIC : configurez la priorité d'interruption correspondant au numéro d'interruption spécifié et quel processeur exécutera la routine de service d'interruption.

2. Enregistrement de la routine de service d'interruption GIC : enregistre la routine de service d'interruption correspondant au numéro d'interruption spécifié.

3. Activation de l'interruption GIC : activez l'interruption afin que le système puisse la recevoir et y répondre.

4. Configurez l'interruption du module périphérique pour permettre au module de générer des interruptions.

En prenant comme exemple la configuration des interruptions GPIO en RK3562 Bare-metal et RTOS, une brève introduction de la configuration est fournie.

#### 7.1.1 Configuration des interruptions GIC {#711-gic-interrupt-configuration}

Localiser la définition de la structure irqsConfig dans les environnements Bare-metal et RTOS :

RTOS : &lt;AMP_SDK&gt;/rtos/bsp/rockchip/rk3562/board/common/board_base.c

Bare-métal: &lt;AMP_SDK&gt;/hal/project/rk3562/src/main.c ou &lt;AMP_SDK&gt;/hal/project/rk3308/src/main.c , selon la macro utilisée pour la compilation, différentes configurations sont appliquées

La structure du code est la suivante :

```text
#define DEFAULT_IRQ_CPU 1 /* Points to the core of main system, modify according to actual situation */
struct GIC_AMP_IRQ_INIT_CFG irqsConfig[] = {
    GIC_AMP_IRQ_CFG_ROUTE(GPIO0_IRQn, 0xd0, CPU_GET_AFFINITY(0, 0)), /* Add a path for CPU0 to respond to CPU0 interrupts */
    GIC_AMP_IRQ_CFG_ROUTE(0, 0, CPU_GET_AFFINITY(DEFAULT_IRQ_CPU, 0)),   /* sentinel */
};
struct GIC_IRQ_AMP_CTRL irqConfig = {
    .cpuAff = CPU_GET_AFFINITY(DEFAULT_IRQ_CPU, 0),
    .defPrio = 0xd0,
    .defRouteAff = CPU_GET_AFFINITY(DEFAULT_IRQ_CPU, 0),
    .irqsCfg = &irqsConfig[0],
};
int main()
{
    HAL_GIC_Init(&irqConfig);
    // ......
}
```

Dans la configuration multisystème Bare-metal et RTOS, tous les systèmes partagent ce tableau.

Emplacements modifiables par l'utilisateur :

DEFAULT_IRQ_CPU : Le processeur qui répond à toutes les interruptions par défaut. Les interruptions non configurées dans irqsConfig sont toutes répondues par DEFAULT_IRQ_CPU.

GIC_AMP_IRQ_CFG_ROUTE(irqNum, Priorité, CPU_GET_AFFINITY(cpuID, cpuCluster) Description du paramètre :

```text
Description
```

| Paramètre | Descriptif |
| --- | --- |
| irqNum | Numéro d'interruption |
| Priorité | Priorité (utiliser la valeur par défaut, pas besoin de modifier) |
| cpuID | Le numéro du CPU qui répond à l'interruption |
| cpuCluster | CPU cluster, communément vu dans les systèmes grand.LITTLE. Pour RK3562, il est toujours 0 |

#### 7.1.2 Routine de service d'interruption du GIC {#712-gic-interrupt-service-routine}

##### 7.1.2.1 Routine de service d'interruption du GIC sans système d'exploitation {#7121-bare-metal-gic-interrupt-service-routine}

Voici une introduction simple de l'utilisation des interruptions GPIO, en prenant la broche GPIO0 C4 comme exemple pour régler une interruption sur le bord montant.

```text
// Main entry point for GPIO0 interrupt service routine
static void gpio_isr(int vector, void *param)
{
    // ......
    HAL_GPIO_IRQHandler(GPIO0, GPIO_BANK0);
    // ......
}
// Interrupt callback function for GPIO0 C4 pin
static HAL_Status c4_call_back(eGPIO_bankId bank, uint32_t pin, void *args)
{
    // ......
    return HAL_OK;
}
// Example of using GPIO interrupts
static void gpio_test(void)
{
    // ......
    /* Step 1: GIC Configuration */
    /* Set the GIC (GPIO0) interrupt service routine, enable the interrupt, and allow the system to receive module interrupts */
    HAL_IRQ_HANDLER_SetIRQHandler(GPIO0_IRQn, gpio_isr, NULL);
    HAL_GIC_Enable(GPIO0_IRQn);
    /* Step 2: Module Configuration */
    /* Set GPIO0 C4 as an input pin */
    HAL_GPIO_SetPinDirection(GPIO0, GPIO_PIN_C4, GPIO_IN);
    /* Set the interrupt type and callback function for GPIO0 C4, and enable the IO interrupt for GPIO0 C4 */
    HAL_IRQ_HANDLER_SetGpioIRQHandler(GPIO_BANK0, GPIO_PIN_C4, c4_call_back, NULL);
    HAL_GPIO_SetIntType(GPIO0, GPIO_PIN_C4, GPIO_INT_TYPE_EDGE_RISING);
    /* Enable the GPIO interrupt to allow the module to generate an interrupt */
    HAL_GPIO_EnableIRQ(GPIO0, GPIO_PIN_C4);
}
```

Dans l'exemple, la configuration de l'interruption est divisée en deux parties :

Configuration GIC : Réglez la fonction d'interruption de la réponse gpio_isr et activez le système pour recevoir des interruptions. Cette partie est commune à toutes les interruptions et possède une interface de configuration unifiée.

Configuration du module : configurez l'interruption du module pour générer un signal d'interruption vers le module GIC. Cette partie suit principalement les règles propres du module et est assez différente, nécessitant une référence détaillée à la documentation du module pour l'écriture du code.

Comme les interruptions GPIO sont partagées par 32 broches utilisant un seul signal d'interruption GPIO, l'exemple inclut la fonction HAL_GPIO_IRQHandler dans le service d'interruption pour envoyer la fonction de rappel pour la broche spécifique.

##### 7.1.2.2 Routine de service d'interruption RTOS GIC {#7122-rtos-gic-interrupt-service-routine}

Dans le RTOS, l'interface Bare-metal peut être utilisée, comme en témoigne l'enregistrement d'une routine de service d'interruption GIC Bare-metal. L'interface officielle encapsulée par le RTOS peut également être utilisée. De même, l'exemple de réglage d'un déclencheur d'interruption sur le bord montant en utilisant la broche C4 de GPIO0 est défini dans RTOS comme suit:

```text
// Example of using GPIO pin interrupts
void irq_callback(void *args)
{
    // .......
}
static void gpio_test(void)
{
    struct rt_device_pin_mode   pin_mode;
    rt_device_t pin_dev = rt_device_find("pin");
    rt_device_open(pin_dev, RT_DEVICE_FLAG_RDWR);
    pin_mode.pin = BANK_PIN(0, GPIO_PIN_C4); /* GPIO0_C4 */
    pin_mode.mode = PIN_MODE_INPUT;
    rt_device_control(pin_dev, 0, &pin_mode);
    rt_pin_attach_irq(pin_mode.pin, PIN_IRQ_MODE_RISING, irq_callback, RT_NULL);
    rt_pin_irq_enable(pin_mode.pin, PIN_IRQ_ENABLE);
}
```

Les modules peuvent varier considérablement, donc pour plus de détails, veuillez vous référer à la documentation officielle de RT-Thread.

### 7.2 Cortex-M NVIC {#72-cortex-m-nvic}

Le Cortex-M NVIC (Nested Vectored Interrupt Controller) est un composant essentiel du processeur pour la gestion des interruptions. Il est responsable de la gestion et de l'allocation des demandes d'interruption provenant de sources externes et internes, et de leur distribution au cœur de processeur approprié pour traitement.

Les plateformes prises en charge comprennent : RK3588, RK3576, RK3562, le noyau principal étant la série Cortex-M0.

La série Cortex-M0 peut prendre en charge jusqu'à 32 interruptions. Cela implique que des interruptions supplémentaires nécessitent une interrogation secondaire. Pour résoudre ce problème, le mécanisme INTMUX est introduit pour prendre en charge davantage d'interruptions, facilitant ainsi le développement de logiciels.

Les étapes d'utilisation des interruptions NVIC incluent les aspects suivants :

1. Initialisation d'interruption NVIC : initialisez la table de vecteurs d'interruption et le contrôleur NVIC.

2. Enregistrement de la routine de service d'interruption NVIC : enregistre la routine de service d'interruption correspondant au numéro d'interruption spécifié.

3. NVIC Interrupt Enable : activez l’interruption afin que le système puisse la recevoir et y répondre.

4. Configurez l'interruption du module périphérique pour permettre au module de générer des interruptions.

Pour exemple de configuration d'une interruption GPIO dans le RK3562 Bare-metal MCU et le RTOS MCU, une brève introduction est fournie sur la façon de le configurer.

#### 7.2.1 Initialisation de l'interruption NVIC {#721-nvic-interrupt-initialization}

Dans les environnements Bare-metal et RTOS, l'initialisation d'interruption NVIC a été incluse dans HAL_Init(); . Invoquer directement HAL_Init ou extraire séparément les opérations NVIC peuvent toutes deux réaliser l'initialisation.

```text
/* <AMP_SDK>/hal/lib/hal/src/hal_base.c */
HAL_Status HAL_Init(void)
{
#ifdef __CORTEX_M
#ifdef HAL_NVIC_MODULE_ENABLED
    /* Set Interrupt Group Priority */
    HAL_NVIC_Init();
    /* Set Interrupt Group Priority */
    HAL_NVIC_SetPriorityGrouping(NVIC_PRIORITYGROUP_DEFAULT);
#endif
#endif
    // .......
    return HAL_OK;
}
```

#### 7.2.2 Routine de service d'interruption NVIC {#722-nvic-interrupt-service-routine}

##### 7.2.2.1 Routine de service d'interruption du GIC sans système d'exploitation {#7221-bare-metal-gic-interrupt-service-routine}

Voici une brève introduction de la façon d'utiliser l'interruption GPIO avec un exemple de réglage de la broche C4 de GPIO0 pour déclencher sur le bord montant.

```text
// Main entry point for the GPIO0 interrupt service routine
static void gpio_isr(int vector, void *param)
{
    // ......
    HAL_GPIO_IRQHandler(GPIO0, GPIO_BANK0);
    // ......
}
// Interrupt callback function for the GPIO0 C4 pin
static HAL_Status c4_call_back(eGPIO_bankId bank, uint32_t pin, void *args)
{
    // ......
    return HAL_OK;
}
// Example of using GPIO pin interrupts
static void gpio_test(void)
{
    // ......
    /* Step 1: GIC Configuration */
    /* Set the NVIC (GPIO0) interrupt service routine and enable the interrupt to allow the system to receive module interrupts */
    HAL_INTMUX_SetIRQHandler(GPIO1_IRQn, gpio_isr, NULL);
    HAL_INTMUX_EnableIRQ(GPIO1_IRQn);
    /* Step 2: Module Configuration */
    /* Set GPIO0 C4 as an input pin */
    HAL_GPIO_SetPinDirection(GPIO0, GPIO_PIN_C4, GPIO_IN);
    /* Set the interrupt type and callback function for GPIO0 C4, and enable the IO interrupt for GPIO0 C4 */
    HAL_IRQ_HANDLER_SetGpioIRQHandler(GPIO_BANK0, GPIO_PIN_C4, c4_call_back, NULL);
    HAL_GPIO_SetIntType(GPIO0, GPIO_PIN_C4, GPIO_INT_TYPE_EDGE_RISING);
    /* Enable the GPIO interrupt to allow the module to generate an interrupt */
    HAL_GPIO_EnableIRQ(GPIO0, GPIO_PIN_C4);
}
```

Dans l'exemple, la configuration de l'interruption est divisée en deux parties :

Configuration NVIC : Configurez la fonction de réponse d'interruption gpio_isr et activez la réception d'interruption du système. Cette partie est commune à toutes les interruptions et utilise une interface de configuration unifiée. Dans cette fonction, l'interface NVIC originale est encapsulée avec HAL_INTMUX*** en raison de l'utilisation du mécanisme INTMUX, et elle est utilisée de la même manière que la fonction NVIC originale.

Configuration du module : configurez l'interruption du module pour permettre au module de générer un signal d'interruption vers le module NVIC. Cette partie suit principalement les règles propres au module, qui sont assez différentes et nécessitent une référence détaillée à la documentation du module pour l'écriture du code.

Comme l'interruption GPIO est partagée par 32 broches avec un seul signal d'interruption GPIO, la fonction HAL_GPIO_IRQHandler est ajoutée dans le service d'interruption pour envoyer la fonction de rappel pour la broche spécifique.

##### 7.2.2.2 Routine de service d'interruption RTOS NVIC {#7222-rtos-nvic-interrupt-service-routine}

Reportez-vous à la routine de service d'interruption RTOS GIC.

### 7.3 Contrôleur d'interruption RISC-V {#73-risc-v-interrupt-controller}

Le RISC-V IPIC (Integrated Programmable Interrupt Controller) est un composant essentiel du processeur utilisé pour gérer les interruptions. Il est responsable de la gestion et de l'allocation des demandes d'interruption provenant de sources externes et internes, et de leur distribution au cœur de processeur approprié pour traitement.

Les plateformes prises en charge comprennent : RK3568, le noyau principal étant la série RISC-V.

Le nombre maximum d'interruptions que la série RISC-V peut gérer est de 32. Cela signifie que des interruptions supplémentaires nécessitent une interrogation secondaire. Pour répondre à cela, le mécanisme INTMUX est introduit pour permettre davantage d'interruptions, facilitant ainsi le développement de logiciels.

Les étapes d'utilisation des interruptions IPIC incluent les aspects suivants :

1. Initialisation d'interruption IPIC : initialisez la table de vecteurs d'interruption et le contrôleur IPIC.

2. Enregistrement de la routine du service d'interruption IPIC : enregistre la routine du service d'interruption correspondant à un numéro d'interruption spécifié.

3. Activation de l'interruption IPIC : activez l'interruption afin que le système puisse la recevoir et y répondre.

4. Configurez l'interruption du module périphérique pour permettre au module de générer des interruptions.

Comme exemple de configuration d'une interruption GPIO dans RK3568 Bare-metal RISC-V et RTOS RISC-V, une brève introduction de la façon de la configurer est fournie.

#### 7.3.1 Initialisation de l'interruption IPIC {#731-ipic-interrupt-initialization}

Dans les environnements Bare-metal et RTOS, l'initialisation des interruptions IPIC a été incluse dans HAL_INTMUX_Init() . L'invocation directe de HAL_INTMUX_Init() ou l'extraction séparée des opérations IPIC peuvent toutes deux aboutir à l'initialisation.

```text
/* <AMP_SDK>/hal/lib/hal/src/hal_intmux.c */
HAL_Status HAL_INTMUX_Init(void)
{
    // .......
#ifdef HAL_RISCVIC_MODULE_ENABLED
    HAL_RISCVIC_Init();
#endif
    // .......
    return HAL_OK;
}
```

#### 7.3.2 Routine du service d'interruption IPIC {#732-ipic-interrupt-service-routine}

##### 7.3.2.1 Routine de service d'interruption du GIC sans système d'exploitation {#7321-bare-metal-gic-interrupt-service-routine}

Ci-dessous est une introduction simple de l'utilisation de l'interruption GPIO, en prenant la broche GPIO4 C5 comme exemple pour régler une gâchette d'interruption sur le bord montant.

```text
// The main entry for the GPIO0 interrupt service routine
static void gpio_isr(int vector, void *param)
{
    // ......
    HAL_GPIO_IRQHandler(GPIO4, GPIO_BANK4);
    // ......
}
// The interrupt callback function for the GPIO0 C4 pin
static HAL_Status c5_call_back(eGPIO_bankId bank, uint32_t pin, void *args)
{
    // ......
    return HAL_OK;
}
// Example of using GPIO interrupts
static void gpio_test(void)
{
    // ......
    /* Step 1: GIC Configuration */
    /* Set the interrupt service routine for IPIC (GPIO4), enable the interrupt, and allow the system to receive module interrupts */
    HAL_INTMUX_SetIRQHandler(GPIO4_IRQn, gpio_isr, NULL);
    HAL_INTMUX_EnableIRQ(GPIO4_IRQn);
    /* Step 2: Module Configuration */
    /* Set GPIO4 C5 as an input */
    HAL_GPIO_SetPinDirection(GPIO4, GPIO_PIN_C5, GPIO_IN);
    /* Set the interrupt type and callback function for GPIO4 C5, and enable the IO interrupt for GPIO4 C5 */
    HAL_IRQ_HANDLER_SetGpioIRQHandler(GPIO_BANK4, GPIO_PIN_C5, c5_call_back, NULL);
    HAL_GPIO_SetIntType(GPIO4, GPIO_PIN_C5, GPIO_INT_TYPE_EDGE_RISING);
    /* Enable the GPIO interrupt, allowing the module to generate an interrupt */
    HAL_GPIO_EnableIRQ(GPIO4, GPIO_PIN_C5);
}
```

Dans l'exemple, la configuration de l'interruption est divisée en deux parties :

Configuration IPIC : Configurez la fonction de réponse d'interruption gpio_isr et activez le système pour recevoir des interruptions. Cette partie est commune à toutes les interruptions et utilise une interface de configuration unifiée. Dans cette fonction, l'interface IPIC originale a été encapsulée avec HAL_INTMUX_Init , et elle est utilisée de la même manière que la fonction IPIC originale.

Configuration du module : configurez l'interruption du module pour générer un signal d'interruption pour le module IPIC. Cette partie suit principalement les règles propres au module, qui sont assez différentes, et nécessite une référence détaillée à la description du module pour le codage.

Puisque l'interruption GPIO est partagée par 32 broches avec un seul signal d'interruption GPIO, la fonction HAL_GPIO_IRQHandler a été ajoutée au service d'interruption pour envoyer la fonction de rappel pour la broche spécifique.

##### 7.3.2.2 Routine de service d'interruption RTOS IPIC {#7322-rtos-ipic-interrupt-service-routine}

Reportez-vous à la routine de service d'interruption RTOS GIC.

## 8. Chapitre 8 Modules {#8-chapter-8-modules}

### 8.1 eMMC {#81-emmc}

#### 8.1.1 HAL {#811-hal}

Selon le contrôleur matériel, le pilote eMMC est divisé en SDIO et SDHCI, avec code source situé dans hal/lib/src/ et hal/middleware/sdhci/ . HAL fournit des interfaces de lecture et d'écriture fondamentales. Prendre RK3568 comme exemple:

```text
#include "mmc_api.h"
#define TestSector   8
#define maxTestSector (TestSector * 4)
static int pWriteBuf[maxTestSector * 128];
static int pReadBuf[maxTestSector * 128];
static int userCapSize;
static int SdhciInit(void)
{
    int ioctlParam[5] = {0, 0, 0, 0, 0};
    int ret;
    sdmmc_init((void *)0xFE310000);
    ret = sdmmc_ioctrl(SDM_IOCTRL_REGISTER_CARD, ioctlParam);
    if (ret) {
        printf("eMMC init error!\n");
        return -1;
    }
    ret = sdmmc_ioctrl(SDM_IOCTR_GET_CAPABILITY, ioctlParam);
    if (ret) {
        printf("eMMC get capability error!\n");
        return -1;
    }
    userCapSize = ioctlParam[1];
}
static int SdhciTest(void)
{
    int i, j, loop = 0;
    int testEndLBA;
    int testLBA = 0;
    int testSecCount = 1;
    int printFlag;
    testEndLBA = userCapSize / 32;
    for (i = 0; i < (maxTestSector * 128); i++)
        pWriteBuf[i] = i;
    for (loop = 0; loop < 2; loop++) {
        HAL_DBG("---------Test loop = %d---------\n", loop);
        HAL_DBG("---------Test ftl write [Start]---------\n", "");
        testSecCount = 1;
        HAL_DBG("testEndLBA = %x\n", testEndLBA);
        HAL_DBG("testLBA = %x\n", testLBA);
        for (testLBA = 0x10000 + loop; (testLBA + testSecCount) < testEndLBA;) {
            sdmmc_write(testLBA, testSecCount, pWriteBuf);
            sdmmc_read(testLBA, testSecCount, pReadBuf);
            printFlag = testLBA & 0x1FF;
            if (printFlag < testSecCount)
                HAL_DBG("testLBA = %x\n", testLBA);
            for (j = 0; j < testSecCount * 128; j++) {
                if (pWriteBuf[j] != pReadBuf[j]) {
                    printf("write not match:row=%x, num=%x, write=%x, read=%x\n", testLBA, j, pWriteBuf[j], pReadBuf[j]);
                    while (1);
                }
            }
            testLBA += testSecCount;
            testSecCount++;
            if (testSecCount > maxTestSector)
                testSecCount = 1;
        }
        HAL_DBG("---------Test ftl check [Start]---------%s\n", "");
        testSecCount = 1;
        for (testLBA = 0x10000 + loop; (testLBA + testSecCount) < testEndLBA;) {
            sdmmc_read(testLBA, testSecCount, pReadBuf);
            printFlag = testLBA & 0x7FF;
            if (printFlag < testSecCount)
                HAL_DBG("testLBA = %x\n", testLBA);
            for (j = 0; j < testSecCount * 128; j++) {
                if (pWriteBuf[j] != pReadBuf[j]) {
                    printf("check not match:row=%x, num=%x, write=%x, read=%x\n", testLBA, j, pWriteBuf[j], pReadBuf[j]);
                    while (1);
                }
            }
            testLBA += testSecCount;
            testSecCount++;
            if (testSecCount > maxTestSector)
                testSecCount = 1;
        }
    }
    HAL_DBG("---------Test end---[End]------\n", "");
    return 0;
}
```

#### 8.1.2 RT-Thread {#812-rt-thread}

RT-Thread fournit une prise en charge du système de fichiers pour le pilote SDIO, le SDHCI offrant des interfaces de lecture et d'écriture de blocs de base.

Configuration SDIO : Entrée de configuration du menuconfig :

```text
RT-Thread Components  -->
    Device Drivers  -->
    [*] Using SD/MMC device drivers
RT_USING_SDIO=y
RT_USING_SDIO0=y
RT_USING_DMA=y
RT_USING_DMA_PL330=y
RT_USING_DMA0=y
```

Configuration SDHCI :

```text
RT_USING_SDHCI=y
```

Prise en charge du système de fichiers RT-Thread elm-fat : entrée de configuration du menuconfig :

```text
RT-Thread Components -->
    Device virtual file system  -->
    [*] Using device virtual file system
    [*]   Using mount table for file system /* Implement the corresponding registration partition table to enable automatic mounting of partitions on power-up */
    [*]   Enable elm-chan fatfs /* FAT file system */
      elm-chan's FatFs, Generic FAT Filesystem Module  -->
      (4096) Maximum sector size to be handled. /* Must be changed to 4096 for products with SPI Nor */
RT_USING_DFS=y
RT_SDCARD_MOUNT_POINT="/"
DFS_FILESYSTEMS_MAX=4
DFS_FILESYSTEM_TYPES_MAX=4
RT_USING_DFS_MNTTABLE=y
RT_USING_DFS_ELMFAT=y
RT_DFS_ELM_MAX_SECTOR_SIZE=4096
```

RT-Thread montera le système de fichiers dans le stockage selon le mount_table. Si le montage automatique du système de fichiers avec partitionnement est activé, vous pouvez ajouter les informations correspondantes d'enregistrement de partition dans mnt.c, par exemple, ajoutez la partition "root" au répertoire "/":

```text
const struct dfs_mount_tbl mount_table[] =
{
    {"root", "/", "elm", 0, 0},
    {0}
};
```

Si vous souhaitez concevoir votre propre processus de montage de système de fichiers, vous pouvez également réaliser le montage du système de fichiers avec le code suivant :

```text
dfs_mount("root", "/", "elm", 0, 0)
```

S'il n'y a pas de système de fichiers correspondant dans le eMMC, vous pouvez formater le système de fichiers et le monter :

```text
mkfs -t elm sd0      # Format sd0 as an elm-FAT file system
mount sd0 / elm      # Mount sd0 as elm-FAT in the / directory
```

Une fois le système de fichiers monté avec succès, vous pouvez faire fonctionner le système de fichiers via les commandes du port série pour vérifier la fonctionnalité du système de fichiers :

```text
## Chapter-8 Create a file in the root directory
echo "This is a test!" /test.txt
## Chapter-8 Check the directory
ls
Directory /:
test.txt
## Chapter-8 Check the file content
cat test.txt
This is a test!
```

#### 8.1.3 Noyau {#813-kernel}

Pour l'utilisation détaillée du noyau eMMC, vous pouvez vous référer au document intitulé « Rockchip_Developer_Guide_SDMMC_SDIO_eMMC_EN.pdf ».

### 8.2 UART {#82-uart}

#### 8.2.1 Configuration UART dans HAL {#821-uart-configuration-in-hal}

La configuration UART dans HAL comprend principalement les étapes suivantes :

1. Configurer IOMUX

2. Configurer l'interruption UART dans la table d'interruption

3. Appeler l'interface d'initialisation

Prendre RK3562 comme exemple:

```text
static void HAL_IOMUX_Uart7M1Config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK1,
                         GPIO_PIN_B3,
                         PIN_CONFIG_MUX_FUNC3);
    HAL_PINCTRL_SetIOMUX(GPIO_BANK1,
                         GPIO_PIN_B4,
                         PIN_CONFIG_MUX_FUNC3);
}
static struct GIC_AMP_IRQ_INIT_CFG irqsConfig[] = {
/* TODO: Config the irqs here. * GIC version: GICv2 */
    GIC_AMP_IRQ_CFG_ROUTE(UART7_IRQn, 0xd0, CPU_GET_AFFINITY(1, 0)),
    GIC_AMP_IRQ_CFG_ROUTE(0, 0, CPU_GET_AFFINITY(1, 0)),   /* sentinel */
};
void main(void)
{
    struct HAL_UART_CONFIG hal_uart_config = {
        .baudRate = UART_BR_1500000,
        .dataBit = UART_DATA_8B,
        .stopBit = UART_ONE_STOPBIT,
        .parity = UART_PARITY_DISABLE,
    };
    HAL_IOMUX_Uart7M1Config();
    HAL_UART_Init(&g_uart7Dev, &hal_uart_config);
}
```

#### 8.2.2 Configuration UART dans RT-Thread {#822-uart-configuration-in-rt-thread}

La configuration UART dans RT-Thread est principalement divisée en les étapes suivantes :

1. activer le support UART par scons --menuconfig

2. Configurer l'IOMUX correspondant

3. Configurez les informations g_uart_board, y compris le taux de baud, etc.

4. Configurer l'interruption UART dans la table d'interruption

Certains UART dans RT-Thread ont déjà été configurés comme décrit ci-dessus et peuvent être directement activés par scons --menuconfig . Prenez RK3562 par exemple, :

Entrée de configuration du menuconfig :

```text
RT-Thread rockchip RK3562 drivers  -->
    Enable UART  -->
    [*] Enable UART
    [*]   Enable UART0
## Chapter-8 UART0
RT_CONSOLE_DEVICE_NAME="uart0"
RT_USING_UART=y
RT_USING_UART0=y
## Chapter-8 UART7
RT_CONSOLE_DEVICE_NAME="uart7"
RT_USING_UART=y
RT_USING_UART7=y
/* Configure the corresponding IOMUX */
#ifdef RT_USING_UART0
RT_WEAK void uart0_m0_iomux_config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK0,
                         GPIO_PIN_D0 |
                         GPIO_PIN_D1,
                         PIN_CONFIG_MUX_FUNC1);
}
#endif
#ifdef RT_USING_UART7
RT_WEAK void uart7_m1_iomux_config(void)
{
    HAL_PINCTRL_SetIOMUX(GPIO_BANK1,
                         GPIO_PIN_B3 |
                         GPIO_PIN_B4,
                         PIN_CONFIG_MUX_FUNC3);
}
#endif
/* Call IOMUX */
void rt_hw_iomux_config(void)
{
    rt_hw_iodomain_config();
#ifdef RT_USING_UART0
    uart0_m0_iomux_config();
#endif
#ifdef RT_USING_UART7
    uart7_m1_iomux_config();
#endif
#ifdef RT_USING_GMAC
#ifdef RT_USING_GMAC0
    gmac0_m0_iomux_config();
#endif
#endif
/* Configure `g_uart_board` information */
#if defined(RT_USING_UART0)
RT_WEAK const struct uart_board g_uart0_board =
{
    .baud_rate = UART_BR_1500000,
    .dev_flag = ROCKCHIP_UART_SUPPORT_FLAG_DEFAULT,
    .bufer_size = RT_SERIAL_RB_BUFSZ,
    .name = "uart0",
};
#endif /* RT_USING_UART0 */
/* Configure UART interrupt in the interrupt table */
static struct GIC_AMP_IRQ_INIT_CFG irqsConfig[] =
{
    /* Config the irqs here. */
    // todo...
    GIC_AMP_IRQ_CFG_ROUTE(UART0_IRQn, 0xd0, CPU_GET_AFFINITY(3, 0)),
    GIC_AMP_IRQ_CFG_ROUTE(0, 0, CPU_GET_AFFINITY(1, 0)),   /* sentinel */
};
```

#### 8.2.3 Noyau {#823-kernel}

Le fichier Kernel DTS kernel/arch/arm64/boot/dts/rockchip/rkxxxx.dtsi correspondant à la plateforme Soc contient toutes les configurations UART, qui peuvent être activées selon les besoins. Pour des informations détaillées sur Kernel UART, veuillez vous référer au document "Rockchip_Developer_Guide_UART_CN.pdf".

Dans le système AMP, pour éviter les conflits de ressources périphériques, il est nécessaire d'isoler et de désactiver les ressources utilisées par d'autres systèmes dans le Kernel DTS, y compris UART. Par conséquent, dans le fichier rkxxxx-amp.dtsi, les UART utilisés par d'autres systèmes doivent être isolés et l'interruption UART doit être configurée pour le processeur par lequel elle est utilisée.

```text
/* In the DTS, route the UART7 interrupt (69) to CPU3, and declare the clock for UART7. If other DTSs use the clock, an error will be reported, to achieve resource isolation */
/ {
    rockchip_amp: rockchip-amp {
        compatible = "rockchip,amp";
        clocks = <&cru FCLK_BUS_CM0_CORE>, <&cru CLK_BUS_CM0_RTC>,
            <&cru PCLK_MAILBOX>, <&cru PCLK_INTC>,
            <&cru SCLK_UART7>, <&cru PCLK_UART7>,
            <&cru PCLK_TIMER>, <&cru CLK_TIMER4>, <&cru CLK_TIMER5>;
        pinctrl-names = "default";
        pinctrl-0 = <&uart7m1_xfer>;
        amp-cpu-aff-maskbits = /bits/ 64 <0x0 0x1 0x1 0x2 0x2 0x4 0x3 0x8>;
        amp-irqs = /bits/ 64 <GIC_AMP_IRQ_CFG_ROUTE(147, 0xd0, CPU_GET_AFFINITY(3, 0))
                            GIC_AMP_IRQ_CFG_ROUTE(69, 0xd0, CPU_GET_AFFINITY(3, 0))>;
        status = "okay";
    };
    /* Disable UART7 in the DTS */
    &uart7 {
        status = "disabled";
    }
}
```

### 8.3 FLASH SPI {#83-spi-flash}

Pour une utilisation détaillée de SPI FLASH, veuillez vous référer au document "Rockchip_Developer_Guide_RT-Thread_SPIFLASH_EN.pdf"

Sur la plateforme Rockchip, les contrôleurs SPI Flash disponibles incluent FSPI, SFC et SPI.

FSPI (Flexible Serial Peripheral Interface) est un contrôleur de transmission série flexible doté des principales caractéristiques suivantes :

Prend en charge SPI Nor, SPI Nand, Psram et SRAM avec le protocole SPI

Prend en charge le SPI standard (ligne unique), le Dual SPI, le Quad SPI, avec certaines versions prenant en charge Octal SPI

Prend en charge SDR (transmission à bord unique), certaines versions prennent en charge DTR (transmission à double bord)

Technologie XP

Transfert DMA (DMA intégré)

SFC (Serial Flash Controller) est un contrôleur de transmission série doté des principales caractéristiques suivantes :

Prend en charge SPI Nor, SPI Nand, le protocole SPI Psram et SRAM

Prend en charge SPI standard (ligne unique), Dual SPI, Quad SPI

Prend en charge SDR (transmission à bord unique)

Transfert DMA (DMA intégré)

SPI (Serial Peripheral Interface) est un contrôleur de transmission série général avec les principales caractéristiques suivantes :

Prend en charge SPI Nor, SPI Nand, protocole SPI Psram

Prend en charge la norme SPI (ligne unique)

Prend en charge SDR (transmission à bord unique)

Transfert DMA (DMA externe)

#### 8.3.1 Couche d'abstraction matérielle (HAL) {#831-hardware-abstraction-layer-hal}

Le RK HAL fournit une couche de protocole HAL_SNOR basée sur le protocole de transfert SPI Nor, avec le code source HAL situé dans hal/lib/hal/src/. RK HAL offre une démo pour l'utilisation de l'interface sous hal/test/hal/, à laquelle les utilisateurs peuvent se référer pour savoir comment lire et écrire SPI FLASH.

En raison de la grande variété de modèles SPI FLASH, le logiciel identifie des puces spécifiques par des ID flash. Les puces SPI FLASH prises en charge peuvent être cochées dans le code source comme indiqué ci-dessous:

```text
HAL_SECTION_SRAM_CODE static const struct FLASH_INFO s_spiFlashbl[] = {
    /* GD25LQ16E */
    { 0xc86015, 128, 8, 0x03, 0x02, 0x6B, 0x32, 0x20, 0xD8, 0x0D, 12, 9, 0 },
    /* GD25Q32B */
    { 0xc84016, 128, 8, 0x03, 0x02, 0x6B, 0x32, 0x20, 0xD8, 0x0D, 13, 9, 0 },
    /* GD25Q64B */
    { 0xc84017, 128, 8, 0x03, 0x02, 0x6B, 0x32, 0x20, 0xD8, 0x0D, 14, 9, 0 },
    /* GD25Q127C and GD25Q128C */
    { 0xc84018, 128, 8, 0x03, 0x02, 0x6B, 0x32, 0x20, 0xD8, 0x0C, 15, 9, 0 },
    /* GD25Q256B/C/D */
    { 0xc84019, 128, 8, 0x13, 0x12, 0x6C, 0x3E, 0x21, 0xDC, 0x1C, 16, 6, 0 },
    /* GD55LT01GE */
    { 0xc8661b, 128, 8, 0x13, 0x12, 0x6B, 0x32, 0x20, 0xD8, 0x3C, 18, 0, 0 },
    /* GD25LQ64C */
    { 0xc86017, 128, 8, 0x03, 0x02, 0x6B, 0x32, 0x20, 0xD8, 0x0D, 14, 9, 0 },
    /* GD25LQ32E */
    { 0xc86016, 128, 8, 0x03, 0x02, 0x6B, 0x32, 0x20, 0xD8, 0x0D, 13, 9, 0 },
    /* GD25LX256E */
    { 0xc86819, 128, 8, 0x13, 0x12, 0x00, 0x00, 0x21, 0xDC, 0x10, 16, 0, 0x0D },
}
```

Description de la configuration :

```text
#define HAL_SNOR_MODULE_ENABLED    /* SNOR support */
#define HAL_SFC_MODULE_ENABLED     /* SFC controller support */
#define HAL_SNOR_SFC_HOST          /* SFC controller support */
```

#### 8.3.2 RT-Thread {#832-rt-thread}

Entrée de configuration du menu de configuration de base :

```text
RT-Thread rockchip common drivers  --->
    [*] Enable ROCKCHIP SPI NOR Flash
    (80000000) Reset the speed of SPI Nor flash in Hz
    [ ]   Set SPI Host DUAL IO Lines /* If the FSPI master only reserves IO0~1, Dual mode should be used */
            Choose SPI Nor Flash Adapter (Attach FSPI controller to SNOR) --->
```

Description de la configuration :

```text
RT_USING_MTD_NOR=y
RT_USING_SNOR=y
RT_SNOR_SPEED=80000000 /* I/O interface speed */
## Chapter-8 RT_SNOR_DUAL_IO=n /* It is not configured by Default, Quad SPI is limited to Duad SPI usage */
## Chapter-8 RT_SNOR_XIP_DATA_BEGIN=0 /* It is not configured by Default, XIP read interface implementation starting address, refer to "Nor Flash XIP Technology" for details */
RT_USING_SNOR_FSPI_HOST=y /* FSPI controller solution */
## Chapter-8 RT_USING_SNOR_SFC_HOST=y /* SFC controller solution */
## Chapter-8 RT_USING_SNOR_SPI_HOST=y /* SPI controller solution */
## Chapter-8 RT_SNOR_SPI_DEVICE_NAME="spi2_0" /* SPI controller solution, specify the target controller */
```

Prise en charge du système de fichiers RT-Thread elm-fat

```text
RT-Thread Components --->
    Device virtual file system  --->
    [*] Using device virtual file system
    [*]   Using mount table for file system /* Implement the corresponding registration partition table to enable automatic mounting of partitions at power-up */
    [*]   Enable elm-chan fatfs /* FAT file system */
        elm-chan's FatFs, Generic FAT Filesystem Module  --->
        (4096) Maximum sector size to be handled. /* Must be changed to 4096 for SPI Nor products */
```

Si vous activez le montage automatique du système de fichiers avec des partitions, vous pouvez ajouter les informations d'enregistrement de partition correspondantes dans mnt.c, par exemple, la partition « racine » dans le répertoire « / » :

```text
const struct dfs_mount_tbl mount_table[] =
{
    {"root", "/", "elm", 0, 0},
    {0}
};
```

Si vous souhaitez concevoir votre propre processus de montage de système de fichiers, vous pouvez également réaliser le montage du système de fichiers via le code suivant :

```text
dfs_mount("root", "/", "elm", 0, 0)
```

Vous pouvez vérifier si la partition correspondante a été enregistrée avec succès avec la commande suivante :

```text
msh />list_device
device          type         ref count
------- -------------------- ----------
root     Block Device         1            /* Partition name is root, partition type is block device, Nor flash supports setting.ini to modify the setting to MTD device */
snor     MTD Device           0            /* SPI Nor root storage device, partition read and write ultimately access this node to complete read, write, and erase */
```

#### 8.3.3 Noyau {#833-kernel}

Pour une utilisation détaillée du Kernel SPI FLASH, veuillez vous référer au document intitulé "Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_EN.pdf".

### 8.4 GMAC {#84-gmac}

#### 8.4.1 HAL {#841-hal}

RK HAL fournit des pilotes de base pour GMAC et des opérations de lecture et d'écriture de registres PHY standard. Le code source du pilote se trouve dans hal/lib/hal/src/gmac .

Description de la configuration : reportez-vous à la configuration GMAC utilisée par le SOC correspondant dans le TRM.

```text
#define HAL_GMAC_MODULE_ENABLED        /* GMAC driver support*/
#define HAL_GMAC1000_MODULE_ENABLED    /* GMAC1000 driver support*/
```

Vous pouvez vous référer à la démo d'utilisation de l'interface fournie sous hal/test/hal/test_gmac.c .

Le GMAC dans HAL comprend principalement les étapes suivantes :

1. Configurer IOMUX

2. Configurez la table GMAC_ETH_CONFIG

3. Configurer l'interruption GMAC0_IRQn dans la table d'interruption

Prendre RK3562 comme exemple:

```text
/* Configure IOMUX */
static void GMAC_Iomux_Config(uint8_t id)
{
    /* GMAC0 iomux */
    HAL_PINCTRL_SetIOMUX(GPIO_BANK3,
                         GPIO_PIN_A0 | /* RGMII_RSTn */
                         GPIO_PIN_A1 , /* RGMII_INT/PMEB_M0 */
                         PIN_CONFIG_MUX_FUNC0);
    HAL_GPIO_SetPinDirection(GPIO3, GPIO_PIN_A1, GPIO_IN);
    HAL_GPIO_SetPinDirection(GPIO3, GPIO_PIN_A0, GPIO_OUT);
    HAL_GPIO_SetPinLevel(GPIO3, GPIO_PIN_A0, GPIO_HIGH);
    HAL_PINCTRL_SetIOMUX(GPIO_BANK3,
                         GPIO_PIN_D4 | /* RGMII_TXD2_M0 */
                         GPIO_PIN_D5 | /* RGMII_TXD3_M0 */
                         GPIO_PIN_D6 | /* RGMII_TXCLK_M0 */
                         GPIO_PIN_D7 , /* RGMII_RXD2_M0 */
                         PIN_CONFIG_MUX_FUNC2);
    HAL_PINCTRL_SetIOMUX(GPIO_BANK4,
                         GPIO_PIN_A0 | /* RGMII_RXD3_M0 */
                         GPIO_PIN_A1 | /* RGMII_RXCLK_M0 */
                         GPIO_PIN_A2 | /* RGMII_TXD0_M0 */
                         GPIO_PIN_A3 | /* RGMII_TXD1_M0 */
                         GPIO_PIN_A4 | /* RGMII_TXEN_M0 */
                         GPIO_PIN_A5 | /* RGMII_RXD0_M0 */
                         GPIO_PIN_A6 | /* RGMII_RXD1_M0 */
                         GPIO_PIN_A7 | /* RGMII_RXDV_M0 */
                         GPIO_PIN_B1 | /* ETH_CLK_25M_OUT_M0 */
                         GPIO_PIN_B2 | /* RGMII_MDC_M0 */
                         GPIO_PIN_B3 | /* RGMII_MDIO_M0 */
                         GPIO_PIN_B7 , /* RGMII_CLK_M0 */
                         PIN_CONFIG_MUX_FUNC2);
}
/* Configure the GMAC_ETH_CONFIG table */
static struct GMAC_ETH_CONFIG ethConfigTable[] =
{
    {
        .halDev = &g_gmac0Dev,
        .mode = PHY_INTERFACE_MODE_RGMII,
        .maxSpeed = 1000,
        .phyAddr = 0,                        /* PHY address */
        .extClk = false,                     /* true if clock input is provided by PHY */
        .resetGpioBank = GPIO3,              /* PHY reset pin */
        .resetGpioNum = GPIO_PIN_A0,
        .resetDelayMs = { 0, 20, 100 },      /* PHY reset timing */
        .txDelay = 0x3C,
        .rxDelay = 0,
    },
};
/* Configure the GMAC0_IRQn interrupt in the interrupt table */
static struct GIC_AMP_IRQ_INIT_CFG irqsConfig[] = {
/* TODO: Config the irqs here. * GIC version: GICv2 * The priority higher than 0x80 is non-secure interrupt. */
    GIC_AMP_IRQ_CFG_ROUTE(GMAC0_IRQn, 0xd0, CPU_GET_AFFINITY(0, 0)),
};
```

#### 8.4.2 RT-Thread {#842-rt-thread}

Description de la configuration : Entrée de configuration du menu :

```text
RT-Thread rockchip RK3562 drivers  --->
    Enable GMAC  --->
    [*] Enable GMAC
    [*]   Enable GMAC0
RT_USING_GMAC=y          /* Enable GMAC configuration */
RT_USING_GMAC0=y         /* Enable GMAC0 configuration */
```

Le GMAC dans RT-Thread est principalement divisé en les étapes suivantes :

1. Configurer IOMUX

2. Configurez la table rockchip_eth_config

3. Configurer l'interruption GMAC0_IRQn dans la table d'interruption (pas nécessaire pour les systèmes SMP)

Prendre RK3562 comme exemple:

```text
/* Configure IOMUX */
RT_WEAK void gmac0_m0_iomux_config(void)
{
    /* GMAC0 iomux */
    HAL_PINCTRL_SetIOMUX(GPIO_BANK3,
                         GPIO_PIN_A0 | /* RGMII_RSTn */
                         GPIO_PIN_A1,  /* RGMII_INT/PMEB_M0 */
                         PIN_CONFIG_MUX_FUNC0);
    HAL_GPIO_SetPinDirection(GPIO3, GPIO_PIN_A1, GPIO_IN);
    HAL_GPIO_SetPinDirection(GPIO3, GPIO_PIN_A0, GPIO_OUT);
    HAL_GPIO_SetPinLevel(GPIO3, GPIO_PIN_A0, GPIO_HIGH);
    HAL_PINCTRL_SetIOMUX(GPIO_BANK3,
                         GPIO_PIN_D4 | /* RGMII_TXD2_M0 */
                         GPIO_PIN_D5 | /* RGMII_TXD3_M0 */
                         GPIO_PIN_D6 | /* RGMII_TXCLK_M0 */
                         GPIO_PIN_D7,  /* RGMII_RXD2_M0 */
                         PIN_CONFIG_MUX_FUNC2);
    HAL_PINCTRL_SetIOMUX(GPIO_BANK4,
                         GPIO_PIN_A0 | /* RGMII_RXD3_M0 */
                         GPIO_PIN_A1 | /* RGMII_RXCLK_M0 */
                         GPIO_PIN_A2 | /* RGMII_TXD0_M0 */
                         GPIO_PIN_A3 | /* RGMII_TXD1_M0 */
                         GPIO_PIN_A4 | /* RGMII_TXEN_M0 */
                         GPIO_PIN_A5 | /* RGMII_RXD0_M0 */
                         GPIO_PIN_A6 | /* RGMII_RXD1_M0 */
                         GPIO_PIN_A7 | /* RGMII_RXDV_M0 */
                         GPIO_PIN_B1 | /* ETH_CLK_25M_OUT_M0 */
                         GPIO_PIN_B2 | /* RGMII_MDC_M0 */
                         GPIO_PIN_B3 | /* RGMII_MDIO_M0 */
                         GPIO_PIN_B7,  /* RGMII_CLK_M0 */
                         PIN_CONFIG_MUX_FUNC2);
}
/* Configure the rockchip_eth_config table */
const struct rockchip_eth_config rockchip_eth_config_table[] =
{
    {
        .halDev = &g_gmac0Dev,
        .mode = PHY_INTERFACE_MODE_RGMII,
        .maxSpeed = 1000,
        .phyAddr = 0,                        /* PHY address */
        .extClk = false,                     /* true if clock input is provided by PHY */
        .resetGpioBank = GPIO3,              /* PHY reset pin */
        .resetGpioNum = GPIO_PIN_A0,
        .resetDelayMs = { 0, 20, 100 },      /* PHY reset timing */
        .txDelay = 0x3C,
        .rxDelay = 0,
    },
};
```

RT-Thread fournit la prise en charge de LWIP, qui peut être activée via scons --menuconfig en ouvrant la prise en charge de la fonctionnalité correspondante.

Entrée de configuration du menu :

```text
RT-Thread Components  --->
    Network  --->
    [*] LwIP: light weight TCP/IP stack  --->
    --- LwIP: light weight TCP/IP stack
    [ ]   Use LwIP local version only (NEW)
    LwIP version (LwIP v2.0.3)  --->
    [ ]   IPV6 protocol (NEW)
    (4)   Memory alignment (NEW)
    [*]   IGMP protocol (NEW)
    -*-   ICMP protocol
    [ ]   SNMP protocol (NEW)
    [*]   Enable DNS for name resolution (NEW)
    [*]   Enable alloc IP address through DHCP (NEW)
    (1)     SOF broadcast (NEW)
    (1)     SOF broadcast recv (NEW)
    Static IPv4 Address  --->
NETDEV_USING_PING=y
RT_USING_LWIP=y
RT_USING_LWIP203=y
RT_USING_LWIP_VER_NUM=0x20003
RT_LWIP_MEM_ALIGNMENT=4
RT_LWIP_IGMP=y
RT_LWIP_ICMP=y
RT_LWIP_DNS=y
#Enable DHCP, static IP does not need to be configured
RT_LWIP_DHCP=y
IP_SOF_BROADCAST=1
IP_SOF_BROADCAST_RECV=1
/* Static IPv4 Address */
RT_LWIP_IPADDR="XXX.XXX.XXX.XXX"
RT_LWIP_GWADDR="XXX.XXX.XXX.XXX"
RT_LWIP_MSKADDR="XXX.XXX.XXX.XXX"
RT_LWIP_UDP=y
RT_LWIP_TCP=y
RT_LWIP_RAW=y
RT_MEMP_NUM_NETCONN=8
RT_LWIP_PBUF_NUM=16
RT_LWIP_RAW_PCB_NUM=4
RT_LWIP_UDP_PCB_NUM=4
RT_LWIP_TCP_PCB_NUM=4
RT_LWIP_TCP_SEG_NUM=40
RT_LWIP_TCP_SND_BUF=8196
RT_LWIP_TCP_WND=8196
RT_LWIP_TCPTHREAD_PRIORITY=10
RT_LWIP_TCPTHREAD_MBOX_SIZE=8
RT_LWIP_TCPTHREAD_STACKSIZE=1024
RT_LWIP_ETHTHREAD_PRIORITY=12
RT_LWIP_ETHTHREAD_STACKSIZE=1024
RT_LWIP_ETHTHREAD_MBOX_SIZE=8
LWIP_NETIF_STATUS_CALLBACK=1
LWIP_NETIF_LINK_CALLBACK=1
SO_REUSE=1
LWIP_SO_RCVTIMEO=1
LWIP_SO_SNDTIMEO=1
LWIP_SO_RCVBUF=1
LWIP_SO_LINGER=0
LWIP_NETIF_LOOPBACK=0
RT_LWIP_USING_PING=y
```

Après avoir activé le ping, vérifiez la connexion en vous assurant d'abord que le câble réseau est connecté, puis poursuivez l'opération avec la commande « ping » comme suit :

```text
## Chapter-8 Successful network connection log information
[(1)3.357.573] e0: 100M
[(1)3.357.592] e0: full duplex
[(1)3.357.610] e0: flow control off
[(1)3.357.811] e0: link up.
## Chapter-8 Sending ping packets to the gateway and execution results
msh >ping 192.168.31.1
[(1)52.351.270] 60 bytes from 192.168.31.1 icmp_seq=0 ttl=64 time=0 ms
[(1)53.355.786] 60 bytes from 192.168.31.1 icmp_seq=1 ttl=64 time=0 ms
[(1)54.361.215] 60 bytes from 192.168.31.1 icmp_seq=2 ttl=64 time=0 ms
[(1)55.366.645] 60 bytes from 192.168.31.1 icmp_seq=3 ttl=64 time=0 ms
```

#### 8.4.3 Noyau {#843-kernel}

Pour une utilisation détaillée du Kernel GMAC, veuillez vous référer au document "Rockchip_Developer_Guide_Linux_GMAC_Mode_Configuration_CN.pdf".

Lorsque vous utilisez Linux + RT_Thread et utilisez GMAC sous RT_Thread, le noyau doit désactiver le GMAC correspondant dans le DTS et déclarer les horloges GMAC. Prendre RK3562 comme exemple:

```text
/ {
       rockchip_amp: rockchip-amp {
           compatible = "rockchip,amp";
           clocks = <&cru FCLK_BUS_CM0_CORE>, <&cru CLK_BUS_CM0_RTC>,
           # GMAC clock declaration
           <&cru PCLK_GMAC>, <&cru ACLK_GMAC>, <&cru CLK_GMAC_125M_CRU_I>,
           <&cru CLK_GMAC_50M_CRU_I>, <&cru CLK_GMAC_ETH_OUT2IO>,
           <&cru SCLK_UART7>, <&cru PCLK_UART7>, <&cru PCLK_TIMER>,
           <&cru CLK_TIMER4>, <&cru CLK_TIMER5>;
           pinctrl-names = "default";
           pinctrl-0 = <&uart7m1_xfer>;
           amp-cpu-aff-maskbits = /bits/ 64 <0x0 0x1 0x1 0x2 0x2 0x4 0x3 0x8>;
           amp-irqs = /bits/ 64 <GIC_AMP_IRQ_CFG_ROUTE(147, 0xd0, CPU_GET_AFFINITY(3, 0))
                             # GMAC interrupt configuration
                             GIC_AMP_IRQ_CFG_ROUTE(105, 0xd0, CPU_GET_AFFINITY(3, 0))>;
           status = "okay";
        };
&gmac0 {
       status = "disabled";
};
```

### 8.5 PCIE {#85-pcie}

Seules les fonctionnalités de base suivantes sont prises en charge dans les environnements Bare-metal ou RT_Thread :

Accès aux registres du contrôleur

Accès CPU aux périphériques, comprenant principalement les espaces Bar et CFG

Transfert uDMA

Interruptions héritées INTx

#### 8.5.1 Fil HAL / RT {#851-hal--rt-thread}

Le chemin du code de test est hal/test/hal/test_pcie.c

Pour une introduction détaillée, veuillez vous référer au document hal/doc/guides/Rockchip_User_Guide_HAL_PCIe_CN.md .

### 8.6 ECC du cache du processeur {#86-cpu-cache-ecc}

La plate-forme RK3568 prend en charge la fonctionnalité Cache ECC, capable de détecter et de corriger les erreurs monobit, et de détecter mais non de corriger les erreurs bibit avec la capacité de les enregistrer. Il supporte également l'ajout manuel d'erreurs pour la vérification fonctionnelle.

#### 8.6.1 RT-Thread {#861-rt-thread}

Les opérations de cache ECC doivent se dérouler dans un environnement sécurisé et nécessiter une évaluation du client. Pour les opérations et configurations détaillées, veuillez vous référer au document "Rockchip_Developer_Guide_RT-Thread_CacheECC_EN.pdf".

### 8.7 DDR ECC {#87-ddr-ecc}

La plateforme RK3568 prend en charge le DDR ECC (Sideband ECC), qui peut effectuer la détection et la correction d'erreurs pour les données DDR, prenant en charge SEC/DED ECC. Il prend en charge la détection et la correction des erreurs monobit, ainsi que la détection et l'enregistrement des erreurs bibit, qui ne sont pas correctes. De plus, il supporte également l'ajout manuel d'erreurs pour la vérification fonctionnelle.

#### 8.7.1 HAL {#871-hal}

Pour les opérations et configurations détaillées dans HAL, veuillez vous référer au document « Rockchip_Developer_Guide_HAL_DDR_ECC_EN.pdf » ;

#### 8.7.2 Noyau {#872-kernel}

Pour les opérations et configurations détaillées sous Linux, veuillez vous référer au document Rockchip-Developer-Guide-DDR-CN.pdf.

## 9. Chapitre 9 Déboguage {#9-chapter-9-debugging}

### 9.1 Débogage du port série {#91-serial-port-debugging}

La configuration du port de débogage série par défaut pour les systèmes hétérogènes multicœurs Rockchip est la suivante :

| Débit en bauds | Bits de données | Bits d'arrêt | Parité | Contrôle de flux |
| --- | --- | --- | --- | --- |
| 1500000 | 8 | 1 | aucun | aucun |

Sections connexes : Chapitre 8 Configuration de la compilation

#### 9.1.1 Sortie de démarrage U-Boot {#911-u-boot-boot-output}

Prenons le RK3562 comme exemple, lorsque le système hétérogène de Rockchip multi-core boots, l'adresse de chargement RAM du firmware pour CPU3 est 0x01800000:

```text
AMP: Brought up cpu[3] with state 0x10, entry 0x01800000 ...OK
```

#### 9.1.2 Sortie de démarrage RK HAL {#912-rk-hal-boot-output}

```text
*****************************************
  Hello RK3562 Bare-metal using RK_HAL!
       Rockchip Electronics Co.Ltd
              CPI_ID(3)
*****************************************
[(3)0.671.983] CPU(3) Initial OK!
```

#### 9.1.3 Sortie de démarrage RT-Thread {#913-rt-thread-boot-output}

```text
 \ | /
- RT -     Thread Operating System
 / | \     4.1.1 build Apr 12 2024 20:28:35
 2006 - 2022 Copyright by RT-Thread team
```

### 9.2 Débogage AP avec OpenOCD {#92-ap-debugging-with-openocd}

AP prend en charge le débogage à l'aide d'OpenOCD. L'outil matériel utilisé pour le débogage est une mini-carte JTAG conçue par Rockchip. Il prend en charge des fonctions courantes telles que l'exécution en une seule étape, le suivi des points d'arrêt, la surveillance des données et le vidage des registres/mémoire. Pour des informations détaillées, veuillez vous référer à Développement et débogage de connexions JTAG et SWD.

#### 9.2.1 Configuration d'un environnement Windows {#921-setting-up-a-windows-environment}

##### 9.2.1.1 Installation du logiciel {#9211-software-installation}

1. Installer l'environnement de développement OpenOCD

Le paquet de développement OpenOCD est openocd_eclipse-2020-09.zip . Extraire ce fichier compressé dans un répertoire désigné. Répertoire de paquets compressés RK :

```text
.
├── eclipse-workspace        # Workspace directory, Eclipse has set the workspace directory to this folder by default
├── OpenOCD                  # OpenOCD related files
│   ├── bat                  # Windows batch files, double-click to connect to the SoC directly
│   ├── bin                  # Contains openocd.exe and *gdb.exe
│   ├── doc                  # Driver installation documentation and usage documentation
│   └── tcl                  # Script files
└── SVD                      # Mainly used to view SoC registers
```

2. Installez la boîte à outils JRE requise pour exécuter Eclipse

La boîte à outils JRE est située dans le répertoire des paquets de matériaux téléchargés sous /Environment Setup Software/jdk_8.0.1310.11_64.exe . Pour les étapes d'installation et de configuration détaillées, veuillez consulter le document Rockchip_Developer_Guide_GNU_MCU_Eclipse_OpenOCD_CN.pdf dans le paquet de matériaux téléchargé.

3. Installez le pilote JTAG

Le pilote JTAG se trouve dans le répertoire du package de matériel téléchargé sous /Environment Setup Software/zadig-2.7.exe . Pour les étapes détaillées d'installation et de configuration, reportez-vous au document Rockchip_Developer_Guide_FT232H_USB2JTAG.pdf dans le package de matériel téléchargé.

##### 9.2.1.2 Connexion matérielle {#9212-hardware-connection}

Le FT232H est un SoC de "Future Technology Devices International Ltd", qui peut communiquer avec un ordinateur via une interface USB et fournit des capacités étendues pour JTAG et SWD.

![Illustration originale de Rockchip AMP: 9.2.1.2 Connexion matérielle — 125](/docs/rockchip-amp/assets/en-p125-fig01.webp)

La carte mini FT232H est représentée dans la figure ci-dessus:

Feux indicateurs LED, LED1: Indicateur d'alimentation; LED2: Off: Non connecté, Flashing: Connecté; LED3: Non défini actuellement

Interface JTAG ARM 20 broches

Interface USB : il existe deux types, l'interface TYPEC et l'interface mini USB

Commutateur DIP

En mode SWD, 1, 3, 5 éteint, 2, 4, 6 activé

En mode JTAG, 1, 3, 5 activé, 2, 4, 6 désactivé

Embase à broches, VCC, TCS, TCK, GND, qui peut être connectée à la carte avec des fils volants

En-tête de broche, 3.3V, VCCIO, 1.8V, qui peut être connecté avec des cavaliers de VCCIO à 3.3V ou 1.8V, celui-ci doit être connecté, sinon la communication JTAG échouera.

#### 9.2.2 Exemple d'utilisation {#922-usage-example}

En prenant le RK3562 comme exemple, définissez l'environnement de développement OpenOCD :

1. Reportez-vous au document "Rockchip_Developer_Guide_GNU_MCU_Eclipse_OpenOCD_CN.pdf", créez l'élément de configuration pour le SoC cible.

2. Exécutez Eclipse.exe pour accéder à l'élément « Configurations de débogage », ouvrez l'onglet « Débogueur » et ajoutez ce qui suit à l'élément « Options de configuration » :

```text
-c "set SMPMASK 0x8"                   # 0x8 represents CPU3, configure CPU3 to run
RT_Thread
-r rk3562                              # Specify the SoC
-c "cpu3 configure -rtos RT_Thread"    # Specify CPU3 to run RT_Thread
-c "adapter speed 15000"               # JTAG TCK rate, unit KHz
```

![Illustration originale de la puce de roche AMP: 9.2.2 Exemple d'utilisation — 126](/docs/rockchip-amp/assets/en-p126-fig01.webp)

3. Saisissez l'élément de configuration "Déboguer les configurations", ouvrez l'onglet Source et modifiez l'élément "Cartographie des cartes: Nouvelle cartographie", ajoutez ou modifiez le chemin du projet du SDK AMP RK356x:

```text
<AMP_SDK>/hal/         # Project path for GCC compilation
D:<AMP_SDK>\hal        # Project path for source code debugging tracking under Windows
```

![Illustration originale de la puce de roche AMP: 9.2.2 Exemple d'utilisation — 126](/docs/rockchip-amp/assets/en-p126-fig02.webp)

Les deux chemins ci-dessus sont en fait les mêmes, &lt;AMP_SDK&gt;/rk3562/hal/ est l'information de chemin nécessaire pour la résolution de table de symboles. D:&lt;AMP_SDK&gt;\hal\ est le chemin pour charger le code source du projet sous Windows. Il est également nécessaire de s'assurer que le firmware téléchargé sur le panneau de développement est compatible avec le code de débogage.

4. Une fois les configurations ci-dessus terminées, commencez à déboger en cliquant sur le bouton "Déboguer" sous "Déboguer les configurations". Pour l'instant, les informations de débogage seront affichées dans la fenêtre "Debugger Console" :

![Illustration originale de la puce de roche AMP: 9.2.2 Exemple d'utilisation — 127](/docs/rockchip-amp/assets/en-p127-fig01.webp)

Dans la fenêtre Console, ajoutez les fichiers *.elf pour les 4 CPU respectivement avec les commandes suivantes :

```text
    # ......
    For help, type "help".
    Type "apropos word" to search for commands related to "word".
    # ......
    add-symbol-file D:/rk3562/hal/project/rk3562/GCC/0_TestDemo.elf
    add-symbol-file D:/rk3562/hal/project/rk3562/GCC/1_TestDemo.elf
    add-symbol-file D:/rk3562/hal/project/rk3562/GCC/2_TestDemo.elf
    add-symbol-file D:/rk3562/hal/project/rk3562/GCC/3_TestDemo.elf
```

### 9.3 Débogage du MCU avec Ozone {#93-mcu-debugging-with-ozone}

#### 9.3.1 Configuration de l'environnement Windows {#931-setting-up-the-windows-environment}

L'outil Ozone est un outil de débogage intégré couramment utilisé avec une interface graphique pratique. Avec l'aide du matériel J-Link, il peut réaliser un suivi du code en temps réel, une exécution étape par étape et des fonctions de déclenchement multi-points d'arrêt. Site officiel : Ozone – L'analyseur de performances (segger.com). Le fonctionnaire propose deux modes de licence d'utilisation commerciale et de licence d'utilisation non commerciale. Les utilisateurs doivent choisir le mode de licence approprié en fonction des besoins réels afin de garantir une utilisation légale.

![Illustration originale de Rockchip AMP: 9.3.1 Configuration de l'environnement Windows — 128](/docs/rockchip-amp/assets/en-p128-fig01.webp)

Prendre RK3562 comme exemple:

1. Connectez le périphérique J-Link et la carte de débogage, ouvrez le logiciel Ozone, l'option de configuration du projet apparaît par défaut ou cliquez sur Fichier->Nouveau->Assistant Nouveau projet.

![Illustration originale de Rockchip AMP: 9.3.1 Configuration de l'environnement Windows — 129](/docs/rockchip-amp/assets/en-p129-fig01.webp)

![Illustration originale de Rockchip AMP: 9.3.1 Configuration de l'environnement Windows — 130](/docs/rockchip-amp/assets/en-p130-fig01.webp)

Sélectionnez le périphérique J-Link connecté dans la case rouge.

![Illustration originale de Rockchip AMP: 9.3.1 Configuration de l'environnement Windows — 131](/docs/rockchip-amp/assets/en-p131-fig01.webp)

![Illustration originale de Rockchip AMP: 9.3.1 Configuration de l'environnement Windows — 132](/docs/rockchip-amp/assets/en-p132-fig01.webp)

2. Charger le fichier cible : utilisez la fonction de chargement d'Ozone pour charger le fichier cible (généralement le fichier exécutable généré) dans le débogueur. Si le référentiel de code RK HAL se trouve dans l'environnement Linux et que l'outil de débogage Ozone est installé dans l'environnement Windows, vous devez d'abord mapper le chemin Linux vers un disque réseau dans le système Windows, par exemple, mapper « /home/xxx » dans le système Linux à « Z : » dans le système Windows. Ensuite, dans le coin inférieur gauche de l'interface du logiciel Ozone, utilisez la commande suivante dans la ligne de commande pour mapper le chemin du projet, où le paramètre « /home/xxx » est le chemin Linux monté sur Windows et « Z : » est le chemin Windows correspondant.

```text
Project.AddPathSubstitute "/home/xxx" "Z:"
```

Après avoir terminé cette série d’opérations, vous pouvez obtenir l’interface Ozone suivante.

![Illustration originale de Rockchip AMP: 9.3.1 Configuration de l'environnement Windows — 133](/docs/rockchip-amp/assets/en-p133-fig01.webp)

Les boutons à l'intérieur de la boîte rouge sont des commutateurs de débogage, qui peuvent réaliser des fonctions de débogage étape par étape, et également ajouter des points d'arrêt directement sur la fenêtre de code pour le débogage.

## 10. Chapitre 10 Démos {#10-chapter-10-demos}

### 10.1 Tests de performances {#101-performance-testing}

#### 10.1.1 Tests de performances sur nombres entiers {#1011-integer-performance-testing}

CoreMark est un programme de référence utilisé pour évaluer la performance du processeur, couramment utilisé pour mesurer la performance de calcul entier du processeur. L'exécution de Coremark génère un seul score numérique, permettant aux utilisateurs de comparer rapidement différents processeurs. Il est utilisé pour mesurer les performances des microcontrôleurs (MCU) et des unités centrales de traitement (CPU) dans les systèmes embarqués. Le tableau suivant résume les données de test de Coremark pour diverses plateformes:

| Processeur | RK3568 AP HAL | RK3562 AP HAL | RK3562 MCU | RK3576 MCU |
| --- | --- | --- | --- | --- |
| Fréquence d'horloge | 816 MHz | 816 MHz |  |  |
| Mode d'opération | DDR4 1560MHZ | DDR4 1332MHZ |  |  |
| Cache | Activé | Activé |  |  |
| TCM | Aucun | Aucun |  |  |
| Coremark | 3273 | 2387 |  |  |
| Marque de base/MHz | 4.0 | 2.92 |  |  |

La méthode de test sans système d'exploitation est la suivante :

Activez le code de test en ouvrant les macro-interrupteurs suivants.

Chemin du code : hal/project/rkxxx/src/main.c

```text
-//#define TEST_DEMO
+#define TEST_DEMO
```

Chemin du code : hal/project/rkxxx/src/test_demo.c

```text
-//#define PERF_TEST
+#define PERF_TEST
```

Chemin du code : /hal/middleware/benchmark/benchmark

```text
INCLUDES += -I"$(BENCHMARK_PATH)" -I"$(BENCHMARK_PATH)/coremark" -
I"$(BENCHMARK_PATH)/coremark/barebones" SRC_DIRS += $(BENCHMARK_PATH)
$(BENCHMARK_PATH)/coremark $(BENCHMARK_PATH)/coremark/barebones
```

Chemin du code : /hal/middleware/benchmark/benchmark.h

```text
#define HAL_BENCHMARK_COREMARK
//#define HAL_BENCHMARK_LINPACK
//#define HAL_BENCHMARK_TINYMEMBENCH
```

#### 10.1.2 Tests de performances en virgule flottante {#1012-floating-point-performance-testing}

Utilisez le Linpack pour tester les performances des opérations de point flottant. La mesure principale du test Linpack est les opérations en point flottant par seconde (FLOPS), qui représentent le nombre d'opérations en point flottant que le système peut exécuter par seconde. Il est généralement mesuré dans MFLOPS (millions d'opérations en points flottants par seconde). Le tableau suivant résume les données d'essai de Linpack pour diverses plateformes:

| Processeur | RK3568 AP HAL | RK3562 AP HAL | RK3562 MCU | RK3576 MCU |
| --- | --- | --- | --- | --- |
| Fréquence d'horloge | 816 MHz | 816 MHz |  |  |
| Mode d'opération | DDR4 1560MHZ | DDR4 1332MHZ |  |  |
| Cache | Activé | Activé |  |  |
| TCM | Aucun | Aucun |  |  |
| MFLOPS Linpack | 154.7 | 79.38 |  |  |

La méthode de test des extrémités nues est la suivante :

Activez le code de test en activant les macro-interrupteurs suivants.

Chemin du code : hal/project/rkxxx/src/main.c

```text
-//#define TEST_DEMO
+#define TEST_DEMO
```

Chemin du code : hal/project/rkxxx/src/test_demo.c

```text
-//#define PERF_TEST
+#define PERF_TEST
```

Chemin du code : /hal/middleware/benchmark/benchmark.mk

```text
INCLUDES += -I"$(BENCHMARK_PATH)" -I"$(BENCHMARK_PATH)/linpack" SRC_DIRS +=
$(BENCHMARK_PATH) $(BENCHMARK_PATH)/linpack
```

Chemin du code : /hal/middleware/benchmark/benchmark.h

```text
//#define HAL_BENCHMARK_COREMARK
#define HAL_BENCHMARK_LINPACK
//#define HAL_BENCHMARK_TINYMEMBENCH
```

#### 10.1.3 Test de mémoire {#1013-memory-testing}

RTOS / Bare-metal utilise minusculemembench pour tester les performances de la mémoire. Tinymembrench est un outil simple d'analyse de la mémoire conçu pour évaluer la performance de mémoire des systèmes informatiques. Il évalue les paramètres clés tels que la bande passante de la mémoire, la latence et les performances d'accès aléatoire. Le tableau suivant résume les données des tests de minuscules-membrench sur diverses plateformes:

| Processeur | RK3568 AP HAL | RK3562 AP HAL | RK3562 MCU | RK3576 MCU |
| --- | --- | --- | --- | --- |
| Vitesse d'horloge | 816 MHz | 816 MHz |  |  |
| Mode d'opération | DDR4 1560MHZ | DDR4 1332MHZ |  |  |
| Cache | Activé | Activé |  |  |
| TCM | Aucun | Aucun |  |  |
| Essai de bande passante de la mémoire | Voir les données détaillées ci-dessous | Aucun |  |  |
| Test de latence mémoire | Voir les données détaillées ci-dessous | Aucun |  |  |

Données de RK3568 AP HAL

```text
==========================================================================
== Memory bandwidth tests                                               ==
==                                                                      ==
== Note 1: 1MB = 1000000 bytes                                          ==
== Note 2: Results for 'copy' tests show how many bytes can be          ==
==         copied per second (adding together read and written           == ==         bytes would have provided twice higher numbers)              ==
== Note 3: 2-pass copy means that we are using a small temporary buffer ==
==         to first fetch data into it, and only then write it to the   ==
==         destination (source -> L1 cache, L1 cache -> destination)    ==
== Note 4: If sample standard deviation exceeds 0.1%, it is shown in    ==
==         brackets                                                     ==
==========================================================================
 C copy backwards                                     :   1673.8 MB/s
 C copy backwards (32 byte blocks)                    :   1687.0 MB/s
 C copy backwards (64 byte blocks)                    :   1673.8 MB/s
 C copy                                               :   1920.2 MB/s
 C copy prefetched (32 bytes step)                    :   1563.7 MB/s
 C copy prefetched (64 bytes step)                    :   1941.1 MB/s (0.1%)
 C 2-pass copy                                        :    995.7 MB/s
 C 2-pass copy prefetched (32 bytes step)             :   1036.3 MB/s
 C 2-pass copy prefetched (64 bytes step)             :   1007.0 MB/s
 C fill                                               :   3297.4 MB/s
 C fill (shuffle within 16 byte blocks)               :   3297.4 MB/s
 C fill (shuffle within 32 byte blocks)               :   3297.4 MB/s
 C fill (shuffle within 64 byte blocks)               :   3292.3 MB/s
 ---
 standard memcpy                                      :   1165.1 MB/s
 standard memset                                      :   3322.9 MB/s
 ---
 ARM fill (STM with 8 registers)                      :   3343.7 MB/s
 ARM fill (STM with 4 registers)                      :   3322.9 MB/s
==========================================================================
== Memory latency test                                                  ==
==                                                                      ==
== Average time is measured for random memory accesses in the buffers   ==
== of different sizes. The larger is the buffer, the more significant   ==
== are relative contributions of TLB, L1/L2 cache misses and SDRAM      ==
== accesses. For extremely large buffer sizes we are expecting to see   ==
== page table walk with several requests to SDRAM for almost every      ==
== memory access (though 64MiB is not nearly large enough to experience == == this effect to its fullest).                                         ==
==                                                                      ==
== Note 1: All the numbers are representing extra time, which needs to  ==
==         be added to L1 cache latency. The cycle timings for L1 cache ==
==         latency can be usually found in the processor documentation. ==
== Note 2: Dual random read means that we are simultaneously performing ==
==         two independent memory accesses at a time. In the case if    ==
==         the memory subsystem can't handle multiple outstanding       ==
==         requests, dual random read has the same timings as two       ==
==         single reads performed one after another.                    ==
==========================================================================
block size : single random read / dual random read
      1024 :    0.0 ns          /     0.0 ns
      2048 :    0.0 ns          /     0.0 ns
      4096 :    0.0 ns          /     0.0 ns
      8192 :    0.0 ns          /     0.0 ns
     16384 :    0.0 ns          /     0.0 ns
     32768 :   11.2 ns          /     0.3 ns
     65536 :   22.4 ns          /    32.7 ns
    131072 :   33.3 ns          /    43.9 ns
    262144 :   39.4 ns          /    47.2 ns
    524288 :   48.8 ns          /    56.1 ns
   1048576 :  176.3 ns          /   253.8 ns
   2097152 :  240.5 ns          /   317.2 ns
   4194304 :  272.0 ns          /   339.1 ns
   8388608 :  285.9 ns          /   328.5 ns
```

La méthode de test sans système d'exploitation est la suivante :

Activez le code de test en ouvrant les macro-interrupteurs suivants.

Chemin du code : hal/project/rkxxx/src/main.c

```text
-//#define TEST_DEMO
+#define TEST_DEMO
```

Chemin du code : hal/project/rkxxx/src/test_demo.c

```text
-//#define PERF_TEST
+#define PERF_TEST
```

Chemin du code : /hal/middleware/benchmark/benchmark.mk

```text
INCLUDES += -I"$(BENCHMARK_PATH)" -I"$(BENCHMARK_PATH)/tinymembench" SRC_DIRS +=
$(BENCHMARK_PATH) $(BENCHMARK_PATH)/tinymembench
```

Chemin du code : /hal/middleware/benchmark/benchmark.h

```text
//#define HAL_BENCHMARK_COREMARK
//#define HAL_BENCHMARK_LINPACK
#define HAL_BENCHMARK_TINYMEMBENCH
```

#### 10.1.4 Test du temps de réponse aux interruptions {#1014-interrupt-response-time-testing}

Utilisez la démo de test de délai d'interruption intégrée dans HAL pour les tests. La latence de réponse à une interruption fait référence à l'intervalle de temps entre l'apparition d'un événement d'interruption et le début de la gestion de l'interruption par le système. Il s'agit d'une méthode de test utilisée pour évaluer les performances de gestion des interruptions du système informatique. Le tableau suivant résume les données des tests de délai de réponse aux interruptions pour diverses plates-formes :

| Processeur | RK3568 AP HAL | RK3562 AP HAL | RK3562 MCU | RK3576 MCU |
| --- | --- | --- | --- | --- |
| Fréquence d'horloge | 816 MHz | 816 MHz |  |  |
| Mode d'opération | DDR4 1560MHZ | DDR4 1332MHZ |  |  |
| Cache | Activé | Activé |  |  |
| TCM | Aucun | Aucun |  |  |
| Essai de latence Irq | avg = 3.42 us max = 4.13 us min = 3.21 us | avg = 1.543296 us max = 2.916667 us min = 0.875000 us |  |  |

La méthode de test des extrémités nues est la suivante :

Pour tester les données de réponse du délai d'interruption dans un système nu, les macro-commutateurs suivants doivent être activés.

hal/project/rkxxx/src/main.c

```text
-//#define TEST_DEMO
+#define TEST_DEMO
```

hal/project/rkxxx/src/test_demo.c

```text
-//#define IRQ_LATENCY_TEST
+#define IRQ_LATENCY_TEST
```

### 10.2 Démonstration des performances en temps réel {#102-real-time-performance-demo}

En prenant la plateforme RK3568 comme exemple, cette démo montre les performances en temps réel du système d'exploitation Linux et du RTOS sous la solution AMP. Grâce à cette présentation, elle facilite la compréhension des capacités de la solution AMP dans le traitement des données en temps réel, ainsi que de ses fonctionnalités et outils associés.

#### 10.2.1 Méthode d'essai {#1021-test-method}

Les systèmes Linux utilisent l'outil cyclictest pour évaluer le temps de réponse et la latence du système. L'outil cyclictest peut être téléchargé et installé à partir du référentiel de logiciels de la distribution Linux ou du site officiel de cyclictest.

RTOS utilise des tests de latences pour évaluer le temps de réponse et la latence du système. Exemple de chemin de code : hal/project/rk3568/src/test_demo.c

#### 10.2.2 Principe des tests {#1022-testing-principle}

Le principe du test consiste à créer un ou plusieurs threads temps réel qui fonctionnent avec un temps de boucle fixe. Chaque thread enregistre le temps de chaque cycle, puis calcule le temps de boucle réel et l'écart. Cela permet de mesurer le temps de réponse et la latence du système.

#### 10.2.3 Résultats des tests {#1023-test-results}

L'essai produira les résultats, y compris le temps de retard actuel et le temps de retard maximal pour chaque cycle, etc. Les résultats des essais sont présentés dans la figure suivante:

![Illustration originale de la puce de roche: 10.2.3 Résultats des essais — 140](/docs/rockchip-amp/assets/en-p140-fig01.webp)

Le résultat du test comprend certains indicateurs clés, tels que les exemples suivants :

Min : Le temps de cycle minimum mesuré.

Avg : le temps de cycle moyen mesuré.

Max : Le temps de cycle maximum mesuré.

Maintenant : Enregistre la valeur temporelle actuelle.

Occurrence : enregistrez le nombre de fois où l'intervalle de temps de retard se produit.

Latence en nous : l'intervalle de temps de retard

Ces indicateurs peuvent être utilisés pour évaluer les performances en temps réel du système. Plus le temps de retard maximum est petit, meilleures sont les performances en temps réel du système.

## 11. Chapitre 11 Annexe {#11-chapter-11-appendix}

### 11.1 Termes et interprétation {#111-terms-and-interpretation}

```text
Definition
```

| Abréviation | Nom complet | Définition |
| --- | --- | --- |
| Ouvrir l'AMP | Multiprocessing asymétrique ouvert | Un système multiprocessus asymétrique à source ouverte |
| AMP | Traitement multi-asymétrique | Système multitraitement asymétrique |
| HAL | Couche d'abstraction du matériel | Couche d'abstraction du matériel |
| Métal nu | Métal nu | Une bibliothèque de développement basée sur la couche d'abstraction matérielle pour le développement de métaux nus. |
| Boîte aux lettres | Boîte aux lettres | Un périphérique APB simple qui permet aux processeurs et aux cœurs MCU de communiquer entre eux par des interruptions générées par des opérations d'écriture. |
| Message RPM | Messagerie à distance du processeur | Un protocole pour la communication inter-cœur dans les processeurs multi-cœur. |
| RTOS | Système d'exploitation en temps réel | Un système d'exploitation conçu pour les applications en temps réel qui nécessite une réponse rapide aux événements. |
| RTT | Filetage RT | Un système d'exploitation en temps réel open-source développé principalement par la communauté chinoise open-source. |
| SDK | Kit de développement de logiciels | Un ensemble d'outils de développement de logiciels qui permet la création d'applications pour un certain paquet logiciel. |
| Linux | Linux | Un système d'exploitation de type Unix gratuit et open source. |
| Noyau | Amandes Linux | La partie centrale du système d'exploitation Linux, responsable de la gestion des ressources matérielles de l'ordinateur et de la fourniture des services de base du système. |
| Hyperviseur | Moniteur de machine virtuel | Logiciel, firmware ou matériel qui crée et exécute des machines virtuelles, leur permettant de partager des ressources matérielles physiques. |
| Maison de détention | Maison de détention | Un petit hyperviseur conçu pour créer des applications de qualité industrielle. |

### 11.2 Index des documents {#112-document-index}

```text
Reference Document
```

| Document de référence | Descriptif | Chemin du document |
| --- | --- | --- |
| Rockchip_Developer_Guide_FT232H_USB2JTAG.pdf | Introduction au tableau de bord FHT232 Mini | openocd_eclipse-2020- 09\RK\OpenOCD\doc |
| Rockchip_Developer_Guide_GNU_MCU_Eclipse_OpenOCD_CN.pdf | Instructions d'utilisation OpenOCD | openocd_eclipse-2020- 09\RK\OpenOCD\doc |
| Rockchip_Developer_Guide_UBoot_Nextdev_CN.pdf | Documentation sur le développement U-Boot | docs\cn\Common\UBOOT |
| Rockchip_Developer_Guide_Linux_AB_System_CN.pdf | Description de la double partition AB | docs\cn\Common\UBOOT |
| Rockchip_Developer_Guide_SDMMC_SDIO_eMMC_CN.pdf | Instructions d'utilisation eMMC | docs\cn\Common\MMC |
| Rockchip_Developer_Guide_UART_CN.pdf | Instructions d'utilisation de l'UART | docs\cn\Common\UART |
| Rockchip_Developer_Guide_RT-Thread_SPIFLASH_CN.pdf | Instructions d'utilisation du SPI FLASH | docs\cn\Common\NVM |

{% endraw %}
