---
title: Rockchip RT-Thread SPI2APB Guide du développeur
description: Rockchip RT-Thread SPI2APB Developer Guide — V1.2.0
excerpt: Rockchip RT-Thread SPI2APB Developer Guide — V1.2.0
translation_key: 135-rockchip-rtthread-spi2apb
slug: 135-rockchip-rtthread-spi2apb
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: interfaces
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

Référence de la plate-forme Rockchip pour le SDK RK RT-Thread, couvrant RK2108/RK2118 (SPI2APB principalement RK2118). Le support de la carte ArmSoM est non confirmé; aucune validation matérielle n'a été effectuée. Vérifiez SoC, SDK/BSP, version RT-Thread, type de contrôleur, IOMUX, domaines de câblage et tension avant l'adaptation. Les commandes et les résultats de test sont des exemples sources, et non des mesures ArmSoM; aucune opération matérielle ou flash n'a été exécutée. Seul un original chinois est disponible; les quatre langues utilisent des chiffres de source chinois.

RK-KF-YF-498 · V1.2.0

[ArmSoM Docs](https://docs.armsom.org/) · [RT-Thread](https://github.com/RT-Thread/rt-thread)

<!-- cn PDF p.4 -->

## 1. Présentation {#1-introduction}

<!-- cn PDF p.4 -->

### 1.1 Notes importantes {#11-important-notes}

<!-- cn PDF p.4 -->

SPI2APB superpose un protocole propriétaire RK sur SPI standard, contrairement à la RK SPI plus générale sans ce protocole supplémentaire. Prendre cette distinction en compte lors de l'examen des schémas.

<!-- cn PDF p.4 -->

### 1.2 Fonctions du contrôleur {#12-controller-features}

<!-- cn PDF p.4 -->

Prise en charge des modes SPI 0/2 (mode 0 recommandé), transferts et interruptions 8 bits; lis/écrit des registres de contrôleur interne. LSB/MSB et Little Endian/Big Endian sont configurables. Seuls les transferts simplesx et le mode esclave sont supportés. Le maître SPI doit envoyer des données selon SPI2APB. Protocole de base : `<CMD-32bits> [ADDR-32bits] [DUMMY-32bits] [READ_BEGING-32bits] [DATA]`. Des protocoles spécifiques suivent.

<!-- cn PDF p.4 -->

| Fonctionnement | Protocole | CMD-32bits Petit Endien |
| --- | --- | --- |
| Lire les données | lire les données | &lt;0x00077&gt; &lt;ADDR&gt; &lt;DUMMY&gt; &lt;READ_BEGING&gt; &lt;DATA&gt; |
| Écrire les données | écrire des données | &lt;0x00000011&gt; &lt;ADDR&gt; &lt;DATA&gt; |
| Écrire interne REG0 | écrire msg reg0 | &lt;0x00010011&gt; &lt;DATA-32bits&gt; |
| Écrire interne REG1, déclenchement interruption | écrire msg reg1 | &lt;0x00020011&gt; &lt;DATA-32bits&gt; |
| État antérieur du transfert | État de la requête | &lt;0x000000ff&gt; &lt;DATA-32bits&gt; |
| Lire interne REG2 | requête msg reg2 | &lt;0x000001ff&gt; &lt;DATA-32bits&gt; |

<!-- cn PDF p.4 -->

[ADDR-32bits] est une adresse mémoire prise en charge par SPI2APB, habituellement SRAM/DRAM. [DUMMY-32bits] est libre et peut être 0. [READ_BEGING-32bits] est 0x000000AA. Pour les valeurs de retour d'état de requête voir -"Information sur le registre d'état" dans le chapitre TRM SPI2APB.

<!-- cn PDF p.5 -->

### 1.3 Caractéristiques de l ' interface {#13-interface-characteristics}

<!-- cn PDF p.5 -->

| SoC | Taux maximal |
| --- | --- |
| RK2118 | 50MHz |

<!-- cn PDF p.5 -->

Le taux maximal est théorique; le routage et la qualité des BPC influent sur le résultat réel, qui doit être mesuré.

<!-- cn PDF p.5 -->

## 2. Logiciels {#2-software}

<!-- cn PDF p.5 -->

### 2.1 Chemins de départ {#21-source-paths}

<!-- cn PDF p.5 -->

Code-cadre:

<!-- cn PDF p.5 -->

```text
components/drivers/include/drivers/spi.h
components/drivers/spi/spi_core.c
components/drivers/spi/spi_dev.c
```

<!-- cn PDF p.5 -->

Couche d'adaptation du pilote:

<!-- cn PDF p.5 -->

```text
bsp/rockchip/common/drivers/drv_spi2apb.c
bsp/rockchip/common/hal/lib/hal/src/hal_spi2apb.c
```

<!-- cn PDF p.5 -->

Commandes d'essai; les applications peuvent suivre ce pilote:

<!-- cn PDF p.5 -->

```text
bsp/rockchip-common/tests/spi2apb_test.c
```

<!-- cn PDF p.5 -->

### 2.2 Configuration {#22-configuration}

<!-- cn PDF p.5 -->

Activer l'option dont le nom inclut SPI2APB.

<!-- cn PDF p.5 -->

```text
RT-Thread bsp drivers  --->
    RT-Thread rockchip "project" drivers  --->
        [*] Enable SPI
        [*]   Enable SPI0 (SPI2APB)
        [ ]   Enable SPI1
        [ ]   Enable SPI2
```

<!-- cn PDF p.5 -->

Configurez le niveau de la carte iomux.

<!-- cn PDF p.6 -->

### 2.3 Configuration d'utilisation {#23-usage-configuration}

<!-- cn PDF p.6 -->

Par défaut : LSB, Little Endian. Exemple de modification dans drv_spi2apb.c :

<!-- cn PDF p.6 -->

```text
diff --git a/bsp/rockchip/common/drivers/drv_spi2apb.c b/bsp/rockchip/common/drivers/drv_spi2apb.c
index 15045270fe..ef055d8d03 100644
--- a/bsp/rockchip/common/drivers/drv_spi2apb.c
+++ b/bsp/rockchip/common/drivers/drv_spi2apb.c
@@ -45,7 +45,7 @@ struct rockchip_spi2apb

 static struct rockchip_spi2apb rk_spi2apb =
 {
-    .device.config.mode = (SPI2APB_LITTLE_ENDIAN | SPI2APB_LSB),
+    .device.config.mode = (SPI2APB_LITTLE_ENDIAN | SPI2APB_MSB),
     .device.config.clock_polarity = SPI2APB_TXCP_INVERT,
     .base = SPI2APB,
     .irq = SPISLV0_IRQn,
```

<!-- cn PDF p.6 -->

Seules les modifications LSB/MSB sont recommandées; gardez les autres valeurs par défaut.

<!-- cn PDF p.6 -->

## 3. Essais {#3-testing}

<!-- cn PDF p.6 -->

### 3.1 Configuration {#31-configuration}

<!-- cn PDF p.6 -->

```text
RT-Thread bsp test case  --->
    [*] RT-Thread Common Test case  --->
        [*] Enable BSP Common TEST
        [*]  Enable BSP Common SPI2APB TEST
```

<!-- cn PDF p.6 -->

### 3.2 Commandes d ' essai {#32-test-commands}

<!-- cn PDF p.6 -->

```text
spi2apb_test config spi2apb 1 2         # <mode> <polarity>
spi2apb_test cb spi2apb                 # 注册 SPI2APB->REG1 中断回调
spi2apb_test read spi2apb 0             # 读取 SPI2APB->REG0 信息，建议调试方式，先主 设备端参考 'write msg reg0' 协议写，后从设备端执行该命令读
spi2apb_test read spi2apb 1             # 读取 SPI2APB->REG1 信息，建议调试方式，先主 端参考 'write msg reg1' 协议写，后从端执行该命令读
spi2apb_test query spi2apb              # 读取 SPI2APB->SR 信息
spi2apb_test write spi2apb 0x12345678   # 写入 SPI2APB->REG2 信息，建议调试方式，先从 端执行该命令，后主端参考 'query msg reg2' 协议读
```

<!-- cn PDF p.7 -->

Maître = maître SPI; esclave = RK SPI2APB esclave. Mode configurable: bit0 0-LSB/1-MSB; bit1 0-LittleEndian/1-BigEndian. La polarité configurable est uniquement pour le débogage; conserver la normale TX invert/RX en utilisation réelle, c'est-à-dire la polarité =

<!-- cn PDF p.7 -->

2. bit0: 0-RX normal, 1-RX inversé; bit1: 0-TX normal, 1-TX inversé.

<!-- cn PDF p.7 -->

## 4. Intégration des applications {#4-application-integration}

<!-- cn PDF p.7 -->

Les deux pairs doivent mettre en œuvre les informations de flux de données et de contrôle selon SPI2APB. Le code d'application et les pilotes du côté Master peuvent être développés à partir du code de référence RK. Emplacement de la source cité par l'original: matériaux de développement SPI — projet FAE — Rockchip Redmine (rock-chips.com).

<!-- cn PDF p.7 -->

### 4.1 Architecture de base {#41-basic-architecture}

<!-- cn PDF p.7 -->

![Chiffre de la source chinoise (p.7)](/assets/localized/figures/en/06a9e66879ea264e7f54.webp)

* Chiffre de la source chinoise (p.7)*

Figure API/transposition de séquence (identificateurs originaux et numérotation; code non exécutable)

```text
spidev_rkspi2apb_app -> spidev_rkspi2apb.c -> SPI driver -> spi master
spi2apb_test.c <-> SPI2APB RTOS driver -> SPI2APB IP -> spi2apb slave
SPI2APB IP -> SRAM
```

<!-- cn PDF p.7 -->

Exemple : RV1106 SPI master connecté à RK2118 SPI2APB. Composantes de la source:

<!-- cn PDF p.8 -->

| Calque | Maître (Linux 5.10) | Esclave (HAL + RTOS) |
| --- | --- | --- |
| Demande | spidev_rkspi2apb_app: ioctl/read/write | test_spi2apb.c: REG |
| pilote de noyau | spidev_rkspi2apb.c: SPI2APB ioctl/read/write |  |
| pilote de contrôleur | spi-rockchip.c | drv_spi2apb.c hal_spi2apb.c |
| Contrôleur | maître de spi | spi2apb esclave |

<!-- cn PDF p.8 -->

Interface ioctl spidev_rkspi2apb.c :

<!-- cn PDF p.8 -->

```text
#define SPIDEV_RKSPI2APB_GET_DEV_STATE      _IOR(SPIDEV_RKSPI2APB_BASE, 0, __u32)
/* 参考 'query msg reg2' 协议 */
#define SPIDEV_RKSPI2APB_SET_DST_ADDR       _IOW(SPIDEV_RKSPI2APB_BASE, 1, __u32)
/* 设置传输的目标内存地址，指向从设备端内存地址 */
#define SPIDEV_RKSPI2APB_SEND_MSG       _IOW(SPIDEV_RKSPI2APB_BASE, 2, __u32) /* 参考 'write msg reg0' 协议 */
#define SPIDEV_RKSPI2APB_INT_REQ        _IOW(SPIDEV_RKSPI2APB_BASE, 3, __u32) /* 参考 'write msg reg1' 协议 */
```

<!-- cn PDF p.8 -->

Lire/écrire dans spidev_rkspi2apbc.c (orthographe source):

<!-- cn PDF p.8 -->

```text
write(spidev_fd, buffer_w, size); /* 参考 'write data' 协议，addr 由 ioctl SPIDEV_RKSPI2APB_SET_DST_ADDR 设定 */
read(spidev_fd, buffer_r, size); /* 参考 'read data' 协议，addr 由 ioctl SPIDEV_RKSPI2APB_SET_DST_ADDR 设定 */
```

<!-- cn PDF p.8 -->

Accord d'adresse cible : préréglage est recommandé. Réservez une adresse SRAM connue sur l'esclave ; placez-la sur le maître avec ioctl SPIDEV_RKSPI2APB_SET_DST_ADDR. RT-Thread réserve généralement la mémoire par __spi2apb_buffer_start_ dans le script du linker. Alternativement, assignez SRAM sur l'esclave et implémentez un échange personnalisé pour envoyer son adresse au maître, comme dans la séquence ci-dessous.

<!-- cn PDF p.9 -->

![Chiffre de la source chinoise (p.9)](/docs/rockchip-rtthread-spi2apb/assets/cn-p009-figure-01.webp)

* Chiffre de la source chinoise (p.9)*

Figure API/transposition de séquence (identificateurs originaux et numérotation; code non exécutable)

```text
SPI Master APP -> ioctl SPIDEV_RKSPI2APB_INT_REQ -> SPI master
SPI master -> write reg1 -> SPI2APB slave -> interrupt call back -> SPI2APB APP
SPI2APB APP -> write address info to reg2 -> SPI2APB slave
SPI Master APP -> ioctl SPIDEV_RKSPI2APB_GET_DEV_STATE -> read reg2
```

<!-- cn PDF p.9 -->

### 4.2 Service d'objets Flash {#42-flash-object-service}

<!-- cn PDF p.9 -->

Flash Object transporte les requêtes par spi/spi2abb afin que le maître SPI puisse lire/écrire le SPI NOR attaché à l'esclave SPI2APB.

<!-- cn PDF p.9 -->

#### 4.2.1 Architecture de base {#421-basic-architecture}

<!-- cn PDF p.9 -->

![Chiffre de la source chinoise (p.9)](/assets/localized/figures/en/9d506de7ee965d31eb66.webp)

* Chiffre de la source chinoise (p.9)*

Figure API/transposition de séquence (identificateurs originaux et numérotation; code non exécutable)

```text
spi2apb_flash_obj_mst.c -> drv_spi.c -> spi master
spi2apb_test.c -> SRAM_SPI2APB_BASE
spi2apb slave <-> SRAM_SPI2APB_BASE <-> spinor
```

<!-- cn PDF p.9 -->

NOR séquence de lecture éclair:

<!-- cn PDF p.10 -->

![Chiffre de source chinois (p.10)](/docs/rockchip-rtthread-spi2apb/assets/cn-p010-figure-01.webp)

* Chiffre de la source chinoise (p.10)*

Figure API/transposition de séquence (identificateurs originaux et numérotation; code non exécutable)

```text
1. cmd (CMD_READ)
2. write reg1
3. set reg2 (SLAVE_BUSY)
4. rt_mtd_nor_read
5. set reg (SLAVE_SUCCESS)
6. wait status (SLAVE_SUCCESS)
7. read data
8. read data
```

<!-- cn PDF p.10 -->

NOR séquence d'écriture flash:

<!-- cn PDF p.10 -->

![Chiffre de source chinois (p.10)](/docs/rockchip-rtthread-spi2apb/assets/cn-p010-figure-02.webp)

* Chiffre de la source chinoise (p.10)*

Figure API/transposition de séquence (identificateurs originaux et numérotation; code non exécutable)

```text
1. write data
2. write data
3. cmd (CMD_PROG)
4. write reg1
5. set reg2 (SLAVE_BUSY)
6. rt_mtd_nor_erase/write
6. set reg (SLAVE_SUCCESS)
7. wait status (SLAVE_SUCCESS)
```

<!-- cn PDF p.10 -->

#### 4.2.2 Interfaces {#422-interfaces}

<!-- cn PDF p.10 -->

Interface maître flash_obj :

<!-- cn PDF p.10 -->

```text
rt_err_t spi2apb_flash_obj_mst_init(struct rt_spi_device *spi_device);
/**
  * @brief  Write sector from remote spinor device.
  * @param  sec: pointer to spinor 4KB sector offset.
  * @param  buffer: data buffer.
  * @return rt_err_t
  */
rt_err_t spi2apb_flash_obj_mst_write_sector(rt_uint32_t sec, void *buffer);
/**
  * @brief  Read sector from remote spinor device.
  * @param  sec: pointer to spinor 4KB sector offset.
  * @param  buffer: data buffer.
  * @return rt_err_t
  */
rt_err_t spi2apb_flash_obj_mst_read_sector(rt_uint32_t sec, void *buffer);
```

<!-- cn PDF p.10 -->

Interface d'emballage maître flash_obj SPI2APB :

<!-- cn PDF p.10 -->

```text
/**
  * @brief  Write data to remote sram by spi2apb interface.
  * @param  addr: pointer to remote sram address.
  * @param  buffer: data buffer.
  * @param  size: data size.
  * @param  trigger: if valid write spi2apb reg1 to trigger a interrupt.
  * @return rt_err_t
  */
static rt_err_t spi2apb_flash_obj_mst_spi2apb_progsram(uint32_t addr, uint8_t
*buffer, uint32_t size, uint32_t trigger);
/**
  * @brief  Read data from remote sram by spi2apb interface.
  * @param  addr: pointer to remote sram address.
  * @param  buffer: data buffer.
  * @param  size: data size.
  * @param  trigger: if valid write spi2apb reg1 to trigger a interrupt.
  * @return rt_err_t
  */
static rt_err_t spi2apb_flash_obj_mst_spi2apb_readsram(uint32_t addr, uint8_t
*buffer, uint32_t size, uint32_t trigger);
/**
  * @brief  Write msg reg in spi2apb.
  * @param  index: reg index.
  * @param  val: reg value.
  * @param  status: if valid check write success.
  * @return rt_err_t
  */
static rt_err_t spi2apb_flash_obj_mst_spi2apb_writemsg(uint8_t index, uint32_t
value, bool status);
/**
  * @brief  Query msg reg2 in spi2apb.
  * @return rt_err_t
  */
static uint32_t spi2apb_flash_obj_mst_spi2apb_querymsg(void);
/**
  * @brief  Query state abort last transmission.
  * @return uint32_t status.
  */
static uint32_t spi2apb_flash_obj_mst_spi2apb_querystatus(void);
```

<!-- cn PDF p.11 -->

Interface d'esclaves flash_obj :

<!-- cn PDF p.11 -->

```text
rt_err_t spi_test_spi2apb_flash_obj_init(void);
static void spi_test_spi2apb_flash_obj_work(struct rt_work *work, void
*work_data);
rt_err_t spi_test_spi2apb_flash_obj_write(rt_uint8_t index, rt_uint16_t addr,
void *buffer);
rt_err_t spi_test_spi2apb_flash_obj_read(rt_uint8_t index, rt_uint16_t addr, void
*buffer);
rt_err_t spi_test_spi2apb_flash_obj_set_status(rt_uint8_t index, rt_uint8_t
status);
```

<!-- cn PDF p.11 -->

Après initialisation, enregistrez le callback d'interruption SPI2APB. La rég1 de la moitié inférieure de la tâche analyse les transactions, effectue la lecture/écriture des spinors et définit les bits d'état-machine.

<!-- cn PDF p.12 -->

#### 4.2.3 Configuration Flash obj {#423-flash-obj-configuration}

<!-- cn PDF p.12 -->

```text
CONFIG_RT_USING_COMMON_TEST_SPI2APB_FLASH_OBJ = y
```

<!-- cn PDF p.12 -->

#### 4.2.4 Commandes de test Flash obj {#424-flash-obj-test-commands}

<!-- cn PDF p.12 -->

Commandes d'esclaves flash_obj :

<!-- cn PDF p.12 -->

```text
spi2apb_test flash_obj spi2apb
```

<!-- cn PDF p.12 -->

Commandes maître flash_obj :

<!-- cn PDF p.12 -->

```text
1. spi2apb_flash_obj_mst spi2apb_progsram <spi_dev> <size>
2. spi2apb_flash_obj_mst spi2apb_readsram <spi_dev> <size>
3. spi2apb_flash_obj_mst spi2apb_writemsg <spi_dev> <reg> <val>
4. spi2apb_flash_obj_mst spi2apb_querymsg <spi_dev>
5. spi2apb_flash_obj_mst write_sector <spi_dev> <sector> <val> <loops>
6. spi2apb_flash_obj_mst read_sector <spi_dev> <sector> <loops>
7. spi2apb_flash_obj_mst stress <spi_dev> <sector> <n_sec>
like:
        spi2apb_flash_obj_mst spi2apb_progsram spi1_0 32
        spi2apb_flash_obj_mst spi2apb_readsram spi1_0 32
        spi2apb_flash_obj_mst spi2apb_writemsg spi1_0 1 55
        spi2apb_flash_obj_mst spi2apb_querymsg spi1_0
        spi2apb_flash_obj_mst write_sector spi1_0 512 1 10
        spi2apb_flash_obj_mst read_sector spi1_0 512 10
        spi2apb_flash_obj_mst stress spi1_0 512 32
```

<!-- cn PDF p.12 -->

spi2apb_progsram utilise SPI2APB données écrites; après avoir écrit, écrire msg reg1 déclenche l'interruption SPI2APB. spi2apb_readsram utilise les données de lecture, d'abord attendre l'état de rég2 SPI2APB_FLASH_OBJ_CMD_READ_SRAM_READY. spi2apb_writemsg utilise écrire msg reg0/1; spi2apb_querymsg utilise lire msg reg2. write_sector écrit le flash NOR; read_sector lit le flash NOR; le stress écrit ensuite le retour pour le test de stress. Les trois utilisent une unité sectorielle 4KB.

<!-- cn PDF p.12 -->

## 5. Dépannage {#5-troubleshooting}

<!-- cn PDF p.12 -->

### 5.1 Défaut de transfert SPI2APB {#51-spi2apb-transfer-failure}

<!-- cn PDF p.12 -->

Après -Testing, configurer le mode SPI 0, lsb, little-endian et enregistrer le callback:

<!-- cn PDF p.13 -->

```text
spi2apb_test config spi2apb 1 2
spi2apb_test cb spi2apb
```

<!-- cn PDF p.13 -->

Le maître doit suivre le protocole de transfert de données. Essayez d'abord d'écrire reg1 pour déclencher l'interruption SPI2APB. Vérifiez le terrain commun, csn/heure valide sur un oscilloscope, le câblage esclave et les résistances 0-.
Pour les données reçues incorrectement, réduire la vitesse. Vérifiez si le LSB/MSB ou l'endianité sont différents. Si seulement certaines données sont valides et que le motif est corrélé avec la taille de la ligne de cache, l'esclave a probablement omis les opérations de cohérence du cache autour de l'accès aux données : normalement invalide après le transfert de lecture et rinçage avant le transfert d'écriture. Si le tampon de lecture a été nettoyé ou écrit au préalable, rincer avant le transfert aussi.


## Liens techniques depuis la source {#technical-links-from-the-source}

- [Référence PDF 1](https://redmine.rock-chips.com/documents/125)

{% endraw %}
