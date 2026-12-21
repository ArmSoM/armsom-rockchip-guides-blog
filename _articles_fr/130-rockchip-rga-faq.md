---
title: 'FAQ RGA Rockchip : versions, performances, traitement d''image et diagnostic d''erreur'
description: 'FAQ RGA Rockchip: versions, performances, traitement d''image et diagnostic d''erreur — V1.1.3'
excerpt: 'FAQ RGA Rockchip: versions, performances, traitement d''image et diagnostic d''erreur — V1.1.3'
translation_key: 130-rockchip-rga-faq
slug: 130-rockchip-rga-faq
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
reference_products:
- Sige7
- Sige7S
- Sige5
- CM7S
- CM5
- AIM7
- Sige3
- CM3
- AIM3
- AIM5
- LM7
- W3
- KVM
products: []
tags:
- ArmSoM
- Rockchip
- RGA
- librga
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Source RK-PC-YF-404 V1.1.3, couvrant les pilotes RGA1/RGA2/RGA3, librga et RGA. Vérifiez les restrictions du noyau, du SDK/BSP et des fonctionnalités contre les tables de version source et la puce réelle; ce n'est pas la compatibilité universelle ArmSoM. Référence de la plate-forme uniquement, sans validation matérielle ArmSoM. Source RK3566 et autres mesures ne sont pas des résultats d'essai ArmSoM. Le chinois utilise des chiffres chinois PDF; EN/RU/DE utilise des chiffres anglais. Les commandes sont des exemples documentés, non exécutées. Les modifications de vérification/de vérification, de fréquence, de cache et de cartographie de mémoire peuvent affecter le système et nécessiter une évaluation du développeur après vérification de la plateforme.

[ArmSoM Docs](https://docs.armsom.org/) · [librga](https://github.com/airockchip/librga)

<!-- en PDF p.4 -->

## 1. Aperçu général {#1-overview}

<!-- en PDF p.4 -->

Pour le pilote RGA et librga de l'API en mode utilisateur, ce document résume quelques problèmes courants survenus lorsque le matériel RGA est appelé sur la plate-forme RK pour réaliser l'accélération du dessin graphique avec OSD (On Screen Display) et GUI (Graphics User Interface).

<!-- en PDF p.5 -->

## 2. Description de la version {#2-version-description}

<!-- en PDF p.5 -->

### 2.1 Version matérielle {#21-hardware-version}

<!-- en PDF p.5 -->

Le matériel RGA se compose de trois versions : RGA1, RGA2 et RGA3. Voir la section Introductions dans Rockchip_Developer_Guide_RGA_EN pour des informations détaillées sur la plateforme, les fonctions supportées et les restrictions.

<!-- en PDF p.5 -->

### 2.2 Version logicielle {#22-software-version}

<!-- en PDF p.5 -->

Les méthodes de requête de version courantes sont les suivantes. Pour plus de détails, veuillez consulter le chapitre « Notes de publication » de Rockchip_Developer_Guide_RGA_EN.

<!-- en PDF p.5 -->

#### 2.2.1 Librga {#221-librga}

<!-- en PDF p.5 -->

Le numéro de version de l'API est composé de la version majeure, mineure, révision et construction. Les quatre niveaux de numéro de version correspondent à différents niveaux de mise à jour de fonction.

<!-- en PDF p.5 -->

```text
strings librga.so |grep rga_api |grep version
```

<!-- en PDF p.5 -->

version de mise à jour Lorsqu'il est constaté que la version ne répond pas aux exigences, vous pouvez obtenir le code source ou les fichiers de bibliothèque précompilés de la manière suivante. github: https://github.com/airockchip/librga Zbox Cloud: https://console.zbox.filez.com/l/fuGojC (code d'entrée: rkrga)

<!-- en PDF p.5 -->

Le numéro de version du pilote est composé de la version majeure, mineure, révision et construction. Les quatre niveaux de numéro de version correspondent à différents niveaux de mise à jour de fonction. Habituellement, la bibliothèque et le pilote HAL sont assortis dans le SDK publié, la vérification de la version est effectuée dans librga, les développeurs n'ont pas besoin de considérer la version. Si l'erreur suivante se produit lorsque librga est mis à jour séparément, vous devez mettre à jour le pilote à la requête de version correspondante.

<!-- en PDF p.6 -->

Différentes plateformes de puces ont des chemins d'ouverture différents pour les nœuds de débogue. Habituellement, il y a deux chemins comme suit.

<!-- en PDF p.6 -->

```text
cat /sys/kernel/debug/rkrga/driver_version
cat /proc/rkrga/driver_version
```

<!-- en PDF p.6 -->

version de mise à jour Lorsqu'il est constaté que la version ne répond pas aux exigences, vous pouvez obtenir le code source ou les fichiers de bibliothèque précompilés de la manière suivante. Zbox Cloud: https://console.zbox.filez.com/l/7oOrKO (code d'accès: rkrga)

<!-- en PDF p.6 -->

#### 2.2.2 Correspondance de version {#222-version-correspondence}

<!-- en PDF p.6 -->

Lors de l'utilisation de RGA, vous devez confirmer que l'environnement d'exploitation actuel peut fonctionner normalement. Le tableau suivant montre la correspondance entre les versions librga et pilote couramment utilisées.

<!-- en PDF p.6 -->

| version librga | pilote correspondant | Support matériel |
| --- | --- | --- |
| pas de version | Pilote dans SDK | RGA1、RGA2 |
| 1.0.0 ~ 1.3.2 | Pilote de périphérique RGA(kernel - 4.4 et plus) Pilote de périphérique RGA2 (aucune version ou v2.1.0) | RGA1、RGA2 |
| > 1.4.0 | Pilote de périphérique multicore RGA(v1.2.0 et supérieur) | RGA2、RGA3 |
| > 1.9.0 | Pilote de périphérique RGA(kernel-4.4 et supérieur) RGA2 Driver de périphérique (aucune version ou v2.1.0) Pilote de périphérique multicore RGA(v1.2.0 et supérieur) | RGA1、RGA2、RGA3 |

<!-- en PDF p.6 -->

Habituellement, la version SDK est conforme, mais parce que certaines applications dépendent de la version supérieure librga.so, vous pouvez utiliser le lien suivant Baidu Cloud pour obtenir le paquet de mise à jour du code du module RGA : https://console.zbox.filez.com/l/mu2SOR (code d'entrée : rkrga) update-to-MULTI_RGA Lorsque le pilote original est RGA Device Driver ou RGA2 Device Driver, utilisez ce paquet de mise à jour pour mettre à jour le pilote vers RGA Multicore Device Driver et mettre à jour la version correspondante de librga. MUTIL_RGA Lorsque le pilote original est RGA Multicore Device Driver, utilisez ce paquet de mise à jour pour mettre à jour la version du pilote et mettre à jour la version correspondante de librga. RGA2 Lorsque le pilote original est RGA2 Device Driver, utilisez ce paquet de mise à jour pour mettre à jour la version du pilote et mettre à jour la version correspondante de librga. RGA1

<!-- en PDF p.7 -->

Lorsque le pilote original est RGA Device Driver, utilisez ce paquet de mise à jour pour mettre à jour la version du pilote et mettre à jour la version correspondante de librga.

<!-- en PDF p.8 -->

## 3. Instructions de débogage {#3-debugging-instructions}

<!-- en PDF p.8 -->

### 3.1 Loges HAL {#31-hal-logs}

<!-- en PDF p.8 -->

#### 3.1.1 Commutateur de registre {#311-log-switch}

<!-- en PDF p.8 -->

Android Android prend en charge l'utilisation de propriété Android pour configurer si librga permet l'impression de journal HAL: activer l'impression de journal:

<!-- en PDF p.8 -->

```text
setprop vendor.rga.log 1
logcat -s librga
```

<!-- en PDF p.8 -->

niveau de log : Le niveau de log est divisé en caractères complets (0), DEFAULT (1), DEBUG (3), INFO (4), WRANING (5), ERROR (6).

<!-- en PDF p.8 -->

```text
setprop vendor.rga.log_level 6
```

<!-- en PDF p.8 -->

Linux Le Linux prend en charge l'impression de journal HAL en définissant des variables d'environnement (librga 1.9.0 et plus) : active l'impression de journal :

<!-- en PDF p.8 -->

```text
export ROCKCHIP_RGA_LOG=1
```

<!-- en PDF p.8 -->

niveau de log : Le niveau de log est divisé en caractères complets (0), DEFAULT (1), DEBUG (3), INFO (4), WRANING (5), ERROR (6).

<!-- en PDF p.8 -->

```text
export ROCKCHIP_RGA_LOG_LEVEL=6
```

<!-- en PDF p.8 -->

#### 3.1.2 Description du journal {#312-log-description}

<!-- en PDF p.8 -->

Init Log Lorsque chaque processus appelle librga pour la première fois, il initialise un simpleton de librga et imprime des informations telles que le numéro de version de l'API.

<!-- en PDF p.9 -->

```text
E rockchiprga: rga_api version 1.9.0_[0]
```

<!-- en PDF p.9 -->

Lorsque la version du pilote ne correspond pas à la version librga, elle va imprimer le journal d'erreur correspondant. Lorsque la version du pilote est inférieure, le mode de compatibilité sera démarré et le journal suivant sera imprimé lorsque le singleton sera initialisé. Vous pouvez alors envisager de mettre à jour le pilote à la version indiquée par le journal, ou vous pouvez continuer à fonctionner en mode de compatibilité.

<!-- en PDF p.9 -->

```text
librga fail to get driver version! Compatibility mode will be enabled.

29 im2d_rga_impl rga_version_below_minimun_range_user_driver(310): The driver may be
compatible, but it is best to update the driver to version 1.2.4. You can try to update the
SDK or update the <SDK>/kernel/drivers/video/rockchip/rga3 directory individually. current
version: librga 1.8.5, driver .
```

<!-- en PDF p.9 -->

Lorsque la version librga est faible, certaines erreurs liées aux paramètres non valides seront renvoyées par imStrError(), ce qui indique que la version librga actuelle est trop basse et que la version librga doit être mise à jour.

<!-- en PDF p.9 -->

```text
Invalid parameters: invaild GraphicBuffer, can not get fd and virtual address,
```

<!-- en PDF p.9 -->

en cours d'exécution du journal

<!-- en PDF p.9 -->

```text
D librga  : <<<<-------- print rgaLog -------->>>>                              //The parameters passed to librga are printed as follows.
D librga  : src->hnd = 0x0 , dst->hnd = 0x0 , src1->hnd = 0x0                   //The handle passed in by the three channels (src、src1、dst).
D librga  : src: Fd = 00 , phyAddr = 0x0 , virAddr = 0xb400007431ed6040         //Parameters passed in src channel, representing DMA_FD, physical address and virtual address respectively.
D librga  : dst: Fd = 00 , phyAddr = 0x0 , virAddr = 0xb400007431b4f040         //Parameters passed in dst channel, representing DMA_FD, physical address, and virtual address respectively.
D librga  : src: Fd = -01 , buf = 0xb400007431ed6040, mmuFlag = 1, mmuType = 0  //The src channel configures the value for the type of memory passed and whether or not MMU is enabled, where the HAL selects the virtual address to pass into the driver.
D librga  : dst: Fd = -01 , buf = 0xb400007431b4f040, mmuFlag = 1, mmuType = 0  //The dst channel configures the value for the type of memory passed and whether or not MMU is enabled, where HAL selects the virtual address to pass in the driver.
E librga  : blend = 0 , perpixelAlpha = 1                                       //Blending mode and whether the image format includes an Alpha value.
D librga  : scaleMode = 0 , stretch = 0;                                        //scale mode (RGA1).
E librga  : rgaVersion = 3.200000  , ditherEn =0                                //Hardware version, Y4 Dither enabled.
D librga  : srcMmuFlag = 1 , dstMmuFlag = 1 , rotateMode = 0                    //MMU enable flag, rotation mode.
D librga  : <<<<-------- rgaReg -------->>>>                                    //Parameters configuration of the driver are printed as follows.
E librga  : render_mode=0 rotate_mode=0                                         //RGA rendering mode, rotation mode.
E librga  : src:[0,b400007431ed6040,b400007431fb7040],x-y[0,0],w-h[1280,720],vw-vh[1280,720],f=0    //Memory, image parameters, format information of src channel.
E librga  : dst:[0,b400007431b4f040,b400007431c30040],x-y[0,0],w-h[1280,720],vw-vh[1280,720],f=0    //Memory, image parameters, format information of dst channel.
E librga  : pat:[0,0,0],x-y[0,0],w-h[0,0],vw-vh[0,0],f=0                        //Memory, image parameters, format information of pat/src1 channel. This channel is not used in current mode, therefore the parameters are set to 0. //The following are some of the parameters that developers usually don't have to care about, which is to configure for librga different modes of the driver.
E librga  : ROP:[0,0,0],LUT[0]                                                  //ROP and LUT configuration.
E librga  : color:[0,0,0,0,0]                                                   //Colorkey configuration（max color, min color）, color-filling configuration (foreground color, background color, color-filling).
E librga  : MMU:[1,0,80000521]                                                  //MMU configuration.
E librga  : mode[0,0,0,0]                                                       //Palette、 csc、colorkey configuration.
E librga  : Full CSC : en[0]                                                    //Full csc enabled flag.
E librga  : gr_color_x [0, 0, 0]                                                // Color-filling configuration, corresponding the value of R, G, B.
```

<!-- en PDF p.10 -->

### 3.2 Noeud de débogage du pilote {#32-driver-debug-node}

<!-- en PDF p.10 -->

#### 3.2.1 Commutateur de registre {#321-log-switch}

<!-- en PDF p.10 -->

Adresse du nœud de débogage Les configurations des différents noyaux SDK sont différentes. Généralement, le noeud de débogage de RGA existe dans l'un ou les deux répertoires suivants : Utilisez un noyau avec l'option de compilation CONFIG_ROCKCHIP_RGA_DEBUG_FS activée par défaut.

<!-- en PDF p.10 -->

```text
/sys/kernel/debug
```

<!-- en PDF p.10 -->

