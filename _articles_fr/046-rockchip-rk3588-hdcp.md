---
title: 'RK3588 HDCP Developer Guide: Clés, Firmware, Configuration HDMI/DP et Dépannage'
description: Compléter les outils de référence de RK3588 HDCP 1.4/2.3, les API libhdcp, l'emballage des clés et du micrologiciel, HDMIRX/HDMITX/DPTX, l'état et le dépannage.
translation_key: 046-rockchip-rk3588-hdcp
slug: 046-rockchip-rk3588-hdcp
lang: fr
date: '2026-10-16'
author: Rédaction ArmSoM · documentation source Rockchip
category: media
products: []
tags:
- Rockchip
- HDCP
keywords: ArmSoM Rockchip HDCP
excerpt: Compléter les outils de référence de RK3588 HDCP 1.4/2.3, les API libhdcp, l'emballage des clés et du micrologiciel, HDMIRX/HDMITX/DPTX, l'état et le dépannage.
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RK3588 HDCP Developer Guide: Clés, Firmware, Configuration HDMI/DP et Dépannage

Cette référence technique complète suit Rockchip V1.0.0. La portée de la source est RK3588, Linux 5.10, Android12/Android13. Il s'agit d'une référence de plate-forme ArmSoM: vérifier la carte réelle, SoC, SDK/BSP branche, noyau et configuration périphérique. Aucune validation matérielle de la carte n'a été effectuée; le support sur chaque carte ArmSoM n'est pas implicite.

Le chinois suit le PDF chinois de 19 pages ; L'anglais suit le PDF anglais de 21 pages et le russe traduit entièrement son texte technique. Le chinois utilise des chiffres de source chinoise ; L'anglais et le russe utilisent des chiffres PDF en anglais, y compris toutes les étiquettes d'interface utilisateur chinoise présentes dans ces originaux. Les conflits de sources et les réparations d'extraction sont enregistrés dans les [notes éditoriales](/docs/rockchip-rk3588-hdcp/EDITORIAL-NOTES.md). Les commentaires et la sortie du code conservent leur langue source.

**Risque opérationnel :** la programmation de la clé/du micrologiciel modifie l'état de stockage et d'authentification de l'appareil. Les clés hexadécimales sont des exemples de source, pas des clés de production ; obtenir des clés HDCP légitimes selon les conditions de licence applicables. Aucun test de programmation, OTP, d'authentification ou de lecture n'a été effectué et aucune clé privée n'est incluse. Les descriptions du chiffrement source ne remplacent pas les exigences spécifiques au SDK ou aux licences.

