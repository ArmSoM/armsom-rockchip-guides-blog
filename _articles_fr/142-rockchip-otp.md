---
title: 'Rockchip OTP: régions sécurisées, clés et cycle de vie'
description: 'Rockchip OTP: régions, clés et cycle de vie sécurisés — V1.9.2.'
translation_key: 142-rockchip-otp
slug: 142-rockchip-otp
lang: fr
date: '2026-10-23'
author: Rédaction ArmSoM · documentation source Rockchip
category: production
products: []
tags:
- ArmSoM
- Rockchip
- OTP
- TEE
excerpt: 'Rockchip OTP: régions, clés et cycle de vie sécurisés — V1.9.2.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Le contenu technique complet des originaux chinois/anglais V1.9.2 (24/25 pages). Cette référence de plate-forme ArmSoM nécessite de vérifier chaque matrice de support en fonction du pilote exact SoC, SDK/BSP, U-Boot, OP-TEE et noyau. Aucune version ou support universel du noyau pour chaque carte n'est implicite. Aucun test matériel ArmSoM n'a été effectué; les commandes et la sortie sont des exemples de fournisseurs.

> La programmation OTP, le verrouillage et les réductions de la permission du cycle de vie peuvent être permanents et irréversibles; les erreurs peuvent briser le démarrage et l'accès aux clés. Vérifier le manuel de puce et l'implémentation correspondante, puis valider sur les cartes d'essai dédiées. Aucune programmation, configuration de sécurité ou commande de verrouillage n'a été exécutée.

> Les problèmes de code source sont conservés : vide demo(evit) contient ret; certaines erreurs TEE_InvokeTACommand ne log et la fonction retourne toujours TEE_SUCCESS; l'exemple DTS utilise # pour une note en ligne. Vérifiez contre le compilateur et le pilote avant d'utiliser; les algorithmes et les valeurs de retour n'ont pas été changés silencieusement.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip U-Boot](https://github.com/rockchip-linux/u-boot)

## 1 Aperçu général {#1-overview}

OTP NVM (One Time Programmable Non-Volatile Memory) ne peut être programmé qu'une seule fois, contrairement à FLASH, qui prend en charge l'effacement/écriture répétée. OTP est divisé en OTP sécurisé et OTP non sécurisé. Le monde normal (par exemple U-Boot et userspace) peut lire directement des données non sécurisées mais ne peut pas lire/écrire directement des données sécurisées. Les données sensibles sont généralement conservées dans le système OTP sécurisé; seul le monde sécurisé, comme Miniloader/SPL et OP-TEE, peut y accéder directement. Pour les concepts TrustZone/TEE, voir la documentation Rockchip_Developer_Guide_TEE_SDK_CN.md ou Arm.

## 2. OTP non sécurisé {#2-non-secure-otp}

OTP non sécurisé stocke normalement les données de type puces et CPUID privées Rockchip programmées pendant la fabrication. La plupart des plateformes ne réservent pas de région OEM, donc le pilote du noyau ne lit que. Seules les plateformes énumérées ci-dessous réservent une région OTP OEM non sécurisée et exposent la programmation pour les numéros de série des clients, adresses MAC, informations sur les produits et données similaires. Les API de fichiers standard peuvent lire/écrire cette région OEM.

### 2.1 Plates-formes prises en charge {#21-supported-platforms}

| Plateforme | OTP_OEM_OFFSET | RANGE | TAILLE TOTALE |
| --- | --- | --- | --- |
| RV1126/RV1109 | 0x100 | 0x100 ~ 0x1EF | 240 octets |

### 2.2 Utilisation {#22-usage}

OEM lu

```text
/*
 * @offset: offset from oem base
 * @buf: buf to store data which read from oem
 * @len: data len in bytes
 */
int rockchip_otp_oem_read(int offset, char *buf, int len)
{
    int fd = 0, ret = 0;

    fd = open("/sys/bus/nvmem/devices/rockchip-otp0/nvmem", O_RDONLY);
    if (fd < 0)
        return -1;

    ret = lseek(fd, OTP_OEM_OFFSET + offset, SEEK_SET);
    if (ret < 0)
        goto out;

    ret = read(fd, buf, len);
out:
    close(fd);

    return ret;
}
```

Écrire

1. Activer le commutateur d'écriture avant chaque écriture OEM pour empêcher les écritures accidentelles.

```text
int rockchip_otp_enable_write(void)
{
    char magic[] = "1380926283";
    int fd, ret;

    fd = open("/sys/module/nvmem_rockchip_otp/parameters/rockchip_otp_wr_magic", O_WRONLY);
    if (fd < 0)
        return -1;

    ret = write(fd, magic, 10);
    close(fd);

    return ret;
}
```