Utilisez un noyau avec l'option de compilation ROCKCHIP_RGA_PROC_FS activée.

<!-- en PDF p.10 -->

```text
/proc
```

<!-- en PDF p.10 -->

En plus de permettre par défaut, vous pouvez également modifier les options de compilation du noyau en fonction de vos propres exigences de projet pour mettre en œuvre un chemin de noeud de débogue personnalisé RGA.

<!-- en PDF p.11 -->

#### 3.2.2 Nom du noeud de débogue {#322-debug-node-name}

<!-- en PDF p.11 -->

Le nom du noeud de débogage sur différents pilotes est différent, et il sera unifié comme rkrga dans les pilotes mis à jour suivants, et le nom de rgax_debug a été supprimé.

<!-- en PDF p.11 -->

| Nom du pilote | Chemin du nœud |
| --- | --- |
| Pilote de périphérique RGA | rga_debug |
| Pilote de périphérique RGA2 (aucune version) | rga2_debug |
| Pilote de périphérique RGA2(v2.1.0) | rkrga |
| Pilote de périphérique multicore RGA | rkrga |

<!-- en PDF p.11 -->

#### 3.2.3 Fonction du noeud de débogue {#323-debug-node-function}

<!-- en PDF p.11 -->

##### 3.2.3.1 Aperçu général {#3231-overview}

<!-- en PDF p.11 -->

rga_debug/rga2_debug Les nœuds rga_debug/rga2_debug ne prennent en charge que le log en cours d'exécution activé/désactivé. rkrga Cette version du noeud de débogage prend en charge des fonctions telles que l'activation/désactivation du log en cours d'exécution, la requête de chargement, la requête de version, la requête d'information matérielle et la requête d'état du gestionnaire de mémoire/task.

<!-- en PDF p.11 -->

##### 3.2.3.2 Journal de marche {#3232-running-log}

<!-- en PDF p.11 -->

###### 3.2.3.2.1 Commutateur de registre {#32321-log-switch}

Nom du noeud de débogue

<!-- en PDF p.11 -->

| Nom du pilote | Chemin du nœud |
| --- | --- |
| Pilote de périphérique RGA | rga_debug/rga |
| Pilote de périphérique RGA2 (aucune vsion) | rga2_debug/rga2 |
| Pilote de périphérique RGA2(v2.1.0) | rkrga/débogue |
| Pilote de périphérique multicore RGA | rkrga/débogue |

<!-- en PDF p.11 -->

Description du débogage

<!-- en PDF p.12 -->

Les méthodes de commutation des journaux de débogage de différentes versions du pilote sont les mêmes, et elles fonctionnent toutes sur les nœuds rga/rga2/debug. En prenant le pilote de périphérique multicore RGA comme exemple, vous pouvez obtenir la description de fonction correspondante à travers le nœud cat dans le répertoire correspondant:

<!-- en PDF p.12 -->

```text
/# cd /sys/kerne/debug/rkrga/
/# cat debug
REG [DIS]
MSG [DIS]
TIME [DIS]
INT [DIS]
CHECK [DIS]
STOP [DIS]

help:
 'echo reg > debug' to enable/disable register log printing.
 'echo msg > debug' to enable/disable message log printing.
 'echo time > debug' to enable/disable time log printing.
 'echo int > debug' to enable/disable interruppt log printing.
 'echo check > debug' to enable/disable check mode.
 'echo stop > debug' to enable/disable stop using hardware
```

<!-- en PDF p.12 -->

echo reg > debug:Cette commande commute l'impression des informations de configuration du registre RGA. Lorsqu'elle est ouverte, la configuration du registre RGA est imprimée. echo msg> debug:Cette commande commute l'impression des informations de configuration du registre RGA. Quand elle est ouverte, Les paramètres passés par l'appel de niveau supérieur au pilote RGA seront imprimés. echo time> debug:Cette commande commute l'impression des informations de temps RGA. Quand elle est ouverte, le temps pris pour chaque appel rga est imprimé. echo check> debug:Cette commande commute le cas de test interne RGA. Quand elle est ouverte, les paramètres correspondants sont vérifiés lorsque RGA fonctionne, principalement les vérifications de mémoire et d'alignement. Si le journal suivant est imprimé, la vérification est réussie. Si la mémoire dépasse le seuil, le noyau s'écrase. Vous pouvez vérifier s'il y a un problème avec les données src ou dst dans le journal d'impression avant l'argent. echo stop> debug: Cette commande change l'état de fonctionnement RGA. Quand il est ouvert, rga retourne directement sans fonctionner. Un mode utilisé dans certains cas spéciaux. echo int> debug:Cette commande commute l'impression des informations d'interruption du registre RGA. Lorsqu'il est ouvert, la valeur courante du registre d'interruption et de la base d'état sera imprimée après l'interruption. echo slt> debug:Cette commande fait exécuter un boîtier interne SLT pour tester si le matériel RGA fonctionne bien. Si log -rga slt success !- est imprimé, cela indique que la fonction fonctionne bien.

<!-- en PDF p.13 -->

Les commandes d'ouverture et de fermeture de l'impression de journal sont les mêmes. Chaque fois que vous entrez une commande pour activer l'état (on/off), vous pouvez confirmer le journal à travers le noeud de débogage du chat ou les informations du journal imprimées après avoir entré la commande ("open xxx" ou "close xxx"), que l'impression soit activée ou désactivée comme prévu. Prenez le pilote de périphérique multicore RGA comme exemple, ouvrez le journal d'exécution 'msg':

<!-- en PDF p.13 -->

```text
/# cd /sys/kernel/debug/rkrga/
/# cat debug
REG [DIS]
MSG [DIS]
TIME [DIS]
INT [DIS]
CHECK [DIS]
STOP [DIS]

help:
 'echo reg > debug' to enable/disable register log printing.
 'echo msg > debug' to enable/disable message log printing.
 'echo time > debug' to enable/disable time log printing.
 'echo int > debug' to enable/disable interruppt log printing.
 'echo check > debug' to enable/disable check mode.
 'echo stop > debug' to enable/disable stop using hardware
/# echo msg > debug
/# cat debug
REG [DIS]
MSG [EN]
TIME [DIS]
INT [DIS]
CHECK [DIS]
STOP [DIS]

help:
 'echo reg > debug' to enable/disable register log printing.
 'echo msg > debug' to enable/disable message log printing.
 'echo time > debug' to enable/disable time log printing.
 'echo int > debug' to enable/disable interruppt log printing.
 'echo check > debug' to enable/disable check mode.
 'echo stop > debug' to enable/disable stop using hardware
/# echo msg > debug
/# cat debug
REG [DIS]
MSG [DIS]
TIME [DIS]
INT [DIS]
CHECK [DIS]
STOP [DIS]

help:
 'echo reg > debug' to enable/disable register log printing.
 'echo msg > debug' to enable/disable message log printing.
 'echo time > debug' to enable/disable time log printing.
 'echo int > debug' to enable/disable interruppt log printing.
 'echo check > debug' to enable/disable check mode.
'echo stop > debug' to enable/disable stop using hardware
```

<!-- en PDF p.14 -->

impression de journal :

<!-- en PDF p.14 -->

```text
/# echo reg > /sys/kerne/debug/rkrga/debug
/# dmesg -c                     //For logs opened through nodes, the printing level is KERNEL_DEBUG. You need to run the dmesg command to view the corresponding logs on the serial port or adb. [ 4802.344683] rga2: open rga2 reg!
/# echo reg > /sys/kernel/debug/rga2_debug/rga2
/# dmesg -c
[ 5096.412419] rga2: close rga2 reg!
```

<!-- en PDF p.14 -->

###### 3.2.3.2.2 Description du journal {#32322-log-description}

Pour le débogage des problèmes RGA, les journaux sont nécessaires pour confirmer le travail du matériel RGA. Lorsque les paramètres HAL sont transmis au pilote, les journaux suivants décrivent les paramètres correspondants. Nous utilisons habituellement le mode msg, reg ou time pour le débogage. mode msg RGA Device Driver -RGA2 Device Driver

<!-- en PDF p.14 -->

```text
rga2: open rga2 test MSG!                               //Open 'msg' log printing.
rga2: cmd is RGA2_GET_VERSION                           //Get version number, which queries hardware version the first time each process calls librga.
rga2: cmd is RGA_BLIT_SYNC                              //Current working mode.
rga2: render_mode:bitblt,bitblit_mode=0,rotate_mode:0   //Render_mode: display calling interface, bitblit_mode: current blending mode（0：two-channel mode A+B->B, 1: three-channel mode A+B->C, rotate_mode: rotation angle.
rga2: src : y=0 uv=b4000072cc8bc040 v=b4000072cc99d040 aw=1280 ah=720 vw=1280 vh=720
xoff=0 yoff=0 format=RGBA8888
                                                        //Parameters of src channel of image data y:fd, uv:virtual address, v：vw * vh + uv, aw and ah：actual width and height, the actual area of image. operation, vw、vh:virtual width and height, the size of image itself, xoff、yoff: offset in the x and y directions, format：image format.
rga2: dst : y=0 uv=b4000072cc535040 v=b4000072cc616040 aw=1280 ah=720 vw=1280 vh=720
xoff=0 yoff=0 format=RGBA8888
                                                        //Parameters of dst channel of image data.
rga2: mmu : src=01 src1=00 dst=01 els=00                //MMU enabled flag，0 for close，1 for open.
rga2: alpha : flag 0 mode0=0 mode1=0                    //Configuration of blending.
rga2: blend mode is no blend                            //Blend mode.
rga2: yuv2rgb mode is 0                                 //Csc mode.
rga2: *** rga2_blit_sync proc ***
```

<!-- en PDF p.14 -->

RGA multicore Device Driver Memory Manager Log

<!-- en PDF p.15 -->

```text
rga: import buffer info:
rga_common: external: memory = 0xb400007458406000, type = virt_addr
                                                    //memory：memory value，type： memory type
rga_common: memory param: w = 1280, h = 720, f = RGBA8888(0x0), size = 0
                                                    //w/h/f：Describe the memory size in the form of image canvas, size: memory size
rga_dma_buf: iova_align size = 3686400
```

<!-- en PDF p.15 -->

Journal des demandes d'emploi

<!-- en PDF p.15 -->

```text
rga: Blit mode: request id = 192732                 //running mode and request id
rga_debugger: render_mode = 0, bitblit_mode=0, rotate_mode = 0
                                                    //render_modedisplay calling interface，bitblit_mode: current blending mode（0：two-channel mode A+B->B, 1: three-channel mode A+B->C, rotate_mode: rotation angle.
rga_debugger: src: y = 19 uv = 0 v = e1000 aw = 1280 ah = 720 vw = 1280 vh = 720
                                                    //Parameters of src channel of image data y:fd, uv:virtual address, v：vw * vh + uv, aw and ah：actual width and height, the actual area of image. operation, vw、vh:virtual width and height, the size of image itself.
rga_debugger: src: xoff = 0, yoff = 0, format = 0x0, rd_mode = 1
                                                    //, xoff、yoff: offset in the x and y directions, format：image format, rd_mode：Current channel read/write data mode（1：raster，2：FBC，3：tile 16*16）.
rga_debugger: dst: y=1a uv=0 v=e1000 aw=1280 ah=720 vw=1280 vh=720
                                                    //Parameters of dst channel of image data.
rga_debugger: dst: xoff = 0, yoff = 0, format = 0x0, rd_mode = 1
rga_debugger: mmu: mmu_flag=0 en=0                  //MMU enabled flag，0 for close，1 for open.This configuration is disabled when called with
rga_buffer_handle_t, and the driver chooses the optimal configuration.
rga_debugger: alpha: rop_mode = 0                   //alpha/ROP mode enable/disable.
rga_debugger: yuv2rgb mode is 0                     //CSC mode config
rga_debugger: set core = 0, priority = 0, in_fence_fd = -1
                                                    //set_core：user mode specified core，priority：user mode specified priority，in_fence_fd：acquire_fence fd passed by user mode.
```

<!-- en PDF p.15 -->

Registre de correspondance du matériel

<!-- en PDF p.16 -->

```text
rga_policy: start policy on core = 1
rga_policy: start policy on core = 2
rga_policy: start policy on core = 4                //Iterate over all core support cases.
rga_policy: RGA2 only support under 4G memory!      //Corresponding to the log of the reason why the core does not support.
rga_policy: optional_cores = 3                      //The current request can match the hardware core collection.
rga_policy: assign core: 1                          //The hardware core identifier bound after matching.
```

<!-- en PDF p.16 -->

Log de configuration du matériel

<!-- en PDF p.16 -->

```text
rga3_reg: render_mode:bitblt, bitblit_mode=0, rotate_mode:0
rga3_reg: win0: y = ffc70000 uv = ffd51000 v = ffd89400 src_w = 1280 src_h = 720
rga3_reg: win0: vw = 1280 vh = 720 xoff = 0 yoff = 0 format = RGBA8888
rga3_reg: win0: dst_w = 1280, dst_h = 720, rd_mode = 0
rga3_reg: win0: rot_mode = 1, en = 1, compact = 1, endian = 0
rga3_reg: wr: y = ff8e0000 uv = ff9c1000 v = ff9f9400 vw = 1280 vh = 720
rga3_reg: wr: ovlp_xoff = 0 ovlp_yoff = 0 format = RGBA8888 rdmode = 0
rga3_reg: mmu: win0 = 00 win1 = 00 wr = 00
rga3_reg: alpha: flag 0 mode0=0 mode1=a0a
rga3_reg: blend mode is no blend
rga3_reg: yuv2rgb mode is 0
```

<!-- en PDF p.16 -->

«mode Reg-

<!-- en PDF p.16 -->

