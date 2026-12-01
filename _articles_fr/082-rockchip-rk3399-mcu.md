---
title: 'Rockchip RK3399 MCU: Perilp M0, Mailbox, Firmware Build et Debugging'
description: Adresses complètes de démarrage MCU, cartographie SGRF, horloges/résets, SWD, SCPI et code source, avec des différences de branche CN/EN.
translation_key: 082-rockchip-rk3399-mcu
slug: 082-rockchip-rk3399-mcu
lang: fr
date: '2026-10-20'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- RK3399
- MCU
- Cortex-M0
keywords: ArmSoM Rockchip RK3399 MCU Cortex-M0 Boîte aux lettres
excerpt: Adresses complètes de démarrage MCU, cartographie SGRF, horloges/résets, SWD, SCPI et code source, avec des différences de branche CN/EN.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RK3399 MCU: Perilp M0, Mailbox, Firmware Build et Debugging

## applicabilité ArmSoM et différences de source {#armsom-applicability-and-source-differences}

Référence plate-forme pour l'adaptation de ArmSoM, basée sur la chaîne de démarrage SDK chinois et anglais RK3399 MCU V1.3.0. La source couvre RK3399, Linux 4.4 et l'ancienne miniloader/ATF/U-Boot, pas RK3588/RK3576 ou tous les panneaux ArmSoM. Vérifiez le tableau exact, SDK/BSP, les pilotes du noyau, la réservation sécurisée DDR, le firmware et le câblage SWD. Aucune validation matérielle n'a été effectuée; code, registres et fréquences sont des exemples sources, pas de tests ArmSoM.

Par approbation de l'utilisateur, les quatre langues utilisent la branche source chinoise rk3399-box-m0; l'original anglais dit rk3399-pmu-m0. Les deux formats sont divulgués. Les deux formats PDF sont V1.3.0, mais leurs ID/pages sont différents (CN RK-KF-YF-124/11 pages; EN RK-KF-YF-123/10 pages). L'ajout Jlink en anglais est conservé avec attribution. Ni le PDF n'a de chiffres techniques; aucune n'est inventée.

[Notes de rédaction](/docs/rockchip-rk3399-mcu/EDITORIAL-NOTES.md) · [ArmSoM Docs](https://docs.armsom.org/) · [Rockchip MCU](https://github.com/rockchip-linux/mcu)

| SoC source | Amande source |
| --- | --- |
| RK3399 | 4.4 |

<!-- Source EN PDF p.3, unit 0 -->

## 1. Aperçu de l'unité de gestion de la puce de roche {#1-rockchip-mcu-overview}

<!-- Source EN PDF p.3, unit 1 -->

La famille de processeurs ARM® Cortex®-M offre des avantages aux développeurs, notamment : une utilisation simple, facile à utiliser, très efficace et ultra-faible.

<!-- Source EN PDF p.3, unit 2 -->

Parallèlement, le processeur Cortex-M offre aux développeurs plus de fonctions à moindre coût, ce qui présente des avantages significatifs en termes de réutilisation et d'efficacité du développement. Pour cet avantage, il est largement utilisé dans le domaine des dispositifs embarqués. La simple introduction de Cortex-M0 est la suivante:

<!-- Source EN PDF p.3, unit 3 -->

Le processeur Cortex-M0 utilise l'architecture ARMv6-M basée sur un noyau de processeur 32 bits très intégré et de faible puissance ; il utilise l'architecture von Neumann et la base sur l'ensemble d'instructions de jeu de 16 bits incluant la technologie Thumb-2.

<!-- Source EN PDF p.3, unit 4 -->

Sur la base des avantages ci-dessus de ARM® Cortex®-M, les MCU actuellement intégrés sur le SOC Rockchip sont décrits ci-dessous:

<!-- Source EN PDF p.3, unit 5 -->

Le RK3399 intègre deux Cortex-M0s, "PMU M0" est utilisé par ATF et l'autre "Perilp M0" est ouvert aux clients développés par eux-mêmes.

<!-- Source EN PDF p.3, unit 6 -->

## 2. Développement primaire {#2-primary-development}

<!-- Source EN PDF p.3, unit 7 -->

### 2.1 Préparation de la configuration {#21-configuration-preparing}

<!-- Source EN PDF p.3, unit 8 -->

Ce chapitre introduit principalement la méthode de base du développement de Rockchip MCU basé sur RK3399 Perilp M0.

<!-- Source EN PDF p.3, unit 9 -->

#### 2.1.1 Adresse de démarrage {#211-boot-address}

<!-- Source EN PDF p.3, unit 10 -->

Prenez comme exemple le chemin de démarrage génétique "miniloader + ATF + u-boot".

<!-- Source EN PDF p.3, unit 11 -->

Avec cette méthode, il faut généralement remplir la boîte MCU et la boîte ATF comme "trust.img". Par conséquent, la configuration de paquet suivante est nécessaire pour ajouter à la boîte U.

<!-- Source EN PDF p.3, unit 12 -->

```text
tools/rk_tools/RKTRUST/RK3399TRUST.ini
...
[BL30_OPTION]
SEC=1
PATH=tools/rk_tools/bin/rk33/rk3399bl30_v1.00.bin
ADDR=0x00080000
...
```

<!-- Source EN PDF p.4, unit 13 -->

Comme indiqué ci-dessus, « PATH » est le chemin de stockage du fichier de bin MCU et « ADDR » est l'adresse DDR où commence la charge MCU (également l'adresse de début de MCU). Bien sûr, cette adresse a besoin d'une adresse sécurisée réservée dans DDR. Cette adresse sera transmise au miniloader, qui chargera le bin MCU de ROM à cette adresse de DDR.

