---
title: 'Stockage des fournisseurs de puces de roche V1.3.0: Mise en page complète, ID et API U-Boot/Linux/Android'
description: 'Stockage des fournisseurs de puces de roche V1.3.0: Mises en page complètes, ID et API U-Boot/Linux/Android — RK-KF-YF-C35, noyau 4.19/5.10/6.1, GKI, SN, MAC.'
translation_key: 100-rockchip-vendor-storage-v13
slug: 100-rockchip-vendor-storage-v13
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: storage
products: []
tags:
- ArmSoM
- Rockchip
- Stockage des fournisseurs
- GKI
- Linux
- Android
excerpt: 'Stockage des fournisseurs de puces de roche V1.3.0: Mises en page complètes, ID et API U-Boot/Linux/Android — RK-KF-YF-C35, noyau 4.19/5.10/6.1, GKI, SN, MAC.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Stockage des fournisseurs de puces de roche V1.3.0: Mise en page complète, ID et API U-Boot/Linux/Android

Cet article conserve le corps technique complet de RK-KF-YF-C35 V1.3.0 (PDF anglais, pages 5-18). Seul un original en anglais a été fourni; le chinois, le russe et l'allemand sont des traductions complètes et les quatre langues utilisent les chiffres anglais originaux. Ceci est distinct de la note plus ancienne de Rev.08 dans l'article 097: mises en page, IDs et interfaces GKI/Android diffèrent. Les noms sources des noyaux RockChip 4.19, 5.10 et 6.1, pas de tableaux ArmSoM spécifiques ou de versions SDK/BSP. Il s'agit d'une référence de plate-forme, pas de certification de support universel: vérifier le tableau actuel SoC, backend de stockage, mise en page de région réservée, configuration du noyau ABI/module, branche Android et SDK/BSP. Aucun lecture/écriture matérielle ou tests de perte de puissance n'ont été effectués.

> Ambiguïtés de sécurité et de source : l'exemple écrase ID 1 (SN) avec les octets 0–31. Ne pas l'exécuter sur les appareils de production; sauvegarder les données d'identité/fourniture d'abord. ID 1063 a une étiquette de fonction Super-Resolution mais une description MEMC; ID 76 dit -Offline clé champ réservé -, bien que 1076 cartes à nouveau à elle. Les deux sont conservés, pas devinés. ID 61 combine la réservation Super-Résolution et HDCP2.x RKIV. Ne remplacez pas l'attribution d'ID de l'article 097/099. La phrase du module GKI est grammaticalement imprécise; vérifiez comment ram_vendor_storage.ko est construit/chargé pour le BSP réel. Le code conserve les orthographes sources, les types et les définitions incomplètes d'erreur/nettoyage.