```text
rga2: open rga2 reg!                                    //Open 'reg' log printing.
rga2: CMD_REG                                           //Configuration of command register.
rga2: 00000000 00000000 00000040 000e1040
rga2: 00119440 00000000 00000500 02cf04ff
rga2: 00000000 00000000 00000000 00000000
rga2: 00000000 00000000 00000000 00000040
rga2: 000e1040 00119440 00000500 02cf04ff
rga2: 00000000 00000000 0000ff00 ffffffff
rga2: 00000007 00000000 00000000 00000101
rga2: 07a80000 00000000 07a800e4 00000000
rga2: CSC_REG                                           //Configuration of full csc register.
rga2: 00000000 00000000 00000000 00000000
rga2: 00000000 00000000 00000000 00000000
rga2: 00000000 00000000 00000000 00000000
rga2: CMD_READ_BACK_REG                                 //Read back of full command register.
rga2: 00000000 00000000 00000040 000e1040
rga2: 00119440 00000000 00000500 02cf04ff
rga2: 00000000 00000000 00000000 00000000
rga2: 00000000 00000000 00000000 00000040
rga2: 000e1040 00119440 00000500 02cf04ff
rga2: 00000000 00000000 0000ff00 ffffffff
rga2: 00000007 00000000 00000000 00000101
rga2: 07a80000 00000000 07a800e4 00000000
rga2: CSC_READ_BACK_REG                                 //Read back of full csc register.
rga2: 00000000 00000000 00000000 00000000
rga2: 00000000 00000000 00000000 00000000
rga2: 00000000 00000000 00000000 00000000
```

<!-- en PDF p.17 -->

«temps» mode rga2

<!-- en PDF p.17 -->

```text
rga2: sync one cmd end time 2414                    //Print the RGA. hardware time of the work,in us.
```

<!-- en PDF p.17 -->

versions multi-rga ci-dessous 1.3.0

<!-- en PDF p.17 -->

```text
rga3_reg: set cmd use time = 196                    //Time elapsed from start processing request to configuration register.
rga_job: hw use time = 554                          //Time-consuming from hardware startup to hardware interrupt return.
rga_job: (pid:3197) job done use time = 751         //Time-consuming from the start of processing the request to the completion of the request.
rga_job: (pid:3197) job clean use time = 933        //Time-consuming from the start of processing the request to the completion of the request resource processing.
```

<!-- en PDF p.17 -->

Version 1.3.0 et supérieure

<!-- en PDF p.17 -->

```text
rga_mm: request[3300], get buffer_handle info cost 188 us
rga3_reg: request[3300], generate register cost time 2 us
rga3_reg: request[3300], set register cost time 301 us
rga_job: request[3300], hardware[RGA3_core0] cost time 539 us
rga_mm: request[3300], put buffer_handle info cost 153 us
rga_job: request[3300], job done total cost time 1023 us
rga_job: request[3300], job cleanup total cost time 1030 us
```

<!-- en PDF p.17 -->

##### 3.2.3.3 Demande d'information sur la version {#3233-version-information-query}

<!-- en PDF p.17 -->

Utilisez les commandes suivantes pour interroger le nom du pilote actuel et sa version :

<!-- en PDF p.17 -->

```text
/# cat driver_version
RGA multicore Device Driver: v1.2.23
```

<!-- en PDF p.18 -->

##### 3.2.3.4 Demande de chargement {#3234-load-query}

<!-- en PDF p.18 -->

Utilisez la commande suivante pour interroger l'état de charge RGA :

<!-- en PDF p.18 -->

```text
/# cat load
num of scheduler = 3                                    //The number of hardware cores currently equipped.
================= load ==================
scheduler[0]: rga3_core0
         load = 0%                                      //Core load ratio.
-----------------------------------
scheduler[1]: rga3_core1
         load = 0%
-----------------------------------
scheduler[2]: rga2
         load = 0%
-----------------------------------
```

<!-- en PDF p.18 -->

##### 3.2.3.5 Demande de renseignements au gestionnaire de mémoire {#3235-memory-manager-query}

<!-- en PDF p.18 -->

Utilisez la commande suivante pour interroger l'état de la mémoire dans le gestionnaire de mémoire :

<!-- en PDF p.18 -->

```text
/# cat mm_session
rga_mm dump:
buffer count = 3                                        //The number of buffers saved in the memory manager
===============================================================
handle = 34 refcount = 1 mm_flag = 0x2  tgid = 3210
virtual address:
         va = 0xb400007286e1c000, pages = 0x00000000ae081f65, size = 3686400
         iova = 0xffc70000, offset = 0x0, sgt = 0x00000000cc976f9e, size = 3686400, map_core = 0x1
                                                        //memory information
---------------------------------------------------------------
handle = 35 refcount = 1 mm_flag = 0x2  tgid = 3210
virtual address:
         va = 0xb400007286a95000, pages = 0x000000002f083efc, size = 3686400
         iova = 0xff8e0000, offset = 0x0, sgt = 0x0000000062bb1297, size = 3686400, map_core = 0x1
---------------------------------------------------------------
handle = 36 refcount = 1 mm_flag = 0x2  tgid = 3210
virtual address:
         va = 0xb40000728670e000, pages = 0x00000000785fef63, size = 3686400
         iova = 0xff550000, offset = 0x0, sgt = 0x00000000cdd7688d, size = 3686400, map_core = 0x1
---------------------------------------------------------------
```

<!-- en PDF p.19 -->

##### 3.2.3.6 Demande d'emploi {#3236-job-request-query}

<!-- en PDF p.19 -->

Utilisez la commande suivante dans le gestionnaire de tâches pour demander l'état de l'emploi:

<!-- en PDF p.19 -->

```text
/# cat request_manager
rga internal request dump:
request count = 1                                       //The number of job requests in the job manager.
===============================================================
------------------ request: 200073 ------------------
         set cmd num: 1, finish job: 0, failed job: 0, flags = 0x0, ref = 2
                                                        //Job request completion status.
         cmd dump:                                      //Job request information.
                 rotate_mode = 0
                 src: y = 25 uv = 0 v = e1000 aw = 1280 ah = 720 vw = 1280 vh = 720
                 src: xoff = 0, yoff = 0, format = 0x0, rd_mode = 1
                 dst: y=26 uv=0 v=e1000 aw=1280 ah=720 vw=1280 vh=720
                 dst: xoff = 0, yoff = 0, format = 0x0, rd_mode = 1
                 mmu: mmu_flag=0 en=0
                 alpha: rop_mode = 0
                 yuv2rgb mode is 0
                 set core = 0, priority = 0, in_fence_fd = -1
```

<!-- en PDF p.19 -->

##### 3.2.3.7 Demande d'information matérielle {#3237-hardware-information-query}

<!-- en PDF p.19 -->

Utilisez la commande suivante pour interroger les informations matérielles actuelles :

<!-- en PDF p.19 -->

```text
/# cat hardware
===================================
rga3_core0, core 1: version: 3.0.76831                  //Parameters such as the hardware version equipped with the core and supported function options.
input range: 68x2 ~ 8176x8176
output range: 68x2 ~ 8128x8128
scale limit: 1/8 ~ 8
byte_stride_align: 16
max_byte_stride: 32768
csc: RGB2YUV 0xf YUV2RGB 0xf
feature: 0x4
mmu: RK_IOMMU
-----------------------------------
rga3_core1, core 2: version: 3.0.76831
input range: 68x2 ~ 8176x8176
output range: 68x2 ~ 8128x8128
scale limit: 1/8 ~ 8
byte_stride_align: 16
max_byte_stride: 32768
csc: RGB2YUV 0xf YUV2RGB 0xf
feature: 0x4
mmu: RK_IOMMU
-----------------------------------
rga2, core 4: version: 3.2.63318
input range: 2x2 ~ 8192x8192
output range: 2x2 ~ 4096x4096
scale limit: 1/16 ~ 16
byte_stride_align: 4
max_byte_stride: 32768
csc: RGB2YUV 0x7 YUV2RGB 0x7
feature: 0x5f
mmu: RGA_MMU
-----------------------------------
```

<!-- en PDF p.20 -->

##### 3.2.3.8 Données de fonctionnement du dump {#3238-dump-running-data}

<!-- en PDF p.20 -->

Utilisez la commande suivante pour vider les données en cours d'exécution pour déboger. Vous pouvez écrire les quelques images suivantes de données RGA dans le répertoire spécifié à travers la configuration de nœud de débogage. Sans ce noeud, cela signifie que le noyau actuel ne supporte pas l'écriture et l'écriture des données du noyau. Définissez le chemin de données dump, et lorsque les données de l'opération dump sont activées, il sera affiché dans ce dossier.

<!-- en PDF p.20 -->

```text
/# echo /data/rga_image > dump_path
/# dmesg -c
rga_debugger: dump path change to: /data/rga_image
```

<!-- en PDF p.20 -->

Définissez le nombre de cadres de données dump.

<!-- en PDF p.20 -->

```text
/# echo 1 > dump_image
/# dmesg -c
rga_debugger: dump image 1

.... RGA running ....

/# dmesg -c
rga_debugger: dump image to:
/data/rga_image/1_core1_src_plane0_virt_addr_w1280_h720_RGBA8888.bin
rga_debugger: dump image to:
/data/rga_image/1_core1_dst_plane0_virt_addr_w1280_h720_RGBA8888.bin

/# ls /data/rga_image/
1_core1_dst_plane0_virt_addr_w1280_h720_RGBA8888.bin
1_core1_src_plane0_virt_addr_w1280_h720_RGBA8888.bin
                                                        //Input (src), output (dst) running image data
```

<!-- en PDF p.21 -->

## 4. Q & A {#4-q--a}

<!-- en PDF p.21 -->

Cette section présente des questions courantes sur la RGA sous forme de questions-réponses. Si le problème ne se trouve pas dans cette section, veuillez trier les renseignements pertinents sur le journal et l'analyse préliminaire et les soumettre à la plate-forme Redmine pour que l'ingénieur qui maintient le module RGA puisse le gérer.

<!-- en PDF p.21 -->

### 4.1 Conseils en performance {#41-performance-consulting}

<!-- en PDF p.21 -->

Q1.1:Comment évaluer l'efficacité de la RGA? A1.1: Lorsque RGA effectue la copie, la formule suivante peut être utilisée pour calculer le temps théorique (cette fonction ne prend en charge que l'évaluation de la copie de données): Temps requis pour une seule copie d'image = largeur × hauteur / nombre de pixels que RGA peut traiter par seconde = largeur × hauteur / (nombre de pixels que RGA peut traiter par cycle d'horloge × fréquence RGA) Par exemple, le temps théorique nécessaire pour copier une image de 1920 × 1080 taille avec RGA (fréquence réglée à 300M) est: RGA1 : 1920 × 1080 / (1 × 300000000) = 0.006912s RGA2 : 1920 × 1080 / (2 × 300000000) = 0.003456s RGA3 : 1920 × 1080 / (4 × 300000000) = 0.001728s Le temps réel dépend du type de mémoire utilisée. L'efficacité de différents types de mémoire de haut à bas est l'adresse physique > dma_fd > adresse virtuelle. Lorsque le système n'est pas en charge, la durée réelle de l'adresse physique est d'environ 1,1 à 1,2 fois la durée théorique, la durée réelle de dma_fd est environ 1,3-1,5 fois plus long théorique, et la durée réelle de l'adresse virtuelle est environ 1,8-2.1 fois plus longue théorique, et est grandement affectée par le CPU. En général, nous recommandons aux développeurs d'utiliser dma_fd comme le type de mémoire passé dans, qui atteint un grand équilibre entre l'accessibilité et l'efficacité. Les adresses virtuelles ne sont utilisées que comme un type de mémoire simple et facile à utiliser lorsqu'on apprend sur RGA. Le tableau suivant montre les données d'essai réelles de différentes fréquences RGA lorsque le système n'est pas en charge sur RK3566 - Oui. Environnement d'essai:

<!-- en PDF p.22 -->

| Plateforme de puces | RK3566 |
| --- | --- |
| Plateforme système | Android 11 |
| Fréquence RGA | 300 M |
| Fréquence du processeur | 1,8 Ghz |
| Fréquence GPU | 800 M |
| Fréquence de DDR | 1056 M |

<!-- en PDF p.22 -->

Données d'essai:

<!-- en PDF p.22 -->

| Résolution | Type de mémoire | Temps théorique(nous) | Heure(s) réelle(s) |
| --- | --- | --- | --- |
| 1280 × 720 | GraphicBuffer(cache) | 1,536 | 2,620 |
| 1280 × 720 | GraphicBuffer(pas de cache) | 1,536 | 2,050 |
| 1280 × 720 | Cache-rayure | 1,536 | 2,190 |
| 1280 × 720 | Adresse physique (Drm) | 1,536 | 2,000 |
| 1920 × 1080 | GraphicBuffer(cache) | 3,456 | 5,500 |
| 1920 × 1080 | GraphicBuffer(pas de cache) | 3,456 | 4,180 |
| 1920 × 1080 | Cache-rayure | 3,456 | 4,420 |
| 1920 × 1080 | Adresse physique (Drm) | 3,456 | 4,100 |
| 3840 × 2160 | GraphicBuffer(cache) | 13,824 | 21,500 |
| 3840 × 2160 | GraphicBuffer(pas de cache) | 13,824 | 15,850 |
| 3840 × 2160 | Cache-rayure | 13,824 | 16,800 |
| 3840 × 2160 | Adresse physique (Drm) | 13,824 | 15,600 |

<!-- en PDF p.22 -->

Q1.2:La formule théorique ne fournit que la méthode d'évaluation de la copie, donc comment évaluer d'autres modes? A1.2: Actuellement, seule la formule de copie est disponible pour évaluer l'utilisation. D'autres modes, comme l'échelle et le recadrage, peuvent être évalués en prenant deux images de plus grande résolution dans la formule de copie pour calculer la consommation de temps, qui fluctue généralement en fonction de la taille de l'échelle et du recadrage. La consommation de temps du mode sans changement de résolution comme le mélange est environ 1,1-1,2 fois celle du mode copie. En raison de l'effet de bande passante du DDR dans les scénarios réels, il est recommandé que les données d'essai réelles dans le scénario cible prévalent dans l'évaluation réelle.

<!-- en PDF p.22 -->

Q1.3:Pourquoi RGA fonctionne mal dans certains scénarios, prenant jusqu'à deux fois plus de temps que de lancer une démo?