<!-- Source EN PDF p.4, unit 14 -->

Bien sûr, si vous utilisez U-Boot ou un autre chargeur comme chargeur de démarrage de premier niveau, vous pouvez aussi emballer et charger le firmware M0 mentionné ci-dessus.

<!-- Source EN PDF p.4, unit 15 -->

Pour la compilation de la boîte MCU, voir le chapitre3.2.2 Compilation.

<!-- Source EN PDF p.4, unit 16 -->

#### 2.1.2 Cartographie des adresses {#212-address-mapping}

<!-- Source EN PDF p.4, unit 17 -->

Le Cortex-M0/Cortex-M3 possède une carte mémoire fixe, ce qui facilite le portage des logiciels entre différents systèmes. L'espace d'adresse est divisé en plusieurs segments, vous pouvez vous référer au chapitre 2.2 du chapitre Modèle de mémoire dans Cortex-M0 Devices Guide d'utilisation générique et au chapitre 7.4.2 dans Rockchip RK3399 TRM. Il suffit généralement de configurer la cartographie des adresses 0x00000000-0x1FFFFF du MCU.

<!-- Source EN PDF p.4, unit 18 -->

Il est à noter que la cartographie d'adresse du RK3399 M0 doit être configurée via SGRF, donc assurez-vous de la configurer dans le module qui peut accéder au SGRF (habituellement dans le minichargeur ou ATF). Prenez 2.1.1 Adresse de démarrage Charger l'adresse comme exemple. La configuration spécifique de la cartographie de mémoire est la suivante:

<!-- Source EN PDF p.4, unit 19 -->

Configuration de l'adresse de démarrage

<!-- Source EN PDF p.4, unit 20 -->

```text
sgrf_perilp_m0_con7 = 0xf << (4 + 16) | (0x080000 >> 28) & 0x0f
sgrf_perilp_m0_con15 = 0xffff << 16 | (0x80000 >> 12) & 0xffff
```

<!-- Source EN PDF p.4, unit 21 -->

Configuration de l'adresse périphérique

<!-- Source EN PDF p.4, unit 22 -->

Le Rockchip MCU a configuré par défaut l'adresse de la carte du périphérique (0x40000000-0x5FFFFFFF), qui aime :

