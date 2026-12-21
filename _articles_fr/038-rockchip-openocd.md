---
title: 'Rockchip GNU MCU Eclipse OpenOCD : Guide complet de débogage JTAG, Linux et Bare-Metal'
description: Guide complet dérivé des sources sur la configuration d'OpenOCD, les connexions, le débogage de base et avancé, les blocages du processeur, RT-Thread, le pas Linux, le bare-metal et KGDB.
translation_key: 038-rockchip-openocd
slug: 038-rockchip-openocd
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: linux
products: []
tags:
- Rockchip
- OuvrirOCD
- JTAG
- GDB
- KGDB
- Linux
keywords: ArmSoM Rockchip OpenOCD Eclipse JTAG SWD GDB KGDB Linux métal nu
excerpt: Guide complet dérivé des sources sur la configuration d'OpenOCD, les connexions, le débogage de base et avancé, les blocages du processeur, RT-Thread, le pas Linux, le bare-metal et KGDB.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# Rockchip GNU MCU Eclipse OpenOCD : Guide complet de débogage JTAG, Linux et Bare-Metal

Cette adaptation complète de GNU MCU Eclipse OpenOCD V2.0.0 (RK-KF-YF-91) conserve les six chapitres techniques, commandes, journaux, exemples et 53 captures d'écran techniques. Seul le PDF chinois (41 pages) a été fourni. L'anglais et le russe sont des traductions complètes ; toutes les langues utilisent les figures originales du PDF chinois avec des légendes localisées et un texte alternatif. Les commentaires dans le code source, les commandes et les journaux sont conservés. Aucune figure originale anglaise n’est revendiquée.

Il s'agit d'une référence de plate-forme pour un outil de débogage plus ancien. La source énumère les RK3588, RK3568, RK3566, RK3399, RK3288, RK3368, RK3326, PX30, RK3308, RV1108, RV1126/RV1109/RV1106, RK2108, RK2206 et RISCV, mais laisse la colonne de la version du noyau vide. Cela n'établit pas la compatibilité avec chaque carte BSP ou ArmSoM actuelle. Même pour RK3588 sur ArmSoM [Sige7](https://docs.armsom.org/armsom-sige7), vérifier le routage JTAG/SWD, IOMUX, niveaux de tension, adaptateur, scripts de puces, symboles, SDK/BSP et version du noyau. Aucune validation matérielle ArmSoM n'a été effectuée.

Tableau des versions du produit source (les versions vierges du noyau sont conservées) :

| Puce | Version du noyau |
|---|---|
| RK3588 | |
| RK3568 | |
| RK3566 | |
| RK3399 | |
| RK3288 | |
| RK3368 | |
| RK3326 | |
| PX30 | |
| RK3308 | |
| RV1108 | |
| RV1126/RV1109/RV1106 | |
| RK2108 | |
| RK2206 | |
| RISCV | |

Remarque : les versions du logiciel, les sources des packages et les chemins ci-dessous appartiennent à l'environnement source et non aux recommandations d'installation actuelles. Le débogage peut arrêter les processeurs, modifier la mémoire et déclencher KGDB. Utilisez uniquement des appareils de test autorisés et récupérables. Aucune de ces commandes n'a été exécutée pour cet article ; les timings des sources, les journaux et les échecs ne sont pas des mesures ArmSoM.

## 1. Aperçu général {#1-overview}

L'architecture de débogage est `Eclipse CDT + GNU MCU Eclipse OpenOCD + Eclipse + GDB + OpenOCD + ftdi/jlink + SoC`. CDT est C/C++ Development Tooling. GNU MCU Eclipse OpenOCD est un plugin open-source qui relie CDT avec GDB et OpenOCD. Eclipse intègre les plugins; ARM DS-5 est également basé sur Eclipse. GDB est le débogueur GNU. OpenOCD prend en charge les adaptateurs et architectures SWD/JTAG, y compris ARM et RISCV. La source utilise un adaptateur USB-à-SWD/JTAG FT232H et la décrit comme rapide et stable.

## 2. Environnement du système d'exploitation {#2-operating-system-environment}

### 2.1 Fenêtres {#21-windows}

#### 2.1.1 Paquet openocd_eclipse.zip {#211-package-openocd_eclipsezip}

Extrayez l'archive, entrez dans son répertoire racine et exécutez `Eclipse_for_OpenOCD V1.0.exe`. Dans le répertoire RK, `eclipse-workspace` est l'espace de travail préconfiguré ; `example` contient des exemples ; `tools` contient GDB, JDK et les outils associés ; `实战视频` contient des vidéos de démarrage rapide ; `OpenOCD` contient des fichiers OpenOCD ; `SVD` (format de description de la vue du système CMSIS) prend en charge la visualisation des registres ; et `doc` contient des documents d'aide.

#### 2.1.2 Installation de JRE {#212-installing-jre}

Eclipse nécessite JRE ; le programme d'installation source est `RK\tools\jdk_8.0.1310.11_64.exe`.

#### 2.1.3 Activation de Windows Telnet {#213-enabling-windows-telnet}

Telnet donne accès au mode commande OpenOCD. L'emplacement varie selon la version de Windows ; les captures d'écran source illustrent Windows 10.