<!-- en PDF p.23 -->

A1.3:La priorité du bus de RGA dans la plate-forme RK actuelle est la plus faible. Lorsque les ressources de bande passante sont serrées, par exemple, dans le scénario multiplex de l'ISP, RGA ne peut pas lire et écrire les données en DDR en temps opportun en raison de la pénurie de ressources de bande passante, ce qui entraîne un retard important et une détérioration des performances de RGA.

<!-- en PDF p.23 -->

Q1.4:L'efficacité de RGA ne peut pas répondre aux besoins de nos produits. Y a-t-il un moyen de l'améliorer ? A1.4:La fréquence RGA du micrologiciel d'usine de certains jetons (Avant 2021) n'est pas la plus haute fréquence. Par exemple, la fréquence des puces RGA comme 3399 et 1126 peut atteindre 400M. La fréquence RGA peut être améliorée de deux façons : Réglé par commande (modifiée temporairement, fréquence rétablie au redémarrage du dispositif)

<!-- en PDF p.23 -->

```text
cat /sys/kernel/debug/clk/clk_summary | grep rga                //Query rga frequency.
```

<!-- en PDF p.23 -->

Modifier la fréquence RGA

<!-- en PDF p.23 -->

```text
echo 400000000 > /sys/kernel/debug/clk/aclk_rga/clk_rate        //Modify 400000000 to the needed frequency.
```

<!-- en PDF p.23 -->

Modifier dts pour modifier la fréquence RGA(La fréquence est toujours réglée après le redémarrage) L'exemple suivant montre comment changer de fréquence RGA dans dts de RK3288. Les utilisateurs peuvent changer de fréquence RGA dans les dts correspondants d'autres plateformes.

<!-- en PDF p.23 -->

```text
diff --git a/arch/arm/boot/dts/rk3288-android.dtsi b/arch/arm/boot/dts/rk3288-android.dtsi
index 02938b0..10a1dc4 100644
--- a/arch/arm/boot/dts/rk3288-android.dtsi
+++ b/arch/arm/boot/dts/rk3288-android.dtsi
@@ -450,6 +450,8 @@
        compatible = "rockchip,rga2";
        clocks = <&cru ACLK_RGA>, <&cru HCLK_RGA>, <&cru SCLK_RGA>;
        clock-names = "aclk_rga", "hclk_rga", "clk_rga";
+       assigned-clocks = <&cru ACLK_RGA>, <&cru SCLK_RGA>;
+       assigned-clock-rates = <300000000>, <300000000>;
        dma-coherent;
 };
```

<!-- en PDF p.23 -->

Q1.5:Est-ce que le support RGA interroge l'utilisation du matériel RGA actuel (charger) par des commandes ou des interfaces? A1.5:RGA multicore Device Driver prend en charge la charge matérielle, pour plus de détails, veuillez consulter les instructions de débogage——Node de débogage du pilote——fonction de débogage du noeud——Requête de chargement

<!-- en PDF p.23 -->

Q1.6:Pourquoi les appels RGA en mode asynchrone sont-ils plus lents que ceux en mode synchrone dans certains scénarios?

<!-- en PDF p.24 -->

A1.6:RGA Device Driver, RGA2 Device Driver Puisque l'identificateur du mode asynchrone de librga est un nœud de périphérique ouvert, et qu'un processus de librga en mode monoton n'ouvrira qu'un fd, imsync() attend que tous les modes asynchrones du processus ne reviennent pas jusqu'à ce que terminé. Le pilote de périphérique multicore RGA introduit un mécanisme de clôture, donc il est pour le traitement en temps réel d'une seule requête, et il n'y aura pas de tel problème.

<!-- en PDF p.24 -->

Q1.7:Le temps qui cohabite avec l'utilisation d'adresse virtuelle pour appeler RGA pour la copie est plus élevé que le simple fait de pouvoir l'optimiser? A1.7:En général, nous ne recommandons pas d'utiliser des adresses virtuelles pour appeler RGA, car l'efficacité de l'utilisation d'une adresse virtuelle pour appeler RGA dans un scénario avec une charge CPU élevée sera grandement réduite. C'est parce que la partie de l'adresse virtuelle à la table de page d'adresse physique du pilote RGA est calculée par le processeur, et l'adresse virtuelle elle-même est convertie en une adresse physique. Le processus de la table de page d'adresse elle-même est très long; en outre, l'adresse virtuelle n'a généralement pas de cache de synchronisation d'interface en mode utilisateur, de sorte que le pilote force l'adresse virtuelle à synchroniser le cache chaque image. Il est donc généralement recommandé d'appeler librga à l'aide d'une adresse physique ou dma_fd.

<!-- en PDF p.24 -->

Q1.8: Pourquoi y a-t-il une charge CPU élevée en appelant RGA? A1.8: En plus de la charge CPU nécessaire de base lors de l'appel RGA, les situations suivantes peuvent causer une charge CPU élevée supplémentaire:

<!-- en PDF p.24 -->

1. Lors de l'appel RGA à l'aide d'adresses virtuelles, l'adresse virtuelle elle-même est l'adresse d'accès du processeur, qui doit être convertie en une table d'adresses physiques discrètes reconnaissables au matériel par le biais de la table de mappage du process actuel par requête et calcul CPU. Par conséquent, une charge CPU supplémentaire sera introduite. Il n'est généralement pas recommandé d'appeler RGA en utilisant des adresses virtuelles dans les scénarios de produits réels, et il est recommandé d'utiliser dma-buf fd pour appeler RGA, à moins que la logique d'affaires n'existe que dans des adresses virtuelles et ne se soucie pas de cette partie de charge CPU.

<!-- en PDF p.24 -->

2. Lorsque l'adresse virtuelle utilisée est cachetable, le pilote RGA forcera la synchronisation des données cache avant et après l'accès à la mémoire matérielle en raison du cache activé, ce qui augmentera la charge CPU de cache et de mémoire synchronisée. Comme les allocataires d'adresses virtuelles communes ne sont pas conçus pour un autre accès matériel et qu'il existe une interface pour synchroniser le cache, il est nécessaire que le pilote force la synchronisation du cache pour les adresses virtuelles.

<!-- en PDF p.24 -->

3. Lors de l'appel à RGA en utilisant un dma-buf fd, certains allocateurs par défaut attribuent des tampons cacheables, et la gestion du dma-buf du noyau impose la synchronisation du cache, ce qui peut entraîner une charge CPU importante à chaque fois que RGA est appelé. Ceci est dû à la charge CPU introduite par le cache et la synchronisation de mémoire. Dans ce cas, il est recommandé d'attribuer un dma-buf avec cache désactivé.

<!-- en PDF p.24 -->

Q1.9: En transportant 8G DDR, pourquoi l'efficacité RGA est-elle pire que 4G? A1.9:Depuis le RGA1/RGA2 MMU actuel ne prend en charge qu'un maximum de 32 bits d'adresse physique, donc, avec des dispositifs équipés de DDR de 4G ou plus, lorsqu'un tampon avec une mémoire supérieure à 4G est passé à RGA, le pilote RGA copie les données de la mémoire avec la plus haute adresse à la mémoire réservée par swiotlb via l'interface DMA et renvoie l'adresse correspondante pour RGA à lire et écrire. Une fois le travail terminé, le résultat est copié à l'adresse cible précédente élevée par dma, de sorte que l'implication du CPU a été augmentée, ce qui a entraîné une augmentation grave du temps de travail de la librga. Si seulement RGA2/RGA1 est configuré et configuré.

<!-- en PDF p.25 -->

le DDR du périphérique est supérieur à 4 GB, il vous est conseillé d'utiliser moins de mémoire 4 GB lors de l'appel RGA pour assurer l'efficacité de RGA. Dans le pilote de périphérique multicore RGA, le mécanisme swiotlb sera désactivé pour la mémoire restreinte d'accès, et l'appelant sera avisé directement de demander un rappel raisonnable de la mémoire en affichant la défaillance de l'appel pour assurer l'efficacité de RGA. Habituellement accompagné des journaux suivants: HAL Log:

<!-- en PDF p.25 -->

```text
RgaBlit(1483) RGA_BLIT fail: Invalid argument
Failed to call RockChipRga interface, please use 'dmesg' command to view driver error log.
```

<!-- en PDF p.25 -->

Journal de correspondance matérielle :

<!-- en PDF p.25 -->

```text
rga_policy: invalid function policy                         //Indicates that there are invalid parameters, which means that no hardware can access the memory configured by the current request.
rga_job: job assign failed                                  //Failed to match hardware core
rga_job: failed to get scheduler, rga_job_commit(403)
rga_job: (pid:3524) job clean use time = 19
rga_job: request[282567] task[0] job_commit failed.
rga_job: rga request commit failed!
rga: request[282567] submit failed!
```

<!-- en PDF p.25 -->

Journal de marche du pilote :

<!-- en PDF p.25 -->

```text
rga_policy: start policy on core = 4
[82116.782252] rga_policy: RGA2 only support under 4G memory!
                                                            //Indicates that the currently equipped RGA2 core only supports memory within 4G. [82116.782256] rga_policy: optional_cores = 0 [82116.782258] rga_policy: invalid function policy [82116.782260] rga_policy: assign core: -1 [82116.782262] rga_job: job assign failed
```

<!-- en PDF p.25 -->

Par conséquent, pour ce scénario, il est recommandé de demander la mémoire dans 4G pour appeler librga. La façon courante d'attribuer la mémoire 4G peut être vue dans le code d'exemple suivant : &lt;librga_souce_path&gt;/samples/allocator_demo/src/rga_allocator_dma32_demo.cpp &lt;librga_souce_path&gt;/samples/allocator_demo/src/rga_allocator_graphicbuffer_demo.cpp

<!-- en PDF p.25 -->

Q1.10 : Pourquoi l'API prend-elle trop de temps que le temps matériel imprimé dans le journal ? Q1.10.1 : Par le journal de fonctionnement « TIME », on constate que le tampon map/unmap prend trop de temps. Q1.10.2 : Une comparaison des horodatages du log du noyau révèle un écart important entre les horodatages du log « MSG » et le log « REG ». Q1.10.3 : La même configuration de paramètre, mais en utilisant différents allocateurs de mémoire, ne fait qu'entraîner une grande différence dans le temps de fonctionnement.

<!-- en PDF p.26 -->

A1.10: Les raisons de l'exception longue ici sont toutes causées par le comportement de mappage de mémoire (map/unmap) du tampon externe. Tous les tampons externes doivent être mapisés et reliés au pilote RGA pour s'assurer que le matériel peut éventuellement accéder au tampon spécifié. Les différences dans les implémentations sous-jacentes correspondant aux différents alcoators peuvent conduire à des consommations de temps différentes lorsque le pilote map et lie la mémoire, ce qui donne comme si les consommations de temps de l'API seraient beaucoup plus grandes que les consommations de temps matériel. Les allocateurs dma-buf courants avec une consommation de temps supplémentaire élevée sont ION, V4L2, etc. Habituellement, ces différences sont liées à la synchronisation du cache, et ce type de problème peut être confirmé en comparant la consommation de temps de l'utilisation de différents allocataires. Ce type de problème peut généralement être optimisé de la manière suivante:

<!-- en PDF p.26 -->

1. Vous pouvez choisir un alcoator de mémoire qui est relativement plus raisonnable en termes de consommation de temps pour le processus de carte/décarte. Les plus courantes sont dma_heap, DRM et l'allocateur de mémoire d'emballage correspondant. Le code suivant est un exemple de code pour appeler RGA en utilisant la mémoire attribuée par ces allocataires de mémoire : &lt;librga_souce_path&gt;/samples/allocator_demo/src/rga_allocator_dma_demo.cpp &lt;librga_souce_path&gt;XZ/samples/allocator_demo/src/rga_allocator_drm_demo.cpp

<!-- en PDF p.26 -->

2. Le scénario d'appel correspondant à ce problème est d'encapsuler rga_buffer_t via wrapbuffer_fd() ou utiliser importbuffer_fd pour exécuter seulement un cadre et ensuite immédiatement releasebuffer_handle. Ceci est normal pour les tests ou scénarios temporaires où le tampon change chaque cadre, mais il lui-même Dans les produits réels, la réaffectation répétée du tampon a une mauvaise performance et est déraisonnable. Il est recommandé d'optimiser le processus tampon dans son ensemble. En général, nous recommandons que le processus global soit conçu de la manière suivante :

<!-- en PDF p.26 -->

1. Construire buffer_pool et allouer des tampons à utiliser comme tampons de rotation. La taille de est configurée selon le scénario réel.

<!-- en PDF p.26 -->

2. Importer ce tampon dans RGA via importbuffer_fd() et obtenir le buffer_handle de RGA.

<!-- en PDF p.26 -->

3. Utilisez la rotation buffer_handle pour appeler RGA pour effectuer des opérations d'image, et tourner et boucler à plusieurs reprises.

<!-- en PDF p.26 -->

4. Lorsque le tampon de cette buffer_pool n'est plus nécessaire, appelez releasebuffer_handle() pour publier la référence de cette partie du tampon dans RGA afin de s'assurer que le tampon peut être libéré et détruit par la suite.

<!-- en PDF p.26 -->

5. Relâchez les tampons inutiles dans buffer_pool. Selon la conception du processus ci-dessus, même si le comportement map/unmap de l'allocataire cause une perte de temps anormale, il sera convergé vers l'appel de importbuffer_fd()/releasebuffer_handle(), et l'appel n'aura plus d'impact sur chaque cadre de l'exécution réelle. C'est une bonne façon d'éviter les différences de performance en raison des différences dans l'implémentation de l'allocateur mémoire.

<!-- en PDF p.26 -->

3. Pour les scénarios où l'allocateur de mémoire et le processus d'affaires ne peuvent pas être modifiés, l'optimisation longue ne peut être faite qu'en modifiant le processus map/unmap de l'allocateur de mémoire utilisé. C'est un comportement très dangereux, et vous devez vous assurer que vous êtes conscient de toute utilisation de la mémoire. Après avoir appliqué le comportement du module allocator, soumettez-le à redmine pour consulter le responsable de l'allocator de mémoire correspondant pour le support technique.