<!-- Source EN PDF p.4, unit 23 -->

`ADDR_MCU = ADDR_CA72 – 0xB8000000`

<!-- Source EN PDF p.4, unit 24 -->

Les périphériques sont ceux énumérés dans le système Rockchip RK3399 TRM Chapitre 2 Aperçu.

<!-- Source EN PDF p.4, unit 25 -->

#### 2.1.3 Configuration de l'horloge {#213-clock-configuration}

<!-- Source EN PDF p.4, unit 26 -->

La source d'horloge Rockchip MCU peut être sélectionnée à partir de CPLL ou GPLL. Voir le CRU RK3399 TRM Chapitre 3. Dans ce chapitre, il est souligné que le registre de configuration CLK est "CRU_CLKSEL_CON24 (0x0160)", où:

<!-- Source EN PDF p.4, unit 27 -->

- `bit[15]`: sélection de sources, `1’b0: CPLL`; `1’b1: GPLL`.
- `bit[12:8]`: diviseur de fréquence pour l'horloge de fonctionnement MCU.

<!-- Source EN PDF p.4, unit 28 -->

Code de référence U-Boot

<!-- Source EN PDF p.5, unit 29 -->

```text
arch/arm/cpu/armv8/rk33xx/clock-rk3399.c
#ifdef CONFIG_PERILP_MCU
    /* peril m0 clk = 300MHz, select gpll as the source clock */
    clk_parent_hz = RKCLK_GPLL_FREQ_HZ;
    clk_child_hz = 300000000; /* HZ */
    div = rkclk_calc_clkdiv(clk_parent_hz, clk_child_hz, 1);

    div = div ? (div - 1) : 0;
    cru_writel((1 << 31) | (0x1F << 24) | (1 << 15) | (div << 8),
    CRU_CLKSELS_CON(24));
#endif
```

<!-- Source EN PDF p.5, unit 30 -->

#### 2.1.4 Réinitialiser l'annulation {#214-reset-cancellation}

<!-- Source EN PDF p.5, unit 31 -->

La dernière étape de l'implémentation du MCU est d'effectuer une annulation de réinitialisation. Lire les informations du registre dans le chapitre 3 CRU Rockchip RK3399 TRM . Le registre réinitialiser annuler du RK3399 Perilp M0 est:

<!-- Source EN PDF p.5, unit 32 -->

`PMUCRU_SOFTRST_CON0(0x0110)`

`PMUCRU_SOFTRST_CON0[5:0] = 4b’0000.`

<!-- Source EN PDF p.5, unit 33 -->

code de référence

<!-- Source EN PDF p.5, unit 34 -->

```text
arch/arm/cpu/armv8/rk33xx/clock-rk3399.c
#ifdef CONFIG_PERILP_MCU
    /* perilp m0 dereset */
    cru_writel(0x00160000, CRU_SOFTRSTS_CON(11));
#endif
```

<!-- Source EN PDF p.5, unit 35 -->

Conseil : La configuration de l'horloge et la réinitialisation peuvent être placées là où le MCU s'attend à fonctionner. Le Rockchip SDK est actuellement placé dans U-Boot.

<!-- Source EN PDF p.5, unit 36 -->

### 2.2 Autres configurations {#22-other-configuration}

<!-- Source EN PDF p.5, unit 37 -->

#### 2.2.1 Activer la configuration JTAG {#221-enable-jtag-configuration}

<!-- Source EN PDF p.5, unit 38 -->

Dans le développement de MCU, il est souvent nécessaire d'utiliser JTAG pour suivre, déboguer et résoudre les problèmes. L'interface de Rockchip MCU JTAG implémente le mode SWD (2-fils) et nécessite la configuration de JTAG iomux pour se connecter.

<!-- Source EN PDF p.5, unit 39 -->

Les détails de configuration iomux du RK3399 Perilp M0 se trouvent au chapitre 7.3 du TRM RK3399, y compris les deux registres suivants:

