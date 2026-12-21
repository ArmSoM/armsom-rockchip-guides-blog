---
title: 'Rockchip Anti-Copy Board: solutions de bas, de moyen et de haut niveau'
description: 'Rockchip Anti-Copy Board: solutions de bas, de moyen et de haut niveau — V1.2.0.'
translation_key: 141-rockchip-anti-copy-board
slug: 141-rockchip-anti-copy-board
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
- Sécurité
excerpt: 'Rockchip Anti-Copy Board: solutions de bas, de moyen et de haut niveau — V1.2.0.'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Contenu technique complet des originaux chinois et anglais V1.2.0 (17 pages chacune). Cette référence de plate-forme ArmSoM nécessite de vérifier les capacités de SoC OTP/TEE et de faire correspondre U-Boot, rk_tee_user et SDK/BSP. Aucune version universelle du noyau n'est spécifiée et le support n'est pas implicite pour chaque panneau ArmSoM. Les plateformes sont listées par solution. Aucune validation matérielle ArmSoM n'a été effectuée; les commandes et les sorties sont des exemples de fournisseurs.

> La programmation et le verrouillage des clés en OTP peuvent être irréversibles; les erreurs peuvent empêcher le démarrage ou rendre les données inutilisables. La publication n'est pas autorisée à l'exécuter. Valider sur des cartes d'essai dédiées et préparer des procédures de gestion, de récupération et de production des clés. Aucune commande de programmation, de verrouillage ou de configuration de sécurité n'a été exécutée. La source §4.4 introduction dit niveau intermédiaire bien que situé dans le chapitre de haut niveau; cette question source est conservée. Les images d'outils dans le PDF anglais contiennent également des étiquettes de l'interface utilisateur chinoise.