<!-- en PDF p.26 -->

Q1.11: Pourquoi le importbuffer_fd()/importbuffer_virtualaddr() appelle-t-il le temps? Pourquoi devons-nous appeler cette API?

<!-- en PDF p.27 -->

A1.11: L'utilisation et les instructions connexes de cette interface peuvent être consultées dans le chapitre "Aperçu" de "Rockchip_Developer_Guide_RGA_EN" dans le dossier docs du répertoire de code source - "Image Buffer Preprocessing" pour les instructions d'utilisation. La fonction de importbuffer_xx() est d'importer le tampon externe dans le pilote RGA, de sorte que chaque appel RGA subséquent puisse accéder rapidement au tampon via buffer_handle. Importer un tampon externe est une opération qui prend du temps. Il est nécessaire de cartographier le tampon externe vers le pilote RGA et de sauvegarder l'adresse physique et les informations du tampon correspondantes. C'est un comportement indispensable pour appeler RGA.

<!-- en PDF p.27 -->

Q1.12: Est-ce que RGA soutient les opérations parallèles? Pourquoi la consommation de temps des cadres individuels augmente-t-elle ou double-t-elle lorsque vous appelez RGA à partir de plusieurs fils ? A1.12: L'API RGA peut prendre en charge les appels parallèles par plusieurs threads/processus, mais si les opérations d'image peuvent être exécutées en parallèle sur le matériel réel dépend du nombre de cœurs RGA actuellement utilisés sur la puce. Autrement dit, le nombre de cœurs installés est le nombre maximum de tâches parallèles supportées. Les tâches qui dépassent le nombre de cœurs entrent dans l'état d'attente jusqu'à ce qu'un noyau entre dans l'état de ralenti. Par conséquent, lorsque le nombre d'appels parallèles dépasse le nombre maximum d'appels parallèles supportés par le matériel, certains appels d'images augmenteront le temps passé à attendre que le matériel devienne inactif. Plus précisément, vous pouvez obtenir le nombre de cœurs et de fonctions supportées de la puce actuelle via les nœuds de débogage suivants (pour des instructions spécifiques, veuillez consulter la section « Demande d'information sur les logiciels » dans la section « Déboguer le noeud »):

<!-- en PDF p.27 -->

```text
/# cat hardware
```

<!-- en PDF p.27 -->

### 4.2 Fonctions de conseil {#42-functions-consulting}

<!-- en PDF p.27 -->

Q2.1:Comment puis-je savoir quelle version de RGA est disponible sur ma plate-forme de puces actuelle et quelles fonctions sont disponibles? A2.1:Voir -Rockchip_Developer_Guide_RGA_EN-Aperçu pour la version de RGA et les informations de support. Différents systèmes ont différents chemins de code source. librga répertoire de codes source chemins dans différents SDKS sont les suivants: Android 7.0 et au-dessus SDK: hardware/rockchip/librga Android 7.0 et au-dessous SDK: hardware/rk29/librga Linux SDK: external/linux-rga

<!-- en PDF p.27 -->

Q2.2:Comment appeler RGA pour accélérer le matériel? Peut-il y avoir une démo pour référence?

<!-- en PDF p.28 -->

A2.2:1). Pour l'interface d'appel API, voir -Rockchip_Developer_Guide_RGA_EN - API.

<!-- en PDF p.28 -->

2. La démo est située dans l'échantillon/rga_im2d_demo. La démo implémente la plupart des API RGA en interne et implémente les fonctions correspondantes RGA par commande. Il peut également être utilisé comme outil pour vérifier si RGA fonctionne correctement dans certains scénarios. Il est recommandé que les développeurs qui apprennent sur RGA pour la première fois lancent la démo et obtiennent les résultats pour comprendre les fonctions réelles de RGA, modifier les paramètres dans la démo pour mettre en œuvre les fonctions correspondantes selon leurs propres besoins, et finalement essayer d'appeler l'API RGA dans leurs propres projets.

<!-- en PDF p.28 -->

3. Les codes d'échantillons communs pour les applications communes sont dans le répertoire des échantillons: ─ ─ allocator_demo:Code d'échantillons relatif à l'allocateur mémoire

<!-- en PDF p.28 -->

Ô --- --- alpha_demo: mélange d'alpha, code d'échantillon associé à la superposition

<!-- en PDF p.28 -->

tÃ©lÃ©moine de type async_demo:Code d'Ã©chantillon en mode asynchrone

<!-- en PDF p.28 -->

Ô --- --- config_demo: Code d'échantillon lié à la configuration globale

<!-- en PDF p.28 -->

Ô --- --- copy_demo: Gestion de l'image, copie du code d'exemple

<!-- en PDF p.28 -->

Ô --- --- crop_demo: code d'échantillon associé à la culture et à l'épissage d'images

<!-- en PDF p.28 -->

¬ --- cvtcolor_demo: conversion de format image, code d'exemple de conversion d'espace de couleur

<!-- en PDF p.28 -->

fill_demo: code d'échantillon associé au remplissage de l'image

<!-- en PDF p.28 -->

Code d'échantillon associé à la mosaïque mosaic_demo

<!-- en PDF p.28 -->

Code d'échantillon associé à padding_demo:padding

<!-- en PDF p.28 -->

tÃ©lÃ© – --- resize_demo: code d'échantillon apparentÃ© redimensionner l'image

<!-- en PDF p.28 -->

Code d'échantillon associé à rop_demo:ROP

<!-- en PDF p.28 -->

---- transform_demo:Code d'échantillon lié au processus d'image

<!-- en PDF p.28 -->

Q2.3:Informations de support de RGA? Q2.3.1:Quel format est supporté par RGA? A2.3.1:Pour des informations détaillées sur le support, voir -Rockchip_Developer_Guide_RGA_EN. - Aperçu - Format d'image Prise en charge pour vérifier les informations de support de format de RGA pour la version de puce correspondante. Les utilisateurs peuvent également appeler requêtestring(RGA_INPUT_FORMAT \-RGA_OUTPUT_FORMAT); pour interroger les formats d'entrée et de sortie pris en charge du matériel actuel. Q2.3.2:Quel rapport de mise à l'échelle est supporté par RGA?

<!-- en PDF p.29 -->

A2.3.2:Pour des informations détaillées sur le support, voir -Rockchip_Developer_Guide_RGA_EN. - Aperçu - Indice de conception du rapport d'échelle pour les requêtes supporté par RGA pour la version correspondante de puce.Les utilisateurs peuvent également appeler requêtestring(RGA_SCALE_LIMIT); pour requêter le rapport d'échelle supporté par le matériel actuel. Q2.3.3:Quelle est la résolution max supportée par RGA? A2.3.3:Pour des informations détaillées sur le support, voir -Rockchip_Developer_Guide_RGA_EN. - Aperçu - Index de conception pour requêter la résolution d'entrée et de sortie maximale prise en charge par RGA pour la version de puce correspondante. Les utilisateurs peuvent également appeler requêtestring(RGA_MAX_INPUT \-RGA_MAX_OUTPUT); pour requêter la résolution d'entrée/sortie maximale prise en charge par le matériel actuel. A2.3:En général, si vous avez des questions sur le support RGA, veuillez consulter -Rockchip_Developer_Guide_RGA_EN.

<!-- en PDF p.29 -->

Q2.4:Comment la nouvelle version de librga diffère-t-elle de l'ancienne et comment le dire? A2.4:Parmi tous les SDKs libérés de la plate-forme RK actuelle, l'ancienne version de librga qui ne peut pas obtenir le numéro de version est principalement distribuée, et la nouvelle version de librga qui supporte la requête du numéro de version. Le support et la maintenance de la version sans librga ont été arrêtés. La caractéristique principale est que le SDK sorti avant novembre 2020 est chargé avec l'ancienne version librga. Certaines plateformes de puces, comme RK3399 Linux SDK sorti avant juin 2021 (V2.5 et moins), sont également avec l'ancienne version librga. Cette version de librga ne peut pas parfaitement s'adapter aux nouveaux pilotes et peut avoir des écarts de couleur, un format anormal et d'autres problèmes, il n'est donc pas recommandé de l'utiliser ensemble. Lorsque vous utilisez un nouveau noyau, il est recommandé aux utilisateurs de mettre à jour la nouvelle version librga et lorsque vous utilisez une version plus récente librga , le noyau doit être mis à jour pour correspondre. La version de requête de support de librga est actuellement la version principale de support et de maintenance, la principale fonctionnalité est d'ajouter le répertoire im2d_api sous le répertoire source. Cette version s'intègre à l'ancienne version librga et introduit une API IM2D simple et facile à utiliser, également appelée IM2D librga. La nouvelle version librga prend en charge non seulement la nouvelle API IM2D, mais aussi RockchipRga et C_XXX interfaces de la version précédente. Pour plus de détails sur l'API, voir -Rockchip_Developer_Guide_RGA_EN. Cette version ajoute le numéro de version de gestion du logiciel, qui peut être interrogé par requêtestring(RGA_VERSION);. En général, pour les informations de support de librga de l'ancienne et nouvelle version, il est recommandé de mettre à jour le SDK global pour éviter les problèmes de dépendance. Il est fortement déconseillé d'utiliser la nouvelle version librga avec l'ancien pilote ou l'ancienne version librga avec le nouveau noyau. Cela peut causer des erreurs évidentes dans certains scénarios.

<!-- en PDF p.29 -->

Q2.5:Le RGA a-t-il des exigences d'alignement? A2.5:Les différents formats ont des exigences d'alignement différentes, le matériel RGA lui-même récupère les données de chaque ligne de l'image de manière alignée par mot, soit 4 octets/32 bits. Par exemple, le format RGBA lui-même a une taille de stockage unique de 32 bits (4 × 8bit), donc il n'y a pas d'exigence d'alignement. La taille de stockage du format RGB565 est de 16 bits (5bit + 6bit + 5bit), donc il faut 2 alignement; la taille de stockage du format RGB888 est de 24 bits (3 × 8bit), donc le format a besoin de 4 alignement pour répondre à l'exigence de récupération 32bit du matériel RGA; le stockage au format YUV est relativement spécial, sa propre exigence d'alignement nécessite 2 alignement, la taille de stockage du canal Y est de 8bit, donc le format YUV a besoin de 4 alignement pour satisfaire à l'exigence de récupération 32bit du matériel RGA. canal UV selon 420/422 pour déterminer la taille de stockage de chaque quatre pixels, de sorte que le canal Y au format YUV a besoin de 4 alignements pour répondre aux exigences de récupération du matériel RGA, puis le format YUV a besoin de 4 alignements; d'autres exigences non mentionnées d'alignement de format sont similaires en principe.

<!-- en PDF p.30 -->

La question se réfère aux exigences d'alignement de la largeur de la marche, la largeur et la hauteur réelles du format YUV lui-même, décalé en raison des caractéristiques du format lui-même est également nécessaire 2 alignement. Voir le -Rockchip_Developer_Guide_RGA_EN , "Aperçu" - "Instructions d'alignement du format d'image" pour des restrictions spécifiques d'alignement.

<!-- en PDF p.30 -->

Q2.6:La prise en charge RGA peut-elle dessiner plusieurs rectangulaires à la fois ou effectuer plusieurs opérations? Comment fonctionne RGA? A2.6:RGA ne peut fonctionner que séquentiellement sur le matériel, c'est-à-dire une fin de tâche configurée et la prochaine configuration commence. Par conséquent, au lieu de dessiner plusieurs rectangulaires à la fois, le mode asynchrone peut être utilisé pour configurer le travail de RGA au pilote sous-jacent. RGA stockera le travail dans une file d'attente de travail gérée par le pilote et les terminera en séquence. Lorsque la couche supérieure doit traiter le tampon, il appelle imsync() pour déterminer si le matériel RGA a terminé son travail.

<!-- en PDF p.30 -->

*Q2.7:Est-ce que la fonction de remplissage du format YUV de support RGA? A2.7:Les versions d'older librga ne supportent pas le format YUV. Seules les versions plus récentes librga supportent ce format. S'il n'y a pas de soumission, essayez de mettre à jour le SDK vers la dernière version.

<!-- en PDF p.30 -->

```text
commit 8c526a6bb9d0e43b293b885245bb53a3fa8ed7f9
Author: Yu Qiaowei <cerf.yu@rock-chips.com>
Date:   Wed Dec 23 10:57:28 2020 +0800

    Color fill supports YUV format as input source.

    Signed-off-by: Yu Qiaowei <cerf.yu@rock-chips.com>
    Change-Id: I0073c31d770da513f81b9b64e4c27fee2650f30b
```

<!-- en PDF p.30 -->

Cette fonction est la même que l'API de remplissage de couleur RGB, qui remplit la couleur en configurant la valeur RGB de la couleur, sauf que la sortie peut être réglée au format YUV.

<!-- en PDF p.30 -->

Q2.8:Est-ce que RGA prend en charge le format YUYV? A2.8:Version longue librga (librga dans le SDK publié avant octobre 2020) ne supporte pas le format YUYV, seulement les versions plus récentes librga (avec **im2d_API** dans le répertoire source) avec la soumission suivante supportent ce format. S'il n'y a pas de soumission, veuillez essayer de mettre à jour le SDK à la dernière version.

<!-- en PDF p.30 -->

```text
commit db278db815d147c0ff7a80faae0ea795ceffd341
Author: Yu Qiaowei <cerf.yu@rock-chips.com>
Date:   Tue Nov 24 19:50:17 2020 +0800

    Add support for Y4/YUV400/YUYV in imcheck().

    Signed-off-by: Yu Qiaowei <cerf.yu@rock-chips.com>
    Change-Id: I3cfea7c8bb331b65b5bc741956da47924eeda6e1
```

<!-- en PDF p.31 -->