2. La taille et l'offset d'écriture doivent être alignés sur 4 octets. Les données écrites sont marquées et protégées par écrit; cette protection prend effet après le prochain redémarrage.

```text
/*
 * @offset: offset from oem base, MUST be 4 bytes aligned
 * @buf: data buf for write
 * @len: data len in bytes, MUST be 4 bytes aligned
 */
int rockchip_otp_oem_write(int offset, char *buf, int len)
{
    int fd = 0, ret = 0;

    /* MUST be 4 bytes aligned */
    if (len % 4)
        return -1;

    fd = open("/sys/bus/nvmem/devices/rockchip-otp0/nvmem", O_WRONLY);
    if (fd < 0)
        return -1;
    ret = lseek(fd, OTP_OEM_OFFSET + offset, SEEK_SET);
    if (ret < 0)
        goto out;

    ret = write(fd, buf, len);
out:
    close(fd);

    return ret;
}
```

Démo

1. Écrire les valeurs 0–15 à 0 offset dans la région OEM.

```text
void demo(void)
{
    char buf[16] = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 };
    int ret = 0;

    ret = rockchip_otp_enable_write();
    if (ret < 0)
        return ret;

    rockchip_otp_oem_write(0, buf, 16);
}
```

2. Inspectez le résultat par OEM Read ou Hexdump. La commande suivante affiche les données de la région OEM.

```text
# hexdump -C /sys/bus/nvmem/devices/rockchip-otp0/nvmem
00000000  52 56 11 26 91 fe 21 4b  50 41 30 31 37 00 00 00
00000010  00 00 00 00 10 25 16 12  2f 0e 0f 00 08 00 00 00
00000020  00 00 00 e0 0a e0 0a 1e  00 00 00 00 00 00 00 00
00000030  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00
*
00000100  00 01 02 03 04 05 06 07  08 09 0a 0b 0c 0d 0e 0f
00000110  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00
*
000001e0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00
000001f0  00 00 00 00 00 00 00 00  0f 00 00 00 00 00 00 00
```

## 3. Sécurité du bureau de vente {#3-secure-otp}

OTP sécurisé réserve différentes zones d'OEM pour différentes exigences.

### 3.1 Description du PAO d'OEM {#31-oem-otp-description}

Le tableau énumère les données d'OEM supportées. Rockchip fournit des interfaces de lecture/écriture qui règlent automatiquement le décalage OEM en interne. Les appelants n'ont besoin que de la longueur des données, et non d'un décalage explicite.

| Données | Longueur | Descriptif | Plateformes d'appui |
| --- | --- | --- | --- |
| Hash à clé publique | 32 ou 64 octets | Hachage à clé publique : le démarrage sécurisé vérifie la clé publique, puis l'utilise pour vérifier le firmware. | Toutes les plateformes |
| Activer le drapeau de démarrage sécurisé | 4 Bits ou 1 octet | Secure Boot active le drapeau : défini lorsque Secure Boot est activé ; les bottes ultérieures vérifient l'authenticité du firmware. | Toutes les plateformes |
| Attribut AVB Hash | 32 octets | Le hachage du certificat racine AVB est utilisé pour vérifier le certificat racine dans AVB. | Toutes les plateformes OTP |
| Clé de chiffrement FW | 16 octets | Clé de chiffrement/décryptage du firmware utilisée pour décrypter le firmware pendant le démarrage. | RK3562/RK3568/RV1126B |
| Clé de chiffrement de l'AT | 32 octets | Clé de chiffrement/décryptage TA : les TA chiffrés sont déchiffrés avec cette clé avant le chargement. | RV1126/RV1109 RK3308/PX30/RK3326/ RK3358/RK3566/RK3568 RK3588/RK3528/RK3562 RV1106/RV1103/RK3576 RV1106B/RV1103B RK3506/RV1126B |
| Niveau de sécurité | 1 ou 2 octets | Le niveau de sécurité TEE sélectionne la clé racine pour le calcul de la clé; les niveaux fournissent des forces de protection différentes pour eMMC/stockage sécurisé. | RK3588/RK3528/RK3562 RV1106/RV1103/RK3576 RV1106B/RV1103B RK3506/RV1126B |
| HOTEL | 32 octets | Clé unique définie par l'OEM, fournie pour le niveau de sécurité TEE 1 puis utilisée par TEE pour la dérivation des clés. | RK3588/RK3528/RK3562 RV1106/RV1103/RK3576 RV1106B/RV1103B RK3506/RV1126B |
| Données de chiffrement OEM | 16 octets | Données OEM-privées fournies pour la solution anti-copie de niveau intermédiaire pour vérifier l'authenticité des panneaux. | RV1126/RV1109 RK3566/RK3568 RK3588/RK3528/RK3562 RV1106/RV1103/RK3576 RV1106B/RV1103B RK3506/RV1126B |
| Zone OEM protégée | Voir la section Zone protégée OEM | Voir la section Zone d'OEM protégée | Voir la section Zone d'OEM protégée |
| Zone OEM non protégée | Voir la section Zone OEM non protégée | Voir la section Zone OEM non protégée | Voir la section Zone OEM non protégée |
| Clé de chiffrement OEM | Voir la section Clé de chiffrement OEM | Voir la section Clé de chiffrement OEM | Voir la section Clé de chiffrement OEM |

