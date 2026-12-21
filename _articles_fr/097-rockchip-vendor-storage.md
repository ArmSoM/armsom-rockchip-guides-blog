---
title: 'Stockage des fournisseurs Rockchip : Mise en page complète des données, définitions d''ID et API U-Boot/Linux'
description: 'Stockage des fournisseurs Rockchip : Mise en page complète des données, définitions d''ID et API U-Boot/Linux — Rev.08, SN, MAC, NVM, ioctl.'
translation_key: 097-rockchip-vendor-storage
slug: 097-rockchip-vendor-storage
lang: fr
date: '2026-10-22'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- Stockage des fournisseurs
- NVM
- Linux
- U-Boot
excerpt: 'Stockage des fournisseurs Rockchip : Mise en page complète des données, définitions d''ID et API U-Boot/Linux — Rev.08, SN, MAC, NVM, ioctl.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Stockage des fournisseurs Rockchip : Mise en page complète des données, définitions d'ID et API U-Boot/Linux

Cet article complet suit Appnote_rk_storage_0001, Rev.08, pages 4–23. Le seul PDF fourni est dans le répertoire chinois, mais son corps réel est en anglais. L'anglais conserve cet original; chinois, russe et allemand le traduisent pleinement. Les quatre langues utilisent leurs diagrammes et screenshots d'origine en anglais; aucun PDF séparé en chinois ou en anglais n'a été fourni. Il s'agit d'une référence de plateforme ArmSoM, pas de preuve de support sur chaque tableau. La source ne spécifie pas de version exacte de SoC, de carte, SDK/BSP ou de noyau; vérifier le moteur de stockage, la configuration de démarrage, la configuration du pilote, l'API ABI et le nœud de périphérique par rapport à la plate-forme réelle. Aucune lecture/écriture matérielle ou validation de perte de puissance n'a été effectuée.

> Avertissement : l'exemple d'écriture final écrase ID 1 (SN) avec octets 0–31. Ne pas exécuter sur les appareils de production. Sauvegarder d'abord l'identité/les données de fourniture du périphérique. Les types de source, les macros d'erreur et le nettoyage des descripteurs de fichiers sont incomplets; le code est conservé pour la traçabilité, non certifié exécutable.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau Linux de Rockchip](https://github.com/rockchip-linux/kernel) · [NOTES EDITORIELS](/docs/rockchip-vendor-storage/EDITORIAL-NOTES.md)

<!-- PDF p.4 -->

## 1 Sommaire de la note de demande {#1-application-note-summary}

Le stockage des fournisseurs est conçu pour stocker les données SN, MAC et autres fournisseurs. Caractéristiques:

- Accès unique à l'ID
- Validation fiable des données
- Récupération de perte de puissance
- Lisable et enregistrable à partir de PC
- Lisible et lisible depuis UBOOT
- Lisible et enregistrable depuis le noyau
- Lisibles et lisibles à partir des applications Linux

<!-- PDF p.5 -->

## 2 Architecture de stockage des fournisseurs {#2-vendor-storage-architecture}

![Architecture de stockage des fournisseurs — PDF p.5](/docs/rockchip-vendor-storage/assets/en-original-p005-figure-01.webp)

Le diagramme relie PC → USB → UBOOT et Linux Application → IOCTL NODE à l'API de stockage des fournisseurs; le noyau se connecte également à l'API de stockage des fournisseurs. L'API de stockage fournit la couche inférieure pour EMMC, SPI NOR et NAND.

<!-- PDF p.6 -->

## 3 Mise en page des données {#3-data-layout}

### 3.1 SPI NOR et EMMC {#31-spi-nor-and-emmc}

![La disposition des données de l'IPS NOR et de l'EMMC — PDF p.6](/docs/rockchip-vendor-storage/assets/en-original-p006-figure-01.webp)

La figure originale élargit l'en-tête / Index / Données dans chaque bloc de fournisseurs. Ses étiquettes SPI NOR montrent 4K devant une région de 28K, avec quatre étiquettes de blocs 4K dans la zone de fournisseur élargie. Les étiquettes EMMC montrent 3,5M devant une région de 256K, élargie en quatre blocs 64K. Gardez ces étiquettes sources et vérifiez leur applicabilité par rapport à la configuration réelle de démarrage/stockage; le diagramme n'est pas une commande de partitionnement universelle.

<!-- PDF p.7 -->

### 3.2 NAND SPI/NAND SLC {#32-spi-nand--slc-nand}

![Mise en page des données MTD et FTL NAND — PDF p.7](/docs/rockchip-vendor-storage/assets/en-original-p007-figure-01.webp)