Q2.9:Est-ce que RGA prend en charge l'échelle d'entrée et de sortie à échelle grise? A2.9:La version librga (librga dans le SDK publié avant octobre 2020) ne supporte pas ce format, seule la version 1.2.2 plus récente de librga (avec **im2d_API** dans le répertoire source) prend en charge l'entrée à échelle grise. Si la version librga est inférieure à celle-ci, veuillez essayer de mettre à jour SDK à la dernière version. Puisque le matériel RGA lui-même ne supporte pas le format à échelle grise, le format à échelle grise utilisé ici est RK_FORMAT_Y400, qui est représenté comme format YUV sans canal UV. YUV avec seulement un canal Y est à échelle grise de 256 ordres. Comme il est au format YUV, nous devons prêter attention au problème de la gamme de couleurs ici. Lors de la conversion du CSC en format YUV en librga, la plage limite est BT.601, et le canal Y de la plage limite n'est pas 0~255, ce qui implique la conversion du CSC (RGB en YUV) Lorsque la sortie est en format Y400, vous devez faire attention à configurer le drapeau de la gamme complète lors de la conversion de l'espace de la gamme de couleurs.

<!-- en PDF p.31 -->

Q2.10:Pourquoi le code ROP de RK3399 fonctionne-t-il sur RV1126 sans résultats correspondants? A2.10:Bien que RGA sur RK3399 et RV1126 soit RGA2-ENHANCE, leurs sous-versions sont différentes, et la fonction ROP a été coupée de RV1126. Pour les informations détaillées sur la prise en charge des fonctions, voir -Rockchip_Developer_Guide_RGA_EN- , ou appeler requêtestring(RGA_FEATURE); pour les fonctions de prise en charge des requêtes.

<!-- en PDF p.31 -->

Q2.11:Quelle est la raison de la différence de couleur grave (trop rose ou trop vert) dans la conversion des formats RGB et YUV, alors que d'autres fonctions de RGA sont normales. Attentes :

<!-- en PDF p.31 -->

![Figure PDF originale en anglais — p.31](/docs/rockchip-rga-faq/assets/en-p031-figure-01.webp)

* Figure PDF originale anglaise — p.31*

<!-- en PDF p.31 -->

Résultat effectif :

<!-- en PDF p.32 -->

![Figure PDF originale en anglais — p.32](/docs/rockchip-rga-faq/assets/en-p032-figure-01.webp)

* Figure PDF originale anglaise — p.32*

<!-- en PDF p.32 -->

A2.11:Cela est généralement causé par un décalage entre librga et noyau. Pour une description détaillée de la version, voir A2.4. Le problème se produit généralement après que librga disponible sur Github est utilisé dans SDK publié avant Novembre

<!-- en PDF p.32 -->

2020. Librga sur Github est de nouvelle version, qui ne correspond pas à l'ancienne version du pilote RGA. Ici, certaines configurations sur l'espace de couleur ont été modifiées, ce qui provoque l'écart de couleur évident. Il y a deux solutions à ce problème : l'une est de mettre à jour le pilote SDK ou RGA et de garder librga en correspondance avec le pilote; l'autre est d'utiliser la librga fournie avec SDK si les fonctions disponibles uniquement dans la nouvelle version librga ne sont pas nécessaires.

<!-- en PDF p.32 -->

Q2.12:Comment RGA implémente-t-il le sous-titre de superposition OSD? Attentes :

<!-- en PDF p.33 -->

![Figure PDF originale en anglais — p.33](/docs/rockchip-rga-faq/assets/en-p033-figure-01.webp)

* Figure PDF originale en anglais — p.33*

<!-- en PDF p.33 -->

A2.12:Si la sortie est au format RGB, imblend() peut être utilisé pour implémenter cela, habituellement sélectionner src mode over, et l'image du canal src est recouverte sur l'image du canal dst. Si la sortie est en format YUV, ** imcomposite ()** peut être utilisé pour implémenter ceci, habituellement sélectionner dst sur le mode, l'image de canal src1 est recouverte sur l'image de canal src, puis sortie sur le canal dst. Le principe de mélange de cette fonction est le modèle de mélange Porter-Duff. Pour plus de détails, voir -Rockchip_Developer_Guide_RGA_EN - API - Image Blending. La raison pour laquelle RGA nécessite différentes configurations pour différents formats de sortie est que RGA2 a trois canaux d'image: src, src1/pat et dst, dans lequel src canal prend en charge la conversion YUV2RGB, src1/pat et dst canal ne prend en charge que la conversion RGB2YUV. Le mélange à l'intérieur de RGA doit être effectué en format RGB. Par conséquent, afin de s'assurer que les images RGB sont recouvertes d'images YUV, src doit être utilisé comme image de fond YUV. Src1 est utilisé comme image de premier plan RGB, et l'image RGB mélangée est finalement convertie en sortie au format YUV par canal dst. Peut voir le code de l'échantillon: &lt;librga_souce_path&gt;/samples/alpha_demo/src/rga_alpha_osd_demo.cpp** &lt;librga_souce_path&gt;/samples/alpha_demo/src/rga_alpha_yuv_demo.cpp**

<!-- en PDF p.33 -->

Q2.13:Pourquoi la luminosité ou la différence numérique existe lorsque RGA est appelé à mettre en œuvre la conversion de format YUV et RGB? A2.13:Les raisons peuvent être divisées en deux catégories:

<!-- en PDF p.33 -->

1. Lorsque la configuration d'interconversion YUV et RGB est la même, certaines valeurs de pixel seront légèrement différentes (habituellement 1), ce qui est dû à la différence de précision de la formule lorsque le matériel RGA implémente la fonction CSC. La précision décimale de la formule CSC de RGA1 et RGA2 est de 8bit, et celle de RGA3 est de 10bit. Dans ce cas, la précision de certains calculs aura une erreur ±1 lorsque les résultats seront arrondis.

<!-- en PDF p.34 -->

2. Lorsque les modes CSC configurés pour la conversion RGB2YUV et YUV2RGB sont différents, les modes CSC par défaut de RGB2YUV et YUV2RGB dans la nouvelle version librga sont BT.601-limite _range. Lorsque la variable correspondante color_space_mode est mal configurée, les différentes configurations de l'espace de couleur entraîneront de grands changements dans l'interconversion. Dans l'ancienne version librga, RGB2YUV est BT.601- full_range par défaut, et YUV2RGB est BT.709-limit_range par défaut. En raison de la configuration différente de l'espace de couleur des deux types de conversions, il y a de grands changements dans l'interconversion.

<!-- en PDF p.34 -->

Q2.14:Comment configurer l'espace de couleur pour la conversion de format dans librga? A2.14:Les deux versions de la prise en charge de librga configurent l'espace de couleur pour la conversion de format.

<!-- en PDF p.34 -->

1). Dans la nouvelle version librga, voir le -Rockchip_Developer_Guide_RGA_EN - API - Image Format Conversion, et se concentrer sur la configuration du paramètre mode.

<!-- en PDF p.34 -->

2. Dans l'ancienne version librga, vous devez modifier le code source de librga, c'est-à-dire la valeur yuvToRgbMode dans Normal/NormaRga.cpp, les paramètres correspondants sont les suivants :

<!-- en PDF p.34 -->

| Conversion des formats | Espace de couleur | Paramètres |
| --- | --- | --- |
| YUV2RGB | BT.601-limit_range | yuvToRgbMode = 0x1 &lt;&lt; 0; |
| YUV2RGB | BT.601-full_range | yuvToRgbMode = 0x2 &lt;&lt; 0; |
| YUV2RGB | BT.709-limit_range | yuvToRgbMode = 0x3 &lt;&lt; 0; |
| RGB2YUV | BT.601-limit_range | yuvToRgbMode = 0x2 &lt;&lt; 4; |
| RGB2YUV | BT.601-full_range | yuvToRgbMode = 0x1 &lt;&lt; 4; |
| RGB2YUV | BT.709-limit_range | yuvToRgbMode = 0x3 &lt;&lt; 4; |

<!-- en PDF p.34 -->

Q2.15:Pourquoi appeler RGA pour effectuer la superposition alpha n'a pas d'effet? A2.15:Vérifiez si la valeur alpha des deux images d'entrée est 0xFF. Lorsque la valeur alpha de l'image de premier plan dans la superposition est 0xFF, le résultat est que l'image de premier plan écrase directement l'image de fond. Le résultat semble qu'il n'y a aucun effet, mais en fait c'est un résultat correct.

<!-- en PDF p.34 -->

Q2.16:Appelez RGA pour effectuer la superposition alpha. La valeur alpha de l'image de premier plan est 0x0. Pourquoi le résultat n'est-il pas complètement transparent? Image de premier plan:(Noir et blanc et puce de roche alpha est 0x00)

<!-- en PDF p.35 -->

![Figure PDF originale en anglais — p.35](/docs/rockchip-rga-faq/assets/en-p035-figure-01.webp)

* Figure PDF originale anglaise — p.35*

<!-- en PDF p.35 -->

Attentes :

<!-- en PDF p.35 -->

![Figure PDF originale en anglais — p.35](/docs/rockchip-rga-faq/assets/en-p035-figure-02.webp)

* Figure PDF originale anglaise — p.35*

<!-- en PDF p.35 -->

Résultats réels :

<!-- en PDF p.36 -->

![Figure PDF originale en anglais — p.36](/docs/rockchip-rga-faq/assets/en-p036-figure-01.webp)

* Figure PDF originale anglaise — p.36*

<!-- en PDF p.36 -->

A2.16:En mode de configuration normale, la valeur de couleur par défaut a été pré-multipliée par la valeur alpha correspondante, alors que la valeur de couleur de l'image lue directement n'a pas été pré-multipliée par la valeur alpha, nous devons donc ajouter un bit de drapeau supplémentaire lors de l'appel à imblend pour indiquer que la valeur de couleur de l'image traitée n'a pas besoin d'être pré-multipliée par la valeur alpha. Pour les détails de la méthode d'appel, voir -Rockchip_Developer_Guide_RGA_EN - API - Image Blending.

<!-- en PDF p.36 -->

Q2.17:L'API IM2D peut-elle implémenter plusieurs fonctions dans un appel RGA? A2.17:Oui, veuillez consulter -Rockchip_Developer_Guide_RGA_EN- API - Processus image, et se référer à l'implémentation d'autres API IM2D pour comprendre l'utilisation d'improcess().

<!-- en PDF p.36 -->

Q2.18:Lorsque RGA est appelé pour effectuer la rotation d'image, l'image de sortie est étirée? Attentes :

<!-- en PDF p.37 -->

![Figure PDF originale en anglais — p.37](/docs/rockchip-rga-faq/assets/en-p037-figure-01.webp)

* Figure PDF originale anglaise — p.37*

<!-- en PDF p.37 -->

Résultat réel :

<!-- en PDF p.38 -->

![Figure PDF originale en anglais — p.38](/docs/rockchip-rga-faq/assets/en-p038-figure-01.webp)

* Figure PDF originale anglaise — p.38*

<!-- en PDF p.38 -->

A2.18:Lorsque vous faites tourner 90° ou 270°, si les utilisateurs ne veulent pas que RGA effectue une mise à l'échelle, les utilisateurs doivent échanger la largeur et la hauteur de l'image. Sinon, le pilote RGA par défaut au comportement de rotation + mise à l'échelle, et le résultat est l'effet d'étirement.

<!-- en PDF p.38 -->

Q2.19:RGB888 résultats de l'échelle de sortie montrent que l'image est inclinée et a des lignes noires? Entrée(1920 × 1080):

<!-- en PDF p.38 -->

![Figure PDF originale en anglais — p.38](/docs/rockchip-rga-faq/assets/en-p038-figure-02.webp)

* Figure PDF originale anglaise — p.38*

<!-- en PDF p.38 -->

Produit(1282 × 720):

<!-- en PDF p.39 -->

![Figure PDF originale en anglais — p.39](/docs/rockchip-rga-faq/assets/en-p039-figure-01.webp)

* Figure PDF originale anglaise — p.39*

<!-- en PDF p.39 -->

A2.19:Ce problème est causé par l'exigence d'alignement, la largeur virtuelle du format RGB888 nécessite 4 alignements, veuillez vérifier les paramètres d'image configurés. Pour l'exigence d'alignement, voir Q2.5.

<!-- en PDF p.39 -->

Q2.20:Qu'est-ce qui cause l'erreur que dans certains processus système, la sortie de RGA est floue? A2.20:Usuellement l'exception RGA ne cause pas le phénomène de l'écran flou, lorsque ce problème se produit, les utilisateurs doivent comprendre si le problème est RGA. Dans certains processus système, les utilisateurs doivent confirmer si les données d'entrée RGA sont anormales, vous pouvez appeler fwrite() pour écrire des données de mémoire au fichier. avant d'appeler RGA, et vérifier si les données sources sont normales. Si vous n'êtes pas familier avec la façon d'écrire des fichiers, voyez la mise en œuvre de la fonction output_buf_data_to_file() dans le répertoire noyau/ rgautils.cpp.

<!-- en PDF p.39 -->

Q2.21:Des petites rayures noires ou vertes apparaissent après avoir appelé RGA pour traiter l'image. Quelle est la raison?

<!-- en PDF p.40 -->

![Figure PDF originale en anglais — p.40](/docs/rockchip-rga-faq/assets/en-p040-figure-01.webp)

* Figure PDF originale anglaise — p.40*

<!-- en PDF p.40 -->

A2.21:Cela est causé par le tampon permettant le cache lors de l'utilisation d'un appel qui n'est pas une adresse virtuelle, et le cache n'est pas synchronisé avant et après l'opération CPU. Si vous ne savez pas synchroniser le cache, vous pouvez vous référer à l'utilisation dans samples/allocator_demo/src/rga_allocator_dma_cache_demo.cpp.

<!-- en PDF p.40 -->

Q2.22: Qu'est-ce qui provoque des jitters d'écran lorsque l'on utilise la dimension RGA sur la même zone d'affichage sur RK3588? A2.22: En raison de la conception spéciale de RK3588, qui est équipé de deux types de cœurs RGA (un RGA2 et deux RGA3), il y a des différences dans le comportement d'échantillonnage de leurs algorithmes de mise à l'échelle, ce qui entraîne un déplacement global de l'image vers le haut gauche ou le bas droit. Dans les scénarios où la qualité de l'affichage est importante, il est recommandé de spécifier le noyau pour éviter les jitters causés par les différences algorithmiques. Vous pouvez consulter le code d'exemple suivant pour préciser le noyau : &lt;librga_souce_path&gt;/samples/config_demo/src/rga_config_single_core_demo.cpp &lt;librga_souce_path&gt;/samples/config_demo/src/rga_config_thread_core_demo.cpp

