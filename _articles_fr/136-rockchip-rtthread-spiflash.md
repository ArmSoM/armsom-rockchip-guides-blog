---
title: Guide de développement Flash SPI de Rockchip RT-Thread
description: Guide du développeur Flash de l'IPS Rockchip RT-Thread — V1.4.0
excerpt: Guide du développeur Flash de l'IPS Rockchip RT-Thread — V1.4.0
translation_key: 136-rockchip-rtthread-spiflash
slug: 136-rockchip-rtthread-spiflash
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- SPI
- Filetage RT
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Référence de plate-forme Rockchip pour le SDK RK RT-Thread, couvrant les puces listées dans la source, y compris RK2108/RK2118. Le support de la carte ArmSoM est non confirmé; aucune validation matérielle n'a été effectuée. Vérifiez SoC, SDK/BSP, version RT-Thread, type de contrôleur, IOMUX, domaines de câblage et tension avant l'adaptation. Les commandes et les résultats de test sont des exemples sources, et non des mesures ArmSoM; aucune opération matérielle ou flash n'a été exécutée. Seul un original chinois est disponible; les quatre langues utilisent des chiffres de source chinois.

RK-KF-YF-080 · V1.4.0

[ArmSoM Docs](https://docs.armsom.org/) · [RT-Thread](https://github.com/RT-Thread/rt-thread)

<!-- cn PDF p.5 -->

## 1. Présentation {#1-introduction}

<!-- cn PDF p.5 -->

### 1.1 Dispositifs pris en charge {#11-supported-devices}

<!-- cn PDF p.5 -->

SPI NOR propose de petits paquets, des lectures plus rapides que d'autres petits souvenirs non volatils, peu d'épingles et de protocoles simples. Les appareils communs prennent en charge les transferts 1/2/4-ligne, résistent aux retournements de bits, utilisent l'adresse par octet et lisent sans attendre après la commande/l'adresse, permettant XIP (source: -Excute In Place). Le flash SPI RK RTOS fournit des interfaces NOR génériques et un XIP automatique.
SPI NAND utilise les mêmes contrôleurs que NOR et est supporté par le SDK RT-Thread. Cependant, NAND a besoin de FTL ou d'un système de fichiers FTL-aware, consommant une RAM/code substantielle et offrant seulement une stabilité générale. La stabilité de l'alimentation pendant la perte de puissance est importante, rendant les produits sans batterie MCU vulnérables à une perte de puissance anormale. La source décourage donc le stockage de NAND, sauf dans des scénarios limités d'expansion du firmware en lecture seule.

<!-- cn PDF p.5 -->

### 1.2 Contrôleurs d'hôte {#12-host-controllers}

<!-- cn PDF p.5 -->

Le flash SPI RK peut utiliser FSPI, SFC ou SPI.
- FSPI (Flexible Serial Peripheral Interface): SPI NOR/NAND et SPI PPRAM/SRAM; SPI standard (ligne unique), Dual, Quad et Octal sur certaines versions; SDR et DTR sur certaines versions; XIP; DMA intégré.
- SFC (Serial Flash Controller): SPI NOR/NAND et SPI PSRAM/SRAM; Standard/Dual/Quad; DTS; DMA intégré.
- SPI général (Interface périphérique série) : SPI NOR/NAND et SPI PSRAM; SPI standard monoligne; DTS; DMA externe.

<!-- cn PDF p.6 -->

### 1.3 NOR flash XIP {#13-nor-flash-xip}

<!-- cn PDF p.6 -->

XIP (eXecute In Place) permet au CPU de récupérer les instructions directement depuis le flash mappé au lieu de copier le code vers la RAM; les adresses d'exécution sont les adresses mapées. NOR XIP est en lecture seule, donc seulement le code et les informations en lecture seule y appartiennent. FSPI permet également à DSP et autres maîtres d'accéder au flash comme SRAM en lecture seule; voir TRM FSPI.
L'API de lecture NOR peut utiliser des lectures XIP (accès mapé, pas de configuration redondante de registre, préfetch, haute efficacité) ou CPU (configurer le contrôleur et déplacer les données FIFO avec le CPU). Les lectures XIP sont par défaut. RT_SNOR_XIP_DATA_BEGIN définit sa plage de départ; pour 327680, [0:327680] utilise des lectures CPU et [327680,end] utilise des lectures XIP.

<!-- cn PDF p.6 -->

### 1.4 Cadre du pilote flash SPI {#14-spi-flash-driver-framework}

<!-- cn PDF p.6 -->

Pour adapter FSPI/SFC/SPI, le cadre absorbe une couche de contrôleur. NOR a quatre couches : MTD; pilote RTOS (enregistrement des appareils, enregistrement du contrôleur/opérations avec HAL_SNOR, enveloppage lecture/écriture/ère); protocole HAL_SNOR; contrôleur. La source appelle ces types de contrôleur -deux , malgré l'inscription de trois.

<!-- cn PDF p.6 -->

![Chiffre de source chinois (p.6)](/assets/localized/figures/en/a38f485f1af22e0febf2.webp)

* Chiffre de la source chinoise (p.6)*

<!-- cn PDF p.7 -->

implémentation FSPI: drv_snor.c enveloppe FSPI HAL read/write sous SPI_Xfer, enregistre l'hôte FSPI et SPI_Xfer avec HAL_SNOR, enroule ses fonctions read/write/erase, et enregistre le périphérique OS à MTD. hal_snor.c implémente le protocole NOR; hal_fspi.c le contrôleur.
implémentation SPI: drv_snor.c enveloppe le lecteur SPI OS en lecture/écriture sous SPI_Xfer, enregistre l'hôte et SPI_Xfer avec HAL_SNOR, enroule le protocole en lecture/écriture/effacement, et enregistre le périphérique MTD. hal_snor.c implémente le protocole; hal_spi.c fournit le contrôleur de bas niveau, tandis que SpiDevice.c enregistre et enroule le pilote RTOS SPI. Remarques:

<!-- cn PDF p.7 -->

1. Les implémentations correspondent directement au diagramme.

<!-- cn PDF p.7 -->

2. RK SPI DMA réside dans le pilote OS. SPI sert également d'autres appareils et a besoin de protection des frontières des ressources matérielles. Par conséquent, le cadre flash doit utiliser l'interface OS SPI, ne pas se connecter directement à HAL hal_spi.c.

<!-- cn PDF p.7 -->

### 1.5 Caractéristiques des puces FSPI {#15-fspi-chip-features}

<!-- cn PDF p.7 -->

Seuls les SoC utilisant le stockage open-source sont listés.

<!-- cn PDF p.7 -->

| SOC | Taux maximum de l'IPF/IFS | Données FSPI/SFC io lignes | Soutien XIP |
| --- | --- | --- | --- |
| RK2108/Pièces | 150MHz | DTS x1\x2\x4 | Y |
| RK2206 | 150MHz | DTS x1\x2\x4 | Y |
| RK2118 | DTS:133MHz DTR:80MHz | x1\x2\x4 DTS x4 DDR avec/sans DQS x8 DDR avec/sans DQS | Y |

<!-- cn PDF p.7 -->

Prise en charge de l'AP : Rockchip_Developer_Guide_Linux_Flash_Open_Source_Solution_CN.md. x1 est couramment standard SPI, x2 Dual, x4 Quad, x8 Octal. Quad par défaut pour SDR; Octal par défaut pour DDR avec DQS.

<!-- cn PDF p.8 -->

## 2. SPI NOR {#2-spi-nor}

<!-- cn PDF p.8 -->

### 2.1 Configuration {#21-configuration}

<!-- cn PDF p.8 -->

#### 2.1.1 Cadre {#211-framework}

<!-- cn PDF p.8 -->

| Tapez | Mémoire | pilote de contrôleur | Cadre Flash |
| --- | --- | --- | --- |
| SPI NOR | SPI NOR | hal: lib/hal/src/hal_fspi.c RT-Thread: bsp/rockchip/commob/drv_snor.c | hal: lib/hal/src/hal_snor.c |

<!-- cn PDF p.8 -->

RT-Thread racine HAL: bsp/rockchip/common/hal. Les périphériques NOR pris en charge sont dans lib/hal/src/hal_snor.c; d'autres fichiers de support sont dans le même répertoire. Correspondent ID flash ou marquage de paquet à source. Le logiciel identifie les périphériques par ID et par défaut au contrôleur , transfert le plus large supporté; réduisent la largeur à l'aide des macros du pilote.

<!-- cn PDF p.8 -->

#### 2.1.2 Configuration du pilote {#212-driver-configuration}

<!-- cn PDF p.8 -->

D'abord identifier le contrôleur SPI physique flash, puis sélectionner la solution correspondante. Entrée de menuconfig de base :

<!-- cn PDF p.8 -->

```text
RT-Thread rockchip common drivers  --->
    [*] Enable ROCKCHIP SPI NOR Flash
    (80000000) Reset the speed of SPI Nor flash in Hz
    [ ]   Set SPI Host DUAL IO Lines /* 如果 FSPI 主控仅预留 IO0~1,应使用 Dual mode */
            Choose SPI Nor Flash Adapter (Attach FSPI controller to SNOR) --->
```

<!-- cn PDF p.8 -->

Définitions de configuration:

<!-- cn PDF p.9 -->

```text
RT_USING_MTD_NOR=y
RT_USING_SNOR=y
RT_SNOR_SPEED=80000000 /* IO 接口速率 */
# RT_SNOR_DUAL_IO=n /* 默认不配置，Quad SPI 限制为 Duad SPI 使用 */
# RT_SNOR_XIP_DATA_BEGIN=0 /* 默认不配置，XIP 读接口实现起始地址，详细参考 “Nor Flash XIP 技术”说明 */
RT_USING_SNOR_FSPI_HOST=y /* FSPI 控制器方案 */
# RT_USING_SNOR_SFC_HOST=y /* SFC 控制器方案 */
# RT_USING_SNOR_SPI_HOST=y /* SPI 控制器方案 */
# RT_SNOR_SPI_DEVICE_NAME="spi2_0" /* SPI 控制器方案，指定目标控制器 */
RT_USING_DFS_MNTTABLE=y                # 启动 DFS mnt table 自动挂载支持
RT_USING_DFS_ELMFAT=y                  # 启用 elm FatFs
RT_DFS_ELM_MAX_SECTOR_SIZE=4096        # 设置 elm FatFs sector size，设定固定为 4KB
```

<!-- cn PDF p.9 -->

#### 2.1.3 Tableau de répartition {#213-partition-table}

<!-- cn PDF p.9 -->

Voir la configuration de la table -Partition - dans rockchip/Rockchip_Developer_Guide_RT-Thread_CN.md. NOR enregistre uniquement les partitions dont la propriété FLAG [8,9] est 1, 2 ou 3 comme des périphériques RT-Thread. Par exemple, root a habituellement Flag=0x305 et est enregistré comme périphérique de bloc racine.

<!-- cn PDF p.9 -->

#### 2.1.4 Générer, analyser et enregistrer des partitions {#214-generate-parse-and-register-partitions}

<!-- cn PDF p.9 -->

Le firmware RK RT-Thread placé RK_PARTITION dans le premier 2KB de flash. Régler les informations de partition en setting.ini. Après l'initialisation du NOR, la table téléchargée est analysée et enregistrée par snor_partition_init en drv_snor.c. Vérifier l'enregistrement de l'appareil avec:

<!-- cn PDF p.9 -->

```text
msh />list_device
device          type         ref count
------- -------------------- ----------
root     Block Device         1            /* 分区名 root，分区类型 block 设备，Nor flash 支持 setting.ini 修改设定为 MTD 设备 */
snor     MTD Device           0            /* SPI Nor 根存储设备，分区读写最终接入到该 节点完成读写擦除 */
```

<!-- cn PDF p.9 -->

#### 2.1.5 Graisse d'orme et montage {#215-elm-fat-and-mounting}

<!-- cn PDF p.9 -->

RT aide à la thread-elm-fat:

<!-- cn PDF p.10 -->

```text
RT-Thread Components --->
    Device virtual file system  --->
    [*] Using device virtual file system
    [*]   Using mount table for file system /* 实现相应注册分区表，可实现分区上电自动挂 载 */
    [*]   Enable elm-chan fatfs /* fat 文件系统 */
        elm-chan's FatFs, Generic FAT Filesystem Module  --->
        (4096) Maximum sector size to be handled. /*对于 SPI Nor 产品必须修改为 4096 */
```

<!-- cn PDF p.10 -->

Avec CONFIG_RT_USING_DFS_MNTTABLE activé, ajouter l'enregistrement de partition dans mnt.c, par exemple root à /:

<!-- cn PDF p.10 -->

```text
const struct dfs_mount_tbl mount_table[] =
{
    {"root", "/", "elm", 0, 0},
    {0}
};
```

<!-- cn PDF p.10 -->

Pour une séquence de montage personnalisée :

<!-- cn PDF p.10 -->

```text
dfs_mount("root", "/", "elm", 0, 0)
```

<!-- cn PDF p.10 -->

Commande de montage & #160;:

<!-- cn PDF p.10 -->

```text
mount root / elm
```

<!-- cn PDF p.10 -->

Pour les images orme-fat, suivez ./bsp/rockchip/tools/mkroot.sh; commande clé: mkfs.fat.

<!-- cn PDF p.10 -->

### 2.2 Notes de mise en œuvre du XIP {#22-xip-implementation-notes}

<!-- cn PDF p.10 -->

NOR prend en charge XIP; une solution de NOR basée sur FSPI l'autorise automatiquement. Les notes suivantes concernent l'utilisation du produit.

<!-- cn PDF p.10 -->

#### 2.2.1 Activer XIP {#221-enable-xip}

<!-- cn PDF p.10 -->

Le flash FSPI configuré comme décrit dans la configuration du pilote permet XIP par défaut. Pour le désactiver, désactivez -Activez FSPI XIP.

<!-- cn PDF p.10 -->

#### 2.2.2 Commutation XIP du temps de fonctionnement {#222-runtime-xip-switching}

<!-- cn PDF p.10 -->

Le cadre bascule automatiquement XIP au besoin ; les utilisateurs n'ont pas besoin d'appeler les commutateurs. XIP désactivé :

<!-- cn PDF p.11 -->

NOR effacer/écrire prend beaucoup de temps et n'est pas pris en charge pendant XIP. Pour effacer/écrire les requêtes, y compris les écritures de système de fichiers, le logiciel suspend XIP et commute FSPI en mode normal. XIP n'est pas disponible pendant cet intervalle. Séquence de suspension:

<!-- cn PDF p.11 -->

1. Prévenez chaque maître affecté de suspendre l'accès XIP.

<!-- cn PDF p.11 -->

2. Désactive les interruptions globales de sorte qu'une interruption ne peut pas exécuter le code CPU XIP stocké dans NOR.

<!-- cn PDF p.11 -->

3. Désactivez XIP.

XIP activé : après suppression/écriture complète et FSPI est inactif, le pilote restaure XIP. Ainsi, il reste activé chaque fois qu'aucune effacement/écriture n'est en cours d'exécution. Séquence de rappel:

<!-- cn PDF p.11 -->

1. Activer XIP.

<!-- cn PDF p.11 -->

2. Activer les interruptions globales (source dit littéralement -terminal global, conservé comme une typo source dans les notes éditoriales).

<!-- cn PDF p.11 -->

3. Prévenez tous les appareils suspendus de reprendre XIP. Points d'entrée:

<!-- cn PDF p.11 -->

```text
static rt_base_t snor_xip_suspend(void)
static void snor_xip_resume(rt_base_t level)
```

<!-- cn PDF p.11 -->

Résumé : Le système NOR sous FSPI permet XIP par défaut. Alors que le système NOR est inactif, les appareils capables peuvent lire la mémoire XIP cartographiée. Effacer/écrire désactive XIP. Le changement nécessite que les appareils avisent pour arrêter/reprendre l'accès comme ci-dessus. Désactiver XIP désactive également les interruptions globales.

<!-- cn PDF p.11 -->

### 2.3 Exemples d'API {#23-api-examples}

<!-- cn PDF p.11 -->

#### 2.3.1 Dispositif d ' octet SNOR MTD {#231-snor-mtd-byte-device}

<!-- cn PDF p.11 -->

Voir _at_snor_test dans snor_test.c :

<!-- cn PDF p.11 -->

```text
snor_device = (struct rt_mtd_nor_device *)rt_device_find("snor");
rt_mtd_nor_erase_block(snor_device, test_lba * block_size, block_size);
rt_mtd_nor_write(snor_device, test_lba * block_size, (const rt_uint8_t
*)pwrite32, block_size);
rt_mtd_nor_read(snor_device, test_lba * block_size, (rt_uint8_t *)pread32,
block_size);
```

<!-- cn PDF p.11 -->

ronfle est un dispositif d'octet. rt_mtd_nor_erase_block utilise Bytes, alignement minimum 4096Bytes (taille du secteur flash). rt_mtd_nor_write/read use Bytes, minimum 1 Byte. Les unités de table de partition RK sont des secteurs (512B); convertissent les unités lors de l'accès à ses informations.

<!-- cn PDF p.12 -->

#### 2.3.2 Dispositif d'octet MTD de cloisonnement {#232-partition-mtd-byte-device}

<!-- cn PDF p.12 -->

Le pilote NOR analyse la table et enregistre les partitions sélectionnées. Une partition MTD setting.ini est enregistrée comme un dispositif octet avec les mêmes API que SNOR MTD:

<!-- cn PDF p.12 -->

```text
snor_device = (struct rt_mtd_nor_device *)rt_device_find("xxxx");
rt_mtd_nor_erase_block(snor_device, test_lba * block_size, block_size);
rt_mtd_nor_write(snor_device, test_lba * block_size, (const rt_uint8_t
*)pwrite32, block_size);
rt_mtd_nor_read(snor_device, test_lba * block_size, (rt_uint8_t *)pread32,
block_size);
```

<!-- cn PDF p.12 -->

#### 2.3.3 Dispositif de cloisonnement {#233-partition-block-device}

<!-- cn PDF p.12 -->

Une partition de bloc setting.ini est enregistrée comme un périphérique de bloc. Utilisez la lecture/écriture standard RT-Thread; l'unité de secteur est 4KB.

<!-- cn PDF p.12 -->

### 2.4 pilote d ' essai {#24-test-driver}

<!-- cn PDF p.12 -->

Inclure les tests de lecture/écriture simples suivants pendant le développement flash SPI.

<!-- cn PDF p.12 -->

#### 2.4.1 Configuration du pilote {#241-driver-configuration}

<!-- cn PDF p.12 -->

```text
RT-Thread bsp test case  --->
    RT-Thread Common Test case  --->
        [*] Enable BSP Common TEST
        [*]   Enable BSP Common SNOR TEST (NEW)
```

<!-- cn PDF p.12 -->

La configuration réussie expose snor_test en msh.

<!-- cn PDF p.12 -->

#### 2.4.2 Commandes d ' essai {#242-test-commands}

<!-- cn PDF p.12 -->

Saisissez snor_test pour obtenir de l'aide. Toutes les unités de commande ci-dessous sont des octets.

<!-- cn PDF p.13 -->

```text
1. snor_test write offset size
2. snor_test read offset size loop
3. snor_test erase offset
4. snor_test stress offset size loop
5. snor_test io_stress offset size loop width rw
6. snor_test pm_test
like:
        snor_test write 2097152 4096
        snor_test read 2097152 4096 2000
        snor_test erase 2097152
        snor_test stress 2097152 2097152 5000
        snor_test io_stress 2097152 2097152 5000 4
        snor_test pm_test
```

<!-- cn PDF p.13 -->

offset : octet offset dans le flash, pas d'adresse XIP; décimal seulement, pas d'hexadécimal. contrainte : données incrémentales-pattern. io_stress largeur : séquence exerçant des états IO; largeur 4 est quadrispécifique, largeur 8 Octal spécifique. rw : 1 écriture-seulement (effacer inclus), 2 lecture seule, 3 lecture/écriture.

<!-- cn PDF p.13 -->

#### 2.4.3 Exemples de commandes {#243-command-examples}

<!-- cn PDF p.13 -->

##### 2.4.3.1 Taux de lecture {#2431-read-rate}

<!-- cn PDF p.13 -->

```text
msh >snor_test read 2097152 4096 2000
[SNOR TEST] read:  30219d00 + 0x0:0x00000200,0x0000000f,0x000000ff,0x00000000,
[SNOR TEST] read:  30219d00 + 0x10:0x000000ff,0x000000cc,0x000000c3,0x000000cc,
[SNOR TEST] read:  30219d00 + 0x20:0x000000c3,0x0000003c,0x000000cc,0x000000ff,
[SNOR TEST] read:  30219d00 + 0x30:0x000000fe,0x000000ff,0x000000fe,0x000000ef,
snor read speed: 143719 KB/s
```

<!-- cn PDF p.13 -->

##### 2.4.3.2 Essai de signal quatre éclairs {#2432-quad-flash-signal-test}

<!-- cn PDF p.13 -->

Essai de marquage écrit:

<!-- cn PDF p.13 -->

```text
snor_test io_stress 2097152 2097152 5000 4 1
```

<!-- cn PDF p.13 -->

Essai de lecture du signal:

<!-- cn PDF p.13 -->

```text
snor_test io_stress 2097152 2097152 5000 4 2
```

<!-- cn PDF p.14 -->

##### 2.4.3.3 Essai de signal clignotant octal {#2433-octal-flash-signal-test}

<!-- cn PDF p.14 -->

Essai de marquage écrit:

<!-- cn PDF p.14 -->

```text
snor_test io_stress 2097152 2097152 5000 8 1
```

<!-- cn PDF p.14 -->

Essai de lecture du signal:

<!-- cn PDF p.14 -->

```text
snor_test io_stress 2097152 2097152 5000 8 2
```

<!-- cn PDF p.14 -->

### 2.5 Dépannage {#25-troubleshooting}

<!-- cn PDF p.14 -->

Comment vérifier l'enregistrement flash? Utilisez list_device et recherchez le ronflement.

-19 , rapport d'erreur d'adaptation snor_adapt -1 signifie que NOR ID est 0xff, peut-être un mauvais soudage; contrôle des circuits/signaux. -19 signifie que l'appareil n'est pas supporté; demande à l'ingénierie RK de l'ajouter. -22 signifie qu'aucun contrôleur SPI n'a été trouvé.

La FSPI est-elle toujours activée par la puissance de gaspillage XIP? La FSPI s'arrête après le ralenti et libère CS, permettant ainsi au ralenti de faible puissance NOR; la différence n'est pas grande.

Plusieurs maîtres XIP? Le bus arbitre et sérialise les demandes; les demandes en attente attendent dans le bus.

Le système de fichiers écrit fréquemment? Placez le code dans SRAM/PSRAM et désactivez FSPI XIP, sinon le comportement en temps réel de RTOS souffre. Si le code s'exécute par XIP, minimisez l'effacement/écriture de NOR.

La lecture du système de fichiers désactive-t-elle XIP ? Non ; le pilote lit directement par XIP.

Les partitions peuvent-elles être montées sans table de partition flash ? Non ; la table doit être stockée au début du flash. Le pilote RK NOR actuel analyse/monte uniquement la table stockée.

<!-- cn PDF p.14 -->

## 3. NAND DE L'ISP {#3-spi-nand}

<!-- cn PDF p.15 -->

### 3.1 Notes {#31-notes}

<!-- cn PDF p.15 -->

#### 3.1.1 Stockage RK SPI NAND {#311-rk-spi-nand-storage}

<!-- cn PDF p.15 -->

| Système de fichiers | Mise à jour |
| --- | --- |
| FATFS | USB / programmeur / OTA |

<!-- cn PDF p.15 -->

### 3.2 Configuration {#32-configuration}

<!-- cn PDF p.15 -->

#### 3.2.1 Cadre {#321-framework}

<!-- cn PDF p.15 -->

![Chiffre de source chinois (p.15)](/docs/rockchip-rtthread-spiflash/assets/cn-p015-figure-01.webp)

* Chiffre de la source chinoise (p.15)*

<!-- cn PDF p.16 -->

| Tapez | Mémoire | Chauffeur |
| --- | --- | --- |
| SPI Nand | SPI Nand | DHARA FTL: bsp/rockchip/common/dhara/ RTT Mini FTL: bsp/rockchip/common/mini_ftl.c RTT SPI Nand: bsp/rockchip/common/drv_spinand.c HAL SPI Nand: lib/hal/src/hal_spinand.c HAL Controller: lib/hal/src/hal_fspi.c |

<!-- cn PDF p.16 -->

Racine HAL : bsp/rockchip/commune/hale. Les périphériques NAND pris en charge sont dans lib/hal/src/hal_spinand.c; d'autres supports de périphériques sont dans ce répertoire. Correspond à l'identifiant flash ou au marquage du colis. Le pilote détecte l'ID et les valeurs par défaut pour le contrôleur , le plus large IO pris en charge ; utilisez des macros pour réduire la largeur.

<!-- cn PDF p.16 -->

#### 3.2.2 Configuration du pilote {#322-driver-configuration}

<!-- cn PDF p.16 -->

Identifier le contrôleur flash SPI réel avant de sélectionner la solution. Entrée de menuconfig de base :

<!-- cn PDF p.16 -->

```text
RT-Thread rockchip common drivers  --->
    [*] Enable ROCKCHIP SPI Nand Flash
    (80000000) Reset the speed of SPI Nand flash in Hz
    (y)   Support mini ftl
          Choose SPI Nor Flash Adapter (Attach FSPI controller to SNOR) --->
            Attach FSPI controller to SPINAND
    [ ]     extend fspi cs1 as SPINAND device (NEW)
```

<!-- cn PDF p.16 -->

Définitions de configuration:

<!-- cn PDF p.16 -->

```text
RT_USING_SNOR=n                        # 关闭 SPI Nor 驱动，通常外设仅有一种 SPI Flash
RT_USING_MTD_NAND=y
RT_USING_SPINAND=y
RT_SPINAND_SPEED=80000000              # IO 接口速率
RT_USING_SPINAND_FSPI_HOST=y           # FSPI 控制器方案
RT_USING_FTL=y                         # 启用 SPI Nand FTL 存储管理算法
RT_USING_DHARA=y                       # 启用 SPI Nand DHARA FTL 存储管理算法（与 Mini FTL 兼容）
RT_USING_DFS_MNTTABLE=y                # 启动 DFS mnt table 自动挂载支持
RT_USING_DFS_ELMFAT=y                  # 启用 elm FatFs
RT_DFS_ELM_MAX_SECTOR_SIZE=2048        # 设置 elm FatFs sector size，设定为 flash pagesize，通常为 2KB/4KB，参考颗粒手册
```

<!-- cn PDF p.16 -->

Assurez-vous également que XIP est désactivé : XIP = 'N' dans rtconfig.py.

<!-- cn PDF p.17 -->

#### 3.2.3 Algorithmes FTL {#323-ftl-algorithms}

<!-- cn PDF p.17 -->

##### 3.2.3.1 DHARA FTL {#3231-dhara-ftl}

<!-- cn PDF p.17 -->

Dhara (prononcé Dæ:ra) est un FTL open-source pour les systèmes NAND à ressources limitées, fournissant une interface de bloc mutable avec lecture/écriture standard.
- Porter le niveau : effacer les nombres de deux blocs différents au maximum 1.
- La vitesse du GC peut être réglée au moyen du ratio GC au détriment des espaces de rechange.
- L'écriture/trim du secteur logique est atomique. La perte de puissance retourne au dernier point de synchronisation; la synchronisation se produit à intervalles fixes ou explicitement sur demande.
- Avec des blocs défectueux uniformément distribués, toutes les opérations, y compris le démarrage, ont le pire cas O(log n) temps pour la taille de puce n.
Avec DHARA activé, les API de périphérique de bloc de partition utilisent DHARA et la taille du secteur égale la taille de page, typiquement 2KB/4KB. Limitation : par défaut, seul l'espace NAND entier est pris en charge comme espace géré par FTL.
Applications : un FSPI avec NAND stockant des données firmware/utilisateur ; un FSPI avec CS0 NOR firmware (disponible XIP) et CSN1 NAND données utilisateur en vrac ; plusieurs FSPI avec FSPI0 NOR firmware et FSPI1 NAND données en vrac.

<!-- cn PDF p.17 -->

##### 3.2.3.2 Mini pilote FTL {#3232-mini-ftl-driver}

<!-- cn PDF p.17 -->

Mini FTL n'est pas une couche standard FTL : il fournit seulement une gestion de base des blocs défectueux, principalement pour les mises à jour du firmware de partition. Il enregistre la partition nommée root comme un périphérique de bloc de même nom pour un système de fichiers en lecture seule.

<!-- cn PDF p.17 -->

#### 3.2.4 Configuration du tableau de répartition {#324-partition-table-configuration}

<!-- cn PDF p.17 -->

##### 3.2.4.1 Planification des cloisonnements {#3241-partition-planning}

<!-- cn PDF p.17 -->

Alignez le démarrage et la taille de la partition sur 256KB pour les blocs 128KB/256KB. Réservez un espace de remplacement pour les blocs défectueux : sauf la partition de table, les petites partitions ont besoin de 1–2 blocs flash; les partitions sur 8MB ont besoin de 1% de rechange. Réserve 2MB à la fin pour quatre blocs de mauvaise table de bloc et un bon bloc de table de sauvegarde, compatible avec les blocs 128KB/256KB. La partition A/B est recommandée pour l'OTA.

<!-- cn PDF p.18 -->

##### 3.2.4.2 RK Extension de la partition {#3242-rk-partition-extension}

<!-- cn PDF p.18 -->

La table personnalisée RK , qui ressemble à GPT, utilise moins de ressources et s'initialise plus rapidement, principalement pour RV1107/8 et MCU. NAND enregistre par défaut la dernière partition sous la gestion de DHARA FTL, habituellement la partition racine d'un système de fichiers.

<!-- cn PDF p.18 -->

##### 3.2.4.3 Extension du TPG {#3243-gpt-extension}

<!-- cn PDF p.18 -->

Le SDK RK prend également en charge les extensions de partition GPT; la dernière partition par défaut est la gestion DHARA FTL, généralement racine pour monter un système de fichiers.

<!-- cn PDF p.18 -->

##### 3.2.4.4 partition personnalisée de ROOT {#3244-custom-root-partition}

<!-- cn PDF p.18 -->

Sans extensions partition-table, considérez cette définition unique de ROOT dans drv_spinand.c:

<!-- cn PDF p.18 -->

```text
RT_ROOT_PART_OFFSET
RT_ROOT_PART_SIZE
```

<!-- cn PDF p.18 -->

Les unités sont des secteurs, 512B/secteur. RK3308 RT-Thread build.sh fournit un exemple de lier ces définitions au script build.

<!-- cn PDF p.18 -->

#### 3.2.5 Parse et partitions de registre {#325-parse-and-register-partitions}

<!-- cn PDF p.18 -->

Après l'initialisation de NAND, analysez la structure du tableau de partition et enregistrez la dernière partition. Vérifier l'inscription auprès de :

<!-- cn PDF p.18 -->

```text
msh />list_device
device          type         ref count
------- -------------------- ----------
userdata Block Device         0            /* DHARA FTL 实现，分区类型 block 设备， 通常为可读写 FAT 文件系统 */
root     Block Device         1            /* Mini FTL 实现，分区类型 block 设备，通 常为只读 FAT 文件系统 */
spinand  MTD Device           0            /* SPI Nand MTD 设备，分区读写最终接入到该 节点完成读写擦除 */
```

<!-- cn PDF p.18 -->

### 3.3 Outils de clignotants PC {#33-pc-flashing-tools}

<!-- cn PDF p.18 -->

Utilisez SocToolKit pour Windows/Linux; il existe des outils de production de masse correspondants. Pour OTA, les partitions A/B sont recommandées.

<!-- cn PDF p.19 -->

Que les images soient séparées ou emballées, NAND est finalement mise à jour partition par partition. RK Partition prend en charge des images séparées mais pas Firmware.img. GPT prend en charge des images séparées et update.img. D'autres extensions ne prennent en charge que des images séparées.

<!-- cn PDF p.19 -->

### 3.4 Exemples d'API {#34-api-examples}

<!-- cn PDF p.19 -->

![Chiffre de source chinois (p.19)](/assets/localized/figures/en/a3ebe823eb205928fb1e.webp)

* Chiffre de source chinoise (p.19)*

<!-- cn PDF p.19 -->

#### 3.4.1 API de base pour les dispositifs d'octets MTD {#341-mtd-byte-device-basic-api}

<!-- cn PDF p.19 -->

Voir spinand_test dans spinand_test.c:

<!-- cn PDF p.19 -->

```text
mtd_dev = (struct rt_mtd_nor_device *)rt_device_find("spinand0");
rt_mtd_nand_check_block(mtd_dev, block);
rt_mtd_nand_erase_block(mtd_dev, block);
rt_mtd_nand_write(mtd_dev, page_addr + i, (const rt_uint8_t *)buffer, mtd_dev->page_size, RT_NULL, 0);
rt_mtd_nand_read(mtd_dev, page_addr + i, (rt_uint8_t *)buffer, mtd_dev->page_size, RT_NULL, 0);
```

<!-- cn PDF p.19 -->

spinand0 est un périphérique octet. rt_mtd_nand_check_block retourne true pour mauvais, false pour bons blocs. Les noms sources rt_mtd_nor_erase_block (unités: blocs) et rt_mtd_nor_write/read (octets, alignement de taille de page, généralement 2KB/4KB; consulter le manuel flash) ici; ces noms NOR sont conservés, non corrigés silencieusement. Les unités de table de partition RK sont 512B secteurs; convertir correctement.

<!-- cn PDF p.20 -->

#### 3.4.2 Mini FTL: API OTA/filesystem {#342-mini-ftl-otafilesystem-api}

<!-- cn PDF p.20 -->

Pour OTA, voir mini_ftl_test_one_flash_block dans spinand_test.c:

<!-- cn PDF p.20 -->

```text
rt_uint32_t block_size = mtd_dev->pages_per_block * mtd_dev->page_size;
mtd_dev = (struct rt_mtd_nor_device *)rt_device_find("spinand0");
mini_ftl_erase(mtd_dev, addr, block_size);
mini_ftl_write(mtd_dev, buffer, addr, block_size);
mini_ftl_read(mtd_dev, buffer, addr, block_size);
```

<!-- cn PDF p.20 -->

mini_ftl_erase: octets, blocage de l'alignement. mini_ftl_write: octets, alignement des pages; effacer avant d'écrire. mini_ftl_read: octets, alignement des pages. Pour OTA, aligner le tampon sur block_size et effectuer la vérification de l'effacement/écriture/lue en un seul appel; effacer la partition entière avant de mettre à jour les FatFs d'elm. RK Information de partition: rk_partition_list; GPT: dfs_part_list, actuellement sans information de nom.
Avec la configuration de partition, la partition racine nommée est enregistrée comme périphérique de bloc racine en utilisant Mini FTL pour un système de fichiers en lecture seule. Image clignotant seulement; aucun formatage en ligne.

<!-- cn PDF p.20 -->

#### 3.4.3 API du système de fichiers DHARA FTL {#343-dhara-ftl-filesystem-api}

<!-- cn PDF p.20 -->

Après la configuration de la partition, la dernière partition devient un périphérique de bloc du même nom utilisant DHARA FTL pour un système de fichiers en lecture/écriture. Le programmation d'image et le formatage en ligne sont pris en charge.

<!-- cn PDF p.20 -->

### 3.5 Systèmes de fichiers {#35-filesystems}

<!-- cn PDF p.20 -->

#### 3.5.1 Support des FatFs {#351-elm-fatfs-support}

<!-- cn PDF p.20 -->

Les mini-appareils de bloc FTL sont en lecture seule, montez FAT, prenez des images de firmware FAT et ne peuvent pas formater en ligne. DHARA FTL périphériques sont en lecture/écriture, montez FAT, nécessitent une image FAT enveloppée comme une image de firmware DHARA, et supportent le formatage en ligne.

<!-- cn PDF p.21 -->

##### 3.5.1.1 Partitions de montage {#3511-mount-partitions}

<!-- cn PDF p.21 -->

Avec CONFIG_RT_USING_DFS_MNTTABLE ajouter l'enregistrement dans mnt.c, p.ex. racine montée à /:

<!-- cn PDF p.21 -->

```text
const struct dfs_mount_tbl mount_table[] =
{
    {"root", "/", "elm", 0, 0},
    {0}
};
```

<!-- cn PDF p.21 -->

Pour une séquence de montage personnalisée :

<!-- cn PDF p.21 -->

```text
dfs_mount("root", "/", "elm", 0, 0)
```

<!-- cn PDF p.21 -->

Commande de montage & #160;:

<!-- cn PDF p.21 -->

```text
mount root / elm
```

<!-- cn PDF p.21 -->

##### 3.5.1.2 Formatage de partition en ligne {#3512-online-partition-formatting}

<!-- cn PDF p.21 -->

```text
mkfs -t elm userdata
```

<!-- cn PDF p.21 -->

racine est en lecture seule: montage seulement, aucun formatage en ligne.

<!-- cn PDF p.21 -->

##### 3.5.1.3 Préparer les images orme-fat hors ligne {#3513-prepare-elm-fat-images-offline}

<!-- cn PDF p.21 -->

Suivez ./bsp/rockchip/tools/mkroot.sh en utilisant mkfs.fat; set -S to page_size alignement, habituellement 2048/4096, selon le manuel NAND.

<!-- cn PDF p.21 -->

##### 3.5.1.4 Préparer les images DHARA hors ligne {#3514-prepare-dhara-images-offline}

<!-- cn PDF p.21 -->

Outil DHARA :

<!-- cn PDF p.21 -->

```text
Usage: ./dhara_utils <file_path> <flash_page_size> <num_blocks>
```

<!-- cn PDF p.21 -->

Exemple : image DHARA hors ligne FAT16, partition 504 blocs, taille de page NAND 2KB :

<!-- cn PDF p.21 -->

```text
mkfs.vfat -F 16 -s 1 -S 2048 fat.img
./rkbin/dhara_utils fat.img 2 504
```

<!-- cn PDF p.21 -->

Sortie: fat.img.dhara.

<!-- cn PDF p.22 -->

Pour la taille de la partition voir la planification de la partition.

<!-- cn PDF p.22 -->

### 3.6 pilote d ' essai {#36-test-driver}

<!-- cn PDF p.22 -->

#### 3.6.1 Configuration de base des essais {#361-basic-test-configuration}

<!-- cn PDF p.22 -->

```text
RT-Thread bsp test case  --->
    RT-Thread Common Test case  --->
        [*] Enable BSP Common TEST
        [*]   Enable BSP Common SPINAND TEST (NEW)
```

<!-- cn PDF p.22 -->

La configuration réussie expose spinand_test en msh:

<!-- cn PDF p.22 -->

```text
msh />spinand_test
1. spinand_test write <page_addr> <page_num>
2. spinand_test read <page_addr> <page_nun>
3. spinand_test erase <blk_addr>
4. spinand_test erase_all <blk_addr>
5. spinand_test stress <loop>
6. spinand_test bbt
7. spinand_test markbad <blk_addr>
8. spinand_test mini_ftl_test <byte_offset>
9. spinand_test part_list
like:
        spinand_test write 1024 1
        spinand_test read 1024 1
        spinand_test erase 16
        spinand_test erase_all 512
        spinand_test stress 5000
        spinand_test bbt
        spinand_test mini_ftl_test 67108864
        spinand_test part_list
```

<!-- cn PDF p.22 -->

#### 3.6.2 Pression de lecture/écriture flash_stress_test {#362-flash_stress_test-readwrite-stress}

<!-- cn PDF p.22 -->

Objectif : Stabilité NAND sous contrainte de lecture/écriture. Préparer 10 appareils cibles. Exemple zone d'essai : bloc flash offset 512 blocs, longueur 256 blocs flash.

<!-- cn PDF p.22 -->

1. Après le démarrage, utilisez spinand_test stress 5000 512 256 et assurez-vous d'une puissance ininterrompue tout au long du test.

<!-- cn PDF p.22 -->

2. Enregistrer les registres d'essai.

<!-- cn PDF p.22 -->

3. Passez si l'appareil fonctionne toujours normalement après 24 heures; sinon échouer.

<!-- cn PDF p.23 -->

#### 3.6.3 Perte de puissance anormale power_lost_test {#363-power_lost_test-abnormal-power-loss}

<!-- cn PDF p.23 -->

Objectif: robustesse contre les pertes de puissance anormales, particulièrement fréquentes dans les produits NAND sans batterie. Préparez 10 appareils cibles. Méthode:

<!-- cn PDF p.23 -->

1. Créer une charge de travail en copie de fichiers.

<!-- cn PDF p.23 -->

2. Réglez le cycle de puissance à 2 secondes, 3 secondes de repos : un cycle de 5 secondes pendant 8 heures, environ 5760 interruptions. Après chaque interruption, assurez-vous que l'appareil fonctionne et exécute l'opération de copie de fichiers dans les 5 secondes.

<!-- cn PDF p.23 -->

3. Enregistrer les registres d'essai.

<!-- cn PDF p.23 -->

4. La source dit de passer si l'opération reste normale après 24 heures, sinon échouer (ce qui est en conflit avec la durée de 8 heures ci-dessus; les deux valeurs de source sont conservées). Voir la section source de référence de perte de puissance anormale.

<!-- cn PDF p.23 -->

### 3.7 Dépannage {#37-troubleshooting}

<!-- cn PDF p.23 -->

#### 3.7.1 RK2118 accroche avec NAND activé {#371-rk2118-hangs-with-nand-enabled}

<!-- cn PDF p.23 -->

Symptôme :

<!-- cn PDF p.23 -->

```text
FW data_offset:2048
FW data_size:  195584
FW load_addr:  0x1060800
copy 1090000 20a200 400
hash_256 fail! ret:-1
MemBoot fali!

SoftReset...
```

<!-- cn PDF p.23 -->

Essayez de désactiver XIP :

<!-- cn PDF p.23 -->

```text
diff --git a/bsp/rockchip/rk2118/rtconfig.py b/bsp/rockchip/rk2118/rtconfig.py
index 2b6e696e2b..32b5117513 100644
--- a/bsp/rockchip/rk2118/rtconfig.py
+++ b/bsp/rockchip/rk2118/rtconfig.py
@@ -29,8 +29,8 @@ if os.getenv('RTT_EXEC_PATH'):
 #BUILD = 'debug'
 BUILD = 'release'

-XIP = 'Y'
-#XIP = 'N'
+#XIP = 'Y'
+XIP = 'N'
 if os.getenv('RTT_BUILD_XIP'):
     XIP = os.getenv('RTT_BUILD_XIP').upper()
```

<!-- cn PDF p.24 -->

#### 3.7.2 NAND ne supporte pas les mises à jour RK Firmware.img {#372-nand-does-not-support-rk-firmwareimg-updates}

<!-- cn PDF p.24 -->

RK Firmware.img pads espace de partition inutilisé avec zéros sauf la dernière partition peut être vide. Avec des images utiles inchangées, les partitions plus grandes augmentent considérablement le rembourrage. L'ensemble des données redondantes est porté en une seule mise à jour. NAND permet les mauvais blocs d'usine et nécessite un espace libre de partition pour les remplacements. Ainsi, un firmware -un rembourré se heurte à NAND; même un paquet unique doit être déballé et seulement des images par partition utiles écrites. Les programmeurs ne peuvent pas utiliser une image monolithique.

<!-- cn PDF p.24 -->

#### 3.7.3 Problèmes de perte de puissance NAND {#373-nand-power-loss-issues}

<!-- cn PDF p.24 -->

L'arrêt de puissance anormal contourne la désinitialisation normale et peut fonctionner NAND à une tension instable. Effacer/programme est principalement affecté : effacer prend plusieurs millisecondes, programmer des centaines de microsecondes. Un appareil 3V3 nécessite généralement au moins 2.7V ; consulter son manuel.
Deux types de défaillance : données incomplètes en cours d'écriture; erreurs aléatoires lorsque les commandes s'exécutent à tension instable.
La récupération de système de fichiers protège contre la corruption incomplète des données, bien que les données puissent être perdues. Pour les erreurs de tension instable:
- Les moniteurs PMIC VCC IO, réinitialisent généralement le processeur sous 2.91V afin que l'hôte arrête de délivrer effacer/écrire. La décharge périphérique devrait supporter la tension de fonctionnement autour de 1ms pour terminer la dernière opération.
- Reset IC fonctionne de la même façon, en détectant couramment sous 2.93V.
- RK NPOR surveille de la même façon VCCIO et réinstalle le processeur à son seuil.
Préférez les produits NAND à piles ou à puissance constante. Autrement, améliorez le matériel de sorte que le PNOR PMIC/Reset IC/RK détecte la chute de VCC IO et réinitialise le processeur avant que des commandes d'effacement/écriture basse tension ne se produisent.

<!-- cn PDF p.25 -->

Ajoutez la capacité suivante des cartes de démonstration RK afin que le flash NAND VCCIO reste valide, normalement pour tBERS (temps d'effacement du bloc). Éviter la perte de puissance pendant les opérations flash. Fournir des sauvegardes/récupération: copies firmware doubles; données critiques dans un système de fichiers en lecture seule; récupération pour les partitions de lecture/écriture endommagées ainsi une opération normale ou OTA reste possible.
Pour valider le timing, exécutez power_lost_test dans la charge de travail réelle et capturez VCC3V3/RESETn à perte de puissance :

<!-- cn PDF p.25 -->

![Chiffre de source chinois (p.25)](/docs/rockchip-rtthread-spiflash/assets/cn-p025-figure-01.webp)

* Chiffre de la source chinoise (p.25)*

<!-- cn PDF p.25 -->

L'oscilloscope doit montrer le déclencheur RESETn/Reset-IC (Y1), VCC3V3 tombant à 2V7 (Y2) et ΔY1Y2 temps. Répéter et analyser le plus petit intervalle. Sur RV1106 et similaires RKNPOR conceptions RESETn est interne, donc approximativement avec un GPIO maintenu haut plus une traction externe : la réinitialisation du CPU désactive le GPIO et la réinitialisation le conduit bas. Cette transition avoisine le moment de réinitialisation du CPU.

<!-- cn PDF p.26 -->

#### 3.7.4 Code de référence de la perte de puissance NAND {#374-nand-power-loss-reference-code}

<!-- cn PDF p.26 -->

```text
#include <dfs_file.h>

static void readwrite_test(void *param)
{
    int fd, size, len = 2048, loops = 0;
    char *pwrite, *pread;

    pwrite = rt_malloc(len);
    if (!pwrite) {
        rt_kprintf("malloc pwrite failed\n");
        return;
    }
    pread = rt_malloc(len);
    if (!pread) {
        rt_kprintf("malloc pread failed\n");
        rt_free(pwrite);
        return;
    }

    fd = open("/file_stress.txt", O_RDWR | O_CREAT);
    if (fd < 0)
    {
        rt_kprintf("%s open file failed\n", __func__);
        goto err_open;
    }

    while (1) {
        rt_kprintf("file_stress, loops=%d\n", loops);
        rt_memset(pwrite, loops & 0xff, len);

        lseek(fd, 0, SEEK_SET);
        write(fd, pwrite, len);
        lseek(fd, 0, SEEK_SET);
        size = read(fd, pread, len);
        if (size < 0) {
            break;
        }

        if (rt_memcmp(pwrite, pread, len)) {
            rt_kprintf("%s compare failed, %x\n", __func__, pread[0]);
            break;
        }
        loops++;
    }

    close(fd);
err_open:
    rt_free(pread);
    rt_free(pwrite);
}

void file_stress(void)
{
    rt_thread_t thread;

    thread = rt_thread_create("file_stresss",
                              readwrite_test, NULL,
                              2048,
                              21, 20);
    rt_thread_startup(thread);
}
```

{% endraw %}