[ArmSoM Docs](https://docs.armsom.org/) · [Cerneau Linux de Rockchip](https://github.com/rockchip-linux/kernel) · [NOTES EDITORIELS](/docs/rockchip-vendor-storage-v13/EDITORIAL-NOTES.md)

<!-- English PDF p.5 -->

## 1. Sommaire de la note de demande {#1-application-note-summary}

<!-- English PDF p.5 -->

Le stockage des fournisseurs est conçu pour stocker les données SN, MAC et autres fournisseurs.

Caractéristiques:

- Accès unique à l'ID
- Validation fiable des données
- Récupération de puissance perdue
- Écrit et lisible pour PC
- Écrit et lisible pour UBOOT
- Écrit et lisible pour le noyau
- Écrit et lisible pour l'application Linux

<!-- English PDF p.5 -->

## 2. Architecture de stockage des fournisseurs {#2-vendor-storage-architecture}

<!-- English PDF p.5 -->

![2. Architecture de stockage des fournisseurs : figure originale en anglais, page 5](/docs/rockchip-vendor-storage-v13/assets/en-p005-figure-01.webp)

*2. Architecture de stockage des fournisseurs : figure originale en anglais, page 5*

<!-- English PDF p.6 -->

## 3. Présentation des données {#3-data-layout}

<!-- English PDF p.6 -->

### 3.1 Structure des données de l'IPS NOR {#31-spi-nor-data-layout}

<!-- English PDF p.6 -->

![3.1 Structure des données de l'IPS NOR : figure originale en anglais, page 6](/docs/rockchip-vendor-storage-v13/assets/en-p006-figure-01.webp)

*3.1 SPI NOR Data-Disposition: figure originale en anglais, page 6*

<!-- English PDF p.6 -->

### 3.2 Mise en page des données brutes sur les NAND et les NAND SPI {#32-raw-nand-and-spi-nand-data-layout}

<!-- English PDF p.6 -->

![3.2 NAND brut et SPI NAND Data Layout: figure originale en anglais, page 6](/docs/rockchip-vendor-storage-v13/assets/en-p006-figure-02.webp)

*3.2 NAND et SPI NAND Data Layout: figure originale en anglais, page 6*

<!-- English PDF p.7 -->

### 3.3 Mise en page des données EMMC {#33-emmc-data-layout}

<!-- English PDF p.7 -->

![3.3 Présentation des données EMMC: figure originale en anglais, page 7](/docs/rockchip-vendor-storage-v13/assets/en-p007-figure-01.webp)

*3.3 Présentation des données EMMC: figure originale en anglais, page 7*

<!-- English PDF p.7 -->

### 3.4 Structure des données {#34-data-structure}

<!-- English PDF p.7 -->

![3.4 Structure des données: figure originale en anglais, page 7](/docs/rockchip-vendor-storage-v13/assets/en-p007-figure-02.webp)

*3.4 Structure des données: figure originale en anglais, page 7*

| Déduction (B) | Taille (B) | Nom |
| --- | --- | --- |
| 0x0000 | 0x0004 | Tag, la valeur est 0x524B5644. |
| 0x0004 | 0x0004 | Version, augmenter après l'écriture |
| 0x0008 | 0x0002 | Indice suivant |
| 0x000A | 0x0002 | Total des postes |
| 0x000C | 0x0002 | Dépassement gratuit |
| 0x000E | 0x0002 | Taille libre |
| 0x0010 | 0x0002 | Poste 0->id |
| 0x0012 | 0x0002 | Point0->découplage |
| 0x0014 | 0x0002 | Point0->dimensionner |
| 0x0016 | 0x0002 | Point0->flag(réversé) |
| 0x0018 | 0x0008 | Poste 1 |
| ... | ... | Rubrique x |
| --- | --- | Données |
| Taille – 0x08 | 0x0004 | Peau |
| Taille – 0x04 | 0x0004 | Version2, la valeur est la même que celle de la version |

<!-- English PDF p.8 -->

### 3.5 Définition de l'ID {#35-id-define}

<!-- English PDF p.8 -->

| ID | Fonction | Descriptif |
| --- | --- | --- |
| 1 | SN | Numéro de série |
| 2 | WIFI MAC | Adresse WIFI MAC |
| 3 | MAC LAN | Adresse MAC Ethernet |
| 4 | NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT2 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT1 NT | Adresse Bluetooth MAC |
| 5 | HDMITX HDCP1.4 CLÉS | HDMITX HDCP1.4 CLÉS |
| 6 | DP HDCP1.4 CLÉS | DP HDCP1.4 CLÉS |
| 7 | HDCP_2X_ID |  |
| 8 | DRM_KEY_ID |  |
| 9 | PLAYREADY_CERT_ID |  |
| 10 | ATTENTION_KEY_ID |  |
| 11 | PLAYREADY_ROOT_KEY_0_ID |  |
| 12 | PLAYREADY_ROOT_KEY_1_ID |  |
| 13 | HDMIRX HDCP1.4 CLÉS | HDMIRX HDCP1.4 CLÉS |
| 14 | SENSOR_CALIBRATION_ID |  |
| 15 | IMEI_ID |  |
| 16 | LAN_RGMII_DL_ID |  |
| 17 | EINK_VCOM_ID | VCOM Voltage de l'écran d'E-ink |
| 18 |  |  |
| 19 |  |  |
| 20 | HDMIRX HDCP2.3 CLÉS | HDMIRX HDCP2.3 CLÉS |
| ... |  |  |
| 60 | sr | Stocke la clé d'autorisation en ligne Super-Résolution, correspondant à la position de la clé hors ligne +1000, soit 1060 |
| 61 | Algorithme de résolution Super champ réservé / HDCP2.x RKIV | Le champ de super-résolution, correspondant à la zone déconnectée réservée 1061/RKIV est une clé de chiffrement de 16 octets pour le firmware HDMI2.x, offrant une protection supplémentaire de sécurité. Actuellement, certains clients de 3528 et 356x utilisent ce schéma de chiffrement supplémentaire. |

<!-- English PDF p.9 -->

| ID | Fonction | Descriptif |
| --- | --- | --- |
| 62 | memc | Stocke la clé d'autorisation en ligne MEMC, correspondant à la position de la clé hors ligne +1000, soit 1062 |
| 63 | MEMC Algorithm Réserve de terrain | champ réservé MEMC, correspondant à 1063 hors ligne réservé |
| 64 | Pq | Stocke la clé d'autorisation en ligne PQ, correspondant à la position de la clé hors ligne +1000, soit 1064 |
| 65 | PQ Algorithme Réserve de terrain | PQ algorithme champ réservé, correspondant à déconnecté réservé 1065 |
| 66 | RKP Réserve de terrain | Utilisé par RKP RSE, numéro de série pour générer RSE |
| 67 | RKP Réserve de terrain | Utilisé par RKP RSE, contenu de la RSE générée |
| 68 | multimodule | Stocke la clé d'autorisation en ligne multimodule, correspondant à la position de la clé hors ligne +1000, soit 1068 |
| 69 | champ multimodule réservé | champ multi-module réservé, correspondant à 1069 hors ligne réservé |
| 70 | touch_read | Stocke la touche d'autorisation en ligne à lecture tactile, correspondant à la position de la touche hors ligne +1000, c.-à-d. 1070 |
| 71 | touch_read Algorithme Réserve de terrain | Champ réservé à l'algorithme de lecture tactile, correspondant à 1071 hors ligne réservé |
| 72 | rknpu_ocr | Stocke la clé d'autorisation en ligne de l'algorithme OCR, correspondant à la position de la clé hors ligne +1000, soit 1072 |
| 73 | rknpu_ocr Algorithme Réserve de terrain | Champ réservé à l'algorithme OCR, correspondant à 1073 hors ligne réservé |
| 74 | visage | Stocke la clé d'autorisation de déverrouillage de visage en ligne, correspondant à la position de la clé hors ligne +1000, soit 1074 |
| 75 | Face Débloquer Algorithm Réserved Field | Champ de l'algorithme de déverrouillage de visage réservé, correspondant à 1075 hors ligne réservé |
| 76 | connaissance | Champ réservé de clé hors ligne |
| 77 | connaissances Algorithme Réserved Field | Champ réservé à l'algorithme des connaissances, correspondant à 1077 |
| ... |  |  |
| 84 | ar | Stocke la clé d'autorisation en ligne de l'algorithme voix-texte ASR, correspondant à la position de la clé hors ligne +1000, soit 1084 |

<!-- English PDF p.10 -->

| ID | Fonction | Descriptif |
| --- | --- | --- |
| 85 | asr Algorithm Réserve de terrain | ASR algorithme champ réservé, correspondant à hors ligne réservé 1085 |
| 86 | Ilm | Stocke la clé d'autorisation en ligne de traduction LLM, correspondant à la position de la clé hors ligne +1000, soit 1086 |
| 87 | llm Algorithm Réserve de terrain | Algorithme de traduction LLM champ réservé, correspondant à déconnecté réservé 1087 |
| 88 | tts | Stocke la clé d'autorisation en ligne de l'algorithme TTS texte à parole, correspondant à la position de la clé hors ligne +1000, soit 1088 |
| 89 | tts Algorithme Réserved Field | Champ réservé à l'algorithme TTS, correspondant à 1089 |
| ... |  |  |
| 96 | AIERASER | Stocke la clé d'autorisation en ligne de l'algorithme AI Eraser, correspondant à la position de la clé hors ligne +1000, soit 1096 |
| 97 | aieraser Algorithm Réserve de terrain | AI Algorithme d'effacement champ réservé, correspondant à déconnecté 1097 |
| ... |  |  |
| 156 | réservation client | Réservé pour l'usage du client, non pour l'usage interne par RK |
| ... | réservation client | Réservé pour l'usage du client, non pour l'usage interne par RK |
| 256 | réservation client | Réservé pour l'usage du client, non pour l'usage interne par RK |
| 1060 | Position de la clé hors ligne de la résolution Super | Position de la clé hors ligne Super-Résolution, -1000 égale position de la clé en ligne, c.-à-d., 60 |
| 1061 | Super-Résolution Zone de clé hors ligne réservée | Champ réservé de clé hors ligne Super-Résolution |
| 1062 | Position clé hors ligne du CMEM | Position de clé hors ligne MEMC, -1000 égale position de clé en ligne, c.-à-d. 62 |
| 1063 | Super-Résolution Zone de clé hors ligne réservée | champ réservé de clé hors ligne MEMC |
| 1064 | PQ Position de la clé hors ligne | PQ position de clé hors ligne, -1000 est égal position de clé en ligne, c.-à-d. 64 |
| 1065 | PQ Zone de clé hors ligne réservée | PQ hors ligne champ réservé |
| 1068 | position clé hors ligne multimodule | position de clé hors ligne multi-module, -1000 égale position de clé en ligne, c.-à-d., 68 |

<!-- English PDF p.11 -->

| ID | Fonction | Descriptif |
| --- | --- | --- |
| 1069 | champ hors ligne multimodule | champ réservé de clé hors ligne multi-module |
| 1070 | Touchez la position de clé hors ligne | Touche Lire la position de la clé hors ligne, -1000 égale la position de la clé en ligne, c.-à-d., 70 |
| 1071 | Touchez la lecture hors ligne de la clé Réservé | Touchez le champ de clé déconnecté de la lecture |
| 1072 | Position clé hors ligne de l'OCR | Position de clé hors ligne OCR, -1000 est égale position de clé en ligne, c.-à-d. 72 |
| 1073 | OCR Zone de clé hors ligne réservée | OCR champ de clé hors ligne réservé |
| 1074 | Position de la clé hors ligne du visage | Position de la clé en ligne face hors ligne, -1000 égale position de la clé en ligne, c.-à-d., 74 |
| 1075 | Champ de la clé hors ligne réservé | Face hors ligne clé réservé champ |
| 1076 | Connaissances hors ligne Position clé | Connaissance hors ligne position de clé, -1000 égale position de clé en ligne, c.-à-d., 76 |
| 1077 | Champ de la clé hors ligne réservé | Champ réservé de la clé de connaissances hors ligne |
| 1084 | ASR Position clé hors ligne | ASR position de clé hors ligne, -1000 égale position de clé en ligne, c.-à-d., 84 |
| 1085 | ASR Zone de clé hors ligne réservée | ASR champ de clé hors ligne réservé |
| 1086 | Position de la clé hors ligne LLM | Position de la clé hors ligne LLM, -1000 égale position de la clé en ligne, c.-à-d. 86 |
| 1087 | LLM zone de clé hors ligne réservée | LLM champ de clé hors ligne réservé |
| 1088 | TTS Position de la clé hors ligne | TTS position de clé hors ligne, -1000 égale position de clé en ligne, c.-à-d. 88 |
| 1089 | TTS hors ligne zone réservée | TTS champ de clé hors ligne réservé |
| 1096 | Algorithme d'effacement d'IA Position clé hors ligne | AI Eraser Algorithm position de clé hors ligne, -1000 égale position de clé en ligne, c.-à-d., 96 |
| 1097 | Algorithme d'effacement d'IA Champ de clé hors ligne réservé | AI Eraser Algorithm hors ligne clé réservé champ |

<!-- English PDF p.11 -->

Note : Les données sont conformes à l'alignement 64 octets stocké dans la NVM, ce qui suggère qu'une allocation minimale pour chaque élément est de 64 octets, donc écrivez 1-64 octets, l'espace sera alloué comme 64 octets, écrire 65-128 octets, l'espace sera attribué comme 128 octets.

<!-- English PDF p.12 -->

## 4. API pour UBOOT {#4-api-for-uboot}

<!-- English PDF p.12 -->

Code source u-boot/board/rockchip/common/storage/storage.c

<!-- English PDF p.12 -->

```text
int vendor_storage_init(void)
function: Initialize vendor storage
input : none
return: 0: Initialize success
        other: Initialize fail

int vendor_storage_read(u32 id, void *pbuf, u32 size)
function: read vendor storage by id
input : id, item id;
pbuf, data buffer;
size, number byte to read.
return: other: number byte have read.
        -1: read fail.

int vendor_storage_write(u32 id, void *pbuf, u32 size)
function: write vendor storage by id
input : id: item id;
pbuf: data buffer;
size: number bytes to write.
return:  0: write success
         other: write fail
```

<!-- English PDF p.12 -->

### 4.1 API pour le noyau NON GKI {#41-api-for-non-gki-kernel}

<!-- English PDF p.12 -->

Code source kernel/drivers/soc/rockchip/rk_vendor_storage.c

<!-- English PDF p.12 -->

```text
int rk_vendor_read(u32 id, void *pbuf, u32 size)
function: read vendor storage by id
input : id: item id;
pbuf: data buffer;
size: number bytes to read.
return: other: number byte have read.
        -1: read fail

int rk_vendor_write(u32 id, void *pbuf, u32 size)
function: write vendor storage by id
input : id, item id;
pbuf: data buffer;
size: number bytes to write.
return: 0: write success
        other : write fail
```

<!-- English PDF p.13 -->

Menuconfig

<!-- English PDF p.13 -->

![4.1 API Pour le noyau NON GKI : figure originale en anglais, page 13](/docs/rockchip-vendor-storage-v13/assets/en-p013-figure-01.webp)

*4.1 API Pour le noyau NON GKI : figure originale en anglais, page 13*

```text
CONFIG_ROCKCHIP_VENDOR_STORAGE:

Say Y here to enable vendor storage support.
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

<!-- English PDF p.13 -->

### 4.2 API pour le noyau GKI {#42-api-for-gki-kernel}

<!-- English PDF p.13 -->

En raison des limites de l'interface du noyau de GKI, le noyau doit être ajouté à ram_vendor_storage.ko. Ce n'est qu'alors que le stockage du fournisseur peut supporter l'interface de lecture, mais pas l'interface d'écriture.

<!-- English PDF p.13 -->

### 4.3 API pour Android {#43-api-for-android}

<!-- English PDF p.13 -->

Code source hardware/rockchip/libvendor_storage/vendor_storage.c

<!-- English PDF p.13 -->

```text
/*
 * vendor_storage_init must be call first
 * rerurn:  ret=0 succes   ret<0 failed
 */
 int vendor_storage_init(void);

/*
 * emmc_vendor_write
 * id: item id
 * pbuf: write data
 * size: vendor_item.size
 * rerurn:  ret>0 succes   ret<0 failed
 */
 int emmc_vendor_write(uint32 id, void *pbuf, uint32 size);

 /*
 * emmc_vendor_read
 * id: item id
 * pbuf: read data
 * size: vendor_item.size
 * rerurn:  ret>0 succes   ret<0 failed
 */
 int emmc_vendor_read(uint32 id, void *pbuf, uint32 size);
```

<!-- English PDF p.13 -->

Pour une utilisation spécifique, vous pouvez vous référer à hardware/rockchip/libvendor_storage/vendor_storage_test.c.

<!-- English PDF p.14 -->

## 5. Outil de démonstration PC {#5-pc-demo-tool}

<!-- English PDF p.14 -->

Sélectionnez l'option SN et la valeur SN d'entrée, appuyez sur la touche ENTER pour ajouter un élément SN à la liste des demandes d'écriture

<!-- English PDF p.14 -->

![5. Outil de démonstration PC: figure originale en anglais, page 14](/docs/rockchip-vendor-storage-v13/assets/en-p014-figure-01.webp)

*5. Outil de démonstration PC : figure originale en anglais, page 14*

<!-- English PDF p.14 -->

Appuyez sur le bouton Graver écrira les données au stockage du fournisseur

<!-- English PDF p.15 -->

![5. Outil de démonstration PC: figure originale en anglais, page 15](/docs/rockchip-vendor-storage-v13/assets/en-p015-figure-01.webp)

*5. Outil de démonstration PC : figure originale en anglais, page 15*

<!-- English PDF p.15 -->

Sélectionnez l'option SN et appuyez sur le bouton Lire pour lire le stockage des données formulaire fournisseur

<!-- English PDF p.15 -->

![5. Outil de démonstration PC: figure originale en anglais, page 15](/docs/rockchip-vendor-storage-v13/assets/en-p015-figure-02.webp)

*5. Outil de démonstration PC : figure originale en anglais, page 15*

<!-- English PDF p.16 -->

## 6. Code source de l'outil PC {#6-pc-tool-source-code}

<!-- English PDF p.16 -->

Outil PC Lire les données

<!-- English PDF p.16 -->

```text
/*----------------------------------------------------------------------
Name    : RK_ReadProvisioningData
Desc    : Read provisioning data by id
Params  : (IN)nID: id
          (OUT)pDataBuffer: buffer to save data, malloc by caller
          (IN|OUT)nBufferSize: in = size of buffer,out = actual data size
          (IN)dwLayer:device layer
Return  : TRUE: SUCCESSED
          FALSE: FAILED
----------------------------------------------------------------------*/
BOOL RK_ReadProvisioningData(USHORT nID,PBYTE pDataBuffer,USHORT &nBufferSize,DWORD dwLayer=0);
```

<!-- English PDF p.16 -->

Outil PC écrire des données

<!-- English PDF p.16 -->

```text
 /*----------------------------------------------------------------------
Name    : RK_WriteProvisioningData
Desc    : Write provisioning data by id
Params  : (IN)nID: id
          (IN)pDataBuffer: buffer to save data, malloc by caller
          (IN)nBufferSize: size of buffer
          (IN)dwLayer:device layer
Return  : TRUE: SUCCESSED
          FALSE: FAILED
----------------------------------------------------------------------*/
BOOL RK_WriteProvisioningData(USHORT nID,PBYTE pDataBuffer,USHORT nBufferSize,DWORD dwLayer=0);
```

<!-- English PDF p.16 -->

## 7. Code de démonstration d'application Linux {#7-linux-application-demo-code}

<!-- English PDF p.16 -->

Accès en utilisant le nœud "vendor_storage" fourni par le noyau

<!-- English PDF p.16 -->

```text
#include <fcntl.h>
#include <sys/ioctl.h>

typedef unsigned short uint16;
typedef unsigned long uint32;
typedef unsigned char uint8;

#define VENDOR_REQ_TAG      0x56524551
#define VENDOR_READ_IO      _IOW('v', 0x01, unsigned int)
#define VENDOR_WRITE_IO     _IOW('v', 0x02, unsigned int)
#define VENDOR_SN_ID        1
#define VENDOR_WIFI_MAC_ID  2
#define VENDOR_LAN_MAC_ID   3
#define VENDOR_BLUETOOTH_ID 4

struct rk_vendor_req {
    u32 tag;
    u16 id;
    u16 len;
    u8 data[1];
};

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
    ret = ioctl(sys_fd, VENDOR_WRITE_IO, req);
    if(ret){
        ERROR("vendor write error\n");
        return -1;
    }

    return 0;
}
```

<!-- English PDF p.18 -->

Accès aux applications en mode utilisateur sans pilotes du noyau

<!-- English PDF p.18 -->

Consultez le code suivant pour la mise en oeuvre :
hardware/rockchip/libvendor_storage/vendor_storage_test.c

{% endraw %}