### 3.2 Zone d'origine protégée {#32-protected-oem-zone}

Cette zone OEM ne peut être accessible que par des applications de confiance autorisées fonctionnant sur OP-TEE OS; le monde normal ne peut pas y accéder directement. Utilisez-la pour des données sensibles qui ne doivent pas être exposées au monde normal. RK3588 prend également en charge la désactivation de la programmation OEM Zone protégée; une fois désactivée, elle ne peut plus être programmée.

#### 3.2.1 Plates-formes supportées {#321-supported-platforms}

| Plateforme | Longueur de zone OEM protégée | Support & #160;: Verrouillage de l'écriture |
| --- | --- | --- |
| RV1126/RV1109 | 2048 octets | Pas de soutien |
| RK3308/PX30/RK3326/RK3358 | 64 octets | Pas de soutien |
| RK3566/RK3568 | 224 octets | Pas de soutien |
| RK3588 | 1536 octets | Assistance |
| RK3528/RK3562 | 128 octets | Pas de soutien |
| RV1106/RV1103 | 224 octets | Pas de soutien |
| RK3576 | 128 octets | Pas de soutien |
| RV1106B/RV1103B | 64 octets | Pas de soutien |
| RK3506 | 128 octets | Pas de soutien |
| RV1126B | 64 octets | Pas de soutien |

#### 3.2.2 Utilisation {#322-usage}

Suivez d'abord Rockchip_Developer_Guide_TEE_SDK_CN.md pour construire/exécuter les applications CA et TA sous rk_tee_user/. Voir rk_tee_user/v2/ta/rk_test/rktest_otp.c pour la démo ; si elle est absente, appeler directement les fonctions TA suivantes. Obtenir une zone d'OEM protégée :

```text
static TEE_Result get_oem_otp_size(uint32_t *size)
{
    TEE_UUID sta_uuid = { 0x527f12de, 0x3f8e, 0x434f,
            { 0x8f, 0x40, 0x03, 0x07, 0xae, 0x86, 0x4b, 0xaf } };
    TEE_TASessionHandle sta_session = TEE_HANDLE_NULL;
    uint32_t origin;
    TEE_Result res;
    TEE_Param taParams[4];
    uint32_t nParamTypes;

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    res = TEE_OpenTASession(&sta_uuid, 0, nParamTypes, taParams, &sta_session, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_OpenTASession failed\n");
        return res;
    }

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_VALUE_OUTPUT,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    res = TEE_InvokeTACommand(sta_session, 0, 160, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }
    *size = taParams[0].value.a;

    TEE_CloseTASession(sta_session);
    sta_session = TEE_HANDLE_NULL;

    return TEE_SUCCESS;

}
```

Lire Zone OEM protégée

```text
/*
 * read_offset： 偏移区间从0 - (size - 1)
 * read_data： 参数请使⽤TA中定义的变量
 * read_data_size：读取⻓度，以字节为单位
 */
static TEE_Result read_oem_otp(uint32_t read_offset, uint8_t *read_data, uint32_t
read_data_size)
{
    TEE_UUID sta_uuid = { 0x527f12de, 0x3f8e, 0x434f,
            { 0x8f, 0x40, 0x03, 0x07, 0xae, 0x86, 0x4b, 0xaf } };
    TEE_TASessionHandle sta_session = TEE_HANDLE_NULL;
    uint32_t origin;
    TEE_Result res;
    TEE_Param taParams[4];
    uint32_t nParamTypes;

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);
    res = TEE_OpenTASession(&sta_uuid, 0, nParamTypes, taParams, &sta_session, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_OpenTASession failed\n");
        return res;
    }

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_VALUE_INPUT,
            TEE_PARAM_TYPE_MEMREF_INOUT,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    taParams[0].value.a = read_offset;
    taParams[1].memref.buffer = read_data;
    taParams[1].memref.size = read_data_size;

    res = TEE_InvokeTACommand(sta_session, 0, 130, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }

    TEE_CloseTASession(sta_session);
    sta_session = TEE_HANDLE_NULL;

    return TEE_SUCCESS;

}
```