- MTD : définir une partition `vnvm` de 512KB ou plus grande pour permettre le stockage des fournisseurs. Le diagramme montre quatre blocs 4K et en-tête / Index / Données dans la zone `vnvm`.
- Avec FTL : le diagramme place quatre blocs 4K dans le secteur réservé de SPI/SLC NAND (FTL). L'API système ne peut pas accéder à ce secteur réservé.

<!-- PDF p.8 -->

### 3.3 Mise en page des enregistrements {#33-record-layout}

| Déduction (B) | Taille (B) | Nom |
| --- | --- | --- |
| 0x0000 | 0x0004 | Tag, la valeur est 0x524B5644. |
| 0x0004 | 0x0004 | Version, augmenter après l'écriture |
| 0x0008 | 0x0002 | Indice suivant |
| 0x000A | 0x0002 | Total des postes |
| 0x000C | 0x0002 | Dépassement gratuit |
| 0x000E | 0x0002 | Taille libre |
| 0x0010 | 0x0002 | Poste0-&gt;id |
| 0x0012 | 0x0002 | Découpe de l'élément0-&gt; |
| 0x0014 | 0x0002 | Point0-&gt;size |
| 0x0016 | 0x0002 | Poste0-&gt;flag(réversé) |
| 0x0018 | 0x0008 | Poste 1 |
| … | … | Rubrique x |
| --- | --- | Données (EMMC: environ 62KB, autre: environ 3.5KB) |
| Taille – 0x08 | 0x0004 | Peau |
| Taille – 0x04 | 0x0004 | Version2, la valeur est la même que celle de la version |

<!-- PDF p.9 -->

## 4 Définitions d'ID {#4-id-definitions}

| ID | Fonction |
| --- | --- |
| 0 | réservé |
| 1 | SN |
| 2 | WIFI MAC |
| 3 | MAC LAN |
| 4 | NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT2 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT |
| 5 | HDCP 1.4 HDMI |
| 6 | HDCP 1.4 DP |
| 7 | HDCP 2.X |
| 8 | DRM CLEY |
| 9 | Certume de JOYRE |
| 10 | PRINCIPAUX ATTENTEURS |
| 11 | CLÉS DE ROUTE DE JOYRE 0 |
| 12 | CLÉS DE ROUTE DE JOYRE 1 |
| 13 | HDCP 1.4 HDMIRX |
| 14 | CALIBRATION DES SENSEURS |
| 15 | IMEI |
| 16 | LAN_RGMII_DL |
| 17 | EINK_VCOM_ID |
| 18 | FIRMWARE_VER_ID |
| 19 | HDCP_2X_RX_ID |
| 20 | HDCP_2X_HDMIRX_ID |
| 21 – 31 | RK réservé pour une utilisation future |
| 32 - 65535 | Utilisation par les fournisseurs |

<!-- PDF p.10 -->

Les données sont stockées dans NVM avec un alignement de 64 octets. Chaque article a donc une allocation minimale de 64 octets : écrire 1–64 octets attribue 64 octets; écrire 65–128 octets attribue 128 octets.

<!-- PDF p.11 -->

## 5 API pour UBOOT {#5-api-for-uboot}

`u-boot/board/rockchip/common/storage/storage.c`

### `vendor_storage_init` {#vendor_storage_init}

```c
int vendor_storage_init(void);
```

| Champ | Descriptif |
| --- | --- |
| Fonction | Initialiser le stockage des fournisseurs |
| Entrée | aucun |
| Retour | 0: l'initialisation a réussi; autre: l'initialisation a échoué |

### `vendor_storage_read` {#vendor_storage_read}

```c
int vendor_storage_read(u32 id, void *pbuf, u32 size);
```

| Champ | Descriptif |
| --- | --- |
| Fonction | Lire le stockage du fournisseur par ID |
| Entrée | id: ID de l'élément; pbuf: tampon de données; taille: nombre d'octets à lire |
| Retour | -1: lire en échec; autre: nombre d'octets lire |

<!-- PDF p.12 -->

### `vendor_storage_write` {#vendor_storage_write}

```c
int vendor_storage_write(u32 id, void *pbuf, u32 size);
```

| Champ | Descriptif |
| --- | --- |
| Fonction | Stockage des fournisseurs par ID |
| Entrée | id: ID de l'élément; pbuf: tampon de données; taille: nombre d'octets à écrire |
| Retour | 0: l'écriture a réussi; autre: l'écriture a échoué |

<!-- PDF p.13 -->

## 6 API pour le noyau {#6-api-for-the-kernel}

`kernel/drivers/soc/rockchip/rk_vendor_storage.c`

`kernel/drivers/soc/rockchip/sdmmc_vendor_storage.c`

### `rk_vendor_read` {#rk_vendor_read}

```c
int rk_vendor_read(u32 id, void *pbuf, u32 size);
```