![Activer le client de Windows 10 Telnet](/docs/rockchip-openocd/assets/cn-p07-figure1.webp)

![Activer le client de Windows 10 Telnet](/docs/rockchip-openocd/assets/cn-p07-figure2.webp)

### 2.2 Ubuntu 64 bits {#22-64-bit-ubuntu}

#### 2.2.1 Paquet openocd_eclipse.tar.gz {#221-package-openocd_eclipsetargz}

```text
 tar -xzvf openocd_eclipse.tar.gz
```

Entrez le répertoire racine extrait et exécutez `eclipse`. RK contient les valeurs par défaut `eclipse-workspace`, `example`, `OpenOCD`, des descriptions de registre en `SVD`, des outils tels que GDB en `tools`, de l'aide en `doc` et des vidéos de démarrage rapide en `实战视频`.

#### 2.2.2 Installation des dépendances {#222-installing-dependencies}

Eclipse nécessite JRE ; la source note que la version 8 n'est pas obligatoire :

```text
 sudo add-apt-repository ppa:openjdk-r/ppa
 sudo apt-get update
 sudo apt-get install openjdk-8-jre 这⾥不⼀定要8
```

OpenOCD nécessite libusb et libftdi :

```text
 sudo apt-get install libusb-1.0-0-dev
 sudo apt-get install libftdi-dev
```

Copiez les règles du périphérique USB :

```text
 sudo cp RK/OpenOCD/drivers/99-openocd.rules /etc/udev/rules.d/
 sudo cp RK/OpenOCD/drivers/60-openocd.rules /etc/udev/rules.d/
```

Installez l'outil de démontage open source Capstone. La source rapporte des tests réussis sur Ubuntu 16.04 et 18.04 ; ce ne sont pas des tests d'un système actuel ou du matériel ArmSoM.

```text
 sudo apt-get install libcapstone-dev
```

## 3. Démarrage rapide {#3-quick-start}

Les interfaces utilisateur Ubuntu et Windows sont essentiellement les mêmes ; la source démontre principalement Windows.

### 3.1 Connexions matérielles {#31-hardware-connections}

#### 3.1.1 Embase JTAG ARM standard à 20 broches {#311-standard-arm-20-pin-jtag-header}

![Connexion JTAG à 20 broches ARM](/docs/rockchip-openocd/assets/cn-p09-figure1.webp)

#### 3.1.2 Carte adaptateur TF vers JTAG {#312-tf-to-jtag-adapter-board}

![Connexion TF-à-JTAG](/docs/rockchip-openocd/assets/cn-p10-figure1.webp)

L'image de câblage source étiquette TMS, TCK et GND et note SWD pour les puces à architecture RK et JTAG pour les puces RISC-V. Ceci décrit la configuration outil/puce illustrée et ne remplace pas la vérification du schéma de la carte cible.

#### 3.1.3 Multiplexage UART2/JTAG {#313-uart2jtag-multiplexing}

![Connexion multiplexée UART2/JTAG](/docs/rockchip-openocd/assets/cn-p10-figure2.webp)

### 3.2 Connexion du logiciel {#32-software-connection}

#### 3.2.1 Exécution du lanceur {#321-running-the-launcher}

Exécutez `Eclipse_for_OpenOCD V1.0.exe`.

![Eclipse startup et espace de travail](/docs/rockchip-openocd/assets/cn-p11-figure1.webp)

#### 3.2.2 Importation de configurations de puces (facultatif) {#322-importing-chip-configurations-optional}

Le package normal contient déjà des configurations de puces. Importez-les comme indiqué lorsque les configurations sont mises à jour, modifiées ou ajoutées.