Programme Zone d'OEM protégée

```text
/*
 * write_offset： 偏移区间从0 - (size - 1)
 * write_data： 参数请使⽤TA中定义的变量
 * write_data_size：烧写⻓度，以字节为单位
 */
static TEE_Result write_oem_otp(uint32_t write_offset, uint8_t *write_data, uint32_t
write_data_size)
{
    TEE_UUID sta_uuid = { 0x527f12de, 0x3f8e, 0x434f,
            { 0x8f, 0x40, 0x03, 0x07, 0xae, 0x86, 0x4b, 0xaf } };
    TEE_TASessionHandle sta_session = TEE_HANDLE_NULL;
    uint32_t origin;
    TEE_Result res;
    TEE_Param taParams[4];
    uint32_t nParamTypes;

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);
    res = TEE_OpenTASession(&sta_uuid, 0, nParamTypes, taParams, &sta_session, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_OpenTASession failed\n");
        return res;
    }

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_VALUE_INPUT,
            TEE_PARAM_TYPE_MEMREF_INOUT,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    taParams[0].value.a = write_offset;
    taParams[1].memref.buffer = write_data;
    taParams[1].memref.size = write_data_size;

    res = TEE_InvokeTACommand(sta_session, 0, 140, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }

    TEE_CloseTASession(sta_session);
    sta_session = TEE_HANDLE_NULL;

    return TEE_SUCCESS;

}
```

Désactiver la programmation de Zone OEM protégée

```text
enum rk_otp_flag_type {
    LIFE_CYCLE_TO_MISSIONED,
    OEM_OTP_WRITE_LOCK,
};
#define CMD_SET_OTP_FLAGS       170
static TEE_Result set_oem_otp_write_lock(void)
{
    TEE_UUID sta_uuid = { 0x527f12de, 0x3f8e, 0x434f,
            { 0x8f, 0x40, 0x03, 0x07, 0xae, 0x86, 0x4b, 0xaf } };
    TEE_TASessionHandle sta_session = TEE_HANDLE_NULL;
    uint32_t origin;
    TEE_Result res;
    TEE_Param taParams[4];
    uint32_t nParamTypes;

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    res = TEE_OpenTASession(&sta_uuid, 0, nParamTypes, taParams, &sta_session, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_OpenTASession failed\n");
        return res;
    }

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_VALUE_INPUT,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    taParams[0].value.a = OEM_OTP_WRITE_LOCK;
    //disable Protected OEM Zone write from 0 to 511
    taParams[0].value.b = 0;
    res = TEE_InvokeTACommand(sta_session, 0, CMD_SET_OTP_FLAGS, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }

    //disable Protected OEM Zone write from 512 to 1023
    taParams[0].value.b = 1;
    res = TEE_InvokeTACommand(sta_session, 0, CMD_SET_OTP_FLAGS, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }

    //disable Protected OEM Zone write from 1024 to 1535
    taParams[0].value.b = 2;
    res = TEE_InvokeTACommand(sta_session, 0, CMD_SET_OTP_FLAGS, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }

    TEE_CloseTASession(sta_session);
    sta_session = TEE_HANDLE_NULL;

    return TEE_SUCCESS;

}
```

Démo de référence de TA pour la zone OEM protégée:

```text
TEE_Result demo_for_oem_otp(void)
{
    TEE_Result res = TEE_SUCCESS;
    uint32_t otp_size = 0;
    res = get_oem_otp_size(&otp_size);
    if (res != TEE_SUCCESS) {
        EMSG("get_oem_otp_size failed with code 0x%x", res);
        return res;
    }
    IMSG("The OEM Zone size is %d byte.", otp_size);

    uint32_t write_len = 2;
    uint8_t write_data[2] = {0xaa, 0xaa};
    uint32_t write_offset = 0;

    res = write_oem_otp(write_offset, write_data, write_len);
    if (res != TEE_SUCCESS) {
        EMSG("write_oem_otp failed with code 0x%x", res);
        return res;
    }
    IMSG("write_oem_otp succes with data: 0x%x, 0x%x", write_data[0], write_data[1]);

    uint32_t read_len = 2;
    uint8_t read_data[2];
    uint32_t read_offset = 0;

    res = read_oem_otp(read_offset, read_data, read_len);
    if (res != TEE_SUCCESS) {
        EMSG("read_oem_otp failed with code 0x%x", res);
        return res;
    }
    IMSG("read_oem_otp succes with data: 0x%x, 0x%x", read_data[0], read_data[1]);
    return res;
}
```