<!-- Source EN PDF p.5, unit 40 -->

```text
GRF_GPIO4B_IOMUX[9:8] = 2’b10
GRF_GPIO4B_IOMUX[9:8] = 2’b10
```

<!-- Source EN PDF p.6, unit 41 -->

### 2.3 L'unité de mesure communique avec le SoC {#23-mcu-communicated-with-soc}

<!-- Source EN PDF p.6, unit 42 -->

#### 2.3.1 Boîte aux lettres {#231-mailbox}

<!-- Source EN PDF p.6, unit 43 -->

La boîte aux lettres intégrée de la Rockchip SoC a 4 canaux déclenchés par des interruptions. Et les données sont transmises par la mémoire partagée. Rockchip MCU peut communiquer avec SoC via le périphérique de boîte aux lettres. La programmation de la boîte aux lettres RK3399 se trouve dans le chapitre 21 Mailbox Rockchip RK3399 TRM ; RK3368 Mailbox se référer au chapitre 11 Mailbox dans Rockchip RK3368 TRM.

<!-- Source EN PDF p.6, unit 44 -->

Actuellement dans le noyau Linux 4.4, la couche supérieure du pilote Mailbox utilise le protocole SCPI ARM, donc vous devez activer "CONFIG_RK3368_MBOX" et "CONFIG_RK3368_SCPI_PROTOCOL" dans le noyau. En même temps, le code MCU a également besoin du pilote de messagerie et du protocole SCPI.

<!-- Source EN PDF p.6, unit 45 -->

Le DTS de noyau peut être configuré en référence au code ci-dessous.

<!-- Source EN PDF p.6, unit 46 -->

```text
mailbox: mailbox@ff6b0000 {
    compatible = "rockchip,rk3368-mbox-legacy";
    reg = <0x0 0xff6b0000 0x0 0x1000>,
           <0x0 0xff8cf000 0x0 0x1000>; /* the end 4k of sram */
    interrupts = <GIC_SPI 146 IRQ_TYPE_LEVEL_HIGH>,
                   <GIC_SPI 147 IRQ_TYPE_LEVEL_HIGH>,
                   <GIC_SPI 148 IRQ_TYPE_LEVEL_HIGH>,
                   <GIC_SPI 149 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cru PCLK_MAILBOX>;
    clock-names = "pclk_mailbox";
    #mbox-cells = <1>;
    status = "disabled";
};

mailbox_scpi: mailbox-scpi {
    compatible = "rockchip,rk3368-scpi-legacy";
    mboxes = <&mailbox 0>, <&mailbox 1>, <&mailbox 2>;
    chan-nums = <3>;
    status = "disabled";
};
```

<!-- Source EN PDF p.6, unit 47 -->

#### 2.3.2 Partager la mémoire {#232-share-memory}

<!-- Source EN PDF p.6, unit 48 -->

Le Rockchip MCU peut également communiquer avec SoC via le partage de mémoire. Par exemple, partitionner un espace dans INTMEM (SRAM) et le configurer pour être accessible au maître SoC et au MCU, qui implémente la communication de mémoire partagée.

<!-- Source EN PDF p.6, unit 49 -->

Le MCU Rockchip peut également communiquer avec le maître SoC via UART ou d'autres méthodes.

<!-- Source EN PDF p.7, unit 50 -->

## 3. Code de démonstration {#3-demo-code}

<!-- Source EN PDF p.7, unit 51 -->

### 3.1 Renseignez-vous sur le code {#31-fetch-the-code}

<!-- Source EN PDF p.7, unit 52 -->

Chemin du dépôt Git & #160;:

<!-- Source EN PDF p.7, unit 53 -->

https://github.com/rockchip-linux/mcu

<!-- Source EN PDF p.7, unit 54 -->

Utilisez la branche source chinoise `rk3399-box-m0`, telle qu'approuvée par l'utilisateur. Le PDF anglais dit à l'origine `rk3399-pmu-m0`; cette différence est conservée explicitement.