| Champ | Descriptif |
| --- | --- |
| Fonction | Lire le stockage du fournisseur par ID |
| Entrée | id: ID de l'élément; pbuf: tampon de données; taille: nombre d'octets à lire |
| Retour | -1: lire en échec; autre: nombre d'octets lire |

### `rk_vendor_write` {#rk_vendor_write}

```c
int rk_vendor_write(u32 id, void *pbuf, u32 size);
```

| Champ | Descriptif |
| --- | --- |
| Fonction | Stockage des fournisseurs par ID |
| Entrée | id: ID de l'élément; pbuf: tampon de données; taille: nombre d'octets à écrire |
| Retour | 0: l'écriture a réussi; autre: l'écriture a échoué |

<!-- PDF p.14 -->

## 7 Configuration du noyau {#7-kernel-configuration}

### Fichier de marque {#makefile}

![Configuration originale du fichier Makefile — PDF p.14](/docs/rockchip-vendor-storage/assets/en-original-p014-figure-01.webp)

```makefile
#
# Rockchip soc drivers
#
obj-$(CONFIG_MMC_DW_ROCKCHIP) += sdmmc_vendor_storage.o
obj-$(CONFIG_ROCKCHIP_VENDOR_STORAGE) += rk_vendor_storage.o
```

### Menuconfig {#menuconfig}

![Aide originale pour la configuration du menu — PDF p.14](/docs/rockchip-vendor-storage/assets/en-original-p014-figure-02.webp)

```text
CONFIG_ROCKCHIP_VENDOR_STORAGE:

Say y here to enable vendor storage support.
Vendor storage is used for stored SN, MAC, BT ADDR etc.

Symbol: ROCKCHIP_VENDOR_STORAGE [=y]
Type  : boolean
Prompt: Rockchip vendor storage support
  Location:
    -> Device Drivers
      -> SOC (System On Chip) specific Drivers
  Defined at drivers/soc/rockchip/Kconfig:6
  Depends on: ARCH_ROCKCHIP [=y] || COMPILE_TEST
```

Sélectionnez `y` pour activer le support de stockage des fournisseurs pour les données SN, MAC, BT ADDR et autres. La capture d'écran originale affiche le symbole activé (`[=y]`), une option booléenne sous Pilotes de périphériques → Pilotes spécifiques SOC (System On Chip). La dépendance est `ARCH_ROCKCHIP [=y] || COMPILE_TEST`; la définition est à `drivers/soc/rockchip/Kconfig:6`.

<!-- PDF p.15 -->

## Outil de démonstration 8 PC {#8-pc-demo-tool}

**1.**Sélectionnez l'option**SN**, entrez la valeur SN et appuyez sur **ENTER** pour ajouter l'élément SN à la liste des requêtes écrites. L'exemple utilise `123SN`; l'état de la capture d'écran est `Not found rockusb`.

![Ajouter SN à la liste des demandes — PDF p.15](/docs/rockchip-vendor-storage/assets/en-original-p015-figure-01.webp)

<!-- PDF p.16 -->

**2.**Appuyez sur**Burning** pour écrire les données dans le stockage des fournisseurs. La source affiche `Burning OK.` et `Found one loader`.