### 3.3 Zone d'origine non protégée {#33-non-protected-oem-zone}

Cette zone OEM est accessible depuis U-Boot et l'espace utilisateur, exposant ses données dans la mémoire normale-monde. Parce que non-Secure OTP est petite et pour des raisons de sécurité, seules certaines plateformes réservent une zone OEM non-Secure OTP. Les plateformes sans cette réservation peuvent utiliser cette zone lorsque U-Boot/userspace OTP est nécessaire.

#### 3.3.1 Plates-formes prises en charge {#331-supported-platforms}

| Plateforme | Longueur de zone OEM non protégée |
| --- | --- |
| RK3308/PX30/RK3326/RK3358 | 64 octets |
| RK3566/RK3568/RK3588 | 64 octets |
| RV1106/RV1103 | 64 octets |
| RK3528/RK3562/RK3576 | 32 octets |
| RV1106B/RV1103B/RK3506/RV1126B | 32 octets |

#### 3.3.2 Utilisation {#332-usage}

##### 3.3.2.1 Utilisation de la bouteille en U {#3321-u-boot-usage}

Dans U-Boot, lisez Zone OEM non protégée en utilisant trusty_read_oem_ns_otp et programmez-le en utilisant trusty_write_oem_ns_otp, tous deux dans u-boot/lib/optee_clientApi/OpteeClientInterface.c. Démo de référence :

```text
uint32_t demo_for_oem_ns_otp(void)
{
    TEEC_Result res = TEEC_SUCCESS;

    uint32_t write_len = 2;
    uint8_t write_data[2] = {0xbb, 0xbb};
    uint32_t write_offset = 0;

    res = trusty_write_oem_ns_otp(write_offset, write_data, write_len);
    if (res != TEEC_SUCCESS) {
        printf("trusty_write_oem_ns_otp failed with code 0x%x", res);
        return res;
    }
    printf("trusty_write_oem_ns_otp succes with data: 0x%x, 0x%x", write_data[0],
write_data[1]);

    uint32_t read_len = 2;
    uint8_t read_data[2];
    uint32_t read_offset = 0;

    res = trusty_read_oem_ns_otp(read_offset, read_data, read_len);
    if (res != TEEC_SUCCESS) {
        printf("trusty_read_oem_ns_otp failed with code 0x%x", res);
            return res;
        }
    printf("trusty_read_oem_ns_otp succes with data: 0x%x, 0x%x", read_data[0],
read_data[1]);
    return res;
}
```

##### 3.3.2.2 Utilisation de l'espace utilisateur {#3322-userspace-usage}

Pour l'accès à l'espace utilisateur, vérifiez si le noyau inclut le pilote Zone OEM non protégé: kernel/drivers/nvmem/rockchip-secure-otp.c indique l'intégration. Si vous êtes présent, suivez les étapes suivantes :

1. Activer le pilote TEE. S'assurer que la plateforme dtsi contient:

```text
firmware {
    optee: optee {
        compatible = "linaro,optee-tz";
        method = "smc";
    };
};
```

Ajouter ces deux options de configuration :

```text
CONFIG_TEE=y
CONFIG_OPTEE=y
```

La présence de /dev/tee0 et /dev/teefriv0 indique que le pilote TEE est activé.

2. Activer le pilote de zone OEM non protégé. S'assurer que la plateforme dtsi contient:

```text
secure_otp: secure-otp {
    compatible = "rockchip,secure-otp";
    rockchip,otp-size = <32>;#此处应该修改成对应平台 Non-Protected OEM Zone 实际⼤⼩
};
```

Ajouter cette option de configuration :

```text
CONFIG_NVMEM_ROCKCHIP_SEC_OTP=y
```

Le nœud /sys/bus/nvmem/devices/rockchip-secure-otp0/nvmem indique que le pilote de la zone OEM non protégé est activé.

3. Lire Zone OEM non protégée

```text
/*
 * @offset: offset from Non-Protected OEM Zone, MUST be 4 bytes aligned
 * @buf: buf to store data which read from Non-Protected OEM Zone
 * @len: data len in bytes, MUST be 4 bytes aligned
 */
int rockchip_otp_non_protected_oem_read(int offset, char *buf, int len)
{
    int fd = 0, ret = 0;

    /* MUST be 4 bytes aligned */
    if ((offset % 4) || (len % 4))
        return -1;

    fd = open("/sys/bus/nvmem/devices/rockchip-secure-otp0/nvmem", O_RDONLY);
    if (fd < 0)
        return -1;

    ret = lseek(fd, offset, SEEK_SET);
    if (ret < 0)
        goto out;

    ret = read(fd, buf, len);
out:
    close(fd);

    return ret;
}
```