<!-- en PDF p.40 -->

### 4.3 Erreur HAL {#43-hal-error}

<!-- en PDF p.40 -->

#### 4.3.1 Erreur IM2D_API {#431-im2d_api-error}

<!-- en PDF p.40 -->

Q3.1.1: Comment traiter l'erreur d'imcheck()?

<!-- en PDF p.40 -->

```text
check error! Invalid parameters: dst, Error yuv not align to 2, rect[x,y,w,h] = [0, 0, 1281,
720], wstride = 1281, hstride = 720, format = 0xa00(nv12)
output support format : RGBA_8888 RGB_888 RGB_565 RGBA_4444 RGBA_5551 YUV420/YUV422
YUV420_10bit/YUV422_10bit YUYV420 YUYV422 YUV400/Y4
```

<!-- en PDF p.41 -->

A3.1.1:L'API imcheck() sert d'API de vérification pour appeler librga, qui détermine si les paramètres de la structure de données à passer à librga sont corrects, si la fonction est supportée, si les restrictions matérielles sont déclenchées, etc. Vous pouvez passer la valeur d'erreur d'imcheck() comme argument à IMStrError() et la chaîne renvoyée est un message d'erreur détaillé. qui peut être utilisé pour confirmer quelles conditions ont été déclenchées ou quels paramètres ont été erronés. L'erreur dans ce problème est causée par la limitation d'alignement du format YUV. Ici, la largeur 1281 de l'image n'est pas alignée 2 et la vérification échoue.

<!-- en PDF p.41 -->

Q3.1.2:Quelle est l'erreur avec l'invite d'erreur imstrError() qu'il n'y a pas de paramètres spécifiques pour imprimer les instructions?

<!-- en PDF p.41 -->

```text
Fatal error: Failed to call RockChipRga interface, please use 'dmesg' command to view driver
error log.
```

<!-- en PDF p.41 -->

A3.1.2:Cela signifie que la configuration a passé la vérification im2d api et a été configurée sur le pilote de niveau arrière. Vous pouvez vérifier le rapport d'erreur du pilote via dmesg.

<!-- en PDF p.41 -->

#### 4.3.2 Erreur d'API RockchipRga {#432-rockchiprga-api-error}

<!-- en PDF p.41 -->

Q3.2.1:Comment traiter l'erreur - -Essayez d'utiliser uninit rgaCtx=(nil)- -? A3.2.1:1). L'erreur est causée par le fait que l'API appelée trouve que le module librga n'a pas été initialisé et renvoie une erreur. Dans la version actuelle, l'erreur est généralement causée par un ancien code utilise toujours RgaInit/RgaDeInit/c_RkRgaInit/c_RkRgaDeInit interface pour gérer l'initialisation du module RGA, et lorsque le mode monoton utilisé par la version actuelle de l'API est anormale DeInit, l'erreur se produira. Les utilisateurs doivent simplement supprimer les appels liés à Init/DeInit dans le code.

<!-- en PDF p.41 -->

2. Cette erreur sera également signalée lorsque le pilote ne sonne pas correctement ou que l'accès au nœud du périphérique du pilote (/dev/rga) est restreint.

<!-- en PDF p.41 -->

Q3.2.2:Qu'est-ce qui cause l'erreur , RgaBlit(1027) RGA_BLIT échoue: , , RGA_COLORFILL(1027) RGA_BLIT échoue: , ,? A3.2.2:Si l'erreur d'en-tête se produit, cela signifie que la tâche RGA courante revient après que le pilote n'a pas exécuté. Pour la raison spécifique, vous devez vérifier le journal du pilote via dmesg. Q3.2.2.1: ►RgaBlit(1027) RGA_BLIT échoue : Pas une machine à écrire ►? A3.2.2.1:Cette erreur est habituellement causée par des erreurs de paramètre. Il est conseillé de vérifier si la largeur virtuelle est inférieure à la somme de la largeur réelle et du décalage dans la direction correspondante, et si l'alignement répond aux exigences. Il est recommandé que les nouveaux projets développés utilisent l'API IM2D, qui a un mécanisme de détection d'erreurs plus complet, et est pratique pour les développeurs. Q3.2.2.2: -RgaBlit(1349) RGA_BLIT échoue : Descripteur de fichier défectueux?

<!-- en PDF p.42 -->

A3.2.2.2:Cette erreur est une erreur ioctl, indiquant que le fd courant passé au nœud du périphérique est invalide. Veuillez essayer de mettre à jour la librga ou de confirmer si le processus d'initialisation RGA a été modifié. Q3.2.2.3: Extrêmement appelé RgaBlit(1360) RGA_BLIT échoue : Mauvaise adresse? A3.2.2.3:L'erreur est habituellement causée par un problème avec l'adresse mémoire du canal src/src1/dst passé dans le noyau (communément hors-bouns).Voir "Log Obtention et description" - "Drive Debug Node" dans ce document pour ouvrir la connexion du pilote et localiser la mémoire défectueuse. Q3.2.2.4: Extrêmement appelé RGA BIIT(146) : argument non valide ► A3.2.2.4:Cette erreur est une erreur de paramètre non valide signalée lorsque les paramètres entrants ne répondent pas aux exigences de la fonction centrale et de restriction de la puce courante. Il est recommandé de vérifier si les paramètres de tâche actuellement configurés satisfont aux exigences de la puce actuelle équipée du noyau RGA.

<!-- en PDF p.42 -->

Q3.2.3:Quelle est la cause de l'erreur de log .err ws[100,1280,1280] .Erreur srcRect ,? A3.2.3:L'erreur est une erreur de paramètre évidente. -err ws-- représente l'erreur de paramètre de strate de largeur. Les paramètres suivants sont [X_offeset, largeur, width_stride] respectivement.Ici, parce que la somme de décalage dans la direction X et la largeur de la zone d'opération réelle est plus grande que la largeur de la marche, librga pense qu'il y a un problème avec la largeur de la marche et renvoie une erreur. Changez la largeur de la marche à 1380 ou la largeur à 1180. Après cette erreur, les paramètres suivants sont imprimés dans logcat:

<!-- en PDF p.42 -->

```text
E librga  : err ws[100,1280,1280]                                           //Represent the width stride error.
E librga  : [RgaBlit,731]Error srcRect                                      //Represent the src channel error.
E rockchiprga: fd-vir-phy-hnd-format[0, 0xb400006eb6ea9040, 0x0, 0x0, 0]    //Input address (fd, virtual address, physical address, handle) of  corresponding src channel.
E rockchiprga: rect[100, 0, 1280, 720, 1280, 720, 1, 0]                     //Image parameters of corresponding src channel are: X direction offset, Y direction offset, width of the actual operation area, height of the actual operation area, image width (virtual width), image height (virtual height), image format, size ( parameters currently not used) respectively.
E rockchiprga: f-blend-size-rotation-col-log-mmu[0, 0, 0, 0, 0, 0, 1]       //Represents the mode configuration in the call.
E rockchiprga: fd-vir-phy-hnd-format[0, 0xb400006eb2ea6040, 0x0, 0x0, 0]    //Parameters of corresponding dst channel.
E rockchiprga: rect[0, 0, 1920, 1080, 1920, 1080, 1, 0]
E rockchiprga: f-blend-size-rotation-col-log-mmu[0, 0, 0, 0, 0, 0, 1]
E rockchiprga: This output the user parameters when rga call blit fail      //Error information.
```

<!-- en PDF p.43 -->

### 4.4 Erreurs de noyau {#44-kernel-errors}

<!-- en PDF p.43 -->

Q4.1:Qu'est-ce qui a causé l'erreur -RGA2 n'a pas réussi à obtenir vma, résultat = 32769, pageCount = 65537? A4.1:Cette erreur est généralement causée par le fait que la taille réelle de la mémoire de l'adresse virtuelle est inférieure à la taille de la mémoire requise (c'est-à-dire la mémoire nécessaire pour l'image du canal actuel calculée selon les paramètres de l'image) lorsque le RGA est appelé en utilisant l'adresse virtuelle. Vérifiez la taille du tampon. Dans certains scénarios où l'application et l'appel ne sont pas effectués ensemble, les utilisateurs peuvent modifier la taille de l'image avant d'appeler RGA, pour confirmer si le problème est causé par une taille de mémoire insuffisante. Habituellement par la mémoire src0 de carte -.C'est la défaillance du canal avec des problèmes de mémoire, comme le montre ce cas, le canal src a déclenché cette erreur en raison de l'application réelle de la taille du tampon seulement la moitié de la taille requise pour l'image.

<!-- en PDF p.43 -->

Q4.2:Qu'est-ce qui cause l'erreur -rga2_reg_init, [868] set mmu info error? A4.2:Cette erreur représente une conversion d'adresse fd ou virtuelle en erreur de table de page d'adresse physique, généralement en raison de la taille de la mémoire appliquée, la même que Q4.1.

<!-- en PDF p.43 -->

Q4.3:Error .rga:dma_buf_get fail fd[328].Il s'agit généralement de quelle exception se produit dans le tampon? Q4.3:Cette erreur est signalée lorsque le noyau traverse l'interface de dma. Il est recommandé de vérifier le processus de demande de fd et de vérifier que fd est disponible en dehors de librga avant de l'utiliser pour appeler RGA.

<!-- en PDF p.43 -->

Q4.4:Quelle est la cause de l'erreur -RGA2 n'a pas réussi à obtenir pte, résultat = -14, pageCount = 112-rga2_reg_init, [868] set mmu info error -? Après vérification de l'accrodage à Q4.1 -Q4.2, l'erreur reste la même. Dans ce cas, l'adresse physique attribuée par la DRM est utilisée. Le memset passé à RGA via l'adresse virtuelle maped par MMAP est correct. A4.4:Ce problème est causé par le DRM de l'allocateur lui-même. Le DRM lui-même juge que le mode utilisateur obtient l'adresse physique, le mode noyau n'a généralement pas besoin de l'adresse virtuelle, de sorte que le kmap correspondant sera libéré lors de l'attribution du tampon. Le retrait du kmap n'affectera pas la cartographie et l'utilisation de l'adresse virtuelle en mode utilisateur. Cependant, lorsque l'adresse virtuelle en mode utilisateur de ce tampon a été transmise au pilote RGA et que le pilote effectue la requête de conversion de la table de page d'adresse physique, le noyau s'écrase parce que le kmap du tampon a été libéré, ou l'entrée correspondante de la table de page ne peut pas être interrogée, ou la mauvaise adresse est accédée. Pour ce scénario, DRM fournit un bit d'interface pour que les utilisateurs puissent déterminer si le mode utilisateur veut que DRM relâche kmap, c'est-à-dire si l'adresse virtuelle mapidée est passée au noyau :

<!-- en PDF p.44 -->

```text
(1) drm buffer application options add ROCKCHIP_BO_ALLOC_KMAP definition.
+   /* keep kmap for cma buffer or alloc kmap for other type memory */
+   ROCKCHIP_BO_ALLOC_KMAP  = 1 << 4,
(2) When applying for drm memory, add drm buffer option ROCKCHIP_BO_ALLOC_KMAP.
    struct drm_mode_create_dumb arg;
    ...
-   arg.flags = ROCKCHIP_BO_CONTIG;
+   arg.flags = ROCKCHIP_BO_CONTIG | ROCKCHIP_BO_ALLOC_KMAP;    //ROCKCHIP_BO_ALLOC_KMAP is valid only when used together with ROCKCHIP_BO_CONTIG.
    ret = drmIoctl(drm_fd, DRM_IOCTL_MODE_CREATE_DUMB, &arg);
```

<!-- en PDF p.44 -->

Et confirmez si le noyau contient la soumission suivante, sinon, veuillez mettre à jour SDK:

<!-- en PDF p.44 -->

```text
commit 1a81ee3e2d3726b9382ff2c48d08f4d837bc0143
Author: Sandy Huang <hjc@rock-chips.com>
Date:   Mon May 10 16:52:04 2021 +0800

    drm/rockchip: gem: add flag ROCKCHIP_BO_ALLOC_KMAP to assign kmap

    RGA need to access CMA buffer at kernel space, so add this flag to keep kernel
    line mapping for RGA.

    Change-Id: Ia59acee3c904a495792229a80c42f74ae34200e3
    Signed-off-by: Sandy Huang <hjc@rock-chips.com>
```

<!-- en PDF p.44 -->

Q4.5: Comment résoudre l'erreur "RGA_MMU mémoire non supportée plus grande que 4G!"? A4.5: Cette erreur correspond généralement à l'erreur de calque HAL:

<!-- en PDF p.44 -->

```text
RgaBlit(1483) RGA_BLIT fail: Invalid argument
Failed to call RockChipRga interface, please use 'dmesg' command to view driver error log.
```

<!-- en PDF p.44 -->

Cette erreur indique que la mémoire configurée pour la tâche d'image actuellement configurée ne peut pas répondre aux exigences de mémoire du noyau matériel actuellement adapté. Puisque l'IOMU de différentes versions matérielles de RGA a des exigences différentes pour le nombre de bits de mémoire, lorsque la mémoire allouée dépasse la limite du matériel correspondant , cette erreur apparaîtra. Pour plus de détails sur les restrictions des différentes versions matérielles de RGA, veuillez consulter la section Indicateurs de conception dans la section -Rockchip_Developer_Guide_RGA_CN. Lorsque cette erreur se produit, il y a généralement les scénarios suivants et les solutions correspondantes:

<!-- en PDF p.44 -->

1. Sur une plateforme à puce équipée de plusieurs RGA (par exemple, RK3588 est équipé de 2 cœurs RGA3 et 1 noyau RGA2), lorsque l'interface importbuffer_xx n'est pas utilisée pour obtenir la poignée, mais l'interface wrapbuffer_xx est utilisée pour appeler directement l'API im2d : Puisque importbuffer_xx n'est pas utilisé pour cartographier la mémoire externe à l'avance vers la mémoire du pilote RGA, il est impossible de savoir à l'avance si la mémoire ne respecte pas la limite du noyau correspondant dans la correspondance des tâches réelles. Par conséquent, cette erreur peut se produire dans des scénarios à forte charge. Il est recommandé d'utiliser importbuffer_xx pour faire avancer l'externe La mémoire est importée dans le pilote RGA pour éviter ce problème.

<!-- en PDF p.45 -->

2. Sur une plateforme à puce équipée de multiples RGA (par exemple, RK3588 est équipé de 2 RGA3 cœurs et 1 RGA2 cœur), l'interface importbuffer_xx est utilisée pour obtenir la poignée, mais le problème existe toujours : Vous pouvez vérifier les paramètres de la tâche d'image configurée pour confirmer si la fonction ou le format supporté uniquement par le noyau RGA2 (le noyau avec accès à mémoire restreinte) est configuré. En prenant par exemple RK3588, la fonction de remplissage des couleurs et le format planar YUV422/420 sont tous deux RGA2 cœurs Fonctions et formats uniques, donc dans ce scénario, la mémoire dans 4G doit être attribuée pour appeler RGA. Les moyens courants d'attribuer la mémoire 4G peuvent être consultés dans le code d'exemple suivant : &lt;librga_souce_path&gt;samples/allocator_demo/src/rga_allocator_dma32_demo.cpp &lt;librga_souce_path&gt;/samples/allocator_demo/src/rga_allocator_graphicbuffer_demo.cpp Si vous utilisez d'autres allocataires, tels que mpp_buffer, v4l2_buffer, drm_buffer, etc., veuillez vérifier si l'allocatateur correspondant supporte l'attribution limitée de l'espace mémoire dans 4G et appliquez pour la mémoire requise par le matériel composite RGA selon la méthode correspondante.

<!-- en PDF p.45 -->

3. Sur les plateformes de puces qui ne transportent qu'un seul RGA (comme RK3399, RK3568 et Rk3566 qui ne transportent que RGA2): Lorsque la plate-forme de puces est uniquement équipée d'un noyau avec un accès à la mémoire limité, vous devez demander une mémoire qui répond aux exigences du cœur en appelant RGA. La solution est la même que le scénario 2 ci-dessus.

<!-- en PDF p.45 -->

4. Lorsque vous utilisez DRM, malloc, nouveaux et autres allocataires de mémoire qui ne supportent pas l'attribution de la mémoire dans 4G, il peut également être résolu en modifiant la gamme de mappage de mémoire de uboot. Pour les modifications liées à uboot, veuillez consulter uboot开发文档->Chapitre-8 调试手段->修改DDR容量 dans la documentation SDK, et limiter la portée de la cartographie de mémoire à l'échelle mondiale à l'intérieur de l'espace mémoire 0~4G.

<!-- en PDF p.45 -->

Q4.6: Quelle est la cause des erreurs "rga_policy: non valide function policy" et "rga_job: travail assign échoué"? A4.6: Vous pouvez ouvrir le journal des opérations du pilote pour voir les raisons d'erreur spécifiques Par exemple: Activer le journal des opérations du pilote, voir -Débogueur Node de , chapitre pour une description détaillée du journal des opérations:

<!-- en PDF p.45 -->

```text
/# echo msg > /sys/kerne/debug/rkrga/debug
/# dmesg       //For logs opened through nodes, the printing level is KERNEL_DEBUG. You need to run the dmesg command to view the corresponding logs on the serial port or adb. [ 4802.344683] rga2: open rga2 reg!
```

<!-- en PDF p.45 -->

Vous pouvez vérifier si le commutateur de log MSG correspondant est activé en vérifiant l'état du commutateur de log de débug :

<!-- en PDF p.45 -->

```text
/# cat /sys/kerne/debug/rkrga/debug
REG [DIS]
MSG [EN]
TIME [DIS]
INT [DIS]
MM [DIS]
```

<!-- en PDF p.45 -->

Scénarios de problèmes d'exécution, vous pouvez voir les raisons spécifiques de la défaillance de la tâche correspondante dans la phase de couplage de base basé sur le journal d'exécution:

<!-- en PDF p.46 -->

```text
rga_policy: start policy on core = 4
rga_policy: RGA2 only support under 4G memory! //Indicates that the current RGA2 core only supports memory within 4G.
rga_policy: optional_cores = 0
rga_policy: invalid function policy
rga_policy: assign core: -1
rga_job: job assign failed
rga_policy: start policy on core = 1
rga_policy: core = 1, break on rga_check_dst //Corresponding to the core unsupported reason log, here is the image parameter of the dst channel does not meet the current core requirements (you can check the document to confirm the core support, here core 0x1, 0x2 are RGA3 core, 0x4 is RGA2 core)
rga_policy: start policy on core = 2
rga_policy: core = 2, break on rga_check_dst //Corresponding to the log of reasons not supported by the core, same as above.
rga_policy: start policy on core = 4
rga_policy: RGA2 only support under 4G memory! //Corresponding to the reason log that the core does not support, it indicates that the reason for the current mismatch is that the core does not support memory other than 4G memory space.
  rga_policy: optional_cores = 0
rga_policy: invalid function policy
rga_policy: assign core: -1 // After traversing all cores, if there is no matching core, a matching failure error will be reported.
rga_job: job assign failed
```

<!-- en PDF p.46 -->

Dans les deux cas ci-dessus, vous pouvez confirmer les informations de paramètres configurées selon les journaux correspondants, et effectuer des modifications ciblées.

<!-- en PDF p.46 -->

Q4.7:Qu'est-ce qui cause l'erreur -Rga:Rga err irq! INT[701],STATS[1] )? A4.7:Ce problème survient généralement lorsqu'une exception se produit lors de l'exécution matérielle RGA. Il y a de nombreuses raisons à cette exception, comme des hors-de-lieux de mémoire et une configuration anormale. Si ce problème survient, il vous est conseillé de vérifier si la mémoire transmise est hors limites.