![Entrée d'importation de configuration de puce](/docs/rockchip-openocd/assets/cn-p11-figure2.webp)

![Sélection et importation des configurations de puces](/docs/rockchip-openocd/assets/cn-p12-figure1.webp)

![Sélection et importation des configurations de puces](/docs/rockchip-openocd/assets/cn-p12-figure2.webp)

#### 3.2.3 Sélection de la puce cible {#323-selecting-the-target-chip}

![Sélection d'une puce à connecter](/docs/rockchip-openocd/assets/cn-p13-figure1.webp)

![Sélection de la puce dans les configurations de débogage et connexion](/docs/rockchip-openocd/assets/cn-p13-figure2.webp)

#### 3.2.4 Connexion réussie {#324-successful-connection}

L'exemple suivant montre une connexion réussie après l'arrêt du processeur.

![Vue de débogage complète après connexion et arrêt du processeur](/docs/rockchip-openocd/assets/cn-p14-figure1.webp)

#### 3.2.5 Échecs de connexion {#325-connection-failures}

##### 3.2.5.1 Adaptateur JTAG non détecté {#3251-jtag-adapter-not-detected}

Consultez le pilote et le matériel de l'adaptateur. Voir `Rockchip_Developer_Guide_FT232H_USB2JTAG.pdf`. La source OpenOCD build détecte automatiquement les adaptateurs FT232H, FT2232H et J-Link.

![Journal de détection de défaillance de l'adaptateur JTAG](/docs/rockchip-openocd/assets/cn-p14-figure2.webp)

##### 3.2.5.2 Puce non détectée {#3252-chip-not-detected}

Vérifiez le contact des broches et si JTAG IOMUX est activé ; réduire le TCK si nécessaire. Le message suivant signifie que la détection matérielle/JTAG fonctionne, mais que l'état de la puce est incorrect et que le débogage ne peut pas continuer.

```text
the connection is ok, but the cpu is in incorrect state
```

Ces deux messages indiquent un problème de câblage, d'IOMUX ou de contact pin :

```text
please check hardware, make sure swd/jtag iomux is correct, and the pins connection is ok
please check hardware, the swdio(tms) pin is low level
```

![Erreur de niveau de connexion ou de niveau SWDIO/TMS](/docs/rockchip-openocd/assets/cn-p15-figure1.webp)

Lorsque le journal suivant apparaît, réduisez le débit JTAG et réessayez.

```text
Please, adapter speed 1000 set clk 1MHz to try again
```

## 4. Débogage de base {#4-basic-debugging}

### 4.1 Réglage de la vitesse SWD/JTAG {#41-adjusting-swdjtag-speed}

Si des limitations matérielles empêchent la communication, réduisez le TCK, par exemple à 1 000 KHz. La source maximale est de 30 000 KHz et ses valeurs recommandées sont de 15 000 KHz ou 7 500 KHz ; l'adéquation réelle dépend de la connexion de la carte et de l'adaptateur.

![Configuration de la vitesse SWD/JTAG](/docs/rockchip-openocd/assets/cn-p15-figure2.webp)

### 4.2 Chargement de symboles statiques {#42-static-symbol-loading}

Configurez-le avant de vous connecter ; une seule table de symboles peut être chargée statiquement.

![Configuration statique de la table des symboles](/docs/rockchip-openocd/assets/cn-p16-figure1.webp)

### 4.3 Chargement dynamique des symboles {#43-dynamic-symbol-loading}

La console de débogage accepte les commandes GDB. Utilisez `add-symbol-file` pour charger plusieurs tables de symboles. La charge suivante Linux, BL31, TPL, SPL et U-Boot respectivement. Remplacez les backslashes Windows par des slashes avant. Après le chargement, exécutez une étape avant que la pile d'appel ne soit affichée.

```text
 加载linux符号表：add-symbol-file G:/vmlinux
 加载bl31符号表：add-symbol-file T:/work/uboot/u-boot/bl31.elf

 加载tpl符号表：add-symbol-file T:/work/uboot/u-boot/tpl/u-boot-tpl
 加载spl符号表：add-symbol-file T:/work/uboot/u-boot/spl/u-boot-spl
 加载uboot符号表：add-symbol-file T:/work/uboot/u-boot/u-boot
```

![Chargement des symboles dans la console de débogueur](/docs/rockchip-openocd/assets/cn-p16-figure2.webp)

### 4.4 Définition des chemins sources {#44-setting-source-paths}

La méthode 1 utilise l’interface de recherche de source ; la méthode 2 utilise les configurations de débogage, comme indiqué dans les deux captures d'écran sources.

![Deux méthodes de configuration des chemins source](/docs/rockchip-openocd/assets/cn-p17-figure1.webp)

![Deux méthodes de configuration des chemins source](/docs/rockchip-openocd/assets/cn-p17-figure2.webp)

### 4.5 Visualisation du démontage {#45-viewing-disassembly}

Désassemblez une fonction de pile d'appels, une adresse sélectionnée ou une fonction nommée. La recherche d'une fonction nécessite des symboles importés.

![Désassemblage par adresse ou fonction](/docs/rockchip-openocd/assets/cn-p18-figure1.webp)

![Désassemblage par adresse ou fonction](/docs/rockchip-openocd/assets/cn-p18-figure2.webp)

### 4.6 Affichage des variables locales {#46-viewing-local-variables}

![Variables locales d'une fonction call-stack](/docs/rockchip-openocd/assets/cn-p19-figure1.webp)

### 4.7 Affichage des variables globales {#47-viewing-global-variables}

Dans Expressions, sélectionnez Ajouter une nouvelle expression et entrez un nom de variable globale. Des expressions de pointeur peuvent également être saisies.

![Ajouter une expression à caractère mondial](/docs/rockchip-openocd/assets/cn-p19-figure2.webp)

![Affichage des données par des expressions variables ou pointeuses](/docs/rockchip-openocd/assets/cn-p20-figure1.webp)

![Affichage des données par des expressions variables ou pointeuses](/docs/rockchip-openocd/assets/cn-p20-figure2.webp)

### 4.8 Pas à pas {#48-single-stepping}

![Barre d'outils et contrôles en une seule étape](/docs/rockchip-openocd/assets/cn-p21-figure1.webp)

### 4.9 Définition des points d'arrêt {#49-setting-breakpoints}

Définissez des points d'arrêt dans la fenêtre de code source ou de désassemblage.

![Réglage d'un point d'arrêt du code source](/docs/rockchip-openocd/assets/cn-p21-figure2.webp)

![Réglage d'un point d'arrêt dans le démontage](/docs/rockchip-openocd/assets/cn-p22-figure1.webp)

### 4.10 Visualisation de la mémoire {#410-viewing-memory}

Le navigateur de mémoire source fonctionne correctement uniquement avec les adresses 32 bits et rencontre des problèmes avec les adresses 64 bits. Pour les adresses 64 bits, utilisez le mode de commande OpenOCD avec `mdw`, `mww`, `smdw`, `smww`, `io` et les commandes associées.

![Affichage de la mémoire dans le navigateur mémoire](/docs/rockchip-openocd/assets/cn-p22-figure2.webp)

## 5. Débogage avancé {#5-advanced-debugging}

### 5.1 Enregistrer les groupes {#51-register-groups}

Le regroupement facilite l'inspection des grands ensembles de registres.

![Configuration et affichage du groupe d'enregistrement](/docs/rockchip-openocd/assets/cn-p23-figure1.webp)

![Configuration et affichage du groupe d'enregistrement](/assets/localized/figures/en/c576dbd94528c761d559.webp)

### 5.2 Sélection d'un processeur {#52-selecting-a-cpu}

![Sélection du processeur cible](/docs/rockchip-openocd/assets/cn-p24-figure1.webp)

### 5.3 Débogage sécurisé {#53-secure-debugging}

Lorsqu'un produit active une politique de sécurité, le débogage JTAG nécessite une clé autorisée. Ceci décrit le point d'entrée d'authentification, et non un contournement de la politique de sécurité.

![Configuration de la clé de débogage sécurisée](/docs/rockchip-openocd/assets/cn-p24-figure2.webp)

### 5.4 OpenOCD dans un terminal de commande {#54-openocd-in-a-command-terminal}

Ouvrez OpenOCD dans cmd pour afficher l'aide. Consultez le [Guide de l'utilisateur OpenOCD](https://openocd.org/doc/html/General-Commands.html#General-Commands) pour plus de commandes. Dans la version source, `openocd.exe -r` se connecte à la puce.

![Aide en ligne de commande OpenOCD](/docs/rockchip-openocd/assets/cn-p25-figure1.webp)

```text
  http://openocd.org/doc/html/General-Commands.html#General-Commands
```

Ouvrez une autre fenêtre cmd et exécutez `telnet localhost 4444`. Vous pouvez également établir une session Telnet à l'aide de SecureCRT comme indiqué.

![Connexion locale Telnet à partir de cmd](/docs/rockchip-openocd/assets/cn-p26-figure1.webp)

![Connexion locale Telnet à partir de cmd](/docs/rockchip-openocd/assets/cn-p26-figure2.webp)

![Connexion Telnet avec SecureCRT](/docs/rockchip-openocd/assets/cn-p27-figure1.webp)

![Connexion Telnet avec SecureCRT](/assets/localized/figures/en/36c5a5225544cdc8b3aa.webp)

![Inspection et commutation des processeurs dans SecureCRT](/docs/rockchip-openocd/assets/cn-p28-figure1.webp)

### 5.5 Mode commande OpenOCD dans Eclipse {#55-openocd-command-mode-in-eclipse}

Pour les informations ou les opérations qui ne sont pas facilement exposées par l'interface utilisateur, ouvrez un terminal local et saisissez `telnet localhost 4444`. Si la commande n'est pas disponible, activez Windows Telnet comme au §2.1.3.

![Eclipse terminal local et mode de commande OpenOCD](/docs/rockchip-openocd/assets/cn-p28-figure2.webp)

![Sortie de commande OpenOCD dans le terminal Eclipse](/docs/rockchip-openocd/assets/cn-p29-figure1.webp)

### 5.6 Vue visuelle du registre périphérique {#56-visual-peripheral-register-view}

Sélectionnez un fichier SVD avant de vous connecter, puis inspectez les registres comme indiqué.

![Fichier d'enregistrement périphérique SVD et vue visuelle](/docs/rockchip-openocd/assets/cn-p29-figure2.webp)

![Fichier d'enregistrement périphérique SVD et vue visuelle](/docs/rockchip-openocd/assets/cn-p29-figure3.webp)

### 5.7 Vue du registre de contrôle visuel du système {#57-visual-system-control-register-view}

Sélectionnez également le fichier SVD avant de vous connecter pour cette vue.

![Registre de contrôle système SVD et vue](/docs/rockchip-openocd/assets/cn-p30-figure1.webp)

![Registre de contrôle système SVD et vue](/docs/rockchip-openocd/assets/cn-p30-figure2.webp)

### 5.8 Exporter la mémoire vers un fichier {#58-exporting-memory-to-a-file}

Des exemples de syntaxe et de source pour les adresses virtuelles et physiques suivent ; `p:` désigne une adresse physique. Les vitesses de transfert sont des exemples de sources.

```text
dump_image filename [p:]address size
```

```text
 dump_image filename [p:]address size
 虚拟地址访问：

 > dump_image dd.bin 0xffffff8009a63c80 65536
 dumped 65536 bytes in 0.113187s (565.436 KiB/s)
 物理地址访问：
 > dump_image dd.bin p:0x01c63c80 65536
 dumped 65536 bytes in 0.094566s (676.776 KiB/s)
```

### 5.9 Importer un fichier en mémoire {#59-importing-a-file-into-memory}

```text
load_image filename [p:]address ['bin'|'ihex'|'elf'|'s19'] [min_address] [max_length]
```

```text
 load_image filename [p:]address ['bin'|'ihex'|'elf'|'s19'] [min_address]
 [max_length]
 虚拟地址访问：

 > load_image dd.bin 0xffffff8009a63c80 bin
 65536 bytes written at address 0xffffff8009a63c80
 downloaded 65536 bytes in 0.055928s (1144.328 KiB/s)
 物理地址访问：
 > load_image dd.bin p:0x01c63c80 bin
 65536 bytes written at address 0x01c63c80
 downloaded 65536 bytes in 0.056400s (1134.752 KiB/s)
```

### 5.10 Comparaison d'un fichier avec la mémoire {#510-comparing-a-file-with-memory}

`verify_image` ne prend en charge que l'accès aux adresses virtuelles.

```text
verify_image filename [offset [type]]
```

```text
 verify_image filename [offset [type]]
 只⽀持虚拟地址访问：
 > verify_image dd.bin 0xffffff8009a63c80

 verified 65536 bytes in 0.066775s (958.443 KiB/s)
```

Ces trois commandes impliquent des adresses virtuelles et physiques. La source les traite comme identiques dans maskrom, TPL, SPL, U-Boot et ATF, donc l'accès à l'adresse virtuelle y suffit. Sous Linux, ils diffèrent ; préfixez les adresses physiques avec `p:`. Un nom de fichier relatif tel que `dd.bin` est résolu dans le répertoire de travail d'OpenOCD. Les mappages réels dépendent toujours de l’état d’exécution de la cible.

## 6. Scénarios pratiques {#6-practical-scenarios}

### 6.1 Enquête sur les blocages du processeur {#61-investigating-cpu-lockups}

Un écran gelé, un écran noir, une console série non réactive ou des erreurs du noyau peuvent indiquer un processeur bloqué à une ou plusieurs instructions. L'exemple source est un verrouillage de démarrage RK3399 : les journaux s'arrêtent, la console série ne répond pas et l'affichage ne se met pas à jour. Les journaux de sources complets suivent.

```text
 [  7.441882] type=1400 audit(1501952314.540:9): avc: denied { setattr } for
 pid=1 comm="init" name="mmcblk1p13" dev="tmpfs" ino=15288 scontext=u:r:init:s0
 tcontext=u:object_r:block_device:s0 tclass=lnk_file permissive=1

 [  7.455950] init: Service 'exec 2 (/system/bin/vdc)' (pid 252) exited with
 status 0
 rk3399_all:/ $ [ 7.589883] random: nonblocking pool is initialized
 [  8.078474] init: Starting service 'bootanim'...
 [  8.261358] read channel() error: -110
 [  15.245727] BUG: spinlock lockup suspected on CPU#2, adbd/251
```

```text
 $ ./src/openocd.exe -r rk3399
 Open On-Chip Debugger 0.10.0+dev-01555-g6ad367fa3-dirty (2021-08-04-17:44)

 Licensed under GNU GPL v2
 For bug reports, read
       http://openocd.org/doc/doxygen/bugs.html
 中间省掉很多log
 Info : clock speed 2000 kHz
 Info : SWD DPIDR 0x5ba02477
 Info : cpu0: hardware has 6 breakpoints, 4 watchpoints
 Info : cpu1: hardware has 6 breakpoints, 4 watchpoints
 Info : cpu2: hardware has 6 breakpoints, 4 watchpoints
 Info : cpu3: hardware has 6 breakpoints, 4 watchpoints
 Info : cpu4: hardware has 6 breakpoints, 4 watchpoints
 Info : cpu5: hardware has 6 breakpoints, 4 watchpoints

 Info : starting gdb server for cpu0 on 3333
 Info : Listening on port 3333 for gdb connections
 Info : starting gdb server for cpu1 on 3334
 Info : Listening on port 3334 for gdb connections
 Info : starting gdb server for cpu2 on 3335
 Info : Listening on port 3335 for gdb connections
 Info : starting gdb server for cpu3 on 3336
 Info : Listening on port 3336 for gdb connections
 Info : starting gdb server for cpu4 on 3337
 Info : Listening on port 3337 for gdb connections
 Info : starting gdb server for cpu5 on 3338
 Info : Listening on port 3338 for gdb connections
```

Ouvrez un autre terminal et exécutez `telnet localhost 4444`. `cpu_block` répertorie les commandes pertinentes ; `l` répertorie l'état du processeur, `dump_pc` échantillonne les PC à plusieurs reprises, `halt` tente d'arrêter un processeur et `fhalt` est essayé en cas d'échec. Après un arrêt forcé réussi, inspectez `core_reg64`/`core_reg32` ; la source prévient que la mémoire n'est pas accessible dans cet état.

```text
 另外再打开⼀个cmd窗⼝，输⼊telnet localhost 4444 进⼊命令⾏调试


 Open On-Chip Debugger
 > cpu_block 查看针对cpu卡死问题，有哪些命令可以⽤
 l 查看cpu状态
 dump_pc 多次打印pc指针
 halt 停住cpu
 if halt fail, try fhalt 强制cpu进⼊debug 状态
 if fhalt success, try core_reg64 or core_reg32, but you can't access memory
 > l
    TargetName    Type    Endian TapName    State
 -- ------------------ ---------- ------ ------------------ ------------
  0 ahb           mem_ap  little RK3399.cpu running
  1 apb           mem_ap  little RK3399.cpu running
  2* cpu0         aarch64 little RK3399.cpu running

  3 cpu1          aarch64 little RK3399.cpu running
  4 cpu2          aarch64 little RK3399.cpu running
  5 cpu3          aarch64 little RK3399.cpu running
  6 cpu4          aarch64 little RK3399.cpu running
  7 cpu5          aarch64 little RK3399.cpu running

 > dump_pc
 1
 cpu0 pc:0xffffff8008143a88
 cpu1 pc:0xffffff8008143a5c
 cpu2 pc:0xffffff8008081078
 cpu3 pc:0xffffff8008081078
 cpu4 pc:0xffffff80081133c8
 cpu5 pc:0xffffff800808248c
 2
 cpu0 pc:0xffffff8008143a88
 cpu1 pc:0xffffff8008143a5c
 cpu2 pc:0xffffff8008081078

 cpu3 pc:0xffffff8008081078
 cpu4 pc:0xffffff80081133c8
 cpu5 pc:0xffffff800808248c
 3
 cpu0 pc:0xffffff8008143a88
 cpu1 pc:0xffffff8008143a5c
 cpu2 pc:0xffffff8008081078
 cpu3 pc:0xffffff8008081078
 cpu4 pc:0xffffff80081133c8
 cpu5 pc:0xffffff800808248c
 4
 cpu0 pc:0xffffff8008143a88
 cpu1 pc:0xffffff8008143a5c

 cpu2 pc:0xffffff8008081078
 cpu3 pc:0xffffff8008081078
 cpu4 pc:0xffffff80081133c8
 cpu5 pc:0xffffff800808248c
 5
 cpu0 pc:0xffffff8008143a88
 cpu1 pc:0xffffff8008143a5c
 cpu2 pc:0xffffff8008081078
 cpu3 pc:0xffffff8008081078
 cpu4 pc:0xffffff80081133c8
 cpu5 pc:0xffffff800808248c 经过5次打印，发现6个cpu的pc指针都没变，那么很可能是卡死了


 > halt
 Timeout waiting for target cpu0 halt 第⼀次尝试停cpu0失败

 > fhalt
 cpu0 fail to force entry to debug state; prsr:00000001 第⼆次尝试停cpu0失败，这时只能
 根据打印出来的pc指针来查问题了

 > l cpu1

 > halt
 Timeout waiting for target cpu1 halt

 > fhalt

 cpu1 fail to force entry to debug state; prsr:00000001
 > l cpu2
 > halt
 Timeout waiting for target cpu2 halt

 > fhalt

 cpu2 success to force entry to debug state; prsr:00000011 终于可以停住cpu2

 > core_reg64 可以打印cpu通⽤寄存器，以便进⼀步分析
 x0 (/64): 0xffffffc00a3d7e00
 x1 (/64): 0xffffff8008081028
 x2 (/64): 0x0000000000000000
 x3 (/64): 0x00000040edbb6000
 x4 (/64): 0x0100000000000000
 x5 (/64): 0x000000000d8031bf
 x6 (/64): 0x000000000000126a
 x7 (/64): 0xffffff8008141ee0
 x8 (/64): 0x0000000000000000

 x9 (/64): 0x0000000000000000
 x10 (/64): 0x00000000000012b0
 x11 (/64): 0x000000000000000f
 x12 (/64): 0x0000000100000000
 x13 (/64): 0x0000000000000001
 x14 (/64): 0x0000000000000000
 x15 (/64): 0x0000000000000000
 x16 (/64): 0xffffff80080b8b28
 x17 (/64): 0x0000007cf3aeee00
 x18 (/64): 0x0000000000000000
 x19 (/64): 0x000000000000001e
 x20 (/64): 0x0000008000000000
 x21 (/64): 0xffffff80094e7990

 x22 (/64): 0xffffff8009357ea0
 x23 (/64): 0xffffffc00a3d7e00
 x24 (/64): 0x0000000000000001
 x25 (/64): 0xffffffc0f6ed4060
 x26 (/64): 0xffffffc0f6ed8050
 x27 (/64): 0x0000000000ed9234
 x28 (/64): 0xffffffc00a3cad00
 x29 (/64): 0xffffffc0f6ed8000
 x30 (/64): 0xffffff8008083230
 sp (/64): 0xffffffc0f6ed8000
 pc (/64): 0xffffff800808107c


 > mrs SCTLR_EL1 也可以读system control寄存器
 Cannot reach EL 0, SPSR corrupted?
 SCTLR_EL1:0x34d5d91d

 > mrs SCTLR_EL2
 Cannot reach EL 0, SPSR corrupted?
 SCTLR_EL2:0x30c50830

 > mrs SCTLR_EL3
 Cannot reach EL 0, SPSR corrupted?
 SCTLR_EL3:0x00cd383f
```

Dans l'exemple, les six processeurs conservent les mêmes PC sur cinq échantillons, ce qui suggère un verrouillage. Les arrêts forcés échouent pour CPU0/CPU1 et réussissent pour CPU2. `core_reg64` imprime des registres à usage général et `mrs SCTLR_EL1/EL2/EL3` lit des registres de contrôle système. Exécutez `objdump.exe -d vmlinux | less` pour trouver la fonction et les instructions sur le PC. La source marque CPU2 à `dsb sy`, adresse `0xffffff800808107c`.

```text
 执⾏objdump.exe -d vmlinux | less，反汇编查看pc指针所处的函数和指令

 ffffff8008081028 <gic_handle_irq>:
 ffffff8008081028: a9bc7bfd   stp   x29, x30, [sp, #-64]!
 ffffff800808102c: 910003fd   mov   x29, sp
 ffffff8008081030: a9025bf5   stp   x21, x22, [sp, #32]

 ffffff8008081034: d00096b6   adrp  x22, ffffff8009357000
 <event_hash+0x288>
 ffffff8008081038: a90363f7   stp   x23, x24, [sp, #48]
 ffffff800808103c: d000a335   adrp  x21, ffffff80094e7000
 <event_class_drv_config+0x40>
 ffffff8008081040: aa0003f7   mov   x23, x0
 ffffff8008081044: 913a82d6   add   x22, x22, #0xea0
 ffffff8008081048: 912642b5   add   x21, x21, #0x990
 ffffff800808104c: a90153f3   stp   x19, x20, [sp, #16]
 ffffff8008081050: 52800038   mov   w24, #0x1
 // #1
 ffffff8008081054: d503201f   nop

 ffffff8008081058: 14000008   b     ffffff8008081078
 <gic_handle_irq+0x50>
 ffffff800808105c: 71003e7f   cmp   w19, #0xf
 ffffff8008081060: 540007e8   b.hi  ffffff800808115c
 <gic_handle_irq+0x134> // b.pmore
 ffffff8008081064: 92407e60   and   x0, x19, #0xffffffff
 ffffff8008081068: d518cc20   msr   s3_0_c12_c12_1, x0
 ffffff800808106c: d5033fdf   isb
 ffffff8008081070: d503201f   nop
 ffffff8008081074: 14000035   b     ffffff8008081148
 <gic_handle_irq+0x120>
 ffffff8008081078: d538cc13   mrs   x19, s3_0_c12_c12_0
 *ffffff800808107c: d5033f9f   dsb  sy   cpu2卡死在这个位置

 ffffff8008081080: 51004260   sub   w0, w19, #0x10
 ffffff8008081084: 2a1303f4   mov   w20, w19
 ffffff8008081088: 710fac1f   cmp   w0, #0x3eb
 ffffff800808108c: 54000089   b.ls  ffffff800808109c
 <gic_handle_irq+0x74> // b.plast
 ffffff8008081090: 5283ffe0   mov   w0, #0x1fff
 // #8191
 ffffff8008081094: 6b00027f   cmp   w19, w0
 ffffff8008081098: 54fffe29   b.ls  ffffff800808105c
 <gic_handle_irq+0x34> // b.plast
```

Si la cause reste incertaine, la source recommande de fournir ces journaux de commandes aux ingénieurs de Rockchip pour analyse.

### 6.2 Débogage RT-Thread {#62-rt-thread-debugging}

Un seul thread est affiché par défaut. Ajouter les éléments suivants pour afficher plusieurs fils :

```text
 -c "cpu0 configure -rtos RT_Thread"
```

![RT-Configuration multifils-debug](/docs/rockchip-openocd/assets/cn-p36-figure1.webp)

### 6.3 Linux en une seule étape {#63-single-stepping-linux}

Si le démarrage du noyau ne produit aucun journal une fois les problèmes de port série exclus, recherchez un échec de démarrage précoce. Ce qui suit insère une auto-boucle pour suspendre l'exécution. Ils bloquent délibérément le démarrage et ne doivent pas rester dans les images de production.

#### 6.3.1 Étape du noyau monocœur {#631-single-core-kernel-stage}

Modifiez `linux5.10/init/main.c`. Cliquez avec le bouton droit sur l'instruction après `b .`, sélectionnez Déplacer vers la ligne pour ignorer la boucle, puis effectuez une seule étape.

```text
 linux5.10/init/main.c
 asmlinkage __visible void __init __no_sanitize_address start_kernel(void)

 {
    char *command_line;
    char *after_dashes;
    asm volatile("b .");
  ...
  }
```

![Passer la boucle b . à une seule étape](/docs/rockchip-openocd/assets/cn-p37-figure1.webp)

#### 6.3.2 Étape du noyau multicœur {#632-multicore-kernel-stage}

Modifier `linux5.10/kernel/cpu.c` :

```text
 linux5.10/kernel/cpu.c
 void bringup_nonboot_cpus(unsigned int setup_max_cpus)

 {
    unsigned int cpu;

    for_each_present_cpu(cpu) {
       if (num_online_cpus() >= setup_max_cpus)
          break;
       if (!cpu_online(cpu))
          cpu_up(cpu, CPUHP_ONLINE);
    }
    asm volatile("b .");
 }
```

![Un seul pas sur le stade de démarrage multicore](/docs/rockchip-openocd/assets/cn-p37-figure2.webp)

### 6.4 Débogage sans système d'exploitation {#64-bare-metal-debugging}

#### 6.4.1 Créer un projet {#641-creating-a-project}

Créez un projet à l'aide du workflow Eclipse standard, puis configurez les options du compilateur et le compilateur croisé.

![Configuration de compilateur et de compilateur croisé pour un projet de métal nu](/docs/rockchip-openocd/assets/cn-p38-figure1.webp)

#### 6.4.2 Chargement et exécution du firmware {#642-loading-and-running-firmware}

Copiez d'abord la configuration de la puce cible, puis modifiez la copie pour le débogage.

![Copier une configuration de débogage de puce avant l'édition](/docs/rockchip-openocd/assets/cn-p38-figure2.webp)

![Copie de la configuration de la puce et mise en place du firmware](/docs/rockchip-openocd/assets/cn-p39-figure1.webp)

### 6.5 Utilisation de KGDB {#65-using-kgdb}

#### 6.5.1 Objectif {#651-purpose}

Utilisez KGDB pour le débogage du pilote et les backtraces complètes de la pile d'appels après des erreurs de pointeur non valide. Il communique en série plutôt qu'en JTAG.

#### 6.5.2 Activation de KGDB {#652-enabling-kgdb}

Appliquez les paramètres de configuration du menu source. Définissez `panic timeout` sur `0` pour qu'un événement de dé entre dans KGDB au lieu de redémarrer. Vous pouvez également utiliser `echo 0 > /sys/module/kernel/parameters/panic`.

```text
 Device Drivers --->
   Character devices --->
     [*]  Virtual terminal

         [*]   Enable character translations in console (NEW)
         [*]   Support for console on virtual terminal (NEW)
 -> Kernel hacking
  -> Generic Kernel Debugging Instruments
    [*] KGDB: kernel debugger --->
     --- KGDB: kernel debugger
     [*]  KGDB: use kprobe blocklist to prohibit unsafe breakpoints (NEW)
     <*>  KGDB: use kgdb over the serial console (NEW)

 Kernel hacking --->
   Debug Oops, Lockups and Hangs --->
    (0) panic timeout 这个要配成0，出现die时才会进⼊kgdb

  或者echo 0 > /sys/module/kernel/parameters/panic 将panic timeout时间设为0，即
 不reboot
```

L'exemple de configuration du noyau est en `arch/arm64/boot/dts/rockchip/rk3588-android.dtsi` :

```text
 arch/arm64/boot/dts/rockchip/rk3588-android.dtsi
 chosen {
    bootargs = "kgdboc_earlycon kgdboc=ttyFIQ0,1500000";

 };
```

La source vérifie l'activation avec `echo g > /proc/sysrq-trigger` ; le journal se termine en attendant un débogueur distant :

```text
 echo g > /proc/sysrq-trigger

 [  1.385017][ T0] kgdboc: No suitable earlycon yet, will try later

 [  1.385069][ T0] earlycon: uart8250 at MMIO32 0x00000000feb50000
 (options '')
 [  1.390726][ T0] printk: bootconsole [uart8250] enabled
 [  2.956193][ T0] kgdboc: Going to register kgdb with earlycon 'uart'
 [  2.956196][ T0] KGDB: Registered I/O driver kgdboc_earlycon
 [  3.092139][ T1] Unable to handle kernel NULL pointer dereference at
 virtual address 000000000000007f
 [  3.093010][ T1] Mem abort info:
 [  3.093329][ T1] ESR = 0x96000005
 [  3.093672][ T1] EC = 0x25: DABT (current EL), IL = 32 bits
 [  3.094219][ T1] SET = 0, FnV = 0
 [  3.094561][ T1] EA = 0, S1PTW = 0
 [  3.094912][ T1] Data abort info:

 [  3.095238][ T1] ISV = 0, ISS = 0x00000005
 [  3.095651][ T1] CM = 0, WnR = 0
 [  3.095987][ T1] [000000000000007f] user address but active_mm is
 swapper
 [  3.096633][ T1] Internal error: Oops: 96000005 [#1] PREEMPT SMP
 [  3.097206][ T1] KGDB: Waiting for remote debugger
```

#### 6.5.3 Configuration du KGDB {#653-kgdb-configuration}

![Paramètres de connexion à distance debug KGDB](/docs/rockchip-openocd/assets/cn-p40-figure1.webp)

### 6.6 Débogage d'AArch64 en mode 32 bits {#66-debugging-aarch64-in-32-bit-mode}

```text
-c "cpu0 aarch64_32 "
```

![Option de mode 32 bits AArchi 64](/docs/rockchip-openocd/assets/cn-p41-figure1.webp)

## Notes éditoriales et environnementales {#editorial-and-environment-notes}

La date de la version de couverture diffère de certains horodatages de journaux et la liste des puces n'établit pas les versions du logiciel. Les commandes telles que `-r`, `cpu_block`, `fhalt`, `core_reg64` et `aarch64_32` peuvent dépendre de l'OpenOCD personnalisé de Rockchip et ne sont pas garanties dans les versions en amont. JRE 8, les anciennes références et chemins Ubuntu/PPA restent des exemples historiques, et non des allégations d'installabilité actuelle. Tous les chiffres sources sont conservés ; leurs paramètres d'interface utilisateur supplémentaires font référence à l'ancien outil. Les licences, l'attribution requise et les commentaires originaux dans les journaux/codes n'ont pas été supprimés avec les avis de couverture. [Dossier éditorial complet](/docs/rockchip-openocd/EDITORIAL-NOTES.md).