4. Programme Zone OEM non protégée

```text
/*
 * @offset: offset from Non-Protected OEM Zone, MUST be 4 bytes aligned
 * @buf: data buf for write
 * @len: data len in bytes, MUST be 4 bytes aligned
 */
int rockchip_otp_non_protected_oem_write(int offset, char *buf, int len)
{
    int fd = 0, ret = 0;

    /* MUST be 4 bytes aligned */
    if ((offset % 4) || (len % 4))
        return -1;

    fd = open("/sys/bus/nvmem/devices/rockchip-secure-otp0/nvmem", O_WRONLY);
    if (fd < 0)
        return -1;

    ret = lseek(fd, offset, SEEK_SET);
    if (ret < 0)
        goto out;

    ret = write(fd, buf, len);
out:
    close(fd);

    return ret;
}
```

5. Démo lecture/écriture

```text
void demo(void)
{
    char wbuf[4] = { 0, 1, 2, 3};
    char rbuf[4];
    int ret = 0;

    ret = rockchip_otp_non_protected_oem_write(0, wbuf, sizeof(wbuf));
    if (ret < 0) {
        printf("write non protected oem fail!\n");
        return;
    }

    ret = rockchip_otp_non_protected_oem_read(0, rbuf, sizeof(rbuf));
    if (ret < 0) {
        printf("read non protected oem fail!\n");
        return;
    }
}
```

Le résultat peut également être inspecté avec l'hexadump.

```text
# busybox hexdump -C -v /sys/bus/nvmem/devices/rockchip-secure-otp0/nvmem
00000000  00 01 02 03 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000010  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000020
```

Si le noyau ne dispose pas du pilote Zone OEM non protégé, suivez d'abord Rockchip_Developer_Guide_TEE_SDK_CN.md pour construire la CA sous rk_tee_user/. Dans votre CA, suivez invoke_otp_ns_read et invoke_otp_ns_write dans rk_tee_user/v2/host/rk_test/rktest.c.

### 3.4 Clé de chiffrement OEM {#34-oem-cipher-key}

Cette zone OEM stocke les clés client, qui ne peuvent pas être modifiées après la programmation. La clé programmée peut chiffrer/décrypter les données. Pour empêcher la divulgation, le système offre une programmation mais aucune interface de lecture. Les interfaces de programmation et d'algorithme peuvent être appelées depuis U-Boot et l'espace utilisateur.

#### 3.4.1 Plates-formes supportées {#341-supported-platforms}

| Plateforme | Longueur de la clé de chiffrement OEM | Le matériel de support est lu |
| --- | --- | --- |
| RV1126/RV1109 | Clé 0-3: 16 ou 32 | Pas de soutien |
| RK3566/RK3568 | Clé 0-3: 16, 24 ou 32 | Pas de soutien |
| RK3588 | Clé2: 16 ou 24 Clé0 1 3: 16 ou 24 ou 32 | Assistance |
| RK3528/RK3562/RK3576 | Clé 0-3: 16, 24 ou 32 | Assistance |
| RV1106/RV1103/RV1106B/RV1103B | Clé 0-3: 16, 24 ou 32 | Pas de soutien |
| RK3506/RV1126B | Clé 0-3: 16, 24 ou 32 | Assistance |

#### 3.4.2 Utilisation {#342-usage}

##### 3.4.2.1 Utilisation de la bouteille en U {#3421-u-boot-usage}

Dans U-Boot, programmez la clé de chiffrement OEM avec trusty_write_oem_otp_key dans u-boot/lib/optee_clientApi/OpteeClientInterface.c. Pour uint32_t trusty_write_oem_otp_key(enum RK_OEM_OTP_KEYID key_id, uint8_t *byte_buf, uint32_t byte_len), key_id est défini comme suit:

```text
enum RK_OEM_OTP_KEYID {
    RK_OEM_OTP_KEY0 = 0,
    RK_OEM_OTP_KEY1 = 1,
    RK_OEM_OTP_KEY2 = 2,
    RK_OEM_OTP_KEY3 = 3,
    RK_OEM_OTP_KEY_FW = 10, //keyid of fw_encryption_key
    RK_OEM_OTP_KEYMAX
};
```

Toutes les plateformes listées supportent RK_OEM_OTP_KEY0, RK_OEM_OTP_KEY1, RK_OEM_OTP_KEY2 et RK_OEM_OTP_KEY3. RV1126/RV1109 supporte également RK_OEM_OTP_KEY_FW, principalement utilisé par BootROM pour décrypter le firmware Loader. Les clients peuvent également l'utiliser pour les données d'application ou le décryptage de noyau-firmware.