<!-- Source EN PDF p.7, unit 55 -->

### 3.2 Intruduction du code {#32-code-intruduction}

<!-- Source EN PDF p.7, unit 56 -->

#### 3.2.1 Répertoire {#321-directory}

<!-- Source EN PDF p.7, unit 57 -->

```text
rk-mcu>ls -R
.:
build include Makefile src

./build:
arm-gcc-link.ld RK3399M0

./build/RK3399M0:
bin obj

./build/RK3399M0/bin:
RK3399M0.bin RK3399M0.dump RK3399M0.elf RK3399M0.map

./build/RK3399M0/obj:
main.o startup.o

./include:
mcu.h rk3399.h

./src:
main.c startup.c
```

<!-- Source EN PDF p.7, unit 58 -->

build:Utilisez pour stocker le fichier "obj" compilé et le fichier "bin".

<!-- Source EN PDF p.7, unit 59 -->

inclure:Les fichiers d'en-tête.

<!-- Source EN PDF p.7, unit 60 -->

src:Fichier source.

<!-- Source EN PDF p.7, unit 61 -->

Le "startup.c" est le programme d'entrée M0, qui comprend principalement la table vectoriel d'interruption M0 et la fonction d'exécution d'interruption. Le "main.c" est les fonctions principales du programme M0.

<!-- Source EN PDF p.8, unit 62 -->

#### 3.2.2 compilation {#322-compiling}

<!-- Source EN PDF p.8, unit 63 -->

La chaîne d'outils de compilation croisée met en œuvre gcc-arm-none-eabi-v4.8 ou plus récent. La méthode de compilation est la suivante:

<!-- Source EN PDF p.8, unit 64 -->

```text
rk-mcu>make help
usage: make PLAT=<RK3399M0> <all|clean|distclean>

PLAT is used to specify which platform you wish to build.
If no platform is specified in first time, PLAT defaults to:

Supported Targets:
  all Build all the project
  clean Clean the current platform project
  distclean Clean the current project and delete .config

example: build the targets for the RK3399M0 project:
  make PLAT=RK3399M0
```

<!-- Source EN PDF p.8, unit 65 -->

Après la compilation, "build/RK3399M0/bin/RK3399M0.bin" sera généré, puis copiez "RK3399M0.bin" dans le répertoire "tools/rk_tools/bin/rk33/" dans le U-Boot et renommez-le en "rk3399bl30_v1.00.bin", après quoi, suivez 2.1.1 Instructions d'adresse de démarrage, recompilez U-Boot, et l'emballage de la bin M0 dans trust.img .

<!-- Source EN PDF p.8, unit 66 -->

#### 3.2.3 Développement interrompu {#323-interrupt-development}

<!-- Source EN PDF p.8, unit 67 -->

La table vectorielle d'interruption M0 peut être vue à Cortex-M0 Devices Guide de l'utilisateur générique Chapitre 2.3 Modèle d'exception.

<!-- Source EN PDF p.8, unit 68 -->

Le programme de démonstration de référence dans -.src/startup.c-. a le code de référence suivant:

<!-- Source EN PDF p.8,9, unit 69 -->

```text
/**
  * The minimal vector table for a Cortex M3. Note that the proper constructs
  * must be placed on this to ensure that it ends up at physical address
  * 0x00000000.
  */
__attribute__ ((used,section(".isr_vector")))
void (* const g_pfnVectors[])(void) =
{
    /* core Exceptions */
    (void *)&pstack[STACK_SIZE], /* the initial stack pointer */
    reset_handler,
    nmi_handler,
    hardware_fault_handler,
    0,0,0,0,0,0,0,
    svc_handler,
    0,0,
    pend_sv_handler,
    systick_handler,

    /* external exceptions */
    0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,
    0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
};
```

<!-- Source EN PDF p.9, unit 71 -->