<!-- en PDF p.46 -->

Q4.8:Qu'est-ce qui cause l'erreur --Rga: Rga sync pid 1001 attend 1 tâche faite timeout --? A4.8:Il y a de nombreuses raisons pour l'erreur de temps d'attente matérielle. Vous pouvez corriger la faute comme suit:

<!-- en PDF p.46 -->

1. Vérifiez le processus global et assurez-vous qu'aucun autre module ou application ne verrouille ou n'occupe anormalement le tampon. Si le même tampon est anormalement occupé par d'autres modules, RGA ne peut pas lire et écrire correctement les données. Si le travail ne peut pas être effectué dans 200ms, le pilote retourne à l'exception du message d'erreur.

<!-- en PDF p.46 -->

2. Vérifiez la bande passante de DDR et l'utilisation du système actuel. Comme la priorité de bus de RGA est faible, lorsque la charge DDR est pleine, si RGA n'est pas complété dans 200ms, le pilote retourne à l'exception et signale le message d'erreur.

<!-- en PDF p.47 -->

3. Vérifiez si d'autres modules IP, tels que ISP et vpu, ont signalé une erreur avant que l'erreur de délai RGA ne se produise. Si le matériel du même bus est défectueux, la RGA peut ne pas fonctionner correctement. Si le travail ne peut pas être effectué dans 200ms, le pilote retourne à l'exception du message d'erreur.

<!-- en PDF p.47 -->

4). Vérifiez la fréquence actuelle de RGA (voir les opérations liées à la fréquence RGA dans Q1.4). Dans certains scénarios, le module du même bus peut diminuer la fréquence, ce qui affecte la fréquence RGA. La diminution de fréquence RGA entraînera la baisse globale du rendement, si le travail ne peut pas être terminé dans 200ms, le pilote retourne à l'exception et signale le message d'erreur.

<!-- en PDF p.47 -->

5). La RGA de certaines puces est dépassée à une fréquence plus élevée, auquel cas la fréquence RGA augmente mais la tension ne diminue pas, ce qui entraîne une diminution significative de la performance globale de RGA et le travail ne peut être effectué dans le seuil spécifié. Par conséquent, le pilote retourne à l'écran avec une exception et signale le message d'erreur. Dans ce scénario, les développeurs sont invités à changer la fréquence RGA en fréquence appropriée. Le surcrochage aura une incidence sur la stabilité et la durée de vie de la puce globale, donc ce comportement n'est pas recommandé.

<!-- en PDF p.47 -->

6). Lorsque les données sources ne sont pas des données FBC, la configuration erronée du canal correspondant en mode FBC fait que la FBC ne décode pas les données, ce qui entraîne également une panne de temps matérielle. Lorsqu'il y a un délai d'attente matériel lorsque la configuration FBC existe, vous pouvez essayer d'éteindre la FBC pour comparer et vérifier.

<!-- en PDF p.47 -->

7). Si aucune erreur n'est trouvée dans l'un des scénarios ci-dessus, essayez d'écrire les données dans la mémoire cible pour les fichiers après qu'une erreur de délaiement RGA ait été signalée, et vérifiez si une partie des données est écrite à RGA. Si certaines données sont écrites à RGA, reconfirmez les scénarios 1 à 5. Ceci est évidemment dû à une performance insuffisante RGA. Si aucune donnée n'est écrite à la mémoire cible par RGA, collectez les informations de journal correspondantes et les expériences connexes, et contactez les ingénieurs de maintenance RGA.

<!-- en PDF p.47 -->

Q4.9: Lorsqu'une erreur de timeout se produit, elle est accompagnée du journal "rga_job: hardware has finished, but the software has timeout!". Quelle est la raison ? A4.9:Lorsque ce journal apparaît, cela signifie que le noyau du processeur responsable des interruptions dans l'environnement système actuel a été préempté, ce qui a conduit le pilote RGA à attendre l'interruption douce dans la moitié inférieure après l'interruption matérielle dans les demi-fins supérieurs. Une fois dépassé le seuil de temps d'arrêt fixé par le pilote, celui-ci signale une erreur de temps d'arrêt. Ce genre de situation est courant lorsqu'il y a un processus en temps réel dans la couche d'application qui prévient le processeur, ce qui fait que le périphérique de conduite ne fonctionne pas normalement. Il n'est pas recommandé d'utiliser des processus en temps réel pour préempter de force les ressources du CPU. Si ce problème se produit, il ne peut être optimisé du côté CPU que pour éviter l'interruption du noyau CPU. La préemption ne peut pas exécuter softirqs d'autres pilotes de périphériques.

<!-- en PDF p.47 -->

Q4.10 : Quelles sont les raisons des messages d'erreur suivants lorsqu'un processus quitte normalement ou anormalement ? rga_mm : [tgid :500] Décreter la référence de la poignée[622] lorsque l'utilisateur quitte rga_mm : [tgid :500] Décreter la référence de la poignée[623] lorsque l'utilisateur quitte A4.10 : Lorsque ces journaux apparaissent, il indique que le processus ID 500 a une fuite RGA buffer_handle (en particulier, s'occupe des 622 et 623). Les causes courantes comprennent :

<!-- en PDF p.47 -->

1. Après avoir appelé l'API importbuffer_xx(), releasebuffer_handle() n'a pas été appelé immédiatement, ce qui a empêché la sortie rapide de la RGA buffer_handle.

<!-- en PDF p.48 -->

2. Importer le même bloc mémoire plusieurs fois mais n'appeler que releasebuffer_handle() une fois, ce qui entraîne une fuite de RGA buffer_handle.

<!-- en PDF p.48 -->

3. Sortie d'application anormale. Dans ce cas, en raison de la fin du processus, le traitement correspondant n'est pas effectué. En principe, cela équivaut toujours à ne pas appeler releasebuffer_handle() pour le RGA buffer_handle importé. Pour ces types de problèmes, la raison principale est que importbuffer_xx() et releasebuffer_handle() ne sont pas utilisés par paires. Cela conduit au RGA buffer_handles toujours en attente d'instances lorsque le processus correspondant sort. Du point de vue de la protection de la mémoire, le pilote détruit ces poignées de tampons, puis imprime les journaux correspondants pour rappeler que ce comportement anormal nécessite une attention particulière. Q4.11 : Quelles sont les raisons du message d'erreur lié à la mémoire suivant ? rga : 12491 12491 : ID[58447384] : Seulement obtenir le tampon 1382400 octet de la poignée[555], mais le courant requis 3686400 octet A4.11 : Ce message d'erreur indique que les paramètres d'image actuellement configurés nécessitent une taille de tampon de 3686400 octets, mais que la taille de tampon de RGA buffer_handle configurée n'a que 1382400 octets. Par conséquent, le tampon actuellement configuré ne peut pas répondre aux exigences de la configuration du paramètre image. Ce type de problème se produit fréquemment lorsque la taille configurée pendant l'appel API importbuffer_xx() est incompatible avec la taille requise pour le traitement réel de l'image. Par exemple, dans ce message d'erreur, la taille configurée pendant l'importbuffer était de 1280 * 720 * 1.5 (NV12) = 1382400 octets, mais les paramètres d'image utilisés avec ce buffer_handle étaient pour 1280 * 720 RGBA8888 (qui devrait nécessiter une taille tampon de 1280 * 720 * 4 = 3686400 octets).

Note éditoriale: les deux sources sont V1.1.3, mais le pilote RGA est numéroté 2.2.2 et la correspondance de version 2.2.3; l'anglais laisse le pilote RGA non numéroté et utilise le 2.2.2 pour la correspondance. La numérotation des sources est conservée. Supplément source chinoise : son tableau de test RK3566 spécifie également RGA2-EHANCE (orthographe originale), une ligne absente de l'anglais. Son exemple générique de débogage est `echo <cmd> > <节点名>` (le nom du lieu final signifie le noeud), avant les mêmes exemples concrets. Commandes source mélangent /sys/kerne/ et /sys/kernel/; conservées pour traçabilité, donc vérifiez les nœuds de périphérique réels avant utilisation. Aucun changement de débogage ou matériel n'a été exécuté.

{% endraw %}