```text
uint32_t demo_for_trusty_write_oem_otp_key(void)
{
    uint32_t res;
    uint8_t key[16] = {
        0x53, 0x46, 0x1f, 0x93, 0x4b, 0x16, 0x00, 0x28,
        0xcc, 0x34, 0xb1, 0x37, 0x30, 0xa4, 0x72, 0x66,
    };
    res = trusty_write_oem_otp_key(RK_OEM_OTP_KEY0, key, sizeof(key));
    if (res)
        printf("test trusty_write_oem_otp_key fail! 0x%08x\n", res);
    else
        printf("test trusty_write_oem_otp_key success.\n");
    return res;
}
```

Pour vérifier en U-Boot si la clé de chiffrement OEM est déjà programmée, appelez trusty_oem_otp_key_is_written dans u-boot/lib/optee_clientApi/OpteeClientInterface.c. Démo de référence :

```text
void demo_for_trusty_oem_otp_key_is_written(void)
{
    uint8_t value;
    uint32_t res = trusty_oem_otp_key_is_written(RK_OEM_OTP_KEY0, &value);
    if (res == TEEC_SUCCESS) {
        printf("oem otp key is %s", value ? "written" : "empty");
    } else {
        printf("access oem otp key fail!");
    }
}
```

Certaines plateformes supportent la lecture matérielle. Appeler trusty_set_oem_hr_otp_read_lock dans u-boot/lib/optee_clientApi/OpteeClientInterface.c supprime l'accès CPU à la clé. Les données clés ne sont alors pas affichées dans une mémoire sécurisée ou normale, l'isolant du CPU; le matériel la livre automatiquement au module cryptographique pour les opérations cryptographiques. Sur RK3588, verrouiller RK_OEM_OTP_KEY0, RK_OEM_OTP_KEY1 ou RK_OEM_OTP_KEY2 modifie également l'accès CPU à d'autres données OTP: SecureBoot, Security Level et autres champs similaires perdent la permission de programmation. Assurez-vous qu'aucune autre programmation OTP n'est nécessaire avant de l'appeler. Verrouiller RK_OEM_OTP_KEY3 sur RK3588 n'affecte pas d'autres accès OTP. RK3588 U-Boot Hardware Lire la démo:

```text
uint32_t demo_for_trusty_set_oem_hr_otp_read_lock(void)
{
    uint32_t res;

    res = trusty_set_oem_hr_otp_read_lock(RK_OEM_OTP_KEY0);
    if (res)
        printf("test trusty_set_oem_hr_otp_read_lock fail! 0x%08x\n", res);
    else
        printf("test trusty_set_oem_hr_otp_read_lock success.\n");
    return res;
}
```

Pour chiffrer/décrypter avec la clé de chiffrement OEM dans U-Boot, appelez trusty_oem_otp_key_cipher dans u-boot/lib/optee_clientApi/OpteeClientInterface.c. Démo de référence :

```text
uint32_t demo_for_trusty_oem_otp_key_cipher(void)
{
    uint32_t res;
    rk_cipher_config config;
    uintptr_t src_phys_addr, dest_phys_addr;
    uint32_t key_id = RK_OEM_OTP_KEY0;
    uint32_t key_len = 16;
    uint32_t algo = RK_ALGO_AES;
    uint32_t mode = RK_CIPHER_MODE_CBC;
    uint32_t operation = RK_MODE_ENCRYPT;
    uint8_t iv[16] = {
        0x10, 0x44, 0x80, 0xb3, 0x88, 0x5f, 0x02, 0x03,
        0x05, 0x21, 0x07, 0xc9, 0x44, 0x00, 0x1b, 0x80,
    };
    uint8_t inout[16] = {
        0xc9, 0x07, 0x21, 0x05, 0x80, 0x1b, 0x00, 0x44,
        0xac, 0x13, 0xfb, 0x23, 0x93, 0x4a, 0x66, 0xe4,
    };
    uint32_t data_len = sizeof(inout);

    config.algo = algo;
    config.mode = mode;
    config.operation = operation;
    config.key_len = key_len;
    config.reserved = NULL;
    memcpy(config.iv, iv, sizeof(iv));

    src_phys_addr = (uintptr_t)inout;
    dest_phys_addr = src_phys_addr;

    res = trusty_oem_otp_key_cipher(key_id, &config,
                    src_phys_addr,
                    dest_phys_addr,
                    data_len);
    if (res)
        printf("test trusty_oem_otp_key_phys_cipher fail! 0x%08x\n", res);
    else
        printf("test trusty_oem_otp_key_phys_cipher success.\n");

    return res;
}
```

