---
title: Guide du développeur de l'IPS pour puces de roche RT
description: Guide du développeur de l'IPS Rockchip RT-Thread — V2.2.0
excerpt: Guide du développeur de l'IPS Rockchip RT-Thread — V2.2.0
translation_key: 134-rockchip-rtthread-spi
slug: 134-rockchip-rtthread-spi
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

RK-KF-YF-093 · V2.2.0

[ArmSoM Docs](https://docs.armsom.org/) · [RT-Thread](https://github.com/RT-Thread/rt-thread)

<!-- cn PDF p.4 -->

## 1. Caractéristiques SPI Rockchip {#1-rockchip-spi-features}

<!-- cn PDF p.4 -->

### 1.1 Fonctions du contrôleur SPI {#11-spi-controller-features}

<!-- cn PDF p.4 -->

SPI (Interface périphérique sérielle).
- Le mode maître supporte les modes SPI 0/1/2/3; les modes esclaves 0/1/2/3. Le mode 0 est recommandé pour que l'opération esclave atteigne le taux le plus élevé.
- Habituellement, deux puces sélectionnent; transferts 8 bits et 16 bits.
- Modes de transfert d'interruption et de DMA; profondeur FIFO 32 ou 64.
- Résumage maître configurable RSD.
- Mode esclave; certains puces supportent l'échantillonnage en mode esclave.
- La configuration LSB/MSB et l'endianité.
- Certaines puces fournissent une détection cs inactive, générant une interruption lorsque CS est libéré.
- Transmission MOSI/MOSI à quatre fils (formulaire de la source): entrée MOSI/MISO maître; sortie MISO esclave/MOSI entrée.

<!-- cn PDF p.4 -->

### 1.2 Caractéristiques de l'interface SPI {#12-spi-interface-characteristics}

<!-- cn PDF p.4 -->

| SoC | Maître max | Esclave max | FIFO TX/RX | Rx Unité de retard d'échantillonnage |
| --- | --- | --- | --- | --- |
| RK2108 | 50MHz | 16MHz | 64 | \ |
| RK2118 | 50MHz | 50MHz (mode SPI 0) | 64 | 5ns |

<!-- cn PDF p.4 -->

Le taux d'interface maximal est théorique; le routage des appareils et la qualité des PCB l'affectent, de sorte que la mesure réelle régit. Sur certaines plateformes, la stratégie de PLL ne peut pas se diviser exactement à la limite; utiliser le taux divisé le plus élevé possible. Pour Rx Sample Delay voir -Configuration du délai de lecture-échantillonnage.

<!-- cn PDF p.4 -->

### 1.3 Notes sur l'opération d'esclaves SPI {#13-notes-on-spi-slave-operation}

<!-- cn PDF p.4 -->

#### 1.3.1 SPI2APB {#131-spi2apb}

<!-- cn PDF p.4 -->

Ce document concerne RK SPI, une IP différente de RK SPI2APB. RK SPI prend en charge les modes maître/esclave, sans un format de données esclave requis. RK SPI2APB prend en charge uniquement le mode esclave et nécessite un format de transfert fixe.

<!-- cn PDF p.5 -->

Pour SPI2APB, p.ex. RK2118 SPI0 (SPI2APB), consultez le chapitre SPI2APB et Rockchip_Developer_Guide_RT-Thread_SPI2APB.

<!-- cn PDF p.5 -->

#### 1.3.2 Séquence de transfert {#132-transfer-sequence}

<!-- cn PDF p.5 -->

Séquence de transfert d'esclaves RK SPI :

<!-- cn PDF p.5 -->

![Chiffre de source chinois (p.5)](/assets/localized/figures/en/30d4be675e78028c3a33.webp)

* Chiffre de la source chinoise (p.5)*

<!-- cn PDF p.5 -->

Côté esclave:
1. La couche utilisateur appelle l'interface de transfert. Les transferts simples en lecture seule/écriture seule et duplex complet sont pris en charge ; une longueur de transfert doit être spécifiée.
2. Attendez le transfert, avec un comportement de maître correspondant. Après la configuration de l'enregistrement, le contrôleur attend le maître distant. L'interface de transfert doit être appelée à nouveau pour chaque transfert d'esclaves. Considérez l'intervalle maximum Tgap(max) sous RT-Thread; le maître doit attendre au moins cet intervalle. La charge réelle d'application varie, donc aucune valeur théorique recommandée n'est fournie : mesurez-la. Un signal optionnel fournit une notification en temps réel; voir -Ajouter un signal SPI prêt à l'emploi.
3. Recevez les données. Pour des longueurs supérieures à la moitié du TX/RX FIFO, le logiciel utilise automatiquement DMA pour éviter les jitters de transfert. Pour les longueurs ne dépassant pas la moitié de la FIFO, elle utilise le transfert IRQ.
4. Retour de l'interface. Le transfert de durée fixe (par défaut) ignore la libération de CS et ne retourne qu'après réception du montant demandé, sinon le blocage. Le transfert flexible détecte la libération et le retour de CS lorsque CS est libéré tôt ou que le montant configuré est reçu, sinon bloquer. Voir sa configuration ci-dessous.

Côté maître:
1. La couche utilisateur appelle l'interface de transfert.
2. En option, attendez pour être prêt. Correspondez à l'esclave Tgap(max), empêchant deux transferts dans Tgap. Si l'esclave supporte un signal prêt, configurez une interruption de la bordure montante, marquez prêt valide et invalidez-le après le transfert.
3. Le contrôleur lance le transfert.

<!-- cn PDF p.6 -->

#### 1.3.3 Calendrier des transferts {#133-transfer-timing}

<!-- cn PDF p.6 -->

![Chiffre de source chinois (p.6)](/docs/rockchip-rtthread-spi/assets/cn-p006-figure-01.webp)

* Chiffre de la source chinoise (p.6)*

<!-- cn PDF p.6 -->

Étape 1: appel d'interface utilisateur-couche. Étape 2: signal prêt (facultatif). Étape 3: attendre le transfert. Étape 4: transfert de données. Étape 5: retour de l'interface.

<!-- cn PDF p.6 -->

#### 1.3.4 Transferts de durée flexible {#134-flexible-length-transfers}

<!-- cn PDF p.6 -->

Le SDK RK par défaut pour les transferts d'esclaves SPI de longueur fixe : après que l'interface ait défini une longueur, il ne retourne qu'après avoir reçu ce montant, sinon en attendant indéfiniment. Mode Flexible-longueur renvoie le montant effectivement transféré après l'arrivée de la longueur configurée complète ou CS est libéré avant la fin. Ceci repose sur l'activation de la fonctionnalité matérielle inactive de l'esclave cs, qui détecte la version CS. La prise en charge est listée ci-dessous.

<!-- cn PDF p.6 -->

| SoC | cs inactifs | Longueur flexible |
| --- | --- | --- |
| RK2108 | Pris en charge | Non adapté |
| RK2118 | Pris en charge | BURST_SIZE=1: 25MHz; BURST_SIZE=2: 50MHz (max) |

<!-- cn PDF p.6 -->

Voir la configuration de -Contrôleur. En plus de permettre la fonctionnalité, choisissez la taille de l'éclatement:
- La taille de rupture réduite réduit l'efficacité du SPI/bus et peut perdre des paquets esclaves, mais impose moins de contraintes de longueur maître. RK2118 avec la taille de rupture 1 supporte master sclk seulement jusqu'à 25MHz; au-dessus des paquets 25MHz peuvent être perdus, mais la longueur de maître est illimitée.
- La taille de rupture plus grande améliore l'efficacité et supporte le taux d'IO, avec des contraintes plus strictes de longueur de maître. RK2118 taille de rupture 2 supporte maître sclk 50MHz et nécessite un alignement de 2 octets.

<!-- cn PDF p.7 -->

## 2. Logiciels {#2-software}

<!-- cn PDF p.7 -->

### 2.1 Chemins de départ {#21-source-paths}

<!-- cn PDF p.7 -->

Code-cadre:

<!-- cn PDF p.7 -->

```text
components/drivers/include/drivers/spi.h
components/drivers/spi/spi_core.c
components/drivers/spi/spi_dev.c
components/drivers/spi/qspi_core.c
```

<!-- cn PDF p.7 -->

Couche d'adaptation du pilote:

<!-- cn PDF p.7 -->

```text
bsp/rockchip-common/drivers/drv_spi.c
bsp/rockchip-common/drivers/drv_spi.h
```

<!-- cn PDF p.7 -->

Commandes de test; les applications peuvent suivre ce pilote:

<!-- cn PDF p.7 -->

```text
bsp/rockchip-common/tests/spi_test.c
```

<!-- cn PDF p.7 -->

### 2.2 Configuration {#22-configuration}

<!-- cn PDF p.7 -->

#### 2.2.1 Configuration du contrôleur {#221-controller-configuration}

<!-- cn PDF p.7 -->

Activer la configuration; /dev/spi0.2 les périphériques sont créés.

<!-- cn PDF p.7 -->

```text
RT-Thread bsp drivers  --->
    RT-Thread rockchip "project" drivers  --->
        [*] Enable SPI
        [ ]   Enable SPI0 (SPI2APB)
        [*]   Enable SPI1
        [*]   Enable SPI2
        [*] Support stop SPI slave transmission when cs inactive
              Enable SPI Slave flexible length  --->
```

<!-- cn PDF p.7 -->

RT_USING_SPI_SLAVE_FLEXIBLE_LENGTH permet le transfert de longueur flexible; voir cette section. RT_USING_SLAVE_DMA_RX_BURST_SIZE définit sa taille de rupture DMA, expliquée dans la même section. Les transferts de longueur flexible utilisent DMA par défaut, de sorte que les tampons et les longueurs de couche supérieure doivent s'aligner sur la taille de la ligne de cache. SPI0 (SPI2APB) désigne un contrôleur SPI2APB, non pas RK SPI; voir Rockchip_Developer_Guide_RT-Thread_SPI2APB.

<!-- cn PDF p.8 -->

#### 2.2.2 Configuration du conseil {#222-board-configuration}

<!-- cn PDF p.8 -->

Assurez-vous que la configuration de SPI iomux au niveau de la carte a été ajoutée.

<!-- cn PDF p.8 -->

### 2.3 Configuration d'utilisation de l'IPS {#23-spi-usage-configuration}

<!-- cn PDF p.8 -->

Paramètres: comme MASTER le contrôleur SPI prend en charge 0–50MHz (certaines plates-formes permettent des fréquences plus élevées); comme SLAVE la source spécifie 0–50MHz et dit pour configurer le taux le plus élevé pour la compatibilité avec les maîtres de différents taux. rt_spi_configure() définit la fréquence, le mode et la largeur de transfert.

<!-- cn PDF p.8 -->

```text
#define RT_SPI_CPHA     (1<<0)                             /* bit[0]:CPHA, clock phase */
#define RT_SPI_CPOL     (1<<1)                             /* bit[1]:CPOL, clock polarity */

#define RT_SPI_LSB      (0<<2)                             /* bit[2]: 0-LSB */
#define RT_SPI_MSB      (1<<2)                             /* bit[2]: 1-MSB */

#define RT_SPI_MASTER   (0<<3)                             /* SPI master device */
#define RT_SPI_SLAVE    (1<<3)                             /* SPI slave device */

#define RT_SPI_MODE_0       (0 | 0)                        /* CPOL = 0, CPHA = 0 */
#define RT_SPI_MODE_1       (0 | RT_SPI_CPHA)              /* CPOL = 0, CPHA = 1 */
#define RT_SPI_MODE_2       (RT_SPI_CPOL | 0)              /* CPOL = 1, CPHA = 0 */
#define RT_SPI_MODE_3       (RT_SPI_CPOL | RT_SPI_CPHA)    /* CPOL = 1, CPHA = 1 */
```

<!-- cn PDF p.8 -->

Paramètres supportés par l'extension RK de RT-Thread:

<!-- cn PDF p.8 -->

```text
#define RK_SPI_RESERVED_RSD_0     (0)
#define RK_SPI_RESERVED_RSD_1     (1)
#define RK_SPI_RESERVED_RSD_2     (2)
#define RK_SPI_RESERVED_RSD_3     (3)
#define RK_SPI_RESERVED_RSD_MASK  (3)
```

<!-- cn PDF p.8 -->

Pour RSD voir -Configuration du délai de lecture-échantillonnage. Inclure drv_spi.h. Exemple de configuration :

<!-- cn PDF p.8 -->

```text
#include <drivers/spi.h>
#include "drv_spi.h"
struct rt_spi_configuration cfg;
struct rt_spi_device *spi_device = RT_NULL;

spi_device = (struct rt_spi_device *)rt_device_find("spi2_0");
if (spi_device ==  RT_NULL)
{
    rt_kprintf("Did not find device\n");
    return;
}

cfg.data_width = 8; /* 配置8bits传输模式 */
cfg.mode = RT_SPI_MASTER | RT_SPI_MSB | RT_SPI_MODE_0;
cfg.max_hz = 20 * 1000 * 1000; /* 配置频率 20Mhz */
spi_device->config.reserved = RT_SPI_RESERVED_RSD_1; /* 配置 rx sample delay 1 级 */
rt_spi_configure(spi_device, &cfg); /* 配置 SPI*/
```

<!-- cn PDF p.9 -->

## 3. Essais SPI {#3-spi-testing}

<!-- cn PDF p.9 -->

### 3.1 Configuration {#31-configuration}

<!-- cn PDF p.9 -->

```text
RT-Thread bsp test case  --->
    [*] RT-Thread Common Test case  --->
        [*] Enable BSP Common TEST
        [*]  Enable BSP Common SPI TEST
```

<!-- cn PDF p.9 -->

### 3.2 Commandes d ' essai {#32-test-commands}

<!-- cn PDF p.9 -->

```text
msh >spi_test
1. spi_test config <spi_device> <is_slave> <spi_mode> <is_msb> <speed>
<data_width>
2. spi_test read   <spi_device> <loops> <size>
3. spi_test write  <spi_device> <loops> <size>
4. spi_test duplex <spi_device> <loops> <size>
5. spi_test cs     <spi_device> <cs_state:1-take, 0-release>
6. spi_test bus    <spi_device> <bus_state:1-take, 0-release>
7. spi_test rate   <spi_device>
8. spi_test loop_thread   <spi_device> <loops> <size> <gap_ms> <random_pattern>
like:
        spi_test config spi1_0 0 3 0 24000000
        spi_test read   spi1_0 1 256
        spi_test write  spi1_0 1 256
        spi_test duplex spi1_0 1 256
        spi_test cs     spi1_0 1
        spi_test bus    spi1_0 1
        spi_test rate   spi1_0
        spi_test loop_thread   spi1_0 1 256 10 1
```

<!-- cn PDF p.10 -->

random_pattern: 0 = séquence incrémentale, 1 = séquence aléatoire. boucles: nombre de répétitions de la même opération.

<!-- cn PDF p.10 -->

### 3.3 Exemples d ' essais {#33-test-examples}

<!-- cn PDF p.10 -->

#### 3.3.1 Retour en boucle {#331-loopback}

<!-- cn PDF p.10 -->

Court MOSI vers MISO et utiliser le transfert duplex complet: spi1_0, master_mode, spi_mode_3, lsb, 24MHz.

<!-- cn PDF p.10 -->

```text
spi_test config spi1_0 0 3 0 24000000 8
spi_test duplex spi1_0 1 256
```

<!-- cn PDF p.10 -->

Un test d'impressions en boucle ratée : MISO n'a pas reçu de données MOSI valides, donc la comparaison a échoué. Aucune sortie d'erreur ne signifie succès. Ce test est recommandé pour vérifier le fonctionnement correct du contrôleur en mode maître.

<!-- cn PDF p.10 -->

#### 3.3.2 Mesure des taux {#332-rate-measurement}

<!-- cn PDF p.10 -->

Configurez spi1_0, master_mode, spi_mode_3, lsb, 50MHz.

<!-- cn PDF p.10 -->

```text
spi_test config spi1_0 0 3 0 50000000 8
spi_test rate   spi1_0
```

<!-- cn PDF p.10 -->

#### 3.3.3 Interconnexion des appareils {#333-device-interconnection}

<!-- cn PDF p.10 -->

Démon esclave SPI: spi2_0, slave_mode, spi_mode_3, lsb, 50MHz. Transférer 10 boucles de 256B sans retard inter-transfert, séquence incrémentale (le pair doit également l'utiliser).

<!-- cn PDF p.10 -->

```text
spi_test config spi2_0 1 3 0 50000000 8
spi_test duplex_thread spi2_0 10 256 0 0
```

<!-- cn PDF p.10 -->

Processus de test maître SPI : spi1_0, master_mode, spi_mode_3, lsb, 50MHz. 10 boucles de 256B; attendez 10 ms entre les transferts pour les esclaves prêts; séquence incrémentale sur les deux pairs.

<!-- cn PDF p.10 -->

```text
spi_test config spi1_0 0 3 0 50000000 8
spi_test duplex_thread spi1_0 10 256 10 0
```

<!-- cn PDF p.11 -->

#### 3.3.4 Essai de signalisation {#334-signal-test}

<!-- cn PDF p.11 -->

Connectez les signaux SPI, avec MOSI à MOSI, et le terrain commun. Exécutez les commandes dans l'ordre : esclave d'abord, puis maître. Démon esclave : spi2_0, slave_mode, spi_mode_3, lsb, 50MHz. 100000000 boucles de 4096B, aucun délai entre les transferts, séquence aléatoire sans vérification.

<!-- cn PDF p.11 -->

```text
spi_test config spi2_0 1 3 0 50000000 8
spi_test duplex_thread spi2_0 100000000 4096 0 1
```

<!-- cn PDF p.11 -->

Processus d'essai principal: spi1_0, master_mode, spi_mode_3, lsb, 50MHz. 100000000 boucles de 4096B, 10 ms entre transferts, séquence aléatoire sans vérification.

<!-- cn PDF p.11 -->

```text
spi_test config spi1_0 0 3 0 50000000 8
spi_test duplex_thread spi1_0 100000000 4096 10 1
```

<!-- cn PDF p.11 -->

Vérifiez que les commandes ont réussi. Dans MSH vérifier deux processus duplex:

<!-- cn PDF p.11 -->

```text
msh >list_thread
thread   pri  status      sp     stack size max used left tick  error
-------- ---  ------- ---------- ----------  ------  ---------- ---
spi_dupl   5  suspend 0x000000c4 0x00000400    50%   0x00000009 OK
spi_dupl   5  suspend 0x00000120 0x00000400    38%   0x00000009 OK
```

<!-- cn PDF p.11 -->

Vérifier la sortie simultanée du signal MOSI/MISO.

<!-- cn PDF p.11 -->

## 4. Dépannage {#4-troubleshooting}

<!-- cn PDF p.11 -->

### 4.1 Défaut de transfert maître de l'IPS {#41-spi-master-transfer-failure}

<!-- cn PDF p.11 -->

Utilisez le test loopback dans -SPI testing. Si elle échoue, iomux est habituellement configuré incorrectement.

<!-- cn PDF p.12 -->

### 4.2 Défaut de transfert d'esclaves SPI {#42-spi-slave-transfer-failure}

<!-- cn PDF p.12 -->

Après -SPI testing, configurer le mode 0, transfert 8 bits de 256Bytes:

<!-- cn PDF p.12 -->

```text
# slave
spi_test config spi2_0 1 0 0 50000000 8
spi_test read spi2_0 1 256

# master（根据实际平台做验证）
spi_test config spi2_0 0 0 0 50000000 8
spi_test write spi2_0 1 256
```

<!-- cn PDF p.12 -->

Avant le début du master, un bloc d'appel d'esclave normal attend le transfert, bloquant également la ligne de commande RT-Thread. S'il ne bloque pas, la configuration est anormale.

Si l'esclave reste bloqué après le transfert maître :
- Avec la longueur fixe par défaut, vérifiez que le maître a envoyé suffisamment de données correspondant à la longueur configurée par l'esclave.
- Vérifiez le terrain d'entente.
- Mesurer le maître csn/heure valide avec un oscilloscope.
- Vérifiez le câblage esclave et les liens 0. . Il peut lancer un transfert comme un maître pour vérifier csn/heure sur la portée.
- Si les signaux sont incorrects, iomux est généralement incorrect; vérifiez que iomux configuré correspond à l'IO physique.
- Avec une matrice d'IO, vérifiez si plusieurs groupes d'IO ont été assignés simultanément à la fonction SPI, par exemple RK2118 SPI1/2 RMIO.

Si maître ou esclave reçoit des données erronées:
- Réduire le taux d'IO de base. L'amélioration indique une qualité de signal à grande vitesse inadéquate.
- Recherchez un modèle : vérifiez LSB/MSB et endianness.
- Des données partiellement valides peuvent indiquer une lacune inter-transfert trop courte : le maître recommence avant la fin de la reconfiguration de l'esclave. Augmenter l'écart ; voir séquence de transfert.
- Pour les données de lecture maître décalées, vérifiez si le délai d'échantillonnage principal est réglable.

<!-- cn PDF p.12 -->

### 4.3 Ajout d'un signal de pré-esclavagiste SPI {#43-adding-an-spi-slave-ready-signal}

<!-- cn PDF p.12 -->

Ajouter un contrôle de présignalisation en utilisant l'exemple suivant :

<!-- cn PDF p.12 -->

```text
diff --git a/bsp/rockchip/common/drivers/drv_spi.c b/bsp/rockchip/common/drivers/drv_spi.c
index b73ada2fbf..c42b93890c 100644
--- a/bsp/rockchip/common/drivers/drv_spi.c
+++ b/bsp/rockchip/common/drivers/drv_spi.c
@@ -555,6 +555,10 @@ static rt_uint32_t rockchip_spi_xfer(struct rt_spi_device *device, struct rt_spi
     }
     else
     {
+        HAL_GPIO_SetPinLevel(GPIOn, pin, GPIO_LOW);
+        HAL_DelayUs(1);
+        HAL_GPIO_SetPinLevel(GPIOn, pin, GPIO_HIGH);
+
         /* Use IT mode for slave while less fifo length. */
         if (spi->dma && HAL_SPI_CanDma(pSPI))
         {
@@ -585,6 +589,8 @@ static rt_uint32_t rockchip_spi_xfer(struct rt_spi_device *device, struct rt_spi
                 rockchip_spi_wait_idle(spi, true);
             }
         }
+
+        HAL_GPIO_SetPinLevel(GPIOn, pin, GPIO_LOW);
     }

 complete:
```

<!-- cn PDF p.13 -->

### 4.4 macros de débogage SPI {#44-spi-debug-macros}

<!-- cn PDF p.13 -->

SPI Master-mode debug macro:

<!-- cn PDF p.13 -->

```text
diff --git a/bsp/rockchip/common/drivers/drv_spi.c b/bsp/rockchip/common/drivers/drv_spi.c
index 3562abffda..76e7268baf 100644
--- a/bsp/rockchip/common/drivers/drv_spi.c
+++ b/bsp/rockchip/common/drivers/drv_spi.c
@@ -39,7 +39,7 @@
 #include "dma.h"
 #include "hal_bsp.h"

-#define SPI_DEBUG 0
+#define SPI_DEBUG 1

 #if SPI_DEBUG
 #define spi_dbg(dev, fmt, ...) \
```

<!-- cn PDF p.13 -->

SPI Master-mode debug macro (étiquette source répétée):

<!-- cn PDF p.14 -->

```text
diff --git a/bsp/rockchip/common/drivers/drv_spi.c b/bsp/rockchip/common/drivers/drv_spi.c
index 3562abffda..76e7268baf 100644
--- a/bsp/rockchip/common/drivers/drv_spi.c
+++ b/bsp/rockchip/common/drivers/drv_spi.c
@@ -39,7 +39,7 @@
 #include "dma.h"
 #include "hal_bsp.h"

-#define SPI_DEBUG 0
+#define SPI_DEBUG 2

 #if SPI_DEBUG
 #define spi_dbg(dev, fmt, ...) \
```

<!-- cn PDF p.14 -->

### 4.5 Modes de transfert SPI {#45-spi-transfer-modes}

<!-- cn PDF p.14 -->

Mode Master utilise DMA lorsque les conditions suivantes sont réunies; sinon le transfert CPU:

<!-- cn PDF p.14 -->

```text
spi->dma # 支持 DMA HAL_IS_CACHELINE_ALIGNED(pSPI->pRxBuffer) HAL_IS_CACHELINE_ALIGNED(pSPI->pTxBuffer) HAL_IS_CACHELINE_ALIGNED(pSPI->len) pSPI->len > HAL_SPI_DMA_SIZE_MIN # HAL_SPI_DMA_SIZE_MIN 默认值为 512
```

<!-- cn PDF p.14 -->

Le mode de longueur fixe (par défaut) de l'esclave utilise le DMA dans les conditions suivantes, sinon IRQ. DMA est recommandé pour le mode esclave; pour une meilleure taille de rupture DMA, aligner la longueur de transfert à 8 Bytes:

<!-- cn PDF p.14 -->

```text
spi->dma # 支持 DMA HAL_IS_CACHELINE_ALIGNED(pSPI->pRxBuffer) HAL_IS_CACHELINE_ALIGNED(pSPI->pTxBuffer) HAL_IS_CACHELINE_ALIGNED(pSPI->len) pSPI->len > HAL_SPI_FIFO_LENGTH / 2 # HAL_SPI_FIFO_LENGTH 参考 “SPI 控制器特性”
```

<!-- cn PDF p.14 -->

La longueur flexible (macro-faciled) ne prend en charge que le DMA et nécessite donc:

<!-- cn PDF p.14 -->

```text
spi->dma # 支持 DMA HAL_IS_CACHELINE_ALIGNED(pSPI->pRxBuffer) HAL_IS_CACHELINE_ALIGNED(pSPI->pTxBuffer) HAL_IS_CACHELINE_ALIGNED(pSPI->len) # HAL_SPI_DMA_SIZE_MIN 默认值为 512
```

<!-- cn PDF p.14 -->

### 4.6 Configuration du délai de lecture-échantillonnage {#46-read-sampling-delay-configuration}

<!-- cn PDF p.14 -->

À des vitesses élevées d'IO SPI, le mode SPI normal peut ne pas correspondre au délai de sortie périphérique, empêchant les lectures de maître RK SPI valides. Activer le spi rsd pour retarder l'horloge de prélèvement. RSD (lisez le délai de l'échantillon) possède ces propriétés :

<!-- cn PDF p.15 -->

Valeurs configurables : 0, 1, 2, 3. Unité de retard : un cycle spi_clk, c'est-à-dire la période d'utilisation du contrôleur. Voir les caractéristiques du contrôleur SPI pour les valeurs spécifiques à la puce.

{% endraw %}