[ArmSoM Docs](https://docs.armsom.org/) · [Rockchip U-Boot](https://github.com/rockchip-linux/u-boot)

## 1 Aperçu général {#1-overview}

Les puces Rockchip fournissent une technologie anti-copie pour protéger le micrologiciel client, les données privées et le code de base. Il empêche la copie et l'utilisation non autorisées de micrologiciels/données privées et de pertes commerciales connexes. Trois solutions sont décrites : de bas niveau, de moyen et de haut niveau. Les clients peuvent choisir n'importe lequel.

## 2 Solution de faible niveau {#2-low-level-solution}

### 2.1 Principe {#21-principle}

Rockchip programme un CPUID unique dans chaque puce OTP pendant la fabrication. Lire CPUID et le chiffrer avec une clé symétrique pour obtenir ENC-CPUID, qui peut être stocké dans le stockage du fournisseur. Après le démarrage, lire ENC-CPUID du stockage du fournisseur, le décrypter à DEC-CPUID et le comparer avec CPUID. Un défaut de correspondance indique un périphérique non autorisé, qui est redémarré pour empêcher la copie.

![Figure 1: schéma technique/capture d'écran, page 4 de la source anglaise](/docs/rockchip-anti-copy-board/assets/en-p004-figure-01.webp)

*Figure 1: diagramme technique/capture d'écran, page 4 de la source en anglais*

La sécurité dépend de la protection de la clé. Évitez d'intégrer la clé de texte simple directement dans le code; la source recommande de l'obfuscader avant de l'intégrer pour rendre la récupération basée sur le désassemblage plus difficile. ENC-CPUID réside dans le stockage des fournisseurs; effacer flash efface que partition et perd ENC-CPUID, donc il doit être programmé à nouveau après effacement.

### 2.2 Plates-formes supportées {#22-supported-platforms}

La source indique que les plateformes avec OTP sur puce supportent cette solution. Vérifier /sys/bus/nvmem/devices/rockchip-otp0/nvmem: l'existence du noeud est le critère de source pour le support.

### 2.3 Étapes d'utilisation {#23-usage-steps}

Étapes pour la solution de bas niveau:

1. Générer une clé symétrique privée, lire CPUID de l'OTP et chiffrer CPUID en utilisant Key et AES pour obtenir ENC-CPUID.

2. Écrire ENC-CPUID au stockage des fournisseurs. Obfuscace Key pour améliorer la protection et intégrer la clé obfusquée dans le code d'application.

3. Au moment de l'exécution, l'application lit ENC-CPUID depuis le stockage du fournisseur, le déchiffre avec Key vers DEC-CPUID et lit CPUID.

4. Comparer DEC-CPUID et CPUID. Selon le résultat, continuer l'exécution normale ou redémarrer immédiatement.

### 2.4 Diagramme de flux complet {#24-complete-flowchart}

Diagramme complet de la solution de bas niveau:

![Figure 2: Schéma technique/capture d'écran, page 6 de la source anglaise](/docs/rockchip-anti-copy-board/assets/en-p006-figure-01.webp)

*Figure 2: schéma technique/capture d'écran, page 6 de la source en anglais

### 2.5 Exemple de référence {#25-reference-example}

1. Programme ENC-CPUID en utilisant BoardProofTool. Reprise de la prise en charge pendant le démarrage pour entrer en mode Chargeur. Créez low.bin, modifiez-le en hexadécimal et insérez une clé de 32 octets. Ouvrez le tableauProofTool.exe, cliquez sur le sélecteur de clé (密钥), choisissez low.bin et cliquez sur Execute (执行).

![Figure 3: Schéma technique/capture d'écran, source anglaise page 7](/docs/rockchip-anti-copy-board/assets/en-p007-figure-01.webp)

*Figure 3: schéma technique/capture d'écran, page 7 de la source en anglais*

BoardProofTool appelle U-Boot rkusb_do_read_otp pour lire le CPUID, le chiffre automatiquement avec la clé de ENC-CPUID, et appelle U-Boot vendor_storage_write pour stocker ENC-CPUID.

2. Programme ENC-CPUID depuis l'espace utilisateur avec rk_anti_copy_board. Les sources sont en rk_tee_user/v2/host/rk_anti_copy_board. Commandes de construction Android :

```text
cd /home1/xxxx/rk_android_13
source build/envsetup.sh
lunch rk3568_t-userdebug
cd /home1/xxxx/rk_android_13/external/rk_tee_user/v2
./build.sh ta
mm

//copy to device
adb push Y:\rk_android_13\out\target\product\rk3568_t\vendor\bin\rk_anti_copy_board /vendor/bin
```

Commandes de construction Linux :

```text
cd /home1/xxxx/rk_px30_linux/external/security/rk_tee_user/v2
rm -rf out/
./build.sh 6432

//copy to device
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\rk_anti_copy_board\rk_anti_copy_board /usr/bin
```

Commande d'essai & #160;:

```text
root@RK3588:/# rk_anti_copy_board low_gen
generate enc_cpuid success!
```

3. Vérifier l'autorisation de l'appareil depuis l'espace utilisateur avec rk_anti_copy_board. Commande d'essai & #160;:

```text
root@RK3588:/# rk_anti_copy_board low_verify
verify success!
```

## 3 Solution de niveau intermédiaire {#3-mid-level-solution}

### 3.1 Principe {#31-principle}

OTP réserve de l'espace pour les données anti-copies client. Générer des données privées et MAC et choisir une fonction func telle que MAC = func(DATA). Programmer les données dans le BTP et intégrer le code MAC dans le code d'application fiable (TA). Après le démarrage, invoquez l'AT pour lire les données de OTP et vérifiez si DATA et MAC obéissent à la relation sélectionnée. Un défaut de concordance indique un appareil non autorisé et déclenche un redémarrage.

![Figure 4: schéma technique/capture d'écran, source anglaise page 8](/docs/rockchip-anti-copy-board/assets/en-p008-figure-01.webp)

*Figure 4: schéma technique/capture d'écran, page 8 de la source en anglais*

La sécurité dépend de la protection des données. Le noyau ne peut pas le lire; seule une application de confiance peut le faire. Suivez le chapitre TA-signature de Rockchip_Developer_Guide_TEE_SDK_CN.md et signez le TA avec votre propre clé pour empêcher les TA non autorisées de fuiter des données.

### 3.2 Plates-formes supportées {#32-supported-platforms}

RV1109, RV1126, RK3566, RK3568, RK3588, RK3528, RK3562, RV1106, RK3576, RV1103B, RK3506, RV1126B

### 3.3 Étapes d'utilisation {#33-usage-steps}

Étapes pour la solution de niveau intermédiaire:

1. Générer des données privées, sélectionner func et calculer MAC = func(DATA).

2. Programmez les données dans le BTP, développez une TA et intégrez MAC dans son code.

3. L'application en cours d'exécution appelle l'AT. L'AT lit les données de l'OTP, vérifie les données contre MAC et renvoie le résultat de la correspondance.

4. L'application continue normalement ou immédiatement de redémarrer en fonction du résultat de la correspondance.

### 3.4 Diagramme de flux complet {#34-complete-flowchart}

Diagramme complet de la solution de niveau intermédiaire:

![Figure 5 : Schéma technique/capture d'écran, source anglaise page 10](/docs/rockchip-anti-copy-board/assets/en-p010-figure-01.webp)

*Figure 5 : schéma technique/capture d'écran, page 10 de la source anglaise

### 3.5 Exemple de référence {#35-reference-example}

1. Programmez les données dans le BTP avec BoardProofTool. Maintenez la récupération pendant le démarrage pour entrer dans Chargeur. Créer mid.bin dans un éditeur de hexagones contenant 16 octets de données anti-copies privées. Sélectionnez le fichier de données (数据) dans BoardProofTool.exe et exécutez (执行). OTP est programmable une fois : chaque appareil peut avoir ces données privées écrites une seule fois.

![Figure 6 : Schéma technique/capture d'écran, source anglaise page 11](/docs/rockchip-anti-copy-board/assets/en-p011-figure-01.webp)

*Figure 6 : schéma technique/capture d'écran, page 11 de la source anglaise*

2. Programmez les données dans OTP depuis l'espace utilisateur avec rk_anti_copy_board. Les sources sont en rk_tee_user/v2/host/rk_anti_copy_board. Commandes de construction Android :

```text
cd /home1/xxxx/rk_android_13
source build/envsetup.sh
lunch rk3568_t-userdebug
cd /home1/xxxx/rk_android_13/external/rk_tee_user/v2
./build.sh ta
mm

//copy to device
adb push Y:\rk_android_13\hardware\rockchip\optee\v2\arm64\libteec.so /vendor/lib64
adb push Y:\rk_android_13\hardware\rockchip\optee\v2\arm64\tee-supplicant /vendor/bin
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\rk_anti_copy_board\3d4fc699-2065-7bb9-33c7-b6529b43c91a.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\out\target\product\rk3568_t\vendor\bin\rk_anti_copy_board /vendor/bin
```

Commandes de construction Linux :

```text
cd /home1/xxxx/rk_px30_linux/external/security/rk_tee_user/v2
rm -rf out/
./build.sh 6432

//copy to device
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\libteec.so.1 /lib64
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\tee-supplicant /usr/bin
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\rk_anti_copy_board\3d4fc699-2065-7bb9-33c7-b6529b43c91a.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\rk_anti_copy_board\rk_anti_copy_board /usr/bin
```

Commande d'essai & #160;:

```text
root@RK3588:/# rk_anti_copy_board mid_gen
save data into OTP success!
```

3. Vérifier l'autorisation de l'appareil depuis l'espace utilisateur avec rk_anti_copy_board. Commande d'essai & #160;:

```text
root@RK3588:/# tee-supplicant &
root@RK3588:/# rk_anti_copy_board mid_verify
I/TA: Hello!
I/TA: verify success!
I/TA: Goodbye!
```

## 4 Solution de haut niveau {#4-high-level-solution}

### 4.1 Principe {#41-principle}

OTP réserve de l'espace pour les clés privées du client; voir clé de chiffrement OEM dans Rockchip_Developer_Guide_OTP_CN.md. Cette solution repose sur une clé de chiffrement OEM programmée pendant la production en usine. Pour empêcher la divulgation, le système expose une interface de programmation mais pas d'interface de lecture. Certaines plateformes supportent également le verrouillage de lecture du matériel : après le verrouillage, le processeur ne peut pas lire la clé. Choisissez des données en texte simple et chiffrez-les avec la clé privée de chiffrement OEM en utilisant AES pour obtenir des données enc. Stockez les données enc à un emplacement flash spécifié ou intégrez-les dans le code; configurez les données en texte simple dans l'application. Après le démarrage, décryptez les données enc avec la clé de chiffrement OEM pour les décroître et comparez-les avec les données. Le tapage avec des données/enc-data ou la copie d'un firmware flash vers une puce non autorisée provoque un décalage; l'appareil est alors considéré comme non autorisé et redémarré.

![Figure 7: schéma technique/capture d'écran, source anglaise page 13](/docs/rockchip-anti-copy-board/assets/en-p013-figure-01.webp)

* Figure 7 : schéma technique/capture d'écran, page 13 de la source en anglais*

Avantage: après avoir verrouillé la clé de chiffrement OEM, le processeur ne peut pas la lire, améliorant la confidentialité, l'intégrité et la résistance aux manipulations.

### 4.2 Plates-formes supportées {#42-supported-platforms}

RV1109, RV1126, RK3566, RK3568, RK3588, RK3528, RK3562, RV1106, RK3576, RV1103B, RK3506, RV1126B. Le verrouillage des clés est pris en charge sur RK3588, RK3528, RK3562, RK3576, RK3506 et RV1126B.

### 4.3 Étapes d'utilisation {#43-usage-steps}

Étapes pour la solution de haut niveau:

1. Générer une clé de chiffrement OEM privée, programmez-la dans OTP et verrouillez-la.

2. Configurez les données en texte clair dans le code de l'application.

3. Dans l'application, chiffrez les données avec la clé de chiffrement OEM pour enc-data et stockez-les à un emplacement flash spécifié ou intégrez-les dans le code.

![Figure 8: diagramme technique/capture d'écran, source anglaise page 14](/docs/rockchip-anti-copy-board/assets/en-p014-figure-01.webp)

* Figure 8 : schéma technique/capture d'écran, page 14 de la source en anglais*

4. Après le démarrage, l'application déchiffre flash enc-data avec la clé de chiffrement OEM pour décroître les données et les compare avec les données en texte simple dans son code. Continuez normalement ou redémarrez immédiatement selon le résultat.

![Figure 9 : Schéma technique/capture d'écran, source anglaise page 14](/docs/rockchip-anti-copy-board/assets/en-p014-figure-02.webp)

* Figure 9 : schéma technique/capture d'écran, source anglaise page 14*

### 4.4 Diagramme de flux complet {#44-complete-flowchart}

Schéma de flux complet de la solution de niveau intermédiaire (formulation de la source dans le chapitre de haut niveau) :

![Figure 10: Schéma technique/capture d'écran, source anglaise page 15](/docs/rockchip-anti-copy-board/assets/en-p015-figure-01.webp)

* Figure 10 : schéma technique/capture d'écran, page 15 de la source anglaise

### 4.5 Exemple de référence {#45-reference-example}

1. Programme Clé de chiffrement OEM avec BoardProofTool. Maintenez la récupération pendant le démarrage pour entrer dans Chargeur. Créez high.bin dans un éditeur hexagonal avec une clé privée de chiffrement OEM de 16 octets (24 ou 32 octets sont également pris en charge). Dans BoardProofTool.exe, choisissez Key Index, sélectionnez high.bin via le contrôle de la clé (密钥) et exécutez (执行). OTP est programmable une fois : chaque appareil peut programmer une clé privée de chiffrement OEM une seule fois pour le même index de clé.

![Figure 11: schéma technique/capture d'écran, source anglaise page 16](/docs/rockchip-anti-copy-board/assets/en-p016-figure-01.webp)

*Figure 11 : schéma technique/capture d'écran, page 16 de la source en anglais*

2. Programme clé de chiffrement OEM de l'espace utilisateur en utilisant rk_anti_copy_board. Les sources sont en rk_tee_user/v2/host/rk_anti_copy_board. Construire comme pour la solution de bas niveau; la procédure n'est pas répétée. Commande d'essai & #160;:

```text
root@RK3588:/# rk_anti_copy_board high_gen
```

3. Vérifier l'autorisation de l'appareil depuis l'espace utilisateur avec rk_anti_copy_board. Commande d'essai & #160;:

```text
root@RK3588:/# rk_anti_copy_board high_verify
```

### 4.6 Extensions de solutions {#46-solution-extensions}

Extendez la clé de chiffrement OEM au besoin. Par exemple, chiffrez les données critiques au repos et décryptez-les après le démarrage lorsque nécessaire. Le code de base peut également être chiffré avec la clé de chiffrement OEM, puis déchiffré avant l'exécution après le démarrage.

## 5 Sécurité renforcée {#5-extended-security}

Combiner la protection anti-copie avec les technologies de sécurité suivantes pour réduire davantage le risque de copie et améliorer la sécurité du système.

- Secure Boot: valider le firmware au démarrage, s'assurer que le firmware n'est pas modifié et empêcher les programmes non autorisés. Voir la documentation Secure Boot pour les étapes de flux et d'application.
- cryptage du micrologiciel : chiffrer le micrologiciel avant de le programmer et le décrypter uniquement pendant le démarrage, empêchant l'accès non autorisé au micrologiciel flash en texte simple et l'analyse du démontage.

{% endraw %}