Ressources officielles : [ArmSoM](https://docs.armsom.org/)、[Rockchip Linux](https://github.com/rockchip-linux)。

| SoC | Noyau | Android |
|---|---|---|
| RK3588 | Linux 5.10 | Android12 / Android13 |

<!-- Source EN PDF p.4, block 0 -->

## 1. Aperçu général du PCHD {#1-hdcp-overview}

<!-- Source EN PDF p.4, block 1 -->

La plate-forme RK3588 prend en charge respectivement HDCP1.4 et HDCP2.3 pour HDMITX, HDMIRX et DPTX.

<!-- Source EN PDF p.4, block 2 -->

La plate-forme RK3588 dispose de deux contrôleurs indépendants HDCP2.3 (hdcp0 et hdcp1), chacun ayant 3 ports:

<!-- Source EN PDF p.4, block 3 -->

hdcp0: DPTX0 et DPTX1

<!-- Source EN PDF p.4, block 4 -->

hdcp1: HDMIRX, HDMITX0 et HDMITX1

<!-- Source EN PDF p.4, block 5 -->

![Chiffre technique source — PDF 4](/docs/rockchip-rk3588-hdcp/assets/en-p04-figure1.webp)

Transcription modifiable de la figure :

| Contrôleur | Port | Interface |
|---|---|---|
| HDCP0 | Port0 | DPTX0 |
| HDCP0 | Port1 | DPTX1 |
| HDCP1 | Port0 | HDMIRX |
| HDCP1 | Port1 | HDMITX0 |
| HDCP1 | Port2 | HDMITX1 |

<!-- Source EN PDF p.4, block 6 -->

Les clés HDCP1.4 ou HDCP2.3 doivent être achetées par les clients directement sur le site officiel du HDCP et RK3588 n'a pas de clés HDCP intégrées.

<!-- Source EN PDF p.4, block 7 -->

## 2. Instructions pour l'outil HDCP {#2-hdcp-tool-instruction}

<!-- Source EN PDF p.4, block 8 -->

### 2.1 Prise en charge HDCP pour différents modes de programmation {#21-hdcp-support-for-different-flashing-modes}

<!-- Source EN PDF p.4, block 9 -->

1\. RK fournit l'outil de conversion KEY correspondant et l'outil clignotant, qui peut être obtenu à partir du SDK:

<!-- Source EN PDF p.4, block 10 -->

Outil de fractionnement et de conversion de clés :

<!-- Source EN PDF p.4, block 11 -->

La boîte à outils RKTools/windows/Rockchip_HdcpKey_Writer_V1.0.1.7z contient la division et la conversion
outils pour KeyConvertor clé. Mise à jour de KeyConvertor-V2.0.5 permet de diviser en un seul
bin avec une clé.

<!-- Source EN PDF p.5, block 12 -->

Outil de programmation des clés :

<!-- Source EN PDF p.5, block 13 -->

```text
RKTools/windows/Rockchip_HdcpKey_Writer_V1.0.1.7z
```

<!-- Source EN PDF p.5, block 14 -->

2\. RK fournit une bibliothèque clignotante cryptée libhdcp.so. Les clients peuvent développer des outils de programmation correspondants en fonction de leurs besoins spécifiques. La bibliothèque libhdcp.so peut être obtenue via Redmine.

<!-- Source EN PDF p.5, block 15 -->

### 2.2 Différences entre les deux modes de programmation HDCP {#22-differences-between-the-two-hdcp-flashing-modes}

<!-- Source EN PDF p.5, block 16 -->

1\. L'outil de flashage fourni par RK applique un cryptage AES supplémentaire en plus du cryptage SEED de la KEY, puis l'écrit dans le stockage du fournisseur.

<!-- Source EN PDF p.5, block 17 -->

2\. La bibliothèque clignotante cryptée libhdcp.so ne prend en charge que le cryptage SEED.

<!-- Source EN PDF p.5, block 18 -->

### 2.3 Bibliothèque clignotante cryptée libhdcp.so Interface {#23-encrypted-flashing-library-libhdcpso-interface}

<!-- Source EN PDF p.5, block 19 -->

```text
enum HDCP_KEY_ID {
    HDCP1X_KEY_HDMITX_RK33 = 0,
    HDCP1X_KEY_HDMITX_RK3588,
    HDCP1X_KEY_HDMIRX_RK3588,
    HDCP1X_KEY_HDMIRX_RK628,
    HDCP1X_KEY_DP_RK3588,
    HDCP2X_KEY_HDMIRX_RK3588,
    HDCP2X_KEY_RKIV_RK3588,
};
/*
 * Encrypt the key, but is not written to vendor
 *
 * id: HDCP KEY type
 * keyin: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key
 * keyin_size: HDCP1.x 308, HDCP2.x 1000
 * keyout: The encrypted key
 * keyout_size: HDCP1.x 314, HDCP2.x 1000
 */
int hdcp_key_process(enum HDCP_KEY_ID id, uint8_t *keyin, int keyin_size, uint8_t *keyout,
int keyout_size);
/*
 * Encrypt key and write it to vendor
 *
 * id: HDCP KEY type
 * keyin: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key
 * keyin_size: HDCP1.x 308, HDCP2.x 1000
 */
int hdcp_key_process_and_write(enum HDCP_KEY_ID id, uint8_t *keyin, int keyin_size);
/*
 * Write key to vendor
 *
 * id: HDCP KEY type
 * key: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key
 * size: key size
 */
int hdcp_key_write(enum HDCP_KEY_ID id, uint8_t *key, int size);
/*
 * Read key from vendor
 *
 * id: HDCP KEY type
 * key: HDCP1.x 314 Byte Key, HDCP2.x 1000 Byte Key
 * len: key length
 */
int hdcp_key_read(enum HDCP_KEY_ID id, uint8_t *key, int *len);
/*
 * Write rkiv to vendor
 *
 * rkiv: rkiv
 * len: must be 16
 */
int hdcp_rkiv_write(uint8_t *rkiv, int len);
```

<!-- Source EN PDF p.6, block 21 -->

### 2.4 Chiffrement par clé HDCP 1.4 {#24-hdcp-14-key-encryption}

<!-- Source EN PDF p.6, block 22 -->

Une CLÉ HDCP 1.4 se compose de 308 octets, comme suit :
8 octets KSV : 5 octets KSV + 3 octets 0x0 ;
280 octets DPK ;
20 octets SHA.

<!-- Source EN PDF p.6, block 23 -->

Le chiffrement SEED chiffre uniquement le DPK avec 280 octets.

<!-- Source EN PDF p.6, block 24 -->

### 2.5 Instructions d'emballage du micrologiciel HDCP 2.3 {#25-hdcp-23-firmware-packaging-instruction}

<!-- Source EN PDF p.6, block 25 -->

L'outil d'emballage DWC_HDCP2_BASE_ESM_Firmware n'est pas inclus dans le SDK, il nécessite donc une demande via Redmine ou un courriel de RK.

<!-- Source EN PDF p.6, block 26 -->

1\. Firmware et clé HDMIRX séparés

<!-- Source EN PDF p.6, block 27 -->

Placez la RX KEY dans le répertoire racine de l'outil de packaging et dans le répertoire tools :

<!-- Source EN PDF p.6, block 28 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_receivers.bin .
cp ../hdcp_receivers.bin tools/
```

<!-- Source EN PDF p.7, block 29 -->

Exécutez le script build_rockchip_fw.sh et sélectionnez l'option 1 - créez un firmware pour HDMIRX et HDMITX, pour générer le ./firmware/hdpc2_hdmi.fw firmware:

<!-- Source EN PDF p.7, block 30 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 1
```

<!-- Source EN PDF p.7, block 31 -->

2\. Firmware et clé HDMIRX + HDMITX

<!-- Source EN PDF p.7, block 32 -->

Placez la clé RX + TX dans le répertoire racine de l'outil de packaging et dans le répertoire tools :

<!-- Source EN PDF p.7, block 33 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_receivers.bin .
cp ../hdcp_receivers.bin tools/
cp ../hdcp_transmitter.bin .
cp ../hdcp_transmitter.bin tools/
```

<!-- Source EN PDF p.7, block 34 -->

Exécutez le script build_rockchip_fw.sh et sélectionnez 1 - build firmware pour HDMIRX et HDMITX, pour générer le ./firmware/hdpc2_dp.fw firmware:

<!-- Source EN PDF p.7, block 35 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 1
```

<!-- Source EN PDF p.7, block 36 -->

3\. Firmware HDMITX

<!-- Source EN PDF p.7, block 37 -->

Placez la TX KEY dans le répertoire racine de l'outil de packaging et dans le répertoire tools :

<!-- Source EN PDF p.7, block 38 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_transmitter.bin .
cp ../hdcp_transmitter.bin tools/
```

<!-- Source EN PDF p.7, block 39 -->

Exécuter le script build_rockchip_fw.sh et sélectionner 2 - créer un firmware pour HDMITX uniquement, pour générer ./firmware/hdpc2_hdmi.fw firmware:

<!-- Source EN PDF p.7, block 40 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 2
```

<!-- Source EN PDF p.7, block 41 -->

4\. Logiciels DPTX

<!-- Source EN PDF p.7, block 42 -->

Placez la TX KEY dans le répertoire racine de l'outil de packaging et dans le répertoire tools :

<!-- Source EN PDF p.7, block 43 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_transmitter.bin .
cp ../hdcp_transmitter.bin tools/
```

<!-- Source EN PDF p.8, block 44 -->

Exécutez le script build_rockchip_fw.sh et sélectionnez 3 - build firmware pour DP, pour générer le ./firmware/hdpc2_hdmi.fw firmware:

<!-- Source EN PDF p.8, block 45 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 3
```

<!-- Source EN PDF p.8, block 46 -->

### 2.6 Micrologiciel et cryptage RX KEY (facultatif, non obligatoire) {#26-firmware-and-rx-key-encryption-optional-not-mandatory}

<!-- Source EN PDF p.8, block 47 -->

Le micrologiciel et la clé RX sont cryptés par défaut à l'aide de PKf/DUK. Par la suite, une fois que le contrôleur HDCP a chargé le micrologiciel et la clé RX, ils sont déchiffrés à l'aide de PKf/DUK. Le PKf/DUK est flashé dans l'OTP au moment de la production de la puce.

<!-- Source EN PDF p.8, block 48 -->

Pour assurer l'unicité du Firmware et du KEY RX de chaque client, le Firmware et le KEY RX peuvent être chiffrés avec une couche supplémentaire de chiffrement AES en utilisant la clé RKIV pendant l'emballage. Après que le service HDCP2 charge le Firmware et RX KEY, il effectue d'abord le décryptage AES, puis transfère les données au contrôleur HDCP pour le décryptage Kf/DUK. Les configurations spécifiques sont les suivantes:

<!-- Source EN PDF p.8, block 49 -->

1\. configuration firmware.aic.nouart du RKIV 16 octets : Le RKIV fait office de clé de chiffrement, définissable par l'utilisateur mais doit conserver une longueur d'exactement 16 octets :

<!-- Source EN PDF p.8, block 50 -->

```text
--- a/DWC_HDCP2_BASE_ESM_Firmware/firmware/firmware.aic.nouart
+++ b/DWC_HDCP2_BASE_ESM_Firmware/firmware/firmware.aic.nouart
@@ -2,6 +2,7 @@ PKf = 0x00112233445566778899aabbccddeeff
 DUK = 0xffeeddccbbaa99887766554433221100
 IK = 0xffeeddccbbaa99887766554433221100
 IVc = 0xdeadbeeffedcba9876543210
+RKIV = 0x00112233445566778899aabbccddeeff
 BBRcode = 6144
 BBRdwb = 3072
 CLL = 64
```

<!-- Source EN PDF p.8, block 51 -->

2\. Appelez l'interface de la bibliothèque libhdcp.so pour flasher RKIV dans le stockage du fournisseur :

<!-- Source EN PDF p.8, block 52 -->

```text
int main(void)
{
    uint8_t rkiv[] = {0x00, 0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77,
                      0x88, 0x99, 0xaa, 0xbb, 0xcc, 0xdd, 0xee, 0xff};
    hdcp_rkiv_write(rkiv, 16);
    return 0;
}
```

<!-- Source EN PDF p.8, block 53 -->

3\. Si vous clignez le HDCP2x RX KEY, devez reflasher RKIV à nouveau.

<!-- Source EN PDF p.8, block 54 -->

4\. hdcp2_tx_rx doit être mis à jour en version 3.4 ou supérieure.

<!-- Source EN PDF p.9, block 55 -->

```text
rk3588_t:/ # logcat | grep HDCP2
03-16 07:36:03.988 347 347 D HDCP2 : hdcp2 version v3.4
03-16 07:36:03.988 347 347 D HDCP2 : HDCP Port: 1
03-16 07:36:03.991 347 347 D HDCP2 : Firmware: [1]
```

<!-- Source EN PDF p.9, block 56 -->

## 3. Configuration et description de HDCP1.4 {#3-hdcp14-configuration-and-description}

<!-- Source EN PDF p.9, block 57 -->

### 3.1 HDMIRX {#31-hdmirx}

<!-- Source EN PDF p.9, block 58 -->

#### 3.1.1Configuration du dts {#311-dts-configuration}

<!-- Source EN PDF p.9, block 59 -->

Ne prend en charge que HDCP 1.4 :

<!-- Source EN PDF p.9, block 60 -->

```text
&hdmirx_ctrler {
    status = "okay";
    hdcp1x-enable;
};
```

<!-- Source EN PDF p.9, block 61 -->

Activer HDCP2.3 permet également HDCP1.4 par défaut :

<!-- Source EN PDF p.9, block 62 -->

```text
&hdmirx_ctrler {
    status = "okay";
    hdcp2x-enable;
};
```

<!-- Source EN PDF p.9, block 63 -->

#### 3.1.2 Clignotement des touches {#312-key-flashing}

<!-- Source EN PDF p.9, block 64 -->

##### 3.1.2.1 Clignotement de l'outil RK {#3121-rk-tool-flashing}

<!-- Source EN PDF p.9, block 65 -->

Outil de partage et de conversion de clé obtenu à partir du SDK :

<!-- Source EN PDF p.9, block 66 -->

La boîte à outils RKTools/windows/Rockchip_HdcpKey_Writer_V1.0.1.7z contient la division et la conversion
outils pour KeyConvertor clé. Mise à jour de KeyConvertor-V2.0.5 permet de diviser en un seul
bin avec une clé.

<!-- Source EN PDF p.9, block 67 -->

Outil de flashage de clé obtenu à partir du SDK :

<!-- Source EN PDF p.9, block 68 -->

```text
RKTools/windows/Rockchip_HdcpKey_Writer_V1.0.1.7z
```

<!-- Source EN PDF p.9, block 69 -->

Tout d’abord, utilisez l’outil de fractionnement et de conversion de clé pour extraire des clés spécifiques du fichier de clé d’origine, puis convertissez la clé en une clé clignotante avec le suffixe .skf.

<!-- Source EN PDF p.10, block 70 -->

Si vous n'utilisez pas les outils fournis par RK pour flasher/écrire, la clé doit être divisée en fichiers individuels contenant chacun une clé. Ceci peut être réalisé en entrant 1 dans le champ « Nombre de clés par fichier » lors de l'extraction, puis en cliquant sur Extraire pour générer des fichiers de clés individuels. Aucune conversion au format .skf n'est requise.

<!-- Source EN PDF p.10, block 71 -->

![Chiffre technique source — PDF 10](/assets/localized/figures/en/8df7dc1554493cc4c6fe.webp)

<!-- Source EN PDF p.10, block 72 -->

L'appareil entre en mode Loader, et l'outil clignotant sélectionne les options "hdcp1.4Hdmirx" et "RK3588". La clé RK3588 HDCP1.4 a ajouté le chiffrement AES, donc "Do AES" est une fonctionnalité optionnelle. Si elle n'est pas sélectionnée, seul le chiffrement SEED est appliqué. Le sélectionner effectuera le chiffrement AES en plus du chiffrement SEED pour une sécurité accrue. Importez ensuite le fichier .skf ci-dessus et cliquez sur écrire pour terminer le processus de clignotant de la clé.

<!-- Source EN PDF p.10, block 73 -->

Remarque : L'outil passe automatiquement à la clé suivante après avoir terminé une clé.

<!-- Source EN PDF p.11, block 74 -->

![Chiffre technique source — PDF 11](/assets/localized/figures/en/428d270705a34aa20939.webp)

<!-- Source EN PDF p.11, block 75 -->

##### 3.1.2.2 Flashage d'outils développés par le client {#3122-customer-self-developed-tool-flashing}

<!-- Source EN PDF p.11, block 76 -->

Vous pouvez développer votre propre application pour appeler l'interface libhdcp.so, chiffrer la CLÉ et écrire en flash sur le stockage du fournisseur.

<!-- Source EN PDF p.11, block 77 -->

### 3.2 HDMITX {#32-hdmitx}

<!-- Source EN PDF p.11, block 78 -->

HDMI TX HDCP 1.4 ne nécessite pas de configuration spéciale pour dts et le pilote est enregistré par défaut.

<!-- Source EN PDF p.11, block 79 -->

Pour une utilisation normale, la CLÉ doit d'abord être divisée et convertie. Les outils et méthodes utilisés sont les mêmes que ceux pour HDMIRX, en référence à la section 3.1.2.1.

<!-- Source EN PDF p.12, block 80 -->

![Chiffre technique source — PDF 12](/assets/localized/figures/en/8562a086d7825d64208e.webp)

<!-- Source EN PDF p.12, block 81 -->

Flashing the KEY utilise le même outil que RX. L'appareil entre en mode Chargeur, puis cliquez sur "Paramètres" dans l'outil flashing et vérifiez les options: "hdcp1.4 Hdmitx", "RK3588", "Force Write", "Single Write". Ensuite, importez le fichier .skf converti et cliquez sur "Ecrire" pour terminer le processus flashing KEY.

<!-- Source EN PDF p.12, block 82 -->

Remarque : Après avoir complété une clé, l'outil passe automatiquement à la clé suivante.

<!-- Source EN PDF p.12, block 83 -->

### 3.3 DPTX {#33-dptx}

<!-- Source EN PDF p.12, block 84 -->

#### 3.3.1Configurationdts {#331-dts-configuration}

<!-- Source EN PDF p.12, block 85 -->

Le pilote DPTX prend en charge nativement HDCP1.4, et aucune configuration de dts supplémentaire n'est requise.

<!-- Source EN PDF p.12, block 86 -->

#### 3.3.2 Clignotement des touches {#332-key-flashing}

<!-- Source EN PDF p.12, block 87 -->

L'outil de division et de conversion de clé est compatible avec HDMI RX, en référence à la section 3.1.2.1.

<!-- Source EN PDF p.12, block 88 -->

Les outils utilisés pour clignoter le KEY sont les mêmes que ceux de HDMI RX. L'appareil entre en mode Chargeur. L'outil clignotant clique sur Paramètres et sélectionne les options "hdcp1.4 dp", "RK3588", "Force Write" et "Single Write". Importez ensuite le fichier .skf converti de la clé et cliquez sur Écrire pour terminer le processus clignotant. De plus, comme la clé RK3588 HDCP1.4, le chiffrement AES a été ajouté, de sorte que l'option "Do AES" est facultative. Si non sélectionnée, seul le chiffrement SEED est appliqué. Si sélectionné, le chiffrement AES est effectué au-dessus du chiffrement SEED.

<!-- Source EN PDF p.13, block 89 -->

![Chiffre technique source — PDF 13](/assets/localized/figures/en/74bed926fbb6a86b7ef5.webp)

<!-- Source EN PDF p.13, block 90 -->

## 4. Configuration et description de HDCP2.3 {#4-hdcp23-configuration-and-description}

<!-- Source EN PDF p.13, block 91 -->

### 4.1 HDMIRX {#41-hdmirx}

<!-- Source EN PDF p.13, block 92 -->

#### 4.1.1 Configuration du dts {#411-dts-configuration}

<!-- Source EN PDF p.13, block 93 -->

Activer HDCP2.3 va également activer HDCP1.4 par défaut :

<!-- Source EN PDF p.13, block 94 -->

```text
&hdcp1 {
    status = "okay";
};
&hdmirx_ctrler {
    status = "okay";
    hdcp2x-enable;
};
```

<!-- Source EN PDF p.14, block 95 -->

#### 4.1.2 Emballage du micrologiciel et des services de démarrage {#412-packaging-firmware-and-boot-services}

<!-- Source EN PDF p.14, block 96 -->

Decompressez DWC_HDCP2_BASE_ESM_Firmware dans un environnement Linux, puis copiez hdcp_receivers.bin dans le répertoire racine et les outils/ répertoire. Si la prise en charge HDMI TX est également nécessaire, hdcp_transmitter.bin peut être copié dans les mêmes répertoires.

<!-- Source EN PDF p.14, block 97 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_receivers.bin .
cp ../hdcp_receivers.bin tools/
```

<!-- Source EN PDF p.14, block 98 -->

Emballez le micrologiciel et la clé RX et exécutez le script build_rockchip_fw.sh

<!-- Source EN PDF p.14, block 99 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$ ./build_rockchip_fw.sh
```

<!-- Source EN PDF p.14, block 100 -->

Le processus d'empaquetage comportera plusieurs étapes qui demandent une saisie :

<!-- Source EN PDF p.14, block 101 -->

1\. Sélectionnez le type de firmware pour l'emballage, choisissez: 1 -construire le firmware pour HDMIRX et HDMITX, générant le ./firmware/hdpc2_hdmi.fw firmware.

<!-- Source EN PDF p.14, block 102 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 1
```

<!-- Source EN PDF p.14, block 103 -->

2\. Le nombre de KEY RX à créer doit être déterminé en fonction des exigences, telles que 10 ou 100, etc. Générer des KEY individuels et les stocker dans le fichier fw_hdcp_receivers_\*.bin sous le répertoire ./rxkeys/hdcpkeys?-?/. Si les clients utilisent leurs propres outils pour clignoter, le fichier fw_hdcp_receivers_\*.bin peut être clignoté directement.

<!-- Source EN PDF p.14, block 104 -->

```text
Create Rx Key Number:
10
......
Create 10 keys to tools/rxkeys/hdcpkeys1-10/
```

<!-- Source EN PDF p.14, block 105 -->

3\. Si les outils de RK sont utilisés pour flasher la CLÉ, les fichiers doivent être conditionnés au format .skf et stockés dans le répertoire ./rxkeys/hdcpkeys?-?/. Si l'outil RK n'est pas nécessaire pour le flashage, vous pouvez sélectionner « n » ici.

<!-- Source EN PDF p.14, block 106 -->

```text
Do want to pack these keys to .skf file? [y/n]:
y
10 file packed to ./rxkeys/hdcpkeys1-10/hdcprxkeys1-10.skf
```

<!-- Source EN PDF p.14, block 107 -->

Flash de clé du récepteur HDCP2.3

<!-- Source EN PDF p.14, block 108 -->

1\. Placez hdcp2_hdmi.fw dans le répertoire de projet de périphérique/rockchip/rk3588/, qui sera copié au fournisseur/firmware/hdcp2_hdmi.fw pendant la compilation.

<!-- Source EN PDF p.15, block 109 -->

2\. Utilisez l'outil RKDevInfoTool.exe, sélectionnez HDCP2X_HDMIRX pour importer le hdcprxkeys1-10.skf généré, et entrez le mode Chargeur pour flasher. Après avoir clignoté une clé, l'outil va automatiquement passer à la prochaine clé en attente de flashing.

<!-- Source EN PDF p.15, block 110 -->

3\. La clé HDCP2.3 ne nécessite pas de chiffrement AES, donc seulement "RK3588" et "hdcp2x hdmirx" doivent être sélectionnés ici.

<!-- Source EN PDF p.15, block 111 -->

![Chiffre technique source — PDF 15](/assets/localized/figures/en/08d6daa794734ae41ae1.webp)

<!-- Source EN PDF p.15, block 112 -->

Service hdcp2_rx_tx

<!-- Source EN PDF p.15, block 113 -->

Charger automatiquement les services au démarrage. Si des exceptions d'authentification se produisent, vous pouvez utiliser logcat \ ♥ grep HDCP2 pour afficher les journaux correspondants.

<!-- Source EN PDF p.15, block 114 -->

### 4.2 HDMITX {#42-hdmitx}

<!-- Source EN PDF p.15, block 115 -->

#### 4.2.1 Configuration du dts {#421-dts-configuration}

<!-- Source EN PDF p.15, block 116 -->

Les modules HDMITX et HDMIRX partagent un module HDCP commun. Activer le HDCP 2.3 permettra également d'activer le HDCP 1.4 par défaut :

<!-- Source EN PDF p.15, block 117 -->

```text
&hdcp1 {
    status = "okay";
};
```

<!-- Source EN PDF p.15, block 118 -->

Activer HDMI se réfère à -Rockchip_Developer_Guide_HDMI_CN.

<!-- Source EN PDF p.16, block 119 -->

#### 4.2.2 Emballage du micrologiciel et des services de démarrage {#422-packaging-firmware-and-boot-services}

<!-- Source EN PDF p.16, block 120 -->

Décompresser DWC_HDCP2_BASE_ESM_Firmware dans un environnement Linux, puis copier hdcp_transmitter.bin dans le répertoire racine et le répertoire outils/. Si le support HDMI RX est également nécessaire, hdcp_receivers.bin doit également être copié dans les mêmes répertoires.

<!-- Source EN PDF p.16, block 121 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_receivers.bin .
cp ../hdcp_receivers.bin tools/
```

<!-- Source EN PDF p.16, block 122 -->

Emballez le micrologiciel et la clé TX et exécutez le script build_rockchip_fw.sh.

<!-- Source EN PDF p.16, block 123 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$ ./build_rockchip_fw.sh
```

<!-- Source EN PDF p.16, block 124 -->

Le processus d'empaquetage comportera plusieurs étapes qui demandent une saisie :

<!-- Source EN PDF p.16, block 125 -->

Sélectionnez le type de firmware pour l'emballage. Si vous supportez les deux HDMI TX/RX, choisissez : 1 -build firmware pour HDMIRX et HDMITX. Si vous supportez uniquement HDMITX, choisissez : 2 -build firmware pour HDMITX seulement. Le firmware généré final sera ./firmware/hdpc2_hdmi.fw.

<!-- Source EN PDF p.16, block 126 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 2
```

<!-- Source EN PDF p.16, block 127 -->

Service hdcp2_rx_tx

<!-- Source EN PDF p.16, block 128 -->

Charger automatiquement les services au démarrage. Si des exceptions d'authentification se produisent, vous pouvez utiliser logcat \ ♥ grep HDCP2 pour afficher les journaux correspondants.

<!-- Source EN PDF p.16, block 129 -->

### 4.3 DPTX {#43-dptx}

<!-- Source EN PDF p.16, block 130 -->

#### 4.3.1 Configuration du dts {#431-dts-configuration}

<!-- Source EN PDF p.16, block 131 -->

DPTX utilise le module HDCP0 pour activer la fonctionnalité HDCP2.3 :

<!-- Source EN PDF p.16, block 132 -->

```text
&hdcp0 {
    status = "okay";
};
```

<!-- Source EN PDF p.16, block 133 -->

L'activation de HDCP2.3 permettra également d'activer HDCP1.4 par défaut.

<!-- Source EN PDF p.17, block 134 -->

#### 4.3.2 Emballage du micrologiciel et des services de démarrage {#432-packaging-firmware-and-boot-services}

<!-- Source EN PDF p.17, block 135 -->

Décompresser DWC_HDCP2_BASE_ESM_Firmware dans un environnement Linux, puis copier hdcp_transmitter.bin dans le répertoire racine et les outils/ répertoire.

<!-- Source EN PDF p.17, block 136 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_receivers.bin .
cp ../hdcp_receivers.bin tools/
```

<!-- Source EN PDF p.17, block 137 -->

Emballez le micrologiciel et la clé TX et exécutez le script build_rockchip_fw.sh.

<!-- Source EN PDF p.17, block 138 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$ ./build_rockchip_fw.sh
```

<!-- Source EN PDF p.17, block 139 -->

Le processus d'emballage vous demandera de saisir :

<!-- Source EN PDF p.17, block 140 -->

Sélectionnez le type d'emballage du firmware : 3 - construire le firmware pour DP, pour générer ./firmware/hdpc2_dp.fw firmware.

<!-- Source EN PDF p.17, block 141 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 3
```

<!-- Source EN PDF p.17, block 142 -->

Pour les systèmes Android, pour copier hdcp2_dp.fw sur /vendor/firmware/hdcp2_dp.fw, le patch suivant peut être ajouté sous matériel/rockchip/hdcp2:

<!-- Source EN PDF p.17, block 143 -->

```text
diff --git a/device.mk b/device.mk
index 6d6c328..d7ba0a2 100644
--- a/device.mk
+++ b/device.mk
@@ -82,6 +82,12 @@ ifeq ($(strip $(USE_PRODUCT_HDCP2_HDMI_FW)), true)
         $(LOCAL_PATH)/hdcp2_hdmi.fw:vendor/firmware/hdcp2_hdmi.fw
 endif
+USE_PRODUCT_HDCP2_DP_FW := $(shell test -f $(LOCAL_PATH)/hdcp2_dp.fw && echo true)
+ifeq ($(strip $(USE_PRODUCT_HDCP2_DP_FW)), true)
+ PRODUCT_COPY_FILES += \
+ $(LOCAL_PATH)/hdcp2_dp.fw:vendor/firmware/hdcp2_dp.fw
+endif
+
 #
 # add Rockchip properties here
 #
```

<!-- Source EN PDF p.17, block 144 -->

Placez hdcp2_dp.fw dans le répertoire de projet de périphérique/rockchip/rk3588/. Il sera copié sur /vendor/firmware/hdcp2_dp.fw pendant la compilation.

<!-- Source EN PDF p.17, block 145 -->

Pour les systèmes Linux, copiez hdcp2_dp.fw vers /system/etc/firmware/hdcp2_dp.fw.

<!-- Source EN PDF p.17, block 146 -->

Service hdcp2_rx_tx

<!-- Source EN PDF p.18, block 147 -->

Pour les systèmes Android, les correctifs suivants doivent être ajoutés sous hardware/rockchip/hdcp2 :

<!-- Source EN PDF p.18, block 148 -->

```text
diff --git a/init.hdcp2-host.rc b/init.hdcp2-host.rc
index 5a9bee8..57eef7e 100644
--- a/init.hdcp2-host.rc
+++ b/init.hdcp2-host.rc
@@ -1,7 +1,14 @@
 #on early-boot
 on post-fs
+ start hdcp2_dp
     start hdcp2_hdmi
+service hdcp2_dp /vendor/bin/hdcp2_tx_rx 0
+ class core
+ oneshot
+ disabled
+ group root system net_admin net_bt
+ capabilities DAC_OVERRIDE
 service hdcp2_hdmi /vendor/bin/hdcp2_tx_rx 1
     class core
```

<!-- Source EN PDF p.18, block 149 -->

Le service peut être automatiquement chargé au démarrage du système. Si des anomalies d'authentification se produisent, vous pouvez utiliser logcat \ . grep HDCP2 pour afficher les journaux correspondants.

<!-- Source EN PDF p.18, block 150 -->

## 5. Vérification de l'état du HDCP {#5-hdcp-status-check}

<!-- Source EN PDF p.18, block 151 -->

### 5.1 HDMIRX {#51-hdmirx}

<!-- Source EN PDF p.18, block 152 -->

```text
cat /sys/class/misc/hdmirx_hdcp/status
```

<!-- Source EN PDF p.18, block 153 -->

```text
HDCP Disable: HDCP is not enabled
HDCP1.4: Authenticated start: during authentication process
HDCP1.4: Authentication success: Authentication successful
HDCP1.4: Authentication failed: Authentication failed
HDCP1.4: Unknown status: Unknown status
```

<!-- Source EN PDF p.18, block 154 -->

```text
HDCP Disable: HDCP is not enabled
HDCP2.3: Authentication success: Authentication successful
HDCP2.3: Authenticated failed: Authentication failed
HDCP2.3: No dectypted: Source end did not enable HDCP2.x
```

<!-- Source EN PDF p.18, block 155 -->

La source n'a pas activé le cryptage HDCP ou n'est pas connectée à une source de signal :

<!-- Source EN PDF p.19, block 156 -->

```text
HDCP2.3: No dectypted
HDCP1.4: Unknown status
```

<!-- Source EN PDF p.19, block 157 -->

### 5.2 HDMITX {#52-hdmitx}

<!-- Source EN PDF p.19, block 158 -->

L'état HDMITX doit être vérifié via la PROPRIÉTÉ DRM. Un exemple de propriétés de visualisation utilisant le

<!-- Source EN PDF p.19, block 159 -->

Commande modetest -c :

<!-- Source EN PDF p.19, block 160 -->

```text
---------------------------------------------------------------------
Content Protection:
                flags: enum
                enums: Undesired=0 Desired=1 Enabled=2
                value: 2
Undesired: Disable HDCP.
Desired: Enable HDCP.
Enabled: HDCP has been enabled and authenticated successfully.
---------------------------------------------------------------------
HDCP Content Type:
                flags: enum
                enums: HDCP Type0=0 HDCP Type1=1
                value: 0
HDCP Type0: If either HDCP 1.4 or HDCP 2.3 authentication succeeds at any level, normal
video output is permitted.
HDCP Type1: Must be successfully authenticated with HDCP2.3 to output a normal display.
Note: The current version of the driver does not actually support this feature. By default,
any level of successful authentication can output normally, so no configuration is required.
---------------------------------------------------------------------
hdcp_encrypted:
                flags: range
                values: 0 2
                value: 2
HDCP Authentication Level:
    0: HDCP unauthorized.
    1: hdcp1.4.
    2: hdcp2.3.
---------------------------------------------------------------------
```

<!-- Source EN PDF p.19, block 161 -->

### 5.3 DPTX {#53-dptx}

<!-- Source EN PDF p.19, block 162 -->

La méthode de visualisation est la même que pour HDMITX.

<!-- Source EN PDF p.20, block 163 -->

## 6. Analyse des questions communes {#6-common-issues-analysis}

<!-- Source EN PDF p.20, block 164 -->

### 6.1 Défaut d'initialisation hdcp2_tx_rx {#61-hdcp2_tx_rx-initialization-failure}

<!-- Source EN PDF p.20, block 165 -->

Afficher le journal :

<!-- Source EN PDF p.20, block 166 -->

```text
logcat | grep HDCP
```

<!-- Source EN PDF p.20, block 167 -->

```text
Failed to open firmware file [vendor/firmware/hdcp2_hdmi.fw] // indicating the firmware was
not imported
```

<!-- Source EN PDF p.20, block 168 -->

```text
Failed to open firmware driver /dev/hl_dev1 // indicating the hdcp driver is not loaded. The
DTS needs to enable the corresponding hdcp1 node.
```

<!-- Source EN PDF p.20, block 169 -->

```text
07-14 10:53:17.033 2042 2042 D HDCP2 : hdcp2 version v3.0
07-14 10:53:17.033 2042 2042 D HDCP2 : HDCP Port: 1
07-14 10:53:17.034 2042 2042 D HDCP2 : Firmware: [1]
07-14 10:53:17.034 2042 2042 D HDCP2 : 223664 bytes
07-14 10:53:17.034 2042 2042 D HDCP2 : check rx key ok
07-14 10:53:17.034 2042 2042 D HDCP2 : rxkey read from vendor success, rxkey_len = 1000
07-14 10:53:17.034 2042 2042 D HDCP2 : Host Library version V0201
07-14 10:53:17.035 2042 2042 D HDCP2 : Exiting with err=1
```

<!-- Source EN PDF p.20, block 170 -->

Si le programme se termine directement sans aucun message d'erreur, vous pouvez l'exécuter manuellement pour vérifier l'erreur correspondante :

<!-- Source EN PDF p.20, block 171 -->

```text
console:/ # ./vendor/bin/hdcp2_tx_rx 1 &
[1] 2799
console:/ # device name = /dev/hl_dev1
<INFO> [external/hdcp/host_library/core_lib/host_lib_core.c:1199] [PID:2799] hlInst->driver->instance [0xee2401d0]
<INFO> [external/hdcp/host_library/core_lib/host_lib_core.c:1200] [PID:2799] hlInst->driver
[0xff8088f0:223664]
<WARN> [external/hdcp/host_library/core_lib/host_lib_core.c:1206] [PID:2799] Error in
file:external/hdcp/host_library/core_lib/host_lib_core.c, functio]
<ERROR> [external/hdcp/host_library/core_lib/host_lib_core.c:137] [PID:2799]
hostlib_init_mem failed
Failed HLC_Initialize, error -6
The logs of this type are caused by firmware packaging issues, which may be due to incorrect
KEY, improper DUK/PKf configuration, or incorrect packaging method. Refer to [HDCP 2.3
Firmware Packaging Instruction].
```

<!-- Source EN PDF p.20, block 172 -->

```text
HLC_HDCPRX_LoadRxDwb failed // Indicates RX KEY is incorrect
```

<!-- Source EN PDF p.21, block 173 -->

### 6.2 Écran noir ou écran vert HDMIRX irrécupérable après débranchement et branchement {#62-hdmirx-black-screen-or-green-screen-unrecoverable-after-unplug-and-plug}

<!-- Source EN PDF p.21, block 175 -->

Vérifiez d'abord si la valeur hdcp2x-enable dans les dts est activée. Vérifiez la valeur en exécutant le chat /sys/class/misc/hdmirx_hdcp/enable pour voir s'il est réglé à 2.

<!-- Source EN PDF p.21, block 176 -->

Si hdcp2x-enable est activé, le service hdcp2_tx_rx doit être chargé, sinon il peut donner lieu à un écran noir ou vert. Vous pouvez le confirmer en exécutant logcat \ ♥ grep HDCP2 .

<!-- Source EN PDF p.21, block 177 -->

Si hdcp2_tx_rx a déjà été chargé, il est nécessaire de confirmer si elle est sortie anormalement. Utilisez également logcat \ . grep HDCP2 pour vérifier.

<!-- Source EN PDF p.21, block 178 -->

echo 0 > /sys/class/misc/hdmirx_hdcp/enable reprend son fonctionnement normal après, confirmant le problème mentionné ci-dessus.

<!-- Source EN PDF p.21, block 179 -->

### 6.3 Permettant simultanément HDCP2.3 sur HDMITX + HDMIRX, lors du débranchement de RX, TX clignote un écran déformé {#63-simultaneously-enabling-hdcp23-on-hdmitx--hdmirx-when-unplugging-rx-tx-flashes-a-distorted-screen}

<!-- Source EN PDF p.21, block 180 -->

Comme HDMIRX et HDMITX partagent le contrôleur HDCP2.3, le débranchement de RX pendant l'aperçu réinitialise le contrôleur, ce qui cause une anomalie du contrôleur HDCP2.3. Après avoir détecté l'anomalie du contrôleur, hdcp2_tx_rx réinitialise et réauthentifie, ce qui donne lieu à un court objet d'écran. Il est recommandé de ne pas activer HDCP2.3 simultanément pour TX et RX.

{% endraw %}