Il y a 16 exceptions internes de Coretex-M0 , qui de "g_pfnVectors[0]" à "g_pfnVectors[15]", vous pouvez enregistrer et implémenter la fonction de gestion des exceptions de référence en fonction de l'application réelle.

<!-- Source EN PDF p.9, unit 72 -->

Le Cortex-M0 peut gérer 32 interruptions externes, se référer à "g_pfnVectors[16]" pour "g_pfnVectors[47]".

<!-- Source EN PDF p.9, unit 73 -->

RK3399 Perilp M0 introduit un arbiter d'interruption qui étend 32 interrompt externes à 256, voir le chapitre 7.4.6 Arbiter source d'interruption pour PERILPM0 dans Rockchip RK3399 TRM. Bien sûr, pour utiliser l'arbiter, vous êtes tenu de configurer le bit de masque de référence. Après avoir reçu l'interruption, M0 doit juger la source d'interruption spécifique en fonction du bit de masque correspondant.

<!-- Source EN PDF p.9, unit 74 -->

L'interface de l'Arbiter se trouve dans "include/rk3399.h"

<!-- Source EN PDF p.9, unit 75 -->

```text
M0_INT_ARB_SET_MASK() // Set interrupt mask
M0_INT_ARB_GET_FLAG() // Get interrupt bit
```

<!-- Source EN PDF p.9, unit 76 -->

À propos de l'interruption externe prise en charge par RK3399 Perilp M0 , veuillez vous référer au chapitre 2.4 Connexion d'interruption du système pour Cortex-M0 dans Rockchip RK3399 TRM.

<!-- Source EN PDF p.9, unit 77 -->

## 4. Débogue de l'unité de mesure {#4-mcu-debug}

<!-- Source EN PDF p.9, unit 78 -->

### 4.1 Débogue JTAG {#41-jtag-debug}

<!-- Source EN PDF p.9, unit 79 -->

Réglez iomux, tck, tms sur JTAG dans GRF, veuillez vous référer à 2.2.1 Activer la configuration JTAG.

<!-- Source EN PDF p.9, unit 80 -->

Interrupteur JTAG ou commutateur "tck/tms" pour le MCU;

<!-- Source EN PDF p.9, unit 81 -->

DS-5, ICE ou Jlink se connectent au MCU pour le débogage. (Jlink est listé par la source anglaise; les listes chinoises DS-5 et ICE.)

<!-- Source EN PDF p.9, unit 82 -->

### 4.2 Impression de la console {#42-console-printing}

<!-- Source EN PDF p.9, unit 83 -->

M0 peut accéder directement au registre UART pour l'impression et le débogage.

<!-- Source EN PDF p.9, unit 84 -->

MCU implémente le même UART que le maître SoC, il est recommandé d'éteindre l'impression M0 pendant le fonctionnement normal pour éviter que le système soit anormale en raison de l'accès irrégulier à UART.

<!-- Source EN PDF p.9, unit 85 -->

### 4.3 Registre de lecture et d'écriture {#43-read-and-write-register}

<!-- Source EN PDF p.9, unit 86 -->

Le système peut être maintenu sur la ligne de commande U-Boot ou Kernel et le registre d'état MCU peut être lu via io pour afficher l'état MCU.

<!-- Source EN PDF p.9, unit 87 -->

C'est aussi une méthode pour écrire l'état de la clé MCU vers le registre GRF inactif et lire ensuite sa valeur sur la ligne de commande U-Boot ou noyau pour juger de l'état de fonctionnement actuel du MCU.

<!-- Source EN PDF p.10, unit 88 -->

## 5. Document de référence {#5-reference-document}

<!-- Source EN PDF p.10, unit 89 -->

Cette section énumère les documents pertinents publiés par des tiers:

<!-- Source EN PDF p.10, unit 90 -->

- Cortex-M0 Appareils Guide d'utilisation générique
- Manuel de référence technique Cortex-M0
- Rockchip RK3399 TRM V1.4

{% endraw %}
