---
title: 'Guide du développeur de Rockchip U-Boot Nextdev: Boot, Pilotes, FIT et Configuration de la Plateforme'
description: 'Référence complète de la plate-forme V2.37.0 U-Boot Nextdev : flux de démarrage, modèle de périphérique, pilotes, FIT, coffre sécurisé, SPL, outils et appendice.'
excerpt: U-Boot Nextdev guide de développement basé sur la source complète avec des limites de plate-forme et des notes éditoriales traçables.
translation_key: 157-rockchip-uboot-nextdev
slug: 157-rockchip-uboot-nextdev
lang: fr
date: '2026-10-24'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- U-Boot
- Linux
- FIT
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}



Référence de la plateforme ArmSoM basée sur les guides de développeurs U-Boot U-Boot anglais et chinois Nextdev V2.37.0 (329 et 314 pages PDF). Le tableau source de support de la plate-forme est conservé ci-dessous; il n'est pas un énoncé général de support pour tous les tableaux ArmSoM. Faites correspondre le logiciel SoC, le DTS de carte, SDK/BSP, la branche U-Boot, le firmware DDR et le noyau de confiance avant d'adapter ces exemples. Aucune validation matérielle ni mesure de performance n'a été effectuée. Les tests et les registres de sources demeurent des exemples de sources. Les chiffres en anglais sont utilisés dans cette édition anglaise et dans les traductions russo-allemandes.

Rapprochement des sources : les deux PDF portent V2.37.0 et les mêmes 393 rubriques numérotées. Cette édition conserve le texte technique et les exemples complets en anglais dans leur ordre de provenance; le chinois est la base de la prose russe/allemande. Les fragments de rupture de page diffèrent, pas nécessairement la fonctionnalité. Deux tables en anglais faussement détectées dans §§1.11 et 5.3.4 sont des codes, restaurés comme code contre les deux sources. Les noms de micrologiciels dans §14.1 (RK3566/RK3568 lignes nommant des fichiers rk3588) et §14.4 (RK3588 nommage rk3568-dfu.config) sont conservés incertitudes source, pas les recommandations pour flasher un autre micrologiciel puce. Les marqueurs TODO originaux restent inachevés. Vérifier par rapport au SDK/TRM réel. Flash efface, OTP/eFuse écrit, gravure des clés, modifications de partition et exemples de signature/démarrage peuvent irréversiblement affecter le matériel ou les données; aucun n'a été exécuté pendant la préparation.

Autres incertitudes de source partagée: `CONFIG_ENV_IS_NOWHERE_XXX` au §4.8.2 est conservé tel qu'écrit. Dans la description d'initialisation du régulateur, la source répète deux fois `regulator-min-microvolt`; aucune substitution silencieuse avec une autre propriété n'est faite. Certains exemples de code source contiennent des marques de ponctuation ou de citation typographique. Vérifiez les définitions et la syntaxe du SDK avant d'appliquer n'importe quel exemple.

[Documentation ArmSoM](https://docs.armsom.org/) · [Source U-Boot pour puces de roche](https://github.com/rockchip-linux/u-boot)

| Jeu de puces | Minichargeur + démarrage U RKIMG | SPL + démarrage u FIT |
| --- | --- | --- |
| RV1108 | Y |  |
| RK3036 | Y |  |
| RK3126C | Y |  |
| RK3128 | Y |  |
| RK3229 | Y |  |
| RK3288 | Y |  |
| RK3308 | Y |  |
| RK3326/PX30 | Y |  |
| RK3328 | Y |  |
| RK3368/PX5 | Y |  |
| RK3399 | Y |  |
| RK1808 | Y |  |
| RV1126/RV1109 |  | Y |
| RK3566/RK3568 |  | Y |
| RK3588 |  | Y |
| RV1106/RV1103 |  | Y |
| RK3528 |  | Y |
| RK3562 |  | Y |
| RK3576 |  | Y |
| RV1106B/RV1103B |  | Y |
| RK3506 |  | Y |
| RV1126B |  | Y |

## 1. Chapitre 1 Introduction de base {#1-chapter-1-basic-introduction}

### 1.1 Caractéristique {#11-feature}

v2017(next-dev) est la version développée par RK de la version officielle v2017.09 de U-Boot, et elle supporte toutes les puces grand public vendues par RK. Les principales fonctionnalités prises en charge sont : Supporte le démarrage du firmware RK Android ; Supporte le démarrage du firmware Android AOSP ; Supporte le démarrage du firmware Linux Distro ; Supporte le miniloader Rockchip et le démarrage du préloader SPL/TPL ; Supporte les LVDS, EDP, MIPI, HDMI, CVBS, RGB et autres appareils d'affichage. Support eMMC, Nand Flash, SPI Nand flash, SPI NOR flash, carte SD, disque flash USB et autres périphériques de stockage; Supports FAT, EXT2 et EXT4 systèmes de fichiers; Supports GPT, RK tables de partition de paramètres; Supporte la puissance sur LOGO, animation de charge, gestion de faible puissance, gestion de l'énergie; Supports I2C, PMIC, CHARGE, GUAGE DE FUEL, USB, GPIO, PWM, GMAC, eMMC, NAND, Interrupt, etc.; Supporte le stockage des fournisseurs en sauvegardant les données et la configuration de l'utilisateur. Prend en charge le gadget USB RockUSB et Google Fastboot pour écrire eMMC; prend en charge le stockage de masse, l'éthernet, le HID et d'autres périphériques USB; prend en charge la sélection dynamique du noyau DTB par état matériel;

### 1.2 Version {#12-version}

Il existe deux versions de U-Boot de RK, y compris v2014 et v2017, nommées en interne rkdevelop et next-dev, respectivement. Deux méthodes sont disponibles pour l'utilisateur afin de confirmer si l'U-Boot actuel est le v2017. Méthode 1: Vérifiez si le numéro de version Makefile est 2017.

```text
#
## Chapter-1 SPDX-License-Identifier:      GPL-2.0+
#

VERSION = 2017
PATCHLEVEL = 09
SUBLEVEL =
EXTRAVERSION =
NAME =
......
```

Méthode 2: Vérifiez si la première ligne officielle de l'impression de démarrage est U-Boot 2017.09.

```text
U-Boot 2017.09-01818-g11818ff-dirty (Nov 14 2019 - 11:11:47 +0800)
......
```

Projet open source: v2017 a été open source et régulièrement mis à jour à Github: https://github.com/r ockchip-linux/u-boot version du noyau: v2017 nécessite RK version du noyau &gt;= 4.4

### 1,3 DM {#13-dm}

DM (Driver Model) est le modèle standard de développement de pilote-dispositif d'U-Boot, qui est très similaire au modèle de pilote-dispositif du noyau. v2017 suit également le cadre DM pour développer différents modules fonctionnels. Il est donc recommandé que les lecteurs lisent la documentation du SM d'abord pour comprendre les principes et la mise en oeuvre de l'architecture du SM. RÉPONSE:

```text
./doc/driver-model/README.txt
Terminology
-----------

Uclass - a group of devices which operate in the same way. A uclass provides
         a way of accessing individual devices within the group, but always
         using the same interface. For example a GPIO uclass provides
         operations for get/set value. An I2C uclass may have 10 I2C ports,
         4 with one driver, and 6 with another.

Driver - some code which talks to a peripheral and presents a higher-level
         interface to it.

Device - an instance of a driver, tied to a particular port or peripheral.
```

Résumé: uclass : Déploiement pilote modèle de périphérique périphérique pilote Code de base:

```text
./drivers/core/
```

### 1.4 Sécurité {#14-security}

U-Boot appartient au système de sécurité Non-Secure World dans ARM TrustZone, il ne peut pas accéder directement à des ressources sécurisées (par exemple, mémoire sécurisée, otp sécurisé, effuse) et doit utiliser la confiance pour y accéder indirectement. U-Boot fonctionne en mode suivant sur les plateformes RK.

```text
32-bit platform: Non-Secure PL1
64-bit platform:  EL2(Always be Non-Secure)
```

### 1.5 Ordre de démarrage {#15-boot-order}

La plate-forme RK dispose actuellement de deux ensembles de méthodes de démarrage, selon que le code Loader de niveau frontal est open source ou non:

```text
//  Front loader closed source
BOOTROM => ddr bin => Miniloader => TRUST => U-BOOT => KERNEL
// Front loader open source
BOOTROM => TPL => SPL => TRUST => U-BOOT => KERNEL
```

TPL est équivalent à ddr bin, SPL est équivalent à miniloader. la combinaison de TPL+SPL réalise la même fonction que RK source fermée ddr.bin+miniloader, et peut être remplacée l'un par l'autre.

### 1.6 Sonde de conduite {#16-driver-probe}

Bien que U-Boot introduit le modèle de développement de périphérique-pilote, il ne lancera pas automatiquement la sonde du périphérique-pilote enregistré comme le noyau le fait pendant la phase d'initialisation. La sonde du pilote doit être initiée avec l'appel actif de l'utilisateur. L'interface est la suivante:

```text
int uclass_get_device(enum uclass_id id, int index, struct udevice **devp);
int uclass_get_device_by_name(enum uclass_id id, const char *name,
                              struct udevice **devp);
int uclass_get_device_by_seq(enum uclass_id id, int seq, struct udevice **devp);
int uclass_get_device_by_of_offset(enum uclass_id id, int node, struct udevice **devp);
int uclass_get_device_by_ofnode(enum uclass_id id, ofnode node, struct udevice **devp);
int uclass_get_device_by_phandle_id(enum uclass_id id,
                                    int phandle_id, struct udevice **devp);
int uclass_get_device_by_phandle(enum uclass_id id,
                                 struct udevice *parent, struct udevice **devp);
int uclass_get_device_by_driver(enum uclass_id id,
                                const struct driver *drv, struct udevice **devp);
int uclass_get_device_tail(struct udevice *dev, int ret, struct udevice **devp);
......
```

Appels de base vers les interfaces ci-dessus:

```text
int device_probe(struct udevice *dev);  // Users are recommended to understand the internal
implementation!
```

### 1.7 Shell {#17-shell}

La Shell d'U-Boot s'appelle CLI(Command Line Interface), les utilisateurs peuvent personnaliser CMD en fonction de leurs besoins. En plus de l'aide fournie par le Shell, le CMD peut être appelé code via run_command() et run_command_list()».

```text
int run_command(const char *cmd, int flag)
int run_command_list(const char *cmd, int len, int flag)
```

### 1.8 Commande de démarrage {#18-boot-command}

U-Boot lance finalement le noyau avec la commande de démarrage définie par CONFIG_BOOTCOMMAND . La commande CONFIG_PREBOOT pré-boot est également exécutée avant l'exécution de CONFIG_BOOTCMD , qui est généralement définie comme vide.

### 1.9 TPL/SPL/U-Boot {#19-tplsplu-boot-proper}

En utilisant différentes conditions de compilation, U-Boot peut, avec le même ensemble de code, obtenir trois chargeurs fonctionnels différents, TPL/SPL/U-Boot-proper. TPL (Tiny Program Loader) et SPL (Secondary Program Loader) sont des chargeurs à un stade plus précoce que U-Boot : TPL : Courir dans sram, responsable de l'initialisation de ddr ; SPL : Courir dans ddr, responsable de l'initialisation de bas niveau du système, et charger le firmware ultérieur (trust.img et uboot.img); U-Boot proprement dit : Courir dans le ddr, Nous l'appelons habituellement -U-Boot, responsable du démarrage du noyau ; Note : Le terme U-Boot propre est utilisé pour le distinguer de SPL. Pour le bien de la convention, toutes les références à U-Boot proprement dit dans les chapitres suivants seront abrégées à U-Boot. Processus de démarrage :

```text
BOOTROM => TPL(ddr bin) => SPL(miniloader) => TRUST => U-BOOT => KERNEL
```

Pour plus de renseignements, veuillez consulter le doc/README.TPL et le doc/README.SPL

### 1.10 Résultats de construction {#110-build-output}

U-Boot générera des fichiers importants dans le répertoire racine après une compilation réussie de U-Boot(les fichiers générés par TPL/SPL ne sont disponibles que lorsque la compilation TPL/SPL est prise en charge):

```text
// U-Boot phase
./u-boot.map            // MAP table file
./u-boot.sym            // SYMBOL table file
./u-boot                // ELF files, kernel-like vmlinux (important!)
./u-boot.dtb            //  u-boot's own dtb file
./u-boot.bin            // Executable binary file that will be packaged as uboot.img for
                       programming

// SPL phase
./spl/u-boot-spl.map    // MAP table file
./spl/u-boot-spl.sym    // SYMBOL table file
./spl/u-boot-spl        // ELF files, kernel-like vmlinux (important!)
./spl/u-boot-spl.dtb    // spl's own dtb file
./spl/u-boot-spl.bin    // Executable binary file that will be packaged into a loader for
                         programming

// TPL phase
./tpl/u-boot-tpl.map    // MAP table file
./tpl/u-boot-tpl.sym    // SYMBOL table file
./tpl/u-boot-tpl        // ELF files, kernel-like vmlinux (important!)
./tpl/u-boot-tpl.dtb    // tpl's own dtb file
./tpl/u-boot-tpl.bin    // Executable binary file that will be packaged into a loader for
                         programming
```

### 1.11 Variables environnementales {#111-environment-variables}

ENV (Environment-Variables) est une méthode globale de gestion et de livraison des données supportée par U-Boot, le principe est de construire une table de cartographie HASH, et de gérer les données utilisateur comme entrées de table =key-data=. EVN est généralement utilisé pour définir les paramètres de configuration de la plate-forme tels que l'adresse de chargement du firmware, la configuration réseau (ipaddr, serverip), bootcmd, bootargs, qui peut être imprimé par l'utilisateur en utilisant la commande printenv à la ligne de commande.

Les utilisateurs peuvent choisir de sauvegarder les données ENV dans le stockage local Les données ENV sont limitées à U-Boot seulement et ne peuvent pas être transmises directement au noyau ou analysées par le noyau. La couche utilisateur peut accéder aux données ENV via l'outil fw_printenv fourni par U-Boot L'adresse de stockage et la taille des données ENV sur la plate-forme RK sont définies comme suit (unité: octet):

```text
if ARCH_ROCKCHIP
config ENV_OFFSET
        hex
        depends on !ENV_IS_IN_UBI
        depends on !ENV_IS_NOWHERE
        default 0x3f8000
        help
          Offset from the start of the device (or partition)

config ENV_SIZE
        hex
        default 0x8000
        help
          Size of the environment storage area
endif
```

### 1.12 STS U-Boot {#112-u-boot-dts}

U-Boot possède son propre fichier DTS, et le fichier DTB correspondant est automatiquement généré lors de la compilation, puis ajouté à la fin de u-boot.bin. Répertoire de fichiers & #160;:

```text
arch/arm/dts/
```

Le fichier DTS à utiliser pour chaque plateforme est spécifié par CONFIG_DEFAULT_DEVICE_TREE dans defconfig.

### 1.13 Réinstallation {#113-relocation}

Habituellement, pendant la phase de démarrage, U-Boot est chargé dans l'adresse DRAM basse par le chargeur de démarrage précédent, et après avoir terminé le processus board_f.c, U-Boot se relocalisera à une adresse réservée à la fin de la mémoire (appelée relocalisation, l'emplacement dépend de la disposition de la mémoire du U-Boot). Après la réinstallation, le processus board_r.c se poursuit. Ceci peut être reconnu par le message de démarrage :

```text
U-Boot 2017.09-gabfd1c5e3d-210202-dirty #cjh (Mar 08 2021 - 16:57:31 +0800)

Model: Rockchip RK3568 Evaluation Board
PreSerial: 2, raw, 0xfe660000
DRAM:  2 GiB
Sysmem: init
// relocate to ddr where first address offset 0x7d304000. If the offset is 0, no relocation
is executed.

Relocation Offset: 7d304000, fdt: 7b9f8ed8
Using default environment
......
```

## 2. Chapitre 2 Architecture RK {#2-chapter-2-rk-architecture}

Ce chapitre présente aux utilisateurs quelques éléments de base, fonctionnalités, etc. importants sur la plateforme RK.

### 2.1 Préface {#21-preface}

Toutes les références pour activer/désactiver l'élément de configuration CONFIG_ dans tout le texte se réfèrent à activer ou désactiver le fichier au moyen de make menuconfig . Sauf pour certains éléments de configuration CONFIG_ qui sont définis directement dans le fichier .h. Ne pas activer/désactiver l'élément de configuration CONFIG_ directement dans le fichier defconfig pour éviter que .config ne prenne effet en raison des dépendances de configuration définies dans Kconfig. Veuillez utiliser make savedefconfig lors de la mise à jour de defconfig.

### 2.2 Documentation de la plate-forme {#22-platform-documentation}

Catalogue de la plateforme :

```text
./arch/arm/include/asm/arch-rockchip/
./arch/arm/mach-rockchip/
./board/rockchip/
./include/configs/
```

defconfig catalogue :

```text
./configs/
```

Documentation de base au niveau des conseils d'administration publics!

```text
./arch/arm/mach-rockchip/board.c
```

### 2.3 Configuration de la plate-forme {#23-platform-configuration}

fichiers de configuration Les éléments de configuration, les paramètres pour chaque plate-forme sont généralement situés dans les emplacements suivants:

```text
//Public documents for each platform (developers usually don't need to modify them)
./arch/arm/mach-rockchip/Kconfig
./include/configs/rockchip-common.h

// Unique to each platform, here taking RK3399 as an example
./include/configs/rk3399_common.h
./include/configs/evb_rk3399.h
./configs/rk3399_defconfig
```

Note de configuration : Les configurations importantes définies dans rockchip-common.h, rkxxx_common.h et evb_rkxxx.h sont décrites ci-dessous. RKIMG_DET_BOOTDEV: commande de détection du type de stockage, détecte le type de périphérique de stockage actuel de façon scan-by-scan; RKIMG_BOOTCOMMAND: commande de démarrage de noyau; ENV_MEM_LAYOUT_SETTINGS: adresses de chargement de firmware, y compris ramdisk/fdt/kernel; PARTS_DEFAULT: table de partition GPT par défaut, utilisé dans certains cas lorsqu'aucune table de partition GPT valide n'est trouvée dans le magasin ROCKCHIP_DEVICE_SETTINGS : Commandes liées à la périphérie, spécifiant principalement stdio (qui comprend généralement des commandes de boost du module d'affichage); BOOTENV : Commandes de détection de périphériques de démarrage lors du démarrage de Linux en mode distro CONFIG_SYS_MALLOC_LEN : La taille du pool de mémoire malloc; CONFIG_SYS_TEXT_BASE : Adresse de départ pour l'opération U-Boot; CONFIG_BOOTCOMMAND : Commande de démarrage, typiquement définie comme RKIMG_BOOTCOMMAND; CONFIG_PREBOOT: commande pré-démarrage, exécutée avant CONFIG_BOOTCOMMAND; CONFIG_SYS_MMC_ENV_DEV: lorsque MMC est utilisé comme support de stockage ENV, dev num est généralement 0 Voici un exemple de RK3399: ./include/configs/rockchip-common.h:

```text
......
#define RKIMG_DET_BOOTDEV \                           // Dynamically detects the current
storage type
    "rkimg_bootdev=" \
    "if mmc dev 1 && rkimgtest mmc 1; then " \
        "setenv devtype mmc; setenv devnum 1; echo Boot from SDcard;" \
    "elif mmc dev 0; then " \
        "setenv devtype mmc; setenv devnum 0;" \
    "elif rknand dev 0; then " \
        "setenv devtype rknand; setenv devnum 0;" \
        "elif rksfc dev 0; then " \
                "setenv devtype rksfc; setenv devnum 0;" \
    "fi; \0"

#define RKIMG_BOOTCOMMAND \
    "boot_android ${devtype} ${devnum};" \           // Booting android format firmware
    "bootrkp;" \                                     // Booting RK format firmware
    "run distro_bootcmd;"                            // Booting the linux firmware
......
```

./include/configs/rk3399_common.h:

```text
......
#ifndef CONFIG_SPL_BUILD
#define ENV_MEM_LAYOUT_SETTINGS \        // Firmware loading address
    "scriptaddr=0x00500000\0" \
    "pxefile_addr_r=0x00600000\0" \
    "fdt_addr_r=0x01f00000\0" \
    "kernel_addr_r=0x02080000\0" \
    "ramdisk_addr_r=0x0a200000\0"

#include <config_distro_bootcmd.h>
#define CONFIG_EXTRA_ENV_SETTINGS \
    ENV_MEM_LAYOUT_SETTINGS \
    "partitions=" PARTS_DEFAULT \        // Default GPT partition table
    ROCKCHIP_DEVICE_SETTINGS \
    RKIMG_DET_BOOTDEV \
    BOOTENV                              // Booting device detection command when booting
                                          linux
#endif

#define CONFIG_PREBOOT                   // Pre-boot commands that are executed before
                                        CONFIG_BOOTCOMMAND
......
```

./include/configs/evb_rk3399.h:

```text
......
#ifndef CONFIG_SPL_BUILD
#undef CONFIG_BOOTCOMMAND
#define CONFIG_BOOTCOMMAND RKIMG_BOOTCOMMAND // Define boot command (set to
                                              RKIMG_BOOTCOMMAND)
#endif
......
#define ROCKCHIP_DEVICE_SETTINGS \           // Enable display module
        "stdout=serial,vidconsole\0" \
        "stderr=serial,vidconsole\0"
......
```

### 2.4 Processus de démarrage {#24-boot-process}

Le processus de démarrage U-Boot pour la plate-forme RK est comme suit, seulement quelques-unes des étapes importantes sont listées

```text
start.s
    // assembly environment
    => IRQ/FIQ/lowlevel/vbar/errata/cp15/gic   // ARM architecture related lowlevel
                                                initialization
    => _main
        => stack                               // Prepare the stack needed for the C
                                              environment
        // [Phase 1] Initialization of the C environment, initiating a series of function
calls
        => board_init_f: init_sequence_f[]
            initf_malloc
            arch_cpu_init                      // [Lowlevel initialization of SoCs]
            serial_init                        // Serial port initialization
            dram_init                          // [Getting ddr capacity information]
            reserve_mmu                        // Reserve memory from the end of ddr to a
                                                lower address.
            reserve_video
            reserve_uboot
            reserve_malloc
            reserve_global_data
            reserve_fdt
            reserve_stacks
            dram_init_banksize
            sysmem_init
            setup_reloc                        //Determine the address of the U-Boot
                                             itself to be relocated
        // Compilation environment
        => relocate_code                       // Compilation of U-Boot code to implement
relocation
        // [Phase 2] C environment initialization, initiating a series of function calls
        => board_init_r: init_sequence_r[]
            initr_caches                       // Enable MMU and I/Dcache
            initr_malloc
            bidram_initr
            sysmem_initr
            initr_of_live                      // Initialize of_live
            initr_dm                           // Initializing the dm framework
            board_init                         // [Platform initialization, the core part]
                board_debug_uart_init          // Serial port iomux, clk configuration
                init_kernel_dtb                // [Switch to kernel dtb]!
                clks_probe                     // Initialize system frequency
                regulators_enable_boot_on      // Initialize system power
                io_domain_init                 // io-domain initialization
                set_armclk_rate                // __weak, ARM boost (implemented on demand
by the platform)
                dvfs_init                      // wide-temperature chip frequency modulation
and voltage control
                rk_board_init                  // __weak, implemented by each specific
platform
            console_init_r
            board_late_init                    // [Platform late initialization]
                rockchip_set_ethaddr           // Setting the mac address
                rockchip_set_serialno          // Setting serialno
                setup_boot_mode                // Parsing the “reboot xxx” command
                                               // Recognizes key and loader modes, recovery
                charge_display                 // U-Boot charge
                rockchip_show_logo             // Display boot logo
                soc_clk_dump                   // print clk tree
                rk_board_late_init             // __weak, implemented by each specific
platform
            run_main_loop                      // [Enter command line mode, or execute the
boot command]
```

### 2.5 Mise en page de la mémoire {#25-memory-layout}

Le U-Boot est chargé par le chargeur prédécesseur à l'adresse CONFIG_SYS_TEXT_BASE, et initialise en examinant la capacité de mémoire totale du système actuel, qui est supposé être un maximum de 4GB disponible sur les plates-formes 32 bits (mais n'affecte pas la reconnaissance de la capacité par le noyau), et toute la mémoire est supposée être disponible sur les plates-formes 64 bits. Puis, à travers une série d'interfaces reserve_xxx(), elle réserve la mémoire dont elle a besoin depuis la fin de la mémoire en avant, et se déplace finalement dans un certain espace réservé. La mise en page globale de l'utilisation de la mémoire est la suivante, en utilisant ARM64 comme exemple (le cas régulier) :

| Nom | Démarrer le désactivation de l'addr | Taille | Utilisation | Sécurisation |
| --- | --- | --- | --- | --- |
| ATF | 0x00000000 | 1M | Firmware fiable de l'ARM | Oui |
| SHM | 0x00100000 | 1M | SHM, magasin | Non |
| OP-TEE | 0x08400000 | 2M~30M | Voir le Manuel de développement des TEE | Oui |
| FDT | fdt_addr_r | - | noyau dtb | Non |
| KERNEL | kernel_addr_r | - | image du noyau | Non |
| RAMDISK | ramdisk_addr_r | - | image de disque | Non |
| ...... | - | - | - | - |
| FASTBOOT | - | - | tampon Fastboot | Non |
| ...... | - | - | - |  |
| SP | - | - | pile | Non |
| FDT | - | taille de (dtb) | U-Boot dtb | Non |
| GD | - | taille de (gd) | - | Non |
| Conseil | - | Taille de(bd_t) | - | Non |
| MALLOC | - | CONFIG_SYS_MALLOC_LEN | Espace de tas système | Non |
| U-Boot | - | taille de (mon) | image de démarrage u | Non |
| Vidéo FB | - | Taille de fb | 32M | Non |
| Tableau TLB | RAM_TOP-64K | 32K | Tableau de page MMU | Non |

La colonne Démarrer Addr Offset dans le tableau ci-dessus indique l'offset d'adresse basé sur la base DDR; L'adresse et la taille Fastboot sont déterminées par configuration: CONFIG_FASTBOOT_BUF_ADDR, CONFIG_FASTBOOT_BUF_SIZE. Vidéo FB/U-Boot/Malloc/Board/Gd/Fdt/Sp est alloué de haut en bas en fonction de la taille réelle des besoins; plates-formes 64 bits: ATF est nécessaire pour ARMv8, OP-TEE est optionnel; plates-formes 32 bits: seul le noyau OP-TEE disponible fdt/kernel/ramdisk est l'adresse du firmware que U-Boot doit charger, défini par ENV_MEM_LAYOUT_SETTINGS; L'adresse et la taille du tampon nécessaire pour la fonctionnalité Fastboot sont définies dans defconfig; L'espace occupé par OP-TEE doit être basé sur la demande réelle, le maximum est de 30M; où OP-TEE sur RK1808/RK3308 est placé à l'adresse basse, pas à 0x8400000;

### 2.6 Mise en page du stockage {#26-storage-layout}

La disposition de stockage du programme RK linux est la suivante, et le programme Android est fondamentalement la même, sauf que la définition de boot/rootfs est différente de celle de la plate-forme linux, qui peut être utilisée pour la référence.

![Figure source, anglais PDF p28](/docs/rockchip-uboot-nextdev/assets/en-p028-figure-01.webp)

Référence de l'image: http://opensource.rock-chips.com/wiki_Partitions

### 2.7 Aliases {#27-aliases}

Il y a des alias spéciaux dans U-Boot qui diffèrent de ceux définis dans le noyau DTS. eMMC/SD sont collectivement appelés dispositifs mmc en U-Boot, en utilisant les numéros 0 et 1 pour la différenciation; SD a une priorité de démarrage plus élevée que eMMC.

```text
mmc1: indicates sd
mmc0: indicates emmc
```

### 2.8 AMP {#28-amp}

U-Boot pour la plate-forme RK prend en charge AMP (Asymétrique Multi-Processing) firmware boot. Pour plus de références, veuillez consulter la section Modules pilotes.

### 2.9 Atags {#29-atags}

Le processus de démarrage de la plate-forme RK:

```text
BOOTROM => ddr-bin => Miniloader => TRUST => U-BOOT => KERNEL
```

Certaines informations de configuration peuvent être transmises entre les différents niveaux de firmware sur la plate-forme RK via le mécanisme ATAGS. Champ d'application: ddr-bin, miniloader, trust, U-Boot, à l'exclusion du noyau Contenu passé: configuration du port série, type de stockage, mémoire occupée par ATF et OP-TEE, capacité ddr, etc. Mise en œuvre du code:

```text
./arch/arm/include/asm/arch-rockchip/rk_atags.h
./arch/arm/mach-rockchip/rk_atags.c
```

### 2.10 Bidram/Sysmem {#210-bidramsysmem}

U-Boot peut utiliser toute la mémoire du système, et réserver la mémoire nécessaire pour le système de l'adresse haute à l'adresse basse, après avoir réservé la mémoire, il reste généralement un grand espace mémoire. U- Boot n'a pas de mécanisme pour gérer cet espace, donc la plate-forme RK introduit le mécanisme de bidram, bloc mémoire sysmème pour gérer ce bloc de mémoire. Ainsi, avec le mécanisme de gestion des malloc existant de U-Boot, la plate-forme RK gère toute la mémoire système à travers le sysmème + bidram + malloc, prévenant ainsi les problèmes tels que les conflits de mémoire.

```text
low-addr                                                                    high-addr
|-----------------------------------------------------------|-----------------|
|             no management                                 | system used     |
|-----------------------------------------------------------|-----------------|
0x0                                                                          N GB
```

bidram: Gérez les blocs de mémoire qui ne sont pas disponibles au stade u-boot et noyau et doivent être éliminés, par exemple l'espace occupé par ATF et OP-TEE.

sysmem: Gère les blocs de mémoire visibles et disponibles pour le noyau. Par exemple, l'espace occupé par fdt, ramdisk, noyau et fastboot. Code connexe :

```text
./lib/sysmem.c
./lib/bidram.c
./include/memblk.h
./arch/arm/mach-rockchip/memblk.c
```

Le tableau suivant montre les informations de gestion de la mémoire pour bidram et sysmem, qui est rejeté lorsqu'un bloc est initialisé ou alloué anormalement. Voici une brève description. Tableau d'information mémoire bidram:

```text
bidram_dump_all:
    --------------------------------------------------------------------
    // <1> Here shows the total capacity information of the ddr that U-Boot got from the
previous loader, which is 2GB in total
    memory.rgn[0].addr     = 0x00000000 - 0x80000000 (size: 0x80000000)

    memory.total           = 0x80000000 (2048 MiB. 0 KiB)
    --------------------------------------------------------------------
    // <2> This shows information about the memory that has been set aside for each
firmware, which is unvisible to the kernel.
    reserved.rgn[0].name   = "ATF"
                   .addr   = 0x00000000 - 0x00100000 (size: 0x00100000)
    reserved.rgn[1].name   = "SHM"
                   .addr   = 0x00100000 - 0x00200000 (size: 0x00100000)
    reserved.rgn[2].name   = "OP-TEE"
                   .addr   = 0x08400000 - 0x0a200000 (size: 0x01e00000)

    reserved.total         = 0x02000000 (32 MiB. 0 KiB)
    --------------------------------------------------------------------
    // <3> Here is how the core algorithm organizes the reserved information for <2> above,
e.g., it will merge adjacent blocks
    LMB.reserved[0].addr   = 0x00000000 - 0x00200000 (size: 0x00200000)
    LMB.reserved[1].addr   = 0x08400000 - 0x0a200000 (size: 0x01e00000)

    reserved.core.total    = 0x02000000 (32 MiB. 0 KiB)
    --------------------------------------------------------------------
```

tableau d'information mémoire du sysmem:

```text
sysmem_dump_all:
    --------------------------------------------------------------------
    // <1> Here is the total amount of memory that sysmem can manage, i.e., the amount of
available ddr, excluding bidram <3>, visible to the kernel.
    memory.rgn[0].addr     = 0x00200000 - 0x08400000 (size: 0x08200000)
    memory.rgn[1].addr     = 0x0a200000 - 0x80000000 (size: 0x75e00000)

    memory.total           = 0x7e000000 (2016 MiB. 0 KiB)
    --------------------------------------------------------------------
    // <2> This shows information about the memory blocks allocated away by each firmware
    allocated.rgn[0].name  = "U-Boot"
                    .addr  = 0x71dd6140 - 0x80000000 (size: 0x0e229ec0)
    allocated.rgn[1].name  = "STACK"      <Overflow!> // Indicates stack overflow
                    .addr  = 0x71bd6140 - 0x71dd6140 (size: 0x00200000)
    allocated.rgn[2].name  = "FDT"
                    .addr  = 0x08300000 - 0x08316204 (size: 0x00016204)
    allocated.rgn[3].name  = "KERNEL"     <Overflow!> // Indicates a memory block overflow
                    .addr  = 0x00280000 - 0x014ce204 (size: 0x0124e204)
    allocated.rgn[4].name  = "RAMDISK"
                    .addr  = 0x0a200000 - 0x0a3e6804 (size: 0x001e6804)
    // <3>  size of malloc_r/f
    malloc_r: 192 MiB, malloc_f: 16 KiB

    allocated.total        = 0x0f874acc (248 MiB. 466 KiB)
    --------------------------------------------------------------------
    // <4> Here's the information that the core algorithm organizes for the above <2>,
showing information about occupied memory blocks
    LMB.reserved[0].addr   = 0x00280000 - 0x014ce204 (size: 0x0124e204)
    LMB.reserved[1].addr   = 0x08300000 - 0x08316204 (size: 0x00016204)
    LMB.reserved[2].addr   = 0x0a200000 - 0x0a3e6804 (size: 0x001e6804)
    LMB.reserved[3].addr   = 0x71bd6140 - 0x80000000 (size: 0x0e429ec0)

    reserved.core.total    = 0x0f874acc (248 MiB. 466 KiB)
    --------------------------------------------------------------------
```

Voici quelques impressions d'erreurs courantes. Lorsque ces exceptions se produisent, les analyser en conjonction avec les informations de mémoire dubram et du sysmem ci-dessus.

```text
//The memory expected to be requested is already occupied by other firmware and there is
memory overlap. This indicates that the current system's memory block usage is not planned
properly
Sysmem Error: "KERNEL" (0x00200000 - 0x02200000) alloc is overlap with existence "RAMDISK"
(0x00100000 - 0x01200000)

// Memory expected to be requested could not be requested for some specific reason (analyze
sysmem and bidram messages)
Sysmem Error: Failed to alloc "KERNEL" expect at 0x00200000 - 0x02200000 but at 0x00400000 -
0x0420000

// sysmem manages space starting at 0x200000, so it simply can't claim space starting at
0x100000
Sysmem Error: Failed to alloc "KERNEL" at 0x00100000 - 0x02200000

// Duplicate request for “RAMDISK” memory block.
Sysmem Error: Failed to double alloc for existence "RAMDISK"
```

### 2.11 Fuseau/POT {#211-fuseotp}

La plate-forme RK permet le mode de démarrage sécurisé (sans avoir besoin de télécharger efuse/otp ) en signant le firmware pour un débogage facile du démarrage sécurisé. Miniloader ajoutera une ligne cmd au noyau via U-Boot pour indiquer si l'activation actuelle d'efuse/otp a été téléchargée ou non : "fuse.programd=1" : Secure-boot est activé, efuse/otp est déjà téléchargé. "fuse.programd=0" : Secure-boot est enbaled et efuse/otp n'a pas été téléchargé. Aucun fusible.programmé en cmdline : le démarrage sécurisé n'est pas activé (Miniloader ne passe pas), ou Miniloader est trop vieux pour supporter le passage. U-Boot doit inclure les commits suivants:

```text
83c9bd4 board: rockchip: pass fuse programmed state to kernel
```

### 2.12 Clé chaude {#212-hotkey}

La plate-forme RK fournit une combinaison de touches de port série pour déclencher certains événements pour le débogage et le téléchargement (si vous ne pouvez pas le déclencher, essayez à nouveau; invalide lorsque secure-boot est activé). lors du démarrage, appuyez longuement sur : ctrl+c: Enter U-Boot mode ligne de commande; ctrl+d: Enter loader mode; ctrl+b: Enter maskrom mode ctrl+f: Enter fastboot mode; ctrl+m: Imprimer l'information bidram/system ctrl+i: Activer le noyau initcall_debug ctrl+p: Imprimer l'information cmdline ctrl+s: -Démarrer le noyau... - Après cela, saisissez la ligne de commande U-Boot;

### 2.13 Décompresser l'image {#213-image-decompress}

Les machines 64 bits téléchargent généralement Image, qui est chargé par U-Boot à l'adresse cible en cours d'exécution. U- Boot pour les plateformes RK peut également supporter la décompression de noyaux compressés 64 bits LZ4. Toutefois, pour y parvenir, l'utilisateur doit permettre:

```text
CONFIG_LZ4=y
```

Les adresses de pré-décompression et post-décompression du noyau de compression LZ4 64 bits doivent être définies dans le fichier rkxxx_common.h pour chaque plateforme:

```text
#define ENV_MEM_LAYOUT_SETTINGS \
    "scriptaddr=0x00500000\0" \
    "pxefile_addr_r=0x00600000\0" \
    "fdt_addr_r=0x01f00000\0" \
    "kernel_addr_no_bl32_r=0x00280000\0" \
    "kernel_addr_r=0x00680000\0" \        // Address of the LZ4 decompression kernel
    "kernel_addr_c=0x02480000\0" \        // Address of the LZ4 compression kernel
    "ramdisk_addr_r=0x04000000\0"
```

Les machines 32 bits téléchargent généralement zImage, qui est chargé par U-Boot à l'adresse kernel_addr_r, puis décompressé par le noyau. U-Boot pour les plateformes RK peut également prendre en charge le format d'image, qui est chargé par U-Boot à l'adresse d'exécution cible. Actuellement, le fichier rkxxx_common.h pour chaque plateforme ne définit que la kernel_addr_r mais pas l'adresse kernel_addr_c.

Les utilisateurs n'ont pas besoin de modifier la configuration, parce que U-Boot va déterminer si c'est actuellement zImage ou Image, et traiter ces 2 adresses dynamiquement. Mais l'utilisateur doit désactiver :

```text
CONFIG_SKIP_RELOCATE_UBOOT
```

Définition de l'adresse de chargement du noyau 32 bits.

```text
#define ENV_MEM_LAYOUT_SETTINGS \
    "scriptaddr=0x60000000\0" \
    "pxefile_addr_r=0x60100000\0" \
    "fdt_addr_r=0x68300000\0" \
    "kernel_addr_r=0x62008000\0" \       // zImage compressed kernel address
    "ramdisk_addr_r=0x6a200000\0"
```

### 2.14 Cercle d'image {#214-image-kernel}

U-Boot pour la plate-forme RK prend en charge trois formats de démarrage du firmware du noyau: Format RK La magie du fichier image est -KRNL:

```text
00000000   4B 52 4E 4C  42 97 0F 00  1F 8B 08 00  00 00 00 00  KRNL..y.........
00000010   00 03 A4 BC  0B 78 53 55  D6 37 BE 4F  4E D2 A4 69  .....xSU.7.ON..i
```

kernel.img = noyau; resource.img = dtb + logo.bmp + logo_kernel.bmp; boot.img = ramdisk; recovery.img = ramdisk(pour la récupération) ; format Android La magie du fichier image est -ANDROID!

```text
00000000   41 4E 44 52  4F 49 44 21  24 10 74 00  00 80 40 60  ANDROID!$.t...@`
00000010   F9 31 CD 00  00 00 00 62  00 00 00 00  00 00 F0 60  .1.....b.......`
```

boot.img = noyau + ressource de ramdisk+ + &lt;dtb&gt;; recovery.img = noyau + ramdisk(pour la récupération) + ressource + &lt;recovery_dtbo&gt;Z + &lt;dtb&gt;; Notes: recovery_dtbo: images ajoutées uniquement depuis Android-9.0; dtb: images ajoutées seulement depuis Android-10.0; Format Distro Un format commun de packaging firmware pour open source Linux est de paqueter le disque dur, dtb et noyau dans une image. Cette image existe habituellement dans un format de système de fichiers sertain, comme ext2, ext4, fat, etc. U- Boot doit accéder à son contenu par le système de fichiers. Pour plus d'informations, veuillez consulter:

```text
./doc/README.distro
./include/config_distro_defaults.h
./include/config_distro_bootcmd.h
```

Priorité de démarrage : android &gt; rk &gt; distro, chaque type de firmware a une commande de démarrage correspondante, et les trois commandes seront exécutées une par une dans l'ordre de priorité jusqu'à ce que le firmware soit démarré. Si toutes les commandes échouent, elles restent en mode ligne de commande U-Boot. Définition de priorité de démarrage :

```text
#define RKIMG_BOOTCOMMAND \
    "boot_android ${devtype} ${devnum};" \
    "bootrkp;" \
    "run distro_bootcmd;"
```

### 2.15 Image U-Boot {#215-image-u-boot}

Il existe deux formats de firmware pour U-Boot et de confiance pour les plateformes RK : les formats RK et FIT sont démarrés respectivement par Miniloader et SPL. Le SDK actuel publié par Rockchip prend RV1126 comme point de séparation, les plateformes après RV1126 utilisent le format FIT, et les plates-formes avant RV1126 utilisent le format RK. Format RK Les formats de firmware personnalisés de Rockchip, U-Boot et confiance sont emballés respectivement sous les noms uboot.img et trust.img. comme suit : Les images uboot.img et 32 bits trust.img ont la magie -LOADER.

```text
00000000  4c 4f 41 44 45 52 20 20  00 00 00 00 00 00 00 00  |LOADER  ........|
00000010  00 00 20 00 78 d0 0f 00  06 99 c2 a8 20 00 00 00  |.. .x....... ...|
00000020  09 8a b0 e1 89 7a c2 89  0d e8 da ef 86 3e f2 24  |.....z.......>.$|
```

Le fichier image 64 bits trust.img a la magie --BL3X.

```text
00000000  42 4c 33 58 00 01 00 00  23 00 00 00 f8 00 04 00  |BL3X....#.......|
00000010  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
```

Format FIT La ligne principale U-Boot prend en charge un format firmware extrêmement flexible, avec U-Boot, firmware de confiance et mcu emballés ensemble comme uboot.img. Le fichier image de uboot.img a la magie -0 0d fe ed-, avec la commande fdtdump uboot.img vous pouvez afficher l'en-tête du firmware.

```text
00000000  d0 0d fe ed 00 00 06 00  00 00 00 58 00 00 04 c4  |...........X....|
00000010  00 00 00 28 00 00 00 11  00 00 00 10 00 00 00 00  |...(............|
```

Pour plus de références, veuillez consulter la section FIT. Emballage de sauvegarde Habituellement, uboot.img et trust.img sont emballés avec plusieurs sauvegardes afin de faire face à la possibilité de corruption du firmware en raison d'une panne d'alimentation pendant le processus de mise à niveau OTA et ainsi de suite.

| Firmware | Taille par exemplaire | Nombre d ' exemplaires |
| --- | --- | --- |
| RK uboot.img | 1MB | 4 |
| RK 32 bits trust.img | 1MB | 4 |
| RK 64 bits trust.img | 2MB | 2 |
| RISQUES DE FIT uboot.img | 2MB | 2 |

Comme vous pouvez le voir dans le tableau ci-dessus, uboot.img et trust.img sont de taille 4MB par défaut. Méthodes pour modifier la taille par copie et nombre de copies Format RK : ajouter des paramètres à la commande compilation. Par exemple : -sz-uboot 2048 1 et - sz-trust 4096 1 , signifie uboot.img taille de copie unique est 2M, avec 1 copie emballée; trust.img taille de copie unique est 4M, avec 1 copie emballée. Format FIT : modifier les paramètres de configuration : CONFIG_SPL_FIT_IMAGE_KB et CONFIG_SPL_FIT_IMAGE_MULTIPLE, qui indiquent respectivement la taille de la copie unique (en KB) et le nombre de copies emballées.

Note : SPL détermine l'emplacement et le nombre d'éléments de sauvegarde dans uboot.img en fonction de CONFIG_SPL_FIT_IMAGE_KB ou CONFIG_SPL_FIT_IMAGE_MULTIPLE.Si le développeur modifie ces deux options, il doit ajouter le paramètre --spl-new à make.sh afin que le chargeur généré contienne le u-boo-spl.bin généré par la compilation en temps réel. Le format u- boo-spl.bin soumis dans rkbin est emballé par défaut (par défaut, il doit trouver les éléments de sauvegarde dans uboot.img selon 2MB*2).

### 2.16 Interruption {#216-interrupt}

Le code natif de U-Boot n'a pas le support complet pour les interruptions, et la plate-forme RK améliore cette fonctionnalité pour soutenir GIC-V2 et GIC-V3. Veuillez consulter la section Modules de pilotes pour plus d'informations.

### 2.17 Cerneaux-CTB {#217-kernel-dtb}

Native U-Boot prend uniquement en charge l'utilisation de la propre plateforme DTB de U-Boot, RK ajoute une prise en charge du mécanisme DTB du noyau, c'est-à-dire, en utilisant le noyau DTB pour initialiser les périphériques. L'objectif principal est d'être compatible avec les différences de niveau de la carte périphérique, comme : puissance, horloge, affichage, etc. Rôle des deux : U-Boot DTB : Responsable de l'initialisation des appareils tels que les dispositifs pour le stockage et l'impression des ports série; Kernel DTB : Responsable de l'initialisation des appareils autres que les dispositifs pour le stockage et l'impression des ports série; Quand U-Boot initialise, il utilise d'abord le U-Boot DTB pour compléter l'initialisation du port série de stockage et d'impression, puis charge le Kernel DTB depuis le stockage et se tourne vers ce DTB pour continuer à initialiser le reste des périphériques.Le code du Kerne DTB est implémenté dans la fonction : init_kernel_dtb(). Les développeurs n'ont généralement pas besoin de modifier le U-Boot DTB (sauf si le port série d'impression est remplacé), le defconfig utilisé dans les SDKs libérés pour chaque plate-forme a le mécanisme DTB noyau activé. Donc, généralement pour la modification périphérique DTS, l'utilisateur doit modifier le noyau DTB. A propos de U-Boot DTB: répertoire DTS:

```text
./arch/arm/dts/
```

Après avoir activé le mécanisme DTB du noyau : la phase de compilation filtrera les nœuds avec u-boot, dm- pre-reloc et u-boot, dm-spl attributs du DTS U-Boot, et en plus, il exclura la propriété spécifiée par le CONFIG_OF_SPL_REMOVE_PROPS de defconfig, et finalement générera le fichier u-boot.dtb et l'ajoutera à la fin du u-boot.bin.

Les utilisateurs peuvent vérifier le contenu de la DTB par la commande fdtdump après avoir compilé U-Boot:

```text
fdtdump ./u-boot.dtb | less
```

Pour plus de références: veuillez consulter la section Principes avancés

### 2.18 Cache MMU {#218-mmu-cache}

La plate-forme RK permet par défaut MMU, Dcache et Icache, MMU adopte la cartographie linéaire 1:1 et Dcache adopte la politique de retour en écriture. Interfaces connexes:

```text
// Icache interface:
void icache_enable (void);
void icache_disable (void);
void invalidate_icache_all(void);

// Dcache interface:
void dcache_disable (void);
void dcache_enable(void);
void flush_dcache_range(unsigned long start, unsigned long stop);
void flush_cache(unsigned long start, unsigned long size);
void flush_dcache_all(void);
void invalidate_dcache_range(unsigned long start, unsigned long stop);
void invalidate_dcache_all(void);
// Remap the Dcache attributes of a block of memory intervals
void mmu_set_region_dcache_behaviour(phys_addr_t start, size_t size,
                                     enum dcache_option option)
```

### 2.19 Make.sh {#219-makesh}

make.sh est à la fois un script de compilation et un outil de conditionnement et de débogage, peut être utilisé pour démonter et paqueter le firmware.

```text
// help command
./make.sh --help

// Functions of packaging firmware
./make.sh trust              // packaging trust
./make.sh loader             // packaging loader
./make.sh trust <ini-file>   // Specify ini file when packaging trust
./make.sh loader <ini-file>  // Specify ini file when packaging loader
./make.sh spl                // Replace ddr and miniloader with tpl+spl, and packaged as
loader
./make.sh spl-s              // Replace miniloader with spl, packaged as loader
./make.sh itb                // Packaging u-boot.itb (64-bit platforms only support
packaging ATF and U-Boot, OP-TEE does not)
./make.sh env                // Generate fw_printenv tool

// Disassembly Functions
./make.sh elf-[x] [type]     // Disassembly: Use the -[x] parameter, [type] to select
whether to disassemble SPL or TPL.
./make.sh elf                // Disassemble the u-boot file, using the -D parameter by
default.
./make.sh elf-S              // Disassemble the u-boot file, using the -S parameter
./make.sh elf-d              // Disassemble the u-boot file, using the -d parameter
./make.sh elf spl            // Disassemble the tpl/u-boot-tpl file, using the -D parameter
by default.
./make.sh elf tpl            // Disassemble the spl/u-boot-tpl file, use the -D parameter by
default
./make.sh <addr>             // Requires the function name and code location corresponding
to addr
./make.sh map                // open u-boot.map
./make.sh sym                // open u-boot.sym
```

### 2.20 DTB HW-ID {#220-hw-id-dtb}

Le U-Boot de la plate-forme RK peut filtrer les DTB qui correspondent à l'état matériel à partir de plusieurs fichiers DTB à charger en fonction de l'état matériel des GPIO ou des ADC. Pour plus de référence : veuillez consulter la section Modules système.

### 2.21 Tableau de répartition {#221-partition-table}

U-Boot pour la plate-forme RK prend en charge deux types de table de partition : le format de paramètre RK (ancien) et le format standard GPT (nouveau), quand il y a deux types de table de partition sur la machine, la table de partition GPT est préférée. Peu importe qu'il s'agisse du format GPT ou du formateur de paramètres RK, lors du téléchargement, le fichier de table de partition utilisé s'appelle parameter.txt, les utilisateurs peuvent confirmer si c'est GPT ou non via l'attribut -TYPE: GPT.

```text
FIRMWARE_VER:8.1
MACHINE_MODEL:RK3399
MACHINE_ID:007
MANUFACTURER: RK3399
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 3399
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT               // Partition table in GPT format is under using, otherwise it is RK
paramter format
CMDLINE:mtdparts=rk29xxnand:0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0
x00002000@0x00008000(misc),0x00008000@0x0000a000(resource),0x00010000@0x00012000(kernel
),0x00010000@0x00022000(boot),0x00020000@0x00032000(recovery),0x00038000@0x00052000(bac
kup),0x00002000@0x0008a000(security),0x00100000@0x0008c000(cache),0x00500000@0x0018c000
(system),0x00008000@0x0068c000(metadata),0x00100000@0x00694000(vendor),0x00100000@0x007
96000(oem),0x00000400@0x00896000(frp),-@0x00896400(userdata:grow)
```

### 2.22 Réinstallation {#222-relocation}

U-Boot se relocalisera à une adresse à la fin de la mémoire après avoir terminé le processus board_f.c, selon la disposition de la mémoire U-Boot. Par défaut, RK U-Boot : Plateformes 32 bits : CONFIG_SKIP_RELOCATE_UBOOT=y n'a pas de relocalisation, sinon il le fait.

Les plates-formes 64 bits ont une relocalisation.

### 2.23 Réinitialiser {#223-reset}

U-Boot réinitialise, comme le noyau, doit finalement être fait en confiance. Le mode ligne de commande U-Boot peut supporter les mêmes commandes de redémarrage xxx que le noyau (selon la définition dans les dts du noyau)

### 2.24 Sd/Udisk {#224-sdudisk}

U-Boot pour la plate-forme RK prend en charge le démarrage ou la mise à niveau du firmware à partir du disque SD/U. Parmi eux : le démarrage/upgrade SD est pris en charge depuis le niveau bootrom à partir du démarrage/upgrade du lecteur flash USB est pris en charge depuis le niveau U-Boot Pour plus de référence : veuillez vérifier la section Modules système.

### 2.25 Trace de sac {#225-stacktrace}

Native U-Boot ne supporte pas le mécanisme de trace de la pile d'appel, cependant, la plate-forme RK a ajouté la fonction. Actuellement, il y a un total de 3 façons de déclencher l'impression de la pile d'appel : Déclenche automatiquement lorsque le système s'écrase; Appel lancé par l'utilisateur à dump_stack(); Activer CONFIG_ROCKCHIP_DEBUGGER ; Par exemple, arrêt du système :

```text
"Synchronous Abort" handler, esr 0x96000010

// abort reason, pc, lr, sp
* Reason:        Exception from a Data abort, from current exception level
* PC         =   000000000028f430
* LR         =   00000000002608d0
* SP         =   00000000f3dceb30

...

// Highlighting PC and LR
Call trace:
  PC:   [< 0028f430 >]
  LR:   [< 002608d0 >]

// Function call relationships
Stack:
        [< 0028f430 >]
        [< 0028da24 >]
        [< 00211600 >]
        [< 002117b0 >]
        [< 00202910 >]
        [< 00202aa8 >]
        [< 0027698c >]
        [< 002151ec >]
        [< 00201b2c >]

// Instructs the user to convert the above call stack information
Copy info from "Call trace..." to a file(eg. dump.txt), and run
command in your U-Boot project: ./scripts/stacktrace.sh dump.txt
```

Selon les instructions ci-dessus, l'utilisateur copie les informations de la pile d'appels dans tout fichier txt (comme dump.txt) et exécute la commande suivante:

```text
cjh@Ubuntu:~/u-boot$ ./scripts/stacktrace.sh dump.txt

// Symbol Table Sources
SYMBOL File: ./u-boot.sym

// Highlight the code locations corresponding to PC and LR
Call trace:
 PC:   [< 0028f430 >]  strncpy+0xc/0x20      ./lib/string.c:98
 LR:   [< 002608d0 >]  on_serialno+0x10/0x1c ./drivers/usb/gadget/g_dnl.c:217

// Converted to get the real function name
Stack:
       [< 0028f430 >]  strncpy+0xc/0x20
       [< 0028da24 >]  hdelete_r+0xcc/0xf0
       [< 00211600 >]  _do_env_set.isra.0+0x70/0x1b8
       [< 002117b0 >]  env_set+0x3c/0x58
       [< 00202910 >]  rockchip_set_serialno+0x54/0x140
       [< 00202aa8 >]  board_late_init+0x5c/0xa0
       [< 0027698c >]  initcall_run_list+0x58/0x94
       [< 002151ec >]  board_init_r+0x20/0x24
       [< 00201b2c >]  relocation_return+0x4/0x0
```

Remarques : Il existe trois types de commandes de conversion, veuillez suivre les instructions après l'impression de la pile d'appel pour déterminer laquelle utiliser

```text
./scripts/stacktrace.sh ./dump.txt        // Parsing Call Stack Information from U-
Boot
./scripts/stacktrace.sh ./dump.txt tpl    // Parsing call stack information from tpl
./scripts/stacktrace.sh ./dump.txt spl    // Parsing call stack information from spl
```

Lors de l'exécution de cette commande, le firmware sur la machine courante doit correspondre à l'environnement de code actuel pour être significatif !Sinon, vous obtiendrez une conversion incorrecte.

### 2.26 Coût du temps {#226-timecost}

La fin de l'initialisation U-Boot imprime par défaut le temps total écoulé pour cette phase :

```text
### Booting Android Image at 0x02007800 ...
Kernel load addr 0x02008000 size 8062 KiB
### Flattened Device Tree blob at 08300000
   Booting using the fdt blob at 0x8300000
   XIP Kernel Image ... OK
  'reserved-memory' dma-unusable@fe000000: addr=fe000000 size=1000000
  'reserved-memory' ramoops@00000000: addr=8000000 size=f0000
   Using Device Tree in place at 08300000, end 08316ed1
Adding bank: 0x00000000 - 0x08400000 (size: 0x08400000)
Adding bank: 0x09200000 - 0x80000000 (size: 0x76e00000)
Total: 812.613 ms    //Total elapsed time for the U-Boot phase

Starting kernel ...
```

L'utilisateur peut ouvrir debug() et DEBUG dans lib/initcall.c pour obtenir les chronométrages de processus suivants, les adresses de fonction peuvent être obtenues à l'aide de . /make.sh pour démonter.

```text
U-Boot 2017.09-00019-g9b55ed0-dirty (Dec 26 2019 - 14:45:33 +0800)

                                         #    5212 us # 137.868 ms
initcall: 0020de1f
                                         #       1 us # 142.636 ms
initcall: 0020e015
Model: Evb-RK3288
                                         #    1646 us # 149. 48 ms
initcall: 0020dd61
PreSerial: 2
                                         #    1213 us # 155. 28 ms
initcall: 0020ddcd
DRAM:                                    #     606 us # 160.401 ms
initcall: 00203719
              // The following 187 us is the time consumed by initcall: 00203719 call
              // The following 165.355 ms is the U-Boot boot time until initcall: 00203719
                                         #     187 us # 165.355 ms
initcall: 0020de81
                                         #       2 us # 169.938 ms
initcall: 0020dc29
                                         #       1 us # 174.703 ms
initcall: 0020dc3d
                                         #       1 us # 179.469 ms
initcall: 0020ddad
                                         #       2 us # 184.237 ms
initcall: 0020de27
                                         #       1 us # 189.  2 ms
......
```

### 2.27 Temps de travail {#227-timestamp}

Le message d'impression de Kernel a un horodatage par défaut, ce qui est pratique pour les utilisateurs de prêter attention à l'heure.Le message d'impression de U-Boot n'a pas d'horodatage par défaut, les utilisateurs peuvent activer la configuration CONFIG_BOOTSTAGE_PRINTF_TIMESTAMP si nécessaire.

```text
[    0.324987] U-Boot 2017.09-00019-g9b55ed0-dirty (Dec 26 2019 - 14:31:44 +0800)

[    0.327215] Model: Evb-RK3288
[    0.330039] PreSerial: 2
[    0.332526] DRAM:  2 GiB
[    0.336454] Relocation Offset: 00000000, fdt: 7be22c38
[    0.346981] Using default environment

[    0.351075] dwmmc@ff0c0000: 1, dwmmc@ff0f0000: 0
[    0.394136] Bootdev(atags): mmc 0
[    0.394272] MMC0: High Speed, 52Mhz
[    0.395276] PartType: EFI
[    0.400347] Android 9.0, Build 2019.6
[    0.402070] boot mode: None
[    0.405213] Found DTB in boot part
[    0.407833] DTB: rk-kernel.dtb
[    0.418211] ANDROID: fdt overlay OK
[    0.432128] I2c0 speed: 400000Hz
[    0.435916] PMIC:  RK808
[    0.439113] vdd_arm 1100000 uV
[    0.444148] vdd_gpu 1100000 uV
......

[    1.005018] ## Booting Android Image at 0x02007800 ...
[    1.009917] Kernel load addr 0x02008000 size 8062 KiB
[    1.014981] ## Flattened Device Tree blob at 08300000
[    1.019970]    Booting using the fdt blob at 0x8300000
[    1.025185]    XIP Kernel Image ... OK
[    1.035469]   'reserved-memory' dma-unusable@fe000000: addr=fe000000 size=1000000
[    1.037448]   'reserved-memory' ramoops@00000000: addr=8000000 size=f0000
[    1.044412]    Using Device Tree in place at 08300000, end 08316ed1
[    1.064363] Adding bank: 0x00000000 - 0x08400000 (size: 0x08400000)
[    1.064976] Adding bank: 0x09200000 - 0x80000000 (size: 0x76e00000)
[    1.075259] Total: 812.613 ms

[    1.075279] Starting kernel ...
......:
```

Notes : L'horodatage imprime le temps relatif, pas le temps absolu.

### 2.28 Stockage des fournisseurs {#228-vendor-storage}

La plateforme U-Boot of RK fournit une zone de stockage Fournisseur pour les utilisateurs de sauvegarder SN, MAC et d'autres informations. Le décalage de stockage est le suivant (voir vendor.c pour plus de détails):

```text
#define EMMC_VENDOR_PART_OFFSET     (1024 * 7)
/* --- Spi Nand/SLC/MLC large capacity case define --- */
#define NAND_VENDOR_PART_OFFSET     0
/* --- Spi/Spi Nand/SLC/MLC small capacity case define --- */
#define FLASH_VENDOR_PART_OFFSET    8
......
```

Les utilisateurs n'ont généralement pas besoin de se soucier des offsets de stockage et de modifier ceux-ci, uniquement avec les interfaces de lecture et d'écriture:

```text
int vendor_storage_read(u16 id, void *pbuf, u16 size)
int vendor_storage_write(u16 id, void *pbuf, u16 size)
```

## 3. Chapitre 3 Compilez et téléchargez {#3-chapter-3-compile-and-download}

### 3.1 Préparations {#31-preparations}

Télécharger rkbin Rkbin est un dépôt de boîte à outils pour les outils de bin, script et packaging non-open source de RK. U-Boot compile à partir de ce dépôt et indexe les fichiers pertinents pour emballer le chargeur, la confiance et le firmware uboot. Rkbin et le projet U-Boot doivent être conservés dans le même niveau de répertoire. téléchargement rkbin : veuillez consulter l'annexe. Télécharger GCC Le compilateur GCC utilise gcc-linaro-6.3.1 et est placé dans le répertoire préconstruit. Les préconstruits et U- Boot doivent maintenir une relation de répertoire de frères et sœurs.

```text
// 32-bit:
prebuilts/gcc/linux-x86/arm/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf
// 64-bit:
prebuilts/gcc/linux-x86/aarch64/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/
```

Téléchargement GCC : veuillez vous référer à la section Annexe sélectionnez defconfig : Veuillez vous référer à la section Définition de la plateforme. config fragment introduction En raison des besoins différenciés des produits sur une seule plateforme, un defconfig ne peut plus satisfaire. Ainsi, à partir de RV1126, nous supportons le fragment de configuration, c'est-à-dire la superposition du défifig. Par exemple, si CONFIG_BASE_DEFCONFIG== -rv1126_defconfig , la commande . /make.sh rv1126-emmc-tb est exécutée, elle générera d'abord le .config avec rv1126_defconfig, puis superposera le .config avec la configuration dans rv1126-emmc-tb.config. Cette commande est équivalente à :

```text
make rv1126_defconfig rv1126-emmc-tb.config && make
```

Pour effectuer des mises à jour du fichier fragment de configuration, il suffit de recourir à . /scripts/sync-fragment.sh .

Exemple :

```text
./scripts/sync-fragment.sh configs/rv1126-emmc-tb.config
```

Effet de commande : differ les entrées de différence de configuration du fichier .config et rv1126_defconfig dans le fichier rv1126-emmc-tb.config.

### 3.2 Compilation des logiciels {#32-firmware-compiling}

Commande de compilation & #160;:

```text
./make.sh [board]               // [board]: configs/[board]_defconfig file.
```

Première compilation : Indépendamment des plateformes 32 bits ou 64 bits, la première fois que vous spécifiez defconfig ou voulez re-specifier defconfig, la commande compilation doit spécifier [board].

Exemple :

```text
./make.sh rk3399                // build for rk3399_defconfig
./make.sh evb-rk3399            // build for evb-rk3399_defconfig
./make.sh firefly-rk3288        // build for firefly-rk3288_defconfig
```

compilation secondaire : Indépendamment des plateformes 32 bits ou 64 bits, si vous voulez compiler sur la base du -.config=, vous n'avez pas besoin de spécifier [board] dans la commande compilation.

```text
./make.sh
```

Remarque: Si la compilation échoue en raison de problèmes étranges pendant la compilation, essayez de faire distclean et de recompiler. Génération de firmware : Lorsque la compilation est terminée, les informations suivantes sont générées dans le répertoire racine U- Boot : confiance, uboot, chargeur. :

```text
// compile...
....

// uboot packaging process
load addr is 0x60000000!
pack input u-boot.bin
pack file size: 478737
crc = 0x840f163c
uboot version: v2017.12 Dec 11 2017
pack uboot.img success!
pack uboot okay! Input: u-boot.bin

// loader packaging process and the referenced ini file
out:rk3126_loader_v2.09.247.bin
fix opt:rk3126_loader_v2.09.247.bin
merge success(rk3126_loader_v2.09.247.bin)
pack loader okay! Input: /home/cjh/rkbin/RKBOOT/RK3126MINIALL.ini

// trust packaging process and the referenced ini file
 load addr is 0x68400000!
pack file size: 602104
crc = 0x9c178803
trustos version: Trust os
pack ./trust.img success!
trust.img with ta is ready
pack trust okay! Input: /home/cjh/rkbin/RKTRUST/RK3126TOS.ini
// Prompts for a successful compilation. Note: This is prompted even if the above trust and
loader packaging fails, indicating that at least uboot.img was generated
Platform RK3126 is build OK, with new .config(make rk3126_defconfig)
```

Finalement, le firmware téléchargeable est généré dans le répertoire racine:

```text
./uboot.img
./trust.img    // Note: If the firmware is in fit format, there is no trust.img. the trust
binary is packed in uboot.img.
./rk3126_loader_v2.09.247.bin
```

Outil d'emballage firmware : Veuillez consulter la section Outils.

### 3.3 Téléchargement du micrologiciel {#33-firmware-downloading}

Outil de téléchargement : L'outil de téléchargement de firmware pour Windows/Linux est recommandé pour utiliser la version d'outil publiée par le SDK ou la dernière version. Mode de téléchargement : La plate-forme RK a un total de deux modes de téléchargement : le mode Maskrom et le mode Loader (U-Boot).

1. Comment entrer en mode Chargeur : Lorsque vous activez, appuyez sur le bouton Volume + Quand vous activez, l'ordinateur hôte presse ctrl+d en même temps entrée de ligne de commande U-Boot : téléchargement ou rockusb 0 $devtype $devnum

2. Comment entrer en mode Maskrom : Lorsque vous activez, l'ordinateur hôte presse longtemps ctrl+b en même temps. U-Boot entrée de ligne de commande: rbrom Notes: Actuellement U-Boot prend en charge deux types de tables de partition: paramètre RK (ancien) et GPT (nouveau). Si vous souhaitez remplacer la table de partition actuelle par un autre type de table de partition, la machine Nand doit être réécrite/retéléchargée avec le firmware entier; la machine eMMC peut supporter le remplacement de la table de partition individuellement. Si les deux tables de partition existent sur la machine, la table de partition GPT est reconnue en premier. Ceci peut être confirmé par un message de démarrage :

```text
...
PartType: EFI // Currently it is the GPT partitioned table, otherwise print “PartType:
RKPARM”.
...
```

### 3.4 Taille du micrologiciel {#34-firmware-size}

Veuillez vous référer à la section : Architecture RK =&gt; U-Boot Image.

### 3.5 Emballage spécial {#35-special-packaging}

En plus de compiler le code, . /make.sh intègre la fonction d'emballage firmware avec fournir quelques commandes d'emballage autonomes supplémentaires pour les développeurs à utiliser. Cependant, la condition préalable à cela est que l'U-Boot a déjà été compilé une fois. Format non-FIT:

```text
./make.sh trust              // package trust
./make.sh loader             // package loader
./make.sh trust <ini-file>   // Specify the ini file when packaging trust, otherwise use the
default ini file
./make.sh loader <ini-file>  // Specify the ini file when packing the loader. Otherwise, use
the default ini file
```

Format FIT:

```text
// old script:
./make.sh spl                // Replace ddr and miniloader with tpl+spl and package them
into loader
./make.sh spl-s              // Replace the miniloader with spl and package it into loader

// new script:
./make.sh --spl              // Replace the miniloader with spl and package it into loader
./make.sh --tpl              // Replace ddr with tpl and package it into loader
./make.sh --tpl --spl        // Replace ddr and miniloader with tpl and spl and package them
into loader
./make.sh --spl-new          // ./make.sh--spl command do packages but not compile. This
command recompiles and repackages.
```

Comment identifier les scripts anciens et nouveaux? Si la nouvelle commande est en vigueur, make.sh est le nouveau script.

## 4. Module système du chapitre 4 {#4-chapter-4-system-module}

### 4.1 AArchives32 {#41-aarch32}

Les puces 64 bits d'ARMv8 supportent la dégradation du mode AArch64 au mode AArch32 (compatible avec ARMv7), le code doit être compilé en 32 bits.

Les utilisateurs peuvent utiliser cette macro pour confirmer si le mode actuel est AArchi32 d'ARMv8:

```text
CONFIG_ARM64_BOOT_AARCH32=y
```

### 4.2 ANDROIDES AB {#42-android-ab}

Le système A/B divise le micrologiciel en deux parties, respectivement appelées slot-a et slot-b. Le système peut être démarré à partir de n'importe quelle fente, et quand une fente échoue, il peut également être redémarré à partir de l'autre fente. De plus, lors de la mise à jour, il peut être directement copié vers l'autre emplacement sans entrer dans le mode de mise à niveau du système. Veuillez consulter la section Principes avancés pour connaître les principes et procédures détaillés. Le pré-chargeur de la plate-forme RK actuelle et U-Boot peuvent prendre en charge les systèmes A/B.

#### 4.2.1 Élément de configuration {#421-configuration-item}

Le système A/B dépend de la LIBAVB comme suit

```text
// A/B dependent libraries
CONFIG_AVB_LIBAVB=y
CONFIG_AVB_LIBAVB_AB=y
CONFIG_AVB_LIBAVB_ATX=y
CONFIG_AVB_LIBAVB_USER=y
CONFIG_RK_AVB_LIBAVB_USER=y
// Enable A/B function
CONFIG_ANDROID_AB=y
```

#### 4.2.2 Tableau de répartition {#422-partition-table}

Le système A/B a des exigences pour la table de partition : les partitions qui doivent supporter A/B doivent avoir les suffixes _a et _b ajoutés. Parameter.txt est référencé ci-dessous :

```text
FIRMWARE_VER:8.1
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER: RK3326
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 3326
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT
CMDLINE:
mtdparts=rk29xxnand:0x00002000@0x00004000(uboot_a),0x00002000@0x00006000(uboot_b),0x00002000
@0x00008000(trust_a),0x00002000@0x0000a000(trust_b),0x00001000@0x0000c000(misc),0x00001000@0
x0000d000(vbmeta_a),0x00001000@0x0000e000(vbmeta_b),0x00020000@0x0000e000(boot_a),0x00020000
@0x0002e000(boot_b),0x00100000@0x0004e000(system_a),0x00300000@0x0032e000(system_b),0x001000
00@0x0062e000(vendor_a),0x00100000@0x0072e000(vendor_b),0x00002000@0x0082e000(oem_a),0x00002
000@0x00830000(oem_b),0x0010000@0x00832000(factory),0x00008000@0x842000(factory_bootloader),
0x00080000@0x008ca000(oem),-@0x0094a000(userdata)
```

#### 4.2.3 Notes {#423-notes}

Avec l'ancien système A/B activé U-Boot, si l'utilisateur accède à une partition avec a/b, le nom de la partition passé à part_get_info_by_name() doit avoir un suffixe de fente, par exemple -boot_a , ou -boot_b , . Cela ajoute beaucoup de code redondant : l'utilisateur doit d'abord obtenir la fente du système actuel, puis faire un splicing de chaîne pour obtenir le nom de partition. Le nouveau code optimise ce problème. Si la version du code de l'utilisateur est après le point de commit ci-dessous, la partition a/b peut être consultée avec ou sans suffixe de fente, et la couche framework détecte automatiquement quelle fente est actuellement utilisée par le système. Par exemple, -boot , peut être utilisée directement dans le cas ci-dessus.

```text
commit c6666740ee3b51c3e102bfbaf1ab95b78df29246
Author: Joseph Chen <chenjh@rock-chips.com>
Date:   Thu Oct 24 15:48:46 2019 +0800

    common: android/rkimg: remove/clean android a/b (slot) code

    - the partition disk layer takes over the responsibility of slot suffix
      appending, we remove relative code to make file clean;
    - put android a/b code together and name them to be eary understood,
      this makes file esay to read.

    Change-Id: Id8c838da682ce6098bd7192d7d7c64269f4e86ba
    Signed-off-by: Joseph Chen <chenjh@rock-chips.com>
```

### 4.3 BCB D'ANDROID {#43-android-bcb}

BCB (Bootloader Control Block) est un mécanisme conçu pour Android pour contrôler le processus de démarrage et interagir avec le bootloader. La structure des données est définie dans la position de la partition diverse 16KB ou 0.

```text
struct android_bootloader_message {
    char command[32];
    char status[32];
    char recovery[768];

    /* The 'recovery' field used to be 1024 bytes.  It has only ever
     * been used to store the recovery command line, so 768 bytes
     * should be plenty.  We carve off the last 256 bytes to store the
     * stage string (for multistage packages) and possible future
     * expansion. */
    char stage[32];

    /* The 'reserved' field used to be 224 bytes when it was initially
     * carved off from the 1024-byte recovery field. Bump it up to
     * 1184-byte so that the entire bootloader_message struct rounds up
     * to 2048-byte. */
    char reserved[1184];
};
```

commande : commande de démarrage, supporte actuellement les trois suivantes :

| Paramètres | Fonctionnalité |
| --- | --- |
| bootonce-bootloader | Démarrer pour entrer U-Boot Fastboot |
| Récupération de la chaussure | Récupération de la reprise de l'entrée |
| démarrage rapide | démarrage à l'entrée rapide de récupération (fastbootd) |

recuperation: la commande incidente pour entrer en mode de récupération, il commence par "recovery\n" et peut être suivi de plusieurs paramètres, commençant par "--" et se terminant par "\n", par exemple, "recovery\N--wipe_ab\n-- wipe_package_size=345\n--raison=wipePackage\n" :

| Paramètres | Fonctionnalité |
| --- | --- |
| update_package | Mise à jour en OTA |
| retry_count | le nombre de fois où il faut entrer la mise à niveau de récupération, comme la réduction accidentelle de la puissance pendant la mise à niveau, en fonction de cette valeur pour entrer à nouveau la mise à niveau de récupération. |
| wipe_data | effacer les données utilisateur (et cache), puis redémarrer |
| wipe_cache | essuyer le cache (mais pas les données utilisateur), puis redémarrer |
| show_text | afficher le menu texte de récupération, utilisé par certains bootloader |
| sideload |  |
| sideload_auto_reboot | une option disponible uniquement dans la construction de l'utilisateur-debug, redémarrer l'appareil sans attendre |
| just_exit | Ne rien faire, sortir et redémarrer |
| local | enregistrer la locale au cache, puis la récupération chargera la locale du cache lors du redémarrage |
| shutdown_after | Arrêt du retour |
| wipe_all | Effacer la partition des données utilisateur entière |
| wipe_ab | essuyer le périphérique A/B actuel, avec un essuie-tout sécurisé de toutes les partitions dans RECOVERY_WIPE |
| wipe_package_size | essuie-tout |
| prompt_and_wipe_data | invite l'utilisateur à que les données sont corrompues, avec leur consentement effacer les données de l'utilisateur (et cache), puis redémarre |
| fw_update | Mise à jour du Firmware de la carte SD |
| factory_mode | Mode usine, principalement utilisé pour effectuer des essais d'appareils, comme les essais de PCBA |
| pcba_test | Accès aux essais PCBA |
| resize_partition | Redimensionnement des partitions, support de partition dynamique dans android Q |
| rk_fwupdate | Spécifier la mise à jour du firmware SD/USB rk, portée applicable limitée à U-Boot |

En général, pendant la phase U-Boot, il n'est pas nécessaire d'utiliser et de prendre soin des paramètres ci-dessus, uniquement pour référence pour les utilisateurs.

### 4.4 Démarrage sécurisé AVB {#44-avb-secure-boot}

Android Verified Boot(AVB), un ensemble de processus de vérification du firmware conçu par Google, principalement utilisé pour vérifier le système de démarrage et d'autres firmware. Rockchip Secure Boot réalise un ensemble complet de programme de vérification Secure Boot en référence à la méthode de vérification et AVB dans la communication.

#### 4.4.1 Caractéristiques {#441-feature}

contrôle de sécurité intégrité vérifier la protection anti-retour support de partition persistante partitions enchaînées support, peut être compatible avec le démarrage, système de signature clé privée, ou oem peut enregistrer la clé privée par lui-même, mais doit être signé par PRK.

#### 4.4.2 Configuration {#442-configuration}

Pour permettre la BVV, il faut un soutien de confiance :

```text
CONFIG_OPTEE_CLIENT=y
CONFIG_OPTEE_V1=y
CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y  //Security data is stored in the security
partition
```

CONFIG_OPTEE_V1 : adapté aux plates-formes avec 312x,322x,3288,3228H,3368,3399. CONFIG_OPTEE_V2 : adapté aux plates-formes avec 3326,3308. CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION : Cette macro n'est activée que lorsque le rpmb de eMMC ne fonctionne pas, elle n'est pas activée par défaut. Active la configuration liée à AVB :

```text
CONFIG_AVB_LIBAVB=y
CONFIG_AVB_LIBAVB_AB=y
CONFIG_AVB_LIBAVB_ATX=y
CONFIG_AVB_LIBAVB_USER=y
CONFIG_RK_AVB_LIBAVB_USER=y
// The above options are mandatory, the following options support AVB and A/B features, the
two features can be used separately.
CONFIG_ANDROID_AB=y //This supports A/B
CONFIG_ANDROID_AVB=y //This supports A/B
// The following macros are for efuse-only platforms
CONFIG_ROCKCHIP_PRELOADER_PUB_KEY=y
// The following macros need to be turned on for strict unlock checksums
CONFIG_RK_AVB_LIBAVB_ENABLE_ATH_UNLOCK=y
// Enable Security check
CONFIG_AVB_VBMETA_PUBLIC_KEY_VALIDATE=y
// If you need the cpuid as a challenge number, enable the following macro
CONFIG_MISC=y
CONFIG_ROCKCHIP_EFUSE=y
CONFIG_ROCKCHIP_OTP=y
```

#### 4.4.3 Référence {#443-reference}

Comme l'AVB implique plus de contenu, veuillez consulter le secteur des principes avancés pour le reste des principes et des configurations.

### 4.5 Cmdline {#45-cmdline}

La ligne cmd est un moyen important pour U-Boot de passer les paramètres au noyau, comme le stockage de démarrage, l'état du périphérique, etc. Actuellement, il y a plusieurs sources de lignes cmd, qui sont épissées par U-Boot et filtrées pour des duplicatas avant d'être transmises au noyau. cmdlines de la phase U-Boot sont stockées dans la variable d'environnement bootargs. U-Boot implémente finalement cmdline passant par /chosen/bootrags dans le noyau modifié DTB.

#### 4.5.1 Sources de données {#451-data-sources}

parameter.txt Si la table de partition est au format RK, vous pouvez stocker les informations cmdline dans parameter.txt, par exemple:

```text
  CMDLINE: console=ttyFIQ0 androidboot.baseband=N/A androidboot.selinux=permissive
androidboot.hardware=rk30board androidboot.console=ttyFIQ0 init=/init
mtdparts=rk29xxnand:0x00002000@0x00002000(uboot),0x00002000@0x00004000(trust),
```

Si la table de partition est au format GPT, il n'est pas valide de stocker les informations cmdline dans parameter.txt. /chosen/bootrags de dts du noyau, par exemple.

```text
chosen {
    bootargs = "earlyprintk=uart8250,mmio32,0xff30000 swiotlb=1 console=ttyFIQ0
                androidboot.baseband=N/A androidboot.veritymode=enforcing
                androidboot.hardware=rk30board androidboot.console=ttyFIQ0
                init=/init kpti=0";
};
```

U-Boot: En fonction de l'état courant, U-Boot va dynamiquement ajouter quelque chose à la ligne cmd. par exemple:

```text
storagemedia=emmc androidboot.mode=emmc ......
```

Ceux de l'en-tête du firmware boot/recovery.img ont généralement les informations de champ cmdline aussi bien.

#### 4.5.2 Signification des données {#452-data-meaning}

Voici une liste de paramètres de la ligne cmd qui sont couramment utilisés sur la plate-forme RK. Pour plus d'informations, veuillez consulter la documentation du noyau : Documentation/admin-guide/kernel-parameters.txt. sdfwupdate : sd upgrade card logo, requis par le programme de récupération ; root=PARTUID : Spécifiez l'UUID de la partition rootfs(system), supportée uniquement par la table GPT skip_initramfs : le noyau utilise le disque ram dans rootfs(system) mais pas le disque ram chargé par uboot, stockagemedia : Type de démarrage de stockage ; console: kernel imprimer les informations de configuration du port de port earlycon: Spécifiez le port série et sa configuration avant que le noeud série ne soit créé boucle.max_part: max_part est utilisé pour définir le nombre de partitions qui peuvent être prises en charge par le périphérique de chaque boucle. rootwait: Utilisé dans les cas où le système de fichiers n'est pas immédiatement disponible, par exemple, l'initialisation de l'emmc n'est pas terminée, si vous ne définissez pas root_wait à ce moment, montage rootfs échoué, mais si vous ajoutez ce paramètre, vous pouvez attendre que le pilote termine le chargement, puis copier les rootfs du périphérique de stockage et le monter à nouveau, puis il n'invite pas le Ro/rw Failed: Charger les attributs rootfs, en lecture seule/lecture-écriture firmware_calss.path: Spécifier l'emplacement du pilote, par exemple wifi, bt, gpu, etc. dm="lroot aucun 0, 0 4096 linéaire 98:3 0, 4096 4096 linéaire 98:32" root=/dev/dm-0: Se lancera vers une cible linéaire rw dm de 8192 secteurs divisés sur deux blocs identifiés par leurs principaux nombres:mineurs. udev renommera cette cible en /dev/mapper/lroot (selon les règles).Aucun uuid n'a été assigné.se reporter à https://android.googlesource.com/kernel/common/+/android-3.18/D ocumentation/device-mapper/boot.txt&gt; androidboot.slot_suffix: Spécifiez une fente pour le noyau à démarrer de pendant AB System. androidboot.serialno: Fournir des numéros de série pour le noyau et les couches supérieures, par exemple le numéro de série d'adb, etc. androidboot.verifiedbootstate: Android exigences, qui fournissent les couches supérieures avec l'état du firmware de vérification uboot, il a trois états, comme suit

1. vert: Si dans l'état LOCKED et la clé utilisée pour la vérification n'a pas été définie par l'utilisateur final

2. jaune: Si dans l'état LOCKED et la clé utilisée pour la vérification a été définie par l'utilisateur final

3. orange: Si dans l'état UNLOCKED androidboot.hardware: démarrer l'appareil, p.ex. rk30board androidboot.verifymode: Spécifiez le mode/l'état réel de la partition de vérification (c.-à-d. vérifier l'intégrité du firmware) androidboot.selinux: SELinux est un système de sécurité obligatoire de contrôle d'accès (MAC) basé sur le modèle de type domaine Il y a trois modèles:

1. enforcement: mode enforcement, ce qui signifie que SELinux est en cours d'exécution et a commencé à restreindre correctement le domaine/type.

2. permissive : Mode tolérant : Cela signifie que SELinux est en cours d'exécution, mais seuls les messages d'avertissement seront

être affiché sans restreindre l'accès au domaine/type. Ce mode peut être utilisé pour déboger SELinux.

3. désactivé: Arrêt, SELinux ne fonctionne pas vraiment! androidboot.mode: Méthode de démarrage Android: normal et chargeur.

1. Normal: démarrage normal

2. chargeur: Après avoir éteint et activé, androidboot.mode est réglé sur chargeur, qui est réglé sur la variable d'environnement bootags par uboot après détection de charge d'énergie. androidboot.wificountrycode: Définir le code wifi pays, p.ex. US, CN androidboot.baseband: Configurer la bande de base, RK n'a pas cette fonctionnalité, défini à N/A androidboot.console: android message sortie port configuration androidboot.vbmeta.device=PARTUID: Spécifiez l'emplacement de vbmeta dans le stockage androidboot.vbmeta.hash_alg: Définir l'algorithme de hachage vbmeta, Par exemple sha512 androidboot.vbmeta.size: Spécifiez la taille de la vbmeta androidboot.vbmeta.digest: Chargez un digest de la vbmeta vers le noyau, le noyau charge la vbmeta, calcule le digest, et le compare à ce digest androidboot.vbmeta.device_state: avb2.0 spécifiant le verrouillage du système et déverrouillage

### 4.6 Mise à jour du logiciel de gestion des ressources humaines {#46-dfu-update-firmware}

DFU est la mise à jour du micrologiciel de l'appareil, qui est utilisé pour mettre à jour le micrologiciel de l'appareil. Pour les plateformes qui supportent le DFU Veuillez consulter la section Définition de la plateforme. Pour activer la fonction DFU, les macros qui doivent être activées comprennent :

```text
CONFIG_CMD_DFU=y
CONFIG_USB_FUNCTION_DFU=y
```

Selon le support de stockage utilisé, vous pouvez choisir d'allumer les commutateurs suivants

```text
CONFIG_DFU_MMC
CONFIG_DFU_MTD
CONFIG_DFU_NAND
CONFIG_DFU_RAM
CONFIG_DFU_SF
```

Les plateformes qui prennent en charge DFU fournissent généralement un fichier de configuration séparé, par exemple, la compilation du firmware RV1126 avec le support DFU peut être effectuée en exécutant la commande compilation suivante

```text
./make.sh rv1126-dfu
```

Téléchargez le firmware dans la carte de développement et connectez le connecteur OTG au PC, exécutez ce qui suit dans la ligne de commande U-Boot

```text
dfu 0 $devtype $devnum
```

où devtype peut être mmc ou mtd, à ce stade vous trouverez un appareil de téléchargement USB gadget sur votre PC, utiliser Zadig pour remplacer le pilote de périphérique, la capture d'écran après le remplacement réussi est comme suit

![Figure source, anglais PDF p56](/docs/rockchip-uboot-nextdev/assets/en-p056-figure-01.webp)

Exécuter les éléments suivants de la ligne de commande Windows en utilisant le logiciel d'ordinateur hôte

```text
./dfu-util.exe -l
```

À ce moment, le périphérique va télécharger la table de partition, qui est définie dans include/configs/evb_rv1126.h .

```text
F:\Prj\20210901-Hisense-AB\dfu-util-0.9-win64>dfu-util.exe -l
dfu-util 0.9

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2016 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/

Found DFU: [2207:0107] ver=0223, devnum=16, cfg=1, intf=0, path="1-12", alt=5,
name="userdata", serial="UNKNOWN"
Found DFU: [2207:0107] ver=0223, devnum=16, cfg=1, intf=0, path="1-12", alt=4,
name="rootfs", serial="UNKNOWN"
Found DFU: [2207:0107] ver=0223, devnum=16, cfg=1, intf=0, path="1-12", alt=3, name="boot",
serial="UNKNOWN"
Found DFU: [2207:0107] ver=0223, devnum=16, cfg=1, intf=0, path="1-12", alt=2, name="uboot",
serial="UNKNOWN"
Found DFU: [2207:0107] ver=0223, devnum=16, cfg=1, intf=0, path="1-12", alt=1,
name="loader", serial="UNKNOWN"
Found DFU: [2207:0107] ver=0223, devnum=16, cfg=1, intf=0, path="1-12", alt=0, name="gpt",
serial="UNKNOWN"
```

La ligne de commande Windows exécute la commande suivante pour transférer des fichiers vers le tableau de développement dans le format de ligne de commande dfu-util.exe VID:PID -a (nom de partition) -D (nom de fichier) -R (option de redémarrage)

```text
F:\Prj\20210901-Hisense-AB\dfu-util-0.9-win64>dfu-util.exe -d 2207:0107 -a system_b -D
rootfs.img -R
```

Le journal d'un téléchargement réussi est comme suit

```text
dfu-util 0.9

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2016 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/

Invalid DFU suffix signature
A valid DFU suffix will be required in a future dfu-util release!!!
Opening DFU capable USB device...
ID 2207:0107
Run-time device DFU version 0110
Claiming USB DFU Interface...
Setting Alternate Setting #8 ...
Determining device status: state = dfuIDLE, status = 0
dfuIDLE, continuing
DFU mode device DFU version 0110
Device returned transfer size 4096
Copying data from PC to DFU device
Download        [=========================] 100%     49938432 bytes
Download done.
state(7) = dfuMANIFEST, status(0) = No error condition is present
state(2) = dfuIDLE, status(0) = No error condition is present
Done!
can't detach
Resetting USB to switch back to runtime mode
```

Si vous avez besoin de télécharger d'autres partitions, vous devez seulement remplacer le nom de la partition après l'option -une option de la commande de téléchargement et le nom du fichier après l'option -D; le paramètre -R annexé à la commande de téléchargement indique que le panneau sera redémarré après le téléchargement.

### 4.7 DTBO/DTO {#47-dtbodto}

Afin de faciliter la compréhension du contenu de ce chapitre par l'utilisateur, nous vous recommandons de lire d'abord la section Annexe pour reconnaître la terminologie : DTB, DTBO, DTC, DTO, DTS, FDT. La relation entre eux peut être décrite comme suit : DTS est le fichier utilisé pour décrire la FDT; DTS est compilé par DTC, peut générer DTB/DTBO; DTB et DTBO peuvent être combinés en une nouvelle DTB via une opération DTO; Habituellement, de nombreux utilisateurs sont utilisés pour remplacer le sens d'action du mot -DTO-DTO-DTB-DTB-DTB-DTB-DTB-DTB-DTB-DTB-DTB-DTB-DTB-DTB-DTB-DTB-DTB-DTB-DDD-DWD-DDD-DB-DDD-DDD-DB-DD-DDTB-D-DTB-D-DTB-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D-D Dans ce qui suit, pour éviter ce mélange, nous précisons que DTO est un concept verbeux, qui signifie opération; tandis que DTBO est un concept nominatif, qui se réfère au nombre de dtb, indiquant l'agrégation. Pour en savoir plus sur ce chapitre, consultez : : https://source.android.google.cn/devices/architecture/dto.

#### 4.7.1 Introduction des principes {#471-principle-introduction}

DTO (Devcie Tree Overlay) est une fonctionnalité obligatoire introduite avec Android P qui permet à un arbre de périphérique secondaire Blob (DTBO) d'être superpositionné sur le dessus d'un arbre de périphérique primaire existant Blob. DTO maintient l'arborescence des périphériques SoC sur puce et superpose dynamiquement les arbres des périphériques spécifiques aux périphériques pour ajouter des nœuds à l'arbre et apporter des modifications aux propriétés de l'arbre existant. Le Blob de l'arbre primaire de périphérique (*.dtb) est habituellement fourni par le fournisseur, tandis que le Blob de l'arbre secondaire de périphérique (*.dtbo) peut être fourni par ODM/OEM, etc., et finalement fusionné par le chargeur de démarrage avant de passer au noyau. comme le montre la figure ci-dessous:

![Chiffre source, anglais PDF p58](/docs/rockchip-uboot-nextdev/assets/en-p058-figure-01.webp)

Image de : https://source.android.google.cn/devices/architecture/dto Note : La compilation de DTB et DTBO pour les opérations DTO est différente de la compilation normale de DTB, et il y a une différence de syntaxe spéciale : Lorsque vous compilez .dts avec dtc, vous devez ajouter l'option -@ pour ajouter le noeud _symbols_ au .dtbo résultant. Le noeud _symbols_ contient une liste de tous les nœuds avec des étiquettes que la bibliothèque DTO peut utiliser comme référence. Voici un exemple :

1. Commandes d'exemple pour compiler les .dts principaux :

```text
dtc -@ -O dtb -o my_main_dt.dtb my_main_dt.dts
```

2. Commandes d'exemple pour compiler les DT .dts superposés :

```text
dtc -@ -O dtb -o my_overlay_dt.dtbo my_overlay_dt.dts
```

#### 4.7.2 Activer le DTO {#472-enable-dto}

1. Activer la configuration & #160;:

```text
CONFIG_CMD_DTIMG=y
CONFIG_OF_LIBFDT_OVERLAY=y
```

2. Mise en œuvre de la fonction board_select_fdt_index(). C'est une fonction __faible qui peut être réappliquée par l'utilisateur. La fonction est de faire utiliser le DTBO pour effectuer une opération DTO entre plusieurs DTBO (index de retour, le plus petit démarre à partir de 0), la fonction faible par défaut retourne l'index

0.

```text
/*
* Default return index 0.
*/
__weak int board_select_fdt_index(ulong dt_table_hdr)
{
    /*
     * User can use "dt_for_each_entry(entry, hdr, idx)" to iterate
     * over all dt entry of DT image and pick up which they want.
     *
     * Example:
     *  struct dt_table_entry *entry;
     *  int index;
     *
     *  dt_for_each_entry(entry, dt_table_hdr, index) {
     *
     *      .... (use entry)
     *  }
     *
     *  return index;
     */
    return 0;
}
```

#### 4.7.3 Résultat de l'ODD {#473-dto-result}

1. Une fois l'exécution DTO terminée, vous pouvez voir le résultat dans le message de démarrage de U-Boot:

```text
// The printout when it succeed
ANDROID: fdt overlay OK

// The printout when it failed
ANDROID: fdt overlay failed, ret=-19
```

Souvent, la cause de l'échec est généralement due à l'incompatibilité entre le contenu du livre de matériel primaire/secondaire blob, de sorte que l'utilisateur doit être clair sur leur syntaxe de génération et la compatibilité.

2. Le message suivant est joint à la ligne cmd du noyau après exécution réussie de DTO,

indiquant le DTBO utilisé pour l'opération DTO:

```text
androidboot.dtbo_idx=1  // The idx starts from 0. Here it means that the DTBO with idx=1 is
selected for DTO operation.
```

3. Une fois que le DTO est exécuté avec succès, vous pouvez utiliser la commande fdt de la ligne de commande U-Boot pour afficher le contenu du DTB afin de confirmer que les modifications ont pris effet.

### 4.8 VE {#48-env}

#### 4.8.1 Soutien-cadre {#481-framework-support}

ENV est une méthode de gestion des données très importante dans le cadre U-Boot, qui construit -value -key et -data -par le hash table pour la gestion de la cartographie, et supporte les opérations -add/delete/modify/check. En général, nous appelons les clés et les données qu'il gère comme variables d'environnement.U-Boot prend en charge la sauvegarde des données ENV dans différents supports de stockage : NOWHERE/eMMC/FLASH/EEPROM/NAND/SPI_FLASH/UBI ... configurations :

```text
// Default configuration: ENV saved in memory
CONFIG_ENV_IS_NOWHERE

// ENV saved on various storage media
CONFIG_ENV_IS_IN_MMC
CONFIG_ENV_IS_IN_NAND
CONFIG_ENV_IS_IN_EEPROM
CONFIG_ENV_IS_IN_FAT
CONFIG_ENV_IS_IN_FLASH
CONFIG_ENV_IS_IN_NVRAM
CONFIG_ENV_IS_IN_ONENAND
CONFIG_ENV_IS_IN_REMOTE
CONFIG_ENV_IS_IN_SPI_FLASH
CONFIG_ENV_IS_IN_UBI

// Any storage media (except mmc) that has been accessed to the BLK framework layer is
recommended by the RK platform !
CONFIG_ENV_IS_IN_BLK_DEV
```

Code-cadre:

```text
./env/nowhere.c
./env/env_blk.c
./env/mmc.c
./env/nand.c
./env/eeprom.c
./env/embedded.c
./env/ext4.c
./env/fat.c
./env/flash.c
......
```

#### 4.8.2 Interface pertinente {#482-relevant-interface}

```text
// Getting Environment Variables
char *env_get(const char *varname);
ulong env_get_ulong(const char *name, int base, ulong default_val);
ulong env_get_hex(const char *varname, ulong default_val);

// Modify or create environment variables, value NULL is equivalent to deletion.
int env_set(const char *varname, const char *value);
int env_set_ulong(const char *varname, ulong value);
int env_set_hex(const char *varname, ulong value);

// Load all the ENV information saved on the storage media
int env_load(void);

// Save all current ENV information to a storage medium
int env_save(void);
```

env_load(): L'utilisateur n'a pas besoin de l'appeler, le cadre U-Boot l'appellera dans le processus de démarrage approprié; env_save(): Invocation initiée par l'utilisateur au moment du besoin enregistrera toutes les informations ENV sur le support de stockage spécifié par CONFIG_ENV_IS_NOWHERE_XXX;

#### 4.8.3 Interface avancée {#483-advanced-interface}

RK fournit deux interfaces de haut niveau qui unifient la gestion des VEN avec créer, annexer et remplacer les fonctionnalités. Ceci est principalement pour la gestion des variables d'environnement bootargs, mais est également applicable à d'autres opérations variables d'environnement.

```text
/**
 * env_update() - update sub value of an environment variable
 *
 * This add/append/replace the sub value of an environment variable.
 *
 * @varname: Variable to adjust
 * @valude: Value to add/append/replace
 * @return 0 if OK, 1 on error
 */
int env_update(const char *varname, const char *varvalue);

/**
 * env_update_filter() - update sub value of an environment variable but
 * ignore some key word
 *
 * This add/append/replace/igore the sub value of an environment variable.
 *
 * @varname: Variable to adjust
 * @valude: Value to add/append/replace
 * @ignore: Value to be ignored that in varvalue
 * @return 0 if OK, 1 on error
 */
int env_update_filter(const char *varname, const char *varvalue, const char *ignore);
```

1 Règles pour l'utilisation de env_update(): Créer: crée varname et varvalue si varname n'existe pas; Ajouter: ajouter varvalue si varname existe déjà et varvalue ne fonctionne pas; Remplacer: Si varname existe déjà et varvalue existe déjà, remplacer l'original par la varvalue courante. Par exemple : l'original est -Storagemedia=emmc, la valeur d'entrée courante est -Storagemedia=rknand, puis la mise à jour finale sera -Storagemedia=rknand. rknand. 2 env_update_filter() est une version étendue de env_update(): il enlève un mot-clé de varvalue pendant la mise à jour env; 3 Note spéciale: env_update() et env_update_filter() utilisent à la fois l'espace et -=- comme séparateur pour diviser le contenu ENV, de sorte que l'unité de fonctionnement est: mot unique, -=-key=value word combinaison: mot unique: sdfwupdate, ...... "key=value"combination mot: stockagemedia=emmc, init=/init, androidboot.console=ttyFIQ0, ...... Les deux interfaces ci-dessus ne peuvent pas gérer les longues unités de chaîne. Par exemple, il n'est pas possible d'utiliser -console=ttyFIQ0 androidboot.baseband=N/A androidboot.selinux=permissive.

#### 4.8.4 Lieu de stockage {#484-storage-location}

env_save() sauve l'ENV sur le support de stockage. L'emplacement et la taille de l'ENV pour la plateforme RK sont définis ci-dessous:

```text
if ARCH_ROCKCHIP
config ENV_OFFSET
    hex
    depends on !ENV_IS_IN_UBI
    depends on !ENV_IS_NOWHERE
    default 0x3f8000
    help
      Offset from the start of the device (or partition)
config ENV_SIZE
    hex
    default 0x8000
    help
      Size of the environment storage area
endif
```

Normalement, ni ENV_OFFSET ni ENV_SIZE ne sont recommandés pour la modification.

#### 4.8.5 Options générales {#485-general-options}

Actuellement, les supports de stockage couramment utilisés sont : eMMC/sdmmc/Nandflash/Norflash, etc. Cependant, les pilotes Nand et Nor ENV natifs d'U-Boot suivent tous le cadre MTD, tandis que tous les supports de stockage pris en charge dans RK suivent le cadre BLK, de sorte que ces pilotes ENV ne peuvent pas être utilisés. RK fournit donc l'option de configuration CONFIG_ENV_IS_IN_BLK_DEV pour le stockage accédant au cadre BLK Pour le boîtier eMMC/sdmmc, sélectionnez CONFIG_ENV_IS_IN_MMC ; Pour Nand, Nor case, sélectionnez CONFIG_ENV_IS_IN_BLK_DEV ; les utilisateurs peuvent d'abord lire la définition CONFIG_ENV_IS_IN_BLK_DEV de Kconfig

```text
// It is already specified by default and does not need to be changed.
CONFIG_ENV_OFFSET
CONFIG_ENV_SIZE

// It won't be used usually.
CONFIG_ENV_OFFSET_REDUND (optional)
CONFIG_ENV_SIZE_REDUND (optional)
CONFIG_SYS_MMC_ENV_PART (optional)
```

Remarque : Quelle que soit la configuration CONFIG_ENV_IS_IN_XXX choisie, lisez la description de définition dans Kconfig en premier, qui contient des descriptions de sous-configuration.

#### 4.8.6 Outil Fw_printenv {#486-fw_printenv-tool}

fw_printenv est un outil env fourni par U-Boot pour Linux. Avec cet outil, les utilisateurs peuvent accéder et modifier le contenu de l'env sur linux. L'utilisation de cet outil nécessite que la région env soit située sur une partition visible du noyau (les partitions séparées sont recommandées), essentiellement en accédant à la région env par le nœud de stockage sous les systèmes du noyau. Méthodes d'acquisition d'outils :

```text
./make.sh env
```

après exécution de la commande, vous obtiendrez :

```text
./tools/env/fw_printenv      // env read/write tool
./tools/env/fw_env.config    // env configuration file
./tools/env/README           // env read/write tool documentation
```

Veuillez consulter la documentation README pour une utilisation.

#### 4.8.7 ENVF {#487-envf}

Cette fonctionnalité ne s'applique actuellement qu'au firmware SDK existant avec env.img (principalement des produits de type CIB). Si elle n'existe pas, veuillez ignorer cette section. La fonction ENV native d'U-Boot est de sauvegarder toutes les variables d'environnement dans une zone de stockage spécifiée, qui peut être modifiée à volonté de l'extérieur. Si les variables liées au système sont modifiées incorrectement, le système ne démarre pas normalement ou ne peut être attaqué par malveillance. Par exemple, la commande bootcmd peut être effacée ou pointée vers un processus de démarrage malveillant. Nous avons donc ajouté la fonction de Fragment ENV pour séparer les variables d'environnement système U-Boot des variables d'environnement utilisateur externes.

Les utilisateurs doivent définir un fragment env pour stocker des variables d'environnement personnalisées et configurer une liste blanche dans U-Boot, U-Boot permet uniquement l'importation/exportation/modification des variables d'environnement listées en blanc à partir du fragment env. Processus ENVF : L'utilisateur crée env.txt sur demande et spécifie le contenu, puis utilise mkenvimage pour générer et télécharger env.img à l'adresse 0 de stockage. Chargeur et U-Boot chargent et analysent le contenu de env.img au moment du démarrage, et importent des variables d'environnement légales selon la liste blanche CONFIG_ENVF_LIST. Où: pour différents types de stockage, différentes tailles de env.img doivent être faites. Configuration & #160;:

```text
CONFIG_ENVF
CONFIG_SPL_ENVF
CONFIG_ENVF_LIST="blkdevparts mtdparts sys_bootargs app reserved"

// eMMC:
// Specifies the storage address of Primary env.img. Unit: bytes.
CONFIG_ENV_OFFSET=0x0
// Specifies the storage address of Backup env.img, which is the same as CONFIG_ENV_OFFSET
when there is no backup. Unit: bytes.
CONFIG_ENV_OFFSET_REDUND=0x0
// Size of Primary and Backup env.img. Unit: bytes.
CONFIG_ENV_SIZE=0x8000

// spi-nor: the same usage as above.
CONFIG_ENV_NOR_OFFSET=0x0
CONFIG_ENV_NOR_OFFSET_REDUND=0x0
CONFIG_ENV_NOR_SIZE=0x10000

// spi-nand/slc-nand: the same usage as above.
CONFIG_ENV_NAND_OFFSET=0x0
CONFIG_ENV_NAND_OFFSET_REDUND=0x0
CONFIG_ENV_NAND_SIZE=0x40000
```

Numéro de code:

```text
./env/envf.c
```

Outils :

```text
// By default, it participates in U-Boot compilation and generates tools/mkenvimage, which
is used to package env.img.
./tools/mkenvimage.c
```

Processus de développement de PC (exemple)

1. Creat env.txt:

```text
// The system partition table must be defined or it will not boot properly. Example:
blkdevparts=mmcblk0:4M@8M(uboot),4M(trust),32M(boot),32M(recovery),32M(backup),-(rootfs)
sys_bootargs=rootwait earlycon=uart8250,mmio32,0xff570000 console=ttyFIQ0
......
```

Exigences de formatage : (1) Utiliser -key=value key-value key-value pair. (2) -= , dans les paires de valeurs clés : pas d'espaces à gauche ou à droite, pas de guillemets simples/doubles (3) Utilisez les nouvelles lignes pour indiquer la fin d'une paire de valeurs clés sys_bootargs : L'effet est équivalent aux bootargs dans dts du noyau. si ce champ est spécifié, U-Boot utilisera sys_bootargs pour superposer les bootargs dans dts du noyau, et sys_bootargs aura une priorité plus élevée lorsqu'il y aura les mêmes entrées. Table de partition : Supportez le format standard de la table de partition mtdparts et blkdevparts, choisissez en fonction de vos besoins (choisir un). Les formats de partition pour différents stockage sont énumérés ci-dessous:

```text
// eMMC:
blkdevparts=mmcblk0:32K(env),512K@32K(idblock),256K(uboot),32M(boot),2G(rootfs),1G(oem),2G(u
serdata),-(media)

// spi-nor:
mtdparts=sfc_nor:64K(env),128K@64K(idblock),128K(uboot),2M(boot),4M(rootfs),6M(oem),-
(userdata)

// spi-nand/slc-nand:
mtdparts=rk-
nand:256K(env),256K@256K(idblock),256K(uboot),8M(boot),64M(rootfs),32M(userdata),-(media)
```

2. Générer env.img:

```text
## Chapter-4 eMMC:
./tools/mkenvimage -s 0x8000 -p 0x0 -o env.img env.txt

## Chapter-4 spi-nor:
./tools/mkenvimage -s 0x10000 -p 0x0 -o env.img env.txt

#spi-nand/slc-nand:
./tools/mkenvimage -s 0x40000 -p 0x0 -o env.img env.txt
```

3. env.img est téléchargé à l'adresse mémoire 0. Processus de développement côté U-Boot (exemple):

1. Activer et configurer env.img sur demande

```text
// enable ENVF
CONFIG_ENVF=y
CONFIG_SPL_ENVF=y
CONFIG_ENVF_LIST="blkdevparts mtdparts sys_bootargs app reserved"

// eMMC:
CONFIG_ENV_SIZE=0x8000
CONFIG_ENV_OFFSET=0x0
CONFIG_ENV_OFFSET_REDUND=0x0

// spi nor:
CONFIG_ENV_NOR_OFFSET=0x0
CONFIG_ENV_NOR_OFFSET_REDUND=0x0
CONFIG_ENV_NOR_SIZE=0x10000

// spi nand/slc nand:
CONFIG_ENV_NAND_OFFSET=0x0
CONFIG_ENV_NAND_OFFSET_REDUND=0x0
CONFIG_ENV_NAND_SIZE=0x40000
```

2. Recompilez et téléchargez uboot.img.

3. Affichage des messages d'alimentation

```text
......
dwmmc@ffc50000: 0, dwmmc@ffc60000: 1
Bootdev(atags): mmc 0
MMC0: HS200, 200Mhz
// printout as follows:
ENVF: Primary 0x00000000 - 0x00008000
ENVF: OK
PartType: ENV
DM: v1
boot mode: normal
FIT: no signed, no conf required
DTB: rk-kernel.dtb
......
```

4. L'utilisateur peut enregistrer env depuis la ligne de commande U-Boot avec la commande suivante, ou utiliser le code env_save()

```text
=> env save
Saving Environment to env...  // Exporting and saving whitelisted environment variables
```

### 4.9 Démarrage rapide {#49-fastboot}

Fastboot est une façon fournie par Android d'interagir avec U-Boot via USB, qui est généralement utilisé pour obtenir des informations de périphérique, télécharger le firmware, etc.

#### 4.9.1 Options de configuration {#491-configuration-options}

```text
// Enabled Configuration
CONFIG_FASTBOOT
CONFIG_FASTBOOT_FLASH
CONFIG_USB_FUNCTION_FASTBOO

// Parameter Configuration
CONFIG_FASTBOOT_BUF_ADDR
CONFIG_FASTBOOT_BUF_SIZE
CONFIG_FASTBOOT_FLASH_MMC_DEV
CONFIG_FASTBOOT_USB_DEV
```

#### 4.9.2 Méthode de déclenchement {#492-trigger-method}

Fastboot utilise par défaut le VID/PID de Google adb, avec les méthodes de déclenchement suivantes : Exécution en ligne de commande du noyau : Redémarrage en ligne de commande de U-Boot : Fastboot usb 0 Puissance sur et longue touche de la combinaison-de-la-pression : ctrl+f

#### 4.9.3 Soutien du commandement {#493-command-support}

```text
fastboot flash < partition > [ < filename > ]
fastboot erase < partition >
fastboot getvar < variable > | all
fastboot set_active < slot >
fastboot reboot
fastboot reboot-bootloader
fastboot flashing unlock
fastboot flashing lock
fastboot stage [ < filename > ]
fastboot get_staged [ < filename > ]
fastboot oem fuse at-perm-attr-data
fastboot oem fuse at-perm-attr
fastboot oem at-get-ca-request
fastboot oem at-set-ca-response
fastboot oem at-lock-vboot
fastboot oem at-unlock-vboot
fastboot oem at-disable-unlock-vboot
fastboot oem fuse at-bootloader-vboot-key
fastboot oem format
fastboot oem at-get-vboot-unlock-challenge
fastboot oem at-reset-rollback-index
```

#### 4.9.4 Détails de la commande {#494-command-details}

fastboot flash partition &lt; &gt; [ &lt; nom de fichier &gt; ] Fonction: Téléchargement de partition Exemple: fastboot flash boot boot.img fastboot effacer &lt; partition &gt; Fonction: Effacer la partition Exemple: fastboot effacer boot fastboot getvar &lt; variable &gt; Fonction: Obtenir des informations sur l'appareil Exemple : fastboot getvar version-bootloader &lt; variable &gt; paramètres :

```text
version                               /* fastboot version */
version-bootloader                    /* uboot version */
version-baseband
product                               /* Product Information */
serialno                              /* sertial number */
secure                                /* security checking enabled or not*/
max-download-size                     /* the maximum number of bytes supported by
fastboot in a single transfer */
logical-block-size                    /* Number of logical blocks */
erase-block-size                      /* Number of erased blocks */
partition-type : < partition >        /* Partition type*/
partition-size : < partition >        /* Partition size */
unlocked                              /* Device lock status */
off-mode-charge
battery-voltage
variant
battery-soc-ok
slot-count                            /* Number of slots*/
has-slot: < partition >               /* Check if the partition name is in the slot
*/
current-slot                          /* Currently booted slots*/
slot-suffixes                         /* The current slot of the device, print its
name. */
slot-successful: < _a | _b >          /* See if the partition is properly verified and
booted*/
slot-unbootable: < _a | _b >          /* Check if the partition is set to unbootable
*/
slot-retry-count: < _a | _b >         /* Check the number of retry-counts for a
partition */
at-attest-dh
at-attest-uuid
at-vboot-state
```

fastboot getvar all Fonction: Obtenir toutes les informations sur l'appareil fastboot set_active &lt; fente &gt; Fonction: Définir la fente pour le redémarrage Exemple: fastboot set_active _a fastboot reboot fonction: Redémarrer l'appareil pour le démarrage normal Exemple: fastboot reboot fastboot reboot-bootloader Fonction: Redémarrer l'appareil pour entrer en mode fastboot.

Exemple : fastboot reboot-bootloader fastboot flashing deverrouillage Fonction : Débloquer l'appareil et permettre le téléchargement du firmware Exemple : fastboot flashing deverrouillage fastboot clignotant deverrouillage Fonction : Verrouillez l'appareil, prohibez le téléchargement Exemple : fastboot flashing deverrouillage de l'étape fastboot [ &lt; filename &gt; ] Fonction : Télécharger les données sur la mémoire côté périphérique, l'adresse de démarrage de la mémoire est CONFIG_FASTBOOT_BUF_ADDR.

Exemple : fastboot stage permanent_attributes.bin fastboot get_staged [ &lt; nom de fichier &gt; ] Fonction : Obtenir des données du côté périphérique Exemple : fastboot get_staged raw_unlock_challenge.bin fastboot oem fusible at-perm-attr Fonction : Télécharger permanent_attributes.bin et hachage.

Exemple : fusible à démarrage rapide permanent_attributes.bin à démarrage rapide à la vitesse maximale

fastboot oem fusible at-perm-attr-data Fonction: Télécharger uniquement permanent_attributes.bin vers la zone de stockage sécurisée (RPMB) Exemple: fastboot stage permanent_attributes.bin fastboot oem fusible at-perm-attr-data fastboot oem at-get-ca-request fastboot oem at-set-ca-response fastboot oem at-lock-vboot Fonction: Verrouillage Exemple: fastboot oem at-lock-vboot fastboot oem at-unlock-vboot Fonction : Déverrouiller l'appareil, maintenant support authentifié déverrouillage Exemple: fastboot oem at-get-vboot-unlock-challenge fastboot get_staged raw_unlock_challenge.bin ./make_unlock.sh (Voir make_unlock.sh pour référence) fastboot stage unlock_credential.bin fastboot oem at-unlock-vboot Vous pouvez vous référer à -how-to-generate-keys-about-avb.md. fastboot oem fusible at-bootloader-vboot-key Fonction: Télécharger bootloader key hash Exemple: fastboot stage bootloader-pub-key.bin fastboot oem fusible at-bootloader-vboot-key fastboot oem format Fonction: reformat partitions, l'information de partition dépend de $partitions Exemple: fastboot oem format fastboot oem at-get-vboot-unlock-challenge Fonction: déverrouillage authentifié, nécessité d'obtenir des données de défi de déverrouillage Exemple : veuillez consulter la section 16. fastboot oem at-unlock-vboot fastboot oem at-reset-rollback-index Fonction : Réinitialisez les données de retour de l'appareil Exemple : fastboot oem at-reset-rollback-index fastboot oem at-disable-unlock-vboot Fonction : Désactive la commande fastboot oem at-unlock-vboot.

Exemple : fastboot oem at-disable-unlock-vboot

### 4.10 Système de fichiers {#410-filesystem}

#### 4.10.1 Soutien-cadre {#4101-framework-support}

FAT et EXT2/4 sont des formats de système de fichiers couramment utilisés. Parmi eux, FAT utilise la table de partition DOS (MBR), et les appareils communs sont: carte SD, lecteur flash USB. Ces deux systèmes de fichiers sont généralement accessibles plus souvent dans U-Boot aujourd'hui. Configuration FAT:

```text
CONFIG_DOS_PARTITION=y
CONFIG_FS_FAT=y
CONFIG_FAT_WRITE=y
CONFIG_FS_FAT_MAX_CLUSTSIZE=65536
CONFIG_CMD_FAT=y
CONFIG_CMD_FS_GENERIC=y
```

Commande FAT :

```text
fatinfo fatload fatls fatsize fatwrite
```

Configuration EXT2/4:

```text
CONFIG_CMD_EXT2=y
CONFIG_CMD_EXT4=y
CONFIG_CMD_FS_GENERIC=y
```

Commande EXT2/4 :

```text
ext2load ext2ls ext4load ext4ls ext4size
```

#### 4.10.2 Interface pertinente {#4102-relevant-interface}

Fichier d'en-tête de fonction FAT . /include/fat.h:

```text
int file_fat_detectfs(void);
int fat_exists(const char *filename);
int fat_size(const char *filename, loff_t *size);
int file_fat_read_at(const char *filename, loff_t pos, void *buffer,
             loff_t maxsize, loff_t *actread);
int file_fat_read(const char *filename, void *buffer, int maxsize);
int fat_set_blk_dev(struct blk_desc *rbdd, disk_partition_t *info);
int fat_register_device(struct blk_desc *dev_desc, int part_no);

int file_fat_write(const char *filename, void *buf, loff_t offset, loff_t len,
           loff_t *actwrite);
int fat_read_file(const char *filename, void *buf, loff_t offset, loff_t len,
          loff_t *actread);
int fat_opendir(const char *filename, struct fs_dir_stream **dirsp);
int fat_readdir(struct fs_dir_stream *dirs, struct fs_dirent **dentp);
void fat_closedir(struct fs_dir_stream *dirs);
void fat_close(void);
```

Fichier d'en-tête de fonction EXT2/4 include/ext4fs.h:

```text
struct ext_filesystem *get_fs(void);
int ext4fs_open(const char *filename, loff_t *len);
int ext4fs_read(char *buf, loff_t offset, loff_t len, loff_t *actread);
int ext4fs_mount(unsigned part_length);
void ext4fs_close(void);
void ext4fs_reinit_global(void);
int ext4fs_ls(const char *dirname);
int ext4fs_exists(const char *filename);
int ext4fs_size(const char *filename, loff_t *size);
void ext4fs_free_node(struct ext2fs_node *node, struct ext2fs_node *currroot);
int ext4fs_devread(lbaint_t sector, int byte_offset, int byte_len, char *buf);
void ext4fs_set_blk_dev(struct blk_desc *rbdd, disk_partition_t *info);
long int read_allocated_block(struct ext2_inode *inode, int fileblock);
int ext4fs_probe(struct blk_desc *fs_dev_desc,
         disk_partition_t *fs_partition);
int ext4_read_file(const char *filename, void *buf, loff_t offset, loff_t len,
           loff_t *actread);
int ext4_read_superblock(char *buffer);
int ext4fs_uuid(char *uuid_str);
```

#### 4.10.3 Exemple de commande {#4103-example-of-command}

```text
// Confirm that the SD card is recognizable(if it is a USB flash drive then use the usb
command for recognition, the device number is usually: usb 0)
=> mmc dev 1
switch to partitions #0, OK
mmc1 is current device

// View Information
=> fatinfo mmc 1
Interface:  MMC
  Device 1: Vendor: Man 000003 Snr e81ec501 Rev: 1.9 Prod: SC16G
  Type: Removable Hard Disk
  Capacity: 15193.5 MB = 14.8 GB (31116288 x 512)
Filesystem: FAT32 "NO NAME    "

// View File
=> fatls mmc 1
            System Volume Information/
       23   hello.txt
       23   linux.txt
2 file(s), 1 dir(s)

// Read the size of the hello.txt file (the result is saved to the variable filesize by
default)
=> fatsize mmc 1 hello.txt
=> echo $filesize
0x17

// Read hello.txt file to address 0x2000000
=> fatload mmc 1 0x2000000 hello.txt
reading hello.txt
23 bytes read in 2 ms (10.7 KiB/s)
// Viewing the contents of read hello.txt
=> md.l 0x2000000
02000000: 6c6c6568 65682d6f 2d6f6c6c 6c6c6568    hello-hello-hell
02000010: 65682d6f ff6f6c6c ffffffff ffffffff    o-hello.........

// Create a new file: hello-copy.txt. Write the contents of addresses 0x2000000~0x2000017 to
hello-copy.txt.
=> fatwrite mmc 1 0x2000000 hello-copy.txt 0x17
writing hello-copy.txt
23 bytes written
// See new file: hello-copy.txt
=> fatls mmc 1
            System Volume Information/
       23   hello.txt
       23   linux.txt
       23   hello-copy.txt

3 file(s), 1 dir(s)
```

Note : Les commandes ext2/4 et fat sont utilisées de la même manière, donc aucune instruction spécifique n'est donnée.

### 4.11 DTB HW-ID {#411-hw-id-dtb}

La plateforme U-Boot de RK prend en charge la détection de l'état GPIO ou ADC sur le matériel pour charger dynamiquement différents DTBs de noyau, qui est provisoirement appelé HW-ID DTB (Hardware id DTB).

#### 4.11.1 Principe de conception {#4111-design-principle}

Habituellement, la conception matérielle est fréquemment mise à jour avec des versions et des composants plus récents, tels que l'écran, le module wifi, etc. Si chaque version matérielle doit correspondre à un ensemble de logiciels, il sera difficile de le maintenir. Nous avons donc besoin de la fonction HW_ID pour réaliser qu'un ensemble de logiciels peut être adapté à différentes versions du matériel. Pour différentes versions matérielles, le logiciel doit fournir le fichier dtb correspondant, ainsi que les valeurs uniques du matériel ADC/GPIO pour caractériser la version matérielle actuelle (par exemple, une valeur adc fixe, un niveau GPIO fixe).

L'utilisateur emballe tous ces fichiers dtb correspondant à la version matérielle dans un même resource.img. Lorsque U-Boot démarre le noyau, il vérifie l'unicité matérielle et trouve le dtb qui correspond à la version matérielle actuelle du resource.img et le transmet au noyau.

#### 4.11.2 Référence matérielle {#4112-hardware-reference}

ADC et GPIO sont tous deux pris en charge pour déterminer la version matérielle. Conception de référence ADC La carte mère RK3326-EVB/PX30-EVB a des résistances de diviseurs de tension réservées, différentes résistances de diviseurs ont une valeur ADC différente, afin que vous puissiez déterminer les différentes versions matérielles:.

![Chiffre source, anglais PDF p74](/docs/rockchip-uboot-nextdev/assets/en-p074-figure-01.webp)

Le panneau MIPI est équipé d'une résistance à la traction supplémentaire.

![Chiffre source, anglais PDF p75](/docs/rockchip-uboot-nextdev/assets/en-p075-figure-01.webp)

Différents écrans mipi seront configurés avec différentes valeurs de résistance, et une valeur de paramètre ADC unique sera déterminée en conjonction avec la carte mère EVB. Méthode de calcul ADC pour la version V1 actuelle : la valeur maximale du paramètre ADC est 1024, ce qui correspond à la broche ADC_IN0 étant tirée directement à la tension d'alimentation de 1.8V, et il y a une résistance 10K vers le bas sur l'écran MIPI, après une connexion réussie avec la carte EVB, l'ADC = 1024*10K/(10K + 51K) = 167.8 . Conception de référence GPIO Il n'existe actuellement aucune conception de référence matérielle pour les GPIO, qui peut être personnalisée par l'utilisateur.

#### 4.11.3 Désignation de la DTB {#4113-dtb-naming}

Les utilisateurs doivent refléter les informations de valeur unique matérielle d'ADC/GPIO dans le nom du fichier dtb. La convention de nommage est la suivante : ADC as HW_ID DTB : Le nom du fichier se termine par -.dtb-.HW_ID format : #[controller]_ch[canal]=[adcval], appelé une unité complète : Le nom du noeud du contrôleur ADC à l'intérieur des dts. : canal ADC. : La valeur centrale de l'ADC, la plage valide réelle est : adcval+-30. Chaque unité complète doit être en minuscules sans espace interne; plusieurs unités sont séparées par #, jusqu'à 10 unités sont prises en charge.

Exemple :

```text
rk3326-evb-lp3-v10#saradc_ch2=111#saradc_ch1=810.dtb
rk3326-evb-lp3-v10#_saradc_ch2=569.dtb
```

GPIO en HW_ID DTB: Le nom du fichier se termine par -.dtb; format HW_ID: #gpio[pin]=[level], appelé une unité complète : GPIO pin, p.ex. 0a2 pour gpio0a2 : Nivaux d'épingle GPIO. Chaque unité complète doit être en minuscules sans espace intérieur; plusieurs unités sont séparées par #, jusqu'à 10 unités sont prises en charge.; Exemple:

```text
rk3326-evb-lp3-v10#gpio0a2=0#gpio0c3=1.dtb
```

#### 4.11.4 Emballages de la DTB {#4114-dtb-packaging}

dépôt du noyau : scripts/mkmultidtb.py. Ce script peut être utilisé pour emballer plusieurs dtbs dans le même resource.img. L'utilisateur doit ouvrir le fichier de script pour écrire le fichier dtb à insérer dans le dictionnaire DTBS et remplir les informations de configuration ADC/GPIO correspondantes.

```text
...
DTBS = {}
DTBS['PX30-EVB'] = OrderedDict([('rk3326-evb-lp3-v10', '#_saradc_ch0=166'),
                ('px30-evb-ddr3-lvds-v10', '#_saradc_ch0=512')])
...
```

Dans l'exemple ci-dessus, exécuter scripts/mkmultidtb.py PX30-EVB génère resource.img avec 3 copies du dtb: rk-kernel.dtb: dtb par défaut de rk, non reflété dans le dictionnaire ci-dessus. Il est utilisé par défaut lorsque tous les dtb ne sont pas correctement adaptés. Le script d'emballage utilisera le premier dtb du DSB comme dtb par défaut; rk3326-evb-lp3-v10#_saradc_ch0=166.dtb: Le fichier rk3326 dtb contenant des informations ADC; px30-evb-ddr3-lvds-v10#_saradc_ch0=512.dtb: Le fichier px30 dtb contenant des informations ADC; Si vous exécutez scripts/mkmultidtb.py manuellement, vous devrez également remplacer manuellement le resource.img généré par boot.img. Pour plus de commodité, l'utilisateur peut augmenter les appels comme suit, et la compilation du dépôt noyau comprendra automatiquement le multi-DTB resource.img.

```text
diff --git a/scripts/mkimg b/scripts/mkimg
index 1d895602935..5e1355b9da8 100755
--- a/scripts/mkimg
+++ b/scripts/mkimg
@@ -248,6 +248,7 @@ if [ "${srctree}" != "${objtree}" ]; then
 fi
 scripts/resource_tool ${DTB_PATH} ${LOGO} ${LOGO_KERNEL} >/dev/null
 echo "  Image:  resource.img (with ${DTB} ${LOGO} ${LOGO_KERNEL}) is ready"
+./scripts/mkmultidtb.py PX30-EVB

 if [ -f "${BOOT_IMG}" ]; then
        if file -L -p -b ${BOOT_IMG} | grep -q 'Device Tree Blob' ; then
```

#### 4.11.5 Activer les fonctionnalités {#4115-feature-enablement}

Options de configuration & #160;:

```text
CONFIG_ROCKCHIP_HWID_DTB=y
```

Code du pilote :

```text
./arch/arm/mach-rockchip/resource_img.c // Specific realization: rockchip_read_hwid_dtb()
```

Configuration DTS : Si les GPIO sont utilisés comme identification matérielle, les nœuds pinctrl et gpio correspondants doivent être réservés dans rkxx-u-boot.dtsi ; les ADC sont activés par défaut. Par exemple, gpio0 et gpio1 sont utilisés comme identification:

```text
...

&pinctrl {
    u-boot,dm-spl;  // Append this attribute to allow the node to be retained in the U-Boot
DTB. Same below.
};

&gpio0 {
    u-boot,dm-spl;
};

&gpio1 {
    u-boot,dm-spl;
};

...
```

#### 4.11.6 Résultats de charge {#4116-load-results}

```text
......
mmc0(part 0) is current device
boot mode: None
DTB: rk3326-evb-lp3-v10#_saradc_ch0=166.dtb // Prints the matching DTB, otherwise defaults
to “rk-kernel.dtb”.
Using kernel dtb
......
```

### 4.12 Clés USB et SD {#412-sd-and-usb-flash-drives}

Ce chapitre se concentre sur le démarrage du firmware et la mise à jour des lecteurs flash SD et USB sur la plate-forme RK.

#### 4.12.1 Mécanismes et principes {#4121-mechanisms-and-principles}

Une fois la carte de démarrage et la carte de mise à niveau créée, une balise fixe est placée dans l'en-tête du firmware à un emplacement fixe de stockage offset pour marquer si c'est une carte de démarrage ou une carte de mise à niveau. U-Boot reconnaît cette balise et procède au processus de démarrage ou de mise à niveau correspondant. où : Carte de démarrage : Il n'y a qu'un firmware complet dans la carte, U-Boot utilise ce firmware complet pour démarrer directement le système normalement ; Carte de mise à niveau : La carte contient deux copies de firmware. Lors de la création d'une carte de mise à jour, l'outil PC écrira deux copies de firmware : l'une contenant uniquement l'image de partition nécessaire pour entrer en mode de récupération (désignée comme firmware A), et l'autre contenant avec le firmware complet update.img (désigné comme firmware B). U-Boot utilise le firmware A pour démarrer le système en mode de récupération, puis le programme de récupération utilise le firmware B pour terminer le travail de mise à niveau. Notes spéciales : Le démarrage/upgrade de carte SD est pris en charge depuis le niveau bootrom ; le démarrage/upgrade de disque USB n'est pris en charge que depuis le niveau U-Boot, ce qui signifie que l'utilisateur devrait au moins s'assurer que U-Boot fonctionne correctement !

#### 4.12.2 Création de micrologiciels {#4122-firmware-creation}

Le processus de création des cartes de démarrage et de mise à niveau du disque SD et USB sur la plate-forme RK est identique et ne nécessite que deux étapes : Utilisez l'outil RKTools/linux/Linux_Pack_Firmware/rockdev/ dans le répertoire SDK pour générer update.img. Utilisez SDDiskTool pour télécharger update.img sur disque SD ou USB. Comme montré dans l'image: Sélectionnez disques amovibles Sélectionnez firmware Upgrade ou SD Boot .

Cliquez sur Démarrer la création

![Figure source, anglais PDF p79](/docs/rockchip-uboot-nextdev/assets/en-p079-figure-01.webp)

#### 4.12.3 Configuration SD {#4123-sd-configuration}

SD Boot/Upgrade: U-Boot publié par SDK de chaque plate-forme a activé cette fonction par défaut, les utilisateurs n'ont pas besoin de la configurer en plus.

#### 4.12.4 Configuration USB {#4124-usb-configuration}

USB Boot/Upgrade: U-Boot libéré par chaque plate-forme SDK n'est pas activé par défaut. Comme la commande USB native de U-Boot prend du temps, il est préférable pour les utilisateurs de la rendre disponible sur demande : Étape 1: télécharger le firmware de mise à niveau vers le stockage local (eMMC/Nand/...etc.), assurez-vous que le firmware est disponible.

Étape 2: Branchez le lecteur flash USB et démarrez en mode ligne de commande U-Boot. Exécutez les commandes USB start et USB info pour vous assurer que le lecteur flash USB est reconnu normalement, sinon, veuillez régler la reconnaissance du lecteur flash USB d'abord.

Étape 3: Faites une copie du noyau DTB qui a aligné avec l'étape 1 et le nom kern.dtb et mettez-la dans le répertoire U- Boot. /dts/ de U-Boot. Ce kern.dtb sera automatiquement emballé dans uboot.img lors de la compilation U-Boot. kern.dtb Objectif: U-Boot utilise kern.dtb pour s'assurer que l'USB est initialisé correctement lorsque le noyau dtb de la partition de stockage locale est corrompu.

Étape 4: U-Boot active la configuration de démarrage/upgrade de USB

```text
CONFIG_ROCKCHIP_USB_BOOT=y
```

Recompilez et téléchargez uboot.img. Si le processus invite que le firmware d'uboot est trop grand pour être emballé et résultant de l'ajout de kern.dtb à l'étape 3, veuillez couper quelques configurations U-Boot inutilisées d'abord.

#### 4.12.5 Fonctions ayant effet {#4125-functions-taking-effect}

Comment confirmer que la fonction de démarrage ou de mise à niveau du disque SD, USB est en vigueur.

Les utilisateurs peuvent effacer les partitions clés telles que noyau, ressource, démarrage, récupération sur stockage local (eMMC, Nand...) pour vous assurer que vous pouvez entrer dans le noyau après avoir inséré le disque SD/U.

#### 4.12.6 Remarques {#4126-notes}

La commande de démarrage USB est appelée lorsque le lecteur flash USB est initialisé, et l'ensemble du processus est relativement long; Si la carte de démarrage/upgrade doit prendre en charge les tables de partition GPT, la version de l'outil SDDiskTool nécessite &gt;= v1.59; Si la carte de démarrage/upgrade doit prendre en charge les systèmes AB, la version de l'outil SDDiskTool nécessite &gt;= v1.61 Comme la fonction de démarrage/upgrade du disque USB est une fonctionnalité ajoutée en 2019.11, le dépôt doit satisfaire aux conditions suivantes

1. Le dépôt U-Boot est mis à jour aux points de validation suivants (recommandé)

```text
commit 369e944c844f783508b7839ae86a3418e2f63bc7
Author: Joseph Chen <chenjh@rock-chips.com>
Date:   Thu Dec 12 18:07:07 2019 +0800

    fdt/Makefile: make u-boot-dtb.bin 8-byte aligned

    The dts/kern.dtb is appended after u-boot-dtb.bin for U-disk boot.

    Make sure u-boot-dtb.bin is 8-byte aligned to avoid data-abort on
    calling: fdt_check_header(gd->fdt_blob_kern).

    Signed-off-by: Joseph Chen <chenjh@rock-chips.com>
    Change-Id: Id5f2daf0c5446e7ea828cb970d3d4879e3acda86
```

Ou ajouter les modifications suivantes (probablement plus difficiles) :

```text
369e944 fdt/Makefile: make u-boot-dtb.bin 8-byte aligned
b3b57ac rockchip: board: fix always entering recovery on normal boot U-disk
e0cee41 rockchip: resource: add sha1/256 verify for kernel dtb
5e817a0 tools: rockchip: resource_tool: add sha1 for file entry
fc474da lib: sha256: add sha256_csum()
0ed06f1 rockchip: support boot from U-disk
01f0422 common: bootm: skip usb_stop() if usb is boot device
5704c89 fdtdec: support pack "kern.dtb" to the end of u-boot.bin
3bdef7e gpt: return 1 directly when test the mbr sector
```

1. Le dépôt rkbin doit contenir ce commit :

```text
commit f9c0b0b72673a65865b00a8824908ca6f12ecc32
Author: Joseph Chen <chenjh@rock-chips.com>
Date:   Thu Nov 7 09:21:36 2019 +0800

    tools: resource: add sha1 for file entry

    Base on U-Boot next-dev branch:
    (5e817a0 tools: rockchip: resource_tool: add sha1 for file entry)

    Change-Id: Ife061cabacab488dbecf2a3245d58cc660091dbd
    Signed-off-by: Joseph Chen <chenjh@rock-chips.com>
```

1. Le dépôt du noyau doit contenir ce commit :

```text
commit 078785057478c789bb033ba06925fa3a07e3130a
Author: Tao Huang <huangtao@rock-chips.com>
Date:   Thu Nov 7 17:53:38 2019 +0800

    rk: scripts/resource_tool: add sha1 for file entry

    From u-boot 5e817a0ea427 ("tools: rockchip: resource_tool: add sha1 for file
entry").
    Merge all C files to one resource_tool.c

    Change-Id: If63ba77d1f5a3660bd6ef87769bb456fa086ae71
    Signed-off-by: Tao Huang <huangtao@rock-chips.com>
```

Si le SDK appartenant à l'utilisateur est relativement ancien, en plus d'ajouter les correctifs ci-dessus individuellement, il est recommandé de vérifier avec l'ingénieur responsable de la récupération pour voir si la récupération a les correctifs pertinents.

## 5. Module pilote du chapitre 5 {#5-chapter-5-driver-module}

### 5.1 PAP {#51-amp}

#### 5.1.1 Idées de mise en œuvre {#511-ideas-for-implementation}

Le framework U-Boot n'a pas de prise en charge AMP (Asymétrique Multi-Processing) par défaut, cependant, RK implémente un ensemble de mécanisme AMP par lui-même: différents processeurs exécutent différents firmware. Idées d'implémentation : (1) Firmware Packaging Tous les firmwares AMP (hors Linux) spécifient l'état de fonctionnement du CPU, décrivent les informations du firmware à travers son fichier et enfin les emballent dans un amp.img formaté FIT à télécharger sur la partition ampli. Pendant le démarrage, U-Boot est responsable du chargement du firmware amp.img et de l'exécution des contrôles d'intégrité sha256, puis la confiance spécifie l'état de fonctionnement de chaque CPU et l'envoie à l'adresse d'entrée correspondante. (2) Ordre de démarrage Le CPU exécutant U-Boot est appelé le noyau principal, qui fonctionne finalement sur lui-même après avoir terminé le changement d'état et les sauts de firmware d'autres cœurs. (3) Gestion des ressources U-Boot n'est pas responsable de la coordination des ressources (y compris la division de la mémoire, interruptions, etc.) entre les micrologiciels sous le schéma AMP, afin que les développeurs s'assurent de lui. (4) Soutien de confiance La fonctionnalité AMP nécessite un soutien de confiance. Si l'état de fonctionnement du CPU spécifié par l'utilisateur est l'état par défaut, alors la confiance du SDK est déjà prise en charge; si ce n'est pas l'état par défaut, alors la confiance nécessite une prise en charge supplémentaire (mais les SDK de certaines plateformes le supportent déjà par défaut). L'état de défaut du processeur ci-dessus se réfère à : état de défaut de puce 32 bits : arch = "arm", pouce = &lt;0&gt;, hyp = 0; état de défaut de puce 64 bits : arch = "arm64", pouce = &lt;0&gt;, hyp = 1; (5) combinaison Linux+AMP

1. Compte tenu de la compatibilité, le firmware lié à Linux dans le cadre du schéma de combinaison est compatible avec le firmware SMP traditionnel, c'est-à-dire. firmware lié à Linux + amp.img.

2. Les développeurs peuvent spécifier l'état du processeur exécutant Linux en ajoutant un noeud --linux-- dans l'amp's its (sans lui, c'est l'état par défaut).

3. Si le noyau principal est sous Linux ou qu'aucun firmware n'est spécifié, le noyau principal démarrera Linux depuis U-Boot dans la mode traditionnelle de démarrage SMP après avoir démarré un autre firmware AMP.

4. Si le noyau non principal fonctionne sous Linux, démarrez Linux d'abord, puis un autre firmware AMP.

Remarque : Si vous voulez démarrer sur un noyau autre que CPU0, vous avez besoin d'un support de confiance spécial.

5. L'adresse de chargement du firmware Linux est déterminée par la configuration U-Boot uniquement, par exemple. rk3568_common.h.

#### 5.1.2 Appui-cadre {#512-framework-support}

Configurations & #160;:

```text
CONFIG_AMP
CONFIG_ROCKCHIP_AMP
```

Code-cadre:

```text
./drivers/cpu/rockchip_amp.c
```

ses modèles:

```text
./drivers/cpu/amp.its
```

Outils d'emballage :

```text
./tools/mkimage  // wil be generated automatically after a full U-Boot compilation
```

Le point de propagation du code comprend au moins:

```text
commit c51cf04095dde2df2dd047e70d2c7fb0866ea916
Author: Joseph Chen <chenjh@rock-chips.com>
Date:   Tue Oct 19 03:16:35 2021 +0000

    cpu: amp.its: update amps "arm64" => "arm"

    Signed-off-by: Joseph Chen <chenjh@rock-chips.com>
    Change-Id: I99de02c5b6c62ffdd9b25565acd172801d6e983c
```

#### 5.1.3 Activation des fonctionnalités {#513-feature-enablement}

1. Pour créer amp.img vous avez besoin d'un fichier, veuillez le modifier en fonction des pilotes/cpu/amp.its : Les suivants sont les suivants : CPU1/2/3 exécute AMP, CPU0 exécute Linux, et le noyau principal est CPU3. L'ordre de démarrage est : CPU0 = &gt; CPU1/2 = &gt; CPU3.

```text
/dts-v1/;
/ {
    description = "FIT source file for rockchip AMP";
    #address-cells = <1>;
    // All AMP firmware (excluding Linux) should be specified under the images node;
    images {
        amp1 {
            description  = "bare-mental-core1";       // Required: Description info
            data         = /incbin/("./amp1.bin");    // Required: amp1 firmware
            type         = "firmware";  // Required: No change
            compression  = "none";      // Required: No change
            arch         = "arm";       // Required: “arm64”: 64-bit, “arm”: 32-bit
            cpu          = <0x100>;     // Required: cpu hardware id (mpidr)
            thumb        = <0>;         // Required: 0: arm or thumb2; 1: pure thumb
            hyp          = <0>;         // Required: 0: el1/svc; 1: el2/hyp
            load         = <0x01800000>;// Required: Firmware load and run address
            udelay       = <1000000>;   // Optional: delay after booting the current CPU and
then start the next CPU.
            hash {                      // Required: No change
                algo = "sha256";
            };
        };

        amp2 {
            description  = "bare-mental-core2";
            data         = /incbin/("./amp2.bin");
            type         = "firmware";
            compression  = "none";
            arch         = "arm";
            cpu          = <0x200>;
            thumb        = <0>;
            hyp          = <0>;
            load         = <0x03800000>;
            udelay       = <1000000>;
            hash {
                algo = "sha256";
            };
        };

        amp3 {
            description  = "bare-mental-core3";
            data         = /incbin/("./amp3.bin");
            type         = "firmware";
            compression  = "none";
            arch         = "arm";
            cpu          = <0x300>;
            thumb        = <0>;
            hyp          = <0>;
            load         = <0x05800000>;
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
            // Specifies the firmware to be loaded and the order in which it should be
loaded and booted, but the master core is not subject to this order.
            loadables = "amp1", "amp2", "amp3";

            signature {
                algo = "sha256,rsa2048";
                padding = "pss";
                key-name-hint = "dev";
                sign-images = "loadables";
            };

            // Linux CPU runtime state designation:
            // (1) Only the udelay attribute is optional;
            // (2) The boot address is not assignable and is determined by U-Boot's platform
configuration file, e.g.: rk3568_common.h;
            linux {
                description  = "linux-os";
                arch         = "arm64";
                cpu          = <0x000>;    // CPU0 runs linux
                thumb        = <0>;
                hyp          = <0>;
                udelay       = <1000000>;
            };
        };
    };
};
```

Notes: description: Description information.. type: La valeur par défaut est -firmware. compression: La valeur par défaut est -none. data: Firmware path. Le chemin est un chemin relatif basé sur amp.its. arch: CPU 32/64 mode: ARMv7 ne peut être spécifié que comme - -arm; ARMv8 peut être spécifié comme -arm64 ou -arm, ce qui signifie AArch64 ou AArch32 respectivement. cpu: CPU hardware ID, c. à d. mpidr (Multiprocesseur Affinity Register), prendre les 32 bits inférieurs. Par exemple:

```text
cpus {
    #address-cells = <2>;
    #size-cells = <0>;

    cpu0: cpu@0 {
        device_type = "cpu";
        compatible = "arm,cortex-a55";
        reg = <0x0 0x0>;    // mpidr
        ......
    };

    cpu1: cpu@100 {
        device_type = "cpu";
        compatible = "arm,cortex-a55";
        reg = <0x0 0x100>;  // mpidr
        ......
    };
    ......
};
```

pouce : mode d'instruction du processeur. Spécifiez 1 si pur THUMB, 0 sinon. hyp: CPU VM mode. load: Firmware charge et exécute l'adresse udelay: Retard après la fin du démarrage (facultatif), en nous. Après le démarrage du processeur actuel, faites le retard correspondant avant de démarrer le prochain processeur. chargeables: Le firmware AMP à charger et l'ordre dans lequel il est chargé et démarré. Le processeur principal doit être le dernier à être démarré et n'est pas soumis à l'ordre ici. noeud linux: Pour les programmes de combinaison Linux + AMP. Veuillez consulter les idées pour la mise en œuvre dans cette section.

2. Emballage des firmwares:

```text
// 0xe00 is the firmware header size and is not recommended to be changed
./tools/mkimage -f ./drivers/cpu/amp.its -E -p 0xe00 amp.img
```

Une compilation complète de U-Boot est nécessaire pour générer automatiquement l'outil mkimage.

3. Ajouter une partition ampli à la table de partition Ajouter la partition --amp--amp dans le fichier de la table de partition parameter.txt puis télécharger amp.img. U-Boot est de charger directement le contenu de la partition ampli entière dans la mémoire, il est donc recommandé que la taille de la partition ampli soit configurée en fonction des besoins réels

4. Monter Le cadre U-Boot lancera automatiquement l'ajout de toutes les SAP au bon moment. Voici les informations de démarrage de CPU3 exécutant le firmware AMP comme noyau principal et CPU0/1/2 exécutant le firmware Linux :

```text
......
// the master core loading firmware amp3 firmware
### Loading loadables from FIT Image at 7bdbcf80 ...
   Trying 'amp3' loadables subimage
     Description:  rtthread
     Type:         Firmware
     Compression:  uncompressed
     Data Start:   0x7bdbdd80
     Data Size:    311296 Bytes = 304 KiB
     Architecture: ARM
     Load Address: 0x01800000
     Hash algo:    sha256
     Hash value:   d08db937e4d7bd4125056239154bb30d44a2fcca9e70aa8dea448fabda4838d5
   Verifying Hash Integrity ... sha256+ OK
   Loading loadables from 0x7bdbdd80 to 0x01800000
### Booting FIT Image FIT: No fit blob
FIT: No FIT image
ANDROID: reboot reason: "(none)"
optee api revision: 2.0
TEEC: Waring: Could not find security partition
Not AVB images, AVB skip
ANDROID: Hash OK

// the master core loading Linux firmware
Booting IMAGE kernel at 0x03880000 with fdt at 0x0a100000...

Fdt Ramdisk skip relocation
### Booting Android Image at 0x0387f800 ...
Kernel load addr 0x03880000 size 21655 KiB
### Flattened Device Tree blob at 0x0a100000
   Booting using the fdt blob at 0x0a100000
   XIP Kernel Image from 0x03880000 to 0x03880000 ... OK
  'reserved-memory' ramoops@110000: addr=110000 size=f0000
   Using Device Tree in place at 000000000a100000, end 000000000a12322a
vp1 adjust cursor plane from 0 to 1
vp0, plane_mask:0x2a, primary-id:5, curser-id:1
vp1 adjust cursor plane from 1 to 0
vp1, plane_mask:0x15, primary-id:4, curser-id:0
vp2, plane_mask:0x0, primary-id:0, curser-id:-1
Adding bank(fixed): 0x03880000 - 0x80000000 (size: 0x7c780000)

// At this point, all the firmware is loaded, and it starts to boot each CPU according to
the program's prioritization rules,as follows

// The main core boots CPU0 to run Linux (CPU1/2 subsequently boots via Linux)
AMP: Brought up cpu[0] with state 0x12, entry 0x03880000 ...OK
// The main core boots itself (CPU3) to run the AMP firmware
AMP: Brought up cpu[300, self] with state 0x10, entry 0x01800000 ...OK

// Linux runs on CPU0:
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 4.19.193 (stevenliu@stevenliu) (gcc version 6.3.1 20170404
(Linaro GCC 6.3-2017.05), GNU ld (Linaro_Binutils-2017.05) 2.27.0.20161019) #5 SMP Mon Sep
13 16:22:51 CST 2021
[    0.000000] Machine model: Rockchip RK3568 EVB1 DDR4 V10 Board
......
```

Les informations d'impression ci-dessus peuvent varier selon la configuration de l'utilisateur et sont soumises à des conditions réelles.

### 5.2 Frais {#52-charge}

#### 5.2.1 Soutien-cadre {#521-framework-support}

Le code natif U-Boot ne supporte pas la charge, cependant, RK a mis en œuvre un ensemble de ses propres. La recharge implique de nombreux modules, y compris Display, PMIC, powermeter, charge animation, pwrkey, led, CPU faible puissance hibernation, Timer, etc. Prise en charge du compteur de puissance:

```text
RK809/RK816/RK817/RK818/cw201x.
```

Configurations & #160;:

```text
// Framework
CONFIG_DM_CHARGE_DISPLAY
CONFIG_CHARGE_ANIMATION
CONFIG_DM_FUEL_GAUGE
// Driver
CONFIG_POWER_FG_CW201X
CONFIG_POWER_FG_RK818
CONFIG_POWER_FG_RK817
CONFIG_POWER_FG_RK816
```

Cadre de charge:

```text
./drivers/power/charge-display-uclass.c
```

Pilote d'animation chargé :

```text
// Responsible for managing the entire charging process, it will get the power level,
charging type, button events, initiate low-power hibernation, and more.
./drivers/power/charge_animation.c
```

Cadre de compteur de puissance:

```text
./drivers/power/fuel_gauge/fuel_gauge_uclass.c
```

pilote de compteurs de puissance:

```text
./drivers/power/fuel_gauge/fg_rk818.c
./drivers/power/fuel_gauge/fg_rk817.c   // rk809 re-use
./drivers/power/fuel_gauge/fg_rk816.c
......
```

Processus logique :

```text
charge-display-uclass.c
    => charge_animation.c
        => fuel_gauge_uclass.c
            => fg_rkxx.c
```

#### 5.2.2 Photos d'emballage {#522-packaging-pictures}

Les images de recharge sont situées dans le répertoire . /tools/images/ et doivent être emballées dans resource.img pour être affichées par le cadre de recharge. Le resource.img compilé par le noyau n'est pas emballé avec des images de charge par défaut, et doit être emballé séparément dans U-Boot.

```text
$ ls tools/images/
battery_0.bmp  battery_1.bmp  battery_2.bmp  battery_3.bmp  battery_4.bmp  battery_bmp
battery_fail.bmp
```

Commande d'emballage:

```text
./pack_resource.sh <input resource.img> or
./scripts/pack_resource.sh <input resource.img>
```

Informations sur l'emballage:

```text
./pack_resource.sh  /home/cjh/3399/kernel/resource.img

Pack ./tools/images/ & /home/guest/3399/kernel/resource.img to resource.img ...
Unpacking old image(/home/guest/3399/kernel/resource.img):
rk-kernel.dtb logo.bmp logo_kernel.bmp
Pack to resource.img successed!
Packed resources:
rk-kernel.dtb battery_1.bmp battery_2.bmp battery_3.bmp battery_4.bmp battery_bmp
battery_fail.bmp logo.bmp logo_kernel.bmp battery_0.bmp

resource.img is packed ready
```

Après le succès, un resource.img contenant l'image sera généré dans le répertoire racine U-Boot, et le contenu sera confirmé par la commande hd:

```text
hd resource.img | less

00000000  52 53 43 45 00 00 00 00  01 01 01 00 0a 00 00 00  |RSCE............|
00000010  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
......
*
00000400  45 4e 54 52 62 61 74 74  65 72 79 5f 31 2e 62 6d  |ENTRbattery_1.bm| // picture1
00000410  70 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |p...............|
00000420  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00000500  00 00 00 00 4d 00 00 00  9c 18 00 00 00 00 00 00  |....M...........|
00000510  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00000600  45 4e 54 52 62 61 74 74  65 72 79 5f 32 2e 62 6d  |ENTRbattery_2.bm| // picture 2
00000610  70 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |p...............|
00000620  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
......
```

#### 5.2.3 Configuration DTS {#523-dts-configuration}

Numéro de charge DTS:

```text
charge-animation {
    compatible = "rockchip,uboot-charge";
    status = "okay";

    rockchip,uboot-charge-on = <0>;             // Whether to enable U-Boot charging
    rockchip,android-charge-on = <1>;           // Whether to enable Android charging

    rockchip,uboot-exit-charge-level = <5>;     // Minimum power allowed to power on while
U-Boot is charging.
    rockchip,uboot-exit-charge-voltage = <3650>;// Minimum voltage allowed to power on when
U-Boot is charging.
    rockchip,screen-on-voltage = <3400>;        // Minimum voltage allowed to light up the
screen while U-Boot is charging.

    rockchip,uboot-low-power-voltage = <3350>;  // Minimum voltage for forcing U-Boot to
entry into charging mode unconditionally.

    rockchip,system-suspend = <1>;              // Whether to enter trust low-power standby
when the screen goes off ( need to be supported by ATF)
    rockchip,auto-off-screen-interval = <20>;   // Timeout for automatic screen going off,
in seconds, default 15s
    rockchip,auto-wakeup-interval = <10>;       // Automatic wake-up time from hibernation
in seconds. If the value is 0 or no such attribute,
                                                // hibernation automatic wake-up  is
disabled,
                                                // generally used for stress test.
    rockchip,auto-wakeup-screen-invert = <1>;   // Whether or not to light up the screen
when automatic wake-up from hibernation.
};
```

#### 5.2.4 Hibernation du système {#524-system-hibernation}

Appuyez sur Pwrkey : appuyez brièvement sur pwrkey pour activer/éteindre l'écran, lorsque l'écran est éteint, le système entrera en mode basse puissance ;

Appuyez et maintenez pwrkey pour démarrer dans le système. Il y a 2 modes de faible puissance, sélectionnés par rockchip, system-suspend = &lt;VAL&gt; : VAL est 0: mode cpu wfi. Pour le moment, aucun périphérique n'est traité, seul le cpu entre en mode faible puissance; VAL est 1: le mode de suspension du système, exige que le support ATF/OPTEE soit efficace. Un système semblable à un noyau, un système de secours, et tout le SoC en veille. Numéro de version minimum pour ATF/OPEE pour le support U-Boot en mode veille à faible puissance : Veuillez consulter la section Définition de la plate-forme.

#### 5.2.5 Remplacement des images {#525-replacement-of-pictures}

1. Remplacer les images du répertoire . /tools/images/ (en utilisant 8bit ou 24bit bmp), utiliser la commande ls &#124; trier pour s'assurer que les images sont triées de faible puissance à haute puissance, et utiliser le script pack_resource.sh pour emballer les images dans resource.img;

2. Modifier . /drivers/power/charge_animation.c dans la relation image et charge;

```text
/*
 * IF you want to use your own charge images, please:
 *
 * 1. Update the following 'image[]' to point to your own images;
 * 2. You must set the failed image as last one and soc = -1 !!!
 */
static const struct charge_image image[] = {
    { .name = "battery_0.bmp", .soc = 5, .period = 600 },
    { .name = "battery_1.bmp", .soc = 20, .period = 600 },
    { .name = "battery_2.bmp", .soc = 40, .period = 600 },
    { .name = "battery_3.bmp", .soc = 60, .period = 600 },
    { .name = "battery_4.bmp", .soc = 80, .period = 600 },
    { .name = "battery_bmp", .soc = 100, .period = 600 },
    { .name = "battery_fail.bmp", .soc = -1, .period = 1000 },
};

// @name: Name of the picture;
// @soc: Amount of electricity corresponding to the picture;
// @period: Image refresh time (unit: ms);
// Note: The last image must be a fail image and “soc=-1” cannot be changed.  !!
```

#### 5.2.6 Indicateur de charge {#526-charging-indicator}

Dans les produits réels, les utilisateurs ont des exigences de contrôle différentes pour le led, donc le cadre de charge ne prend en charge que 2 leds. Indicateur de charge, indicateur entièrement chargé : Indicateur de charge : Le led sera retourné lorsqu'il y aura un changement de niveau de puissance pendant la charge ; Indicateur complet : Le led ne s'allumera que lorsque la batterie est pleine à 100 % ;

La configuration de deux Led ci-dessus sert uniquement de démo, les utilisateurs doivent modifier le code en fonction de vos propres besoins. Options de configuration & #160;:

```text
CONFIG_LED_CHARGING_NAME
CONFIG_LED_CHARGING_FULL_NAME
```

Ces deux options de configuration sont utilisées pour spécifier l'attribut d'étiquette du led, veuillez vous référer à la section Led.

### 5.3 Horloge {#53-clock}

#### 5.3.1 Soutien-cadre {#531-framework-support}

Le pilote d'horloge utilise le cadre clk-uclass et les interfaces standard. Configuration & #160;:

```text
CONFIG_CLK
```

Code-cadre:

```text
./drivers/clk/clk-uclass.c
```

Code du pilote de la plate-forme:

```text
./drivers/clk/rockchip/...
```

#### 5.3.2 Interface pertinente {#532-relevant-interface}

```text
// Apply Clock
int clk_get_by_index(struct udevice *dev, int index, struct clk *clk);
int clk_get_by_name(struct udevice *dev, const char *name, struct clk *clk);

// Enable/Disable Clock
int clk_enable(struct clk *clk);
int clk_disable(struct clk *clk);

// Configure/acquire frequency
ulong (*get_rate)(struct clk *clk);
ulong (*set_rate)(struct clk *clk, ulong rate);

// Configure/get phase
int (*get_phase)(struct clk *clk);
int (*set_phase)(struct clk *clk, int degrees);
```

#### 5.3.3 Initialisation de l'horloge {#533-clock-initialization}

Il y a un total de trois catégories d'interfaces impliquées dans l'initialisation des horloges, pour le bien de l'introduction ultérieure, ici première liste des informations du noeud cru

```text
cru: clock-controller@ff2b0000 {
    compatible = "rockchip,px30-cru";
    ......
    assigned-clocks =
        <&pmucru PLL_GPLL>, <&pmucru PCLK_PMU_PRE>,
        <&pmucru SCLK_WIFI_PMU>, <&cru ARMCLK>,
        <&cru ACLK_BUS_PRE>, <&cru ACLK_PERI_PRE>,
        <&cru HCLK_BUS_PRE>, <&cru HCLK_PERI_PRE>,
        <&cru PCLK_BUS_PRE>, <&cru SCLK_GPU>;
    assigned-clock-rates =
        <1200000000>, <100000000>,
        <26000000>, <600000000>,
        <200000000>, <200000000>,
        <150000000>, <150000000>,
        <100000000>, <200000000>;
    ......
}
```

Catégorie I, initialisation par défaut de l'horloge de base de la plate-forme : rkclk_init() ** : Chaque sonde de pilote cru de la plate-forme appelle rkclk_init() pour compléter l'initialisation de fréquence pll/cpu/bus, définie dans cru_rkxxx.h . Par exemple, RK3399:

```text
#define APLL_HZ         (600 * MHz)
#define GPLL_HZ         (800 * MHz)
#define CPLL_HZ         (384 * MHz)
#define NPLL_HZ         (600 * MHz)
#define PPLL_HZ         (676 * MHz)
#define PMU_PCLK_HZ     ( 48 * MHz)
#define ACLKM_CORE_HZ   (300 * MHz)
#define ATCLK_CORE_HZ   (300 * MHz)
#define PCLK_DBG_HZ     (100 * MHz)
#define PERIHP_ACLK_HZ  (150 * MHz)
#define PERIHP_HCLK_HZ  ( 75 * MHz)
#define PERIHP_PCLK_HZ  (37500 * KHz)
#define PERILP0_ACLK_HZ (300 * MHz)
#define PERILP0_HCLK_HZ (100 * MHz)
#define PERILP0_PCLK_HZ ( 50 * MHz)
#define PERILP1_HCLK_HZ (100 * MHz)
#define PERILP1_PCLK_HZ ( 50 * MHz)
......
```

Catégorie II, initialisation secondaire de l'horloge de base de la plate-forme : clk_set_defaults()

Chaque sonde de pilote cru de plate-forme peut appeler clk_set_defaults() pour analyser et configurer les fréquences (c.-à-d. reconfigurer les fréquences) spécifiées par des heures assignées/des parents assignés/des vitesses assignées-d'horloge dans le noeud cru, mais pas les fréquences de bras. La fréquence des bras n'est reconfigurée que si set_armclk_rate() est implémenté, voir le booster de fréquence CPU ci-dessous. En plus de cru, les périphériques qui l'exigent peuvent appeler activement clk_set_defaults() dans leurs propres sondes, par exemple vop, gmac. Catégorie III, initialisation de l'horloge pour chaque module: clk_set_rate() La plupart des modules périphériques appellent clk_set_rate() pour configurer leur fréquence

#### 5.3.4 Augmentation de la fréquence des processeurs {#534-cpu-frequency-boost}

Pour le support actuel de boost de fréquence CPU en U-Boot pour chaque plateforme : Veuillez vous référer à la section Définition de la plate-forme.Il est divisé en trois catégories selon les différents mécanismes d'implémentation : Catégorie I : CPU utilisant le processus d'implémentation de boot frequence de boot cpu APLL : Étape 1: Spécifiez la fréquence cible de bras dans les heures assignées du noeud cru. ; Étape 2: Cru conduit la sonde avec un appel à clk_set_defaults() pour obtenir (mais pas configurer) la fréquence cible de bras à partir de l'étape 1 ; Étape 3: Mettre en œuvre set_armclk_rate() , définir la fréquence de cible de bras obtenue à partir de l'étape 2. Certaines plateformes qui en ont besoin sont déjà mises en œuvre par défaut, d'autres plates-formes peuvent se référer à l'implémentation existante pour l'ajouter au besoin, par exemple: arch\arm\mach-rockchip\px30\px30.c .;

```text
int set_armclk_rate(void)
{
    struct px30_clk_priv *priv;
    struct clk clk;
    int ret;

    ret = rockchip_get_clk(&clk.dev);
    if (ret) {
        printf("Failed to get clk dev\n");
        return ret;
    }
    clk.id = ARMCLK;
    priv = dev_get_priv(clk.dev);
    ret = clk_set_rate(&clk, priv->armclk_hz);
    if (ret < 0) {
        printf("Failed to set armclk %lu\n", priv->armclk_hz);
        return ret;
    }
    priv->set_armclk_rate = true;

    return 0;
}
```

Étape 4: Se référer à la table cpu opp (table de fréquence et de tension), ajouter le régulateur-init-microvolt = &lt;...&gt; au nœud du régulateur du bras pour spécifier la tension d'initialisation, assurer la fréquence cible et la tension peuvent correspondre. Catégorie II: CPU utilisant SCMI CLK Par exemple, pour RK356X, le boost-up nécessite l'utilisation de l'interface scmi pour définir les paramètres liés à l'horloge du CPU. Le processus de mise en œuvre de cpu boot boost: Étape 1: Spécifiez la fréquence de cible de bras dans rockchip, clk-init du noeud scmi; Étape 2: Vérifiez que UBOOT a la macro SCMI, CONFIG_CLK_SCMI activé; Étape 3: Implémentez set_armclk_rate() , définissez la fréquence de cible de bras à partir du noeud dts de scmi. Certaines plateformes qui l'exigent l'ont déjà implémenté par défaut, d'autres plates-formes peuvent se référer à l'implémentation existante pour l'ajouter au besoin, par exemple: arch\arm\mach- rockchip\rk3568\rk3568.c ;

```text
#ifdef CONFIG_CLK_SCMI
#include <dm.h>
/*
 * armclk: 1104M:
 *  rockchip,clk-init = <1104000000>,
 *  vdd_cpu : regulator-init-microvolt = <825000>;
 * armclk: 1416M(by default):
 *  rockchip,clk-init = <1416000000>,
 *  vdd_cpu : regulator-init-microvolt = <900000>;
 * armclk: 1608M:
 *  rockchip,clk-init = <1608000000>,
 *  vdd_cpu : regulator-init-microvolt = <975000>;
 */

int set_armclk_rate(void)
{
    struct clk clk;
    u32 *rates = NULL;
    int ret, size, num_rates;

    ret = rockchip_get_scmi_clk(&clk.dev);
    if (ret) {
        printf("Failed to get scmi clk dev\n");
        return ret;
    }

    size = dev_read_size(clk.dev, "rockchip,clk-init");
    if (size < 0)
        return 0;

    num_rates = size / sizeof(u32);
    rates = calloc(num_rates, sizeof(u32));
    if (!rates)
        return -ENOMEM;

    ret = dev_read_u32_array(clk.dev, "rockchip,clk-init",
                 rates, num_rates);
    if (ret) {
        printf("Cannot get rockchip,clk-init reg\n");
        return -EINVAL;
    }
    clk.id = 0;
    ret = clk_set_rate(&clk, rates[clk.id]);
    if (ret < 0) {
        printf("Failed to set armclk\n");
        return ret;
    }
    return 0;
}
#endif
```

Étape 4: Se référer à la table cpu opp (table de fréquence et de tension), et ajouter le régulateur-init-microvolt = &lt;...&gt; au nœud de régulateur du bras pour sépciifier la tension ini, assurer la fréquence cible et la tension peuvent correspondre. SCMI : Veuillez consulter la section CH17-Annexe. Catégorie III : CPU utilisant SCMI CLK La différence avec la catégorie II est que vous devez seulement effectuer l'étape 4. la fréquence cpu sera automatiquement augmentée en fonction de la tension.

#### 5.3.5 Arbre d'horloge {#535-clock-tree}

Le cadre U-Boot ne fournit pas de gestion de l'arborescence des horloges, et les plateformes ont ajouté soc_clk_dump() pour une impression simple des informations d'horloge.

Exemple :

```text
CLK: (sync kernel. arm: enter 1200000 KHz, init 1200000 KHz, kernel 800000 KHz)
  apll 800000 KHz
  dpll 392000 KHz
  cpll 1000000 KHz
  gpll 1188000 KHz
  npll 24000 KHz
  ppll 100000 KHz
  hsclk_bus 297000 KHz
  msclk_bus 198000 KHz
  lsclk_bus 99000 KHz
  msclk_peri 198000 KHz
  lsclk_peri 99000 KHz
```

La signification de la première ligne imprimée : noyau de synchronisation : Le pilote cru est configuré avec clk_set_defaults() pour chacune des fréquences de bus spécifiées dans le nœud cru du noyau (sauf pour la fréquence ARM); sinon, il est affiché comme uboot de synchronisation;

entre 1200000 KHz : Fréquence de bras à laquelle le chargeur précédent entre en U-Boot; init 1200000 KHz : Fréquence d'initialisation du bras U-Boot telle que définie par APLL_HZ; noyau 800000 KHz : Mise en œuvre set_armclk_rate() et réglage de la fréquence de bras spécifiée par des aiguilles d'une montre dans le nœud cru du noyau; sinon affiche: =kernel 0N/A=;

### 5.4 Crypto {#54-crypto}

Le module Crypto est principalement utilisé pour implémenter des algorithmes de cryptage et de hachage au niveau du matériel et est actuellement disponible en versions IP v1 et v2

#### 5.4.1 Soutien-cadre {#541-framework-support}

U-Boot n'a pas de support de cadre crypto par défaut, RK a implémenté un ensemble par lui-même. Configuration & #160;:

```text
CONFIG_DM_CRYPTO
// choose either one of the below two options, the defconfig of each platform has enabled
the corresponding configuration by default.
CONFIG_ROCKCHIP_CRYPTO_V1
CONFIG_ROCKCHIP_CRYPTO_V2
```

Code-cadre:

```text
./drivers/crypto/crypto-uclass.c
./cmd/crypto.c
```

Code du pilote:

```text
// crypto v1:
./drivers/crypto/rockchip/crypto_v1.c

// crytpo v2:
./drivers/crypto/rockchip/crypto_v2.c
./drivers/crypto/rockchip/crypto_v2_pka.c
./drivers/crypto/rockchip/crypto_v2_util.c
```

#### 5.4.2 Interface pertinente {#542-relevant-interface}

```text
// Get crypto:
struct udevice *crypto_get_device(u32 capability);
// SHA interface:
int crypto_sha_init(struct udevice *dev, sha_context *ctx);
int crypto_sha_update(struct udevice *dev, u32 *input, u32 len);
int crypto_sha_final(struct udevice *dev, sha_context *ctx, u8 *output);
int crypto_sha_csum(struct udevice *dev, sha_context *ctx,
            char *input, u32 input_len, u8 *output);
// RSA interface:
int crypto_rsa_verify(struct udevice *dev, rsa_key *ctx, u8 *sign, u8 *output);
```

Pour l'utilisation de l'interface, veuillez vous référer à : ./cmd/crypto.c ; Différence sur l'utilisation de SHA entre v1 et v2 : v1 exige que crypto_sha_init() attribue d'abord la longueur totale des données à calculer à ctx-&gt;longueur , alors que v2 ne le fait pas ;

#### 5.4.3 Configuration DTS {#543-dts-configuration}

Les nœuds crypto doivent être définis en U-Boot dts, la raison principale : Les dts du noyau des anciens SDK pour chaque plate-forme n'ont pas de nœuds crypto, donc vous devez considérer la compatibilité avec les anciens SDK. Le démarrage sécurisé de U-Boot utilisera crypto, il est donc plus sûr et plus raisonnable pour U-Boot de contrôler le crypto lui-même;

1. configuration crypto v1 (RK3399 en exemple):

```text
crypto: crypto@ff8b0000 {
    u-boot,dm-pre-reloc;

    compatible = "rockchip,rk3399-crypto";
    reg = <0x0 0xff8b0000 0x0 0x10000>;
    clock-names = "sclk_crypto0", "sclk_crypto1";
    clocks = <&cru SCLK_CRYPTO0>, <&cru SCLK_CRYPTO1>; // No need to specify frequency,
default 100M
    status = "disabled";
};
```

2. configuration crypto v2 (px30 par exemple):

```text
crypto: crypto@ff0b0000 {
    u-boot,dm-pre-reloc;

    compatible = "rockchip,px30-crypto";
    reg = <0x0 0xff0b0000 0x0 0x4000>;
    clock-names = "sclk_crypto", "apkclk_crypto";
    clocks = <&cru SCLK_CRYPTO>, <&cru SCLK_CRYPTO_APK>;
    clock-frequency = <200000000>, <300000000>; // Generally need to specify the frequency
    status = "disabled";
};
```

La différence entre les configurations de crypto v1 et v2 dts réside dans la spécification de fréquence clk.

### 5.5 Affichage {#55-display}

#### 5.5.1 Soutien-cadre {#551-framework-support}

RK U-Boot prend actuellement en charge les interfaces d'affichage suivantes: RGB, LVDS, EDP, MIPI, HDMI, CVBS, DP, etc. Les images de logo affichées par U-Boot sont tirées du répertoire racine du noyau, logo.bmp et logo_kernel.bmp, qui sont emballés dans resource.img. :Requirements for images. BI_RGB 8bpp/16bpp/24bpp/32bpp et BI_RLE4/BI_RLE8 formats BMP images; RK312X/PX30/RK3308/RV1126/RV1106 et d'autres puces basées sur l'architecture VOP LITE ne supportent pas la fonction miroir dans le design. Si le logo affiché a un problème de miroir dans la direction X/Y, veuillez utiliser photoshop ou ffmpeg et d'autres outils pour traiter l'image BMP à l'avance à l'effet prévu. Configuration & #160;:

```text
CONFIG_DM_VIDEO
CONFIG_DISPLAY
CONFIG_DRM_ROCKCHIP
CONFIG_DRM_ROCKCHIP_PANEL
CONFIG_DRM_ROCKCHIP_DW_HDMI
CONFIG_DRM_ROCKCHIP_DW_HDMI_QP
CONFIG_DRM_ROCKCHIP_INNO_HDMI
CONFIG_ROCKCHIP_INNO_HDMI_PHY
CONFIG_DRM_ROCKCHIP_INNO_MIPI_PHY
CONFIG_DRM_ROCKCHIP_INNO_VIDEO_PHY
CONFIG_DRM_ROCKCHIP_INNO_VIDEO_COMBO_PHY
CONFIG_DRM_ROCKCHIP_DW_MIPI_DSI
CONFIG_DRM_ROCKCHIP_DW_MIPI_DSI2
CONFIG_DRM_ROCKCHIP_DW_DP
CONFIG_DRM_ROCKCHIP_ANALOGIX_DP
CONFIG_DRM_ROCKCHIP_LVDS
CONFIG_DRM_ROCKCHIP_RGB
CONFIG_DRM_ROCKCHIP_RK618
CONFIG_DRM_ROCKCHIP_RK628
CONFIG_DRM_ROCKCHIP_SAMSUNG_MIPI_DCPHY
CONFIG_PHY_ROCKCHIP_SAMSUNG_HDPTX_HDMI
CONFIG_ROCKCHIP_DRM_TVE
CONFIG_SII902X
```

Code-cadre:

```text
drivers/video/drm/rockchip_display.c
drivers/video/drm/rockchip_display.h
drivers/video/drm/rockchip_crtc.c
drivers/video/drm/rockchip_crtc.h
drivers/video/drm/rockchip_connector.c
drivers/video/drm/rockchip_connector.h
drivers/video/drm/rockchip_bridge.c
drivers/video/drm/rockchip_bridge.h
drivers/video/drm/rockchip_panel.c
drivers/video/drm/rockchip_panel.h
drivers/video/drm/rockchip_phy.c
drivers/video/drm/rockchip_phy.h
```

Fichier du pilote & #160;:

```text
vop:
  drivers/video/drm/rockchip_vop.c
  drivers/video/drm/rockchip_vop.h
  drivers/video/drm/rockchip_vop_reg.c
  drivers/video/drm/rockchip_vop_reg.h
  drivers/video/drm/rockchip_vop2.c

rgb:
  drivers/video/drm/rockchip_rgb.c
  drivers/video/drm/rockchip_rgb.h

lvds:
  drivers/video/drm/rockchip_lvds.c
  drivers/video/drm/rockchip_lvds.h

mipi:
  drivers/video/drm/drm_mipi_dsi.c
  drivers/video/drm/dw_mipi_dsi.c
  drivers/video/drm/dw_mipi_dsi2.c

edp:
  drivers/video/drm/rockchip_analogix_dp.c
  drivers/video/drm/rockchip_analogix_dp.h
  drivers/video/drm/rockchip_analogix_dp_reg.c
  drivers/video/drm/rockchip_analogix_dp_reg.h

hdmi:
  drivers/video/drm/dw_hdmi.c
  drivers/video/drm/dw_hdmi.h
  drivers/video/drm/rockchip_dw_hdmi.c
  drivers/video/drm/rockchip_dw_hdmi.h
  drivers/video/drm/dw_hdmi_qp.c
  drivers/video/drm/dw_hdmi_qp.h
  drivers/video/drm/rockchip_dw_hdmi_qp.c
  drivers/video/drm/rockchip_dw_hdmi_qp.h

cvbs:
  drivers/video/drm/rockchip_tve.c
  drivers/video/drm/rockchip_tve.h

dp:
  drivers/video/drm/dw-dp.c

bridge:
  drivers/video/drm/rk618.c
  drivers/video/drm/rk618.h
  drivers/video/drm/rk618_lvds.c
  drivers/video/drm/rk618_lvds.c
  drivers/video/drm/rk628/
  drivers/video/drm/sii902x.c
```

#### 5.5.2 Interface pertinente {#552-relevant-interface}

```text
// Display U-Boot logo and kernel logo:
void rockchip_show_logo(void);

// Display bmp images, currently mainly used for charging image display:
void rockchip_show_bmp(const char *bmp);

// Passes some variables from U-Boot to the kernel via dtb.
// Including kernel logo size, address, format, bcsh/csc configuration, crtc output scan
timing and overscan configuration, etc.
void rockchip_display_fixup(void *blob);
```

#### 5.5.3 Configuration DTS {#553-dts-configuration}

```text
reserved-memory {
    #address-cells = <2>;
    #size-cells = <2>;
    ranges;

    drm_logo: drm-logo@00000000 {
        compatible = "rockchip,drm-logo";
        // Reserve buffer for kernel logo storage, the exact address and size will be
modified in U-Boot
        reg = <0x0 0x0 0x0 0x0>;
    };
};

&route-edp {
    status = "okay";                      // Enable U-Boot logo display function
    logo,uboot = "logo.bmp";              // Specify the image to display for the U-Boot
logo
    logo,kernel = "logo_kernel.bmp";      // Specify the image to display for the kernel
logo
    logo,mode = "center";                 // center: center display, fullscreen: fullscreen
display
    logo,rotate = <90>;                   // Rotation angle: 90/180/270
    charge_logo,mode = "center";          // center: center display, fullscreen: fullscreen
display
    connect = <&vopb_out_edp>;            // Determine the display path, vopb->edp-
>panelDetermine the display path, vopb->edp->panel
};

&edp {
    status = "okay"; //  enable edp
};

&vopb {
    status = "okay"; // enable vopb
};

&panel {
    "simple-panel";
    ...
    status = "okay";

    disp_timings: display-timings {
        native-mode = <&timing0>;
        timing0: timing0 {
            ...
        };
    };
};
```

#### 5.5.4 Défaconfig {#554-defconfig}

Actuellement, sauf pour certaines plateformes qui ont des exigences pour la vitesse de démarrage ou la petite mémoire, U-Boot defconfig supporte déjà l'affichage par défaut, tant que les informations pertinentes sont configurées en dts. RK3308/RV1103/RV1106 et d'autres plateformes ne prennent pas en charge l'affichage par défaut pour certaines raisons telles que la vitesse de démarrage, et les modifications suivantes doivent être ajoutées à débfig :

```text
--- a/configs/evb-rk3308_defconfig
+++ b/configs/evb-rk3308_defconfig
@@ -4,7 +4,6 @@ CONFIG_SYS_MALLOC_F_LEN=0x2000
CONFIG_ROCKCHIP_RK3308=y
CONFIG_ROCKCHIP_SPL_RESERVE_IRAM=0x0
CONFIG_RKIMG_BOOTLOADER=y
-# CONFIG_USING_KERNEL_DTB is not set
CONFIG_TARGET_EVB_RK3308=y
CONFIG_DEFAULT_DEVICE_TREE="rk3308-evb"
CONFIG_DEBUG_UART=y
@@ -55,6 +54,11 @@ CONFIG_USB_GADGET_DOWNLOAD=y
CONFIG_G_DNL_MANUFACTURER="Rockchip"
CONFIG_G_DNL_VENDOR_NUM=0x2207
CONFIG_G_DNL_PRODUCT_NUM=0x330d
+CONFIG_DM_VIDEO=y
+CONFIG_DISPLAY=y
+CONFIG_DRM_ROCKCHIP=y
+CONFIG_DRM_ROCKCHIP_RGB=y
+CONFIG_LCD=y
CONFIG_USE_TINY_PRINTF=y
CONFIG_SPL_TINY_MEMSET=y
CONFIG_ERRNO_STR=y
```

Ou activez la configuration correspondante de .config :

```text
// rk3308
make rk3308_defconfig rk3308-display.config
// rv1103/rv1106
make rv1106_defconfig rv1106-display.config
```

Note sur la configuration defconfig en amont maintient un ensemble de pilotes d'affichage Rockchip U-Boot, qui supporte actuellement les plateformes RK3288 et RK3399.

```text
./drivers/video/rockchip/
```

Pour utiliser ce pilote, vous pouvez activer CONFIG_VIDEO_ROCKCHIP et désactiver CONFIG_DRM_ROCKCHIP, qui présente certains avantages par rapport au pilote d'affichage que nous utilisons actuellement pour le SDK : Les plateformes et les interfaces d'affichage supportées sont plus complètes ; HDMI, DP et autres interfaces d'affichage peuvent afficher la résolution spécifiée, l'effet de surscan, l'effet d'affichage, l'effet de réglage, etc. selon les paramètres de l'utilisateur ; Le logo U-Boot peut être facilement transféré au logo du noyau jusqu'à ce que le système démarre.

#### 5.5.5 Partition LOGO {#555-logo-partition}

Les utilisateurs qui ont besoin de mettre à jour dynamiquement le LOGO (en général, lancer la mise à jour à la couche d'application) peuvent le faire via une partition LOGO séparée. Étapes opérationnelles : Ajouter une partition LOGO séparée à la table de partition Les utilisateurs peuvent mettre à jour dynamiquement les images de la partition logo d'une certaine manière en fonction de leurs besoins. Lors de la mise à jour, les utilisateurs peuvent mettre à jour directement l'image originale sur la partition logo sans aucun emballage. Lorsque l'image de la partition du logo est invalide, l'image par défaut dans le fichier ressource est toujours utilisée. Soutien à la partition LOGO :

Si le code contient uniquement le commit suivant, la partition de logo ne prend en charge que 1 image et ne peut remplacer que le logo.bmp par défaut :

```text
1d30bcc rockchip: resource: support parse "logo" partition picture
```

Si le code contient le commit suivant, la partition du logo supporte 2 images : image 1 est utilisé pour remplacer logo.bmp, et l'image 2 est utilisée pour remplacer logo_kernel.bmp. Les deux images sont placées à côté les unes des autres, avec un alignement de 512 octets entre les images, et la commande n'est pas remplaçable

```text
commit 07f987d8d495380787203e2bc2accd44100e6051
Author: Joseph Chen <chenjh@rock-chips.com>
Date:   Sun Dec 8 18:00:37 2019 +0800

    rockchip: resource: support parse logo_kernel.bmp from logo partition

    "logo" partition layout, not change order:

    |----------------------| 0x00
    | raw logo.bmp         |
    |----------------------| N*512-byte aligned
    | raw logo_kernel.bmp  |
    |----------------------|

    N: the sector count of logo.bmp

    Signed-off-by: Joseph Chen <chenjh@rock-chips.com>
    Change-Id: I2deba013d3963c99664c5bfd69693835a46ba48f
```

En supposant que les images sont logo.bmp et logo_kernel.bmp. Commande de paquet logo.img :

```text
cat logo.bmp > logo.img && truncate -s %512 logo.img && cat logo_kernel.bmp >> logo.img
```

Il suffit de télécharger le logo.img généré sur la partition du logo et vous verrez -Logo:-imprimé après le démarrage:

```text
U-Boot 2017.09-g042c01531e-210512-dirty #cjh (May 14 2021 - 11:25:03 +0800)

Model: Rockchip RK3568 Evaluation Board
PreSerial: 2, raw, 0xfe660000
DRAM:  2 GiB
Sysmem: init
Relocation Offset: 7d34f000, fdt: 7b9f8758
Using default environment

dwmmc@fe2b0000: 1, dwmmc@fe2c0000: 2, sdhci@fe310000: 0
Bootdev(atags): mmc 0
MMC0: HS200, 200Mhz
PartType: EFI
boot mode: normal
FIT: No fdt blob
Android 11.0, Build 2021.4, v2
Found DTB in boot part
// The following printout indicates that the image in the logo.img partition was recognized correctly.
LOGO: logo.bmp
LOGO: logo_kernel.bmp
DTB: rk-kernel.dtb
HASH(c): OK
......
```

#### 5.5.6 Analyse des problèmes communs {#556-analysis-of-common-problems}

Q1 : Si vous voulez l'affichage miroir par défaut dans la direction X/Y, y a-t-il un moyen ? A1 : L'affichage miroir par défaut dans la direction Y n'est pas pris en charge. L'affichage miroir par défaut dans la direction X n'est pas pris en charge pour la plateforme d'architecture VOP LITE, mais pour les plateformes d'architecture VOP2 telles que RK3568 et RK3588, vous pouvez vous assurer que la direction X est reflétée depuis U-Boot dans la configuration suivante:

```text
&vp1 {
    xmirror-enable;
};
```

Q2: Peut-il prendre en charge les images de logo BMP avec une résolution 4K? A2: Oui, mais le déficonfig de chaque plateforme ne peut pas supporter l'affichage normal des images du logo 4K. Les modifications suivantes doivent être ajoutées (en prenant la plate-forme rk3576 comme exemple):

```text
diff --git a/drivers/video/drm/rockchip_display.c b/drivers/video/drm/rockchip_display.c
index b1773ba6942..d1606db1ba5 100644
--- a/drivers/video/drm/rockchip_display.c
+++ b/drivers/video/drm/rockchip_display.c
@@ -52,7 +52,7 @@
 #define RK_BLK_SIZE 512
 #define BMP_PROCESSED_FLAG 8399
 #define BYTES_PER_PIXEL sizeof(uint32_t)
-#define MAX_IMAGE_BYTES (8 * 1024 * 1024)
+#define MAX_IMAGE_BYTES (32 * 1024 * 1024)

 DECLARE_GLOBAL_DATA_PTR;
 static LIST_HEAD(rockchip_display_list);
diff --git a/include/configs/rk3576_common.h b/include/configs/rk3576_common.h
index 16abba314c5..b4a8ec3b898 100644
--- a/include/configs/rk3576_common.h
+++ b/include/configs/rk3576_common.h
@@ -22,7 +22,7 @@
 #endif
 #define CONFIG_SPL_LOAD_FIT_ADDRESS    0x42000000

-#define CONFIG_SYS_MALLOC_LEN          (32 << 20)
+#define CONFIG_SYS_MALLOC_LEN          (32 << 21)
 #define CONFIG_SYS_CBSIZE              1024
#ifdef CONFIG_SUPPORT_USBPLUG
```

Et vous devez changer l'élément de configuration CONFIG_DRM_MEM_RESERVED_SIZE_MBYTES en 64 MB. En raison de l'utilisation de la mémoire et de la configuration par défaut de la table de partition, il n'est pas recommandé d'utiliser des images de logo BMP trop grandes, donc MAX_IMAGE_BYTES est limité à 8 MB. Si la taille dépasse cette valeur, il est recommandé d'utiliser les images BMP au format BI_RLE4/BI_RLE8. La taille d'image commune de 4K BI_RGB 24bpp BMP est d'environ 24 MB. La taille par défaut du tas de malloc de chaque plate-forme est généralement 32 MB, ce qui fera que les fonctions liées au décodeur BMP ne pourront pas appliquer pour la mémoire. Afin de garantir un passage en douceur de l'affichage U-Boot à l'affichage du logo Kernel, les deux images de logo sont généralement de la même résolution et format, de sorte que la taille de la zone mémoire réservée à la fonction d'affichage du logo (déterminée par CONFIG_DRM_MEM_RESERVED_SIZE_MBYTES, 32 MB par défaut) ne suffit pas.

### 5.6 Dvfs {#56-dvfs}

Le DVFS dans ce chapitre est différent du noyau, qui est un mécanisme de régulation dynamique de la fréquence et de la tension spécialisé pour les copeaux de température larges.

#### 5.6.1 Stratégie à grande échelle en matière de température {#561-wide-temperature-strategy}

Le cadre U-Boot ne supporte pas DVFS, afin de supporter la fonction de température large pour certains puces, RK a mis en place un ensemble de pilotes de température large DVFS pour ajuster la tension de fréquence cpu/dmc en fonction de la température de la puce. Cependant, contrairement au pilote DVFS du noyau, ce pilote à grande température n'exerce la commande que lorsque les seuils de température max/faible sont déclenchés. Stratégie de température étendue:

1. Le pilote à grande température est utilisé pour régler la tension de fréquence de cpu/dmc, la stratégie de contrôle peut être efficace pour cpu et dmc, ou seulement un d'entre eux, déterminé par la configuration dts; la stratégie de contrôle est la même pour cpu et dmc

2. Le pilote à grande température analyse le point de -trip-0- de la table, du régulateur, de l'horloge et de la zone thermique de la ligne cpu/dmc pour obtenir des informations sur la plage de tension de fréquence, les seuils de température max/bas et la tension maximale autorisée;

3. Si la puce à roche, basse température = &lt;...&gt; ou la puce à roche, haute température = &lt;...&gt; est spécifié dans la table de opp du cpu/dmc, la cpu/dmc ne pourra pas l'utiliser. &gt; ou puce à roche, haute température = &lt;... &gt;, ou cpu/dmc fait référence à un nœud de déplacement dans la zone thermique, puis la politique de contrôle à grande température de cpu/dmc prendra effet;

4. Caractéristiques clés : puce de roche, basse température : seuil de température minimal, appelé TEMP_min ci-dessous; puce de roche, haute température et zone thermique : seuil de température maximal, appelé TEMP_max ci-dessous (si les deux sont valides, ils seront comparés à la température actuelle, stratégiquement); puce de roche, tension maximale : La tension maximale admissible de réglage est indiquée par V_max ci-dessous;

5. Traitement par seuil:

Si la température est supérieure à TEMP_max, réduisez la fréquence et la tension au rapport le plus bas; Si la température est inférieure à TEMP_min, le boost par défaut est de 50mv. Si la tension augmente de 50mv et que la tension dépasse V_max, la tension est réglée sur V_max tout en réduisant la fréquence de 2 rapports;

6. La stratégie de température actuelle est appliquée à 2 points : Après initialisation des cadres régulateur et clk, le pilote à grande température est initialisé et la politique de température à grande échelle est exécutée une fois, ce qui est appelé dans board_init() dans le fichier board.c ; Pendant la phase de prédémarrage (c.-à-d. avant le chargement du firmware), la politique de température à grande échelle sera exécutée une fois de plus: si l'attribut tel que -repeat , a été spécifié dans le nœud dts (voir ci-dessous), et la température de la puce n'est toujours pas à l'intérieur du seuil de température après exécution de la politique de température à grande échelle actuelle, le système arrêtera le démarrage et la politique de température à grande échelle sera exécutée en continu jusqu'à ce que la température de la puce soit de nouveau à l'intérieur du seuil de température avant de continuer à démarrer le système. S'il n'y a pas d'attribut tel que -repeat, alors le système démarre directement après l'exécution de la politique actuelle à grande température, généralement, l'attribut répétitif n'est pas nécessaire actuellement.

#### 5.6.2 Soutien-cadre {#562-framework-support}

Code-cadre:

```text
./drivers/power/dvfs/dvfs-uclass.c
./include/dvfs.h
./cmd/dvfs.c
```

Code du pilote:

```text
./drivers/power/dvfs/rockchip_wtemp_dvfs.c
```

#### 5.6.3 Interface pertinente {#563-relevant-interface}

```text
// Execute the dvfs policy once
int dvfs_apply(struct udevice *dev);

// If the repeat attribute is specified, the dvfs policy will be executed repeated when the
temperature is not within the threshold range
int dvfs_repeat_apply(struct udevice *dev);
```

#### 5.6.4 Activer une température étendue {#564-enable-wide-temperature}

1. Activer la configuration & #160;:

```text
CONFIG_DM_DVFS=y
CONFIG_ROCKCHIP_WTEMP_DVFS=y

CONFIG_DM_THERMAL=y
CONFIG_ROCKCHIP_THERMAL=y
CONFIG_USING_KERNEL_DTB=y
```

2. Spécifier CONFIG_PREBOOT:

```text
#ifdef CONFIG_DM_DVFS
#define CONFIG_PREBOOT  "dvfs repeat"
#else
#define CONFIG_PREBOOT
#endif
```

3. dts du noyau configurent les nœuds à grande température:

```text
uboot-wide-temperature {
    compatible = "rockchip,uboot-wide-temperature";

    // Optional. Indicates whether to have the wide temperature driver stop booting the
system when the maximum/low temperature threshold of the cpu is triggered during the U-Boot
phase,
    // and to keep executing the wide temperature processing strategy until the chip
temperature returns to within the threshold range before continuing to boot the system
    cpu,low-temp-repeat;
    cpu,high-temp-repeat;

    // Optional. Indicates whether to stop the wide temperature driver from booting the
system when the U-Boot stage triggers the dmc's maximum/low temperature threshold,
    // and to keep enforcing the wide temperature processing strategy until the chip
temperature returns to within the threshold range before continuing to boot the system.
    dmc,low-temp-repeat;
    dmc,high-temp-repeat;

    status = "okay";
};
```

En général, les attributs liés aux répétitions décrits ci-dessus n'ont pas besoin d'être configurés.

#### 5.6.5 Résultats à grande température {#565-wide-temperature-results}

Les éléments suivants seront imprimés lorsque le contrôle de la température de cpu est activé:

```text
// <NULL> indicates that no low temperature threshold is specified
DVFS: cpu: low=<NULL>'c, high=95'c, Vmax=1350000uV, tz_temp=88.0'c, h_repeat=0, l_repeat=0
```

Il y aura un message de réglage lorsque le contrôle de température de cpu déclenchera le seuil de température élevée:

```text
DVFS: 90.352'c
DVFS: cpu(high): 600000000->408000000 Hz, 1050000->950000 uV
```

Il y aura un message de réglage lorsque le contrôle de la température de cpu déclenchera le seuil de basse température:

```text
DVFS: 10.352'c
DVFS: cpu(low): 600000000->600000000 Hz, 1050000->1100000 uV
```

De même, lorsque dmc déclenche les seuils de température élevée et basse, le message ci-dessus sera imprimé avec le préfixe -dmc-.

```text
DVFS: dmc: ......
DVFS: dmc(high): ......
DVFS: dmc(low): ......
```

### 5.7 Efuse/Otp {#57-efuseotp}

#### 5.7.1 Soutien-cadre {#571-framework-support}

Le pilote efuse/otp utilise le cadre misc-uclass.c et les interfaces standard. En général, l'efuse/otp est divisée en une zone sécurisée et non sécurisée, U-Boot donnant accès à une zone non sécurisée et U-Boot SPL offrant un accès à certaines zones de configuration non sécurisée :

```text
CONFIG_MISC
// choose either one of the below two options, the defconfig of each platform has enabled
the corresponding configuration by default.
CONFIG_ROCKCHIP_EFUSE
CONFIG_ROCKCHIP_OTP
```

configuration sécurisée & #160;:

```text
CONFIG_SPL_MISC=y
CONFIG_SPL_ROCKCHIP_SECURE_OTP=y
// Disable maskrom upgrade mode support, only for some platforms.
CONFIG_SPL_OTP_DISABLE_SD=y
CONFIG_SPL_OTP_DISABLE_USB=y
CONFIG_SPL_OTP_DISABLE_UART=y
CONFIG_SPL_OTP_DISABLE_SPI2APB=y
// Revoke rsa pub key hash support, only for some platforms.
CONFIG_SPL_REVOKE_PUB_KEY=y
```

Pour plus d'informations sur la prise en charge de la fonction sécurisée précédente, prenez RV1126B comme exemple.

rv1126b_common.h contient les définitions suivantes:

```text
// Maskrom upgrade mode can be disabled, if contains following definitions.
#define OTP_DISABLE_UPGRADE_ADDR    0x154
#define OTP_DISABLE_USB_VAL     0x3
#define OTP_DISABLE_SD_VAL      0xc
#define OTP_DISABLE_UART_VAL        0x30
#define OTP_DISABLE_SPI2APB_VAL     0xc0
// Support revoke rsa pub key hash, if contains following definitions. By default, you can
revoke only once, please contact RK engineers if you need support revoke more times.
#define OTP_NEXT_RSA_HASH_ADDR      0x1a0
#define OTP_NEXT_RSA_HASH_SIZE      32
#define OTP_RSA_HASH_REVOKE_VAL     0x3
#define OTP_RSA_HASH_REVOKE_ADDR    0x23
#define OTP_RSA_HASH_REVOKE_SIZE    1
```

code-cadre:

```text
./drivers/misc/misc-uclass.c
```

Code du pilote:

```text
// non-secure:
./drivers/misc/rockchip-efuse.c
./drivers/misc/rockchip-otp.c
// secure, take RK3588 as an example:
./drivers/misc/rk3588-secure-otp.S
```

#### 5.7.2 Interface pertinente {#572-relevant-interface}

```text
int misc_read(struct udevice *dev, int offset, void *buf, int size)
int misc_write(struct udevice *dev, int offset, void *buf, int size)
// With readback check
int misc_otp_write_verify(struct udevice *dev, int offset, const uint8_t *write_buf, int
size)
```

#### 5.7.3 Configuration des DTS {#573-dts-configuration}

Prenons rk3308 comme exemple: non sécurisé:

```text
otp: otp@ff210000 {
    compatible = "rockchip,rk3308-otp";
    reg = <0x0 0xff210000 0x0 0x4000>;
};
```

secure: Défini dans u-boot.dtsi et n'est pas recommandé d'être corrigé.

```text
secure_otp: secure_otp@0xff2a8000 {
    compatible = "rockchip,rk3308-secure-otp";
    reg = <0x0 0xff2a8000 0x0 0x4000>;
    secure_conf = <0xff2b0004>;
    mask_addr = <0xff540000>;
};
```

#### 5.7.4 Exemple de rappel {#574-recall-example}

prendre comme exemple le non-sécurité:

```text
char data[10] = {0};
struct udevice *dev;

/* retrieve the device */
ret = uclass_get_device_by_driver(UCLASS_MISC,
                  DM_GET_DRIVER(rockchip_otp), &dev);
if (ret) {
    printf("no misc-device found\n");
    return 0;
}

misc_read(dev, 0x10, &data, 10);
```

exemple sécurisé:

```text
char data[10] = {0};
struct udevice *dev;
int i;

dev = misc_otp_get_device(OTP_S);
if (!dev)
    return -ENODEV;

for (i = 0; i < 10; i++)
    data[i] = i;

// Basic version
misc_otp_write(dev, 0x10, &data, 10);
memset(data, 0, 10);
misc_otp_read(dev, 0x10, &data, 10);
// Optimized version
misc_otp_write_verify(dev, 0x10, &data, 10);
```

#### 5.7.5 Zone ouverte {#575-open-area}

Secure-OTP ouvre seulement une partie de la région pour lire et écrire, veuillez vous référer au document : -Rockchip OTP Development Guide.

### 5.8 Ethernet {#58-ethernet}

#### 5.8.1 Appui au cadre {#581-framework-support}

Code-cadre:

```text
./net/*
./drivers/net/*
./drivers/net/phy/*
```

Code du pilote :

```text
./drivers/net/designware.c
./drivers/net/dwc_eth_qos.c
./drivers/net/gmac_rockchip.c
```

menuconfig configuration: Configuration du pilote Il y a deux ensembles de pilotes Ethernet Rockchip, si vous avez des doutes sur la sélection du pilote, veuillez consulter notre configuration sdk correspondante.

```text
// designware:
CONFIG_DM_ETH=y
CONFIG_ETH_DESIGNWARE=y
CONFIG_GMAC_ROCKCHIP=y
// dwc_eth_qos:
CONFIG_DM_ETH=y
CONFIG_DM_ETH_PHY=y
CONFIG_DWC_ETH_QOS=y
CONFIG_GMAC_ROCKCHIP=y
```

En outre, le pilote dwc_eth_qos doit être configuré avec la mémoire nocache, se référer à RV1126:.

```text
diff --git a/include/configs/rv1126_common.h b/include/configs/rv1126_common.h
index 933917f3f0..9d70795fb8 100644
--- a/include/configs/rv1126_common.h
+++ b/include/configs/rv1126_common.h
@@ -50,6 +50,7 @@
 #define CONFIG_SYS_SDRAM_BASE          0
 #define SDRAM_MAX_SIZE                 0xfd000000

+#define CONFIG_SYS_NONCACHED_MEMORY    (1 << 20)       /* 1 MiB */
 #ifndef CONFIG_SPL_BUILD
```

configuration cmd Configurer manuellement les fonctionnalités requises.

```text
Command line interface  ---> Network commands  --->

[*] bootp, tftpboot
[ ] tftp put
[ ] tftp download and bootm
[ ] tftp download and flash
[ ] tftpsrv
[ ] rarpboot
-*- dhcp
-*- pxe
[ ] nfs
-*- mii
-*- ping
[ ] cdp
[ ] sntp
[ ] dns
[ ] linklocal
[ ] ethsw
```

#### 5.8.2 Interface pertinente {#582-relevant-interface}

Interface d'initialisation de la structure des données

```text
void net_init(void);
int eth_register(struct eth_device *dev);
int phy_init(void);
```

Interface d'enregistrement des périphériques

```text
int eth_register(struct eth_device *dev);
int phy_register(struct phy_driver *drv);
```

Lecture/écriture des données du réseau et lecture/écriture des données

L'envoi et la réception des données U-Boot doivent être appelés activement, aucune méthode d'interruption ou de sondage n'est utilisée, l'implémentation spécifique peut se référer à NetLoop().

```text
int eth_send(void *packet, int length);
int eth_rx(void);

int phy_read(struct phy_device *phydev, int devad, int regnum);
int phy_write(struct phy_device *phydev, int devad, int regnum, u16 val);
```

#### 5.8.3 Configuration des DTS {#583-dts-configuration}

Nœuds DTS, comme les noyaux, Il faut se préoccuper de la configuration des attributs suivants liés au tableau : configuration de l'interface physique (mode physique) broche de phy rreset et temps de réinitialisation (snps, reset-gpio) (snps, reset-delays-us) Direction de sortie de l'horloge pour mcu (clock_in_out) Sélection de la source de l'horloge et réglage de la fréquence (assigné-clock-parents) (assigné-clock-rates) RGMII Delayline, Exigences en matière d'interface RGMII (tx_delay) (rx_delay)

```text
&gmac {
    phy-mode = "rgmii";
    clock_in_out = "input";

    snps,reset-gpio = <&gpio3 RK_PA0 GPIO_ACTIVE_LOW>;
    snps,reset-active-low;
    /* Reset time is 20ms, 100ms for rtl8211f */
    snps,reset-delays-us = <0 20000 100000>;

    assigned-clocks = <&cru CLK_GMAC_SRC>, <&cru CLK_GMAC_TX_RX>, <&cru
CLK_GMAC_ETHERNET_OUT>;
    assigned-clock-parents = <&cru CLK_GMAC_SRC_M1>, <&cru RGMII_MODE_CLK>;
    assigned-clock-rates = <125000000>, <0>, <25000000>;

    pinctrl-names = "default";
    pinctrl-0 = <&rgmiim1_pins &clk_out_ethernetm1_pins>;

    tx_delay = <0x2a>;
    rx_delay = <0x1a>;

    phy-handle = <&phy>;
    status = "okay";
};
```

#### 5.8.4 Exemple d'utilisation {#584-usage-example}

Commandes réseau couramment utilisées : DHCP

```text
Usage:
dhcp [loadAddress] [[hostIPaddr:]bootfilename]
```

Avec cette commande, il n'est pas nécessaire de définir serverip, ipaddr et passerelle. Lorsque dhcp obtient avec succès l'adresse ip du serveur dhcp, il abtiendra le fichier par tftp de l'adresse hostIPaddr. Environnement 100M:

```text
=> dhcp 0x20000000 192.168.0.100:kernel.img
ethernet@ffc40000 Waiting for PHY auto negotiation to complete. done
BOOTP broadcast 1
DHCP client bound to address 192.168.0.106 (2 ms)
Using ethernet@ffc40000 device
TFTP from server 192.168.0.100; our IP address is 192.168.0.106
Filename 'kernel.img'.
Load address: 0x20000000
Loading: #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         ###############################################################
         1.5 MiB/s
done
Bytes transferred = 19054084 (122be04 hex)
```

PING

```text
=> ping 192.168.0.1
ethernet@ffc40000 Waiting for PHY auto negotiation to complete. done
Using ethernet@ffc40000 device
host 192.168.0.1 is alive
```

Environnement TFTP 1000M:

```text
Usage:
tftp [loadAddress] [[hostIPaddr:]bootfilename]
```

Vous pouvez également définir votre propre adresse IP:

```text
=> setenv ipaddr 192.168.1.101
=> setenv serverip 192.168.1.100

=> tftp kernel.img 0x20000000
ethernet@ffc40000 Waiting for PHY auto negotiation to complete. done
Using ethernet@ffc40000 device
TFTP from server 192.168.1.100; our IP address is 192.168.1.101
Filename 'kernel.img'.
Load address: 0x20000000
Loading: #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################
         12.2 MiB/s
done
Bytes transferred = 20275220 (1356014 hex)
```

#### 5.8.5 Dépannage des réseaux {#585-network-troubleshooting}

1. Les environnements réseau sont-ils en difficulté, généralement tracés dans les directions suivantes Le pare-feu sur l'ordinateur n'est-il pas éteint? Si c'est un segment réseau, confirmez si la passerelle est configurée ou non; le serveur TFTP est-il configuré correctement; si la fonction TFTP est désactivée sur certains routeurs.

2. Les problèmes de code, en général, sont tracés dans 3 aspects principaux : Vérifiez que la configuration de pinctrl est correcte ou non. Vérifiez si la force iomux et la force de commande des broches pertinentes est correcte ou non, vous pouvez aussi les jeter dans les registres pertinents et les comparer avec le noyau pour voir s'ils sont cohérents. Dans la plupart des cas, nous ajustons le réseau du noyau avant de régler U- Boot. Vérifiez que la configuration de l'horloge est correcte ou non. La vérification de la configuration des horloges est relativement plus difficile, principalement en vérifiant le rapport de division, la source d'horloge et la direction de l'horloge, la plupart des registres du CRU, il y a aussi quelques puces dont les registres dans le GRF. Vous pouvez aussi jeter les registres pertinents pour les comparer avec le noyau pour voir s'ils sont cohérents. PHY réinitialise la broche. Il détecte principalement si la broche de réinitialisation est configurée correctement et si la forme d'onde de réinitialisation répond aux exigences PHY.

### 5,9 Gpio {#59-gpio}

#### 5.9.1 Appui au cadre {#591-framework-support}

Driver GPIO utilisant le cadre gpio-uclass et les interfaces standard Configurations:

```text
CONFIG_DM_GPIO
CONFIG_ROCKCHIP_GPIO
```

Code-cadre:

```text
./drivers/gpio/gpio-uclass.c
```

Code du pilote:

```text
./drivers/gpio/rk_gpio.c
```

#### 5.9.2 Interface DM {#592-dm-interface}

Interface standard DM. Pour accéder à gpio, l'utilisateur doit passer la structure gpio_desc , le type recommandé.

```text
// Request/Release GPIO
int gpio_request_by_name(struct udevice *dev, const char *list_name,
                         int index, struct gpio_desc *desc, int flags);
int gpio_request_by_name_nodev(ofnode node, const char *list_name, int index,
                               struct gpio_desc *desc, int flags);
int gpio_request_list_by_name(struct udevice *dev, const char *list_name,
                              struct gpio_desc *desc_list, int max_count, int flags);
int gpio_request_list_by_name_nodev(ofnode node, const char *list_name,
                                    struct gpio_desc *desc_list, int max_count,
                                    int flags);
int dm_gpio_free(struct udevice *dev, struct gpio_desc *desc)

// Configure GPIO direction.@flags: GPIOD_IS_OUT (output) and GPIOD_IS_IN (input)
int dm_gpio_set_dir_flags(struct gpio_desc *desc, ulong flags);

// Set/Get GPIO level
int dm_gpio_get_value(const struct gpio_desc *desc)
int dm_gpio_set_value(const struct gpio_desc *desc, int value)
```

Notes : La valeur de retour de dm_gpio_get_value() indique l'état actif, pas un niveau élevé ou faible.

Exemple : gpios = &lt;&amp;gpio2 RK_PD0 GPIO_ACTIVE_LOW&gt;, la valeur de retour est 1 pour un niveau bas et 0 pour un niveau élevé. gpios = &lt;&amp;gpio2 RK_PD0 GPIO_ACTIVE_HIGH&gt;, la valeur de retour est 0 pour un niveau bas et 1 pour un niveau élevé. Il en va de même pour le paramètre dm_gpio_set_value() value1: atcive, 0: inactive.

#### 5.9.3 Interface de l'héritage {#593-legacy-interface}

Type d'interface compatible. Ce type d'interface est principalement compatible avec l'ancienne API U-Boot, l'implémentation interne de la fonction est toujours essentiellement en cours de réalisation dans le cadre DM, mais bouclier externe avec struct gpio_desc . La fonction est disponible, mais du point de vue de la standardisation des codes DM, elle n'est pas recommandée.

```text
int gpio_request(unsigned gpio, const char *label)
int gpio_free(unsigned gpio)
int gpio_direction_input(unsigned gpio)
int gpio_direction_output(unsigned gpio, int value)
int gpio_get_value(unsigned gpio)
int gpio_set_value(unsigned gpio, int value)
```

Le @gpio est calculé sur la base de la règle selon laquelle chaque groupe de GPIOs a 32 broches et chaque banque a 8 broches.

Exemple :

```text
gpio0_a7 = (0 * 32) + (0 * 8) + 7 = 7
gpio1_b6 = (1 * 32) + (1 * 8) + 6 = 46
gpio3_c2 = (3 * 32) + (2 * 8) + 2 = 114
```

@value : La fonction est compatible avec l'interface de type dm_gpio_ ci-dessus.

### 5.10 Interruption {#510-interrupt}

#### 5.10.1 Soutien-cadre {#5101-framework-support}

U-Boot native code n'a pas de cadre d'interruption, RK a implémenté un ensemble de frameworks d'interruptions pour soutenir GICv2/v3, qui sont activés par défaut. Les scénarios nécessitent actuellement un cadre d'interruption : Pwrkey : Lorsque U-Boot est en charge, le CPU entrera dans l'hibernation de faible puissance, et vous devez réveiller le CPU par l'interruption Pwrkey ; Timer : Les interruptions de minuterie sont utilisées dans les cas de charge et de test U-Boot ; Débogue : Activer le débogage CONFIG_ROCKCHIP_DEBUGGER ; Configuration :

```text
CONFIG_IRQ
CONFIG_GICV2
CONFIG_GICV3
```

Code-cadre:

```text
./drivers/irq/irq-gpio-switch.c
./drivers/irq/irq-gpio.c
./drivers/irq/irq-generic.c
./drivers/irq/irq-gic.c
./drivers/irq/virq.c
./include/irq-generic.h
```

#### 5.10.2 Interface liée {#5102-related-interface}

```text
// CPU local interrupt switch
void enable_interrupts(void);
int disable_interrupts(void);

// GPIO converted to Interrupt Number
int gpio_to_irq(struct gpio_desc *gpio);
int phandle_gpio_to_irq(u32 gpio_phandle, u32 pin);
int hard_gpio_to_irq(unsigned gpio);
// Registering/Releasing Interrupt Callbacks
void irq_install_handler(int irq, interrupt_handler_t *handler, void *data);
void irq_free_handler(int irq);

// Enable/disable interrupt
int irq_handler_enable(int irq);
int irq_handler_disable(int irq);

// Interrupt trigger type
int irq_set_irq_type(int irq, unsigned int type);
```

Les périphériques de demande IRQ avec des numéros d'interruption matériels séparés ne nécessitent pas de conversions supplémentaires, p.ex. pwm, minuterie, etc. La pinof du GPIO n'a pas de numéro d'interruption matériel séparé et nécessite une demande de conversion supplémentaire. Il y a trois façons de demander le numéro d'interruption de la broche du GPIO:

1. Structure d'entrée gpio_desc

```text
// This method can dynamically parse the dts configuration, which is more flexible and
commonly used.
int gpio_to_irq(struct gpio_desc *gpio);
```

Exemple :

```text
battery {
    compatible = "battery,rk817";
    ......
    dc_det_gpio = <&gpio2 7 GPIO_ACTIVE_LOW>;
    ......
};
struct gpio_desc dc_det;
int ret, irq;

ret = gpio_request_by_name_nodev(dev_ofnode(dev), "dc_det_gpio", 0,
                                 &dc_det, GPIOD_IS_IN);
// For the sake of simplicity of the example, the return value judgment is omitted.
if (!ret) {
    irq = gpio_to_irq(&dc_det);
    irq_install_handler(irq, ...);
    irq_set_irq_type(irq, IRQ_TYPE_EDGE_FALLING);
    irq_handler_enable(irq);
}
```

2. Entrée de la poignée et de l'épingle

```text
// This method can dynamically parse the dts configuration, which is more flexible and
commonly used.
int phandle_gpio_to_irq(u32 gpio_phandle, u32 pin);
```

Exemple (la broche d'interruption rk817 est GPIO0_A7)

```text
rk817: pmic@20 {
    compatible = "rockchip,rk817";
    reg = <0x20>;
    ......
    interrupt-parent = <&gpio0>;             // "&gpio0": the phandle pointing to the gpio0
node;;
    interrupts = <7 IRQ_TYPE_LEVEL_LOW>;     // "7": pin;
    ......
};
u32 interrupt[2], phandle;
int irq, ret;

phandle = dev_read_u32_default(dev->parent, "interrupt-parent", -1);
if (phandle < 0) {
    printf("failed get 'interrupt-parent', ret=%d\n", phandle);
    return phandle;
}

ret = dev_read_u32_array(dev->parent, "interrupts", interrupt, 2);
if (ret) {
    printf("failed get 'interrupt', ret=%d\n", ret);
    return ret;
}

// For the sake of simplicity of the example, the return value judgment is omitted.
irq = phandle_gpio_to_irq(phandle, interrupt[0]);
irq_install_handler(irq, pwrkey_irq_handler, dev);
irq_set_irq_type(irq, IRQ_TYPE_EDGE_FALLING);
irq_handler_enable(irq);
```

3. force de spécifier gpio

```text
// This method forces the gpio to be specified directly, and the incoming gpio must be
declared by a special macro, which is not flexible enough and is not recommended.
int hard_gpio_to_irq(unsigned gpio);
```

Exemple (la requête GPIO0_A0 est interrompue)

```text
int gpio0_a0, irq;

// For the sake of simplicity of the example, the return value judgment is omitted.
gpio0_a0 = RK_IRQ_GPIO(RK_GPIO0, RK_PA0);
irq = hard_gpio_to_irq(gpio0_a0);
irq_install_handler(irq, ...);
irq_handler_enable(irq);
```

### 5.11 I2C {#511-i2c}

#### 5.11.1 Soutien-cadre {#5111-framework-support}

Le pilote i2c utilise le cadre i2c-uclass et les interfaces standard. Configuration & #160;:

```text
CONFIG_DM_I2C
CONFIG_SYS_I2C_ROCKCHIP
```

Code-cadre:

```text
./drivers/i2c/i2c-uclass.c
```

Code du pilote :

```text
./drivers/i2c/rk_i2c.c
./drivers/i2c/i2c-gpio.c    // gpio emulates i2c communication, which is not used at the
moment
```

#### 5.11.2 Interface pertinente {#5112-relevant-interface}

```text
// i2c read/write
int dm_i2c_read(struct udevice *dev, uint offset, uint8_t *buffer, int len)
int dm_i2c_write(struct udevice *dev, uint offset, const uint8_t *buffer, int len)

// encapsulation of the above interface
int dm_i2c_reg_read(struct udevice *dev, uint offset)
int dm_i2c_reg_write(struct udevice *dev, uint offset, unsigned int val);
```

### 5.12 O-Domain {#512-io-domain}

#### 5.12.1 Soutien-cadre {#5121-framework-support}

Le framework U-Boot n'a pas de prise en charge io-domaine par défaut, mais RK implémente un ensemble par lui-même. Configuration & #160;:

```text
CONFIG_IO_DOMAIN
CONFIG_ROCKCHIP_IO_DOMAIN
```

Code-cadre:

```text
./drivers/power/io-domain/io-domain-uclass.c
```

Conde de pilote:

```text
./drivers/power/io-domain/rockchip-io-domain.c
```

#### 5.12.2 Interface pertinente {#5122-relevant-interface}

```text
void io_domain_init(void)
```

Les utilisateurs n'ont pas besoin d'appeler activement io_domain_init(), il suffit d'activer la configuration ci-dessus et le cadre U-Boot initialisera automatiquement la

### 5.13 Clé {#513-key}

#### 5.13.1 Soutien-cadre {#5131-framework-support}

Le cadre U-Boot ne supporte pas les frappes par défaut, RK implémente un ensemble de frappes par lui-même. Règles de réalisation : Toutes les clés sont spécifiées par le noyau et le DTS de U-Boot. U-Boot n'utilise pas de code dur pour définir les clés ; U-Boot priorise la recherche des clés dans les dts du noyau, puis cherche les clés dans les dts U-Boot si elle ne les trouve pas. Seules les clés de téléchargement sont définies dans les points U-Boot.. Si l'utilisateur veut mettre à jour les définitions de la clé de téléchargement b, il est nécessaire de mettre à jour le noyau et les dts U-Boot. Configuration & #160;:

```text
CONFIG_DM_KEY
CONFIG_RK8XX_PWRKEY
CONFIG_ADC_KEY
CONFIG_GPIO_KEY
CONFIG_RK_KEY
```

Code-cadre:

```text
./include/dt-bindings/input/linux-event-codes.h
./drivers/input/key-uclass.c
./include/key.h
```

Code du pilote :

```text
./drivers/input/rk8xx_pwrkey.c    // Support PMIC pwrkey(RK805/RK809/RK816/RK817)
./drivers/input/rk_key.c          // Support compatible = "rockchip,key"
./drivers/input/gpio_key.c        // Support compatible = "gpio-keys"
./drivers/input/adc_key.c         // Support compatible = "adc-keys"
```

pwrkey est reconnu seulement en mode interruption, le reste des clés gpio sont reconnus en mode scrutin.

#### 5.13.2 Interface pertinente {#5132-relevant-interface}

Interface & #160;:

```text
int key_read(int code)
```

définition du code:

```text
/include/dt-bindings/input/linux-event-codes.h
```

Valeur retournée :

```text
enum key_state {
    KEY_PRESS_NONE,     // Non-complete short press (no key release) or non-complete long
press (not pressed long enough);;
    KEY_PRESS_DOWN,     // One complete short press (press => release);
    KEY_PRESS_LONG_DOWN, // One full long press (can be unreleased);
    KEY_NOT_EXIST,      // key does not exist
};
```

KEY_PRESS_LONG_DOWN Durée par défaut 2000ms, actuellement utilisé uniquement pour la charge U-Boot pwrkey long press event.

```text
#define KEY_LONG_DOWN_MS    2000
```

Exemple :

```text
int ret;

ret = key_read(KEY_VOLUMEUP);
...
```

### 5.14 Led {#514-led}

#### 5.14.1 Soutien-cadre {#5141-framework-support}

Le pilote Led utilise le cadre led-uclass.c et les interfaces standard. Configuration & #160;:

```text
CONFIG_LED_GPIO
```

Code-cadre:

```text
drivers/led/led-uclass // Default Compilation
```

Code du pilote :

```text
drivers/led/led_gpio.c // Support compatible = "gpio-leds"
```

#### 5.14.2 Interface pertinente {#5142-relevant-interface}

```text
// obtain led device
int led_get_by_label(const char *label, struct udevice **devp);
// set/obtain led status
int led_set_state(struct udevice *dev, enum led_state_t state);
enum led_state_t led_get_state(struct udevice *dev);
// Please ignore this, no underlying driver implementation done currently
int led_set_period(struct udevice *dev, int period_ms);
```

#### 5.14.3 Noeud DTS {#5143-dts-node}

led_gpio.c de U-Boot est relativement simple, en n'analyseant que 3 attributs sous le nœud led : gpios : pins de commande led et états actifs ; étiquette : led label ; état par défaut : états par défaut, défini lorsque la sonde est conduite ;

```text
leds {
    compatible = "gpio-leds";
    status = "okay";
    blue-led {
        gpios = <&gpio2 RK_PA1 GPIO_ACTIVE_LOW>;
        label = "battery_full";
        default-state = "off";
    };

    green-led {
        gpios = <&gpio2 RK_PA0 GPIO_ACTIVE_LOW>;
        label = "greenled";
        default-state = "off";
    };

    ......
};
```

### 5.15 Mtd {#515-mtd}

MTD (Mémoire de technologie) c.-à-d. Technologie de mémoire, prend en charge le port parallèle nand, spi nand, spi nor

#### 5.15.1 Soutien-cadre {#5151-framework-support}

```text
CONFIG_MTD=y
CONFIG_CMD_MTD=y
```

#### 5.15.2 Interface pertinente {#5152-relevant-interface}

Les interfaces communes sont énumérées ci-dessous:

```text
struct mtd_info *get_mtd_device_nm(const char *name);
int mtd_read(struct mtd_info *mtd, loff_t from, size_t len, size_t *retlen, u_char *buf);
int mtd_write(struct mtd_info *mtd, loff_t to, size_t len, size_t *retlen, const u_char
*buf);
int mtd_erase(struct mtd_info *mtd, struct erase_info *instr);
int mtd_block_isbad(struct mtd_info *mtd, loff_t ofs);
int mtd_block_markbad(struct mtd_info *mtd, loff_t ofs);
```

#### 5.15.3 Exemple d'utilisation {#5153-usage-example}

spi ni de chargement firmware exemple Prendre le décalage flash 0x400000 octet, 0x800 octets données à l'adresse mémoire 0x4000000 comme exemple:

```text
#include <mtd.h>
#define MTD_SPINOR_NAME     "nor0"

static int mtd_demo(void)
{
    char *mtd_name = MTD_SPINOR_NAME;
    struct mtd_info *mtd;
    size_t retlen, off, size;
    u_char *des_buf;
    int ret;

    mtd = get_mtd_device_nm(mtd_name);
    if (IS_ERR_OR_NULL(mtd)) {
        printf("MTD device %s not found, ret %ld\n",
               mtd_name, PTR_ERR(mtd));
        return CMD_RET_FAILURE;
    }

    des_buf = (u_char *)0x4000000;

    off = 0x4000000;
    size = 0x800;

    ret = mtd_read(mtd, off, size, &retlen, des_buf);
    if (ret || size != retlen) {
        pr_err("mtd read fail, ret=%d retlen=%ld size=%ld\n", ret, retlen, size);
    }

    return ret;
}
```

Nand Exemple de recommandations : Se référer à drivers/mtd/nand/nand_util.c, utilisez l'interface lecture/écriture/effacement avec identification de bloc défectueux. Pour un écriture complète avec une petite quantité de données (habituellement moins de 2KB par power-up), envisager d'utiliser l'interface MTD_BLK liée, car les appels fréquents vers cette interface affecteront la durée de vie du flash.

### 5.16 Mtd_blk {#516-mtd_blk}

RK a conçu la couche de bloc MTD basée sur l'interface MTD, qui prend en charge le port parallèle nand, spi nand, spi nor, et enregistre le périphérique de bloc MTD correspondant pour prendre en charge l'interface de bloc correspondante. Caractéristiques: L'unité est secteur, c.-à-d. 512B Peu importe la quantité de données écrites dans une seule requête écrite, le bloc flash correspondant aux données sera effacé, donc appeler cette interface pour les écritures fragmentaires et fréquentes affectera la durée de vie du flash.

#### 5.16.1 Soutien-cadre {#5161-framework-support}

Configuration U-Boot :

```text
// MTD driver
CONFIG_MTD=y
CONFIG_CMD_MTDPARTS=y
CONFIG_MTD_DEVICE=y

// MTD block device driver
CONFIG_CMD_MTD_BLK=y
CONFIG_MTD_BLK=y

// Other nand device drivers config
......
```

Configuration SPL:

```text
CONFIG_MTD=y
CONFIG_CMD_MTDPARTS=y
CONFIG_MTD_DEVICE=y
CONFIG_SPL_MTD_SUPPORT=y

// Other nand device drivers config
......
```

Code-cadre:

```text
drivers/mtd/mtd-uclass.c
drivers/mtd/mtdcore.c
drivers/mtd/mtd_uboot.c
drivers/mtd/mtd_blk.c
```

Les pilotes sont des pilotes de contrôleur individuels qui connectent des interfaces telles que lire/écrire à la couche MTD.

#### 5.16.2 Interface pertinente {#5162-relevant-interface}

```text
unsigned long blk_dread(struct blk_desc *block_dev, lbaint_t start,
                        lbaint_t blkcnt, void *buffer)
unsigned long blk_dwrite(struct blk_desc *block_dev, lbaint_t start,
                        lbaint_t blkcnt, const void *buffer)
```

### 5.17 Optéopter avec le client {#517-optee-client}

U-Boot appartient à Non-Secure World in ARM TrustZone et exige que le client OPTEE ait accès à des ressources sécurisées.

#### 5.17.1 Soutien-cadre {#5171-framework-support}

Le cadre U-Boot ne supporte pas la fonction client OPEE par défaut, cependant, RK implémente un ensemble par lui-même. Configuration & #160;:

```text
// Enabled all the time
CONFIG_OPTEE_CLIENT

// Used on older platforms, such as RK312x, RK322x, RK3288, RK3228H, RK3368, RK3399
CONFIG_OPTEE_V1
// Used on new platforms, such as RK3326, RK3308
CONFIG_OPTEE_V2
// This configuration must be enabled when RPMB for eMMC is not available, i.e., enable
security partitioning!
CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION
```

Cadres et moteurs:

```text
lib/optee_clientApi/
```

#### 5.17.2 Description du micrologiciel {#5172-firmware-description}

Le trust.img utilisé doit être activé par TA ou il ne pourra pas interagir avec le Client OPTEE.

#### 5.17.3 Description de l'interface {#5173-interface-description}

Le pilote client Optee est dans le répertoire lib/optee_client, pour le client Optee Api, veuillez refe à -TEE_Client_API_Specification-V1.0_c.pdf. L'adresse de téléchargement est : https://globalplatform.org/specs-library/tee-client-api-specification/ Basé sur la fonctionnalité TA intégrée d'Optee, RK encapsule une interface pour utiliser la fonctionnalité TA intégrée dans le client Optee. Le code source de l'interface peut être trouvé dans lib\optee_clientApi\OpteeClientInterface.c , lors de son utilisation, veuillez inclure le fichier d'en-tête include\optee_include\OpteeClientInterface.h`. Veuillez consulter les explications suivantes pour les API.

##### 5.17.3.1 Qualités {#51731-suitability}

Les interfaces suivantes sont disponibles sur chaque plateforme : Veuillez vous référer à la section Définition de la plate-forme.

```text
trusty_base_write_security_data()
trusty_base_read_security_data()
trusty_read_vbootkey_hash()
trusty_write_vbootkey_hash()
trusty_read_vbootkey_enable_flag()
trusty_read_attribute_hash()
trusty_write_attribute_hash()
trusty_write_oem_otp_key()
trusty_oem_otp_key_is_written()
trusty_set_oem_hr_otp_read_lock()
trusty_oem_otp_key_cipher()
trusty_read_oem_ns_otp()
trusty_write_oem_ns_otp()
trusty_write_ta_encryption_key()
trusty_ta_encryption_key_is_written()
trusty_write_oem_encrypt_data()
trusty_oem_encrypt_data_is_written()
trusty_check_security_level_flag()
trusty_write_oem_huk()
```

##### 5.17.3.2 Valeur de retour {#51732-return-value}

Si vous n'avez pas noté autrement, les valeurs de retour pour les API suivantes sont affichées dans la section Codes de retour du document ci-dessus TEE_Client_API_Specification-V1.0_c.pdf .

##### 5.17.3.3 trusty_base_write_security_data {#51733-trusty_base_write_security_data}

```text
uint32_t trusty_base_write_security_data(char *filename,
                        uint32_t filename_size,
                        uint8_t *data,
                        uint32_t data_size)
```

Fonctions U-Boot écrit des données pour sécuriser le stockage. Si c'est un périphérique EMC/UFS, les données sont stockées dans la partition RPMB, tandis que d'autres périphériques comme NAND sont stockés dans la partition de sécurité. Si CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION est défini, il sera stocké de façon fixe dans la partition de sécurité. Paramètre [in] nom de fichier - Nom de fichier [in] filename_size - Longueur du nom de fichier

[in] données - Les données à écrire [in] data_size - Longueur des données

##### 5.17.3.4 trusty_base_read_security_data {#51734-trusty_base_read_security_data}

```text
uint32_t trusty_base_read_security_data(char *filename,
                           uint32_t filename_size,
                           uint8_t *data,
                           uint32_t data_size)
```

Fonctions U-Boot lit les données de stockage sécurisé. Si c'est un appareil EMMC/UFS, les données sont lues à partir de la partition RPMB, tandis que d'autres appareils tels que NAND sont lues à partir de la partition de sécurité. Si CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION est défini, il est fixé à lire depuis la partition de sécurité. Paramètre [in] nom de fichier - Nom de fichier [in] filename_size - Longueur du nom de fichier [in] données - Les données à lire [in] data_size - Longueur des données

##### 5.17.3.5 trusty_read_vbootkey_hash {#51735-trusty_read_vbootkey_hash}

```text
uint32_t trusty_read_vbootkey_hash(uint32_t *buf, uint32_t length);
```

Fonctions Récupère le hachage de la clé publique de démarrage sécurisée de OTP ou eFuse. Explications connexes sur le démarrage Secure, veuillez refe to Rockchip_Developer_Guide_Secure_Boot_Application_Note_EN . Parameter [out] buf - Le tampon de hachage à lire [in] long - Hash long, la longueur spécifique des algorithmes de hachage supportés pour sécuriser les documents de démarrage, l'unité de longueur est en mot (32bits).

##### 5.17.3.6 trusty_write_vbootkey_hash {#51736-trusty_write_vbootkey_hash}

```text
uint32_t trusty_write_vbootkey_hash(uint32_t *buf, uint32_t length);
```

Fonction

Écrivez la valeur de hachage de la clé publique de démarrage sécurisée dans OTP ou eFuse, activez le drapeau de démarrage sécurisé, activez le démarrage sécurisé. Sécurisez la description des démarrages, veuillez consulter le fichier Rockchip_Developer_Guide_Secure_Boot_Application_Note_EN. Paramètre [in] buf - Le tampon de hachage à écrire [in] long - longueur de hachage, la longueur des algorithmes de hachage supportés est basée sur la documentation de démarrage sécurisée, l'unité de longueur est en mot (32bits).

##### 5.17.3.7 trusty_read_vbootkey_enable_flag {#51737-trusty_read_vbootkey_enable_flag}

```text
uint32_t trusty_read_vbootkey_enable_flag(uint8_t *flag);
```

Fonction lire le drapeau indiquant que le démarrage sécurisé est activé ou non. Une explication sécurisée liée au démarrage est disponible dans le fichier Rockchip_Developer_Guide_Secure_Boot_Application_Note_EN. Paramètres [in] flag - 1 Byte, 1 signifie que le démarrage sécurisé est activé, 0 signifie désactivé.

##### 5.17.3.8 trusty_read_attribute_hash {#51738-trusty_read_attribute_hash}

```text
uint32_t trusty_read_attribute_hash(uint32_t *buf, uint32_t length)
```

Fonction U-Boot lit le hachage de atx_permanta_attributes.bin. Ce hachage est utilisé pour vérifier la légalité de atx_personent_attribies.bin. Paramètres [out] buf - Données de Hash [in] longueur - Longueur du hasch

##### 5.17.3.9 trusty_write_attribute_hash {#51739-trusty_write_attribute_hash}

```text
uint32_t trusty_write_attribute_hash(uint32_t *buf, uint32_t length)
```

Fonction U-Boot écrit le hachage de atx_permanta_attributes.bin. Paramètres

[en] buf - Données de Hash [en] longueur - Longueur du hasch

##### 5.17.3.10 trusty_write_oem_otp_key {#517310-trusty_write_oem_otp_key}

```text
uint32_t trusty_write_oem_otp_key(enum RK_OEM_OTP_KEYID key_id,
                                  uint8_t *byte_buf,
                                  uint32_t byte_len);
```

Fonction Écrivez la touche texte clair dans la zone OEM OTP spécifiée. Pour une description des caractéristiques pertinentes du OTP OEM, voir le document Rockchip_Developer_Guide_OTP_CN. Paramètre [in] key_id - le key_id qui sera écrit, support par défaut RK_OEM_OTP_KEY0 - 3 au total 4 touches, pour rv1126/rv1109, le support supplémentaire pour key_id est la touche RK_OEM_OTP_KEY_FW. RK_OEM_OTP_KEY_FW : la clé utilisée par Boot ROM pour décrypter le chargeur, l'interface trusty_oem_otp_key_cipher prend en charge cette clé pour effectuer le chiffrement des données d'affaires et le décryptage ou le décryptage de l'image du noyau. [in] byte_buf - touche texte clair [in] byte_len - Longueur de la clé texte clair, pour RK_OEM_OTP_KEY_FW , byte_len prend en charge 16 seulement, pour les autres clés, byte_len prend en charge 16, 24, 32.

##### 5.17.3.11 trusty_oem_otp_key_is_written {#517311-trusty_oem_otp_key_is_written}

```text
uint32_t trusty_oem_otp_key_is_written(enum RK_OEM_OTP_KEYID key_id, uint8_t *value);
```

Fonction Déterminer si la clé a été écrite dans la zone OEM OTP spécifiée. Pour une description des caractéristiques pertinentes du OTP OEM, voir le document Rockchip_Developer_Guide_OTP_CN. Paramètre [in] key_id - index de la zone de clé à écrire, support par défaut RK_OEM_OTP_KEY0 - 3 au total 4 touches, pour rv1126/rv1109, en plus de la clé de support avec la valeur key_id RK_OEM_OTP_KEY_FW [out] - Détermine si la clé secrète a été écrite, 1 signifie qu'elle a été écrite, 0 signifie qu'elle n'a pas été écrite. Valeur de retour La valeur de retour est significative lorsque la valeur est #define TEEC_SUCCESS 0x00000000 La plate-forme RK3588 déterminera également si la key_id est verrouillée ou non, si la key_id correspondante est verrouillée, alors elle retournera l'erreur #define TEEC_ERROR_ACCESS_DENIED 0xFF0001 .

##### 5.17.3.12 trusty_set_oem_hr_otp_read_lock {#517312-trusty_set_oem_hr_otp_read_lock}

```text
uint32_t trusty_set_oem_hr_otp_read_lock(enum RK_OEM_OTP_KEYID key_id);
```

Fonction Définissez le drapeau de verrouillage de lecture de la région OEM OTP spécifiée, après avoir réussi le réglage, la région est interdite d'écrire des données, et les données existantes dans la région n'est pas lisible par le logiciel CPU, et la clé peut être utilisée via l'interface trusty_oem_otp_key_cipher. Pour une description des caractéristiques pertinentes du OTP OEM, voir le document Rockchip_Developer_Guide_OTP_CN.

Remarque : Lorsque le key_id est réglé sur RK_OEM_OTP_KEY0 ou RK_OEM_OTP_KEY1 ou RK_OEM_OTP_KEY2 , il affectera les attributs des autres zones OTP après la configuration réussie, p.ex. certaines zones OTP deviennent inscriptibles, voir Rockchip_Developer_Guide_OTP_CN documentation Parameter [in] key_id - key_id à définir, Prise en charge RK_OEM_OTP_KEY0 - 3

##### 5.17.3.13 trusty_oem_otp_key_cipher {#517313-trusty_oem_otp_key_cipher}

```text
uint32_t trusty_oem_otp_key_cipher(enum RK_OEM_OTP_KEYID key_id,
                                   rk_cipher_config *config,
                                   uint32_t src_phys_addr,
                                   uint32_t dst_phys_addr,
                                   uint32_t len);
```

Fonction Sélectionnez la clé pour la région OEM OTP pour effectuer un calcul unique. Paramètre [in] key_id - le key_id à utiliser, RK_OEM_OTP_KEY0 - 3 sont supportés par défaut, pour rv1126/rv1109, RK_OEM_OTP_KEY_FW est également supporté. [in] config - Algorithmes, motifs, clés, iv, etc. Prise en charge des algorithmes AES, SM4 Prise en charge des modes BCE/CBC/CTS/CTR/CFB/OFB La longueur de la clé prend en charge 16, 24, 32 Bytes, si elle est rv1109/rv1126 plate-forme, la longueur de la clé ne prend en charge que 16, 32, lorsque la key_id est RK_OEM_OTP_KEY_FW la longueur de la clé ne supporte que 16. [in] src_phys_addr - L'adresse tampon des données à calculer, qui prend en charge la même chose que dst_phys_addr, c'est-à-dire prend en charge le chiffrement et le décryptage en place [out] dst_phys_addr - L'adresse tampon du résultat du calcul, qui prend en charge la même chose que src_phys_addr [in] len - Longueur octet du tampon de données d'entrée et de sortie, nécessaire pour être aligné avec le bloc de l'algorithme utilisé

##### 5.17.3.14 trusty_read_oem_ns_otp {#517314-trusty_read_oem_ns_otp}

```text
uint32_t trusty_read_oem_ns_otp(uint32_t byte_off, uint8_t *byte_buf, uint32_t byte_len)
```

Fonction U-Boot lit les données non protégées de zone OEM à partir d'un OTP sécurisé. Paramètre [in] byte_off - La position décalée de la zone OTP à lire [out] byte_buf - Données OTP retournées [in] byte_len - Longueur à lire

##### 5.17.3.15 trusty_write_oem_ns_otp {#517315-trusty_write_oem_ns_otp}

```text
uint32_t trusty_write_oem_ns_otp(uint32_t byte_off, uint8_t *byte_buf, uint32_t byte_len)
```

Fonction U-Boot écrit des données à la zone OEM non protégée dans un OTP sécurisé. Paramètres [in] byte_off - Position décalée de la zone OTP à écrire [in] byte_buf - Données à écrire à OTP [in] byte_len - Longueur à écrire

##### 5.17.3.16 trusty_write_ta_encryption_key {#517316-trusty_write_ta_encryption_key}

```text
uint32_t trusty_write_ta_encryption_key(uint32_t *buf, uint32_t length)
```

Fonction U-Boot écrit la clé de chiffrement TA. Paramètres [in] buf - Données clés [in] longueur - Longueur des données clés

##### 5.17.3.17 trusty_ta_encryption_key_is_written {#517317-trusty_ta_encryption_key_is_written}

```text
uint32_t trusty_ta_encryption_key_is_written(uint8_t *value)
```

Fonction

U-Boot vérifie si la clé de chiffrement TA a été écrite. Paramètre [out] valeur - 0 non écrit, 1 écrit

##### 5.17.3.18 trusty_write_oem_encrypt_data {#517318-trusty_write_oem_encrypt_data}

```text
uint32_t trusty_write_oem_encrypt_data(uint32_t *buf, uint32_t length)
```

Fonction U-Boot écrit des données privées pour le panneau anticopie. Paramètres [in] buf - Données privées [in] longueur - Longueur des données privées

##### 5.17.3.19 trusty_oem_encrypt_data_is_written {#517319-trusty_oem_encrypt_data_is_written}

```text
uint32_t trusty_oem_encrypt_data_is_written(uint8_t *value)
```

Fonction U-Boot vérifie si des données privées ont été écrites. Paramètre [out] valeur - 0 non écrit, 1 écrit

##### 5.17.3.20 trusty_check_security_level_flag {#517320-trusty_check_security_level_flag}

```text
uint32_t trusty_check_security_level_flag(uint8_t flag)
```

Fonction U-Boot définit les niveaux de sécurité de TEE. Paramètre [in] drapeau - Niveaux de sécurité

##### 5.17.3.21 trusty_write_oem_huk {#517321-trusty_write_oem_huk}

```text
uint32_t trusty_write_oem_huk(uint32_t *buf, uint32_t length)
```

Fonction

U-Boot écrit OEM HUK. Paramètres [in] buf - Données à écrire [in] longueur - Longueur des données

#### 5.17.4 Mémoire partagée {#5174-shared-memory}

Lorsque U-Boot communique avec Optee, les données doivent être mises en mémoire partagée.

Les utilisateurs peuvent demander la mémoire partagée par l'intermédiaire de TEEC_AllocateSharedMemory() , mais il est recommandé de ne pas dépasser 1M, s'il dépasse 1M, il est recommandé de diviser les données pour plusieurs passes, et d'appeler TEEC_ReleaseSharedMemory() pour libérer la mémoire partagée après utilisation.

#### 5.17.5 Commande d ' essai {#5175-test-command}

Objectif: Pour tester la fonction de stockage sécurisée. la ligne de commande U-Boot:

```text
=> mmc testsecurestorage
```

Cette case de test va passer par les fonctions de lecture et d'écriture de stockage sécurisé, testant à la fois le stockage sécurisé de la partition rpmb et de sécurité lorsque le matériel utilise emmc, et seulement le stockage sécurisé de la partition de sécurité lorsque le matériel utilise nand.

#### 5.17.6 Erreurs d'impression courantes {#5176-common-misprints}

Aucun dispositif d'emmc ou de nand n'a été trouvé. Vérifiez si la configuration U-Boot est manquante ou si le matériel est endommagé.

```text
"TEEC: Could not find device"
```

Pas de partition de sécurité trouvée. Lorsque aucun RPMB n'est disponible, vous devez définir la partition de sécurité dans parameter.txt.

```text
"TEEC: Could not find security partition"
```

Cette impression apparaît la première fois qu'une partition de sécurité est utilisée pour un stockage sécurisé ou si les données de la partition de sécurité ont été illégalement altérées.

```text
"TEEC: verify [%d] fail, cleanning ...."
```

Il n'y a pas assez d'espace dans le stockage sécurisé. Veuillez vérifier si les données stockées sont trop importantes ou si une grande quantité de données ont été précédemment stockées, mais non supprimées.

```text
"TEEC: Not enough space available in secure storage !"
```

### 5.18 PCIe {#518-pcie}

#### 5.18.1 Notes pour le développement {#5181-development-notes}

Confirmez à quel stade du démarrage u-boot le PCIe est appliqué et configurez les dts en conséquence:

1. Le NVME, en tant que périphérique de démarrage, doit être initialisé le plus tôt possible, et tout le firmware suivant est dans ce NVME, de sorte que le PCIe ne peut être configuré qu'en utilisant les dts du u-boot

2. Les périphériques qui ne sont pas utilisés comme périphériques de démarrage, tels que ceux qui supportent les cartes réseau, sont autorisés à initialiser plus tard, et puisque le cadre de démarrage u supporte l'utilisation du noyau dtb, utilisez la configuration dans le noyau dtb dans le boot.img

3. En phase de démarrage u, PCIe RC enregistre uniquement la gamme de 32 bits, sans objet pour l'espace de préparation de mem 64bits

#### 5.18.2 Soutien-cadre {#5182-framework-support}

Code-cadre:

```text
./drivers/pci/*
./drivers/phy/*
```

Code du pilote :

```text
drivers/pci/pcie_dw_rockchip.c
drivers/phy/phy-rockchip-snps-pcie3.c
drivers/phy/phy-rockchip-naneng-combphy.c
```

configuration de menuconfig : Configuration du pilote Pour les plateformes actuellement supportées du pilote PCIe Rockchip, veuillez vérifier l'attribut compatible dans le fichier pcie_dw_rockchip.c et si vous avez des doutes sur la sélection du pilote, veuillez consulter notre config sdk correspondant.

```text
CONFIG_DM_REGULATOR_GPIO=y
CONFIG_DM_REGULATOR_FIXED=y
CONFIG_PCI=y
CONFIG_DM_PCI=y
CONFIG_DM_PCI_COMPAT=y
CONFIG_PCI_PNP=y
CONFIG_PCIE_DW_ROCKCHIP=y
CONFIG_PHY_ROCKCHIP_SNPS_PCIE3=y
CONFIG_PHY_ROCKCHIP_NANENG_COMBOPHY=y
CONFIG_PHY=y
CONFIG_CMD_PCI=y
//Add NVMe support
CONFIG_NVME=y
CONFIG_CMD_NVME=y
// Add PCIe to USB support
CONFIG_USB_XHCI_PCI=y
//Add Embedded DTB support, the image size will be bigger after adding Embedded DTB support.
CONFIG_EMBED_KERNEL_DTB_ALWAYS=y
CONFIG_SPL_FIT_IMAGE_KB=2560
```

#### 5.18.3 Configuration des DTS {#5183-dts-configuration}

Chargement des recommandations de sélection du programme : flash + PCIe NVMe solution de stockage double : utiliser PCIe avant de charger le noyau dtb Utilisation du support PCIe dans les scénarios AMP : utiliser PCIe après chargement Embedded dtb Pratique courante : charger le noyau dtb puis utiliser PCIe. Utiliser PCIe avant de charger dtb du noyau Il est recommandé de se référer à la configuration du noeud DTB du noyau pour configurer les nœuds liés uboot dtsi et ajouter l'attribut u-boot,dm-pre-reloc: alimentation phy, peut être désactivé si déjà activé par défaut vcc 3v3 alimentation phy nœuds phy contrôleur Prenez le RK3588 PCIe3x4 comme exemple:

```text
diff --git a/arch/arm/dts/rk3588-u-boot.dtsi b/arch/arm/dts/rk3588-u-boot.dtsi
index 3fe8054aac..a8e2defbad 100644
--- a/arch/arm/dts/rk3588-u-boot.dtsi
+++ b/arch/arm/dts/rk3588-u-boot.dtsi
@@ -22,6 +22,28 @@
                compatible = "rockchip,rk3588-secure-otp";
                reg = <0x0 0xfe3a0000 0x0 0x4000>;
        };
+
+       vcc12v_dcin: vcc12v-dcin {
+               u-boot,dm-pre-reloc;
+               compatible = "regulator-fixed";
+               regulator-name = "vcc12v_dcin";
+               regulator-always-on;
+               regulator-boot-on;
+               regulator-min-microvolt = <12000000>;
+               regulator-max-microvolt = <12000000>;
+       };
+
+       vcc3v3_pcie30: vcc3v3-pcie30 {
+               u-boot,dm-pre-reloc;
+               compatible = "regulator-fixed";
+               regulator-name = "vcc3v3_pcie30";
+               regulator-min-microvolt = <3300000>;
+               regulator-max-microvolt = <3300000>;
+               enable-active-high;
+               gpio = <&gpio3 RK_PC3 GPIO_ACTIVE_HIGH>;
+               startup-delay-us = <5000>;
+               vin-supply = <&vcc12v_dcin>;
+       };
 };

 &firmware {
@@ -117,6 +139,19 @@
        status = "okay";
 };

+&pcie30phy {
+       u-boot,dm-pre-reloc;
+       rockchip,pcie30-phymode = <PHY_MODE_PCIE_AGGREGATION>;
+       status = "okay";
+};
+
+&pcie3x4 {
+       u-boot,dm-pre-reloc;
+       reset-gpios = <&gpio4 RK_PB6 GPIO_ACTIVE_HIGH>;
+       vpcie3v3-supply = <&vcc3v3_pcie30>;
+       status = "okay";
+};
+
 &uart2 {
        u-boot,dm-spl;
        status = "okay";
```

Prenez RK3566 comme exemple:

```text
From b58a47956bbd03de0fcef572fa06cdeea974e2a9 Mon Sep 17 00:00:00 2001
From: Jon Lin <jon.lin@rock-chips.com>
Date: Thu, 9 Mar 2023 15:29:37 +0800
Subject: [PATCH] TEST: uboot: rk3566_evb2_v11: nvme

Change-Id: I87b3786a433691f3c385460fa8636291bce8ed9a
Signed-off-by: Jon Lin <jon.lin@rock-chips.com>
---
 arch/arm/dts/rk3568-u-boot.dtsi | 43 +++++++++++++++++++++++++++++++++
 configs/rk3568_defconfig        | 13 ++++++++++
 2 files changed, 56 insertions(+)

diff --git a/arch/arm/dts/rk3568-u-boot.dtsi b/arch/arm/dts/rk3568-u-boot.dtsi
index a0678e35db..1ab8ea4436 100644
--- a/arch/arm/dts/rk3568-u-boot.dtsi
+++ b/arch/arm/dts/rk3568-u-boot.dtsi
@@ -26,6 +26,27 @@
        cru_rst_addr = <0xfdd20470>;
        u-boot,dm-spl;
    };
+
+   dc_12v: dc-12v {
+       compatible = "regulator-fixed";
+       regulator-name = "dc_12v";
+       regulator-always-on;
+       regulator-boot-on;
+       regulator-min-microvolt = <12000000>;
+       regulator-max-microvolt = <12000000>;
+   };
+
+   vcc3v3_pcie: gpio-regulator {
+       u-boot,dm-pre-reloc;
+       compatible = "regulator-fixed";
+       regulator-name = "vcc3v3_pcie";
+       regulator-min-microvolt = <3300000>;
+       regulator-max-microvolt = <3300000>;
+       enable-active-high;
+       gpio = <&gpio0 RK_PC2 GPIO_ACTIVE_HIGH>;
+       startup-delay-us = <5000>;
+       vin-supply = <&dc_12v>;
+   };
 };

 &psci {
@@ -386,6 +407,28 @@
    status = "okay";
 };

+&pipegrf {
+   u-boot,dm-pre-reloc;
+   status = "okay";
+};
+
+&pipe_phy_grf2 {
+   u-boot,dm-pre-reloc;
+   status = "okay";
+};
+
+&combphy2_psq {
+   u-boot,dm-pre-reloc;
+   status = "okay";
+};
+
+&pcie2x1 {
+   u-boot,dm-pre-reloc;
+   reset-gpios = <&gpio1 RK_PB2 GPIO_ACTIVE_HIGH>;
+   vpcie3v3-supply = <&vcc3v3_pcie>;
+   status = "okay";
+};
+
 &pinctrl {
    u-boot,dm-pre-reloc;
    status = "okay";
```

Utilisation de PCIe après chargement dtb embarqué Le projet u-boot prend en charge le schéma dtb embarqué, qui évite l'impact des modifications de dtb du noyau, y compris les schémas de produits sans support du noyau. Habituellement, la source dtb embarquée est le fichier dtb standard du noyau, et les étapes principales sont les suivantes: Compiler le firmware du noyau, générer le fichier dtb cible U-Boot Activer la configuration dtb embarquée

```text
CONFIG_EMBED_KERNEL_DTB=y
CONFIG_EMBED_KERNEL_DTB_ALWAYS=y
CONFIG_EMBED_KERNEL_DTB_PATH=”./dts/rkTarget Chip-Target Device.dtb“  # for example,
CONFIG_EMBED_KERNEL_DTB_PATH="dts/rk3588-evb1.dtb"
```

Compilez et générez l'image u-boot Recommandation : Pour certains scénarios AMP, où il n'y a pas de PCIe tôt dans l'initialisation et aucun noyau, et afin de compléter le dénombrement PCIe avant que AMP ne soit chargé, le patch suivant peut être utilisé pour énumérer PCIe pendant le processus de démarrage

```text
diff --git a/arch/arm/mach-rockchip/board.c b/arch/arm/mach-rockchip/board.c
index 979598ff7b..87d131e118 100644
--- a/arch/arm/mach-rockchip/board.c
+++ b/arch/arm/mach-rockchip/board.c
@@ -537,6 +537,11 @@ int board_init(void)
        io_domain_init();
 #endif
        set_armclk_rate();
+
+#ifdef CONFIG_PCI
+       pci_init();
+#endif
+
 #ifdef CONFIG_DM_DVFS
        dvfs_init(true);
 #endif
```

Utilisation de PCIe après le chargement du noyau dtb Vous pouvez envisager de réutiliser le noyau DTB directement en plaçant l'appel pertinent dans le démarrage u -du noyau -rK en utilisant la phase DTB du noyau, veuillez vous référer à la configuration PCIe Kernel pour une explication connexe.

#### 5.18.4 Exemple d'utilisation {#5184-usage-example}

Commande commune :

##### 5.18.4.1 CMD PCIe {#51841-pcie-cmd}

```text
## Chapter-5 PCI enumeration, where CFG maps to memory address 0x00000000f0000000
=> pci enum
pcie@fe150000: PCIe Linking... LTSSM is 0x1
pcie@fe150000: PCIe Linking... LTSSM is 0x6
pcie@fe150000: PCIe Linking... LTSSM is 0x4
pcie@fe150000: PCIe Linking... LTSSM is 0x210023
pcie@fe150000: PCIe Link up, LTSSM is 0x230011
pcie@fe150000: PCIE-0: Link up (Gen3-x2, Bus0)
pcie@fe150000: invalid flags type!
pcie@fe150000: Config space: [0x00000000f0000000 - 0x00000000f0100000, size 0x100000]

## Chapter-5 Scanning all devices
=> pci
BusDevFun  VendorId   DeviceId   Device Class       Sub-Class
_____________________________________________________________
00.00.00   0x1d87     0x3588     Bridge device           0x04
01.00.00   0x144d     0xa809     Mass storage controller 0x08

## Chapter-5 Display bus 01 device details
=> pci 01 long
Scanning PCI devices on bus 1

Found PCI device 01.00.00:
  vendor ID =                   0x144d
  device ID =                   0xa809
  command register ID =         0x0006
  status register =             0x0010
  revision ID =                 0x00
  class code =                  0x01 (Mass storage controller)
  sub class code =              0x08
  programming interface =       0x02
  cache line =                  0x08
  latency time =                0x00
  header type =                 0x00
  BIST =                        0x00
  base address 0 =              0xf0300004
  base address 1 =              0x00000000
  base address 2 =              0x00000000
  base address 3 =              0x00000000
  base address 4 =              0x00000000
  base address 5 =              0x00000000
  cardBus CIS pointer =         0x00000000
  sub system vendor ID =        0x144d
  sub system ID =               0xa801
  expansion ROM base address =  0x00000000
  interrupt line =              0xff
  interrupt pin =               0x01
  min Grant =                   0x00
  max Latency =                 0x00
## Chapter-5 display bdf 01.00.00 device bar mapping address, sample code shows bar0 mapping
memory address 0xf0300000, size 0x4000.
=> pci bar 01.00.00
ID   Base                Size                Width  Type
----------------------------------------------------------
 0   0x00000000f0300000  0x0000000000004000  64     MEM

## Chapter-5 Read bdf 01.00.00 device CFG space information
=> pci d.w 01.00.00 0
00000000: 144d a809 0006 0010 0200 0108 0008 0000
00000010: 0004 f030 0000 0000 0000 0000 0000 0000
00000020: 0000 0000 0000 0000 0000 0000 144d a801
00000030: 0000 0000 0040 0000 0000 0000 01ff 0000

## Chapter-5 AER function, used to read the AER register information of the specified
device, with the output format consistent with that of the Linux lspci tool.
=> pci aer 01.00.0
    AER Capability found at offset 0x40
    UESta: DLP-- SDES-- TLP-- FCP-- CmpltTO-- CmpltAbrt-- UnxCmplt-- RxOF-- MalfTLP-- ECRC--
UnsupReq-- ACSViol--
    UEMsk: DLP-- SDES-- TLP-- FCP-- CmpltTO-- CmpltAbrt-- UnxCmplt-- RxOF-- MalfTLP-- ECRC--
UnsupReq-- ACSViol--
    UESvrt: DLP+ SDES- TLP+ FCP- CmpltTO- CmpltAbrt- UnxCmplt- RxOF- MalfTLP- ECRC-
UnsupReq- ACSViol-
    CESta: RxErr-- BadTLP-- BadDLLP-- Rollover-- Timeout-- NonFatalErr--
    CEMsk: RxErr-- BadTLP-- BadDLLP-- Rollover-- Timeout-- NonFatalErr--
    AERCap: First Error Pointer: 00, GenCap- CGenEn- ChkCap- ChkEn-

## Chapter-5 The retrain link function is used for link re-establishment.
=> pci x 01.00.0
    Retrain triggered for device 0001:0000
    Link Status for device 0001:0000: 0x1022
    Speed: Gen3
    Width: x2
    Link Up: Yes

## Chapter-5 The FLR (Function Level Reset) function is used to reset peripheral functions.
=> pci flr 01.00.0
    FLR completed and state restored for device 01:00.0
```

##### 5.18.4.2 NVMe {#51842-nvme}

```text
## Chapter-5 Initiate nvme scan
=> nvme scan

## Chapter-5 List nvme equipment details
=> nvme details
    Blk device 0: Optional Admin Command Support:
            Namespace Management/Attachment: no
            Firmware Commit/Image download: yes
            Format NVM: yes
            Security Send/Receive: no
    Blk device 0: Optional NVM Command Support:
            Reservation: yes
            Save/Select field in the Set/Get features: yes
            Write Zeroes: yes
            Dataset Management: yes
            Write Uncorrectable: yes
    Blk device 0: Format NVM Attributes:
            Support Cryptographic Erase: No
            Support erase a particular namespace: Yes
            Support format a particular namespace: Yes
    Blk device 0: LBA Format Support:
    Blk device 0: End-to-End DataProtect Capabilities:
            As last eight bytes: No
            As first eight bytes: No
            Support Type3: No
            Support Type2: No
            Support Type1: No
    Blk device 0: Metadata capabilities:
            As part of a separate buffer: No
            As part of an extended data LBA: No

## Chapter-5 Seeing a 256GB NVMe, if you cannot see the capacity, you need to unplug the
device to make sure it's completely powered down and start over.
=> nvme info
    Device 0: Vendor: 0x144d Rev: EXD7201Q Prod: S444NA0M384608
                Type: Hard Disk
                Capacity: 244198.3 MB = 238.4 GB (500118192 x 512)

## Chapter-5 Select the nvme device with ID 0
=> nvme device 0

Device 0: Vendor: 0x144d Rev: EXD7201Q Prod: S444NA0M384608
            Type: Hard Disk
            Capacity: 244198.3 MB = 238.4 GB (500118192 x 512)
... is now current device

## Chapter-5 Set 0x40000000 memory to bit 0x55aa55aa
=> md.l 0x40000000 1
    40000000: d08ec033                               3...
=> mw.l 0x40000000 0x55aa55aa
=> md.l 0x40000000 1
    40000000: 55aa55aa                               .U.U

## Chapter-5 Take 1 block of data starting at 0x40000000 memory and write it to the NVME LBA
0 address
=> nvme write 0x40000000 0x0 0x1

    nvme write: device 0 block # 0, count 1 ... 1 blocks written: OK

## Chapter-5 Check the 0x44000000 memory to confirm the raw data
=> md.l 0x44000000 1
    44000000: ffffffff                               ....
## Chapter-5 Read 1 block of data from NVMe's LBA 0 address and write to memory 0x44000000
=> nvme read 0x44000000 0x0 0x1

    nvme read: device 0 block # 0, count 1 ... 1 blocks read: OK

## Chapter-5 Confirm that 0x44000000 memory data is read back from NVMe
=> md.l 0x44000000 1
    44000000: 55aa55aa

## Chapter-5 Erase a block starting from address 0.
=> nvme erase 0x0 0x1
    nvme erase: device 0 block # 0, count 1 ... 1 blocks erased: OK

## Chapter-5 Read 1 block of data from the LBA (Logical Block Address) 0 of the NVMe device
and write it to the memory address 0x44000000.
=> nvme read 0x44000000 0x0 0x1
    nvme read: device 0 block # 0, count 1 ... 1 blocks read: OK

## Chapter-5 Confirm that the data in the memory at address 0x44000000 is read from the NVMe
device.
=> md.l 0x44000000 0x200   #The first block on the NVMe device has been cleared.
    44000000: 00000000 00000000 00000000 00000000    ................
    44000010: 00000000 00000000 00000000 00000000    ................
    44000020: 00000000 00000000 00000000 00000000    ................
    ...

## Chapter-5 Use the write zero function to clear the data of one block starting from
address 0x100.
=> nvme write_zeroes 0x100 0x1
    nvme write_zeroes: device 0 block # 0x100, count 1 ... 1 blocks write_zeroed: OK
```

##### 5.18.4.3 RK3588 RC dma {#51843-rk3588-rc-dma}

```text
=> pci
BusDevFun  VendorId   DeviceId   Device Class       Sub-Class
_____________________________________________________________
00.00.00   0x1d87     0x3588     Bridge device           0x04
01.00.00   0x1d87     0x356a     ???                     0x00
=> pci 1 long
Scanning PCI devices on bus 1

Found PCI device 01.00.00:
  vendor ID =                   0x1d87
  device ID =                   0x356a
  command register ID =         0x0006
  status register =             0x0010
  revision ID =                 0x01
  class code =                  0x12 (???)
  sub class code =              0x00
  programming interface =       0x00
  cache line =                  0x08
  latency time =                0x00
  header type =                 0x00
  BIST =                        0x00
  base address 0 =              0xf0400000    # CPU address mapped by BAR0. Since RK PCIe
uses CPU-BUS one-to-one mapping, the bus addr is the same value.
  base address 1 =              0x00000000
  base address 2 =              0x0400000c
  base address 3 =              0x00000000
  base address 4 =              0xf0800000
  base address 5 =              0x00000000
  cardBus CIS pointer =         0x00000000
  sub system vendor ID =        0x0000
  sub system ID =               0x0000
  expansion ROM base address =  0x00000000
  interrupt line =              0xff
  interrupt pin =               0x01
  min Grant =                   0x00
  max Latency =                 0x00
=>

## Chapter-5 BAR CPU Access, PIO Access
md.l 0xf0400000 0x40

## Chapter-5 DMA read
mw.l 0x3c000000 0xffffffff
dcache flush 0x3c000000 0x100      # flush
mw.l 0xf538002c 0x1
mw.l 0xf5380300 0x4000008
mw.l 0xf5380304 0x0
mw.l 0xf5380308 0x100
mw.l 0xf538030c 0xf0400000
mw.l 0xf5380310 0x0
mw.l 0xf5380314 0x3c000000
mw.l 0xf5380318 0x0
mw.l 0xf5380030 0x0
dcache invalidate 0x3c000000 0x100  # invalidate
md.l 0x3c000000

## Chapter-5 DMA write
mw.l 0x3c000000 0xffffffff
dcache flush 0x3c000000 0x100 # flush
mw.l 0xf538000c 0x1
mw.l 0xf5380200 0x4000008
mw.l 0xf5380204 0x0
mw.l 0xf5380208 0x100
mw.l 0xf538020c 0x3c000000
mw.l 0xf5380210 0x0
mw.l 0xf5380214 0xf0400000
mw.l 0xf5380218 0x0
mw.l 0xf5380010 0x0
md.l 0x3c000000 0x40
```

Remarques : Le commutateur macro dcache rinçage/nettoyage, CONFIG_CMD_CACHE, nécessite l'ajout des correctifs de support suivants

```text
commit b46a81a12dd4a1514a6522e33a1d16194f242d62
Author: Joseph Chen <chenjh@rock-chips.com>
Date:   Wed Sep 28 01:36:45 2022 +0000

    cmd: cache: Add flush/invalidate dcache range support

    Signed-off-by: Joseph Chen <chenjh@rock-chips.com>
    Change-Id: Id0e0cd9019072e8c557ebd2987b439057cb4ae3b
```

##### 5.18.4.4 RK3568 RC dma {#51844-rk3568-rc-dma}

```text
=> pci
BusDevFun  VendorId   DeviceId   Device Class       Sub-Class
_____________________________________________________________
00.00.00   0x1d87     0x356a     Bridge device           0x04
01.00.00   0x1d87     0x356a     ???                     0x00
=> pci 1 long
Scanning PCI devices on bus 1

Found PCI device 01.00.00:
  vendor ID =                   0x1d87
  device ID =                   0x356a
  command register ID =         0x0006
  status register =             0x0010
  revision ID =                 0x01
  class code =                  0x12 (???)
  sub class code =              0x00
  programming interface =       0x00
  cache line =                  0x08
  latency time =                0x00
  header type =                 0x00
  BIST =                        0x00
  base address 0 =              0xf0400000    # CPU address mapped by BAR0. Since RK PCIe
uses CPU-BUS one-to-one mapping, the bus addr is the same value.
  base address 1 =              0x00000000
  base address 2 =              0x0400000c
  base address 3 =              0x00000000
  base address 4 =              0xf0800000
  base address 5 =              0x00000000
  cardBus CIS pointer =         0x00000000
  sub system vendor ID =        0x0000
  sub system ID =               0x0000
  expansion ROM base address =  0x00000000
  interrupt line =              0xff
  interrupt pin =               0x01
  min Grant =                   0x00
  max Latency =                 0x00
=>

## Chapter-5 BAR CPU access, PIO access
md.l 0xf0400000 0x40

## Chapter-5 DMA read
mw.l 0x3c000000 0xffffffff
dcache flush 0x3c000000 0x100      # flush
mw.l 0xf638002c 0x1
mw.l 0xf6380300 0x4000008
mw.l 0xf6380304 0x0
mw.l 0xf6380308 0x100
mw.l 0xf638030c 0xf0400000
mw.l 0xf6380310 0x0
mw.l 0xf6380314 0x3c000000
mw.l 0xf6380318 0x0
mw.l 0xf6380030 0x0
dcache invalidate 0x3c000000 0x100  # invalidate
md.l 0x3c000000

## Chapter-5 DMA write
mw.l 0x3c000000 0xffffffff
dcache flush 0x3c000000 0x100 # flush
mw.l 0xf638000c 0x1
mw.l 0xf6380200 0x4000008
mw.l 0xf6380204 0x0
mw.l 0xf6380208 0x100
mw.l 0xf638020c 0x3c000000
mw.l 0xf6380210 0x0
mw.l 0xf6380214 0xf0400000
mw.l 0xf6380218 0x0
mw.l 0xf6380010 0x0
md.l 0x3c000000 0x40
```

Remarques : Le commutateur macro dcache flush/clean, CONFIG_CMD_CACHE, nécessite l'ajout du correctif de support suivant :

```text
commit b46a81a12dd4a1514a6522e33a1d16194f242d62
Author: Joseph Chen <chenjh@rock-chips.com>
Date:   Wed Sep 28 01:36:45 2022 +0000

    cmd: cache: Add flush/invalidate dcache range support

    Signed-off-by: Joseph Chen <chenjh@rock-chips.com>
    Change-Id: Id0e0cd9019072e8c557ebd2987b439057cb4ae3b
```

#### 5.18.5 Analyse des problèmes courants {#5185-analysis-of-common-problems}

RK3568 Linux 5.10 ubot arrêt PCIE ASPM économie d'énergie Le contrôleur par défaut a le support ASPM désactivé, pour confirmer que le mode de commande sous le shell Uboot PCIe3x2 se référer à:

```text
pci display.l 20.00.00 0x80 1
```

Dans laquelle BITS[1:0] PCIE_CAP_ACTIVE_STATE_LINK_PM_CONTROL:

```text
Values:
0x0 (DISABLED): Disabled
0x1 (L0S_ENTRY_EN): L0s Entry Enabled
0x2 (L1_ENTRY_En): L1 Entry Enabled
0x3 (L0S_L1_ENTRY_EN): L0s and L1 Entry Enabled
```

L'accès RC DMA à FPGA limite l'accès BAR pour les FPGA et la plupart des périphériques se comportent différemment : Certains appareils prennent en charge les paquets TLP de différentes longueurs Certains appareils ne prennent en charge que les paquets TLP de lecture/écriture de mémoire 4Bytes Donc seulement 4Bytes prend en charge la lecture/écriture de mémoire TLP, ce qui donne un accès CPU à l'espace BAR est normal RC DMA lance des requêtes qui dépassent la longueur de transfert d'adresse 4B, ce qui entraîne différentes erreurs, comme ca avorter

```text
## Chapter-5 RK3568 DMA read ca abort info
=> md.l 0xf63800b8 1
f63800b8: 00000100                               ....
```

Autres notes : Pour attraper ce type de problème, l'analyseur de protocole PCIe devrait utiliser un déclencheur TLP, et non un déclencheur mémoire, sinon il n'y a pas de cpl à déclencher après une erreur. On soupçonne que l'accès au bus est limité lorsque le périphérique reçoit une demande de TLP de plus de 4B, ce qui entraîne un arrêt de traitement, mais les exigences spécifiques doivent être analysées avec l'aide du fabricant d'origine du périphérique.

### 5.19 Pinctrl {#519-pinctrl}

#### 5.19.1 Soutien-cadre {#5191-framework-support}

Le pilote pinctrl utilise le cadre pinctrl-uclass et les interfaces standard. Configuration & #160;:

```text
CONFIG_PINCTRL_GENERIC
CONFIG_PINCTRL_ROCKCHIP
```

Code-cadre:

```text
./drivers/pinctrl/pinctrl-uclass.c
```

Code du pilote :

```text
./drivers/pinctrl/pinctrl-rockchip.c
```

#### 5.19.2 Interface pertinente {#5192-relevant-interface}

```text
int pinctrl_select_state(struct udevice *dev, const char *statename)    // set status
int pinctrl_get_gpio_mux(struct udevice *dev, int banknum, int index)   // Get Status
```

Le cadre pinctrl définira automatiquement l'état --default--- pour chaque pilote lorsqu'il sonne, et les utilisateurs n'ont généralement pas besoin d'appeler l'interface pinctrl.

### 5.20 Pmic/Régulateur {#520-pmicregulator}

#### 5.20.1 Soutien-cadre {#5201-framework-support}

Le pilote PICI/Regulator utilise les interfaces pmic-uclass, regulator-uclass et standard. Appui au PMIC :

```text
rk805/rk808/rk809/rk816/rk817/rk818
```

Soutien de la réglementation:

```text
rk805/rk808/rk809/rk816/rk817/rk818/syr82x/tcs452x/fan53555/pwm/gpio/fixed
```

Configuration :

```text
CONFIG_DM_PMIC
CONFIG_PMIC_CHILDREN
CONFIG_PMIC_RK8XX        // Suitable for all current RK8XX series chips
CONFIG_DM_REGULATOR
CONFIG_REGULATOR_PWM
CONFIG_REGULATOR_RK8XX   // Suitable for all current RK8XX series chips
CONFIG_REGULATOR_FAN53555
```

Code-cadre:

```text
./drivers/power/pmic/pmic-uclass.c
./drivers/power/regulator/regulator-uclass.c
```

Fichier du pilote & #160;:

```text
./drivers/power/pmic/rk8xx.c
./drivers/power/regulator/rk8xx.c
./drivers/power/regulator/fixed.c
./drivers/power/regulator/gpio-regulator.c
./drivers/power/regulator/pwm_regulator.c
./drivers/power/regulator/fan53555_regulator.c
```

#### 5.20.2 Interface pertinente {#5202-relevant-interface}

```text
// ger regulator. @platname: name specified by“regulator-name”, e.g: vdd_arm, vdd_logic;
int regulator_get_by_platname(const char *platname, struct udevice **devp);

// Enable/Disable
int regulator_get_enable(struct udevice *dev);
int regulator_set_enable(struct udevice *dev, bool enable);
int regulator_set_suspend_enable(struct udevice *dev, bool enable);
int regulator_get_suspend_enable(struct udevice *dev);

// Configure/Get Voltage
int regulator_get_value(struct udevice *dev);
int regulator_set_value(struct udevice *dev, int uV);
int regulator_set_suspend_value(struct udevice *dev, int uV);
int regulator_get_suspend_value(struct udevice *dev);
```

#### 5.20.3 Tension initiale {#5203-init-voltage}

Il existe actuellement deux façons de régler la sortie de tension d'initialisation pour un régulateur particulier, à condition que le régulateur-boot-on soit configuré : Configurer le régulateur-min-microvolt et le régulateur-min-microvolt à la même valeur ; Configurer le régulateur-init-microvolt = &lt;...&gt;

```text
vdd_arm: DCDC_REG1 {
    regulator-name = "vdd_arm";
    regulator-boot-on;                     // Must be configured
    regulator-min-microvolt = <712500>;
    regulator-max-microvolt = <1450000>;
    regulator-init-microvolt = <1100000>;   // Set initialization voltage to 1.1v
    ......
};
```

#### 5.20.4 Initialisation par saut {#5204-skip-initialization}

Ajoutez l'identifiant régulateur-chargeur si vous voulez sauter l'initialisation d'un régulateur de certaines façons.

```text
vdd_arm: DCDC_REG1 {
    regulator-name = "vdd_arm";
    regulator-loader-ignore;// Only valid for regulator initialization in U-Boot phase, not
for kernel.
    ......
};
```

### 5.21 Réinitialisation {#521-reset}

#### 5.21.1 Soutien-cadre {#5211-framework-support}

Le pilote de réinitialisation utilise le cadre reset-uclass.c et les interfaces standard. la réinitialisation sur la plate-forme RK est essentiellement une réinitialisation souple du CRU. Configuration & #160;:

```text
CONFIG_DM_RESET
CONFIG_RESET_ROCKCHIP
```

Code-cadre:

```text
./drivers/reset/reset-uclass.c
```

Code du pilote :

```text
./drivers/reset/reset-rockchip.c
```

#### 5.21.2 Interface de relervant {#5212-relervant-interface}

```text
// Get reset handle
int reset_get_by_index(struct udevice *dev, int index, struct reset_ctl *reset_ctl);
int reset_get_by_name(struct udevice *dev, const char *name,
                      struct reset_ctl *reset_ctl);
// release reset
int reset_free(struct reset_ctl *reset_ctl);
// requesr reset
int reset_request(struct reset_ctl *reset_ctl);
// trigger reset, release reset
int reset_assert(struct reset_ctl *reset_ctl);
int reset_deassert(struct reset_ctl *reset_ctl);
```

Exemple :

```text
struct reset_ctl reset_ctl;

ret = reset_get_by_name(dev, "mac-phy", &reset_ctl);
if (ret) {
    debug("reset_get_by_name() failed: %d\n", ret);
    return ret;
}

ret = reset_request(&reset_ctl);
if (ret)
    return ret;

ret = reset_assert(&reset_ctl);
if (ret)
    return ret;

......

ret = reset_deassert(&reset_ctl);
if (ret)
    return ret;

......

ret = reset_free(&reset_ctl);
if (ret)
    return ret;
```

#### 5.21.3 Configuration des DTS {#5213-dts-configuration}

U-Boot permet la fonction de réinitialisation par défaut, les utilisateurs n'ont qu'à spécifier l'objet de réinitialisation à utiliser dans le nœud périphérique:

```text
// format:
reset-names = <name-string-list>
resets = <cru-phandle-list>
```

Prenez gmac2phy comme exemple:

```text
gmac2phy: ethernet@ff550000 {
    compatible = "rockchip,rk3328-gmac";
    ......

    // specify reset attribute
    reset-names = "stmmaceth", "mac-phy";
    resets = <&cru SRST_GMAC2PHY_A>, <&cru SRST_MACPHY>;
};
```

### 5,22 Rng {#522-rng}

#### 5.22.1 Soutien-cadre {#5221-framework-support}

RNG est utilisé pour implémenter la fonction de nombre aléatoire matériel. Code-cadre:

```text
./drivers/rng/rng-uclass.c
```

Code du pilote :

```text
./drivers/rng/rockchip_rng.c
```

Configuration :

```text
CONFIG_DM_RNG=y
CONFIG_RNG_ROCKCHIP=y
```

#### 5.22.2 Interface pertinente {#5222-relevant-interface}

```text
// @buffer: Save random number output
// @size: Random number length, Unit: byte
int dm_rng_read(struct udevice *dev, void *buffer, size_t size)
```

#### 5.22.3 Configuration des DTS {#5223-dts-configuration}

Parce que RNG est l'une des fonctionnalités du module matériel Crypto, les nœuds RNG ont V1/2 tout comme les nœuds Crypto. il y a deux types de champs compatibles pour les nœuds RNG:

```text
compatible = "rockchip,cryptov1-rng";
compatible = "rockchip,cryptov2-rng";
```

Pour une configuration complète des nœuds, veuillez consulter les fichiers rv1126.dtsi, rk3568.dtsi, rk3399.dtsi.

### 5.23 Épie {#523-spi}

#### 5.23.1 Soutien-cadre {#5231-framework-support}

Code-cadre:

```text
./drivers/spi/spi-uclass.c
```

Code du pilote :

```text
./drivers/spi/rk_spi.c
```

menuconfig :

```text
CONFIG_ROCKCHIP_SPI=y
CONFIG_CMD_SPI=y
```

#### 5.23.2 Interface pertinente {#5232-relevant-interface}

./include/spi.h

```text
// Initialize the corresponding SPI bus
struct spi_slave *spi_setup_slave(unsigned int bus, unsigned int cs, unsigned int max_hz,
unsigned int mode);

//  Get/Release Bus
int spi_claim_bus(struct spi_slave *slave);
void spi_release_bus(struct spi_slave *slave);

// Common Read/Write Interfaces
int spi_xfer(struct spi_slave *slave, unsigned int bitlen, const void *dout,
                void *din, unsigned long flags);
int spi_write_then_read(struct spi_slave *slave, const u8 *opcode,
                        size_t n_opcode, const u8 *txbuf, u8 *rxbuf,
                        size_t n_buf);
```

#### 5.23.3 Configuration du DTS {#5233-dts-configuration}

```text
&spi0 {
        u-boot,dm-pre-reloc;
        status = "okay";
};
```

#### 5.23.4 Exemple de rappel {#5234-recall-example}

Nous vous recommandons de vous référer à drivers/power/power_spi.c. Pour une référence simple, vous pouvez vérifier cette démo:

```text
static u32 spi_bus_test(int bus, int cs)
{
    struct spi_slave *spi_slave;
    u32 tx_data, rx_data;
    int ret;

#ifdef CONFIG_DM_SPI
    struct udevice *dev;
    char name[30], *str;

    snprintf(name, sizeof(name), "generic_%d:%d", bus, cs);
    str = strdup(name);
    if (!str)
        return -ENOMEM;
    ret = spi_get_bus_and_cs(bus, cs, 50000000, SPI_MODE_0, "spi_generic_drv", str, &dev,
&spi_slave);
    if (ret)
        return ret;
#else
    spi_slave = spi_setup_slave(bus, cs, 50000000, SPI_MODE_0);
    if (!spi_slave) {
        /*
         * Invalid bus 1 (err=-19) means that spi1 is disabled in dts
         * Invalid chip select 1:0 (err=-19) means that there is no dev under spi1 bus in
dts
         * check it in uboot dtb or kernel dtb(if is enabled)
         *
         * btw, spi_get_bus_and_cs support no sub dev operation but spi_setup_slave can't
         */
        return -ENODEV;
    }
#endif

    if (spi_claim_bus(spi_slave))
        return -ENODEV;

    tx_data = 0x12345678;
    ret = spi_xfer(spi_slave, 32, &tx_data, &rx_data, SPI_XFER_BEGIN | SPI_XFER_END);

    spi_release_bus(spi_slave);

    pr_err("%s succuss\n", __func__);

    return ret;
}
```

Remarques : Les supports périphériques spi spécifiant la vitesse via l'attribut spi-max-fréquence du nœud enfant du périphérique dts, ainsi que la transmission de la vitesse de configuration pendant spi_get_bus_and_cs/spi_setup_slave

#### 5.23.5 Commande d ' essai {#5235-test-command}

Utilisez les commandes liées à cmd_spi :

```text
sspi 3:0.0 24 AAA           # bus3:cs0:mode0 Transmission length is 24bits Transmission data
is “AAA”
```

#### 5.23.6 Analyse des problèmes courants {#5236-analysis-of-common-problems}

Q1: Pas de signal? A1: Assurez-vous que l'iomux et l'horloge correspondantes sont configurés correctement. Q2 : Exception RK3399 cmd_spi ? A2: L'étape cmd utilise dtb du noyau par défaut, assurez-vous que le spi correspondant est spécifié dans les alias du noyau rk3399.dtsi. Q3 : Pourquoi SPI n'a pas appelé spi_setup_slave ? A3: Le nœud de bus SPI doit être utilisé avant que spi_setup_slave ne puisse fonctionner correctement, mais u-boot a un dev standard avec le pilote spi_generic_drv pour le bus, le nom du périphérique est generic_1:0, qui doit être déclaré à l'appel de spi_setup_slave. Q4: Comment confirmer la fréquence des spi au stade uboot? Q4: Allumez l'interrupteur de débogage

```text
diff --git a/drivers/spi/rk_spi.c b/drivers/spi/rk_spi.c
index 836b94a24ec..8aaa51b9e84 100644
--- a/drivers/spi/rk_spi.c
+++ b/drivers/spi/rk_spi.c
@@ -24,6 +24,8 @@

 DECLARE_GLOBAL_DATA_PTR;

+#undef _DEBUG
+#define _DEBUG 1
 /* Change to 1 to output registers at the start of each transaction */
 #define DEBUG_RK_SPI   0
```

Puissance d'essai avec cmd/spi.c, description du journal de débogage des clés:

```text
=> sspi 0:0.0 24 AAA
rockchip_spi_ofdata_to_platdata: base=ff500000, max-frequency=50000000, deactivate_delay=0
rsd=0
rockchip_spi_probe: probe
rockchip_spi_probe: rate = 200000000        # Controller Operating Clock
spi speed 50000000, div 4                   # io clock, io clock is output from the
controller's operating clock in 4 divisions
rockchip_spi_xfer: dout=07fd640c, din=07fd63ec, len=3, flags=3
activate cs0
deactivate cs0
000000
```

### 5.24 Stockage {#524-storage}

: Le pilote de stockage utilise le cadre de stockage standard, et l'interface d'accès est interfacée avec la couche BLK pour le support du système de fichiers. Actuellement, les périphériques de stockage pris en charge sont: eMMC, Nand flash, SPI Nand flash, SPI Nor flash, dont le cadre lié au flash est comme suit:

| Acronymes | Principaux types de particules supportées | Pilote de contrôle d'hôte | cadre flash | Type d'appareil enregistré | Principaux systèmes de fichiers pris en charge |
| --- | --- | --- | --- | --- | --- |
| rknand solution | MLC TLC Nand | pilotes/navires | pilotes/navires | dispositif de blocage | FAT, EXT, SquashFS |
| rkflash solution | SLC Nand, SPI Nand | pilotes/rkflash | pilotes/rkflash | dispositif de blocage | FAT, EXT, SquashFS |
| rkflash solution (SPI Ni support) | IPV non plus | pilotes/rkflash | pilotes/rkflash | dispositif de bloc ou de mtd | SquashFS, JFFS2 |
| SLC Nand solution open source | SLC Nand | drivers/mtd/nand/raw | drivers/mtd/nand/raw | Dispositif mtd | UBI |
| SPI Nand solution open source | SPI Nand | drivers/spi/rockchip_sfc.c | drivers/mtd/nand/raw | Dispositif mtd | UBI |
| SPI Ni solution open source | IPV non plus | drivers/spi/rockchip_sfc.c | pilotes/mtd/spi | Dispositif de blocage mtd ou mtd | SquashFS, JFFS2 |

Remarques :

1. La principale différence entre les solutions rkflash et open source pour le support flash de Nand est que rkflash intègre rk ftl (Flash Transfer Layer) dans le pilote de stockage, tandis que open source ftl repose en partie sur la gestion flash propre du système de fichiers, par exemple, le système de fichiers UBI prend en charge la gestion de blocs défectueux, le nivellement d'usure, etc., qui est adapté aux caractéristiques du système de fichiers flash de Nand. Par exemple, le système de fichiers UBI prend en charge la gestion des blocs défectueux, le nivellement d'usure et d'autres fonctionnalités du système de fichiers adaptés pour Nand flash.

#### 5.24.1 Soutien-cadre {#5241-framework-support}

rknand rknand est un pilote de stockage conçu pour les dispositifs flash Nand haute capacité, qui communique avec les dispositifs flash Nand par l'intermédiaire de l'hôte Nandc. Pour la sélection des particules applicables, voir -RKNandFlashSupportList- , et les particules suivantes sont applicables : SLC, MLC, TLC Nand Flash Configuration :

```text
CONFIG_RKNAND
```

Fichier du pilote & #160;:

```text
./drivers/rknand/
```

rkflash rkflash est un pilote de stockage conçu pour les appareils qui utilisent un stockage de petite capacité. Le support flash de Nand est réalisé par la communication entre l'hôte de Nandc et le périphérique flash de Nand, et le support flash de SPI est réalisé par la communication entre l'hôte de SFC et les périphériques flash de SPI, et la sélection spécifique des particules applicables peut être trouvée dans le --RK SpiNor et SLC Nand SupportList. applicable aux particules suivantes 128MB, 256MB et 512MB SLC Nand flash Partielle SPI Nand flash Partielle SPI Ni particules flash Configuration :

```text
CONFIG_RKFLASH

CONFIG_RKNANDC_NAND  /* Small-capacity parallel port Nand flash */
CONFIG_RKSFC_NOR     /* SPI Nor flash */
CONFIG_RKSFC_NAND    /* SPI Nand flash */
```

Fichier du pilote & #160;:

```text
./drivers/rkflash/
```

Remarques :

1. SFC (sérial flash controller) est un module spécialisé conçu par Rockchip pour un support facile du flash spi

2. Comme le pilote rknand n'est pas compatible avec le ftl du code Nand du pilote rkflash, CONFIG_RKNAND et CONFIG_RKNANDC_NAND ne peuvent donc pas être configurés simultanément. CONFIG_RKNAND et CONFIG_RKSFC_NAND ne peuvent pas être configurés en même temps. MMC &amp; SD MMC est une carte multimédia, comme eMMC; SD est une nouvelle génération de périphérique de mémoire basée sur la mémoire flash semi-pilote. Sur la plateforme rockchip, ils partagent un contrôleur dw_mmc commun (sauf rk3399, rk3399pro). Configuration & #160;:

```text
CONFIG_MMC_DW=y
CONFIG_MMC_DW_ROCKCHIP=y
CONFIG_CMD_MMC=y
```

Fichier du pilote & #160;:

```text
./drivers/mmc/
```

SLC Nand &amp; SPI Nand &amp; SPI Nor open-source program Grâce à l'amélioration continue de la communauté open source et à la faisabilité du système de fichiers UBI, RK a également amélioré le flash combiné avec des programmes de code source plus ouverts, et le préchargeur par défaut du programme open source pour le programme de démarrage SPL, de sorte que la plupart des configurations sont complétées en combinant avec la configuration liée SPL. Configuration & #160;:

```text
// MTD driver support
CONFIG_MTD=y
CONFIG_CMD_MTD_BLK=y
CONFIG_SPL_MTD_SUPPORT=y
CONFIG_MTD_BLK=y
CONFIG_MTD_DEVICE=y

// spi nand driver support
CONFIG_MTD_SPI_NAND=y
CONFIG_ROCKCHIP_SFC=y
CONFIG_SPL_SPI_FLASH_SUPPORT=y
CONFIG_SPL_SPI_SUPPORT=y

// nand driver support
CONFIG_NAND=y
CONFIG_CMD_NAND=y
CONFIG_NAND_ROCKCHIP=y /* NandC v6 can be cinfirmed basing on the register TRM NANDC-
>NANDC_NANDC_VER,0x00000801 */
//CONFIG_NAND_ROCKCHIP_V9=y  /* NandC v9 can be confirmed basing on the register TRM NANDC-
>NANDC_NANDC_VER, 0x56393030, For example: the version for RK3326/PX30  */
CONFIG_SPL_NAND_SUPPORT=y
CONFIG_SYS_NAND_U_BOOT_LOCATIONS=y
// The nand page size needs to be defined according to the real size, if you use NAND with
capacity greater than or equal to 512MB, you generally need to configure it as 4096.
#define CONFIG_SYS_NAND_PAGE_SIZE   2048

// spi nor driver support
CONFIG_CMD_SF=y
CONFIG_CMD_SPI=y
CONFIG_SPI_FLASH=y
CONFIG_SF_DEFAULT_MODE=0x1
CONFIG_SF_DEFAULT_SPEED=50000000
CONFIG_SPI_FLASH_GIGADEVICE=y
CONFIG_SPI_FLASH_MACRONIX=y
CONFIG_SPI_FLASH_WINBOND=y
CONFIG_SPI_FLASH_MTD=y
CONFIG_ROCKCHIP_SFC=y
CONFIG_SPL_SPI_SUPPORT=y
CONFIG_SPL_MTD_SUPPORT=y
CONFIG_SPL_SPI_FLASH_SUPPORT=y
```

Suppression de la configuration macro rkflash/rknand:

```text
CONFIG_RKFLASH=n
CONFIG_RKNAND=n
```

Fichier du pilote & #160;:

```text
./drivers/mtd/nand/raw          //SLC Nand Master Driver and Protocol Layer
./drivers/mtd/nand/spi          //SPI Nand Protocol Layer
./drivers/spi/rockchip_sfc.c    //SPI Flash Master Driver
./drivers/mtd/spi               //SPI Nor Protocol Layer
```

#### 5.24.2 Interface pertinente {#5242-relevant-interface}

Les interfaces d'accès du pilote de stockage sont toutes attachées au calque BLK, de sorte que tout stockage accessible est accessible via les interfaces suivantes

```text
// Getting a Storage Handle
struct blk_desc *rockchip_get_bootdev(void)

// Access interface
unsigned long blk_dread(struct blk_desc *block_dev, lbaint_t start,
                        lbaint_t blkcnt, void *buffer)
unsigned long blk_dwrite(struct blk_desc *block_dev, lbaint_t start,
                         lbaint_t blkcnt, const void *buffer)
unsigned long blk_derase(struct blk_desc *block_dev, lbaint_t start,
                         lbaint_t blkcnt)
```

#### 5.24.3 Différenciation du type de stockage des bottes {#5243-boot-storage-type-differentiation}

Le type de stockage courant de démarrage d'U-Boot est différencié de deux manières : via la chaîne correspondant aux variables d'environnement. devtype et devnum . via les variables if_type et devnum dans la structure courante de la structure blk_desc (main).

| devtype | if_type | devnum | type de stockage | Remarques |
| --- | --- | --- | --- | --- |
| Nombre de personnes | IF_TYPE_MMC | 0 | eMMC | - |
| Nombre de personnes | IF_TYPE_MMC | 1 | Carte SD | - |
| Mtd | IF_TYPE_MTD | 0 | Nand | mtd programme open-source |
| Mtd | IF_TYPE_MTD | 1 | SPI Nand | mtd programme open-source |
| Mtd | IF_TYPE_MTD | 2 | IPV non plus | mtd programme open-source |
| La Commission a adopté une décision sur la | IF_TYPE_RKNAND | 0 | Nand | rkflash programme |
| spinand | IF_TYPE_SPINAND | 0 | SPI Nand | rkflash programme |
| spinor | IF_TYPE_SPINOR | 1 | IPV non plus | rkflash programme |
| NVME | IF_TYPE_NVME | 0 | SSD | - |
| Scsi | IF_TYPE_SCSI | 0 | SATA | - |

#### 5.24.4 Configuration DTS {#5244-dts-configuration}

Configuration eMMC:

```text
// rkxxxx.dtsi configuration
emmc: dwmmc@ff390000 {
    compatible = "rockchip,px30-dw-mshc", "rockchip,rk3288-dw-mshc";
    reg = <0x0 0xff390000 0x0 0x4000>;      // Controller register base address and length
    max-frequency = <150000000>;            // eMMCThe eMMC normal mode clock is 50MHz, when
configured as eMMC
                                            //  HS200 mode, this max-frequency is in effect
    clocks = <&cru HCLK_EMMC>, <&cru SCLK_EMMC>,
         <&cru SCLK_EMMC_DRV>, <&cru SCLK_EMMC_SAMPLE>;   // Controller Clock Number
Corresponding to the controler
    clock-names = "biu", "ciu", "ciu-drv", "ciu-sample";  //  Controller Clock Name
    fifo-depth = <0x100>;                                 // fifo depth, default
configuration
    interrupts = <GIC_SPI 53 IRQ_TYPE_LEVEL_HIGH>;        // Interrupt Configuration
    status = "disabled";
};

// rkxxxx-u-boot.dtsi
&emmc {
    u-boot,dm-pre-reloc;
    status = "okay";
}

// rkxxxx.dts
&emmc {
    bus-width = <8>;                   // Device Bus Bit Width
    cap-mmc-highspeed;                 // Identifies this card slot as supporting highspeed
mmc
    mmc-hs200-1_8v;                    // Support for HS200
    supports-emmc;                     // Identifies this slot as eMMC capable, must be
added or peripheral cannot be initialized
    disable-wp;                        // For no physical WP pins, you need to configure
    non-removable;                     // This item indicates that the slot is a non-
removable device. This item is mandatory
    num-slots = <1>;                   // Marked as Slot No.
    status = "okay";
};
```

Configuration de Nandc :

```text
&nandc0 {
    u-boot,dm-pre-reloc;
    status = "okay";
    #address-cells = <1>;
    #size-cells = <0>;

    nand@0 {
        u-boot,dm-pre-reloc;
        reg = <0>;
        nand-ecc-mode = "hw_syndrome";
        nand-ecc-strength = <16>;
        nand-ecc-step-size = <1024>;
    };
}
```

Configuration SFC:

```text
&sfc {
    u-boot,dm-pre-reloc;
    status = "okay";
    spi_nand: flash@0 {
        u-boot,dm-spl;
        compatible = "spi-nand";
        reg = <0>;
        spi-tx-bus-width = <1>;
        spi-rx-bus-width = <4>;
        spi-max-frequency = <96000000>;
    };
    spi_nor: flash@1 {
        u-boot,dm-spl;
        compatible = "jedec,spi-nor";
        reg = <0>;
        spi-tx-bus-width = <1>;
        spi-rx-bus-width = <4>;
        spi-max-frequency = <96000000>;
    };
};
```

Remarques :

1. Compte tenu de la compatibilité du logiciel, un seul transfert flash SPI de ligne avec spi-tx-bus-width = &lt;1&gt; est supporté sous u-boot.

#### 5.24.5 Extension du double stockage {#5245-dual-storage-expansion}

Consultez le document Rockchip_Developer_Guide_Dual_Storage_CN.pdf pour plus de détails

#### 5.24.6 Analyse des problèmes courants {#5246-analysis-of-common-problems}

Q1 : Comment ajuster et confirmer la fréquence de l'horloge de la sortie du contrôleur FSPI/SFC ? A1: Définissez la valeur de l'attribut spi-max-fréquence pour les sous-noeuds du périphérique sous le noeud sfc dans rkxxxx-u- boot.dtsi et éteignez les sous-dispositifs invalides, puis activez les messages de débogage dans le pilote:

```text
diff --git a/drivers/spi/rockchip_sfc.c b/drivers/spi/rockchip_sfc.c
index 939b48e377c..62a425a29f4 100644
--- a/drivers/spi/rockchip_sfc.c
+++ b/drivers/spi/rockchip_sfc.c
@@ -790,7 +790,7 @@ static int rockchip_sfc_set_speed(struct udevice *bus, uint speed)
        sfc->cur_speed = speed;
        sfc->cur_real_speed = clk_get_rate(&sfc->clk);

-       dev_dbg(sfc->dev, "set_freq=%dHz real_freq=%dHz\n",
+       dev_err(sfc->dev, "set_freq=%dHz real_freq=%dHz\n",
                sfc->cur_speed, sfc->cur_real_speed);
 #else
        dev_dbg(sfc->dev, "sfc failed, CLK not support\n");
```

### 5.25 Thermiques {#525-thermal}

#### 5.25.1 Soutien-cadre {#5251-framework-support}

Le module thermique est utilisé pour obtenir la température de la puce recueillie par tsadc, la température par défaut est la température du processeur. Code-cadre:

```text
./drivers/thermal/thermal-uclass.c
```

Code du pilote :

```text
./drivers/thermal/rockchip_thermal.c
```

Configuration :

```text
CONFIG_DM_THERMAL=y
CONFIG_ROCKCHIP_THERMAL=y
```

#### 5.25.2 Interface pertinente {#5252-relevant-interface}

```text
// @temp: Save the acquired temperature
int thermal_get_temp(struct udevice *dev, int *temp)
```

#### 5.25.3 Configuration des DTS {#5253-dts-configuration}

Les dts du noyau sont généralement configurés et activés par défaut.

### 5.26 Uart {#526-uart}

serial utilise le cadre serial-uclass.c et les interfaces standard, et est actuellement utilisé principalement par le debug UART. Configuration & #160;:

```text
// Enable configuration
CONFIG_DEBUG_UART
CONFIG_SYS_NS16550

// Parameter configuration
CONFIG_DEBUG_UART_BASE
CONFIG_DEBUG_UART_CLOCK
CONFIG_BAUDRATE
```

Code-cadre:

```text
./drivers/serial/serial-uclass.c
```

Code du pilote :

```text
./drivers/serial/ns16550.c
```

#### 5.26.1 Remplacement individuel {#5261-individual-replacement}

Le processus de remplacement individuel du débogueur UART en phase U-Boot est le suivant (prendre uart2 comme exemple): CONFIG_ROCKCHIP_PRELOADER_SERIAL désactivé; Configurer uart iomux en board_debug_uart_init() (note: certaines plateformes ont des modes m0, m1... à configurer). Configurez l'horloge uart dans board_debug_uart_init() pour vous assurer que la source de l'horloge est 24Mhz; defconfig met à jour CONFIG_BAUDRATE ; defconfig met à jour CONFIG_DEBUG_UART_BASE ; Ajoutez 2 attributs requis au nœud U-Boot uart et activez-les.

```text
&uart2 {
    u-boot,dm-pre-reloc;
    clock-frequency = <24000000>;
    status = "okay";
};
```

Spécifiez le chemin stdout dans le nœud U-Boot choisi:

```text
chosen {
    stdout-path = &uart2;
};
```

#### 5.26.2 Remplacement mondial {#5262-global-replacement}

Le pré-chargeur série est un mécanisme permettant de réaliser le partage de la configuration de débogage UART parmi le firmware précédent, y compris: ddr, miniloader, bl31, op-tee, U-Boot. Son principe : le débogage UART est configuré par la plus ancienne bin ddr et est transmis par le mécanisme de passage du paramètre ATAGS, et tous les niveaux de firmware obtiennent la configuration de débogage UART et l'utilisent (à l'exclusion du noyau).

Les utilisateurs peuvent réaliser le remplacement global du débogage UART en modifiant la configuration du port série dans la bin ddr, les processus sont les suivants : Configuration de bin DDR

Le dépôt rkbin fournit des outils pour l'utilisateur pour configurer différents paramètres, y compris le remplacement de port série:

```text
tools/ddrbin_tool
tools/ddrbin_param.txt
tools/ddrbin_tool_user_guide.txt
```

La configuration U-Boot 1 permet la configuration:

```text
CONFIG_ROCKCHIP_PRELOADER_SERIAL  // Already enabled by default
```

2 rkxx-u-boot.dtsi ajoute l'attribut -u-boot, dm-pre-reloc , aux nœuds uart à utiliser.; 3 alias établissent des alias série, puisque U-Boot trouve le noeud cible et l'initialise par alias. Par exemple : /arch/arm/dts/rk1808-u-boot.dtsi crée des alias pour tous les urits pour faciliter la tâche ;

```text
aliases {
    mmc0 = &emmc;
    mmc1 = &sdmmc;

// Alias must be created
    serial0 = &uart0;
    serial1 = &uart1;
    serial2 = &uart2;
    serial3 = &uart3;
    serial4 = &uart4;
    serial5 = &uart5;
    serial6 = &uart6;
    serial7 = &uart7;
};

.....

// Must add u-boot,dm-pre-reloc attribute
&uart0 {
    u-boot,dm-pre-reloc;
};
&uart1 {
    u-boot,dm-pre-reloc;
};
&uart2 {
    u-boot,dm-pre-reloc;
    clock-frequency = <24000000>;
    status = "okay";
};
&uart3 {
    u-boot,dm-pre-reloc;
};
&uart4 {
    u-boot,dm-pre-reloc;
};
```

#### 5.26.3 Éteignez l'impression {#5263-turn-off-printing}

```text
CONFIG_DISABLE_CONSOLE=y
```

#### 5.26.4 Interface pertinente {#5264-relevant-interface}

```text
// UART debug interface
void putc(const char c);
void puts(const char *s);
int printf(const char *fmt, ...);
void flushc(void);

// General UART interface for communication with peripherals
int serial_dev_getc(struct udevice *dev);
int serial_dev_tstc(struct udevice *dev);
void serial_dev_putc(struct udevice *dev, char ch);
void serial_dev_puts(struct udevice *dev, const char *str);
void serial_dev_setbrg(struct udevice *dev, int baudrate);
void serial_dev_clear(struct udevice *dev);
```

### 5.27 USB {#527-usb}

U-Boot USB comprend principalement Devcie, Host, PHY et USB pilote périphérique, qui sera détaillé dans cette section avec leur configuration de cadre, la configuration de niveau de carte et l'utilisation des commandes connexes

#### 527.1 Soutien-cadre {#5271-framework-support}

Device Device est basé sur le cadre Gadget (sans DM_USB), généralement configuré comme rockusb ou mode fastboot pour la mise à niveau du firmware, vérification du firmware, etc. Le protocole rockusb est basé sur le protocole UMS, et sa machine d'état est intégrée dans le cadre UMS sous la forme de HOOK, qui peut être référencée dans la mise en œuvre du pilote rockusb. Actuellement, il existe deux types de contrôleurs USB Device, DWC2 et DWC3, généralement une puce n'intègre qu'un des contrôleurs OTG, donc vous devez activer une seule sorte de configurations liées au contrôleur dans la CONFIG, pour laquelle le contrôleur que vous devez configurer se référer au guide de développement TRM ou Rockchip USB de la puce. Configuration & #160;:

```text
CONFIG_USB=y
// gadget configuration
CONFIG_USB_GADGET=y
CONFIG_USB_GADGET_MANUFACTURER="Rockchip"
CONFIG_USB_GADGET_VENDOR_NUM=0x2207
CONFIG_USB_GADGET_PRODUCT_NUM=0x330a // Configured based on chip ID
CONFIG_USB_GADGET_VBUS_DRAW=2
CONFIG_USB_GADGET_DUALSPEED=y

// rockusb configuration
#define CONFIG_USB_FUNCTION_MASS_STORAGE // placed in include/configs/rkxxx_common.h
CONFIG_USB_GADGET_DOWNLOAD=y
CONFIG_CMD_ROCKUSB=y

// DWC3 Controller Configuration
CONFIG_USB_DWC3=y
CONFIG_USB_DWC3_GADGET=y

// DWC2 Controller Configuration
CONFIG_USB_GADGET_DWC2_OTG=y
```

Code-cadre:

```text
// gadget framework
drivers/usb/gadget/g_dnl.c
drivers/usb/gadget/g_dnl.c
drivers/usb/gadget/config.c
drivers/usb/gadget/epautoconf.c
drivers/usb/gadget/usbstring.c
drivers/usb/gadget/f_mass_storage.c
```

Code du pilote :

```text
// rockusb
cmd/rockusb.c
drivers/usb/gadget/f_rockusb.c

// controller
drivers/usb/gadget/dwc2_udc_otg* // dwc2 OTG controller
drivers/usb/dwc3 // dwc3 OTG controller
```

Les contrôleurs Host incluent OHCI, EHCI et xHCI, dont xHCI peut prendre en charge les périphériques USB3, mais toutes les puces n'ont pas intégré les contrôleurs xHCI, la situation d'intégration spécifique doit être renvoyée au guide de développement de puce TRM ou Rockchip USB. Le développement de l'hôte est principalement lié à l'adaptation du contrôleur au DTS. Configuration & #160;:

```text
CONFIG_USB=y
CONFIG_DM_USB=y
// xHCI
CONFIG_USB_HOST=y
CONFIG_USB_XHCI_HCD=y
CONFIG_USB_XHCI_DWC3=y
CONFIG_USB_DWC3_GENERIC=y

// EHCI
CONFIG_USB_EHCI_HCD=y
CONFIG_USB_EHCI_GENERIC=y

// OHCI
#define CONFIG_USB_OHCI_NEW // in the include/configs/rkxxx_common.h
#define CONFIG_SYS_USB_OHCI_MAX_ROOT_PORTS      1
CONFIG_USB_OHCI_HCD=y
CONFIG_USB_OHCI_GENERIC=y
```

Code de la structure:

```text
// Framwork code
cmd/usb.c
drivers/usb/host/usb-uclass.c

// EHCI
drivers/usb/host/ehci-generic.c
drivers/usb/host/ehci-hcd.c

// OHCI
drivers/usb/host/ohci-generic.c
drivers/usb/host/ohci-hcd.c

// xHCI
drivers/usb/host/xhci.c
drivers/usb/host/xhci-dwc3.c
drivers/usb/host/xhci-mem.c
drivers/usb/host/xhci-ring.c
```

PHY U-Boot USB PHY est principalement composé de pilotes USB2 et USB3 PHY, utilisant la configuration DM_USB et est compatible avec le noyau Linux DTB. Pour une intégration IP PHY spécifique, vous devez consulter le guide de développement PHY Chip TRM ou Rockchip USB PHY. Configuration & #160;:

```text
CONFIG_PHY=y

// INNO USB2
CONFIG_PHY_ROCKCHIP_INNO_USB2=y
// INNO USB3
CONFIG_PHY_ROCKCHIP_INNO_USB3=y
// NANENG USB2
CONFIG_PHY_ROCKCHIP_NANENG_USB2=y
// NANENG COMBOPHY
CONFIG_PHY_ROCKCHIP_NANENG_COMBOPHY=y
// RK3399 USBDP PHY
CONFIG_PHY_ROCKCHIP_TYPEC=y
```

Code-cadre:

```text
drivers/phy/phy-uclass.c
```

Code du pilote :

```text
// INNO USB2
drivers/phy/phy-rockchip-inno-usb2.c
// INNO USB3
drivers/phy/phy-rockchip-inno-usb3.c
// NANENG USB2
drivers/phy/phy-rockchip-naneng-usb2.c
// NANENG COMBOPHY
drivers/phy/phy-rockchip-naneng-combphy.c
// RK3399 USBDP PHY
drivers/phy/phy-rockchip-typec.c
```

** Autres périphériques** Le support périphérique USB U-Boot est principalement constitué de HUB USB, claviers USB et appareils UMS. Configuration & #160;:

```text
// USB Keyboard
CONFIG_USB_KEYBOARD=y
CONFIG_USB_KEYBOARD_FN_KEYS=y // Support F1-F12, INS, HOME and other shortcuts.

// USB storage device
CONFIG_USB_STORAGE=y
```

Code-cadre:

```text
// Framework code
common/usb.c
drivers/usb/host/usb-uclass.c

// USB keyboard
drivers/input/usb_kbd.c
drivers/input/keyboard-uclass.c

// USB storage device
common/usb/usb_storage.c
```

#### 5.27.2 Configuration du tableau {#5272-board-configuration}

Appareil Comme le périphérique USB n'utilise pas la méthode DM_USB, vous devez configurer les propriétés du contrôleur correspondant dans le fichier Board, comme l'adresse du contrôleur USB, la taille du TX FIFO, etc.

```text
// DWC3 Controller Configuration
// board/rockchip/evb_rk3399/evb_rk3399.c
#ifdef CONFIG_USB_DWC3
static struct dwc3_device dwc3_device_data = {
    .maximum_speed = USB_SPEED_HIGH,
    .base = 0xfe800000, // Modified according to different chip USB OTG controller base
address
    .dr_mode = USB_DR_MODE_PERIPHERAL,
    .index = 0,
    .dis_u2_susphy_quirk = 1,
    .usb2_phyif_utmi_width = 16,
};

int usb_gadget_handle_interrupts(void)
{
    dwc3_uboot_handle_interrupt(0);
    return 0;
}

int board_usb_init(int index, enum usb_init_type init)
{
    return dwc3_uboot_init(&dwc3_device_data);
}
#endif

// The DWC2 controller configuration is implemented in the rockchip generic board.c file and
generally does not need to be modified
// arch/arm/mach-rockchip/board.c
```

Clavier USB

Si vous utilisez le clavier USB comme périphérique d'entrée standard U-Boot, vous devez ajouter usbkbd à la variable d'environnement stdin, le code de référence est le suivant.

```text
// Environment variable configuration is located in each board header file
// include/configs/evb_rk3568.h

#define ROCKCHIP_DEVICE_SETTINGS \
        "stdin=serial,usbkbd\0" \
```

#### 5.27.3 Configuration des DTS {#5273-dts-configuration}

Comme mentionné précédemment, USB Device n'utilise pas la méthode DM_USB, de sorte qu'il n'a pas besoin de la configuration du nœud DT pertinent; USB Host et USB PHY les pilotes sont compatibles avec le noyau Linux DTB, vous pouvez donc utiliser directement le noyau Linux DTB, et si vous voulez configurer l'utilisation de U-Boot DTB vous pouvez vous référer à l'implémentation du noeud pertinent dans le noyau Linux.

#### 5.27.4 Commandements connexes {#5274-related-commands}

rocaille

```text
rockusb - Use the rockusb Protocol

Usage:
rockusb <USB_controller> <devtype> <dev[:part]>  e.g. rockusb 0 mmc 0
```

Il y a trois façons d'entrer le mode de mise à niveau U-Boot chargeur comme suit : Accès par réinitialisation + revérification des frappes Entrez la ligne de commande U-Boot et exécutez la commande ci-dessus pour activer rockusb et entrer le mode de mise à niveau ; Après avoir entré le système, exécutez -reboot chargeur -reboot sur la ligne de commande pour redémarrer en mode de mise à niveau. usb

```text
usb - USB sub-system

Usage:
usb start - start (scan) USB controller
usb reset - reset (rescan) USB controller
usb stop [f] - stop USB [f]=force stop
usb tree - show USB device tree
usb info [dev] - show available USB devices
usb test [dev] [port] [mode] - set USB 2.0 test mode
    (specify port 0 to indicate the device's upstream port)
    Available modes: J, K, S[E0_NAK], P[acket], F[orce_Enable]
usb storage - show details of USB storage devices
usb dev [dev] - show or set current USB storage device
usb part [dev] - print partition table of one or all USB storage    devices
usb read addr blk# cnt - read `cnt' blocks starting at block `blk#'
    to memory address `addr'
usb write addr blk# cnt - write `cnt' blocks starting at block `blk#'
    from memory address `addr'
```

U-Boot USB ne prend pas en charge le branchement et le débranchement à chaud des périphériques, il est donc nécessaire d'exécuter des commandes USB pour énumérer et déconnecter les périphériques. Parse le noeud du contrôleur et scanne les périphériques connectés à tous les ports avec la commande -dusb start-up ou -dusb reset-up. Déconnectez tous les appareils et déconstruisez le dispositif de commande avec la commande -USB stop. Afficher les informations et les informations du contrôleur sur les appareils actuellement connectés avec les commandes -.usb info-. Le stockage --usb et ses commandes suivantes sont utilisés pour la fonction UMS, veuillez consulter la description de la commande pour plus de détails. fastboot Se référer à la section CH04-System Module, chapitre Fastboot pour la configuration et l'utilisation de fastboot.

### 5.28 Stockage des fournisseurs {#528-vendor-storage}

Le stockage des fournisseurs est utilisé pour stocker de petites données telles que SN, MAC, etc. qui ne nécessitent pas de chiffrement. Les données sont stockées dans une partition réservée de NVM (eMMC, NAND, etc.) avec plusieurs sauvegardes, de sorte que lors de la mise à jour des données, les données sont conservées avec une grande fiabilité et ne seront pas perdues. Pour plus de détails, consultez le document -Appnote rk stockage du fournisseur.

#### 5.28.1 Aperçu des principes {#5281-principle-overview}

Le bloc fournisseur est divisé en 4 partitions, fournisseur0, fournisseur1, fournisseur2 et fournisseur3, et chaque vendorX (X=0, 1, 2, 3) a un champ de version monotoniquement incrémentée dans son hdr pour indiquer le moment où la vendorX a été mise à jour. Chaque opération lue ne lit que la plus récente vendorX (c.-à-d. la plus grande version), tandis qu'une opération écrite met à jour la version et déplace toutes les informations existantes et nouvelles vers la partition vendorX+1. Par exemple, si vous lisez depuis le fournisseur2, modifiez-le et revenez ensuite, vous écrirez au fournisseur3. C'est juste une simple mesure de sécurité.

#### 5.18.2 Soutien-cadre {#5282-framework-support}

Le cadre U-Boot ne supporte pas la fonctionnalité de stockage des fournisseurs, Rockchip a mis en place son propre ensemble de pilotes de stockage des fournisseurs. configurer:

```text
CONFIG_ROCKCHIP_VENDOR_PARTITION
```

fichier pilote & #160;:

```text
./arch/arm/mach-rockchip/vendor.c
./arch/arm/include/asm/arch-rockchip/vendor.h
```

#### 5.18.3 Interface pertinente {#5283-relevant-interface}

```text
int vendor_storage_read(u16 id, void *pbuf, u16 size)
int vendor_storage_write(u16 id, void *pbuf, u16 size)
```

Pour la définition et l'utilisation des ids, voir le stockage de l'appnote rk.

#### 5.28.4 Fonctionnalité Auto-essai {#5284-functionality-self-test}

La fonction de stockage des fournisseurs peut être testée par l'intermédiaire de la commande -rktest seller -de la ligne de commande série U-Boot.

### 5.29 Chien de garde {#529-watchdog}

#### 5.29.1 Appui au cadre {#5291-framework-support}

Le pilote de veille utilise le cadre wdt-uclass.c et les interfaces standard. Configurer & #160;:

```text
CONFIG_WDT
CONFIG_ROCKCHIP_WATCHDOG
```

Code-cadre:

```text
./drivers/watchdog/wdt-uclass.c
```

Code du pilote

```text
./drivers/watchdog/rockchip_wdt.c
```

#### 5.29.2 Interface pertinente {#5292-relevant-interface}

```text
// Set the timeout for feeding the dog and start wdt (@flags is 0 by default)
int wdt_start(struct udevice *dev, u64 timeout_ms, ulong flags);
// Close wdt
int wdt_stop(struct udevice *dev);
// feed the dog
int wdt_reset(struct udevice *dev);
// Ignore this please, no underlying driver implementation done at this time
int wdt_expire_now(struct udevice *dev, ulong flags)
```

Actuellement, U-Boot n'autorise pas ou n'utilise pas la fonction wdt dans le processus par défaut, les utilisateurs peuvent l'activer selon leurs propres exigences de produit.

## 6. Chapitre 6 Principe avancé {#6-chapter-6-advanced-principle}

### 6.1 Cerneaux-TBD {#61-kernel-dtb}

#### 6.1.1 Contexte de la conception {#611-design-background}

L'architecture native de U-Boot exige qu'une seule carte corresponde à un dts U-Boot, et le dtb généré par U-Boot dts est emballé dans la propre image de U-Boot. Cela se traduit par des cartes N nécessitant des copies N de l'image U-Boot sur chaque plate-forme SoC. Il n'est pas difficile de savoir que la principale différence entre les différentes cartes d'une plate-forme SoC est les périphériques, et la partie centrale de la SoC est la même. La plate-forme RK a ajouté le mécanisme DTB du noyau afin de réaliser qu'une plate-forme SoC n'a besoin que d'une image U-Boot. L'essence est de couper le noyau DTB à un stade plus précoce et initialiser les périphériques avec ses informations de configuration. Ainsi, la plate-forme RK peut atteindre la compatibilité avec les différences de cartes telles que l'affichage, pmic/regulateur, pinctrl, clk, etc. en prenant en charge le noyau DTB. kernel L'activation DTB repose sur OF_LIVE (arborescence de périphérique en direct, courte: live-dt)

```text
config USING_KERNEL_DTB
        bool "Using dtb from Kernel/resource for U-Boot"
        depends on RKIMG_BOOTLOADER && OF_LIVE
        default y
        help
          This enable support to read dtb from resource and use it for U-Boot,
          the uart and emmc will still using U-Boot dtb, but other devices like
          regulator/pmic, display, usb will use dts node from kernel.
```

#### 6.1.2 Arbre de l'appareil vivant {#612-live-device-tree}

Contexte et justification : Après l'introduction du DTB noyau, il y a deux copies du DTB dans l'étape U-Boot, où des modules tels que Storage, Serial, Crypto sont liés au DTB U-Boot et les autres modules sont liés au DTB noyau. Puis, à l'étape U-Boot, il peut être nécessaire de croiser l'accès à ces deux types de modules à différents moments, et en même temps, les modules peuvent avoir besoin d'accéder à leurs propres informations de nœuds DTB. Donc, ces deux types de modules appartiennent à des DTB différents, et gd-&gt;fdt_blob ne peut pointer que vers l'un d'eux et il n'est pas facile de passer entre eux, que devons-nous faire? Puisque les dts du noyau seront finalement transférés au noyau, vous ne pouvez pas simplement superposer certains nœuds des dts U-Boot vers les dts du noyau pour faire une seule copie.

Live dt peut résoudre ce problème.Le principe de live dt est : pendant la phase d'initialisation, U-Boot scanne directement l'ensemble de la DTB, convertit tous les nœuds DTB en struct device_node liste des nœuds, et les lie à un périphérique-pilote spécifique. À l'avenir, lorsque le pilote-appareil veut accéder aux nœuds DTB, il peut accéder directement à son propre device_node et n'a pas besoin d'accéder à nouveau à la DTB originale. Donc, il est équivalent à ce que les DTB U-Boot et noyau sont liés à leurs groupes de pilotes de périphériques respectifs, et il n'est pas nécessaire d'accéder directement aux fichiers DTB. Cela résout le conflit causé par l'accès à deux séries de DTB. Autres références:

```text
./doc/driver-model/livetree.txt
```

fdt et live dt conversion: Le type de node (include/dm/ofnode.h) est un format d'encapsulation supporté par les deux types de dt. device_node est utilisé pour accéder aux nœuds dt lorsque vous utilisez dt live, et offset est utilisé pour accéder aux nœuds dt lorsque vous utilisez fdt. Lorsque vous devez soutenir les deux types de pilotes, veuillez utiliser le type de noeud. denode structure:

```text
/*
 * @np: Pointer to device node, used for live tree
 * @of_offset: Pointer into flat device tree, used for flat tree. Note that this
 *      is not a really a pointer to a node: it is an offset value. See above.
 */
typedef union ofnode_union {
        const struct device_node *np;   /* will be used for future live tree */
        long of_offset;
} ofnode;
```

Les fonctions commençant par -dev_-, -ofnode_- sont des fonctions qui prennent en charge les deux méthodes dt d'accès; Les fonctions commençant par -of_- sont des interfaces qui ne prennent en charge que dt en direct; Les fonctions commençant par -fdtdec_-, -fdt_-- sont des interfaces qui ne prennent en charge que la forme;

#### 6.1.3 Mécanismes à mettre en place {#613-mechanisms-to-achieve}

Le commutateur dtb du noyau est implémenté dans . /arch/arm/mach-rockchip/board.c dans init_kernel_dtb() . À ce stade, les dts d'U-Boot ont été scannés et les pilotes mmc/nand/nand/nord de stockage fonctionnent correctement. À ce moment, lisez le dtb du noyau à partir du firmware, puis construisez la table dt en direct et liez tous les pilotes de périphériques, et enfin mettez à jour le pointeur gd-&gt;fdt_blob pour pointer vers le dtb du noyau.

#### 6.1.4 Bouton U {#614-u-boot}

Après la compilation de U-Boot, il générera deux dtbs dans le répertoire . /dts/ : dt.dtb : Compilé à partir des dts spécifiés par CONFIG_DEFAULT_DEVICE_TREE dans defconfig ; dt-spl.dtb : obtenir de dt.dtb en extrayant tous les nœuds avec les propriétés u-boot, dm-pre-reloc, puis supprimer les propriétés spécifiées par CONFIG_OF_SPL_REMOVE_PROPS dans defconfig. En général, seuls les nœuds sur lesquels les pilotes doivent se fier pour les ports série, DDR, stockage, etc. sont inclus : DMC, UART, MMC, NAND, GRF, CRU, etc. Le système utilise dt.dtb lorsque CONFIG_USING_KERNEL_DTB n'est pas activé; le système utilise dt-spl.dtb lorsque CONFIG_USING_KERNEL_DTB est activé. Les deux dt.dtb ou dt-spl.dtb sont nommés u-boot.dtb à la fin de la compilation U-Boot, puis annexés à la fin de u-boot.bin.

Les utilisateurs peuvent vérifier le contenu de u-boot.dtb par la commande fdtdump.

### 6.2 Paramètre du passage du noyau {#62-kernel-pass-parameter}

Ce chapitre décrit comment U-Boot transmet les paramètres au noyau.

#### 6.2.1 Ligne Cmd {#621-cmdline}

U-Boot lit /chosen/bootags depuis le noyau DTB, le modifie/l'ajoute avec le nouveau contenu et le réécrit ensuite au nœud /chosen/bootags pour passer la ligne cmd.

#### 6.2.2 Capacité mémoire {#622-memory-capacity}

U-Boot modifie le noeud /memory dans le noyau DTB, et remplit les informations de capacité mémoire disponibles. Les informations de démarrage sont imprimées:

```text
......
## Chapter-6 Booting Android Image at 0x0027f800 ...
Kernel load addr 0x00280000 size 23387 KiB
RAM disk load addr 0x0a200000 size 782 KiB
## Chapter-6 Flattened Device Tree blob at 08300000
   Booting using the fdt blob at 0x8300000
   XIP Kernel Image ... OK
  'reserved-memory' ramoops@110000: addr=110000 size=f0000
   Using Device Tree in place at 0000000008300000, end 0000000008314648

// Memory space available to the kernel
Adding bank: 0x00200000 - 0x08400000 (size: 0x08200000)
Adding bank: 0x0a200000 - 0x80000000 (size: 0x75e00000)
Total: 473.217 ms

Starting kernel ...
```

#### 6.2.3 Autres voies {#623-other-ways}

Toutes les autres méthodes de dépassement des paramètres modifient essentiellement le DTB du noyau, comme suit:

| Noeuds/attributs | Fonctionnement | Effets |
| --- | --- | --- |
| /numéro de série | Créer | numéro d'ordre |
| /mémoire | Modifier | Mémoire visible du noyau |
| /affichage-sous-système/route/route-edp/ | Annexe | Afficher les paramètres associés (edp par exemple) |
| /choisi/linux, début initrd | Créer | Ramdisk Adresse de départ |
| /choisi/linux,initrd-end | Créer | adresse de fin de disque |
| /bootrogs | Modifier | cmdline visible au noyau |
| adresse mac ou adresse mac locale dans le nœud GCAC | Modifier | adresse mac |
| arch/arm/mach-rockchip/board.c: board_fdt_fixup() | Modifier | FDT de la carte fixe |

### 6.3 Système AB {#63-ab-system}

#### 6.3.1 Format des données AB {#631-ab-data-format}

La structure de données pour A/B est située 2KB offset depuis la partition misc.

```text
/* Magic for the A/B struct when serialized. */
#define AVB_AB_MAGIC "\0AB0"
#define AVB_AB_MAGIC_LEN 4

/* Versioning for the on-disk A/B metadata - keep in sync with avbtool. */
#define AVB_AB_MAJOR_VERSION 1
#define AVB_AB_MINOR_VERSION 0

/* Size of AvbABData struct. */
#define AVB_AB_DATA_SIZE 32

/* Maximum values for slot data */
#define AVB_AB_MAX_PRIORITY 15
#define AVB_AB_MAX_TRIES_REMAINING 7

typedef struct AvbABSlotData {
  /* Slot priority. Valid values range from 0 to AVB_AB_MAX_PRIORITY,
   * both inclusive with 1 being the lowest and AVB_AB_MAX_PRIORITY
   * being the highest. The special value 0 is used to indicate the
   * slot is unbootable.
   */
  uint8_t priority;

  /* Number of times left attempting to boot this slot ranging from 0
   * to AVB_AB_MAX_TRIES_REMAINING.
   */
  uint8_t tries_remaining;

  /* Non-zero if this slot has booted successfully, 0 otherwise. */
  uint8_t successful_boot;

  /* Reserved for future use. */
  uint8_t reserved[1];
} AVB_ATTR_PACKED AvbABSlotData;

/* Struct used for recording A/B metadata.
 *
 * When serialized, data is stored in network byte-order.
 */
typedef struct AvbABData {
  /* Magic number used for identification - see AVB_AB_MAGIC. */
  uint8_t magic[AVB_AB_MAGIC_LEN];

  /* Version of on-disk struct - see AVB_AB_{MAJOR,MINOR}_VERSION. */
  uint8_t version_major;
  uint8_t version_minor;

  /* Padding to ensure |slots| field start eight bytes in. */
  uint8_t reserved1[2];

  /* Per-slot metadata. */
  AvbABSlotData slots[2];

  /* Reserved for future use. */
  uint8_t reserved2[12];

  /* CRC32 of all 28 bytes preceding this field. */
  uint32_t crc32;
} AVB_ATTR_PACKED AvbABData;
```

Pour le stockage de petite capacité qui n'a pas de cloison, mais qui a une partition de fournisseur, envisager de stocker au vendeur. Ajouter lastboot pour marquer le dernier firmware amorçable. Il est principalement utilisé en basse puissance ou en usine lorsque le compte de réticulothérapie est utilisé et que le service boot_ctrl n'a pas encore été appelé par le système. La référence est la suivante:

```text
typedef struct AvbABData {
  /* Magic number used for identification - see AVB_AB_MAGIC. */
  uint8_t magic[AVB_AB_MAGIC_LEN];

  /* Version of on-disk struct - see AVB_AB_{MAJOR,MINOR}_VERSION. */
  uint8_t version_major;
  uint8_t version_minor;

  /* Padding to ensure |slots| field start eight bytes in. */
  uint8_t reserved1[2];

  /* Per-slot metadata. */
  AvbABSlotData slots[2];

  /* mark last boot slot */
  uint8_t last_boot;
  /* Reserved for future use. */
  uint8_t reserved2[11];

  /* CRC32 of all 28 bytes preceding this field. */
  uint32_t crc32;
} AVB_ATTR_PACKED AvbABData;
```

Ajoutez également le bit d'affichage is_update à AvbABSlotData pour indiquer l'état de la mise à niveau du système, change comme suit:

```text
typedef struct AvbABSlotData {
  /* Slot priority. Valid values range from 0 to AVB_AB_MAX_PRIORITY,
   * both inclusive with 1 being the lowest and AVB_AB_MAX_PRIORITY
   * being the highest. The special value 0 is used to indicate the
   * slot is unbootable.
   */
  uint8_t priority;

  /* Number of times left attempting to boot this slot ranging from 0
   * to AVB_AB_MAX_TRIES_REMAINING.
   */
  uint8_t tries_remaining;

  /* Non-zero if this slot has booted successfully, 0 otherwise. */
  uint8_t successful_boot;

  /* Mark update state, mark 1 if the slot is in update state, 0 otherwise. */
  uint8_t is_update : 1;
  /* Reserved for future use. */
  uint8_t reserved : 7;
} AVB_ATTR_PACKED AvbABSlotData;
```

Le tableau illustre la signification de chaque paramètre : AvbABData:

| Paramètre | Signification |
| --- | --- |
| Priorité | Flag slot priorité, 0 n'est pas amorçable, 15 est la priorité supérieure |
| tries_remaining | Nombre de tentatives de démarrage, réglé à 7 |
| successful_boot | Ce paramètre est configuré après que le système se soit mis en marche avec succès, 1: la fente s'est mise en place avec succès, 0: la fente ne démarre pas avec succès |
| is_update | Marque l'état de mise à niveau de la fente, 1: la fente est en cours de mise à niveau, 0: la fente n'a pas été améliorée ou a été améliorée avec succès. |

Données de l'exploitation :

| Paramètre | Signification |
| --- | --- |
| magie | En-tête de structure:\0AB0 |
| version_major | Informations sur les principales versions |
| version_minor | Renseignements concernant la version mineure |
| les fentes | informations de démarrage de fente, voir AvbABData |
| last_boot | Dernière machine à sous réussie, 0: fente Une dernière machine à sous a réussi, 1: fente B dernière machine à sous a réussi |
| Crc32 | validation des données |

#### 6.3.2 Mode d'activation AB {#632-ab-activation-mode}

Actuellement, le système bootctrl est conçu avec deux modes de contrôle, et le chargeur d'amorçage prend en charge les deux modes.

##### 6.3.2.1 Succès de démarrage {#6321-successful-boot}

Après avoir pénétré le système normalement, boot_ctrl est basé sur androidboot.slot_suffix pour définir la variable de fente actuelle:

```text
successful_boot = 1;
priority = 15;
tries_remaining = 0;
is_update = 0;
last_boot = 0 or 1;     :refer to androidboot.slot_suffix
```

Mettre à niveau le système avec le réglage boot_ctrl :

```text
Upgraded slot settings:
successful_boot = 0;
priority = 14;
tries_remaining = 7;
is_update = 1;
lastboot = 0 or 1;     :refer to androidboot.slot_suffix

Current Slot Settings:
successful_boot = 1;
priority = 15;
tries_remaining = 0;
is_update = 0;
last_boot = 0 or 1;     :refer to androidboot.slot_suffix
```

Mise à niveau du système terminée, boot_ctrl ensemble:

```text
Upgraded slot settings:
successful_boot = 0;
priority = 15;
tries_remaining = 7;
is_update = 0;
lastboot = 0 or 1;     :refer to androidboot.slot_suffix

Current Slot Settings:
successful_boot = 1;
priority = 14;
tries_remaining = 0;
is_update = 0;
last_boot = 0 or 1;     :refer to androidboot.slot_suffix
```

##### 6.3.2.2 Réinstallation {#6322-reset-retry}

Après avoir pénétré le système normalement, boot_ctrl est basé sur androidboot.slot_suffix pour définir la variable de fente actuelle:

```text
successful_boot = 0;
priority = 15;
tries_remaining = 7;
is_update = 0;
last_boot = 0 or 1;     :refer to androidboot.slot_suffix
```

Mettre à niveau le système avec le réglage boot_ctrl :

```text
Upgraded slot settings:
successful_boot = 0;
priority = 14;
tries_remaining = 7;
is_update = 1;
lastboot = 0 or 1;     :refer to androidboot.slot_suffix

Current Slot Settings:
successful_boot = 0;
priority = 15;
tries_remaining = 7;
is_update = 0;
last_boot = 0 or 1;     :refer to androidboot.slot_suffix
```

Système de mise à niveau complet, ensemble boot_ctrl:

```text
Upgraded slot settings:
successful_boot = 0;
priority = 15;
tries_remaining = 7;
is_update = 0;
lastboot = 0 or 1;     :refer to androidboot.slot_suffix

Current Slot Settings:
successful_boot = 0;
priority = 14;
tries_remaining = 7;
is_update = 0;
last_boot = 0 or 1;     :refer to androidboot.slot_suffix
```

##### 6.3.2.3 Comparaison des modes {#6323-mode-comparison}

Mode successful_boot Avantage : Tant que le système est démarré normalement, il ne reviendra pas à une version firmware plus ancienne sauf si le système bootctrl est configuré Désavantage : Après que l'appareil fonctionne depuis longtemps, s'il stocke anormalement certaines particules, il fera redémarrer le système tout le temps réinitialiser le mode Avantage : conservez toujours le mécanisme de réessayer, peut faire face aux problèmes d'exception de stockage Désavantage : peut revenir à une version firmware plus ancienne

#### 6.3.3 Processus de démarrage {#633-boot-process}

Débit de données en mode AB successful_boot:

AB réinitialiser le flux de données en mode réessayer:

#### 6.3.4 Mise à niveau et exceptions {#634-upgrade-and-exceptions}

Mise à jour du système : Consultez le guide de développement du programme de mise à niveau de Rockchip Linux. Mises à niveau de récupération : Le système AB ne prend pas en considération les mises à niveau de récupération.

#### 6.3.5 Méthodes de validation {#635-validation-methods}

##### 6.3.5.1 Succès de démarrage {#6351-successful-boot}

1. Écrivez seulement la fente A, le système bottes de la fente A. Configuration à la boot de la fente B, bottes système de la fente A. Test terminé, effacer la partition de la misc.

2. Écrire la fente A et la fente B, démarrer le système, le système actuel est la fente A. Réglez le système pour démarrer à partir de la fente B, redémarrez le système, le système actuel est la fente B. Test terminé, effacer la partition de la misc.

3. Écrivez la fente A et la fente B et réinitialisez rapidement le système 14 fois, le compteur de réessayer s'épuise et le système peut toujours démarrer à partir du système spécifié par last_boot, c.-à-d., il peut démarrer à partir de la fente A normalement. Test terminé, effacer la partition de misc

4. Écrire la fente A et la fente B, démarrer le système, le système actuel est la fente A. Réglez le système pour démarrer à partir de la fente B, redémarrez le système, le système actuel est la fente B. Définissez le système pour démarrer à partir de la fente A, redémarrez le système, le système actuel est la fente A. Test terminé, effacer la partition de la misc.

##### 6.3.5.2 Réinstallation {#6352-reset-retry}

1. Écrivez seulement la fente A, le système bottes de la fente A. Configuration à la boot de la fente B, bottes système de la fente A. Test terminé, partition en misc claire

2. Écrire la fente A et la fente B, démarrer le système, le système actuel est la fente A. Réglez le système pour démarrer à partir de la fente B, redémarrez le système, le système actuel est la fente B. Test terminé, effacer la partition de la misc.

3. La fente A et la fente B et réinitialisant rapidement le système 14 fois, le compteur de réessayer s'épuise et le système peut toujours démarrer à partir du système spécifié par last_boot, c'est-à-dire qu'il peut démarrer à partir de la fente A normalement. Test terminé, effacer la partition de misc

4. Écrire la fente A et la fente B, où le boot.img de la fente B est corrompu, démarrer le système, le système actuel

est la fente A. Réglez le système pour démarrer à partir de la fente B, redémarrez le système, le système redémarrera 7 fois, puis démarrez le système à partir de la fente A normalement. Test terminé, effacer la partition de misc

5. Écrire la fente A et la fente B, démarrer le système, le système actuel est la fente A. Réglez le système pour démarrer à partir de la fente B, redémarrez le système, le système actuel est la fente B. Définissez le système pour démarrer à partir de la fente A, redémarrez le système, le système actuel est la fente A. Test terminé, effacer la partition de la misc.

#### 6.3.6 Références {#636-references}

Rockchip-Secure-Boot2.0.md Rockchip-Secure-Boot-Application-Note.md Android Verified Boot 2.0

### 6.4 Démarrage sécurisé AVB {#64-avb-secure-boot}

#### 6.4.1 Références {#641-references}

Rockchip-Secure-Boot-Application-Note.md Android Verified Boot 2.0 Rockchip_Developer_Guide_Linux4.4_SecureBoot_CN.pdf

#### 6.4.2 Terminologie {#642-terminology}

AVB : Android Verified Boot OTP &amp; effuse : One Time Programmable Product RootKey (PRK) : la clé racine d'AVB est vérifiée par le chargeur signature, uboot &amp; trust's root key. ProduitClavier intermédiaire (PIK): Clé intermédiaire, rôle intermédiaire ProduitClavier de signature (PSK): La clé utilisée pour signer le firmware ProduitDéverrouillage de la clé (PUK): Pour déverrouiller les appareils La séparation de différentes clés et des responsabilités claires peuvent réduire le risque de fuite de clé.

#### 6.4.3 Bref exposé {#643-brief-introduction}

Ce chapitre décrit le processus de bootstrap de vérification de sécurité de Rockchip. Le processus de vérification de la sécurité est divisé en vérification de la sécurité et de l'intégrité. La vérification de sécurité est la vérification de la clé publique cryptographique, le processus est de lire le hash de la clé publique à partir du stockage sécurisé (OTP &amp; effuse), de la comparer avec le hash de la clé publique calculée pour voir si elle est la même, et ensuite la clé publique est utilisée pour déchiffrer le hash du firmware. La vérification de l'intégrité consiste à vérifier l'intégrité du firmware, le processus

est de charger le firmware à partir du stockage, puis de calculer le hachage du firmware et le hachage décrypté pour voir si c'est le même.

#### 6.4.4 Exemple de chiffrement {#644-encryption-example}

Le processus d'initiation à la vérification de sécurité du périphérique est similaire au processus de vérification du chiffrement des données dans la communication, et l'exemple peut accélérer la compréhension du processus de vérification avb. Si Alice transmet maintenant un message numérique à Bob, afin d'assurer la confidentialité, l'authenticité, l'intégrité et la non-répudiation de la transmission du message, il est nécessaire de chiffrer et de signer numériquement le message transmis, et le processus de transmission est :

1.Alice prépare les informations numériques (texte de la plainte) à transmettre;

2.Alice effectue une opération de hachage sur un message numérique pour obtenir un digest de message;

3.Alice crypte le digest du message avec sa propre clé privée pour obtenir la signature numérique d'Alice et l'attache au message numérique;

4.Alice génère au hasard une clé de chiffrement et utilise ce chiffre pour chiffrer le message à envoyer pour former un chiffrement;

5.Alice utilise la clé publique de Bob pour chiffrer la clé de chiffrement générée au hasard, et transmet la clé DES chiffrée avec le code à Bob;

6.Bob reçoit le code et la clé DES chiffrés d'Alice, et d'abord déchiffre la clé DES chiffrée avec sa propre clé privée pour obtenir la clé de chiffrement aléatoirement générée par Alice;

7.Bob déchiffre ensuite le chiffrement reçu avec une clé aléatoire pour obtenir l'information numérique en texte simple, puis rejette la clé aléatoire;

8.Bob décrypte la signature numérique d'Alice avec la clé publique d'Alice pour obtenir le digest du message;

9.Bob utilise le même algorithme de hachage pour hacher le texte simple reçu à nouveau pour obtenir un nouveau digest de message

10.Bob compare le résumé du message reçu avec le résumé du nouveau message généré, et si celui-ci est d'accord, le message reçu n'a pas été modifié. L'algorithme DES mentionné ci-dessus peut être remplacé par d'autres algorithmes, comme l'algorithme de chiffrement AES, et l'algorithme clé public-privé peut être remplacé par un algorithme RSA, le processus est le suivant:

![Chiffre source, anglais PDF p196](/assets/localized/figures/en/b1348964df2e4d566c6c.webp)

#### 6.4.5 AVB {#645-avb}

AVB est court pour Android Verified Boot, un ensemble de processus de vérification de firmware conçu par Google, principalement utilisé pour vérifier le système de démarrage et d'autres firmware. rockchip Secure Boot atteindre un ensemble complet de programme de vérification de Secure Boot en référence à AVB et la méthode de vérification utilisée dans la communication.

##### 6.4.5.1 Caractéristiques de l'AVB {#6451-avb-characteristics}

contrôle de sécurité intégrité vérifier la protection anti-retour support de partition persistante partitions enchaînées support, peut être compatible avec le démarrage, système de signature clé privée, ou oem peut enregistrer la clé privée par lui-même, mais doit être signé par PRK.

##### 6.4.5.2 Clé+signature+certificat {#6452-keysignaturecertificate}

```text
#!/bin/sh
touch temp.bin
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
testkey_prk.pem
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
testkey_psk.pem
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
testkey_pik.pem
python avbtool make_atx_certificate --output=pik_certificate.bin --subject=temp.bin --
subject_key=testkey_pik.pem --subject_is_intermediate_authority --subject_key_version 42 --
authority_key=testkey_prk.pem
python avbtool make_atx_certificate --output=psk_certificate.bin --subject=product_id.bin --
subject_key=testkey_psk.pem --subject_key_version 42 --authority_key=testkey_pik.pem
python avbtool make_atx_metadata --output=metadata.bin --
intermediate_key_certificate=pik_certificate.bin --
product_key_certificate=psk_certificate.bin
```

permanent_attributes.bin génerate:

```text
python avbtool make_atx_permanent_attributes --output=permanent_attributes.bin --
product_id=product_id.bin --root_authority_key=testkey_prk.pem
```

Parmi eux, product_id.bin doit être défini par vous-même, qui occupe 16 octets et peut être utilisé comme définition d'ID du produit. Exemple de signature boot.img:

```text
avbtool add_hash_footer --image boot.img --partition_size 33554432 --partition_name boot --
key testkey_psk.pem --algorithm SHA256_RSA4096
```

Note : La taille de la partition doit être au moins 64K plus grande que le firmware original, la taille doit être alignée 4K et pas plus grande que la taille de la partition définie dans parameter.txt. Exemple de signature sytem.img:

```text
avbtool add_hashtree_footer --partition_size 536870912 --partition_name system --image
system.img --algorithm SHA256_RSA4096 --key testkey_psk.pem
```

Générer vbmeta qui inclut metadata.bin, l'exemple de commande est le suivant :

```text
python avbtool make_vbmeta_image --public_key_metadata metadata.bin --
include_descriptors_from_image boot.img --include_descriptors_from_image system.img --
generate_dm_verity_cmdline_from_hashtree system.img --algorithm SHA256_RSA4096 --key
testkey_psk.pem  --output vbmeta.img
```

La vbmeta.img résultante est finalement écrite sur la partition correspondante, par exemple la partition vbmeta. Générer PrivateKey.pem et PublicKey.pem avec SecureBootTool.

![Chiffre d'origine, anglais PDF p198](/docs/rockchip-uboot-nextdev/assets/en-p198-figure-01.webp)

Signe permanent_attributes.bin :

```text
openssl dgst -sha256 -out permanent_attributes_cer.bin -sign PrivateKey.pem
permanent_attributes.bin
```

permanent_attributes.bin est la donnée d'authentification sécurisée pour l'ensemble du système, il doit écrire son hash pour éfuser ou OTP, ou ses données sont authentifiées en toute sécurité par le niveau précédent (précharge). Comme l'efuse est insuffisante, l'authentification de permanent_attributes.bin est authentifiée par la clé publique du précharge plus le certificat de permanent_attributes.bin. Pour les plates-formes avec OTP avec suffisamment d'espace de données sécurisé, le hachage de permanent_attributes.bin sera écrit directement à l'OTP. efuse et OTP support par plate-forme:Veuillez vous référer à la section Module pilote.

plate-forme d'efuse pub_key télécharger:

```text
fastboot stage permanent_attributes.bin
fastboot oem fuse at-perm-attr
fastboot stage permanent_attributes_cer.bin
fastboot oem fuse at-rsa-perm-attr
```

Téléchargement de la plate-forme OTP pub_key :

```text
fastboot stage permanent_attributes.bin
fastboot oem fuse at-perm-attr
```

L'ensemble du processus de signature:

![Chiffre source, anglais PDF p199](/docs/rockchip-uboot-nextdev/assets/en-p199-figure-01.webp)

##### 6.4.5.3 Verrouillage AVB {#6453-avb-lock}

```text
fastboot oem at-lock-vboot
```

Comment entrer dans Fastboot? veuillez voir la section de support de commande Fastboot.

##### 6.4.5.4 Déverrouillage AVB {#6454-avb-unlock}

Actuellement Rockchip utilise des contrôles de sécurité stricts, qui doivent être ajoutés à la defconfig correspondante.

```text
CONFIG_RK_AVB_LIBAVB_ENABLE_ATH_UNLOCK=y
```

Sinon, vous pouvez simplement entrer fastboot oem at-unlock-vboot pour déverrouiller le périphérique, et démarrer la vérification vbmeta.img, et le périphérique sera démarré avec succès même boot.img échoue. Premièrement, un PUK doit être généré :

```text
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
testkey_puk.pem
```

unlock_credential.bin est le certificat qui doit être téléchargé sur l'appareil à débloquer, et son processus de génération est le suivant:

```text
python avbtool make_atx_certificate --output=puk_certificate.bin --subject=product_id.bin --
subject_key=testkey_puk.pem --usage=com.google.android.things.vboot.unlock --
subject_key_version 42 --authority_key=testkey_pik.pem
```

Obtenez unlock_credential.bin depuis l'appareil, utilisez le script avb-challenge-verify.py pour obtenir unlock_credential.bin, exécutez la commande suivante pour obtenir unlock_credential.bin :

```text
python avbtool make_atx_unlock_credential --output=unlock_credential.bin --
intermediate_key_certificate=pik_certificate.bin --
unlock_key_certificate=puk_certificate.bin --challenge=unlock_challenge.bin --
unlock_key=testkey_puk.pem
```

Vous pouvez télécharger le certificat sur l'appareil et déverrouiller l'appareil avec la commande fastboot comme suit:

```text
fastboot stage unlock_credential.bin
fastboot oem at-unlock-vboot
```

Processus final de déverrouillage du périphérique OTP:

![Chiffre source, anglais PDF p201](/assets/localized/figures/en/6ff2c3cc0736b0715d27.webp)

Processus de déverrouillage final du périphérique effusé:

![Figure source, anglais PDF p202](/assets/localized/figures/en/cac1b8dcd78a6eebe6f7.webp)

La procédure de fonctionnement finale est la suivante:

1. L'appareil entre en mode démarrage rapide, et sur le côté de l'ordinateur, entrez

```text
fastboot oem at-get-vboot-unlock-challenge
fastboot get_staged raw_unlock_challenge.bin
```

Obtenez les données avec la version, le produit Id et 16 octets nombre aléatoire, retirez le nombre aléatoire comme unlock_challenge.bin.

1. Utilisez avbtool pour générer unlock_credential.bin, référez-vous à make_unlock.sh.

2. Introduisez les éléments suivants depuis PC

```text
fastboot stage unlock_credential.bin
fastboot oem at-unlock-vboot
```

Remarque : À ce stade, l'appareil est toujours en mode de démarrage rapide pour la première fois et ne peut être éteint, arrêté ou redémarré pendant cette période. Parce qu'après l'étape 1, l'appareil stocke le nombre aléatoire généré, si vous activez ou redémarrez, le nombre aléatoire sera perdu, et la vérification subséquente de la signature de défi échouera à cause de l'inadéquation du nombre aléatoire. Si activé :

```text
CONFIG_MISC=y
CONFIG_ROCKCHIP_EFUSE=y
CONFIG_ROCKCHIP_OTP=y
```

Il utilisera le CPUID comme numéro de défi, et le CPUID est adapté à la machine, de sorte que les données ne seront pas perdues à cause de l'arrêt, et le unlock_credential.bin généré peut être réutilisé. Il enregistre les étapes de la génération de unlock_challenge.bin et fait de unlock_credential.bin plusieurs fois. Les étapes à débloquer à nouveau sont modifiées en:

```text
fastboot oem at-get-vboot-unlock-challenge
fastboot stage unlock_credential.bin
fastboot oem at-unlock-vboot
```

1. Le périphérique entre dans l'état déverrouillé et commence à déverrouiller. make_unlock.sh se référer à

```text
#!/bin/sh
python avb-challenge-verify.py raw_unlock_challenge.bin product_id.bin
python avbtool make_unlock_credential --output=unlock_credential.bin --
intermediate_key_certificate=pik_certificate.bin --
unlock_key_certificate=puk_certificate.bin --challenge=unlock_challenge.bin --
unlock_key=testkey_puk.pem
```

Code source avb-challenge-verify.py

```text
#/user/bin/env python
"This is a test module for getting unlock_challenge.bin"
import sys
import  os
from hashlib import sha256

def challenge_verify():
    if (len(sys.argv) != 3) :
        print "Usage: rkpublickey.py [challenge_file] [product_id_file]"
        return
    if ((sys.argv[1] == "-h") or (sys.argv[1] == "--h")):
        print "Usage: rkpublickey.py [challenge_file] [product_id_file]"
        return
    try:
        challenge_file = open(sys.argv[1], 'rb')
        product_id_file = open(sys.argv[2], 'rb')
        challenge_random_file = open('unlock_challenge.bin', 'wb')
        challenge_data = challenge_file.read(52)
        product_id_data = product_id_file.read(16)
        product_id_hash = sha256(product_id_data).digest()
        print("The challege version is %d" %ord(challenge_data[0]))
        if (product_id_hash != challenge_data[4:36]) :
            print("Product id verify error!")
            return
        challenge_random_file.write(challenge_data[36:52])
        print("Success!")

    finally:
        if challenge_file:
            challenge_file.close()
        if product_id_file:
            product_id_file.close()
        if challenge_random_file:
            challenge_random_file.close()

if __name__ == '__main__':
    challenge_verify()
```

4.5.5 Activer le démarrage U L'activation d'avb nécessite une prise en charge de confiance, qui doit être configurée par U-Boot dans le fichier defconfig :

```text
CONFIG_OPTEE_CLIENT=y
CONFIG_OPTEE_V1=y
CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION=y  // Security data is stored in the security
partition
```

CONFIG_OPTEE_V1: adapté pour les plates-formes avec 312x,322x,3288,3228H,3368,3399. CONFIG_OPTEE_V2: adapté aux plates-formes avec 3326,3308. CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION : Cette macro est activée lorsque rpmb pour emmc n'est pas disponible ; elle n'est pas activée par défaut. L'activation d'avb doit être configurée dans le fichier defconfig :

```text
CONFIG_AVB_LIBAVB=y
CONFIG_AVB_LIBAVB_AB=y
CONFIG_AVB_LIBAVB_ATX=y
CONFIG_AVB_LIBAVB_USER=y
CONFIG_RK_AVB_LIBAVB_USER=y
// The above options are mandatory, the following options support AVB and A/B features, the
two features can be used separately.
CONFIG_ANDROID_AB=y //This supports A/B
CONFIG_ANDROID_AVB=y //This supports A/B
// The following macros are for efuse-only platforms
CONFIG_ROCKCHIP_PRELOADER_PUB_KEY=y
// The following macros need to be turned on for strict unlock checksums
CONFIG_RK_AVB_LIBAVB_ENABLE_ATH_UNLOCK=y
// Enable security check
CONFIG_AVB_VBMETA_PUBLIC_KEY_VALIDATE=y
// If you need the cpuid as a challenge number, enable the following macro
CONFIG_MISC=y
CONFIG_ROCKCHIP_EFUSE=y
CONFIG_ROCKCHIP_OTP=y
```

##### 6.4.5.5 Configuration du noyau {#6455-kernel-configuration}

Les listes de contrôle du système, du fournisseur, de l'oem, etc. sont chargées par le module dm-vérify du noyau, vous devez donc activer ce module. Pour activer AVB, vous devez configurer le paramètre avb sur les dts du noyau comme suit :

```text
&firmware_android {
    compatible = "android,firmware";
    boot_devices = "fe330000.sdhci";
    vbmeta {
        compatible = "android,vbmeta";
        parts = "vbmeta,boot,system,vendor,dtbo";
    };
    fstab {
        compatible = "android,fstab";
        vendor {
            compatible = "android,vendor";
            dev = "/dev/block/by-name/vendor";
            type = "ext4";
            mnt_flags = "ro,barrier=1,inode_readahead_blks=8";
            fsmgr_flags = "wait,avb";
        };
    };
};
```

Pour activer le système A/B, vous devez configurer le paramètre slotselect comme suit:

```text
firmware {
    android {
        compatible = "android,firmware";
        fstab {
            compatible = "android,fstab";
            system {
                compatible = "android,system";
                dev = "/dev/block/by-name/system";
                type = "ext4";
                mnt_flags = "ro,barrier=1,inode_readahead_blks=8";
                fsmgr_flags = "wait,verify,slotselect";
            };
            vendor {
                compatible = "android,vendor";
                dev = "/dev/block/by-name/vendor";
                type = "ext4";
                mnt_flags = "ro,barrier=1,inode_readahead_blks=8";
                fsmgr_flags = "wait,verify,slotselect";
            };
        };
    };
};
```

##### 6.4.5.6 SDK Android {#6456-android-sdk}

Ce qui suit décrit certaines des instructions de configuration sur le SDK Android. AVB Activer Activer le système BOARD_AVB_ENABLE A/B Il existe trois grandes catégories de variables : Variables qui doivent être définies par le système A/B AB_OTA_UPDATER := true AB_OTA_PARTITIONS := boot system productor BOARD_BUILD_SYSTEM_ROOT_IMAGE := true TARGET_NO_RECOVERY := true BOARD_USES_RECOVERY_AS_BOOT := true PRODUCT_PACKAGES += update_engine update_verifier Variables qui sont définies en option pour le système A/B PRODUCT_PACKAGES_DEBUG += update_engine_client Variables qui ne peuvent pas être définies dans le système A/B BOARD_RECOVERYIMAGE_PARTITION_SIZE BOARD_CACHEIMAGE_PARTITION_SIZE BOARD_CACHEIMAGE_FILE_SYSTEM_TYPE

##### 6.4.5.7 Cmdline Nouveau contenu {#6457-cmdline-new-content}

```text
Kernel command line: androidboot.verifiedbootstate=green androidboot.slot_suffix=_a dm="1
vroot none ro 1,0 1031864 verity 1 PARTUUID=b2110000-0000-455a-8000-44780000706f
PARTUUID=b2110000-0000-455a-8000-44780000706f 4096 4096 128983 128983 sha1
90d1d406caac04b7e3fbf48b9a4dcd6992cc628e 4172683f0d6b6085c09f6ce165cf152fe3523c89 10
restart_on_corruption ignore_zero_blocks use_fec_from_device PARTUUID=b2110000-0000-455a-
8000-44780000706f fec_roots 2 fec_blocks 130000 fec_start 130000" root=/dev/dm-0
androidboot.vbmeta.device=PARTUUID=f24f0000-0000-4e1b-8000-791700006a98
androidboot.vbmeta.avb_version=1.1 androidboot.vbmeta.device_state=unlocked
androidboot.vbmeta.hash_alg=sha512 androidboot.vbmeta.size=6528
androidboot.vbmeta.digest=41991c02c82ea1191545c645e2ac9cc7ca08b3da0a2e3115aff479d2df61feaccd
d35b6360cfa936f6f4381e4557ef18e381f4b236000e6ecc9ada401eda4cae
androidboot.vbmeta.invalidate_on_error=yes androidboot.veritymode=enforcing
```

Notes sur quelques paramètres :

1. Pourquoi passer le PARTUID de la vbmeta ? Pour garantir la légitimité de l'utilisation ultérieure du hasch-tree vbmeta, le noyau doit vérifier à nouveau la vbmeta, avec digest comme androidboot.vbmeta.digest.

2. skip_initramfs: le disque de démarrage est emballé dans boot.img ou non, dans le système A/B, le disque de démarrage n'est pas emballé dans boot.img, il faut passer ce paramètre en cmdline.

3. root=/dev/dm-0 active dm-vérify, spécifie le système.

4. androidboot.vbmeta.device_state: l'état de l'android vérifier.

5. androidboot.verifiedbootstate: résultats de vérification. vert: Si dans l'état LOCKED et une clé utilisée pour la vérification n'était pas définie par l'utilisateur final. jaune: Si dans l'état LOCKED et une clé utilisée pour la vérification a été définie par l'utilisateur final. orange: Si dans l'état UNLOCKED. Remarques spéciales sur le paramètre dm====1 vroot aucun ro......=" est généré:

```text
avbtool make_vbmeta_image --include_descriptors_from_image boot.img --
include_descriptors_from_image system.img --generate_dm_verity_cmdline_from_hashtree
system.img --include_descriptors_from_image vendor.img --algorithm SHA512_RSA4096 --key
testkey_psk.pem --public_key_metadata metadata.bin --output vbmeta.img
```

Lorsque avbtool génère vbmeta, ajouter --generate_dm_verity_cmdline_from_hashtree au firmware système. dm=====1 vroot aucun ro......=" sera enregistré dans vbmeta. Cette partie est spécifique à Android, si la partition ne vérifie que boot.img, vous n'avez pas besoin d'ajouter ce paramètre. Activer BOARD_AVB_ENABLE dans le SDK Android ajoutera ces informations à la vbmeta.

#### 6.4.6 Référence de la partition {#646-partition-reference}

Nouvellement ajouté partition vbmeta et partition de sécurité, partition vbmeta stocke des informations de vérification du firmware, partition de sécurité stocke des données de sécurité chiffrées.

```text
FIRMWARE_VER:8.0
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER: RK3326
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 3326
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT
CMDLINE:mtdparts=rk29xxnand:0x00002000@0x00004000(uboot),0x00002000@0x00006000(trust),0x0000
2000@0x00008000(misc),0x00008000@0x0000a000(resource),0x00010000@0x00012000(kernel),0x000020
00@0x00022000(dtb),0x00002000@0x00024000(dtbo),0x00000800@0x00026000(vbmeta),0x00010000@0x00
026800(boot),0x00020000@0x00036800(recovery),0x00038000@0x00056800(backup),0x00002000@0x0008
e800(security),0x000c0000@0x00090800(cache),0x00514000@0x00150800(system),0x00008000@0x00664
800(metadata),0x000c0000@0x0066c800(vendor),0x00040000@0x0072c800(oem),0x00000400@0x0076c800
(frp),-@0x0076cc00(userdata:grow)
uuid:system=af01642c-9b84-11e8-9b2a-234eb5e198a0
```

Définition de la partition du système A/B Référence :

```text
FIRMWARE_VER:8.1
MACHINE_MODEL:RK3326
MACHINE_ID:007
MANUFACTURER: RK3326
MAGIC: 0x5041524B
ATAG: 0x00200800
MACHINE: 3326
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT
CMDLINE:
mtdparts=rk29xxnand:0x00002000@0x00004000(uboot_a),0x00002000@0x00006000(uboot_b),0x00002000
@0x00008000(trust_a),0x00002000@0x0000a000(trust_b),0x00001000@0x0000c000(misc),0x00001000@0
x0000d000(vbmeta_a),0x00001000@0x0000e000(vbmeta_b),0x00020000@0x0000e000(boot_a),0x00020000
@0x0002e000(boot_b),0x00100000@0x0004e000(system_a),0x00300000@0x0032e000(system_b),0x001000
00@0x0062e000(vendor_a),0x00100000@0x0072e000(vendor_b),0x00002000@0x0082e000(oem_a),0x00002
000@0x00830000(oem_b),0x0010000@0x00832000(factory),0x00008000@0x842000(factory_bootloader),
0x00080000@0x008ca000(oem),-@0x0094a000(userdata)
```

#### 6.4.7 Commande de démarrage rapide {#647-fastboot-command}

Sous U-Boot, vous pouvez entrer fastboot en entrant la commande :

```text
fastboot usb 0
```

##### 6.4.7.1 Aperçu rapide des commandes {#6471-quick-overview-of-commands}

```text
fastboot flash < partition > [ < filename > ]
fastboot erase < partition >
fastboot getvar < variable > | all
fastboot set_active < slot >
fastboot reboot
fastboot reboot-bootloader
fastboot flashing unlock
fastboot flashing lock
fastboot stage [ < filename > ]
fastboot get_staged [ < filename > ]
fastboot oem fuse at-perm-attr-data
fastboot oem fuse at-perm-attr
fastboot oem fuse at-rsa-perm-attr
fastboot oem at-get-ca-request
fastboot oem at-set-ca-response
fastboot oem at-lock-vboot
fastboot oem at-unlock-vboot
fastboot oem at-disable-unlock-vboot
fastboot oem fuse at-bootloader-vboot-key
fastboot oem format
fastboot oem at-get-vboot-unlock-challenge
fastboot oem at-reset-rollback-index
```

##### 6.4.7.2 Utilisation des commandes {#6472-command-usage}

1. fastboot flash &lt; partition &gt; [ &lt; nom de fichier &gt; ] Fonction: écrire partition .

Exemple : démarrage flash fastboot boot.img

1. fastboot effacer la partition &lt; &gt; Fonction : Effacer la partition.

Exemple : démarrage rapide effacer le démarrage

1. fastboot getvar &lt; variable &gt; &#124; toutes les fonctions: Obtenir des informations sur l'appareil Exemple: fastboot getvar tous (obtenir toutes les informations sur l'appareil) Paramètres qui peuvent être apportés avec une variable:

```text
version                               /* fastboot version */
version-bootloader                    /* U-Boot version */
version-baseband
product                               /* Product Information */
serialno                              /* Serial number*/
secure                                /* Whether to enable security checking */
max-download-size                     /* maximum number of bytes supported by fastboot in a
single transfer */
logical-block-size                    /* Number of logical blocks */
erase-block-size                      /* Number of erased blocks*/
partition-type : < partition >        /* Partition type */
partition-size : < partition >        /* Partition size*/
unlocked                              /* Device lock status */
off-mode-charge
battery-voltage
variant
battery-soc-ok
slot-count                            /* Number of slots*/
has-slot: < partition >               /* Check if the partition name is in the slot*/
current-slot                          /* Currently booted slots */
slot-suffixes                         /* The current slot of the device, print its name. */
slot-successful: < _a | _b >          /* Check if the partition is properly verified and
booted*/
slot-unbootable: < _a | _b >          /* Check if the partition is set to unbootable */
slot-retry-count: < _a | _b >         /* Checkthe number of retry-counts for partition */
at-attest-dh
at-attest-uuid
at-vboot-state
```

fastboot getvar tout exemple:

```text
PS E:\U-Boot-AVB\adb> .\fastboot.exe getvar all
(bootloader) version:0.4
(bootloader) version-bootloader:U-Boot 2017.09-gc277677
(bootloader) version-baseband:N/A
(bootloader) product:rk3229
(bootloader) serialno:7b2239270042f8b8
(bootloader) secure:yes
(bootloader) max-download-size:0x04000000
(bootloader) logical-block-size:0x512
(bootloader) erase-block-size:0x80000
(bootloader) partition-type:bootloader_a:U-Boot
(bootloader) partition-type:bootloader_b:U-Boot
(bootloader) partition-type:tos_a:U-Boot
(bootloader) partition-type:tos_b:U-Boot
(bootloader) partition-type:boot_a:U-Boot
(bootloader) partition-type:boot_b:U-Boot
(bootloader) partition-type:system_a:ext4
(bootloader) partition-type:system_b:ext4
(bootloader) partition-type:vbmeta_a:U-Boot
(bootloader) partition-type:vbmeta_b:U-Boot
(bootloader) partition-type:misc:U-Boot
(bootloader) partition-type:vendor_a:ext4
(bootloader) partition-type:vendor_b:ext4
(bootloader) partition-type:oem_bootloader_a:U-Boot
(bootloader) partition-type:oem_bootloader_b:U-Boot
(bootloader) partition-type:factory:U-Boot
(bootloader) partition-type:factory_bootloader:U-Boot
(bootloader) partition-type:oem_a:ext4
(bootloader) partition-type:oem_b:ext4
(bootloader) partition-type:userdata:ext4
(bootloader) partition-size:bootloader_a:0x400000
(bootloader) partition-size:bootloader_b:0x400000
(bootloader) partition-size:tos_a:0x400000
(bootloader) partition-size:tos_b:0x400000
(bootloader) partition-size:boot_a:0x2000000
(bootloader) partition-size:boot_b:0x2000000
(bootloader) partition-size:system_a:0x20000000
(bootloader) partition-size:system_b:0x20000000
(bootloader) partition-size:vbmeta_a:0x10000
(bootloader) partition-size:vbmeta_b:0x10000
(bootloader) partition-size:misc:0x100000
(bootloader) partition-size:vendor_a:0x4000000
(bootloader) partition-size:vendor_b:0x4000000
(bootloader) partition-size:oem_bootloader_a:0x400000
(bootloader) partition-size:oem_bootloader_b:0x400000
(bootloader) partition-size:factory:0x2000000
(bootloader) partition-size:factory_bootloader:0x1000000
(bootloader) partition-size:oem_a:0x10000000
(bootloader) partition-size:oem_b:0x10000000
(bootloader) partition-size:userdata:0x7ad80000
(bootloader) unlocked:no
(bootloader) off-mode-charge:0
(bootloader) battery-voltage:0mv
(bootloader) variant:rk3229_evb
(bootloader) battery-soc-ok:no
(bootloader) slot-count:2
(bootloader) has-slot:bootloader:yes
(bootloader) has-slot:tos:yes
(bootloader) has-slot:boot:yes
(bootloader) has-slot:system:yes
(bootloader) has-slot:vbmeta:yes
(bootloader) has-slot:misc:no
(bootloader) has-slot:vendor:yes
(bootloader) has-slot:oem_bootloader:yes
(bootloader) has-slot:factory:no
(bootloader) has-slot:factory_bootloader:no
(bootloader) has-slot:oem:yes
(bootloader) has-slot:userdata:no
(bootloader) current-slot:a
(bootloader) slot-suffixes:a,b
(bootloader) slot-successful:a:yes
(bootloader) slot-successful:b:no
(bootloader) slot-unbootable:a:no
(bootloader) slot-unbootable:b:yes
(bootloader) slot-retry-count:a:0
(bootloader) slot-retry-count:b:0
(bootloader) at-attest-dh:1:P256
(bootloader) at-attest-uuid:
all: Done!
finished. total time: 0.636s
```

1. fastboot set_active &lt; fente &gt; Fonction: Définir la fente pour le redémarrage.

Exemple : démarrage rapide set_active _a

1. fonction de redémarrage rapide: redémarrer le périphérique pour le démarrage normal Exemple: redémarrage rapide

1. fastboot reboot-bootloader Fonction : Reboot l'appareil pour entrer en mode fastboot.

Exemple : redémarrage rapide-démarrage

1. fastboot flashing deverrouillage Fonction: Débloquer l'appareil et permettre le téléchargement de firmware Exemple: fastboot flashing deverrouillage

1. fastboot clignotant fonction: Verrouiller l'appareil, interdire le chargement de la dow Exemple: fastboot clignotant verrou

1. fastboot stage [ &lt; filename &gt; ] Fonction : Télécharger les données sur la mémoire côté périphérique, l'adresse de démarrage de la mémoire est CONFIG_FASTBOOT_BUF_ADDR.

Exemple : stade de démarrage rapide permanent_attributes.bin

1. fastboot get_staged [ &lt; nom de fichier &gt; ] Fonction : Obtenir des données du côté de l'appareil Exemple : fastboot get_staged raw_unlock_challenge.bin

1. fastboot oem fusible at-perm-attr Fonction: écrire permanent_attributes.bin et hachage Exemple: fastboot stage permanent_attributes.bin fastboot oem fusible at-perm-attr

1. fastboot oem fusible at-perm-attr-data Fonction : ne gravez que permanent_attributes.bin dans la zone de stockage sécurisée (RPMB) Exemple : fastboot stage permanent_attributes.bin fastboot oem fusible at-perm-attr-data

1. oem rapide à la demande de l'entreprise

2. réponse rapide à la mise en place

3. fastboot oem at-lock-vboot Fonction: Verrouiller l'appareil Exemple: fastboot oem at-lock-vboot

1. fastboot oem at-unlock-vboot Fonction: Déverrouiller l'appareil, maintenant compatible avec le déverrouillage authentifié Exemple: fastboot oem at-get-vboot-unlock-challenge fastboot get_staged raw_unlock_challenge.bin ./make_unlock.sh(voir make_unlock.sh ) fastboot stage unlock_credential.bin fastboot oem at-unlock-vboot

1. fastboot oem fusible at-bootloader-vboot-key Fonction: télécharger bootloader key hash Exemple: fastboot stage bootloader-pub-key.bin fastboot oem fusible at-bootloader-vboot-key

1. fastboot oem format Fonction: reformater les partitions, l'information de partition dépend de $ partitions Exemple: fastboot oem format

1. fastboot oem at-get-vboot-unlock-challenge Fonction: déverrouillage authentifié, besoin d'obtenir des données de défi de déverrouillage Exemple: veuillez vous référer à 16. fastboot oem at-unlock-vboot

1. fastboot oem at-reset-rollback-index Fonction: Réinitialisez les données de runback de l'appareil Exemple: fastboot oem at-reset-rollback-index

1. fastboot oem at-disable-unlock-vboot Fonction : Désactive la commande fastboot oem at-unlock-vboot.

Exemple : fastboot oem at-disable-unlock-vboot

#### 6.4.8 Téléchargement du firmware {#648-firmware-downloading}

Voici l'outil de téléchargement du firmware de Windows

![Chiffre source, anglais PDF p213](/docs/rockchip-uboot-nextdev/assets/en-p213-figure-01.webp)

A/B Téléchargement du système

![Chiffre source, anglais PDF p214](/docs/rockchip-uboot-nextdev/assets/en-p214-figure-01.webp)

#### 6.4.9 Préchargeur vérifié {#649-pre-loader-verified}

Veuillez vous référer à la rubrique «Rockchip-Secure-Boot-Application-Note.md»

![Chiffre d'origine, anglais PDF p215](/docs/rockchip-uboot-nextdev/assets/en-p215-figure-01.webp)

#### 6.4.10 Bouton en U vérifié {#6410-u-boot-verified}

Processus de vérification des appareils du BTP :

Processus de vérification de l'appareil d'effusage :

#### 6.4.11 Démarrement de vérification du système {#6411-system-verification-boot}

![Chiffre source, anglais PDF p220](/docs/rockchip-uboot-nextdev/assets/en-p220-figure-02.webp)

e système se met en marche vers le noyau, qui analyse d'abord les paramètres de la ligne cmd passés par U-Boot pour vérifier si les boots système avec dm-vérify, puis charge et permet le service du système fs_mgr. fs_mgr vérifie que le firmware est chargé en fonction du paramètre fsmgr_flags. L'arborescence de hachage du firmware &amp; est stockée dans vbmeta.img avec les paramètres suivants avb: charge et vérifie la partition en mode avb slotselect: Le slotselect est pour A/B, et sera chargé avec le paramètre -.slot_suffix=_a-_a- dans la ligne cmd.

#### 6.4.12 AVB Linux {#6412-linux-avb}

Le présent document décrit le processus d'exploitation et de vérification de l'AVB basé sur l'environnement linux.

##### 6.4.12.1 Débit de travail {#64121-operating-workflow}

1. Générer un firmware complet

2. Générer PrivateKey.pem et PublicKey.pem en utilisant SecureBootConsole avec rk_sign_tool avec les commandes suivantes

```text
rk_sign_tool cc --chip 3399
rk_sign_tool kk --out .
```

3. touche de charge

```text
rk_sign_tool lk --key privateKey.pem --pubkey publicKey.pem
```

4. Chargeur de signature

```text
rk_sign_tool sl --loader loader.bin
```

5. Signature uboot.img &amp; trust.img

```text
rk_sign_tool si --img uboot.img
rk_sign_tool si --img trust.img
```

6. préparation du firmware de signature avb : préparer temp.bin vide, product_id.bin 16 octets, boot.img à signer et exécuter le code suivant

```text
#!/bin/bash
touch temp.bin
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
testkey_prk.pem
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
testkey_psk.pem
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -outform PEM -out
testkey_pik.pem
python avbtool make_atx_certificate --output=pik_certificate.bin --subject=temp.bin --
subject_key=testkey_pik.pem --subject_is_intermediate_authority --subject_key_version 42 --
authority_key=testkey_prk.pem
python avbtool make_atx_certificate --output=psk_certificate.bin --subject=product_id.bin --
subject_key=testkey_psk.pem --subject_key_version 42 --authority_key=testkey_pik.pem
python avbtool make_atx_metadata --output=metadata.bin --
intermediate_key_certificate=pik_certificate.bin --
product_key_certificate=psk_certificate.bin
python avbtool make_atx_permanent_attributes --output=permanent_attributes.bin --
product_id=product_id.bin --root_authority_key=testkey_prk.pem
python avbtool add_hash_footer --image boot.img --partition_size 33554432 --partition_name
boot --key testkey_psk.pem --algorithm SHA256_RSA4096
python avbtool make_vbmeta_image --public_key_metadata metadata.bin --
include_descriptors_from_image boot.img --algorithm SHA256_RSA4096 --key testkey_psk.pem  --
output vbmeta.img
openssl dgst -sha256 -out permanent_attributes_cer.bin -sign PrivateKey.pem
permanent_attributes.bin
```

générer vbmeta.img, permanent_attributes_cer.bin, permanent_attributes.bin. Cette étape signe boot.img......

7.Firmware téléchargement

```text
rkdeveloptool db loader.bin
rkdeveloptool ul loader.bin
rkdeveloptool gpt parameter.txt
rkdeveloptool wlx uboot uboot.img
rkdeveloptool wlx trust trust.img
rkdeveloptool wlx boot boot.img
rkdeveloptool wlx system system.img
```

Pour rkdevelopmenttool, veuillez vous référer àhttps://github.com/rockchip-linux/rkdeveloptool&gt;

1. Télécharger la plate-forme OTP permanent_attributes_cer.bin, permanent_attributes.bin disponible:

```text
fastboot stage permanent_attributes.bin
fastboot oem fuse at-perm-attr
```

plate-forme disponible:

```text
fastboot stage permanent_attributes.bin
fastboot oem fuse at-perm-attr
fastboot stage permanent_attributes_cer.bin
fastboot oem fuse at-rsa-perm-attr
```

1. téléchargement d'efuse (l'outil d'efuse est disponible uniquement dans la version de windows pour le moment), sélectionnez un chargeur spécifique, sélectionnez l'appareil correspondant et cliquez sur Démarrer le téléchargement.

![Chiffre source, anglais PDF p223](/assets/localized/figures/en/f8b8688f7278799a58ac.webp)

1. Téléchargement de la clé publique de la plate-forme OTP Veuillez vous référer à Rockchip-Secure-Boot-Application-Note.md

##### 6.4.12.2 Processus de vérification {#64122-verification-process}

[TODO]

### 6.5 Mise à jour et démarrage SD {#65-sd-boot-and-upgrade}

#### 6.5.1 Brève introduction {#651-brief-introduction}

Rockchip classifie désormais les cartes SD en cartes SD, cartes de mise à niveau SD, cartes de démarrage SD et cartes de réparation SD. Vous pouvez télécharger le update.img sur la carte SD via la puce Rockchip en créant un outil de mise à jour-disque pour créer différents types de cartes

| Catégorie de carte SD | Fonction |
| --- | --- |
| Carte SD régulière | Dispositifs de stockage communs |
| Carte de mise à jour SD | Le périphérique démarre de la carte SD à la récupération, qui est responsable de la mise à jour du firmware dans le sd à la mémoire de l'appareil. |
| Carte de démarrage SD | Bottes de périphérique directement à partir de la carte SD |
| Carte de réparation SD | Copier le micrologiciel depuis la carte SD vers la mémoire de l'appareil, en commençant par le pré-chargeur. |

#### 6.5.2 Catégorie de carte SD {#652-sd-card-category}

##### 6.5.2.1 Carte SD régulière {#6521-regular-sd-card}

Une carte SD régulière est utilisée exactement comme un PC, et peut être utilisée comme espace de stockage normal dans les systèmes U-Boot et Kernel sans aucun outil pour faire quoi que ce soit avec la carte SD.

##### 6.5.2.2 Carte de mise à jour SD {#6522-sd-upgrade-card}

Carte de mise à niveau SD est faite par l'outil de RK pour réaliser la mise à niveau du firmware de carte SD au stockage local (par exemple. eMMC, nand flash). La mise à niveau de carte SD est une méthode de mise à niveau du firmware qui peut être détachée du PC ou du réseau. Plus précisément, le code de démarrage de carte SD est écrit dans la zone réservée de la carte SD, puis le firmware est copié sur la partition visible de la carte SD, lorsque les boots de contrôle maître de la carte SD, le code de démarrage de carte SD et le code de mise à niveau téléchargeront le firmware vers le stockage principal local. En même temps, la carte de mise à niveau SD prend en charge les tests PCBA et la copie des fichiers de démonstration. Ces fonctions de la carte de mise à niveau SD peuvent rendre la mise à niveau du firmware indépendant du PC et améliorer l'efficacité de production. Si vous devez seulement mettre à jour le firmware et les fichiers de démonstration sur la carte SD, vous pouvez suivre les étapes ci-dessous pour terminer le processus:

1. Copier le firmware dans le répertoire racine de la carte SD et le renommer sdupdate.img

2. Copiez le fichier de démonstration dans le répertoire de démonstration du répertoire racine de la carte SD. Format de carte de mise à niveau amorçable SD (pas GPT)

| Décalage | Segment de données |
| --- | --- |
| secteur de disque 0 | MBR |
| secteur 64-4M | IDBLOCK(Flag de démarrage défini à 0) |
| 4M-8M | Paramètre |
| 12M-16M | uboot |
| 16M-20M | confiance |
| ...... | Autres |
| ...... | Ressources |
| ...... | noyau |
| ...... | recouvrement |
| Chambre gauche | Magasins de Fat32 update.img |

Format de carte de mise à niveau amorçable SD (GPT)

| Décalage | Segment de données |
| --- | --- |
| secteur de disque 0 | MBR |
| secteur du disque 1-34 | partition GPT |
| secteur 64-4M | IDBLOCK(Flag de démarrage défini à 0) |
| 4M-8M | Paramètre |
| ...... | uboot |
| ...... | confiance |
| ...... | Autres |
| ...... | Ressources |
| ...... | noyau |
| ...... | recouvrement |
| Chambre gauche | Magasins de Fat32 update.img |

##### 6.5.2.3 Carte de démarrage SD {#6523-sd-boot-card}

La carte de démarrage SD est faite par l'outil de RK pour réaliser le démarrage directement à partir de la carte SD, ce qui facilite grandement l'utilisateur à mettre à jour et démarrer un nouveau firmware sans avoir à télécharger le firmware dans le stockage de l'appareil. La réalisation spécifique est de réduire le firmware dans la carte SD et d'utiliser la carte SD comme stockage principal. Lorsque le contrôle maître commence à partir de la carte SD, le firmware et les fichiers temporaires sont stockés sur la carte SD,

et il peut fonctionner normalement avec ou sans le stockage maître local. Actuellement, il est principalement utilisé pour le démarrage du système de périphérique à partir de la carte SD, ou pour les tests PCBA.

Note: Le test PCBA est seulement une fonction sous récupération, il peut être utilisé pour carte SD upgrad et carte de démarrage SD. Format de carte de démarrage SD (pas GPT)

| Décalage | Segment de données |
| --- | --- |
| secteur de disque 0 | MBR |
| secteur 64-4M | IDBLOCK(Flag de démarrage défini à 0) |
| 4M-8M | Paramètre |
| 8M-12M | uboot |
| 12M-16M | confiance |
| ...... | Autres |
| ...... | Ressources |
| ...... | démarrage |
| ...... | noyau |
| ...... | recouvrement |
| ...... | système |
| ...... | utilisateur |

Format de carte de démarrage SD (GPT)

| Décalage | Segment de données |
| --- | --- |
| secteur de disque 0 | MBR |
| secteur du disque 1-34 | partition GPT |
| secteur 64-4M | IDBLOCK(Flag de démarrage défini à 1) |
| ...... | uboot |
| ...... | Boot |
| ...... | confiance |
| ...... | Ressources |
| ...... | noyau |
| ...... | recouvrement |
| ...... | système |
| ...... | fournisseur |
| ...... | oem |
| ...... | utilisateur |
| le dernier secteur 33 disques | Sauvegarde GPT |

##### 6.5.2.4 Carte de réparation SD {#6524-sd-repair-card}

La carte de réparation SD est similaire à la fonction de carte de mise à niveau SD, mais la mise à niveau du firmware est faite par le miniloader. D'abord l'outil écrit le code de démarrage à la zone réservée de la carte SD, puis il copie le firmware aux partitions visibles de la carte SD, et quand le maître est démarré à partir de la carte SD, le code de mise à niveau de la carte SD met à niveau le firmware au stockage principal local. Il est principalement utilisé lorsque le firmware du périphérique est endommagé et la carte SD peut réparer le périphérique. Format de carte de réparation SD (pas GPT)

| Décalage | Segment de données |
| --- | --- |
| secteur de disque 0 | MBR |
| secteur 64-4M | IDBLOCK(Flag de démarrage défini à 2) |
| 4M-8M | Paramètre |
| 8M-12M | uboot |
| 12M-16M | confiance |
| ...... | Autres |
| ...... | Ressources |
| ...... | démarrage |
| ...... | noyau |
| ...... | recouvrement |
| ...... | système |
| ...... | utilisateur |

Format de carte SD repayée(GPT)

| Décalage | Segment de données |
| --- | --- |
| secteur de disque 0 | MBR |
| secteur du disque 1-34 | Partition GPT |
| secteur 64-4M | IDBLOCK(Flag de démarrage défini à 2) |
| ...... | uboot |
| ...... | Boot |
| ...... | confiance |
| ...... | Ressources |
| ...... | noyau |
| ...... | recouvrement |
| ...... | système |
| ...... | fournisseur |
| ...... | oem |
| ...... | utilisateur |
| 33 derniers secteurs | Sauvegarde GPT |

#### 6.5.3 Logo du firmware {#653-firmware-logo}

Les cartes SD sont utilisées comme une variété de fonctions différentes et feront quelques marques à l'intérieur de la carte sd. Dans le secteur 64 de la carte SD, si le drapeau de départ (numéro magique) est 0xFCDC8C3B, alors c'est une carte spéciale qui lira le firmware de la carte SD et démarrera l'appareil. Sinon, il sera traité comme une carte SD normale. Dans le secteur (64 + 616octets), les différents logos de cartes sont stockés. Il existe actuellement trois types de services:

| Logo de la carte | Catégorie de carte |
| --- | --- |
| 0 | Carte de mise à niveau SD ou carte de test PCBA |
| 1 | Carte de démarrage SD |
| 2 | Carte de réparation SD |

#### 6.5.4 Processus de démarrage {#654-boot-process}

Le processus de démarrage de la carte SD peut être divisé en processus de démarrage pré-chargeur et processus de démarrage uboot. Les deux processus doivent charger et détecter la carte SD et le drapeau Startup dans le bloc IDB de la carte SD, et effectuera différentes fonctions selon ces drapeaux. Le processus est le suivant :

![Chiffre source, anglais PDF p229](/assets/localized/figures/en/ccf38edba5f60e5e1241.webp)

##### 6.5.4.1 Démarrage du préchargeur {#6541-pre-loader-boot}

![Chiffre source, anglais PDF p230](/assets/localized/figures/en/789c5045b14de5d43b7b.webp)

Maskrom trouve d'abord une copie du micrologiciel miniloader disponible (vous pouvez déterminer le support de stockage de démarrage supporté par Maskrom à partir du TRM et les prioriser, maskrom scanne le stockage disponible pour le micrologiciel), puis saute au miniloader. miniloader ré-aligne le périphérique de stockage, et s'il détecte une carte SD, il détecte si la carte SD contient le firmware format IDB. Si la carte SD est détectée, vérifiez si la carte SD contient le firmware au format IDB. Si oui, déterminez le drapeau de la carte. Si la carte SD est disponible et que le bit de drapeau est '0' ou '1', alors lisez le firmware U-Boot de la carte SD et chargez et démarrez le U-Boot, si le drapeau est '2', puis entrez le processus de réparation de la carte et mettez à jour le firmware sous le chargeur. Le processus normal de démarrage est de scanner pour d'autres stockages et charger et démarrer le prochain niveau de chargeur.

##### 6.5.4.2 Boot U-Boot {#6542-u-boot-boot}

![U-Boot flux de démarrage SD, PDF français p232](/docs/rockchip-uboot-nextdev/assets/en-p232-uboot-flow-vector.webp)

![U-Boot SD flux de démarrage continue, PDF anglais p233](/docs/rockchip-uboot-nextdev/assets/en-p233-uboot-flow-vector.webp)

Carte de mise à jour SD : U-Boot re-recherche le périphérique de stockage, si la carte SD est détectée, vérifiez si la carte SD contient le firmware au format IDB. Si oui, alors déterminez si le drapeau de biais de carte est 0 et ajoutez 'sdfwupdate' à la ligne cmd passée au noyau. Enfin, lisez la partition de la carte SD, lisez le mode de démarrage de la carte, si c'est le mode de récupération, chargez et commencez la récupération. Carte de démarrage SD : U-Boot re-recherche le périphérique de stockage, si elle détecte la carte SD, il vérifiera si la carte SD contient le firmware au format IDB, si oui, alors déterminera si le drapeau de la carte est 1. Enfin, lisez la partition de la carte SD et lisez le mode de démarrage de la carte, si c'est la récupération, chargez la récupération de démarrage, si c'est le mode normal, chargez le noyau de démarrage.

##### 6.5.4.3 Récupération et PCBA {#6543-recovery-and-pcba}

Pour plus de détails, veuillez consulter le guide d'utilisation de Rockchip Recovery V1.03.pdf

#### 6.5.5 Remarques {#655-notes}

U-Boot doit configurer CONFIG_RKPARM_PARTITION lors de la fabrication de micrologiciels non GPT. Lors de la création de la carte de mise à jour SD, update.img doit contenir MiniloaderAll.bin, parameter.txt, uboot.img, trust.img, misc.img, resource.img, recovery.img, ou bien le update.img ne pourra pas écrire MBR.

## 7. Chapitre 7 Configuration Trimming {#7-chapter-7-configuration-trimming}

TODO

## 8. Chapitre-8 Outils de débogage {#8-chapter-8-debugging-tools}

Cette section est consacrée à certains des outils de débogage utilisés dans l'étape U-Boot, y compris l'utilisation de commandes, de scripts, d'options de configuration, d'impression de démarrage, etc.

### 8.1 DÉBUG {#81-debug}

Fonction : Permet l'impression debug() globale. Ceci peut être activé en ajoutant une macro définition à rkxxx_common.h pour chaque plateforme :

```text
#define DEBUG
```

### 8.2 Appel d'urgence {#82-initcall}

Fonction : Affiche le processus de démarrage. Le démarrage de U-Boot est essentiellement une série d'appels initcall, changeant debug() à printf() dans la fonction initcall_run_list().

Exemple :

```text
U-Boot 2017.09-01725-g03b8d3b-dirty (Jul 06 2018 - 10:08:27 +0800)

initcall: 0000000000214388
initcall: 0000000000214724
Model: Rockchip RK3399 Evaluation Board
initcall: 0000000000214300
DRAM:  initcall: 0000000000203f68
initcall: 0000000000214410  // Combine with disassembly to find the function corresponding
to the address
initcall: 00000000002140dc
....
3.8 GiB
initcall: 00000000002143b8
....
Relocation Offset is: f5c03000
initcall: 00000000f5e176bc
initcall: 00000000002146a4 (relocated to 00000000f5e176a4)
initcall: 0000000000214668 (relocated to 00000000f5e17668)

...
```

### 8.3 Commandement des OI {#83-io-command}

Fonction : lit et écrit la mémoire.

```text
// read
md - memory display
Usage: md [.b, .w, .l, .q] address [# of objects]

// write
mw - memory write (fill)
Usage: mw [.b, .w, .l, .q] address value [count]
```

Lis l'opération.

Exemple : affiche 0x10 données consécutives commençant à l'adresse 0x76000000.

```text
=> md.l 0x76000000 0x10
76000000: fffffffe ffffffff ffffffff ffffffff    ................
76000010: ffffffdf ffffffff feffffff ffffffff    ................
76000020: ffffffff ffffffff ffffffff ffffffff    ................
76000030: ffffffff ffffffff ffffffff ffffffff    ................
```

Écrire l'opération.

Exemple: Attribuer 0x1234 à l'adresse 0x76000000;

```text
=> mw.l 0x76000000 0xffff1234 // Higher 16 bits have mask
=> md.l 0x76000000 0x10       // readback
76000000: ffff1234 ffffffff ffffffff ffffffff    ................
76000010: ffffffdf ffffffff feffffff ffffffff    ................
76000020: ffffffff ffffffff ffffffff ffffffff    ................
76000030: ffffffff ffffffff ffffffff ffffffff    ................
```

### 8.4 Commandement de l'OIMEM {#84-iomem-command}

Fonction : Lisez la mémoire. Plus flexible que la commande md, obtient des informations d'adresse de base en analysant automatiquement les nœuds DTS.

```text
=> iomem
iomem - Show iomem data by device compatible

Usage:
// @<compatible>: Keyword matching for the compatible part of the node
iomem <compatible> <start offset>  <end offset>
eg: iomem -grf 0x0 0x200
```

Exemple : RK3228 lit les données de 0x00 à 0x20 dans GRF :

```text
// The keyword “-grf” is used here to distinguish it from “rockchip, rk3288-pmugrf”.
=> iomem -grf 0x0 0x20
rockchip,rk3228-grf:
11000000:  00000000 00000000 00004000 00002000
11000010:  00000000 00005028 0000a5a5 0000aaaa
11000020:  00009955
```

### 8.5 Commande I2C {#85-i2c-command}

Fonction: lire/écrire i2c device .

```text
=> i2c
i2c - I2C sub-system

Usage:
i2c dev [dev] - show or set current I2C bus
i2c md chip address[.0, .1, .2] [# of objects] - read from I2C device
i2c mw chip address[.0, .1, .2] value [count] ‐ write to I2C device (fill)
......
```

Lis l'opération.

Exemple :

```text
=> i2c dev 0                     //  Switch to i2c0 (just specify once)
Setting bus to 0

=> i2c md 0x1b 0x2e 0x20         //  The i2c device address is 1b (7-bit address) and reads
0x20 consecutive register values starting at 0x2e
002e: 11 0f 00 00 11 0f 00 00 01 00 00 00 09 00 00 0c    ................
003e: 00 0a 0a 0c 0c 0c 00 07 07 0a 00 0c 0c 00 00 00    ................
```

Écrire l'opération.

Exemple :

```text
=> i2c dev 0                     // Switch to i2c0 (just specify once)
Setting bus to 0

=> i2c mw 0x1b 0x2e 0x10         // The i2c device address is 1b (7-bit address), and the
0x2e register is assigned the value 0x10
=> i2c md 0x1b 0x2e 0x20         // readback
002e: 10 0f 00 00 11 0f 00 00 01 00 00 00 09 00 00 0c    ................
003e: 00 0a 0a 0c 0c 0c 00 07 07 0a 00 0c 0c 00 00 00    ................
```

### 8.6 Commandement GPIO {#86-gpio-command}

Fonction: lecture/écriture entrée/sortie de la broche

```text
=> gpio
gpio - query and control gpio pins

Usage:
gpio <input|set|clear|toggle> <pin>
    - input/set/clear/toggle the specified pin
gpio status [-a] [<bank> | <pin>]  - show [all/claimed] GPIOs
```

Vérifier l'état de la broche: par exemple RV1126

```text
=> gpio status -a
Bank A:
A0: input: 0 [ ]
A1: output: 1 [ ]
A2: input: 1 [ ]
...
A29: unused: 1 [ ]
A30: unknown
A31: unused: 0 [ ]
...
D6: input: 0 [ ]
D7: output: 1 [x] vcc18-lcd-n.gpio
...
D31: input: 0 [ ]

Bank E:
E0: input: 0 [ ]
E1: input: 0 [ ]
```

Entrée de la broche & #160;:

```text
=> gpio input A7
```

produit de pin AINCIFIQUE :

```text
=> gpio clear A7
```

sortie de pin ACTIF:

```text
=> gpio set A7
```

Interrupteur d'état de broche: p.ex. A7: entrée: 0 à A7: sortie: 1

```text
=> gpio toggle A7
```

### 8.7 Commandement FDT {#87-fdt-command}

Fonction : Imprime le contenu de la DTB.

```text
=> fdt
fdt - flattened device tree utility commands

Usage:
fdt addr [-c]  <addr> [<length>]    - Set the [control] fdt location to <addr>
fdt print  <path> [<prop>]          - Recursive print starting at <path>
fdt list   <path> [<prop>]          - Print one level starting at <path>
......
NOTE: Dereference aliases by omitting the leading '/', e.g. fdt print ethernet0.
```

Les deux commandes suivantes peuvent vider complètement l'arbre de l'appareil :

```text
=> fdt addr $fdt_addr_r   // Specify fdt address
=> fdt print              // Print out the entire contents of the fdt
```

### 8.8 Commandement MMC {#88-mmc-command}

Fonction: lecture/écriture du périphérique MMC, commutation. Vue des périphériques MMC :

```text
=> mmc info
Device: dwmmc@ff0f0000                  // device node
Manufacturer ID: 15
OEM: 100
Name: 8GME4
Timing Interface: High Speed            // Speed Mode
Tran Speed: 52000000                    // current speed
Rd Block Len: 512
MMC version 5.1
High Capacity: Yes
Capacity: 7.3 GiB                       // storage capacity
Bus Width: 8-bit                        // Bus width
Erase Group Size: 512 KiB
HC WP Group Size: 8 MiB
User Capacity: 7.3 GiB WRREL
Boot Capacity: 4 MiB ENH
RPMB Capacity: 512 KiB ENH
```

Commutateur de périphérique MMC:

```text
=> mmc dev 0                            // Switch to eMMC
=> mmc dev 1                            // Switch to sd card
```

Le dispositif MMC lit et écrit :

```text
mmc read addr blk# cnt
mmc write addr blk# cnt
mmc erase blk# cnt
Example:
=> mmc read 0x70000000 0 1    // Read the first block of the MMC device, data size - 1
sector, into memory 0x70000000
=> mmc write 0x70000000 0 1   // Write 1 sector of data from memory 0x70000000 to the first
block of memory
=> mmc erase 0 1              // Erase 1 sector of data from the first block of memory.
```

Si le périphérique MMC lit ou écrit anormalement, vous pouvez rapidement le localiser en suivant ces étapes simples : Change debug() to printf() in drivers/mmc/dw_mmc.c et recompile et télécharge. Afficher les informations d'impression du périphérique MMC : Si la dernière impression est Envoyer CMD0, veuillez vérifier l'alimentation matérielle, connexion à broches ; vérifier si le logiciel IOMUX est coupé par une autre IP ; Si la dernière impression est Envoyer CMD8, dans la section Logiciel de sécurité, configurer le périphérique MMC pour permettre l'accès au stockage sécurisé ; Si toutes les commandes d'initialisation ont passé et la dernière impression est Envoyer CMD18, vérifier si la capacité de l'alimentation près du côté MMC est suffisante (peut se remplacer par un condensateur plus grand), vérifier le logiciel (peut réduire la fréquence de l'horloge) ou essayer de changer le mode de vitesse du dispositif MMC.

### 8.9 Temps d'attente {#89-timestamp}

Fonction : Ajoute un horodatage (temps relatif) au message d'impression U-Boot.

```text
CONFIG_BOOTSTAGE_PRINTF_TIMESTAMP
```

Exemple :

```text
[    0.259266] U-Boot 2017.09-01739-g856f373-dirty (Jul 10 2018 - 20:26:05 +0800)
[    0.260596] Model: Rockchip RK3399 Evaluation Board
[    0.261332] DRAM:  3.8 GiB
Relocation Offset is: f5bfd000
Using default environment

[    0.354038] dwmmc@fe320000: 1, sdhci@fe330000: 0
[    0.521125] Card did not respond to voltage select!
[    0.521188] mmc_init: -95, time 9
[    0.671451] switch to partitions #0, OK
[    0.671500] mmc0(part 0) is current device
[    0.675507] boot mode: None
[    0.683738] DTB: rk-kernel.dtb
[    0.706940] Using kernel dtb
......
```

L'horodatage n'imprime que l'heure du chronomètre actuel, pas le timing à partir de 0. Donc, l'horodatage n'imprime que le temps relatif, pas le temps absolu.

### 8.10 Arbre DM {#810-dm-tree}

Fonction : Voir l'état de la liaison et de la sonde entre tous les pilotes de périphériques.

```text
=> dm tree

 Class      Probed        Driver               Name
----------------------------------------------------------
 root       [ + ]   root_driver                root_driver
 syscon     [   ]   rk322x_syscon              |-- syscon@11000000
 serial     [ + ]   ns16550_serial             |-- serial@11030000 *
 clk        [ + ]   clk_rk322x                 |-- clock-controller@110e0000
 sysreset   [   ]   rockchip_sysreset          |   |-- sysreset
 reset      [   ]   rockchip_reset             |   `-- reset
 mmc        [ + ]   rockchip_rk3288_dw_mshc    |-- dwmmc@30020000 *
 blk        [ + ]   mmc_blk                    |   `-- dwmmc@30020000.blk *
 ram        [   ]   rockchip_rk322x_dmc        |-- dmc@11200000
 serial     [ + ]   ns16550_serial             |-- serial@11020000
 i2c        [ + ]   i2c_rockchip               |-- i2c@11050000
 ......
```

Imprimer Signification : lister tous les pilotes-dispositifs qui ont terminé la liaison. Lister les affiliations entre tous les pilotes uclass-device [ + ] signifie que le pilote actuel a complété la sonde * Indique que le pilote de périphérique actuel vient de la DTB U-Boot, sinon il vient du noyau DTB.

### 8.11 Classe U DM {#811-dm-uclass}

Fonction: Voir tous les appareils sous une certaine classe uclass.

```text
=> dm uclass

uclass 0: root
- * root_driver @ 7be54c88, seq 0, (req -1)

uclass 11: adc
- * saradc@ff100000 @ 7be56220, seq 0, (req -1)
......
uclass 40: backlight
- * backlight @ 7be81178, seq 0, (req -1)
uclass 77: key
-   rockchip-key @ 7be811f0
......
```

### 8.12 Stacktrace.sh {#812-stacktracesh}

Analysez le site d'avorter, dump_stack() en utilisant le mécanisme de retour de la pile d'appel. Veuillez consulter la section Architecture RK.

### 8.13 Cas d ' accident du système {#813-system-crash}

Fonction: Imprimer la scène CPU actuelle et la pile d'appel, adapté pour une utilisation lorsque le système est bloqué. Le port série va jeter des informations similaires comme avorter toutes les 5s.

```text
CONFIG_ROCKCHIP_DEBUGGER
```

Obtenez les informations de la pile d'appel et puis utilisez le script empiltrace pour le convertir. Veuillez consulter la section Architecture RK.

### 8.14 Contrôle CRC {#814-crc-check}

Fonction: Contrôle l'intégrité du firmware au format RK. L'en-tête de l'image du format RK contient le CRC32 de l'image entière, qui peut être utilisé pour vérifier l'intégrité du firmware en ouvrant la macro suivante

```text
CONFIG_ROCKCHIP_CRC
```

Exemple :

```text
=Booting Rockchip format image=
kernel image CRC32 verify... okay.      // kernel verifies success (or prints “fail!” if it
fails)
boot image CRC32 verify... okay.        // boot verifies success (prints “fail!” if it
fails)
kernel   @ 0x02080000 (0x01249808)
ramdisk  @ 0x0a200000 (0x001e6650)
## Chapter-8 Flattened Device Tree blob at 01f00000
   Booting using the fdt blob at 0x1f00000
  'reserved-memory' secure-memory@20000000: addr=20000000 size=10000000
   Loading Ramdisk to 08019000, end 081ff650 ... OK
   Loading Device Tree to 0000000008003000, end 0000000008018c97 ... OK
Adding bank: start=0x00200000, size=0x08200000
Adding bank: start=0x0a200000, size=0xede00000
Starting kernel ...
```

### 8.15 Vérification HSH {#815-hash-check}

Fonction: Vérifiez l'intégrité du firmware au format Android.

```text
ANDROID_BOOT_IMAGE_HASH
```

Lorsque cette configuration est activée, l'intégrité du firmware est vérifiée lors du chargement du firmware au format Android. Pour certaines raisons historiques, si la configuration ci-dessus ne vérifie pas correctement le firmware, essayez d'activer simultanément la configuration suivante:

```text
HASH_ROCKCHIP_LEGACY
```

### 8.16 Modifier la capacité de DDR {#816-modify-ddr-capacity}

Le code d'initialisation DDR pendant le démarrage passe la capacité DDR à U-Boot, qui va supprimer une mémoire sûre avant de la passer au noyau. L'utilisateur peut modifier la capacité de DDR pour passer au noyau pendant l'étape U-Boot. Exemple de réussite :

```text
......
// The block of available memory passed to the kernel (with the safe memory block removed).
Adding bank: 0x00200000 - 0x08400000 (size: 0x08200000)
Adding bank: 0x0a200000 - 0x40000000 (size: 0x35e00000)
Total: 895.411 ms

Starting kernel ...
[    0.000000] Booting Linux on physical CPU 0x0
```

Lieu du code :

```text
./arch/arm/mach-rockchip/param.c
```

Modifier l'emplacement:

```text
struct memblock *param_parse_ddr_mem(int *out_count)
{
    ......

    // Here is the capacity information that ddr passes to U-Boot.
    // Because of the possibility of discontinuous addresses, they are passed in blocks,
specifying the starting address and size of each memory block separately.
    // PS: It's usually contiguous memory and won't need to be chunked.
    for (i = 0, n = 0; i < count; i++, n++) {
        // For example, for a 2GB capacity (contiguous addresses): count = 1, base = 0, size
= 0x80000000.
        // when debugging, users can modify here as needed.
        base = t->u.ddr_mem.bank[i];
        size = t->u.ddr_mem.bank[i + count];

        /* 0~4GB */
        if (base < SZ_4GB) {
            mem[n].base = base;
            mem[n].size = ddr_mem_get_usable_size(base, size);
            if (base + size > SZ_4GB) {
                n++;
                mem[n].base_u64 = SZ_4GB;
                mem[n].size_u64 = base + size - SZ_4GB;
            }
        } else {
            /* 4GB+ */
            mem[n].base_u64 = base;
            mem[n].size_u64 = size;
        }

        assert(n < count + MEM_RESV_COUNT);
    }
    ......
}
```

### 8.17 Informations sur les sauts {#817-jump-information}

Fonction: Confirmer la version et le processus du firmware. Dans certains cas, les informations de démarrage peuvent également aider les utilisateurs à localiser certains problèmes de plantage

1. Confiance se coincer après avoir exécuté Possibilité de confiance se coincer après avoir exécuté : Il y a un problème avec l'emballage ou le téléchargement du firmware, ce qui fait que la confiance saute à la mauvaise adresse de démarrage U-Boot. Dans ce cas, vous pouvez vérifier l'adresse U- Boot imprimée sur la fiducie. L'adresse de démarrage de la plate-forme 64 bits U-Boot est généralement décalée 0x200000 (DRAM commence à 0x0)

```text
NOTICE:  BL31: v1.3(debug):d98d16e
NOTICE:  BL31: Built : 15:03:07, May 10 2018
NOTICE:  BL31: Rockchip release version: v1.1
INFO:    GICv3 with legacy support detected. ARM GICV3 driver initialized in EL3
INFO:    Using opteed sec cpu_context!
INFO:    boot cpu mask: 0
INFO:    plat_rockchip_pmu_init(1151): pd status 3e
INFO:    BL31: Initializing runtime services
INFO:    BL31: Initializing BL32
INFO:    BL31: Preparing for EL3 exit to normal world
INFO:    Entry point address = 0x200000  // U-Boot address
INFO:    SPSR = 0x3c9
```

L'adresse de démarrage de la plate-forme 32 bits U-Boot est généralement décalée 0x0 (DRAM commence à 0x60000000):

```text
INF [0x0] TEE-CORE:init_primary_helper:378: Release version: 1.9
INF [0x0] TEE-CORE:init_primary_helper:379: Next entry point address: 0x60000000  // U-Boot
address
INF [0x0] TEE-CORE:init_teecore:83: teecore inits done
```

2. Retour en arrière de la version U-Boot : Les informations de démarrage U-Boot peuvent être utilisées pour remonter la version de construction. Le point de commit suivant correspond à commit: b34f08b.

```text
U-Boot 2017.09-01730-gb34f08b (Jul 06 2018 - 17:47:52 +0800)
```

Le fait que -Dirty-S'affiche dans le message de démarrage signifie qu'il y a des changements locaux qui n'ont pas été engagés dans le dépôt pendant la compilation, et le point de compilation n'est pas propre.

```text
U-Boot 2017.09-01730-gb34f08b-dirty (Jul 06 2018 - 17:35:04 +0800)
```

### 8.18 Renseignements sur les bottes {#818-boot-information}

Les utilisateurs peuvent connaître le processus U-Boot actuel et l'état de chaque périphérique à travers les informations de démarrage U-Boot, ce qui est pratique pour localiser rapidement l'anomalie. Actuellement U-Boot prend en charge trois types de démarrage de firmware: format Android &gt; format RK format &gt; DISTRO format. le SDK publié par RK est principalement pour les deux premiers formats de firmware, et DISTRO est généralement utilisé par les utilisateurs open source.

Remarque : Si le code de l'utilisateur n'est pas assez récent, certaines impressions peuvent ne pas être visibles, cela n'affecte pas la compréhension globale de l'utilisateur du message de démarrage U-Boot.

17.1 firmware Android

```text
// The first line of U-Boot prints, containing information such as commit version, compiling
time, etc.
// Note: This is only  “relatively early” first regular line printout from U-Boot, not the
earliest printout that U-Boot can make.
// Open the debug message, you can see earlier debug prints
U-Boot 2017.09-03033-g81b79f7-dirty (Jul 04 2019 - 15:04:00 +0800)

// The content of the “model” field of the U-Boot dts, which tells us which U-Boot dts we
are using.
Model: Rockchip RK3399 Evaluation Board
// The preloader-serial function is enabled, i.e., it follows the serial port configuration
of the previous loader, and the print port currently used is UART2.
PreSerial: 2
// The total memory capacity of the board is 2GB
DRAM: 2 GiB
// The current version supports the sysmem memory card management mechanism
Sysmem: init
// U-Boot will self-move its own code from the current ddr forward position to a backward
position (see the U-Boot development documentation for details on the boot process)
// The starting address of the self-moved code is 0x7dbe2000, which may be useful for
disassembly and debugging.
Relocation Offset is: 7dbe2000
// ENV is saved in ddr by default. If you choose to save it in eMMC, Nand, etc., it will not
be printed.
Using default environment

// The current storage medium is mmc0, i.e. eMMC (or mmc1 if it is a sd card)
dwmmc@fe320000: 1, sdhci@fe330000: 0
// The storage media type is informed to U-Boot via atags, passed as a parameters by the
previous miniloader
Bootdev(atags): mmc 0
// Current eMMC operates in HS400 mode with a clock frequency of 150M
MMC0: HS400, 150Mhz
// Currently using GPT partition table (if RK parameter partition table used, print: RKPARM)
PartType: EFI
// It's currently in recovery mode
// The “reboot xxx” command executed in the kernel is ultimately represented by this
printout
boot mode: recovery
// The Kernel DTB comes from recovery.img, which is loaded normally
Load FDT from recovery part
DTB: rk-kernel.dtb
HASH: OK(c)

// ==> Note: Since then, U-Boot has swithed to the kernel dtb and all subsequent peripheral
drivers use information from the kernel dtb!

// DTBO executed successfully
ANDROID: fdt overlay OK
// I2C speed, this is one of the influencing factors of U-Boot boot speed, especially for
PMICs with very many DCDCs and LDOs, if the I2C speed is slow,
// Then it will hinder the booting speed to some extent. If users care about boot speed,
they can pay attention to this information
I2c speed: 400000Hz
// Current PMIC is RK818
// The on value corresponds to the ON_SOURCE register and indicates the reason for this
current PMIC power-up
// The off value corresponds to the OFF_SOURCE register and indicates the reason for the
previous shutdown or power loss
// on and off information, which is valuable in the event of an abnormal reboot or shutdown
of the system
PMIC: RK818 (on=0x20 off=0x40)
// The current voltage value of each regulator, is generally DCDC and corresponding to the
RK platform arm, logic, center and other voltages.
// vdd_center 900000 uV- This is valuable information in the event of problems such as
abnormal system startups, erratic booting, etc.
vdd_cpu_l 900000 uV
vdd_log 900000 uV
// The content of the “model” field of the Kernel dts, which tells us which Kernel dts we
are using.
Model: Rockchip RK3399 Excavator Board edp avb (Android)
enter Recovery mode!
// Display driver related information
Rockchip UBOOT DRM driver version: v1.0.1
Using display timing dts
Detailed mode clock 200000 kHz, flags[a]
  H: 1536 1548 1564 1612
  V: 2048 2056 2060 2068
bus_format: 100e
// clk-tree information, please refer to the CLK section of the U-Boot development
documentation for details.
CLK: (uboot. arml: enter 816000 KHz, init 816000 KHz, kernel 0N/A)
CLK: (uboot. armb: enter 24000 KHz, init 24000 KHz, kernel 0N/A)
 aplll 816000 KHz
 apllb 24000 KHz
 dpll 800000 KHz
 cpll 200000 KHz
 gpll 800000 KHz
 npll 600000 KHz
 vpll 24000 KHz
 aclk_perihp 133333 KHz
 hclk_perihp 66666 KHz
 pclk_perihp 33333 KHz
 aclk_perilp0 266666 KHz
 hclk_perilp0 88888 KHz
 pclk_perilp0 44444 KHz
 hclk_perilp1 100000 KHz
 pclk_perilp1 50000 KHz
// GMAC driver enable
Net:  eth0: ethernet@fe300000
// Boot and long press ctrl+c to enter U-Boot command line mode after the following printout
Hit key to stop autoboot('CTRL+C'): 0
// Once again, we know that we are currently in recovery mode.
ANDROID: reboot reason: "recovery"
// vboot=0 means secureboot is not enabled; it's currently AVB firmware, so it will go
through AVB's regular checking flow
Vboot=0, AVB images, AVB verify
// kWhether the device is unlocked
read_is_device_unlocked() ops returned that device is UNLOCKED
// Native U-Boot by default loads the entire boot.img/recovery.img, and then ramdisk, fdt,
kernel
// A single move (called relocation) to an address predetermined by the user, which is time-
consuming, especially if the ramdisk is very large.
// The RK platform was modified to move ramdisk, fdt, and kernel directly from storage to
the intended memory address all at once.
// A printout such as the following indicates that this one-time move is enabled, saving you
time
Fdt Ramdisk skip relocation

// Load the firmware in Android format, load kernel to 0x00280000, fdt to 0x8300000
// If it is an LZ4 compressed kernel, it may print here:
// Booting LZ4 kernel at 0x00680000(Uncompress to 0x00280000) with fdt at 0x8300000...
Booting IMAGE kernel at 0x00280000 with fdt at 0x8300000...

// Ignore, no need to concern.
### Booting Android Image at 0x0027f800 ...
// \kernel and ramdisk load address and size
Kernel load addr 0x00280000 size 19081 KiB
RAM disk load addr 0x0a200000 size 9627 KiB
// fdt load address
### Flattened Device Tree blob at 08300000
   Booting using the fdt blob at 0x8300000
// Ignore, no need to concern
   XIP Kernel Image ... OK
// This simply prints the reserved-memory specified by the kernel dts, which can be used as
a piece of information to analyze if the kernel has problems booting.
   'reserved-memory' secure-memory@20000000: addr=20000000 size=10000000
// Start and end address of fdt
   Using Device Tree in place at 0000000008300000, end 000000000831c6f7
// Passed to the kernel to inform the kernel of the range of memory space available to the
kernel (ATF, optee, etc. space has been removed)
Adding bank: 0x00200000 - 0x08400000 (size: 0x08200000)
Adding bank: 0x0a200000 - 0x80000000 (size: 0x75e00000)
// U-Boot phase boot time consuming
Total: 367.128 ms

// Printed by U-Boot, after this print, U-Boot will complete some ARM architecture related
(e.g., clearing cache, turning off interrupts,
// cpu state switching, etc.) and U-Boot's dm device logout and other clearing work, the
probability of problems is extremely low.
// Once the above work's done, it jump to the kernel, so it can also be understood as that
this printout means you've reached the kernel stage.
Starting kernel ...

// Printed information from the kernel phase
[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Initializing cgroup subsys cpuset
[    0.000000] Initializing cgroup subsys cpu
[    0.000000] Initializing cgroup subsys cpuacct
[    0.000000] Initializing cgroup subsys schedtune
[    0.000000] Linux version 4.4.167 (hgc@ubuntu) (gcc version 6.3.1 20170404 (Linaro
GCC 6.3-2017.05) ) #83 SMP PREEMPT Thu Mar 21 09:31:08 CST 2019
[    0.000000] Boot CPU: AArch64 Processor [410fd034]
[    0.000000] earlycon: Early serial console at MMIO32 0xff1a0000 (options '')
[    0.000000] bootconsole [uart0] enabled
[    0.000000] Reserved memory: failed to reserve memory for node 'stb-
devinfo@00000000': base 0x0000000000000000, size 0 MiB
[    0.000000] cma: Reserved 16 MiB at 0x000000007f000000
......
```

#### 8.18.1 Firmware RK {#8181-rk-firmware}

```text
U-Boot 2017.09-03352-gb1265b5 (Jul 12 2019 - 09:57:24 +0800)

Model: Rockchip RK3399 Evaluation Board
PreSerial: 2
DRAM:  2 GiB
Sysmem: init
Relocation Offset is: 7dbe2000
Using default environment
......

Hit key to stop autoboot('CTRL+C'):  0
ANDROID: reboot reason: "recovery"
// Since it's RK format firmware, it can't be AVB format
Not AVB images, AVB skip
// Because it is RK format firmware, so here will prompt that load android format firmware
fails
// Because the current startup priority is: android format > RK format > distro format
** Invalid Android Image header **
Android image load failed
Android boot failed, error -1.
// Currently in recovery mode
boot mode: recovery
// Boot RK-formatted firmware, load ramdis, kernel, fdt
=Booting Rockchip format image=
fdt      @ 0x08300000 (0x00012dd0)
kernel   @ 0x00280000 (0x0119e008)
ramdisk  @ 0x0a200000 (0x00754540)

// The following is basically similar to the boot information for android-formatted firmware
Fdt Ramdisk skip relocation
### Flattened Device Tree blob at 08300000
   Booting using the fdt blob at 0x8300000
   Using Device Tree in place at 0000000008300000, end 0000000008315dcf
Adding bank: 0x00200000 - 0x08400000 (size: 0x08200000)
Adding bank: 0x0a200000 - 0x80000000 (size: 0x75e00000)
Total: 508.11 ms

Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Initializing cgroup subsys cpuset
[    0.000000] Initializing cgroup subsys cpu
......
```

#### 8.18.2 Firmware disco {#8182-distro-firmware}

```text
U-Boot 2017.09-03352-gb1265b5 (Jul 12 2019 - 09:57:24 +0800)

Model: Rockchip RK3399 Evaluation Board
PreSerial: 2
DRAM:  2 GiB
Sysmem: init
Relocation Offset is: 7dbe2000
Using default environment

......

//  find mmc0, i.e. eMMCswitch to partitions #0, OK
mmc0(part 0) is current device
// Find the firmware for the 6th partition on the eMMC storage (in the GPT partition table,
6 corresponds to the boot.img partition, which is indicated by the “-bootable” attribute in
the GPT)
Scanning mmc 0:6...
// Found the configuration file extlinux.conf
Found /extlinux/extlinux.conf
Retrieving file: /extlinux/extlinux.conf

// Loading kernel
205 bytes read in 82 ms (2 KiB/s)
1:      rockchip-kernel-4.4
Retrieving file: /Image
13484040 bytes read in 1833 ms (7 MiB/s)

// Specified cmdline information when packaging
append: earlycon=uart8250,mmio32,0xff1a0000 console=ttyS2,1500000n8 rw
root=/dev/mmcblk0p7 rootwait rootfstype=ext4 init=/sbin/init

// Loading fdtLoad fdt
Retrieving file: /rk3399.dtb
61714 bytes read in 54 ms (1.1 MiB/s)

// ==> If there is no ramdisk at the time of packing, no ramdisk information will be
printed; otherwise it will be printed here as well.

### Flattened Device Tree blob at 01f00000
   Booting using the fdt blob at 0x1f00000
   Loading Device Tree to 000000007df14000, end 000000007df26111 ... OK

Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Initializing cgroup subsys cpuset
[    0.000000] Initializing cgroup subsys cpu
......
```

#### 8.18.3 Aucun Firmware valide {#8183-no-valid-firmware}

```text
U-Boot 2017.09-03352-gb1265b5 (Jul 12 2019 - 09:57:24 +0800)

Model: Rockchip RK3399 Evaluation Board
PreSerial: 2
DRAM:  2 GiB
Sysmem: init
Relocation Offset is: 7dbe2000
Using default environment

......

// Find mmc0, the eMMCFind mmc0, the eMMC
Can't find boot message for firmware
switch to partitions Can't find boot message for firmware#0, OK
mmc0(part 0) is current device
// Find the firmware for the 6th partition on the eMMC storage (in the GPT partition table,
6 corresponds to the boot.img partition, which is indicated by the “-bootable” attribute in
the GPT)
Scanning mmc 0:6...
// Found the configuration file extlinux.conf
Found /extlinux/extlinux.conf
Retrieving file: /extlinux/extlinux.conf

// Loading kernel Load kernel
205 bytes read in 82 ms (2 KiB/s)
1:      rockchip-kernel-4.4
Retrieving file: /Image
13484040 bytes read in 1833 ms (7 MiB/s)

// Specified cmdline information when packaging
append: earlycon=uart8250,mmio32,0xff1a0000 console=ttyS2,1500000n8 rw
root=/dev/mmcblk0p7 rootwait rootfstype=ext4 init=/sbin/init

// Loading fdt  Load fdt
Retrieving file: /rk3399.dtb
61714 bytes read in 54 ms (1.1 MiB/s)

// ==> If there is no ramdisk at the time of packing, no ramdisk information will be
printed; otherwise it will be printed here as well.

### Flattened Device Tree blob at 01f00000
   Booting using the fdt blob at 0x1f00000
   Loading Device Tree to 000000007df14000, end 000000007df26111 ... OK

Starting kernel ...
[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Initializing cgroup subsys cpuset
[    0.000000] Initializing cgroup subsys cpu
......
U-Boot 2017.09-03352-gb1265b5 (Jul 12 2019 - 09:57:24 +0800)

Model: Rockchip RK3399 Evaluation Board
PreSerial: 2
DRAM:  2 GiB
Sysmem: init
Relocation Offset is: 7dbe2000
Using default environment

......

Net:   eth0: ethernet@fe300000
Hit key to stop autoboot('CTRL+C'):  0 ANDROID: reboot reason: "recovery"
// Not Android format firmware
Not AVB images, AVB skip
** Invalid Android Image header **
Android image load failed
Android boot failed, error -1.
boot mode: recovery

// Not RK format firmware
=Booting Rockchip format image=
kernel: invalid image tag(0x45435352)
boot_rockchip_image kernel part read error

// Not DISTRO format firmware. All of the latter prints come in the distro load command
because the distro command will try to get from mmc, nand, net,
// usb and all our predefined devices (see the macro definition in rockchip-common.h:
BOOT_TARGET_DEVICES).
// Looking for distro firmware, i.e. scanning one by one to search
switch to partitions #0, OK
mmc0(part 0) is current device
Failed to mount ext2 filesystem...
** Unrecognized filesystem type **
starting USB...
USB0:   Register 2000140 NbrPorts 2
Starting the controller
USB XHCI 1.10
USB1:   Register 2000140 NbrPorts 2
Starting the controller
USB XHCI 1.10
USB2:   USB EHCI 1.00
USB3:   USB OHCI 1.0
USB4:   USB EHCI 1.00
USB5:   USB OHCI 1.0
scanning bus 0 for devices... 1 USB Device(s) found
scanning bus 1 for devices... 1 USB Device(s) found
scanning bus 2 for devices... 1 USB Device(s) found
scanning bus 3 for devices... 1 USB Device(s) found
scanning bus 4 for devices... 1 USB Device(s) found
scanning bus 5 for devices... 1 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found

Device 0: unknown device
ethernet@fe300000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
Could not initialize PHY ethernet@fe300000
missing environment variable: pxeuuid
missing environment variable: bootfile
Retrieving file: pxelinux.cfg/01-7a-1d-33-50-3d-a1
ethernet@fe300000 Waiting for PHY auto negotiation to complete..
......

// Eventually the distro command scanned all possible storage media and couldn't find the
firmware, so it stopped in U-Boot command line mode
=>
```

## 9. Chapitre 9 Cas d'essai {#9-chapter-9-test-case}

## 10. Chapitre 10 {#10-chapter-10-spl}

### 10.1 Boot de micrologiciel {#101-firmware-boot}

SPL remplace le minichargeur dans le chargement et le démarrage trust.img et uboot.img. SPL prend actuellement en charge le démarrage de deux types de micrologiciels FIT firmware: activé par défaut RKFW firmware: désactivé par défaut, doit être configuré et activé séparément par l'utilisateur;

#### 10.1.1 Firmware des FIT {#1011-fit-firmware}

Le format FIT (arborescence d'images flattées) est un format de firmware relativement nouveau supporté par SPL, qui prend en charge plusieurs images à emballer et à vérifier, FIT utilise la syntaxe DTS pour décrire l'image empaquetée, le fichier de description est u-boot.its, et le firmware final FIT généré est u-boot.itb. Avantages du FIT : réutiliser les règles de syntaxe et de compilation dts, plus flexibles, l'analyse firmware peut utiliser directement la bibliothèque libfdt u-boot.its fichier : /images : définit statiquement toutes les configurations de ressources accessibles (dernièrement disponibles, optionnelles), semblables au rôle de dtsi ; /configurations : Chaque noeud de configuration décrit un ensemble de configurations amorçables, semblables à un dts de niveau de carte Utiliser par défaut = Spécifie la configuration par défaut actuellement sélectionnée ; Modèles :

```text
/dts-v1/;

/ {
    description = "Configuration to load ATF before U-Boot";
    #address-cells = <1>;

    images {
        uboot@1 {
            description = "U-Boot (64-bit)";
            data = /incbin/("u-boot-nodtb.bin");
            type = "standalone";
            os = "U-Boot";
            arch = "arm64";
            compression = "none";
            load = <0x00200000>;
        };
        atf@1 {
            description = "ARM Trusted Firmware";
            data = /incbin/("bl31_0x00010000.bin");
            type = "firmware";
            arch = "arm64";
            os = "arm-trusted-firmware";
            compression = "none";
            load = <0x00010000>;
            entry = <0x00010000>;
        };

        atf@2 {
            description = "ARM Trusted Firmware";
            data = /incbin/("bl31_0xff091000.bin");
            type = "firmware";
            arch = "arm64";
            os = "arm-trusted-firmware";
            compression = "none";
            load = <0xff091000>;
        };

        optee@1 {
            description = "OP-TEE";
            data = /incbin/("bl32.bin");
            type = "firmware";
            arch = "arm64";
            os = "op-tee";
            compression = "none";
            load = <0x08400000>;
        };

        fdt@1 {
            description = "rk3328-evb.dtb";
            data = /incbin/("arch/arm/dts/rk3328-evb.dtb");
            type = "flat_dt";
            compression = "none";
        };
    };

    configurations {
        default = "config@1";
        config@1 {
            description = "rk3328-evb.dtb";
            firmware = "atf@1";
            loadables = "uboot@1", "atf@2", "optee@1" ;
            fdt = "fdt@1";
        };
    };
};
```

Fichier u-boot.itb :

```text
                          mkimage + dtc
[u-boot.its] + [images]        ==>         [u-boot.itb]
```

Le firmware FIT peut être compris comme un type spécial de fichier DTB, sauf que son contenu est image. l'utilisateur peut voir le fichier itb avec la commande fdtdump:

```text
cjh@ubuntu:~/uboot-nextdev/u-boot$ fdtdump u-boot.itb | less

/dts-v1/;
// magic:               0xd00dfeed
// totalsize:           0x497 (1175)
// off_dt_struct:       0x38
// off_dt_strings:      0x414
// off_mem_rsvmap:      0x28
// version:             17
// last_comp_version:   16
// boot_cpuid_phys:     0x0
// size_dt_strings:     0x83
// size_dt_struct:      0x3dc

/ {
    timestamp = <0x5d099c85>;
    description = "Configuration to load ATF before U-Boot";
    #address-cells = <0x00000001>;
    images {
        uboot@1 {
            data-size = <0x0009f8a8>;
            data-offset = <0x00000000>;
            description = "U-Boot (64-bit)";
            type = "standalone";
            os = "U-Boot";
            arch = "arm64";
            compression = "none";
            load = <0x00600000>;
        };
        atf@1 {
            data-size = <0x0000c048>;   // This field is automatically added by the
compilation process to describe the atf@1 firmware size
            data-offset = <0x0009f8a8>; // This field is automatically added by the
compilation process to describe the atf@1 firmware offset
            description = "ARM Trusted Firmware";
            type = "firmware";
            arch = "arm64";
            os = "arm-trusted-firmware";
            compression = "none";
            load = <0x00010000>;
            entry = <0x00010000>;
        };
        atf@2 {
            data-size = <0x00002000>;
            data-offset = <0x000ab8f0>;
            description = "ARM Trusted Firmware";
            type = "firmware";
            arch = "arm64";
            os = "arm-trusted-firmware";
            compression = "none";
            load = <0xfff82000>;
        };
        fdt@1 {
            data-size = <0x00005793>;
            data-offset = <0x000ad8f0>;
            description = "rk3308-evb.dtb";
            type = "flat_dt";
            ......
        };
        ......
    };
};
```

Pour plus d'informations sur les FIT, veuillez consulter :

```text
./doc/uImage.FIT/
```

#### 10.1.2 Firmware RKFW {#1012-rkfw-firmware}

Afin de remplacer le minichargeur plus directement sans modifier le format de partitionnement et d'emballage du firmware ultérieur, la plate-forme RK ajoute le format RKFW (c.-à-d. firmware séparé: trust.img et uboot.img) au démarrage. Configuration & #160;:

```text
CONFIG_SPL_LOAD_RKFW           // Enable switch
CONFIG_RKFW_TRUST_SECTOR       // trust.img partition address, shall be consistent with the
definition of the partition table
CONFIG_RKFW_U_BOOT_SECTOR      // uboot.img partition address, shall be consistent with the
definition of the partition table
```

Numéro de code:

```text
./include/spl_rkfw.h
./common/spl/spl_rkfw.c
```

#### 10.1.3 Priorité de stockage {#1013-storage-priority}

La priorité de démarrage du périphérique de stockage est spécifiée dans U-Boot dts via u-boot,spl-boot-order .

```text
/ {
    aliases {
        mmc0 = &emmc;
        mmc1 = &sdmmc;
    };

    chosen {
        u-boot,spl-boot-order = &sdmmc, &nandc, &emmc;
        stdout-path = &uart2;
    };
    ......
};
```

### 10.2 Compilation et emballage {#102-compilation-and-packaging}

#### 10.2.1 Compilation de codes {#1021-code-compilation}

U-Boot compile le même code U-Boot selon différents chemins de compilation pour obtenir le firmware SPL, et génère automatiquement la macro CONFIG_SPL_BUILD lors de la compilation de la SPL. U-Boot continuera à compiler la SPL après avoir compilé u-boot.bin, et créera un répertoire de sortie séparé . /spl/ .

```text
  // compile u-boot
  ......
  DTC     arch/arm/dts/rk3399-puma-ddr1866.dtb
  DTC     arch/arm/dts/rv1108-evb.dtb
make[2]: `arch/arm/dts/rk3328-evb.dtb' is up to date.
  SHIPPED dts/dt.dtb
  FDTGREP dts/dt-spl.dtb
  CAT     u-boot-dtb.bin
  MKIMAGE u-boot.img
  COPY    u-boot.dtb
  MKIMAGE u-boot-dtb.img
  COPY    u-boot.bin

  // Compile spl, with separate spl/ directory
  LD      spl/arch/arm/cpu/built-in.o
  CC      spl/board/rockchip/evb_rk3328/evb-rk3328.o
  LD      spl/dts/built-in.o
  CC      spl/common/init/board_init.o
  COPY    tpl/u-boot-tpl.dtb
  CC      spl/cmd/nvedit.o
  CC      spl/env/common.o
  CC      spl/env/env.o
  .....
  LD      spl/drivers/block/built-in.o

  ......
```

A la fin de la compilation, vous obtiendrez

```text
./spl/u-boot-spl.bin
```

#### 10.2.2 Emballages de micrologiciels {#1022-firmware-packaging}

### 10.3 Module système {#103-system-module}

#### 10.3.1 TPG {#1031-gpt}

SPL utilise la table de partition GPT. Configurations & #160;:

```text
CONFIG_SPL_LIBDISK_SUPPORT=y
CONFIG_SPL_EFI_PARTITION=y
CONFIG_PARTITION_TYPE_GUID=y
```

pilotes:

```text
./disk/part.c
./disk/part_efi.c
```

Interfaces :

```text
int part_get_info(struct blk_desc *dev_desc, int part, disk_partition_t *info);
int part_get_info_by_name(struct blk_desc *dev_desc,
                          const char *name, disk_partition_t *info);
```

#### 10.3.2 Système A/B {#1032-ab-system}

SPL prend en charge le démarrage du système A/B, Configuration:

```text
CONFIG_SPL_AB=y
```

pilote :

```text
./common/spl/spl_ab.c
```

Interface & #160;:

```text
int spl_get_current_slot(struct blk_desc *dev_desc, char *partition, char *slot);
int spl_get_partitions_sector(struct blk_desc *dev_desc, char *partition,u32 *sectors);
```

#### 10.3.3 Priorité de démarrage {#1033-boot-priority}

SPL utilise l'ordre de démarrage défini par u-boot, spl-boot-order , situé à rkxxxx-u-boot.dtsi:

```text
chosen {
stdout-path = &uart2;
u-boot,spl-boot-order = &sdmmc, &sfc, &nandc, &emmc;
};
```

Priorité de démarrage de Maskrom :

```text
spi nor > spi nand > emmc > sd
```

Priorité de démarrage du pré-chargeur(SPL) :

```text
sd > spi nor > spi nand > emmc
```

Maximiser la priorité de la carte sd facilite le démarrage du système à partir de la carte sd.

#### 10.3.4 ATAGS {#1034-atags}

SPL et U-Boot mettent en œuvre le passage des paramètres à travers le mécanisme ATAGS. Les informations transmises sont : le périphérique de stockage démarré, le port série d'impression, etc. Configuration & #160;:

```text
CONFIG_ROCKCHIP_PRELOADER_ATAGS=y
```

pilote :

```text
./arch/arm/include/asm/arch-rockchip/rk_atags.h
./arch/arm/mach-rockchip/rk_atags.c
```

Interface & #160;:

```text
int atags_set_tag(u32 magic, void *tagdata);
struct tag *atags_get_tag(u32 magic);
```

#### 10.3.5 Botte de noyau {#1035-kernel-boot}

Habituellement le noyau est chargé et démarré par U-Boot, SPL peut également prendre en charge le chargement du noyau, actuellement pris en charge pour charger la tête android version 2 boot.img, prendre en charge le firmware au format RK. Séquence de démarrage

```text
Maskrom -> ddr -> SPL -> Trust -> Kernel
```

#### 10.3.6 Pinctrl {#1036-pinctrl}

Configuration :

```text
CONFIG_SPL_PINCTRL_GENERIC=y
CONFIG_SPL_PINCTRL=y
```

pilote :

```text
./drivers/pinctrl/pinctrl-uclass.c
./drivers/pinctrl/pinctrl-generic.c
./drivers/pinctrl/pinctrl-rockchip.c
```

Configuration DTS: Prenez sdmmc par exemple

```text
&pinctrl {
    u-boot,dm-spl;
};

&pcfg_pull_none_4ma {
    u-boot,dm-spl;
};

&pcfg_pull_up_4ma {
    u-boot,dm-spl;
};

&sdmmc {
    u-boot,dm-spl;
};

&sdmmc_pin {
    u-boot,dm-spl;
};

&sdmmc_clk {
    u-boot,dm-spl;
};

&sdmmc_cmd {
    u-boot,dm-spl;
};

&sdmmc_bus4 {
    u-boot,dm-spl;
};
&sdmmc_pwren {
    u-boot,dm-spl;
};
```

Notes : Pour activer pinctrl pour SPL, modifiez la définition de CONFIG_OF_SPL_REMOVE_PROPS dans defconfig pour supprimer le champ pinctrl-0 pinctrl-names.

#### 10.3.7 Démarrer sécurisé {#1037-secure-boot}

[TODO]

### 10.4 Module pilote {#104-driver-module}

#### 10.4.1 MMC {#1041-mmc}

Configuration :

```text
CONFIG_SPL_MMC_SUPPORT=y  // Enabled by default
```

pilote :

```text
./common/spl/spl_mmc.c
```

Interface & #160;:

```text
int spl_mmc_load_image(struct spl_image_info *spl_image,
                       struct spl_boot_device *bootdev);
```

#### 10.4.2 Bloc MTD {#1042-mtd-block}

SPL unifie les interfaces nand, spi nand et spi ni avec le calque de bloc. Configuration & #160;:

```text
// MTD driver support
CONFIG_MTD=y
CONFIG_CMD_MTD_BLK=y
CONFIG_SPL_MTD_SUPPORT=y
CONFIG_MTD_BLK=y
CONFIG_MTD_DEVICE=y

// spi nand driver support
CONFIG_MTD_SPI_NAND=y
CONFIG_ROCKCHIP_SFC=y
CONFIG_SPL_SPI_FLASH_SUPPORT=y
CONFIG_SPL_SPI_SUPPORT=y

// nand driver support
CONFIG_NAND=y
CONFIG_CMD_NAND=y
CONFIG_NAND_ROCKCHIP=y /* NandC v6 can be confirmed based on TRM NANDC->NANDC_NANDC_VER
register, 0x00000801 */
//CONFIG_NAND_ROCKCHIP_V9=y  /* NandC v9 can be confirmed based on TRM NANDC-
>NANDC_NANDC_VER register, 0x56393030, Take RK3326/PX30 as an example */
CONFIG_SPL_NAND_SUPPORT=y
CONFIG_SYS_NAND_U_BOOT_LOCATIONS=y
CONFIG_SYS_NAND_U_BOOT_OFFS=0x8000
CONFIG_SYS_NAND_U_BOOT_OFFS_REDUND=0x10000
// The nand page size needs to be defined according to the real size, if you use NAND with a
capacity greater than or equal to 512MB, you generally need to configure it as 4096.
#define CONFIG_SYS_NAND_PAGE_SIZE   2048

// spi nor driver support
CONFIG_CMD_SF=y
CONFIG_CMD_SPI=y
CONFIG_SPI_FLASH=y
CONFIG_SF_DEFAULT_MODE=0x1
CONFIG_SF_DEFAULT_SPEED=50000000
CONFIG_SPI_FLASH_GIGADEVICE=y
CONFIG_SPI_FLASH_MACRONIX=y
CONFIG_SPI_FLASH_WINBOND=y
CONFIG_SPI_FLASH_MTD=y
CONFIG_ROCKCHIP_SFC=y
CONFIG_SPL_SPI_SUPPORT=y
CONFIG_SPL_MTD_SUPPORT=y
CONFIG_SPL_SPI_FLASH_SUPPORT=y
```

pilote :

```text
./common/spl/spl_mtd_blk.c
```

Interface & #160;:

```text
int spl_mtd_load_image(struct spl_image_info *spl_image,
                       struct spl_boot_device *bootdev);
```

#### 10.4.3 OTP {#1043-otp}

Utilisé pour stocker des données non modifiables, utilisé dans un démarrage sécurisé. Configuration & #160;:

```text
CONFIG_SPL_MISC=y
CONFIG_SPL_ROCKCHIP_SECURE_OTP=y
```

pilote :

```text
./drivers/misc/misc-uclass.c
./drivers/misc/rockchip-secure-otp.S
```

Interface & #160;:

```text
int misc_read(struct udevice *dev, int offset, void *buf, int size);
int misc_write(struct udevice *dev, int offset, void *buf, int size);
```

#### 10.4.4 Crypto {#1044-crypto}

Secure-boot utilisera crypto pour terminer le calcul de hachage, ras. Configuration & #160;:

```text
CONFIG_SPL_DM_CRYPTO=y

// The defconfig of each platform has enabled the corresponding configuration by default.
CONFIG_SPL_ROCKCHIP_CRYPTO_V1=y
or
CONFIG_SPL_ROCKCHIP_CRYPTO_V2=y
```

pilote :

```text
./drivers/crypto/crypto-uclass.c
./drivers/crypto/rockchip/crypto_v1.c
./drivers/crypto/rockchip/crypto_v2.c
./drivers/crypto/rockchip/crypto_v2_pka.c
./drivers/crypto/rockchip/crypto_v2_util.c
```

Interfaces :

```text
u32 crypto_algo_nbits(u32 algo);
struct udevice *crypto_get_device(u32 capability);
int crypto_sha_init(struct udevice *dev, sha_context *ctx);
int crypto_sha_update(struct udevice *dev, u32 *input, u32 len);
int crypto_sha_final(struct udevice *dev, sha_context *ctx, u8 *output);
int crypto_sha_csum(struct udevice *dev, sha_context *ctx,
                    char *input, u32 input_len, u8 *output);
int crypto_rsa_verify(struct udevice *dev, rsa_key *ctx, u8 *sign, u8 *output);
```

#### 10.4.5 Uart {#1045-uart}

Le port série SPL est spécifié via le nœud choisi de rkxxxx-u-boot.dtsi . Prenons le rk3308 comme exemple:

```text
chosen {
    stdout-path = &uart2;
};

&uart2 {
    u-boot,dm-pre-reloc;
    clock-frequency = <24000000>;
    status = "okay";
};
```

## 11. Chapitre 11 {#11-chapter-11-tpl}

TPL est un chargeur à un stade plus précoce que U-Boot, TPL fonctionne dans SRAM et son rôle est de remplacer la bin ddr qui est responsable de l'initialisation de DRAM.TPL est la version open source du code et ddr bin est la version source fermée du code.

### 11.1 Compilation et emballage {#111-compiling-and-packaging}

#### 11.1.1 Configuration {#1111-configuration}

Configuration UART CONFIG_DEBUG_UART_BASE: Adresse de base UART CONFIG_ROCKCHIP_UART_MUX_SEL_M: UART IOMUX GROUP.

Exemple : RV1126 configure UART2 M2 pour l'impression de DEBUG LOG. Méthode 1)En modifiant le fichier rv1126_defconfig

```text
CONFIG_DEBUG_UART_BASE=0xff570000
CONFIG_ROCKCHIP_UART_MUX_SEL_M=2
```

Méthode 2)En faisant menuconfig

```text
Device Drivers ---> Serial drivers ---> (0xff570000) Base address of UART
ARM architecture ---> (2) UART mux select
```

Configuration du TYPE DRAM Configurez le TYPE DRAM pris en charge par le TPL via CONFIG_ROCKCHIP_TPL_INIT_DRAM_TYPE.

| TYPE DE DNR | Valeur de configuration |
| --- | --- |
| DDR2 | 2 |
| DDR3 | 3 |
| DDR4 | 0 |
| LPDDR2 | 5 |
| LPDDR3 | 6 |
| LPDDR4 | 7 |

Exemple : Configurez le TYPE DRAM TPL RV1126 pour prendre en charge DDR3. Méthode 1)En modifiant le fichier rv1126_defconfig

```text
CONFIG_ROCKCHIP_TPL_INIT_DRAM_TYPE=3
```

Méthode 2)En faisant menuconfig; Il est important de noter que si make.sh est suivi avec le numéro de modèle de puce lors de la compilation, il y aura une action make xxxdefconfig lorsque vous faites, qui écrasera les modifications dans menuconfig. Pour éviter que les modifications de menuconfig ne soient écrasées, make.sh peut être compilé sans paramètres.

```text
Device Drivers ---> (3) TPL select DRAM type
```

Exemple : faire rv1126_defconfig ou . /make.sh rv1126 -&gt; faire menuconfig pour modifier la configuration pertinente -&gt; . /make.sh. Configuration de démarrage rapide Si vous devez compiler et générer un tpl.bin qui prend en charge le démarrage rapide, vous pouvez le faire en ouvrant CONFIG_SPL_KERNEL_BOOT. Actuellement, seules les plateformes RV1126/RV1109 sont prises en charge. Prise en charge de la température à grande échelle Si vous devez compiler et générer un tpl.bin qui supporte une température large, vous pouvez le faire en ouvrant CONFIG_ROCKCHIP_DRAM_EXTENDED_TEMP_SUPPORT. Actuellement, seules les plateformes RV1126/RV1109 sont prises en charge. Autres modifications de paramètres Le code source ddr initialisation se trouve dans le répertoire drivers/ram/rockchip, d'autres paramètres liés à ddr tels que la fréquence, la force de l'entraînement, la force ODT, etc. doivent être modifiés dans le code source. Pour RV1126/RV1109, les paramètres liés à ddr sont centralisés dans --sdram_inc/rv1126/sdram-rv1126- loader_params.inc. dans ce répertoire, et les paramètres correspondants peuvent être modifiés directement dans ce fichier. D'autres paramètres de la plate-forme doivent être modifiés dans le sdram_xxx.c correspondant.

#### 11.1.2 Compilation {#1112-compiling}

U-Boot compile le même code U-Boot selon différents chemins de compilation pour obtenir le firmware TPL, et génère automatiquement la macro CONFIG_TPL_BUILD lors de la compilation du TPL. U-Boot continuera à compiler le TPL après avoir compilé le u-boot.bin, et crée un répertoire de sortie séparé . /tpl/ .

```text
// Compile u-boot
......
DTC     arch/arm/dts/rv1108-evb.dtb
DTC     arch/arm/dts/rk3399-puma-ddr1866.dtb
DTC     arch/arm/dts/rv1126-evb.dtb
FDTGREP dts/dt.dtb
FDTGREP dts/dt-spl.dtb
FDTGREP dts/dt-tpl.dtb
CAT     u-boot-dtb.bin
MKIMAGE u-boot.img
COPY    u-boot.dtb
MKIMAGE u-boot-dtb.img
COPY    u-boot.bin
ALIGN   u-boot.bin

// Compile tpl, with a separate tpl/directory
......
CC      tpl/common/init/board_init.o
CC      tpl/disk/part.o
LD      tpl/common/init/built-in.o
......
LD      tpl/u-boot-tpl
......
OBJCOPY tpl/u-boot-tpl-nodtb.bin
COPY    tpl/u-boot-tpl.bin
```

À la fin de la compilation, vous obtiendrez :

```text
./tpl/u-boot-tpl.bin
```

Exemple : Compilez l'uboot RV1126.

```text
./make.sh rv1126
```

#### 11.1.3 Emballage {#1113-packaging}

1. Le u-boot-tpl.bin généré par compilation doit remplacer les 4 premiers octets par le tag de la plateforme correspondante pour être un bin ddr légal, tel que le tag -.110B- pour la plate-forme RV1126/RV1109. Si vous avez seulement besoin de la bin ddr, vous devez compléter manuellement l'action de remplacement de tag, l'action peut se référer au script scripts/spl.sh.

Exemple : Remplacer le tage de RV1126 u-boot-tpl.bin

```text
dd bs=4 skip=1 if=tpl/u-boot-tpl.bin of=tpl/u-boot-tpl-tag.bin && sed -i '1s/^/110B&/'
tpl/u-boot-tpl-tag.bin
```

2. Si vous devez générer un fichier Loader complet qui peut être téléchargé dans le panneau, vous pouvez utiliser les commandes suivantes pour remplacer automatiquement la balise u-boot-tpl.bin et le paqueter avec spl.bin pour former un fichier Loader complet.

```text
./make.sh tpl
```

## 12. Le Conseil de sécurité Chapitre 12 FIT {#12-chapter-12-fit}

### 12.1 Préface {#121-preface}

Cette section décrit le format FIT et les détails des systèmes de démarrage sécurisés/non sécurisés basés sur le format FIT. Pour la présentation, cette section est principalement axée sur boot.img, mais il en va de même pour recovery.img.

### 12.2 Brève introduction {#122-brief-introduction}

#### 12.2.1 Introduction de base {#1221-basic-introduction}

FIT (flatté image arborear) est un nouveau type de logiciel de démarrage supporté par U-Boot, qui prend en charge n'importe quel nombre de paquets d'images et de tableaux de contrôle. FIT utilise son (fichier source d'image) pour décrire l'information d'image, puis génère l'image itb (arborescence d'images flattées blob) par l'outil mkimage. Le fichier utilise des règles de syntaxe DTS, qui sont très flexibles et peuvent être utilisées directement avec la bibliothèque libfdt et les outils connexes. FIT est le format par défaut et préféré du firmware supporté par U-Boot, et les phases SPL et U-Boot supportent le démarrage vers le firmware formaté FIT. Pour plus d'informations, veuillez consulter:

```text
./doc/uImage.FIT/
```

Parce que la fonction officielle FIT ne peut pas répondre à la demande réelle de produits, la plate-forme RK a donc adapté et optimisé le FIT. Par conséquent, l'outil mkimage compilé par RK U-Boot doit être utilisé dans le programme FIT mais pas le mkimage qui vient avec le PC.

#### 12.2.2 Exemple Introduction {#1222-example-introduction}

Voici une introduction à u-boot.its et u-boot.itb en tant qu'exemples. /images : définit systématiquement toutes les ressources, équivalentes à un fichier dtsi ; /configurations : Chaque noeud de configuration décrit un ensemble de configurations amorçables, équivalentes à un fichier dts de niveau de carte. par défaut = : Spécifie la configuration qui est activée par défaut;

```text
/dts-v1/;

/ {
    description = "Simple image with OP-TEE support";
    #address-cells = <1>;

    images {
        uboot {
            description = "U-Boot";
            data = /incbin/("./u-boot-nodtb.bin");
            type = "standalone";
            os = "U-Boot";
            arch = "arm";
            compression = "none";
            load = <0x00400000>;
            hash {
                algo = "sha256";
            };
        };
        optee {
            description = "OP-TEE";
            data = /incbin/("./tee.bin");
            type = "firmware";
            arch = "arm";
            os = "op-tee";
            compression = "none";
            load = <0x8400000>;
            entry = <0x8400000>;
            hash {
                algo = "sha256";
            };
        };
        fdt {
            description = "U-Boot dtb";
            data = /incbin/("./u-boot.dtb");
            type = "flat_dt";
            compression = "none";
            hash {
                algo = "sha256";
            };
        };
    };

    // configurations Any number of different conf nodes can be defined under the node, but
in the actual product scenario we only need one conf.
    configurations {
        default = "conf";
        conf {
            description = "Rockchip armv7 with OP-TEE";
            rollback-index = <0x0>;
            firmware = "optee";
            loadables = "uboot";
            fdt = "fdt";
            signature {
                algo = "sha256,rsa2048";
                padding = "pss";
                key-name-hint = "dev";
                sign-images = "fdt", "firmware", "loadables";
            };
        };
    };
};
```

Un fichier italique peut être généré à l'aide de l'outil mkimage et de son fichier :

```text
                          mkimage + dtc
[u-boot.its] + [images]    =========>      [u-boot.itb]
```

La commande fdtdump vous permet de visualiser le contenu du fichier itb :

```text
cjh@ubuntu:~/uboot-nextdev/u-boot$ fdtdump fit/u-boot.itb | less

/dts-v1/;
// magic:       0xd00dfeed
// totalsize:       0x600 (1536)
// off_dt_struct:   0x48
// off_dt_strings:  0x48c
// off_mem_rsvmap:  0x28
// version:     17
// last_comp_version:   16
// boot_cpuid_phys: 0x0
// size_dt_strings: 0xc3
// size_dt_struct:  0x444

/memreserve/ 7f34d3411000 600;
/ {
    version = <0x00000001>;               // Add firmware version number
    totalsize = <0x000bb600>;             // Add new field to describe the size of the
entire itb file
    timestamp = <0x5ecb3553>;             // Add timestamp for current firmware generation
moment
    description = "Simple image with OP-TEE support";
    #address-cells = <0x00000001>;
    images {
        uboot {
            data-size = <0x0007ed54>;     // Add new field to describe firmware size
            data-position = <0x00000a00>; // Add new field to describe firmware offsets
            description = "U-Boot";
            type = "standalone";
            os = "U-Boot";
            arch = "arm";
            compression = "none";
            load = <0x00400000>;
            hash {
                // Added sha256 checksum for firmware
                value = <0xeda8cd52 0x8f058118 0x00000003 0x35360000 0x6f707465 0x0000009f
0x00000091 0x00000000>;
                algo = "sha256";
            };
        };
        optee {
            data-size = <0x0003a058>;
            data-position = <0x0007f800>;
            description = "OP-TEE";
            type = "firmware";
            arch = "arm";
            os = "op-tee";
            compression = "none";
            load = <0x08400000>;
            entry = <0x08400000>;
            hash {
                value = <0xa569b7fc 0x2450ed39 0x00000003 0x35360000 0x66647400 0x00001686
0x000b9a00 0x552d426f>;
                algo = "sha256";
            };
        };
        fdt {
            data-size = <0x00001686>;
            data-position = <0x000b9a00>;
            description = "U-Boot dtb";
            type = "flat_dt";
            compression = "none";
            hash {
                value = <0x0f718794 0x78ece7b2 0x00000003 0x35360000 0x00000001 0x6e730000
0x636f6e66 0x00000000>;
                algo = "sha256";
            };
        };
    };
    configurations {
        default = "conf";
        conf {
            description = "Rockchip armv7 with OP-TEE";
            rollback-index = <0x00000001>; // Firmware anti-rollback version number,
defaults to 0 if not specified manually.
            firmware = "optee";
            loadables = "uboot";
            fdt = "fdt";
            signature {
                algo = "sha256,rsa2048";
                padding = "pss";
                key-name-hint = "dev";
                sign-images = "fdt", "firmware", "loadables";
            };
        };
    };
};
```

#### 12.2.3 Structure du CT {#1223-itb-structure}

L'itb est essentiellement une collection de fichiers fdt_blob + images, avec les deux méthodes d'emballage suivantes, et la solution de plate-forme RK adopte Structure 2.

```text
            fdt blob
|-----------------------------------|
|   |------|  |------|  |------|    |
|   | img0 |  | img1 |  | img2 |    | Structure 1: image within fdt_blob, i.e. itb =
|   |------|  |------|  |------|    |              fdt_blob( including img)
|-----------------------------------|

|--------------|------|------|------|
|              |      |      |      |
|   fdt blob   | img0 | img1 | img2 |Structure 2: image is outside the fdt_blob, i.e. itb =
|              |      |      |      |             fdt_blob + img
|--------------|------|------|------|
```

### 12.3 Configuration de la plate-forme {#123-platform-configuration}

#### 12.3.1 Support de la puce {#1231-chip-support}

Il a été publié comme une fonctionnalité officielle sur la plateforme du SDK: Veuillez consulter la section Page d'accueil pour connaître l'état de support de chaque fonction puce.

#### 12.3.2 Configuration du code {#1232-code-configuration}

Code de code:

```text
// Framework Code:
./common/image.c
./common/image-fit.c
./common/spl/spl_fit.c

// Platform Code:
./arch/arm/mack-rockchip/fit.c
./cmd/bootfit.c

// Tool Code:
./tools/mkimage.c
./tools/fit_image.c
```

Configurations & #160;:

```text
// U-Boot phase supports FIT
CONFIG_ROCKCHIP_FIT_IMAGE=y

// U-Boot phase: secure boot, anti-rollback, hardware crypto
CONFIG_FIT_SIGNATURE=y
CONFIG_FIT_ROLLBACK_PROTECT=y
CONFIG_DM_CRYPTO=y
CONFIG_FIT_HW_CRYPTO=y
// SPL phase: secure boot, anti-rollback, hardware crypto
CONFIG_SPL_FIT_SIGNATURE=y
CONFIG_SPL_FIT_ROLLBACK_PROTECT=y
CONFIG_SPL_DM_CRYPTO=y
CONFIG_SPL_FIT_HW_CRYPTO=y

// How many copies of uboot.itb does the uboot.img image contain, and how big is a single
copy of uboot.itb?
CONFIG_SPL_FIT_IMAGE_KB=2048
CONFIG_SPL_FIT_IMAGE_MULTIPLE=2

//The default output of uboot project after compilation is uboot.img in fit format;
otherwise it is the traditional RK formats uboot.img and trust.img.
CONFIG_ROCKCHIP_FIT_IMAGE_PACK=y
```

Comme le crypto peut être différent pour différentes plateformes, les paramètres de configuration de la fonction RSA sont également différents. Pour plus de détails, veuillez consulter le débrouillement général de la plate-forme actuelle.

```text
CONFIG_RSA_N_SIZE
CONFIG_RSA_E_SIZE
CONFIG_RSA_C_SIZE
```

Defconfig générique: [chip]_defconfig, p.ex. rv1126_defconifg, rk3568_defconifg. Si la solution FIT est une fonctionnalité officiellement publiée en SDK, la plupart de la configuration de base est déjà activée, et les options que les utilisateurs doivent se configurer sont les suivantes :

```text
// U-Boot Secure Boot and Anti-Rollback Mechanisms
CONFIG_FIT_SIGNATURE=y
CONFIG_FIT_ROLLBACK_PROTECT=y

// SPL Secure Boot and Anti-Rollback Mechanism
CONFIG_SPL_FIT_SIGNATURE=y
CONFIG_SPL_FIT_ROLLBACK_PROTECT=y
```

CONFIG_FIT_SIGNATURE non activé : uboot peut prendre en charge le démarrage de trois formats de firmware en même temps : android, uimage et fit (le SDK libéré choisira ceux qui seront activés en fonction des exigences de la plateforme). CONFIG_FIT_SIGNATURE activé: uboot prend uniquement en charge le firmware de démarrage.

#### 12.3.3 Fichier miroir {#1233-mirror-file}

La sortie finale du schéma FIT est deux firmwares formatés FIT pour le téléchargement, uboot.img (sans trust.img) et boot.img, et un fichier SPL pour l'emballage dans un chargeur. Fichier uboot.img uboot.itb = trust + u-boot.bin + mcu.bin(option) uboot.img = uboot.itb * N (N est normalement 2 copies)

Les fichiers de confiance et mcu proviennent du projet rkbin, et le script build les indexe automatiquement et les rapplique du projet rkbin. boot.img fichier boot.itb = noyau + fdt + ressource + ramdisk(facultatif) boot.img = boot.itb * M (M est normalement 1 copie) Configuration MCU Certaines plateformes peuvent être livrées avec le firmware MCU, qui peut être activé ou désactivé en fonction de la configuration TRUST ini correspondant à différents produits.

Exemple :

```text
// File: RKTRUST/RV1126TOS_TB.ini, for quick boot products, MCU enabled
[TOS]
TOSTA=bin/rv11/rv1126_tee_ta_tb_v1.04.bin
ADDR=0x00040000

// MCU configuration format: firmware path, boot address, status (okay or disabled).
// If disabled, mcu will not be packed into uboot.img.
[MCU]
MCU=bin/rv11/rv1126_mcu_v1.02.bin,0x108000,okay
```

Compression du micrologiciel Actuellement, certaines plateformes peuvent supporter la compression du sous-logiciel à l'intérieur de uboot.img, le support est comme suit:

| Plateforme | Format de compression | Firmware |
| --- | --- | --- |
| RV1126 | gzip, aucun | u-boot.bin, fiducie, mcu(facultatif) |

Les utilisateurs peuvent activer cela en ajoutant des attributs au TIF INI TRUST correspondant dans le projet rkbin.

Exemple :

```text
// RKTRUST/RV1126TOS_SPI_NOR_TINY.ini, for small capacity SPI Nor products.
[TOS]
TOS=bin/rv11/rv1126_tee_v1.02.bin
ADDR=0x08400000
[MCU]
MCU=bin/rv11/rv1126_mcu_v1.00.bin,0x208000,disabled

// Compression format: gzip or none, defaults to uncompressed if the following
configuration fields are not present.
[COMPRESSION]
COMPRESSION=gzip
```

Fichier SPL Le fichier SPL fait référence au spl/u-boot-spl.bin généré après la compilation, qui est responsable du démarrage du uboot.img au format FIT.Les utilisateurs doivent l'utiliser pour remplacer le miniloader non open source sur la plate-forme RK, et éventuellement paqueter comme chargeur. ./fit directory

Lorsque U-Boot est fait avec compilation, il génère le dossier . /fit dans le répertoire, qui contient un certain nombre de fichiers intermédiaires, comme décrit dans les sections suivantes. boot.img et uboot.img sont compilés et générés respectivement dans le cadre du projet sdk et du projet uboot. Cependant, boot.img avec support de démarrage sécurisé doit être reconditionné et signé dans le cadre du projet U-Boot, comme décrit dans les sections suivantes.

#### 12.3.4 Dossier ITS {#1234-its-file}

Le fichier pour uboot est . /fit/u-boot.its, créé dynamiquement par le script spécifié par CONFIG_SPL_FIT_GENERATOR dans defconfig, et visible après que le firmware ait été compilé avec succès. Le fichier pour le démarrage est situé dans le projet SDK :

```text
device/rockchip/[platform]/xxx.its  // [platform] is the platform directory:
```

#### 12.3.5 Outils connexes {#1235-related-tools}

```text
// Kernel packaging tools, which‘s automatically generated after compilation, exist under
both U-Boot and rkbin repositories(the one under U-Boot is generated in real-time
compilation).
./tools/mkimage
// Firmware Packaging Script
./make.sh
// Firmware re-signing script
scripts/fit-resign.sh
// Firmware Unpacking Script
scripts/fit-unpack.sh
// Firmware Replacement Script
./scripts/fit-repack.sh
```

L'utilisation des outils de scripts sera traitée dans les chapitres suivants, ici nous allons nous concentrer sur les paramètres de make.sh d'abord. Optionnel (les utilisateurs doivent décider s'ils le transmettent au cas par cas) --spl-new : Passer ce paramètre signifie utiliser le fichier spl actuellement compilé pour emballer le chargeur; sinon, utiliser le fichier spl dans le projet rkbin. --version-uboot [n] : Spécifie le numéro de version du firmware de uboot.img. n doit être un entier positif décimal. --version-boot [n] : Spécifie le numéro de version du firmware de boot.img. n doit être un entier positif décimal; --version-recovery [n] : Spécifie le numéro de version du firmware de recovery.img. n doit être un entier positif décimal; Requis (lorsque le démarrage est activé) : --rollback-index-uboot [n] : Spécifie le numéro de version du firmware anti-rollback de uboot.img, n doit être

être un nombre de nombres décimaux --rollback-index-boot [n] : Spécifie le nombre de versions du firmware boot.img anti-rollback. n doit être un nombre de nombres décimaux positifs; --rollback-index-recovery [n] : Spécifie le nombre de versions du firmware recovery.img anti-rollback. n doit être un nombre de nombres décimaux positifs; --no-check : Utilisé pour l'emballage sécurisé du firmware pour passer le contrôle automatique du script d'emballage sécurisé du firmware. Remarques:

1. Numéro de version firmware Anti-Rollback : Il est permis d'être activé pour une utilisation seulement si Secure Boot est activé, et le numéro de version est enregistré dans le OTP ou tout autre stockage sécurisé. Fonction principale : Pour empêcher que la version du firmware ne soit retournée pour des attaques de vulnérabilité.

2. Numéro de version du firmware : optionnel, par défaut à 0 si non spécifié. Fonction principale : tout comme un identifiant de version de firmware pour faciliter la gestion de la version du firmware par l'utilisateur.

### 12.4 Boot non sécurisé {#124-non-secure-boot}

#### 12.4.1 uboot.img {#1241-ubootimg}

Commande Compiler & #160;:

```text
./make.sh rv1126 --spl-new --uboot-version 10  // You may not specify --spl-new and --uboot-
version
```

Résultats de compilation:

```text
  ......
  CC      spl/common/spl/spl.o
  CC      spl/lib/display_options.o
  LD      spl/common/spl/built-in.o
  LD      spl/lib/built-in.o
  LD      spl/u-boot-spl
  OBJCOPY spl/u-boot-spl-nodtb.bin
  CAT     spl/u-boot-spl-dtb.bin
  COPY    spl/u-boot-spl.bin
  CFGCHK  u-boot.cfg

out:rv1126_spl_loader_v1.00.100.bin
fix opt:rv1126_spl_loader_v1.00.100.bin
merge success(rv1126_spl_loader_v1.00.100.bin)
/home4/cjh/uboot-nextdev

// generate rv1126_spl_loader_v1.00.100.bin (Replaced the traditional miniloader of the RK
platform with spl
// loader ini file source
pack loader(SPL) okay! Input: /home4/cjh/rkbin/RKBOOT/RV1126MINIALL.ini
//  Hints from the --spl-new parameter; users can choose not to add this parameter.
pack loader with new: spl/u-boot-spl.bin

// Generate uboot.img (with trust and uboot) with version 10
Image(no-signed, version=10):  uboot.img (FIT with uboot, trust...) is ready
// trust ini file source
pack uboot.img okay! Input: /home4/cjh/rkbin/RKTRUST/RV1126TOS.ini

Platform RV1126 is build OK, with exist .config
```

Sauvegarde d'emballage: Spécifiez plusieurs sauvegardes de uboot.img via la configuration defconfig:

```text
CONFIG_SPL_FIT_IMAGE_KB=2048    // the size of one itb
CONFIG_SPL_FIT_IMAGE_MULTIPLE=2 // Number of copies packaged
```

SPL détecte et boots U-Boot et confiance selon cette configuration, principalement pour faire face au problème de corruption de firmware non-démarrable causée par une perte anormale de puissance lors de la mise à niveau OTA.

#### 12.4.2 boot.img {#1242-bootimg}

Si la solution FIT est officiellement libérée en tant que fonctionnalité du SDK, un boot.img au format FIT sera généré après la compilation du SDK. Si vous voulez générer boot.img pour un démarrage sécurisé, vous devez mettre le boot.img généré par SDK sous U- Boot projet pour reconditionner et resigner le boot.img, parce que les outils de signature, configurations, paramètres, etc. du paquet firmware sécurisé sont tous originaires du projet U-Boot.

### 12.5 Démarrage sécurisé {#125-secure-boot}

Le programme FIT prend en charge le démarrage sécurisé, les CARACTÉRISTIQUES connexes sont les suivantes: sha256 + rsa2048 + pkcs-v2.1(pss) rembourrage Firmware Anti-Rollback Firmware resigning (signage à distance) Accélération matérielle Crypto

#### 12.5.1 Principe {#1251-principle}

##### 12.5.1.1 Processus de vérification {#12511-checking-process}

Maskrom vérifie le chargeur (y compris SPL, ddr, usbplug) Contrôles SPL uboot.img (y compris la confiance, U-Boot...) Contrôles U-Boot boot.img (y compris le noyau, fdt, ramdisk...) Actuellement, seul le mode de rembourrage de sécurité sha256+rsa2048+pkcs-v2.1(pss) est supporté par défaut.

##### 12.5.1.2 Stockage des clés {#12512-key-storage}

La clé RSA est emballée par mkimage dans u-boot.dtb et u-boot-spl.dtb, qui sont ensuite emballés dans u- boot.bin et u-boot-spl.bin. Le format de la clé RSA dans u-boot.dtb est le suivant (dito pour u-boot-spl.dtb):

```text
cjh@ubuntu:~/uboot-nextdev$ fdtdump u-boot.dtb | less
/dts-v1/;
....

/ {
    #address-cells = <0x00000001>;
    #size-cells = <0x00000001>;
    compatible = "rockchip,rv1126-evb", "rockchip,rv1126";
    model = "Rockchip RV1126 Evaluation Board";

    // Signature nodes are automatically inserted and generated by the mkimage tool. The
nodes hold information such as RSA-SHA algorithm type, RSA core factor parameters, and so
on.
    signature {
        key-dev {
            required = "conf";
            algo = "sha256,rsa2048";
            rsa,np = <0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000
0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000
0x00000000 0x1327f633 0x00000003 0x00000003 0x00000003 0xc7aead6a 0xb4c79f40 0xa82bdf76
0xfb2f8387 0xa1e06dce 0xd451a706 0xc7f865e3 0x3e2d7ca8 0x6a71762e 0x125f1828 0x36ab1a41
0xb7e9e852 0x7bd0011a 0x7279e0b8 0xf37e189c 0x8cf00963 0x00000100 0x00000000 0x00000000
0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000
0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000377 0x00000004
0x00000004 0x00000004 0x00000002 0x00000003 0x69616c40 0x00000003 0x6d634066 0x00000010
0x66633630 0x73797363>;
            rsa,c = <0x00000000>;
            rsa,r-squared = <0x00000000>;
            rsa,modulus = <0xc25ae693 0xc359f2a4 0xa866c89d 0xb7b1994f 0xf9f9f690 0x518d54a7
0xda0b83e8 0x06606e12 0x6ad1cbf9 0x92438edd 0x81e039c0 0x5d7322cc 0x124cdc80 0xa0c3288a
0x9265c3ae 0x6ac47a4b 0x00000003 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000
0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000
0x00000000 0x00000000 0x00000000 0x00000008 0x00000003 0x00000003 0x00000003 0x00000002
0x73657300 0x2f736572 0x00000000 0x2f64776d 0x00000003 0x6d634066 0x00000001 0x30303000
0x726f636b 0x67726600 0x00000008 0x00000003 0x00000004 0x00000001 0x30303000 0x726f636b
0x706d7567 0x00000003 0x00001000 0x00000003 0x00000002 0x6e616765 0x30000000 0x726f636b
0x706d7500 0x00000008>;
            rsa,exponent-BN = <0x00000000 0x00000000 0x00000000 0x00000000 0x00000000
0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000
0x00000000 0x00000000 0x00000000 0x00000003 0x00010001 0xe95771c5 0x00000800 0x64657600
0x616c6961 0x0000002c 0x30303030 0x00000034 0x30303000 0x2f64776d 0x00000002 0x65303030
0x0000001b 0x3132362d 0x00000003 0x00020000 0x00000003 0x00000002 0x65303230 0x0000001b
0x3132362d 0x6e000000 0xfe020000 0x00000042 0x0000006d 0x722d6d61 0x65303030 0x0000001b
0x3132362d 0x00000003 0x00001000 0x00000002 0x6e74726f 0x30000000 0x726f636b 0x706d7563
0x0000003e 0x00000004 0x00000004 0x00000004 0x00000000 0x00000050 0x636c6f63 0x40666634
0x00000014 0x2c727631 0x00000008>;
            rsa,exponent = <0x00000000 0x00000368>;
            rsa,n0-inverse = <0xe95771c5>;
            rsa,num-bits = <0x00000800>;
            key-name-hint = "dev";
        };
    };
```

SPL prend en charge le téléchargement de hash clé, la clé-dev de u-boot-spl.dtb aura un burn-key-hash supplémentaire = &lt;0x00000001&gt;; .

##### 12.5.1.3 Utilisation des clés {#12513-key-usage}

Le démarrage sécurisé de Maskrom au noyau est unifié en utilisant une clé publique RSA pour effectuer la vérification de sécurité : Maskrom vérifie le chargeur. La clé publique RSA doit être écrite dans l'en-tête du chargeur en utilisant l'outil PC rk_sign_tool . Lors du démarrage sécurisé, Maskrom obtient d'abord la clé publique RSA de l'en-tête du firmware de chargeur et vérifie sa légitimité; il utilise alors la clé pour vérifier la signature du firmware de chargeur. rk_sign_tool est disponible auprès du dépôt rkbin. U-Boot signera automatiquement le chargeur. SPL vérifie U-Boot et la confiance. SPL enregistre la clé publique RSA dans u-boot-spl.dtb, puis u-boot-spl.dtb est emballé dans le fichier u-boot-spl.bin (et finalement emballé dans le chargeur); SPL retire la clé publique RSA de son propre fichier dtb pour effectuer une vérification de sécurité sur le uboot.img pendant le démarrage sécurisé. U-Boot vérifie le démarrage. U-Boot enregistre la clé publique RSA dans u-boot.dtb, puis u-boot.dtb sera emballé dans le fichier u-boot.bin (et finalement emballé dans uboot.img); U-Boot prend la clé publique RSA de son propre fichier dtb pour vérifier la boot.img pendant le démarrage sécurisé. Par conséquent, la clé RSA du niveau actuel a déjà été vérifiée par le chargeur précédent dans le cadre de son propre firmware, garantissant ainsi la sécurité de la clé.

##### 12.5.1.4 Stockage des signatures {#12514-signature-storage}

Le résultat de la signature RSA est enregistré dans le fichier ita; et le contenu signé, spécifié par hashed-nodes , comprend les attributs de l'ensemble du noeud conf, les nœuds du firmware emballé, et ainsi de suite. Voici les informations de signature pour u-boot.itb, ditto pour boot.itb:

```text
cjh@ubuntu:~/uboot-nextdev$ fdtdump uboot.img | less
/dts-v1/;
......

    configurations {
        default = "conf";
        conf {
            description = "Rockchip armv7 with OP-TEE";
            // Current firmware version number
            rollback-index = <0x0000001c>;
            firmware = "optee";
            loadables = "uboot";
            fdt = "fdt";

            // Signed content and signature result, automatically inserted by mkimage
            signature {
                hashed-strings = <0x00000000 0x000000da>;
                // Specify the content to be signed
                hashed-nodes = "/", "/configurations", "/configurations/conf",
"/images/fdt", "/images/fdt/hash", "/images/optee", "/images/optee/hash", "/images/uboot",
"/images/uboot/hash";
                // Time of signing, signer, version
                timestamp = <0x5e9427b4>;
                signer-version = "2017.09-g8bb63db-200413-dirty #cjh";
                signer-name = "mkimage";
                // signature results!!(using sha256+rsa2048)
                value = <0x78397d5d 0xb9219a0b 0xa7cb91a7 0xe1f32867 0x62719d9b 0x8901200c
0xfcbac03a 0x1295ccc8 0x1cff9608 0xdf5f69d2 0x21391225 0x7af10ca7 0x5527864f 0xb13f527e
0xddf9ee62 0xea50199d 0x00000003 0x35362c72 0x00000004 0x00000017 0x77617265 0x00000002
0x00000009 0x23616464 0x6d616765 0x73006172 0x6f6e006c 0x72790064 0x61636b2d 0x7265006c
0x006b6579 0x69676e2d 0x706f7369 0x7a650074 0x75650073 0x69676e65 0x73686564 0x642d7374
0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000
0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000
0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000 0x00000000
0x00000000 0x00000000>;
                algo = "sha256,rsa2048";
                key-name-hint = "dev";
                sign-images = "fdt", "firmware", "loadables";
            };
        };
    };
```

##### 12.5.1.5 Anti-retour {#12515-anti-rollback}

Le démarrage sécurisé prend en charge la spécification du numéro de version actuel du firmware pour boot.img et uboot.img respectivement, si le numéro de version actuel du firmware est inférieur au numéro de version minimum sur la machine, le démarrage ne sera pas autorisé. Mise à jour minimale du numéro de version : Après avoir effectué la vérification de sécurité et confirmé que le système peut être démarré normalement, il est mis à jour au format OTP ou au stockage sécurisé.

#### 12.5.2 Préparation préliminaire {#1252-preliminary-preparation}

##### 12.5.2.1 Clé {#12521-key}

Exécutez les trois commandes suivantes sous U-Boot projet pour générer la paire de clés RSA pour la signature. Normalement, vous n'avez besoin de générer la paire de clés qu'une fois, et ensuite vous utiliserez cette paire de clés pour signer et vérifier le firmware, alors s'il vous plaît prendre bien soin de lui .

```text
// 1. Directory for keys: keys
mkdir -p keys

// 2. Use “rk_sign_tool” to generate privateKey.pem and publicKey.pem for RSA2048 (please
refer to the manual of rk_sign_tool), and rename them as: keys/dev.key and keys/dev.pubkey
respectively.

// 3. Generate a self-signed certificate using -x509 and a private key: keys/dev.crt
(essentially equivalent to a public key)
openssl req -batch -new -x509 -key keys/dev.key -out keys/dev.crt
```

Si l'erreur est signalée, il n'y a pas de fichier .rnd dans le répertoire utilisateur: Impossible de charger /home4/cjh//.rnd dans RNG 140522933268928:error:2406F079:random number generator:RAND_load_file:N'ouvrez pas le fichier:../crypto/rand/randfile.c:88:Filename=/home4/cjh//.rnd Veuillez le créer manuellement d'abord: touch ~/.rnd ls clés/ résultats de la vue:

```text
dev.crt  dev.key  dev.pubkey
```

Remarque : les noms « keys », « dev.key », « dev.crt » et « dev.pubkey » ne doivent pas être modifiés. Ils sont définis statiquement dans le fichier its ; les modifier fait échouer la création du paquet.

##### 12.5.2.2 Configuration {#12522-configuration}

Activer la configuration suivante pour le fichier defconfig d'U-Boot :

```text
// Required
CONFIG_FIT_SIGNATURE=y
CONFIG_SPL_FIT_SIGNATURE=y

// Optional
CONFIG_FIT_ROLLBACK_PROTECT=y       // boot.img anti-rollback
CONFIG_SPL_FIT_ROLLBACK_PROTECT=y   // uboot.img anti-rollback
```

Il est recommandé de vérifier la configuration en make menuconfig et ensuite de mettre à jour le fichier defconfig original en make savedefconfig. Cela peut éviter d'imposer une configuration de déficonfig et de provoquer des dépendances incorrectes, ce qui peut conduire à des défaillances de compilation.

##### 12.5.2.3 Firmware {#12523-firmware}

Faites une copie du boot.img généré dans le cadre du projet SDK vers le répertoire racine U-Boot.

#### 12.5.3 Compilation et emballage {#1253-compiling-and-packaging}

(1) Commandes de base (pas d'anti-retour):

```text
./make.sh rv1126 --spl-new --boot_img boot.img --recovery_img recovery.img
```

Résultats de compilation:

```text
......

// After compilation, generate signed uboot.img and boot.img.
start to sign rv1126_spl_loader_v1.00.100.bin
......
sign loader ok.
......
Image(signed, version=0):  uboot.img (FIT with uboot, trust...) is ready
Image(signed, version=0):  recovery.img (FIT with kernel, fdt, resource...) is ready
Image(signed, version=0):  boot.img (FIT with kernel, fdt, resource...) is ready
Image(signed):  rv1126_spl_loader_v1.05.106.bin (with spl, ddr, usbplug) is ready
pack uboot.img okay! Input: /home4/cjh/rkbin/RKTRUST/RV1126TOS.ini

Platform RV1126 is build OK, with new .config(make rv1126-secure_defconfig)
```

(2) Commande étendue 1: Si l'anti-rollback est activé, le paramètre runback doit être ajouté à la commande susmentionnée dans (1) .

Exemple :

```text
// Specify the minimum version numbers of uboot.img and boot.img as 10 and 12, respectively.
./make.sh rv1126 --spl-new --boot_img boot.img --recovery_img recovery.img --rollback-index-
uboot 10 --rollback-index-boot 12 --rollback-index-recovery 12
```

Résultats de compilation:

```text
......

// After compilation, the signed uboot.img and boot.img are generated and contain the anti-
rollback version number.
start to sign rv1126_spl_loader_v1.00.100.bin
......
sign loader ok.
......
Image(signed, version=0, rollback-index=10):  uboot.img (FIT with uboot, trust) is ready
Image(signed, version=0, rollback-index=12):  recovery.img (FIT with kernel, fdt,
resource...) is ready
Image(signed, version=0, rollback-index=12):  boot.img (FIT with kernel, fdt, resource...)
is ready
Image(signed):  rv1126_spl_loader_v1.00.100.bin (with spl, ddr, usbplug) is ready
```

(3) Commande étendue 2 Si vous voulez télécharger le hash à clé publique vers OTP/eFUSE, vous devez ajouter le paramètre --burn-key- hash au (1) ou (2) ci-dessus.

Exemple :

```text
// Specify the minimum version numbers of uboot.img and boot.img as 10 and 12, respectively.
// it is require to download  the public key hash into OTP/eFUSE at SPL stage
./make.sh rv1126 --spl-new --boot_img boot.img --recovery_img recovery.img --rollback-index-
uboot 10 --rollback-index-boot 12 --rollback-index-recovery 12 --burn-key-hash
```

Résultats de compilation:

```text
......

// enable burn-key-hash
### spl/u-boot-spl.dtb: burn-key-hash=1

// After compilation, the signed uboot.img and boot.img are generated and contain the anti-
rollback version number.
start to sign rv1126_spl_loader_v1.00.100.bin
......
sign loader ok.
......
Image(signed, version=0, rollback-index=10):  uboot.img (FIT with uboot, trust) is ready
Image(signed, version=0, rollback-index=12):  recovery.img (FIT with kernel, fdt,
resource...) is ready
Image(signed, version=0, rollback-index=12):  boot.img (FIT with kernel, fdt, resource...)
is ready
Image(signed):  rv1126_spl_loader_v1.00.100.bin (with spl, ddr, usbplug) is ready
```

Lors de la mise en marche et du démarrage, SPL va imprimer : RSA : Write key hash avec succès. (4) Notes de précaution : --boot_img : Optionnel, spécifie le boot.img à signer. --recovery_img : Optionnel, spécifie le recovery.img à signer.

--rollback-index-uboot , --rollback-index-boot , --rollback-index-recovery : Optionnel, spécifie le numéro de version anti-rollback. --spl-new : Si la commande compilation n'a pas ce paramètre, le chargeur sera emballé avec le fichier spl dans rkbin par défaut; sinon, le chargeur sera emballé avec le fichier spl de la compilation courante. Comme le u-boot-spl.dtb doit être emballé dans la clé publique RSA (de l'utilisateur), le SDK publié par RK ne soumettra pas le fichier spl dans le dépôt rkbin pour prendre en charge le démarrage sécurisé. Par conséquent, l'utilisateur doit spécifier ce paramètre lors de la compilation. Cependant, les utilisateurs peuvent aussi soumettre leur propre version spl au projet rkbin, et après cela ils peuvent compiler le firmware sans spécifier ce paramètre, et utiliser cette version stable du fichier spl à chaque fois. La compilation génère trois micrologiciels : chargeur, uboot.img et boot.img, dont l'un peut être mis à jour individuellement tant que la clé RSA n'a pas été modifiée.

#### 12.5.4 Principes de vérification {#1254-checking-principles}

(1) Maskrom vérifie SPL OTP sans télécharger la clé: Maskrom effectue un processus de démarrage non sécurisé. OTP avec clé de téléchargement : Maskrom vérifie la clé dans le chargeur, il doit être le même que celui dans l'OTP pour démarrer la vérification de sécurité, sinon, il ne la laissera pas démarrer. (2) SPL vérifie U-Boot CONFIG_SPL_FIT_SIGNATURE=y: SPL effectuera sûrement une vérification de sécurité sur uboot.img, et seulement si la vérification réussit le démarrage peut être effectué ; Et si uboot.img n'a pas de signature ou si la vérification échoue, le démarrage ne sera pas effectué. CONFIG_SPL_FIT_SIGNATURE=n: SPL ne contient pas de code sécurisé lié au démarrage et ne doit pas vérifier uboot.img (qu'il soit signé ou non). (3) U-Boot vérifie le démarrage/récupération CONFIG_FIT_SIGNATURE=y: U-Boot effectue définitivement des contrôles de sécurité sur boot.img/recovery.img, et démarre uniquement lorsque les vérifications sont réussies; boot.img/recovery.img n'est pas signé ou ne fait pas l'objet d'une vérification, et ne démarre pas. CONFIG_FIT_SIGNATURE=n: U-Boot lui-même ne contient aucun code sécurisé lié au démarrage et ne doit pas vérifier boot.img/recovery.img (quel que soit le signe ou non).

Remarque : si le niveau actuel vérifiera ou non le niveau ultérieur n'a rien à voir avec la signature du niveau actuel du firmware. Cela dépend uniquement de la présence de code pour le démarrage sécurisé, c'est-à-dire si la configuration ci-dessus est définie à y ou non.

#### 12.5.5 Information sur le démarrage {#1255-booting-information}

Voici les informations pour Secure Boot:

```text
BW=32 Col=10 Bk=8 CS0 Row=15 CS=1 Die BW=16 Size=1024MB
out
U-Boot SPL board init
U-Boot SPL 2017.09-gacb99c5-200408-dirty #cjh (Apr 09 2020 - 20:51:21)
unrecognized JEDEC id bytes: 00, 00, 00

Trying to boot from MMC1
// SPL completes signature checking
sha256,rsa2048:dev+
// Anti-rollback detection: the current uboot.img firmware version number is 10, the minimum
version number of this machine is 9.
rollback index: 10 >= 9, OK
// SPL completes hash checkings for each sub-mirror
### Checking optee ... sha256+ OK
### Checking uboot ... sha256+ OK
### Checking fdt ... sha256+ OK

Jumping to U-Boot via OP-TEE
I/TC:
E/TC:0 0 plat_rockchip_pmu_init:2003 0
E/TC:0 0 plat_rockchip_pmu_init:2006 cpu off
E/TC:0 0 plat_rockchip_pmusram_prepare:1945 pmu sram prepare 0x14b10000 0x8400880 0x1c
E/TC:0 0 plat_rockchip_pmu_init:2020 pmu sram prepare
E/TC:0 0 plat_rockchip_pmu_init:2056 remap
I/TC: OP-TEE version: 3.6.0-233-g35ecf936 #1 Tue Mar 31 08:46:13 UTC 2020 arm
I/TC: Next entry point address: 0x00400000
I/TC: Initialized

U-Boot 2017.09-gacb99c5-200408-dirty #cjh (Apr 09 2020 - 20:51:21 +0800)

Model: Rockchip RV1126 Evaluation Board
PreSerial: 2
DRAM:  1023.5 MiB
Sysmem: init
Relocation Offset: 00000000, fdt: 3df404e0
Using default environment

dwmmc@ffc50000: 0
Bootdev(atags): mmc 0
MMC0: HS200, 200Mhz
PartType: EFI
boot mode: normal
conf: sha256,rsa2048:dev+
resource: sha256+
DTB: rk-kernel.dtb
FIT: signed, conf required
HASH(c): OK

I2c0 speed: 400000Hz
PMIC:  RK8090 (on=0x10, off=0x00)
vdd_logic 800000 uV
vdd_arm 800000 uV
vdd_npu init 800000 uV
vdd_vepu init 800000 uV
......

Hit key to stop autoboot('CTRL+C'):  0
### Booting FIT Image at 0x3d8122c0 with size 0x0052b200
Fdt Ramdisk skip relocation
### Loading kernel from FIT Image at 3d8122c0 ...
   Using 'conf' configuration
   // uboot completes signature checking
   Verifying Hash Integrity ... sha256,rsa2048:dev+ OK
   // Anti-rollback detection: the current boot.img firmware version number is 22, the
minimum version number of this machine is 21
   Verifying Rollback-index ... 22 >= 21, OK
   Trying 'kernel' kernel subimage
     Description:  Kernel for arm
     Type:         Kernel Image
     Compression:  uncompressed
     Data Start:   0x3d8234c0
     Data Size:    5349248 Bytes = 5.1 MiB
     Architecture: ARM
     OS:           Linux
     Load Address: 0x02008000
     Entry Point:  0x02008000
     Hash algo:    sha256
     Hash value:   64b4a0333f7862967be052a67ee3858884fcefebf4565db5c3828a941a15f34a
   Verifying Hash Integrity ... sha256+ OK  // Complete the kernel's hash verifications
### Loading ramdisk from FIT Image at 3d8122c0 ...
   Using 'conf' configuration
   Trying 'ramdisk' ramdisk subimage
     Description:  Ramdisk for arm
     Type:         RAMDisk Image
     Compression:  uncompressed
     Data Start:   0x3dd3d4c0
     Data Size:    0 Bytes = 0 Bytes
     Architecture: ARM
     OS:           Linux
     Load Address: 0x0a200000
     Entry Point:  unavailable
     Hash algo:    sha256
     Hash value:   e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
   Verifying Hash Integrity ... sha256+ OK  // Complete the verification for Hash of the
ramdisk
   Loading ramdisk from 0x3dd3d4c0 to 0x0a200000
### Loading fdt from FIT Image at 3d8122c0 ...
   Using 'conf' configuration
   Trying 'fdt' fdt subimage
     Description:  Device tree blob for arm
     Type:         Flat Device Tree
     Compression:  uncompressed
     Data Start:   0x3d812ec0
     Data Size:    66974 Bytes = 65.4 KiB
     Architecture: ARM
     Load Address: 0x08300000
     Hash algo:    sha256
     Hash value:   8fb1f170766270ed4f37cce4b082a51614cb346c223f96ddfe3526fafc5729d7
   Verifying Hash Integrity ... sha256+ OK // Complete the verification for hash of fdt
   Loading fdt from 0x3d812ec0 to 0x08300000
   Booting using the fdt blob at 0x8300000
   Loading Kernel Image from 0x3d8234c0 to 0x02008000 ... OK
   Using Device Tree in place at 08300000, end 0831359d
Adding bank: 0x00000000 - 0x08400000 (size: 0x08400000)
Adding bank: 0x0848a000 - 0x40000000 (size: 0x37b76000)
Total: 236.327 ms

Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0xf00
[    0.000000] Linux version 4.19.111 (cjh@ubuntu) (gcc version 6.3.1 20170404 (Linaro GCC
6.3-2017.05)) #28 SMP PREEMPT Wed Mar 25 16:03:27 CST 2020
[    0.000000] CPU: ARMv7 Processor [410fc075] revision 5 (ARMv7), cr=10c5387d
```

### 12.6 Signature indépendante {#126-independent-signature}

En fonction des caractéristiques du format FIT, la signature indépendante implique le déballage, le reconditionnement et la signature d'un firmware non signé. Ce chapitre présentera d'abord le processus d'exploitation, suivi des outils pertinents. La fonctionnalité de signature indépendante ne sera prise en charge qu'à partir de janvier 2025, alors assurez-vous que les dépôts uboot et rkbin contiennent les correctifs pertinents: dépôt uboot:

```text
91b5d8722da scripts: Add fit-sign.sh
554ddf99bfb scripts: fit-core.sh: Add fit_signcfg export support
cb458c93a05 scripts: fit-core.sh: Add --no-sign support
bc02f36c3b2 scripts: fit-unpack: Support none digest node
```

rkbin dépôts:

```text
44216040fad tools: build mkimage/fit_check_sign with -static
88d46662a9b tools: Add fit sign tools support
```

#### 12.6.1 Processus de signature {#1261-signature-process}

La personne qui compile le firmware:

1. Consultez la section Secure Boot, ouvrez la configuration pertinente.

2. Compiler:

```text
./make.sh rk3588 --spl-new --no-sign   # must append --spl-new --no-sign
```

générer après compilation:

```text
uboot.img
rk3588_spl_loader_v1.18.113.bin
fit/fit_signcfg/
```

3. Envoyez les trois fichiers générés et les autres fichiers FIT à signer (p. ex. boot.img, recovery.img) à la personne ou au serveur responsable de la signature.

Note :Le chargeur généré et uboot ont une relation de correspondance stricte avec le fit_signcfg, et ne peuvent être mélangés avec d'autres firmware du même nom compilés à tout moment pour participer à la signature, sinon le script Signature signalera une erreur. La personne ou le serveur responsable de la signature:

1. Créer un répertoire de travail (tout nom) :

```text
$ mkdir workspace
$ cd workspace
$ mkdir keys src output
```

2. Téléchargez le dépôt rkbin et copiez ou liez le répertoire d'outils dans rkbin au répertoire de l'espace de travail :

```text
$ cp ~/rkbin/tools/ ./ -R
```

3. Reportez-vous à la précédente chapte Secure Boot, Mettez la paire de touches RSA dans le répertoire des clés, et mettez le firmware et le répertoire fit_signcfg à signer dans le répertoire src. Le chargeur, l'uboot et le fit_signcfg sont requis, et d'autres micrologiciels FIT à signer (par exemple boot.img, recovery.img), etc. peuvent également être placés. Par exemple:

```text
cjh@sys2:/home4/cjh/rkbin/workspace$ tree
├── keys
│   ├── dev.crt
│   ├── dev.key
│   └── dev.pubkey
├── output
├── src
│   ├── fit_signcfg
│   │   ├── MINIALL.ini
│   │   ├── sign.readonly_config
│   │   └── test_images.tar.gz
│   ├── boot.img
│   ├── recovery.img
│   ├── rk3588_spl_loader_v1.18.113.bin
│   └── uboot.img
└── tools
    ├── bmp2gray16
    ├── boot_merger
    ├── burner_image_kits
    │   ├── make.sh
    │   ├── make_slc_nand.sh
    ......
```

4. Exécuter la signature:

```text
$ ./tools/fit-sign.sh --key-dir keys/ --src-dir src/ --out-dir output/
```

Le processus de signature ne modifie pas les fichiers sources du répertoire src. Après la signature réussie, tous les firmwares signés seront générés dans le répertoire de sortie:

```text
$ tree output/
output/
├── boot.img
├── recovery.img
├── rk3588_spl_loader_v1.18.113.bin
└── uboot.img
```

#### 12.6.2 Scénario de signature {#1262-signature-script}

Les outils de signature indépendants ont été soumis au dépôt rkbin, et le script à appeler pour les développeurs est : ./tools/fit-sign.sh .

```text
$ ./tools/fit-sign.sh -h

Usage:
    ./tools/fit-sign.sh [args]

Args:
    --key-dir                  <dir>                         | Mandatory
    --src-dir                  <dir>                         | Mandatory
    --out-dir                  <dir>                         | Mandatory
    --burn-key-hash                                          | Optional
    --rollback-index           <image1 n1> <image2 n2> ...   | Optional
    --version                  <image1 n1> <image2 n2> ...   | Optional
```

--key-dir: Requis. Points vers le répertoire de la clé RSA. --src-dir: Required. Points du répertoire firmware à signer, qui doit contenir les répertoires chargeur, uboot, fit_signcfg. --out-dir: Requis. Points vers le répertoire de sortie signé. --burn-key-hash: optional. Aucun paramètre supplémentaire n'est nécessaire pour permettre à SPL de hacher les clés publiques RSA vers OTP. --rollback-index: optionnel. Assigner le numéro de version anti-repliage au firmware correspondant, qui est exprimé en format décimal. --version: optionnelle. Assigner un numéro de version de fichier régulier au firmware correspondant, qui est représenté en formations décimales. Par exemple:

```text
./tools/fit-sign.sh --key-dir keys/ --src-dir src/ --out-dir output/ --version uboot.img 1
boot.img 3 --rollback-index uboot.img 3 boot.img 5
```

#### 12.6.3 Configuration de la signature {#1263-signature-configuration}

Afin de s'assurer strictement que les fonctionnalités spécifiées lors de la signature sont activées dans les codes SPL et UBOOT, des fichiers supplémentaires liés aux enregistrements de configuration seront générés lors de la compilation du firmware. Le script de signature doit utiliser ces fichiers.

```text
$ tree fit_signcfg/
fit_signcfg/
├── MINIALL.ini # Package the ini file for loader.
├── sign.readonly_config # Record files related to the current compilation configuration,
uboot, and loader version.
└── test_images.tar.gz # Temporarily useless, ignore.
```

### 12.7 Signature à distance {#127-remote-signature}

La signature indépendante nécessite le téléchargement du firmware complet à la personne ou au serveur responsable de la signature, ce qui a un certain impact sur la quantité et la vitesse des données transmises, tandis que le mécanisme de signature à distance est une solution plus légère. Les deux régimes ont leurs propres avantages et inconvénients, veuillez choisir selon vos besoins.

#### 12.7.1 Idées de mise en œuvre {#1271-implementation-idea}

Comme il ne peut obtenir que la clé publique du serveur, les utilisateurs utilisent d'abord la clé privée temporaire + clé publique du serveur pour emballer et signer le firmware une fois sur le PC local, qui générera le firmware sécurisé avec la signature temporaire et les données signées; L'objectif de la clé publique est de paqueter la clé publique dans un fichier dtb à utiliser pendant le processus de démarrage sécurisé; l'objectif de la clé privée est pour la signature temporaire. L'utilisateur envoie les données signées au serveur (pas besoin d'envoyer l'ensemble du firmware, ce qui permet d'économiser du temps), le serveur utilise la clé privée pour signer les données signées, puis retourne la signature à l'utilisateur; L'utilisateur remplace la signature temporaire dans le firmware sécurisé par cette signature pour obtenir le firmware sécurisé final à télécharger.

#### 12.7.2 Données signées {#1272-signed-data}

Les données signées mentionnées dans la section ci-dessus contiennent : fdt blob configuration + submirror hash set. fdt blob configuration node `hashed-nodes spécifie une série de nœuds dont le contenu est incorporé dans les données signées.

```text
cjh@ubuntu:~/uboot-nextdev$ fdtdump uboot.img | less
/dts-v1/;
......

configurations {
        default = "conf";
        conf {
            description = "Rockchip armv7 with OP-TEE";
            rollback-index = <0x0000001c>;
            firmware = "optee";
            loadables = "uboot";
            fdt = "fdt";

            signature {
                hashed-strings = <0x00000000 0x000000da>;
                // The contents of these nodes are incorporated into the signed data
                hashed-nodes = "/", "/configurations/conf", "/images/fdt",
"/images/fdt/hash", "/images/optee", "/images/optee/hash", "/images/uboot",
"/images/uboot/hash";
                ......
```

L'ensemble de hachages de sous-miroir. mkimage génère automatiquement des valeurs de hachage pour chaque sous-miroir et les ajoute aux nœuds de hachage. Toutes les valeurs de hachage du sous-miroir spécifiées par des images de signe sont incorporées dans les données signées (essentiellement, les nœuds de hachage sont spécifiés via des noeuds de hachage ).

Exemple :

```text
cjh@ubuntu:~/uboot-nextdev/u-boot$ fdtdump fit/u-boot.itb | less

/dts-v1/;
......

/ {
    totalsize = <0x000bb600>;
    timestamp = <0x5ecb3553>;
    description = "Simple image with OP-TEE support";
    #address-cells = <0x00000001>;
    images {
        uboot {
            data-size = <0x0007ed54>;
            data-position = <0x00000a00>;
            description = "U-Boot";
            type = "standalone";
            os = "U-Boot";
            arch = "arm";
            compression = "none";
            load = <0x00400000>;
            hash {
                // The hash of the uboot image, automatically calculated and generated
by the mkimage tool
                value = <0xeda8cd52 0x8f058118 0x00000003 0x35360000 0x6f707465
0x0000009f 0x00000091 0x00000000>;
                algo = "sha256";
            };
};
......
```

#### 12.7.3 Étapes détaillées {#1273-detailed-steps}

Les paires de clés RSA utilisées pour signer le firmware sont: dev.key, dev.pubkey et dev.crt. dev.key est détenu par le serveur distant comme la clé privée, et l'utilisateur n'a que dev.pubkey et dev.crt.

Étape 1: Dans l'environnement local du projet U-Boot: l'utilisateur met dev.crt dans le répertoire des clés, puis utilise l'outil --rk_sign_tool-- pour générer une clé privée temporaire aléatoire, le nom de dev.key et le mettre dans le répertoire des clés. Reportez-vous à la section ci-dessus (mais ajoutez --no-check au paramètre compilation) pour générer le firmware uboot.img et boot.img (qui ne seront pas utilisés à la fin, quels utilisateurs ont besoin des fichiers intermédiaires).

Note : La commande compilation doit spécifier le paramètre --no-check , sinon l'auto-vérification du script d'emballage échouera en raison de l'inadéquation entre dev.key et dev.crt. Par exemple:

```text
./make.sh rv1126 --spl-new --boot_img boot.img --rollback-index-uboot 10 --rollback-index-
boot 12 --no-check
```

En plus de générer le firmware signé uboot.img et boot.img, les utilisateurs peuvent également obtenir des fichiers intermédiaires dans le répertoire fit/

```text
// Signed content (data2sign means: data to sign)
fit/uboot.data2sign
fit/boot.data2sign

// Signed itb files (using a temporary private key), our img files are obtained from
multiple backups of them
fit/uboot.itb
fit/boot.itb
```

Étape 2: L'utilisateur envoie uboot.data2sign au serveur distant. En supposant que le serveur distant détient la clé privée dev.key, utilisez la commande suivante pour signer et afficher le résultat de signature : uboot.sig

```text
openssl dgst -sha256 -sign dev.key -sigopt rsa_padding_mode:pss -out uboot.sig
uboot.data2sign
```

Le serveur renvoie le fichier de résultat de signature uboot.sig à l'utilisateur, qui utilise uboot.sig pour remplacer la signature temporaire dans uboot.itb:

```text
./scripts/fit-resign.sh -f fit/uboot.itb -s uboot.sig // A new uboot.img will be generated
and used for downloading.
```

C'est pour le fichier boot.itb. De ce fait, l'utilisateur obtient le firmware uboot.img et boot.img, qui est valide. Remarques:

Le fichier itb spécifié par -f dans fit-resign.sh n'est pas un fichier img. Le script générera le fichier img après la ré- signature de l'itb. Le fichier itb utilisé pour exécuter fit-resign.sh doit avoir été compilé à l'étape 1, c'est-à-dire que le fichier itb et le fichier data2sign sont en correspondance individuelle car les informations de data2sign contiennent l'horodatage auquel le fichier itb a été généré, c'est-à-dire /timestamp = &lt;... &gt; . Donc, même s'il n'y a pas de changement de code actuel, le recompiling pour obtenir un nouveau uboot.itb et le remplacement de uboot.sig dans le nouveau uboot.itb va encore causer une défaillance de démarrage sécurisée! Comme il n'y a pas de clé privée, le chargeur doit être envoyé séparément au côté serveur pour la signature.

### 12.8 Déballage des micrologiciels {#128-firmware-unpacking}

L'utilisateur peut décompresser le firmware à l'aide d'un script, tel que boot.img:

```text
cjh@ubuntu:~/uboot-nextdev$ ./scripts/fit-unpack.sh -f boot.img -o out
Unpack to directory out:
  fdt                 : 82813 bytes... sha256+
  kernel              : 5844640 bytes... sha256+
  ramdisk             : 0 bytes... sha256+
  resource            : 120832 bytes... sha256+
```

Si img contient plusieurs sauvegardes, le script ne décompacte que le premier itb ; sha256+ signifie que le firmware n'est pas corrompu, sinon il affiche sha256-.

### 12.9 Remplacement du micrologiciel {#129-firmware-replacement}

Les utilisateurs peuvent remplacer par lot le sous-logiciel à l'aide de scripts. Par exemple: remplacer bl31.elf propre dans l'autre uboot_legacy.img:

1. Compilez votre propre uboot.img avec votre propre bl31.elf

2. Décompresser uboot_legacy.img dans le répertoire out/ avec fit-unpack.sh

```text
cjh@ubuntu:~/uboot-nextdev$ ./scripts/fit-unpack.sh -f uboot_legacy.img -o out/

uboot_legacy.img: Device Tree Blob version 17, size=2560, boot CPU=0, string block
size=197, DT structure block size=2204
Unpack to directory out:
  uboot               : 576352 bytes... sha256+
  atf-1               : 69089 bytes... sha256+
  atf-2               : 36864 bytes... sha256+
  atf-3               : 24576 bytes... sha256+
  optee               : 228134 bytes... sha256+
  fdt                 : 8867 bytes... sha256+
```

3. Supprimer tous les fichiers atf-xxx du répertoire out/.

4. Utilisez fit-repack.sh pour remplacer tous les sous-miroirs dans out/ dans votre propre uboot.img. À ce stade, la nouvelle

uboot.img contient votre propre bl31 et les autres sous-miroirs dans uboot_legacy.img, ce qui permet d'obtenir l'effet de remplacement souhaité.

```text
cjh@ubuntu:~/uboot-nextdev$ ./scripts/fit-repack.sh -f uboot.img -d out/

uboot.img: Device Tree Blob version 17, size=2560, boot CPU=0, string block size=197,
DT structure block size=2204
Unpack to directory out/repack/:
  uboot               : 576352 bytes... sha256+
  atf-1               : 69089 bytes... sha256+
  atf-2               : 36864 bytes... sha256+
  atf-3               : 24576 bytes... sha256+
  optee               : 228134 bytes... sha256+
  fdt                 : 8867 bytes... sha256+
  ......
Image(repack):  uboot.img is ready
```

Explication du principe : La stratégie de remplacement du sous-miroir n'est pas de remplacer mon sous-miroir par son uboot.img, mais de remplacer son sous-miroir par mon uboot.img. Raison : l'atf-xxx dans uboot.img vient de bl31.elf, le nombre d'atf-xxx contenu dans l'ancien et nouveau bl31.elf peut être différent, et si elle est différente, il ne peut pas être remplacé également. Bien que le nombre de sous-miroirs autres qu'atf-xxx tels que u-boot, bl32, mcu, etc. soient fixes, cette stratégie de substitution inverse est utilisée pour soutenir le remplacement de bl31.elf. La stratégie décrite ci-dessus décrit le remplacement de bl31.elf, et la même stratégie s'applique au remplacement d'autres sous-miroirs.

### 12.10 Contrôle de sécurité Étape par étape {#1210-safety-checking-step-by-step}

1. Saisissez le répertoire u-boot, ouvrez les configs/rxxxxx_defconfig de la plate-forme correspondante et sélectionnez la configuration suivante :

```text
// Required
CONFIG_FIT_SIGNATURE=y
CONFIG_SPL_FIT_SIGNATURE=y

// Optional
CONFIG_FIT_ROLLBACK_PROTECT=y       // boot.img anti-rollback
CONFIG_SPL_FIT_ROLLBACK_PROTECT=y   // uboot.img anti-rollback
```

2. Effectuez les opérations suivantes pour générer des clés :

```text
mkdir -p keys
../rkbin/tools/rk_sign_tool kk --bits 2048 --out .
cp privateKey.pem keys/dev.key && cp publicKey.pem keys/dev.pubkey
openssl req -batch -new -x509 -key keys/dev.key -out keys/dev.crt
```

Note: Cette étape peut être effectuée une seule fois, puis enregistrer ces clés correctement.

3. Compilez et signez, prenez rv1126 comme exemple (si vous compilez et signez un autre micrologiciel à puce, comme rk3566, il suffit de changer rv1126 en rk3566 dans la commande suivante):

```text
// Linux: Copy boot.img and recovery.img to the u-boot file, execute the following script to
sign loader,uboot,boot,recovery, set the anti-version rollback number of
uboot,boot,recovery, and note that the anti-rollback version number is configured according
to the need.
./make.sh rv1126 --spl-new --boot_img boot.img --recovery_img recovery.img --rollback-index-
uboot 1 --rollback-index-boot 2

// Android: signature loader, uboot, set uboot anti-version rollback number, and note that
the anti-rollback version number is configured according to the need.
./make.sh rv1126 --spl-new --rollback-index-uboot 1
```

Si la compilation apparaît :

```text
Can't load XXXXXX//.rnd into RNG
```

Exécuter :

```text
touch ~/.rnd
```

4. Téléchargement de hash à clé publique :

```text
// Linux: Copy boot.img and recovery.img to the u-boot file, execute the following script to
sign loader,uboot,boot,recovery, set the anti-rollback version number of
uboot,boot,recovery, note that the anti-rollback version number is configured according to
the need to enable the downloading of the key hash
./make.sh rv1126 --spl-new --boot_img boot.img --recovery_img recovery.img --rollback-index-
uboot 1 --rollback-index-boot 2 --burn-key-hash

// Android: Sign loader,uboot, set the anti-rollback version number of uboot, note that the
anti-rollback version number is configured according to the need to enable the downloading
of the key hash
./make.sh rv1126 --spl-new --rollback-index-uboot 1 --burn-key-hash
```

Note : Cette étape configurerait --burn-key-hash après vérification du développement du produit entier, sinon la sécurité est activée. Et seul le firmware signé peut être mis à jour pendant le développement de produit.

5. Autres signatures firmware pour Android : Veuillez vous référer à -Rockchip_Developer_Guide_Secure_Boot_for_UBoot_Next_Dev_CN.md

## 13. Chapitre-13 Botte rapide {#13-chapter-13-fast-boot}

### 13.1 Support pour puces {#131-chip-support}

rv1126

### 13.2 Support de stockage {#132-storage-support}

eMMC spi ni

### 13.3 Soutien au démarrage {#133-bootrom-support}

Actuellement, le spi ni le pilote de bootrom prend en charge le mode DMA 4 fils pour charger le firmware de niveau inférieur, ce support a été configuré directement dans le USBplug lors de la gravure du firmware, les clients n'ont pas besoin de configurer à nouveau. eMMC n'a pas été optimisé pour cela.

### 13.4 Soutien SPL U-Boot {#134-u-boot-spl-support}

Le démarrage rapide au format FIT est pris en charge par U-Boot SPL, ainsi que l'entrée de frappe en mode chargeur et la détection de batterie faible. Configurations & #160;:

```text
CONFIG_SPL_KERNEL_BOOT=y             // Enable quick boot function
CONFIG_SPL_BLK_READ_PREPARE=y        // Enable preloading function
CONFIG_SPL_MISC_DECOMPRESS=y         // Enable decompression function
CONFIG_SPL_ROCKCHIP_HW_DECOMPRESS=y
```

U-Boot SPL prend en charge la fonction de précharge, après avoir activé la fonction de précharge, le firmware peut être chargé lors de l'exécution d'autres programmes. Actuellement, il est principalement utilisé pour précharger le ramdisk. Par exemple, précharger un disque ram compacté gzip, la commande compression :

```text
cat ramdisk | gzip -n -f -9 > ramdisk.gz
```

Le fichier est configuré comme suit :

```text
ramdisk {
    data = /incbin/("./images-tb/ramdisk.gz");
    compression = "gzip"; // compression format
    type = "ramdisk";
    arch = "arm";
    os = "linux";
    preload = <1>;        // preloaded symbol
    comp = <0x5800000>;   // loading address
    load = <0x2800000>;   // decompression address
    decomp-async;         // asynchronous decompression
    hash {
        algo = "sha256";
        uboot-ignore = <1>; // No hash checks.
    };
};
```

Compiler le firmware, p.ex. compiler le firmware rv1126 eMMC:

```text
./make.sh rv1126-emmc-tb && ./make.sh --spl
```

### 13,5 Configuration de l'unité de mesure {#135-mcu-configuration}

Actuellement, le rôle principal de mcu est d'aider le système à démarrer et initialiser les modules ISP et autres à l'avance. noyau prendra le contrôle de ces modules matériels après le démarrage. Configuré dans le fichier de puces correspondant à rkbin/RKTRUST, en utilisant comme exemple rv1126:

```text
[MCU]
MCU=bin/rv11/rv1126_mcu_v1.02.bin,0x108000,okay // Configure the corresponding firmware
location, boot address and enable flag
```

Adresse du programme mcu:

```text
https://10.10.10.29/admin/repos/rtos/rt-thread/rt-thread-amp
https://10.10.10.29/admin/repos/rk/mcu/hal
```

Une fois que U-Boot est compilé, il va charger le firmware mcu dans uboot.img. Lorsque le système se met en marche, SPL analyse et charge le micrologiciel mcu de uboot.img.

### 13.6 Soutien au noyau {#136-kernel-support}

Configuration :

```text
CONFIG_ROCKCHIP_THUNDER_BOOT=y           // Enable quick boot function
CONFIG_ROCKCHIP_THUNDER_BOOT_MMC=y       // Enable the support for emmc
                        quick boot optimization
CONFIG_ROCKCHIP_THUNDER_BOOT_SFC=y       // Enable the support for spi
                        nor quick boot optimization
CONFIG_VIDEO_ROCKCHIP_THUNDER_BOOT_ISP=y // Enable the support for ISP
                        nor quick boot optimization
```

Pour le démarrage rapide, SPL ne modifie pas les paramètres du noyau dtb en fonction des paramètres matériels réels, de sorte que certains paramètres doivent être configurés par l'utilisateur, en particulier la mémoire Taille du disque ram avant et après la décompression Pour plus de détails, veuillez consulter : kernel/arch/arm/boot/dts/rv1126-thunder-boot.dtsi

```text
memory: memory {
    device_type = "memory";
    reg = <0x00000000 0x20000000>; //Need to be pre-defined based on real DDR capacity, SPL
does not correct it
};

reserved-memory {
    trust@0 {
        reg = <0x00000000 0x00200000>; // trust space
        no-map;
    };

    trust@200000 {
        reg = <0x00200000 0x00008000>;
    };

    ramoops@210000 {
        compatible = "ramoops";
        reg = <0x00210000 0x000f0000>;
        record-size = <0x20000>;
        console-size = <0x20000>;
        ftrace-size = <0x00000>;
        pmsg-size = <0x50000>;
    };

    rtos@300000 {
        reg = <0x00300000 0x00100000>; // Reserved for use on the client side, can be
deleted if not in use
        no-map;
    };

    ramdisk_r: ramdisk@2800000 {
        reg = <0x02800000 (48 * 0x00100000)>; // Decompression source address, can be
changed according to the actual size
    };
    ramdisk_c: ramdisk@5800000 {
        reg = <0x05800000 (20 * 0x00100000)>; // Compression source address, can be changed
based on actual size
    };
};
```

Configuration pour emmc :

```text
/ {
        reserved-memory {
                mmc_ecsd: mmc@20f000 {
                        reg = <0x0020f000 0x00001000>; // SPL upload ecsd region to kernel
                };

                mmc_idmac: mmc@500000 {
                        reg = <0x00500000 0x00100000>; //When preloading the ramdisk, the
memory area of idmac is reserved, and when the preloading is finished, the memory in this
area is released.
                };
        };

        thunder_boot_mmc: thunder-boot-mmc {
                compatible = "rockchip,thunder-boot-mmc";
                reg = <0xffc50000 0x4000>;
                memory-region-src = <&ramdisk_c>;
                memory-region-dst = <&ramdisk_r>;
                memory-region-idmac = <&mmc_idmac>;
        };
};
```

Configuration pour spi ni:

```text
/ {
        thunder_boot_spi_nor: thunder-boot-spi-nor {
                compatible = "rockchip,thunder-boot-sfc";
                reg = <0xffc90000 0x4000>;
                memory-region-src = <&ramdisk_c>;
                memory-region-dst = <&ramdisk_r>;
        };
};
```

### 13.7 Processus de démarrage rapide {#137-fast-boot-process}

## 14. Chapitre 14 Définition de la plate-forme {#14-chapter-14-platform-definition}

### 14.1 ATF/OPEE {#141-atfoptee}

1. Version minimale de l'ATF/OPEE pour les exigences de veille de recharge U-Boot

| Type de puces | Numéro de version minimum |
| --- | --- |
| RV1108 | N/A |
| RK1808 | N/A |
| RK1806 | N/A |
| RK3036 | N/A |
| RK3128x | N/A |
| RK3126 | rk3126_tee_ta_v1.39.bin |
| RK322x | N/A |
| RK3288 | rk3288_tee_ta_v1.43.bin |
| RK3368 | rk3368h_bl31_v2.22.elf |
| RK3328 | N/A |
| RK3399 | rk3399_bl31_v1.32.elf |
| RK3399Pro | rk3399_bl31_v1.32.elf |
| RK3399Pro-npu | rk3399_bl31_v1.32.elf |
| RK3308 | rk3308_bl31_v2.00.elf rk3308_bl31_aarch32_v2.20.elf |
| PX30 | px30_bl31_v1.05.elf |
| RK3326 | rk3326_bl31_v1.05.elf |
| RV1126/RV1109 | N/A |
| RK3568 | rk3588_bl31_v1.26.elf rk3588_bl31_ultra_v2.06.elf |
| RK3566 | rk3588_bl31_v1.26.elf rk3588_bl31_ultra_v2.06.elf |
| RK3588 | rk3588_bl31_v1.24.elf |
| RV1106/RV1103 | N/A |
| RK3528 | N/A |
| RK3562 | En cours de traitement |
| RK3576 | rk3576_bl31_v1.04.elf |
| RV1106B/RV1103B | N/A |
| RK3506 | En cours de traitement |

| Type de puces | Numéro de version minimum |
| --- | --- |
| RV1126B | N/A |

### 14.2 Horloge {#142-clock}

1. Liste de support de l'horlogerie du processeur

| Chips | Horloge | Processeur d'amélioration de fréquence |
| --- | --- | --- |
| RV1108 | N/A | N/A |
| RK1808 | N/A | N/A |
| RK1806 | N/A | N/A |
| RK3036 | N/A | N/A |
| RK3128x | N/A | N/A |
| RK3126 | N/A | N/A |
| RK322x | N/A | N/A |
| RK3288 | N/A | N/A |
| RK3368 | N/A | N/A |
| RK3328 | N/A | N/A |
| RK3399 | N/A | N/A |
| RK3399Pro | N/A | N/A |
| RK3399Pro-npu | N/A | N/A |
| RK3308 | N/A | N/A |
| PX30 | Horloge ordinaire | Tension + Fréquence |
| RK3326 | Horloge ordinaire | Tension + Fréquence |
| RV1126/RV1109 | N/A | N/A |
| RK3568 | Horloge SCMI | Tension + Fréquence |
| RK3566 | Horloge SCMI | Tension + Fréquence |
| RK3588 | N/A | N/A |
| RV1106/RV1103 | N/A | N/A |
| RK3528 | Horloge SCMI | Tension |
| RK3562 | Horloge SCMI | Tension |
| RK3576 | N/A | N/A |
| RV1106B/RV1103B | N/A | N/A |
| RK3506 | N/A | N/A |
| RV1126B | N/A | N/A |

### 14.3 Défaconfig {#143-defconfig}

1. Défconfig support par plates-formes (sujet à la version SDK) -[chip]_defconfig , ou ‘[chip].config , sont généralement des versions pleines caractéristiques, les autres sont spécifiques aux fonctionnalités.

| Chips | defconfig | Prise en charge du noyau dtb | Remarques |
| --- | --- | --- | --- |
| RV1108 | evb-rv1108_defconfig | N | version générique |
| RK1808 | rk1808_defconfig | Y | version générique |
| RK1806 | rk1806_defconfig | Y | version générique |
| RK3036 | rk3036_defconfig | Y | version générique |
| RK3128x | rk3128x_defconfig | Y | version générique |
| RK3126 | rk3126_defconfig | Y | version générique |
| RK322x | rk322x_defconfig | Y | version générique |
| RK3288 | rk3288_defconfig | Y | version générique |
| RK3368 | rk3368_defconfig | Y | version générique |
| RK3328 | rk3328_defconfig | Y | version générique |
| RK3399 | rk3399_defconfig | Y | version générique |
| RK3399Pro | rk3399pro_defconfig | Y | version générique |
| RK3399Pro-npu | rknpu-lion_defconfig | Y | version générique |
| RK3308 | rk3308_defconfig rk3308-aarch32_defconfig | Y | version générique Support du mode aarch32 |
| PX30 | px30_defconfig | Y | version générique |
| RK3326 | rk3326_defconfig rk3326-aarch32_defconfig | Y | version générique Support du mode aarch32 |
| RV1126 | rv1126_defconfig rv1126-ab.config rv1126-spi-nor- tiny_defconfig rv1126-ramboot.config rv1126-usbplug.config rv1126-dfu.config rv1126-ipc.config | Y | version générique version générique+supportA/B Spi Nor petite capacité Aucun périphérique mémoire (boot mémoire) fonction USBplug Support dfu Utilisation sur ipc sdk |
| RV1126 | rv1126-emmc-tb.config rv1126-lp3-emmc-tb.config rv1126-spi-nor-tb.config | Y | eMMC+DDR3 orageboot eMMC+LP3 orageboot Spi Nor+DDR3 orageboot |

| Chips | defconfig | Prise en charge du noyau dtb | Remarques |
| --- | --- | --- | --- |
| RK3568 | rk3568_defconfig rk3568-dfu.config rk3568-nand.config rk 3568-spl-spi- nand_defconfig rk3568-aarch32.config rk3568-usbplug.config |  | version générique Support dfu Support MLC/TLC/ eMMC SPI-nand dédié SPL Support aarch32 mode Support usbplug |
| RK3566 | rk3566.config rk3566-eink.config | Y | version générique Version du livre électronique |
| RK3588 | rk3588_defconfig rk3588-ramboot.config rk3588-sata.config rk3588-aarch32.config rk3588-ipc.config | Y | version générique Pas de périphérique mémoire (boot mémoire) Double support de stockage pour le démarrage de sata Support pour le mode aarch32 Utilisation sur ipc sdk |
| RV1106/RV1103 | rv1106_defconfig rv1106-emmc-tb_defconfig rv1106-spi-nor- tb_defconfig rv1106-spi-nor_defconfig rv1106-display.config rv1106-dfu.config rv1106-ipc.config | Y | version générique eMMC orageboot Spi Nor orageboot Spi Nor petite capacité Support pour logos de démarrage Support dfu Utilisation sur ipc sdk |
| RK3528 | rk3528_defconfig | Y | version générique |
| RK3562 | rk3562_defconfig | Y | version générique |
| RK3576 | rk3576_defconfig rk3576-usbplug.config rk3576-car.config rk3576-ab-car.config rk3576-eink.config | Y | version générique Open source usbplug Version embarquée Support système ab version embarqué E-book version |
| RV1106B | rv1106b_defconfig rv1106b-emmc- tb_defconfig rv1106b-spi-nand- tb_defconfig | Y | version générique eMMC orageboot Spi Nand orageboot |
| RV1103B | rv1103b_defconfig rv1103b-optee.config rv1103b - spi- nor_defconfig | Y | version générique Support OP-TEE Spi Nor petite capacité |

| Chips | defconfig | Prise en charge du noyau dtb | Remarques |
| --- | --- | --- | --- |
| RK3506 | rk3506_defconfig rk3506_tb .config rk3506-amp.config rk3506)b.config | Y | version générique orageboot version Utilisation sur amp sdk Utilisation sur RK3506B |
| RV1126B | rv1126b_defconfig rv1126b-usbplug.config rv1126b-ipc.config rv1126b-spi-nor_defconfig | Y | version générique Open source usbplug Utilisation sur ipc sdk Spi Nor petite capacité |

### 14,4 FD {#144-dfu}

1. Liste de soutien des caractéristiques de l'UGD :

| Chips | defconfig |
| --- | --- |
| RV1108 | N/A |
| RK1808 | N/A |
| RK1806 | N/A |
| RK3036 | N/A |
| RK3128x | N/A |
| RK3126 | N/A |
| RK322x | N/A |
| RK3288 | N/A |
| RK3368 | N/A |
| RK3328 | N/A |
| RK3399 | N/A |
| RK3399Pro | N/A |
| RK3399Pro-npu | N/A |
| RK3308 | N/A |
| PX30 | N/A |
| RK3326 | N/A |
| RV1126/RV1109 | rv1126-dfu.config |
| RK3568 | N/A |
| RK3566 | N/A |
| RK3588 | rk3568-dfu.config |
| RV1106/RV1103 | rv1106-dfu.config |
| RK3528 | N/A |
| RK3562 | N/A |
| RK3576 | N/A |
| RV1106B/RV1103B | N/A |
| RK3506 | N/A |
| RV1126B | N/A |

### 14.5 Optécité {#145-optee}

1. L'applicabilité de l'interface client opteee sur les plateformes

| API | RV1109/RV1126 | RK3566/RK3568 | RK3588 | RV1106/RV1103 | RK3528 | RK3562 | RK3576 | RV1106B/RV1103B | RK3506 | RV1126B | d'autres |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| trusty_read_vbootkey_hash | √ | √ | √ | N/A | √ | √ | √ | √ | N/A | √ | √ |
| trusty_write_vbootkey_hash | √ | √ | √ | N/A | √ | √ | √ | √ | N/A | √ | √ |
| trusty_read_vbootkey_enable_flag | √ | √ | √ | N/A | √ | √ | √ | √ | N/A | √ | √ |
| trusty_write_oem_otp_key | √ | √ | √ | N/A | √ | √ | √ | √ | N/A | √ | N/A |
| trusty_oem_otp_key_is_written | √ | √ | √ | N/A | √ | √ | √ | √ | N/A | √ | N/A |
| trusty_set_oem_hr_otp_read_lock | N/A | N/A | √ | N/A | √ | √ | √ | N/A | N/A | √ | N/A |
| trusty_oem_otp_key_cipher | √ | √ | √ | N/A | √ | √ | √ | √ | N/A | √ | N/A |

## 15. Chapitre 15 Remarques {#15-chapter-15-remarks}

### 15.1 Compatibilité SDK {#151-sdk-compatibility}

#### 15.1.1.etroidboot.mode Compatibilité {#1511-androidbootmode-compatibility}

Pour les versions SDK antérieures à Android 8.1, les configurations suivantes doivent être activées pour que l'U-Boot démarre correctement Android:

```text
CONFIG_RKIMG_ANDROID_BOOTMODE_LEGACY
```

Veuillez consulter la demande pour la raison suivante :

```text
commit a7774f5911624928ed1d9cfed5453aab206c512e
Author: Zhangbin Tong <zebulun.tong@rock-chips.com>
Date:   Thu Sep 6 17:35:16 2018 +0800

    common: boot_rkimg: set "androidboot.mode=" as "normal" or "charger"

    - The legacy setting rule is deprecated(Android SDK < 8.1).
    - Provide CONFIG_RKIMG_ANDROID_BOOTMODE_LEGACY to enable legacy setting.

    Change-Id: I5c8b442b02df068a0ab98ccc81a4f008ebe540c1
    Signed-off-by: Zhangbin Tong <zebulun.tong@rock-chips.com>
    Signed-off-by: Joseph Chen <chenjh@rock-chips.com>
```

#### 15.1.2 Compatibilité MISC {#1512-misc-compatibility}

Le but de misc.img est de servir d'interaction de démarrage entre U-Boot et Android, et le contenu principal est BCB (Bootloader Control Block). En raison de l'historique de la plate-forme RK, pour les versions SDK supérieures ou égales à Android-10.0, le BCB dans misc.img doit être stocké dans la partition misc à offset 0; pour les versions inférieures à Android-10.0, le BCB doit être stocké dans la partition misc à offset 16KB.

Les utilisateurs n'ont pas besoin de traitement supplémentaire lorsqu'ils obtiennent le SDK libéré, U-Boot s'adaptera pour être compatible. Cependant, si les utilisateurs prennent le misc.img de différents SDK et les mélangent, des problèmes peuvent survenir. Le phénomène est généralement que Android continuera à entrer en mode de récupération.

## 16. Chapitre 16 Outils {#16-chapter-16-tools}

Chemins vers les outils de développement liés à ce chapitre (en utilisant le répertoire racine U-Boot comme point de référence) :

```text
./scripts/mkbootimg
./scripts/unpack_bootimg
./scripts/repack-bootimg
./scripts/unpack_resource.sh
./scripts/stacktrace.sh
./tools/patman/patman
./tools/buildman/buildman

../rkbin/tools/resource_tool
../rkbin/tools/loaderimage
../rkbin/tools/trust_merger
../rkbin/tools/boot_merger
```

### 16.1 trust_merger {#161-trust_merger}

Fonction: Pack bl30, bl31, bl32 bin pour les plateformes 64 bits selon le fichier de configuration ini et générer trust.img. ini file: Prenez RK3368TRUST.ini comme exemple:

```text
[VERSION]
MAJOR=0                     ----major version number
MINOR=1                     ----minor version number
[BL30_OPTION]               ----bl30, Currently set to mcu bin
SEC=1                       ----BL30 bin exists
PATH=tools/rk_tools/bin/rk33/rk3368bl30_v2.00.bin   ----Specify the bin path
ADDR=0xff8c0000             ----Load and run addresses in firmware DDRs
[BL31_OPTION]               ----bl31, currently set to multi-core and power management
related bin
SEC=1                       ----BL31 bin exists
PATH=tools/rk_tools/bin/rk33/rk3368bl31-20150401-v0.1.bin----Specify the bin path
ADDR=0x00008000             ----Load and run address in firmware DDR
[BL32_OPTION]
SEC=0                       ----BL32 bin does not exist
[BL33_OPTION]
SEC=0                       ----BL33 bin does not exist
[OUTPUT]
PATH=trust.img [OUTPUT]     ----Output firmware name
```

Commande d'emballage & #160;:

```text
/*
 * @<sha>: optional. sha related, refer to make.sh
 * @<rsa>: optional. rsa related, refer to make.sh
 * @<size>: optional, formats: --size [KB] [count].the size of the output file, When
omitted, the default is 2M for a single copy and 2 copies for a package.
 * @[ini file]: mandatory. ini file
 */

./tools/trust_merger <sha> <rsa> <size> [ini file]
```

modèles & #160;:

```text
./tools/trust_merger --rsa 3 --sha 2 ./ RKTRUST/RK3399TRUST.ini
out:trust.img
merge success(trust.img)
```

commande de déballage & #160;:

```text
// @[input image]: Mandatory, firmware for unpacking, typically trust.img

./tools/trust_merger --unpack [input image]
```

Modèles :

```text
./tools/trust_merger --unpack trust.img

File Size = 4194304
Header Tag:BL3X
Header version:256
Header flag:35
SrcFileNum:4
SignOffset:992
Component 0:
ComponentID:BL31
StorageAddr:0x4
ImageSize:0x1c0
LoadAddr:0x10000
Component 1:
ComponentID:BL31
StorageAddr:0x1c4
ImageSize:0x10
LoadAddr:0xff8c0000
Component 2:
ComponentID:BL31
StorageAddr:0x1d4
ImageSize:0x48
LoadAddr:0xff8c2000
Component 3:
ComponentID:BL32
StorageAddr:0x21c
ImageSize:0x2e0
LoadAddr:0x8400000
unpack success
```

### 16.2 boot_merger {#162-boot_merger}

Fonction: Pack miniloader + ddr + USB plug selon le fichier de configuration ini, générer le firmware de chargeur. fichier ini: Prenez le fichier RK3288MINIALL.ini comme exemple:

```text
[CHIP_NAME]
NAME=RK320A                 ----Chip Name: “RK” plus the 4B chip type number agreed with
maskrom
[VERSION]
MAJOR=2                     ----Major version number
MINOR=36                    ----Minor version number
[CODE471_OPTION]            ----code471, currently set to ddr bin
NUM=1
Path1=tools/rk_tools/bin/rk32/rk3288_ddr_400MHz_v1.06.bin
[CODE472_OPTION]            ----code472, currently set to usbplug bin
NUM=1
Path1=tools/rk_tools/bin/rk32/rk3288_usbplug_v2.36.bin
[LOADER_OPTION]
NUM=2
LOADER1=FlashData           ----flash data, currently set to ddr bin
LOADER2=FlashBoot           ----flash boot, Currently set to miniloader bin
FlashData=tools/rk_tools/bin/rk32/rk3288_ddr_400MHz_v1.06.bin
FlashBoot=tools/rk_tools/bin/rk32/rk3288_miniloader_v2.36.bin
[OUTPUT]                    ----Output file name
PATH=rk3288_loader_v1.06.236.bin
```

Commande d'emballage & #160;:

```text
// @[ini file]: mandatory. ini file

./tools/boot_merger [ini file]
```

Modèle & #160;:

```text
./tools/boot_merger ./RKBOOT/RK3399MINIALL.ini
out:rk3399_loader_v1.17.115.bin
fix opt:rk3399_loader_v1.17.115.bin
merge success(rk3399_loader_v1.17.115.bin)
```

Commande de décomptage & #160;:

```text
// @[input image]: Mandatory. Firmware for unpacking, usually a loader file

./tools/boot_merger --unpack [input image]
```

Modèle & #160;:

```text
./tools/boot_merger --unpack rk3399_loader_v1.17.115.bin
unpack entry(rk3399_ddr_800MHz_v1.17)
unpack entry(rk3399_usbplug_v1.15)
unpack entry(FlashData)
unpack entry(FlashBoot)
unpack success
```

### Image du chargeur 16.3 {#163-loaderimage}

Fonctionnalité: Paquet u-boot.bin pour générer le paquet uboot.img Paquet de tee bin pour les plateformes 32 bits pour générer le paquet U-boot trust.img:

```text
/*
 * @[input bin]: Required. bin source file
 * @[output image]: Required. Output File
 * @[load_addr]: Required. the load Address
 * @<size>: Optional, Format: --size [KB] [count]. Output file size, when it is ommitted,
defaulted as 1M for one copy, and four copies for a package.
 */

./tools/loaderimage --pack --uboot [input bin] [output image] [load_addr] <size>
```

Modèle

```text
./tools/loaderimage --pack --uboot ./u-boot.bin uboot.img 0x60000000 --size 1024 2

 load addr is 0x60000000!
pack input u-boot.bin
pack file size: 701981
crc = 0xc595eb85
uboot version: U-Boot 2017.09-02593-gb6e59d9 (Feb 18 2019 - 13:58:53)
pack uboot.img success!
```

Déballe le démarrage u :

```text
/*
 * @[input image]: Required. Unpacking source files
 * @[output bin]: Required. Unpack the output file, any name will do
 */

./tools/loaderimage --unpack --uboot [input image] [output bin]
```

Modèles :

```text
./tools/loaderimage --unpack --uboot uboot.img uboot.bin
unpack input uboot.img
unpack uboot.bin success!
```

Confiance en matière d'emballage:

```text
/*
 * @[input bin]: Required. bin file
 * @[output image]: Required, output File
 * @[load_addr]: Required, the load Address
 * @<size>: Optional, Format: --size [KB] [count]. Output file size, when it is ommitted,
defaulted as 1M for one copy, and four copies for a package.
 */

./tools/loaderimage --pack --trustos [input bin] [output image] [load_addr] <size>
```

Modèles :

```text
./tools/loaderimage --pack --trustos ./bin/rk32/rk322x_tee_v2.00.bin trust.img \
                       0x80000000  --size 1024 2

 load addr is 0x80000000!
pack input bin/rk32/rk322x_tee_v2.00.bin
pack file size: 333896
crc = 0x2de93b46
pack trust.img success!
```

Déballage de la confiance :

```text
/*
 * @[input image]: Required. Unpacking source files
 * @[output bin]: Required. the output file after unoacking, any name will do
 */

./tools/loaderimage --unpack --trustos [input image] [output bin]
```

Modèles

```text
./tools/loaderimage --unpack --trustos trust.img tee.bin
unpack input trust.img
unpack tee.bin success!
```

### 16.4 resource_tool {#164-resource_tool}

Fonction : emballez tout fichier ressource pour générer resource.img. Commande d'emballage & #160;:

```text
./tools/resource_tool [--pack] [--image=<resource.img>] <file list>
```

Modèles :

```text
./scripts/resource_tool ./arch/arm/boot/dts/rk3126-evb.dtb logo.bmp logo_kernel.bmp
Pack to resource.img successed!
```

Commande de décomptage & #160;:

```text
./tools/resource_tool --unpack --image=<resource.img> [output dir]
```

Modèles :

```text
./tools/resource_tool --unpack --image=resource.img ./out/

Dump header:
partition version:0.0
header size:1
index tbl:
        offset:1        entry size:1    entry num:3
Dump Index table:
entry(0):
        path:rk-kernel.dtb
        offset:4        size:33728
entry(1):
        path:logo.bmp
        offset:70       size:170326
entry(2):
        path:logo_kernel.bmp
        offset:403      size:19160
Unack resource.img to ./out successed!
```

### 16,5 mkimage {#165-mkimage}

Fonction: Générer le firmware Loader en mode SPL. Par exemple, la commande suivante génère le format IDBLOCK requis par le bootrom de Rockchip. Cette commande modifie également les 4 premiers octets de u-boot-tpl.bin pour être l'ID requis par le bootrom:

```text
./tools/mkimage -n rk3328 -T rksd -d tpl/u-boot-tpl.bin idbloader.img
```

Référence détaillée:

```text
./doc/mkimage.1
```

### 16.6 stacktrace.sh {#166-stacktracesh}

Fonction : analysez les informations de la pile d'appels, veuillez consulter le chapitre Architecture RK.

### 16,7 mkbootimg {#167-mkbootimg}

Fonction: Paquet firmware pour générer boot et recovery.img, fichiers sources à venir dans le projet android. Modèles :

```text
./scripts/mkbootimg --kernel zImage --second resource.img --ramdisk ramdisk.img --out
boot.img
```

### 16.8 unpack_bootimg {#168-unpack_bootimg}

Fonction: utilisé pour le démarrage et le décomptage recovery.img, les fichiers sources viennent dans le projet android. Modèles :

```text
./scripts/unpack_bootimg --boot_img boot.img --out out/
```

### 16.9 Reconditionnement {#169-repack-bootimg}

Fonction : Remplacer le firmware dans le boot et recovery.img. Modèles :

```text
// For example, replace only the kernel
./scripts/repack-bootimg --boot_img boot.img --kernel zImage -o boot_repack.img

//Example: Replace only resource
./scripts/repack-bootimg --boot_img boot.img --second resource.img -o boot_repack.img
```

### 16.10 pack_resource.sh {#1610-pack_resourcesh}

Fonction : emballe les images de charge du répertoire . /tools/images/ dans resource.img. Modèles :

```text
./scripts/pack_resource.sh resource.img

Pack ./tools/images/ & resource.img to resource.img ...
Unpacking old image(resource.img):
rk-kernel.dtb 1
Pack to resource.img successed!
Packed resources:
rk-kernel.dtb battery_1.bmp battery_2.bmp battery_3.bmp battery_4.bmp battery_5.bmp
battery_fail.bmp battery_0.bmp 8

resource.img is packed ready
```

### 16.11 constructeur {#1611-buildman}

Fonction: Code de compilation par lots, idéal pour vérifier que les commits sur la plate-forme actuelle affectent d'autres plates-formes. Référence détaillée:

```text
./tools/buildman/README
```

Pour utiliser buildman, vous devez définir le chemin de la chaîne d'outils à l'avance et éditer le fichier '~/.buildman':

```text
[toolchain]
arm: ~/prebuilts/gcc/linux-x86/arm/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf/
aarch64: ~/prebuilts/gcc/linux-x86/aarch64/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-
gnu/
```

Cas d'utilisation typiques, comme la compilation du code U-Boot pour toutes les plateformes Rockchip:

```text
./tools/buildman/buildman rockchip
```

Les résultats idéaux sont les suivants:

```text
$ ./tools/buildman/buildman rockchip
boards.cfg is up to date. Nothing to do.
Building current source for 34 boards (4 threads, 1 job per thread)
   34    0    0 /34     evb-rk3326
```

La première est le nombre de plates-formes qui passent complètement (vert), la seconde est le nombre de plates-formes avec sortie d'avertissement (jaune), et la troisième est le nombre de plates-formes qui ne compilent pas avec erreur (rouge). S'il y a des avertissements ou des erreurs pendant le processus de compilation, ils seront affichés dans le terminal.

### 16.12 Patman {#1612-patman}

Fonction : outil écrit en python, en appelant d'autres outils pour effectuer la vérification et la soumission des patchs, c'est un très bon outil nécessaire pour effectuer les patchs Upstream (U-Boot, Kernel). Fonctions clés : Formater automatiquement les patchs en fonction des paramètres ; Cochez les correctifs pour vérifier ; faire des extractions des informations de commit et les convertir en lettre couverture, version de patch, modifications de version, etc. nécessaires pour la liste de diffusion en amont ; supprimer automatiquement l'id de modification du commit ; Extraire automatiquement les destinataires requis pour chaque patch en fonction des informations de Mainteneur et de soumission de fichiers ; Envoyer tous les patchs selon la configuration '~/.gitconfig' ou '. /.gitconfig'. Référence détaillée

```text
./tools/patman/README
```

Utilisez l'option '-h' pour voir toutes les options de commande :

```text
$ patman -h
Usage: patman [options]

Create patches from commits in a branch, check them and email them as
specified by tags you place in the commits. Use -n to do a dry run first.

Options:
  -h, --help            show this help message and exit
  -H, --full-help       Display the README file
  -c COUNT, --count=COUNT
                        Automatically create patches from top n commits
  -i, --ignore-errors   Send patches email even if patch errors are found
  -m, --no-maintainers  Don't cc the file maintainers automatically
  -n, --dry-run         Do a dry run (create but don't email patches)
  -p PROJECT, --project=PROJECT
                        Project name; affects default option values and
                        aliases [default: u-boot]
  -r IN_REPLY_TO, --in-reply-to=IN_REPLY_TO
                        Message ID that this series is in reply to
-s START, --start=START
                      Commit to start creating patches from (0 = HEAD)
-t, --ignore-bad-tags
                      Ignore bad tags / aliases
--test                run tests
-v, --verbose         Verbose output of errors and warnings
--cc-cmd=CC_CMD       Output cc list for patch file (used by git)
--no-check            Don't check for patch compliance
--no-tags             Don't process subject tags as aliaes
-T, --thread          Create patches as a single thread
```

Cas d'utilisation typique: commit les 3 derniers patchs

```text
patman -t -c3
```

Après avoir exécuté la commande, checkpatch va automatiquement annuler s'il y a une erreur ou un avertissement, vous devez modifier le correctif pour résoudre le problème et l'exécuter à nouveau. D'autres options communes '-t', dans les en-têtes '-t', tout texte avant -t' sont traités comme des TAG, dont la plupart ne sont pas reconnus par Patman et nécessitent l'option '-t'; '-i', s'il y a des avertissements (par exemple plus de 80 caractères) que nous ne pensons pas devoir corriger, vous pouvez simplement ajouter l'option '-i' pour soumettre le patch; '-s', Si le patch que vous voulez lancer n'est pas en haut de l'arborescence actuelle, vous pouvez sauter les patchs N en haut avec '-s'; '-n', si vous ne voulez pas lancer un patch, mais simplement vérifier que le dernier patch passe checkpatch, vous pouvez utiliser l'option '-n'; Patchman génère les informations nécessaires pour la liste de diffusion en amont en fonction des mots clés du message de propagation. Confirmation typique & #160;:

```text
commit 72aa9e3085e64e785680c3fa50a28651a8961feb
Author: Kever Yang <kever.yang@rock-chips.com>
Date:   Wed Sep 6 09:22:42 2017 +0800

    spl: add support to booting with OP-TEE

    OP-TEE is an open source trusted OS, in armv7, its loading and
    running are like this:
    loading:
    - SPL load both OP-TEE and U-Boot
    running:
    - SPL run into OP-TEE in secure mode;
    - OP-TEE run into U-Boot in non-secure mode;

    More detail:
    <https://github.com/OP-TEE/optee_os>
    and search for 'boot arguments' for detail entry parameter in:
    core/arch/arm/kernel/generic_entry_a32.S
Cover-letter:
rockchip: add tpl and OPTEE support for rk3229

Add some generic options for TPL support for arm 32bit, and then
and TPL support for rk3229(cortex-A7), and then add OPTEE support
in SPL.

Tested on latest u-boot-rockchip master.

END

Series-version: 4
Series-changes: 4
- use NULL instead of '0'
- add fdt_addr as arg2 of entry

Series-changes: 2
- Using new image type for op-tee

Change-Id: I3fd2b8305ba8fa9ea687ab7f3fd1ffd2fac9ece6
Signed-off-by: Kever Yang <kever.yang@rock-chips.com>
```

Lorsque ce patch est envoyé via la commande Patman, une lettre de couverture est générée :

```text
[PATCH v4 00/11] rockchip: add tpl and OPTEE support for rk3229
```

Le titre du patch correspondant est le suivant, contenant les informations de la version et le numéro du patch actuel dans la série:

```text
[PATCH v4,07/11] spl: add support to booting with OP-TEE
```

Les messages de commit par correspondance sont déjà traités, avec l'id de changement supprimé, la lettre de couverture supprimée et les modifications de version converties en informations non textuelles :

```text
OP-TEE is an open source trusted OS, in armv7, its loading and
running are like this:
loading:
- SPL load both OP-TEE and U-Boot
running:
- SPL run into OP-TEE in secure mode;
- OP-TEE run into U-Boot in non-secure mode;

More detail:
<https://github.com/OP-TEE/optee_os>
and search for 'boot arguments' for detail entry parameter in:
core/arch/arm/kernel/generic_entry_a32.S

Signed-off-by: Kever Yang <kever.yang@rock-chips.com>
---
Changes in v4:
- use NULL instead of '0'
- add fdt_addr as arg2 of entry

Changes in v3: None
Changes in v2:
- Using new image type for op-tee

 common/spl/Kconfig     |  7 +++++++
 common/spl/Makefile    |  1 +
 common/spl/spl.c       |  9 +++++++++
 common/spl/spl_optee.S | 13 +++++++++++++
 include/spl.h          | 13 +++++++++++++
 5 files changed, 43 insertions(+)
 create mode 100644 common/spl/spl_optee.S
```

Veuillez consulter le README pour plus d'informations sur l'utilisation de mots clés tels que -Series-prefix, -Series-cc, etc.

## 17. Chapitre 17 Annexe {#17-chapter-17-appendix}

### 17.1 Adresse de téléchargement {#171-download-address}

#### 17.1.1 RKBIN {#1711-rkbin}

Ingénieur interne RK: Connectez-vous à gerrit et rechercher: . . . . . Ingénieur externe: Téléchargez le SDK complet publié par RK, ou Télécharger depuis le Github : https://github.com/rockchip-linux/rkbin

#### 17.1.2 CGC {#1712-gcc}

Ingénieur interne RK : Connectez-vous à gerrit et recherchez : -gcc-linaro-6.3.1 Exclusivité Ingénieurs externes : Téléchargez le SDK complet publié par RK ou Linaro.

### 17.2 Terminologie {#172-terminology}

U-Boot: Universal Boot Loader AOSP: Android Open-Source Project AVB: Android Verified Boot DTB: Device Tree Binary DTS: Device Tree Source Fastboot: A l'origine une façon de mettre à jour le firmware pour Android, il est maintenant largement utilisé dans l'espace intégré GPT: GUID Tableau de partition MMC: Multi Media Card, Inclut: eMMC, carte SD, etc. SPL: Secondary Program Loader TPL: Tertiary Program Loader DTB: nom, Arbre de périphérique blob DTB: nom, Arbre de périphérique blob pour empiler DTC: nom, Arbre de périphérique compilateur DTO: nom, Arbre de périphérique opération d'empilement DTS: nom, Fichier source de périphérique arbre FDT: nom, Arbre de périphérique aplati

SCMI: Interface de contrôle et de gestion du système

## Liens de référence des sources {#source-reference-links}

- [Référence de la source 1](https://github.com/rockchip-linux/u-boot)
- [Référence source 2](http://opensource.rock-chips.com/wiki_Partitions)
- [Référence de la source 3](https://android.googlesource.com/kernel/common/+/android-3.18/Documentation/device-mapper/boot.txt)
- [Référence source 4](https://source.android.google.cn/devices/architecture/dto)
- [Référence source 5](https://globalplatform.org/specs-library/tee-client-api-specification/)
- [Référence de la source 6](https://github.com/rockchip-linux/rkdeveloptool)
- [Référence de la source 7](https://github.com/rockchip-linux/rkbin)
- [Référence de la source 8](https://en.wikipedia.org/wiki/Das_U-Boot)
- [Référence source 9](https://en.wikipedia.org/wiki/Android_(operating_system)#Open-source_community)
- [Référence de la source 10](https://en.wikipedia.org/wiki/Device_tree)
- [Référence de la source 11](https://en.wikipedia.org/wiki/Android_software_development#Fastboot)
- [Référence de la source 12](https://en.wikipedia.org/wiki/Universally_unique_identifier)
- [Référence de la source 13](https://en.wikipedia.org/wiki/MultiMediaCard)
- [Référence de la source 14](https://developer.arm.com/documentation/den0056/latest)

{% endraw %}