![Résultat de l'opération d'écriture dans l'original — PDF p.16](/docs/rockchip-vendor-storage/assets/en-original-p016-figure-01.webp)

<!-- PDF p.17 -->

**3.**Sélectionnez**SN**et appuyez sur**Lire** pour lire les données à partir du stockage du fournisseur. L'exemple montre `123SN`, `Reading OK.` et `Found one loader`.

![Lire le résultat de l'opération dans l'original — PDF p.17](/docs/rockchip-vendor-storage/assets/en-original-p017-figure-01.webp)

<!-- PDF p.18 -->

## 9 Code source d'outil PC {#9-pc-tool-source-code}

![Liste originale des fichiers de projets PC — PDF p.18](/docs/rockchip-vendor-storage/assets/en-original-p018-figure-01.webp)

La source fournit une capture d'écran de projet-répertoire, et non le contenu de ces fichiers sources. Le nom tronqué ci-dessous reste tronqué; son suffixe caché n'est pas reconstruit.

```text
cmLib/
colorEdit/
FontStatic/
grid/
res/
upgradeLib/
ProvisioningTool.aps
ProvisioningTool.cpp
ProvisioningTool.h
ProvisioningTool.rc
ProvisioningTool.vcproj
ProvisioningTool.vcproj.HP-INPRC6N...
ProvisioningToolDlg.cpp
ProvisioningToolDlg.h
ReadMe.txt
resource.h
stdafx.cpp
stdafx.h
targetver.h
```

<!-- PDF p.19 -->

## Outil PC 10 : Lire les données {#10-pc-tool-read-data}

```c
/*----------------------------------------------------------------------
Name   : RK_ReadProvisioningData
Desc   : Read provisioning data by id
Params : (IN)nID                    id
         (OUT)pDataBuffer:          buffer to save data, malloc by caller
         (IN|OUT)nBufferSize:       in = size of buffer,out = actual data size
         (IN)dwLayer:               device layer
Return : TRUE:  SUCCESSED
         FALSE: FAILED
----------------------------------------------------------------------*/
BOOL RK_ReadProvisioningData(USHORT nID,PBYTE pDataBuffer,USHORT &nBufferSize,DWORD dwLayer=0);
```

Lire les données de fourniture par ID. `pDataBuffer` est attribué par l'appelant; `nBufferSize` fournit la taille du tampon sur l'entrée et la taille réelle des données sur la sortie. `dwLayer` sélectionne la couche de l'appareil et par défaut à 0. Retourne `TRUE` en cas de succès, `FALSE` en cas de défaillance.

<!-- PDF p.20 -->

## Outil PC 11 : écrire des données {#11-pc-tool-write-data}

```c
/*----------------------------------------------------------------------
Name   : RK_WriteProvisioningData
Desc   : Write provisioning data by id
Params : (IN)nID                    id
         (IN)pDataBuffer:           buffer to save data, malloc by caller
         (IN)nBufferSize:           size of buffer
         (IN)dwLayer:               device layer
Return : TRUE:  SUCCESSED
         FALSE: FAILED
----------------------------------------------------------------------*/
BOOL RK_WriteProvisioningData(USHORT nID,PBYTE pDataBuffer,USHORT nBufferSize,DWORD dwLayer=0);
```

Écrire les données de provisionnement par ID. L'appelant attribue `pDataBuffer`; `nBufferSize` est la taille du tampon d'entrée. `dwLayer` est la couche de périphérique, par défaut 0. Retourner `TRUE` en cas de succès, `FALSE` en cas de défaillance.

<!-- PDF p.21 -->

## 12 Code de démonstration Linux {#12-linux-demo-code}

```c
#include <fcntl.h>
#include <sys/ioctl.h>

typedef unsigned short uint16;
typedef unsigned long uint32;
typedef unsigned char uint8;

#define VENDOR_REQ_TAG 0x56524551
#define VENDOR_READ_IO _IOW('v', 0x01, unsigned int)
#define VENDOR_WRITE_IO _IOW('v', 0x02, unsigned int)
#define VENDOR_SN_ID 1
#define VENDOR_WIFI_MAC_ID 2
#define VENDOR_LAN_MAC_ID 3
#define VENDOR_BLUETOOTH_ID 4

struct rk_vendor_req {
    u32 tag;
    u16 id;
    u16 len;
    u8 data[1];
};
```

<!-- PDF p.22 -->

### 12.1 Essai de lecture {#121-read-test}

```c
int vendor_storage_read_test(void)
{
    uint32 i;
    int ret ;
    uint8 p_buf[2048]; /* malloc req buffer or used extern buffer */
    struct rk_vendor_req *req;

    req = (struct rk_vendor_req *)p_buf;
    int sys_fd = open("/dev/vendor_storage",O_RDWR,0);
    if(sys_fd < 0){
        ERROR("vendor_storage open fail\n");
        return -1;
    }

    req->tag = VENDOR_REQ_TAG;
    req->id = VENDOR_SN_ID;
    req->len = 512; /* max read length to read*/
    ret = ioctl(sys_fd, VENDOR_READ_IO, req);
    /* return req->len is the real data length stored in the NV-storage */
    if(ret){
        ERROR("vendor read error\n");
        return -1;
    }
    return 0;
}
```

<!-- PDF p.23 -->

### 12.2 Essai d ' écriture {#122-write-test}

```c
int vendor_storage_write_test(void)
{
    uint32 i;
    int ret ;
    uint8 p_buf[2048]; /* malloc req buffer or used extern buffer */
    struct rk_vendor_req *req;

    req = (struct rk_vendor_req *)p_buf;
    int sys_fd = open("/dev/vendor_storage",O_RDWR,0);
    if(sys_fd < 0){
        ERROR("vendor_storage open fail\n");
        return -1;
    }
    req->tag = VENDOR_REQ_TAG;
    req->id = VENDOR_SN_ID;
    req->len = 32; /* data len */
    for (i = 0; i < 32; i++)
        req->data[i] = i;
    rknand_print_hex_data("vendor write:", (uint32*)req, req->len + 8);
    ret = ioctl(sys_fd, VENDOR_WRITE_IO, req);
    if(ret){
        ERROR("vendor write error\n");
        return -1;
    }
    return 0;
}
```

{% endraw %}