##### 3.4.2.2 Utilisation de l'espace utilisateur {#3422-userspace-usage}

La programmation/utilisation de l'espace utilisateur de la clé de chiffrement OEM est similaire à U-Boot; les mêmes précautions s'appliquent. Voir librkcrypto/demo/demo_otpkey.c. les sources librkcrypto et Rockchip_Developer_Guide_Crypto_HWRNG_CN.pdf sont intégrées au SDK par défaut.

Sur Linux, les sources librkcrypto sont sous externe/.

### 3.5 Cycle de vie du BTP {#35-otp-life-cycle}

Certaines plates-formes supportent le cycle de vie OTP, contrôlant les autorisations d'accès aux données à différents stades du cycle de vie.

#### 3.5.1 Plates-formes supportées {#351-supported-platforms}

| Plateforme | Type de cycle de vie du BTP | Descriptif |
| --- | --- | --- |
| RK3588 | Blanc/essai/provisoire/missionné | Les autorisations de lecture/écriture diminuent de Blank (le plus élevé) à Missioned (le plus bas). Une étape de permission plus élevée peut passer à une étape inférieure, jamais l'inverse. Les puces quittent l'usine dans Provisionné. Les OEM peuvent entrer Missioned; cela modifie les autorisations d'accès pour certaines données OTP. |

#### 3.5.2 Changements dans les autorisations {#352-permission-changes}

Le tableau montre les autorisations d'accès au système OTP RK3588 aux étapes Provisionnées et Missionnées. RW signifie lecture/écriture; R signifie lecture seule.

| Données | Provisionné | Missionnée | Descriptif |
| --- | --- | --- | --- |
| Activer le drapeau de démarrage sécurisé | RW | R | Activer Secure Boot avant de changer le cycle de vie d'OTP si cette fonctionnalité est requise. Voir Rockchip_Developer_Guide_Secure_Boot_Application_Note_EN.md. |
| RSA Public Hash | RW | R | Comme ci-dessus |
| Niveau de sécurité | RW | R | Pour une force de sécurité sélectionnable, sélectionnez Niveau de sécurité avant de changer le cycle de vie OTP. Voir Rockchip_Developer_Guide_TEE_SDK_CN. |
| Clé de chiffrement OEM0-2 | RW | Aucun accès en lecture/écriture | Voir la section Clé de chiffrement OEM |
| Clé de chiffrement FW | RW | Aucun accès en lecture/écriture | Principalement crypte le firmware Loader ; BootRom le déchiffre avec cette clé pendant le démarrage. |

#### 3.5.3 Utilisation {#353-usage}

Le cycle de vie du BTP ne peut actuellement être modifié que dans le monde sécurisé. Pour modifier Provisionné à Missionné, suivez Rockchip_Developer_Guide_TEE_SDK_CN.md pour construire/exécuter CA/TA sous rk_tee_user/, puis appelez la fonction suivante dans l'AT.

```text
enum rk_otp_flag_type {
    LIFE_CYCLE_TO_MISSIONED,
    OEM_OTP_WRITE_LOCK,
};
#define CMD_SET_OTP_FLAGS       170
static TEE_Result set_otp_life_cycle_to_missioned(void)
{
    TEE_UUID sta_uuid = { 0x527f12de, 0x3f8e, 0x434f,
            { 0x8f, 0x40, 0x03, 0x07, 0xae, 0x86, 0x4b, 0xaf } };
    TEE_TASessionHandle sta_session = TEE_HANDLE_NULL;
    uint32_t origin;
    TEE_Result res;
    TEE_Param taParams[4];
    uint32_t nParamTypes;

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    res = TEE_OpenTASession(&sta_uuid, 0, nParamTypes, taParams, &sta_session, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_OpenTASession failed\n");
        return res;
    }

    nParamTypes = TEE_PARAM_TYPES(TEE_PARAM_TYPE_VALUE_INPUT,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE,
            TEE_PARAM_TYPE_NONE);

    taParams[0].value.a = LIFE_CYCLE_TO_MISSIONED;
    res = TEE_InvokeTACommand(sta_session, 0, CMD_SET_OTP_FLAGS, nParamTypes,
                              taParams, &origin);
    if (res != TEE_SUCCESS)
    {
        EMSG("TEE_InvokeTACommand returned 0x%x\n", res);
    }

    TEE_CloseTASession(sta_session);
    sta_session = TEE_HANDLE_NULL;

    return TEE_SUCCESS;

}
```

{% endraw %}
