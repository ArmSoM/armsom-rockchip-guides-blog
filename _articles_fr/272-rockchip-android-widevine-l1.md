---
title: Intégrer et vérifier Widevine L1 sur Rockchip Android 14
description: Intégrer et vérifier Widevine L1 sur Rockchip Android 14
excerpt: Intégrer et vérifier Widevine L1 sur Rockchip Android 14
translation_key: 272-rockchip-android-widevine-l1
slug: 272-rockchip-android-widevine-l1
lang: fr
date: '2026-10-30'
author: Rédaction ArmSoM · documentation source Rockchip
category: android
products: []
tags:
- ArmSoM
- Rockchip
- Android
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

D'après la méthode chinoise RK-SM-YF-773 V1.0.0. Son tableau liste Android14 sur RK3326, RK3399, RK3562, RK356x, RK3568, RK3576 et RK3588; aucun noyau n'est spécifié. Il s'agit d'une référence de plate-forme ArmSoM: correspondre au tableau , BSP Android , TEE / OEMCrypto , enregistrement et processus clé de production . Il ne certifie aucun produit pour L1 ou GMS. Aucun flash, enregistrement, téléchargement ou test matériel n'a été effectué. Il n'existe pas de PDF anglais; l'anglais/russe/allemand conserve les mêmes chiffres sources, certains déjà anglais.

## 1 Portée {#1-scope}

Intégrer le client Widevine DRM dans un appareil/SoC, en distinguant les mises à niveau GMS/AOSP et Android14 LR par rapport aux versions initiales IR, avec vérification et dépannage.

## 2 Écosystèmes {#2-ecosystem}

Focus sur le CDM et OEMCrypto HAL en rouge:

![Écosystème à grande surface (diagramme vectorielle source)](/docs/rockchip-android-widevine-l1/images/pdf-p03-1.webp)

Écosystème à grande surface (diagramme vectorielle source)

### 2.1 Prescriptions de la catégorie L1 {#21-l1-requirements}

1. Respectez strictement les exigences de sécurité de niveau 1 de Widevine.
2. Utiliser OEMCrypto conforme L1; construire CDM avec OEMCrypto compatible, normalement fourni par le fournisseur de chipset. Les fabricants d'appareils obtiennent la construction de ce fournisseur.
3. Obtenir un ID système valide en enregistrant la marque/modèle; les enregistrements sont IN_TESTING pendant l'intégration et LIBED avant la production.
4. Pouvoirs :2.0 demande une boîte à clés ;4.0 télécharge les données "密送" de la source, crée un projet Cloud et télécharge des clés. Ce terme de source ambigu doit être vérifié par rapport à la spécification de l'interface.
5. Terminer les tests d'intégration avant la libération.

### 2.2 Prescriptions de L3 {#22-l3-requirements}

Suivez les exigences de niveau3 et utilisez la bibliothèque préconstruite de Widevine. Aucune inscription, boîte à clés ou demande de certificat ne sont requises. Choisissez la bonne plateforme : les enregistrements utilisent des bases de données séparées et ne peuvent pas être échangés. La console d'intégration Widevine sert AOSP/CE(Linux); l'APFE sert GMS/GAS/AAOS.

## 3 Intégration Android DRM {#3-android-drm-integration}

### 3.1 Système général harmonisé {#31-gms}

Le SDK demandé par GMS inclut le fournisseur/widevine par défaut. Les appareils automobiles GAS/AAOS obtiennent un accès logiciel/document de l'équipe partenaire concernée. Leur code client, leurs tests et leurs plateformes de gestion sont séparés.

### 3.2 POSTE {#32-aosp}

Widevine prend directement en charge l'AOSP sans GMS. Flux de travail source :

![flux de travail d'intégration AOSP (diagramme vectoriel source)](/docs/rockchip-android-widevine-l1/images/pdf-p05-2.webp)

flux de travail d'intégration AOSP (diagramme vectoriel source)

### 3.2.1 Déroulement de la procédure L1 {#321-l1-workflow}

1. Obtenez L1 OEMCrypto du fournisseur de chipset.
2. [Request Integration Console access](https://developers.google.com/widevine/drm/device-management/ic-workflow/getting-access?hl=zh-cn), enregistrez des périphériques et demandez des boîtes à clés. Marque/modèle correspondent à la source orthographes product.ro.fabricant / product.ro.model; vérifier les préfixes de propriété dans le SDK.
3. Obtenir la source/lesdocs du MDP à `<branch>/libwvdrmengine` et `<branch>/libwvdrmengine/docs`. Placez sous AOSP ROOT/vendor/widevine pour la détection automatique de construction.
4. Exécuter `sh build_and_run_all_unit_tests.sh` dans WIDEVINE_ROOT/libwvdrmengine/, plus les essais d'intégration WVTS; CTS est recommandé.

### 3.2.2 Déroulement de la procédure L3 {#322-l3-workflow}

Bibliothèque : fournisseur/largevine/libwvdrmengine/level3/*/libl3oemcrypto.cpp. Pas d'enregistrement familial, de boîte à clés ou de demande de certificat.

### 3.2.3 Activer L1 {#323-enable-l1}

Dispositif de produit/puce/arche.../BoardConfig.mk:

```make
BOARD_WIDEVINE_OEMCRYPTO_LEVEL := 1
```

### 3.2.4 Service GMS (pas nécessaire pour le PAO) {#324-gms-service-not-needed-for-aosp}

Cette section source indique que la fourniture de 4,0 nécessite GMS, tout en décrivant plus tard l'enregistrement AOSP4.0. Résoudre contre la voie d'intégration réelle. Après la configuration, lancez le déjeuner à la racine SDK et vérifiez les valeurs :

```make
BUILD_WITH_GOOGLE_MARKET := true
```

```sh
get_build_var BOARD_WIDEVINE_OEMCRYPTO_LEVEL
get_build_var BUILD_WITH_GOOGLE_MARKET
```

### 3.2.5 Dépôt de la grande cuve {#325-widevine-repository}

Sauter pour Android14 IR. Pour les systèmes plus anciens mis à jour vers Android14 LR, dans le fournisseur / widevine:

```sh
cp -rf prebuilt/arm64/liboemcrypto_lr.so prebuilt/arm64/liboemcrypto.so
cp -rf prebuilt/arm/liboemcrypto_lr.so prebuilt/arm/liboemcrypto.so
```

La bibliothèque de la boîte à clés par défaut enregistre la valeur de provisionnement suivante. Après avoir remplacé les outils LR dans le hardware/rockchip/keymaster4/rockchip_rkp_service, seul le CSR par défaut est extrait:

```text
"provisioning":"OEMCrypto_Keybox"
```

```sh
cp -rf bin/arm/rockchip_rkp_factory_extraction_tool_lr bin/arm/rockchip_rkp_factory_extraction_tool
cp -rf bin/arm64/rockchip_rkp_factory_extraction_tool_lr bin/arm64/rockchip_rkp_factory_extraction_tool
```

```json
{"build_fingerprint":"rockchip/rk3562_u/...TXNlLWtleXM=","name":"default","serialno":"rk83991906"}
```

## 4 Ressources nécessaires {#4-provisioning-requirements}

Classification des sources par dispositif/OEMCrypto:

|Appareil|OEMCrypto|DICE|2.0|3.0|4,0 non-DICE|4,0 DICE|
|---|---|---|---|---|---|---|
|Nouveau|v18+|Oui|-|-|-|Requis(par défaut)|
|Nouveau|v17+|Non|Requis(par défaut)|Facultatif|Facultatif|-|
|Nouveau|v17 ou plus tôt|Non|Requis(par défaut)|Facultatif|-|-|
|Existence|v17+|Non|Requis(par défaut)|Facultatif|-|-|

### 4.1 OTA vers Android14(LR) {#41-ota-to-android14lr}

Utilisez Provisioning2.0 et clignotez la boîte à clés L1. Cet exemple abrégé n'est pas un véritable titre de compétence complet:

```xml
<?xml version="1.0"?>
<Widevine>
<NumberOfKeyboxes>1</NumberOfKeyboxes>
<Keybox DeviceID="test-001"><Key>738a1896e6c7ec9fa3079220aaaa132</Key>
<ID>0000000200...</ID><Magic>6b626f78</Magic><CRC>5d6a650a</CRC></Keybox>
</Widevine>
```

Convertir en kdb avec rkpacker et flash avec outil1.64, en conservant la compatibilité avec les boîtes à clés déjà prévues. Projets de mise à niveau Android12/13 à14 ou nouveaux projets réutilisant un ancien UGS APFE doit garder l'enregistrement de la boîte à clés. Le passage à4.0 peut rejeter les appareils expédiés car l'authentification ne correspond plus, même si les nouveaux appareils fonctionnent.

### 4.2 Android14 IR {#42-android14-ir}

Nouveau Android14 utilise Provisioning4.0 comme suit.

![Figure technique de la source: PDF page 8, figure 1 (source chinoise)](/docs/rockchip-android-widevine-l1/images/pdf-p08-3.webp)

Figure technique de la source: PDF page 8, figure 1 (source chinoise)

1. Le fournisseur SoC développe OEMCrypto TA.
2. Le fournisseur SoC enregistre le chipset avec Widevine.
3. Les OEM enregistrent les appareils par Widevine/APFE.
4. OEM utilise par puce UDS comme racine de confiance; une clé SoC unique au monde 128 bits dans le KDF génère une nouvelle paire de clés OEMCrypto.
5. OEM fabrique des dispositifs. Concentré sur les3 et 5.

### 4.2.1 Dispositifs d'enregistrement {#421-register-devices}

Première confirmation de l'enregistrement des chipset(étape2). Registres AOSP avec Widevine; GMS utilise généralement a3pl et les informations existantes sur les produits APFE. Captures d'écran: sélectionnez un appareil→Edit→complete CPU Make/CPU Model→Inscrivez le DRM.

![Figure technique de la source: PDF page 9, figure 1 (source chinoise)](/docs/rockchip-android-widevine-l1/images/pdf-p09-4.webp)

Figure technique de la source: PDF page 9, figure 1 (source chinoise)

![Figure technique de la source : PDF page 9, figure 2 (source chinoise)](/docs/rockchip-android-widevine-l1/images/pdf-p09-5.webp)

Figure technique de la source : PDF page 9, figure 2 (source chinoise)

![Figure technique de la source: PDF page 10, figure 1 (source chinoise)](/docs/rockchip-android-widevine-l1/images/pdf-p10-6.webp)

Figure technique de la source: PDF page 10, figure 1 (source chinoise)

![Figure technique de la source: PDF page 10, figure 2 (source chinoise)](/docs/rockchip-android-widevine-l1/images/pdf-p10-7.webp)

Figure technique de la source: PDF page 10, figure 2 (source chinoise)

![Figure technique de la source: PDF page 10, figure 3 (source chinoise)](/docs/rockchip-android-widevine-l1/images/pdf-p10-8.webp)

Figure technique de la source: PDF page 10, figure 3 (source chinoise)

![Figure technique de la source: PDF page 10, figure 4 (source chinoise)](/docs/rockchip-android-widevine-l1/images/pdf-p10-9.webp)

Figure technique de la source: PDF page 10, figure 4 (source chinoise)

L'exemple de formulaire sélectionne Provisionnement4.0, Key Upload, DICE No, OEM_CRYPTO_V18_5, TEE/TA OTA Oui, OTA individuelle Oui, protection de retour Oui, désactivation de débogage privilégié Oui, arrêt audio-sortie Non. LR utilise la touche Boîte à clés/Vérificateur. Champs5.1 Le support des sorties numériques (non spécifié si aucune sortie numérique/HDCP) et5.2 les sorties vidéo numériques invalidantes doivent refléter l'appareil, et non pas copier aveuglément HDCP_V2_3/Oui. Voici un exemple d'enregistrement réussi.

![Figure technique de la source : PDF page 11, figure 1 (source chinoise)](/docs/rockchip-android-widevine-l1/images/pdf-p11-10.webp)

Figure technique de la source : PDF page 11, figure 1 (source chinoise)

### 4.2.2 Fabrication {#422-manufacturing}

Numéro de série du programme et identification Attestation avant extraction/uploadage Widevine RKP RSE. Déboguer en utilisant la commande; production utilise RKDevInfoWriteTool. Si elle manque, construire avec mm dans le système/sécurité/fournisseur.

```sh
rkp_factory_extraction_tool64 --output_format build+csr > /sdcard/csr.json
```

Après la programmation de l'Atestation série/ID redémarre normalement une fois. RKP génère la RSE dans le stockage des fournisseurs; ré-introduisez la chargeuse, flash de boîte à clé d'attestation et lisez la RSE dans le répertoire des outils. Les IDs66/67 sont utilisés. Vérifiez par défaut, swidevine et non vide serialno; les données d'exemple sont raccourcies avec....

```c
#define VENDOR_CSR_SERIAL_ID 66
#define VENDOR_CSR_ID 67
```

![Figure technique de la source: PDF page 12, figure 1 (source chinoise)](/assets/localized/figures/en/4947a86e1c97e83c9b59.webp)

Figure technique de la source: PDF page 12, figure 1 (source chinoise)

```json
{"build_fingerprint":"rockchip/rk3562_u/...TXNlLWtleXM=","name":"default","serialno":"rk83991906"}
{"build_fingerprint":"rockchip/rk3562_u/...Vhc2Uta2V5cw==","name":"widevine","serialno":"rk83991906"}
```

La génération RSE suit la touche clé; voir SDK RKDocs/android/Rockchip_Android_Remote_key_Provisioning_Guide. Avec L1 activé, une extraction contient keymint et widevine; télécharger une fois.

## 5 Vérification {#5-verification}

Connectez-vous à un réseau atteignant Google/YouTube; redémarrez ou attendez le téléchargement du certificat(diagramme étapes3/5).

### 5.1 Niveau {#51-level}

Installez un nouveau Drminfo.apk. L'ID système doit correspondre à l'enregistrement; ignorer les différences entre le fournisseur et la version.

![Figure technique de la source: PDF page 14, figure 1 (source chinoise)](/docs/rockchip-android-widevine-l1/images/pdf-p14-12.webp)

Figure technique de la source: PDF page 14, figure 1 (source chinoise)

![Figure technique de la source: PDF page 15, figure 1 (source chinoise)](/docs/rockchip-android-widevine-l1/images/pdf-p15-13.webp)

Figure technique de la source: PDF page 15, figure 1 (source chinoise)

Pour Provisioning4.0 vérifier l'ID du système, non seulement Security Level=L1.2147483647 signifie pas de certificat : vérifier l'enregistrement, le téléchargement RSE et la connectivité.8158 signifie que liboemcrypto.so n'a pas correctement chargé et que L3 fonctionne.

### 5.2 Vidéo {#52-video}

Les éléments de démonstration de la boîte rouge/flèche d'ExoPlayer devraient jouer plus de 1minute. Les formats dépendent du fournisseur/puce de SoC=s/common/vpu/etc/media_codecs_c2_rk***.xml et media_codecs_secure_rk***.xml.

![Figure technique de la source: PDF page 16, figure 1 (source chinoise)](/docs/rockchip-android-widevine-l1/images/pdf-p16-14.webp)

Figure technique de la source: PDF page 16, figure 1 (source chinoise)

## 6 FAQ {#6-faq}

### 6.1 Le firmware d'enregistrement doit-il être identique? {#61-must-registration-firmware-be-identical}

Non; la même puce/plateforme et la même version Android peuvent être utilisés. Au moins le nom de l'appareil, le produit, la marque CPU (Rockchip) et le modèle CPU (réel RK****) doivent correspondre. La source reconnaît les renseignements incomplets; elle suit les résultats réels de l'approbation. La cartographie des biens est conservée ci-dessous.

### 6.2 Confirmer l'environnement L1 {#62-confirm-l1-environment}

DrmInfo montre L1; inspecter le logcat:

![Figure technique de la source: PDF page 17, figure 1 (source chinoise)](/docs/rockchip-android-widevine-l1/images/pdf-p17-15.webp)

Figure technique de la source: PDF page 17, figure 1 (source chinoise)

```text
WVCdm: [cdm_engine.cpp(1089):IsSecurityLevelSupported] level = L1
...
WVCdm: [oemcrypto_adapter_dynamic.cpp(875):Initialize] OEMCrypto_Initialize Level 1 success. I will use level 1.
```

### 6.3 DrmInfo ne montre pas L1 {#63-drminfo-does-not-show-l1}

1. Vérifier l'intégration de la bibliothèque L1 et les journaux après démarrage/ouverture de DrmInfo. IR4.0 et LR2.0 diffèrent dans la fourniture:

```text
I/WVCdm: [oemcrypto_adapter_dynamic.cpp(885):Initialize] Level 1 Build Info
(v18): {"soc_vendor":"Rockchip","soc_model":"rk3562","ta_ver":"18.5.0+May 15 2024 14:48:28","uses_opk":true,"tee_os":"Optee","tee_os_ver":"3.13.0","form_factor":"tablet","implementer":"Rockchip","provisioning":"OEMCrypto_BootCertificateChain","is_factory_build":"false","fused":false,"is_debug":false}
```

```text
I/WVCdm: [oemcrypto_adapter_dynamic.cpp(885):Initialize] Level 1 Build Info
(v18): {"soc_vendor":"Rockchip","soc_model":"rk3562","ta_ver":"18.5.0+May 15 2024 14:48:28","uses_opk":true,"tee_os":"Optee","tee_os_ver":"3.13.0","form_factor":"tablet","implementer":"Rockchip","provisioning":"OEMCrypto_Keybox","is_factory_build":"false","fused":false,"is_debug":false}
```

2. Pour2.0 confirmer la programmation de la boîte à clés; pour4.0 enregistrement et réseau. Les non-GMS doivent s'inscrire auprès de Widevine et télécharger le logiciel de gestion des risques de Widevine; GMS vérifie l'accessibilité du serveur:

```sh
ping remoteprovisioning.googleapis.com
```

Rechercher RkpdWidevine pour les échecs de certificat.500 indique habituellement une défaillance d'enregistrement ou un téléchargement manquant de RSE. Registres des défaillances/réussites de la source:

```text
2024-04-19 10:38:14.366 2333-2406/? E/RkpdWidevine: Server request for WV certs
failed. Error: 500
2024-04-19 10:38:14.368 2333-2406/? E/RkpdWidevine: WV Provisioning failed.
java.io.IOException: Failed to request WV certs. Error: 500
at
com.android.rkpdapp.provisioner.WidevineProvisioner.sendNetworkRequest(WidevineProvisioner.java:188)
at
com.android.rkpdapp.provisioner.WidevineProvisioner.fetchWidevineCertificate(WidevineProvisioner.java:168)
at
com.android.rkpdapp.provisioner.WidevineProvisioner.provisionWidevine(WidevineProvisioner.java:144)
at
com.android.rkpdapp.provisioner.WidevineProvisioner.doWork(WidevineProvisioner.java:97)
at androidx.work.Worker$1.run(Worker.java:82)
at
java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145)
at
java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:644)
at java.lang.Thread.run(Thread.java:1012)
```

```text
Line 45913: 2024-05-15 20:17:52.504 2947-5376/? I/RkpdWidevine: Starting WV
provisioning. Current attempt: 0
Line 46152: 2024-05-15 20:17:53.843 2947-5376/? I/RkpdWidevine: Provisioning
successful.
```

Si non résolu fournir boot/DrmInfo logcat et serial logs, enregistrement de données/screenshots, adb bugreport et RKP RSE. Pour4.0 ID système doit différer de2147483647 et l'enregistrement de correspondance. La source mélange ici --non-GMS/APFE; distinguez les plateformes en utilisant2.2.

### 6.4 Audio sans image/vert ou cadres corrompus {#64-audio-without-imagegreen-or-corrupt-frames}

Enregistrer les symptômes et adb bugreport; vérifier les fichiers XML puce en5.2 et les entrées correspondantes rk***.

### 6.5 Les deux 2,0 et 4,0? {#65-both20-and40}

Un seul modèle par appareil; OEM choisit. La spécification couvre la protection vidéo-sortie, pas audio. La protection des sorties audio n'est pas requise pour le niveau1.

### 6.6 Version OEMCrypto {#66-oemcrypto-version}

La source recommande les dernières informations disponibles. Les nouvelles implémentations de Fromv18 nécessitent4.0; les appareils existants mis à jour à v18+ doivent conserver la fourniture de temps de fabrication. Le tableau suivant est un instantané source, et non une garantie courante :

|Android|Date de la version|MediaDRM HIDL|CDM|OEMCrypto(nouveau)|OEMCrypto(upgrade)|
|---|---|---|---|---|---|
|Android15.0 V+|TBD|com.google.android.widevine.nonupdatable com.google.android.widevine.nonupdatable com.google.android.widevine.lazy udc-widevine-release|19.0.0(APEX)|19.1+|18.1|
|Android14.0 U+|2023-10|com.google.android.widevine.nonupdatable com.google.android.widevine.nonupdatable com.google.android.widevine.lazy|18.0.0(APEX)|18.1+|17.1|
|Android13.0 T+|2022-08|android.hardware.drm-service.widevine (tirage de tm-widevine)|17.0.0|17.1|16.3+|
|Android12.0 S+|2021-10|android.hardware.drm@1.4 s-widevine-release|16.1.0|16.3 /16.4|16.3 /16.4|
|Android11.0 R+|2020-09|android.hardware.drm@1.3 rvc-widevine-release|16.0.0|16.3 /16.4|15.x /16.3 /16.4|

Les entrées HIDL répétées et Android15 -TBD sont conservées, non mises à jour dans les spécifications actuelles.

### 6.7 Calendrier de chargement {#67-upload-timing}

Télécharger les informations de l'appareil avant que les utilisateurs finaux ne se mettent en marche, individuellement ou en lots; conserver les dossiers pour Google examen.

## 7 Annexe: Android14 environnement de code {#7-appendix-android14-code-environment}

Confirmer les commits du dépôt; obtenir les correctifs manquants de RK. Les attributions des auteurs dans les registres techniques de commit sont conservées.

### fournisseur/grand vitre {#vendorwidevine}

```text
commit 9f0b92744eeaa144629c6c2e0101d40a50160d7e (HEAD)
Author: callen.cai <callen.cai@rock-chips.com>
Date: Wed May 15 15:15:24 2024 +0800
widevine : Add android LR version.
commit bab2013c13fdb22c5f244d38510c998da4c245ba (rk/rk35/mid/14.0/develop,
m/rk35/mid/14.0/develop)
Author: callen.cai <callen.cai@rock-chips.com>
Date: Mon Apr 22 09:07:46 2024 +0800
widevine : update opk to v18.5.
This version support widevine RKP.
```

### dispositif/puce/commun {#devicerockchipcommon}

```text
commit 56aa6a72e6f00753614fba71edef7261509320d6
Author: callen.cai <callen.cai@rock-chips.com>
Date: Tue Apr 23 16:28:03 2024 +0800
sepolicy : add sepolicy for widevine rkp csr provisioning.
-------------------------------------------------------------
commit b336ed61eff291ee0b9170e9a6415fd248a41428
Author: callen.cai <callen.cai@rock-chips.com>
Date: Tue Dec 19 17:12:08 2023 +0800
media_drm : add PRODUCT_VENDOR_LINKER_CONFIG_FRAGMENTS configuration
for widevine L1.
```

### Cadres/v {#frameworksav}

```text
commit 1649daedd5a3fc8bc1a876c512fe657ee4132a80 (HEAD, tag: android-14.0-mid-rkr4, m/rk35/mid/14.0/develop, aosp/rk35/mid/14.0/develop)
Author: Robert Shih <robertshih@google.com>
Date: Wed Jul 12 12:50:41 2023 -0700
DrmRkpAdapter: only return HALs supporting get bcc
commit 0c588a79543ee1ae5a74c7a27bd4731161b8c409
Author: Robert Shih <robertshih@google.com>
Date: Mon Jul 10 11:54:57 2023 -0700
DrmRemotelyProvisionedComponent: assemble csr in adaptor
commit 72cc71abe5b8544f467e2e8e9d7f9930d0dc32e9
Author: Kyle Zhang <kelzhan@google.com>
Date: Thu Jun 15 00:16:42 2023 +0000
Create libmediadrmrkp as drm to irpc adapter library
```

### matériel/puce à roche/maîtrise clé4 {#hardwarerockchipkeymaster4}

```text
IR:
commit a6ba57b20d107ccf318fc678a1360fd963c8996e (HEAD)
Author: callen.cai <callen.cai@rock-chips.com>
Date: Mon May 13 17:06:07 2024 +0800
rkp : add sepolicy for get serial number.
commit 7a176bf1ccf45cc0bc67b5dda8b855f6cfc057f3 (tag: android-14.0-mid-rkr4,
rk/rk35/mid/14.0/develop, m/rk35/mid/14.0/develop)
Author: callen.cai <callen.cai@rock-chips.com>
Date: Tue Apr 23 16:24:16 2024 +0800
rkp : support widevine rkp csr provisioning.
LR:
commit c6b01283afafe0ce4d9bf8ba22103ee0e33606dc
Author: callen.cai <callen.cai@rock-chips.com>
Date: Sat Jun 22 10:30:35 2024 +0800
rkp : Add LR version rkp csr tools.
```

### système/sécurité {#systemsecurity}

```text
commit 9b8fc62d77f0d7cf5f79efdaca53c2ee31c96dc0 (HEAD, tag: android-14.0-mid-rkr4, m/rk35/mid/14.0/develop, aosp/rk35/mid/14.0/develop)
Author: Robert Shih <robertshih@google.com>
Date: Mon Jul 10 13:07:35 2023 -0700
rkp_factory_extraction_tool: append drm CSRs
commit 36356e22faf3e78f0fbb90a03a4d750b15402395
Author: Robert Shih <robertshih@google.com>
Date: Wed Jun 28 15:32:45 2023 -0700
Export rkp_factory_extraction_tool on ci
```

### Cadres/natifs {#frameworksnative}

La source demande ce changement manuel :

```diff
diff --git a/libs/renderengine/skia/AutoBackendTexture.cpp b/libs/renderengine/skia/AutoBackendTexture.cpp
index 23c99b0796..acd7ae844b 100644
--- a/libs/renderengine/skia/AutoBackendTexture.cpp
+++ b/libs/renderengine/skia/AutoBackendTexture.cpp
@@ -44,7 +44,7 @@ AutoBackendTexture::AutoBackendTexture(GrDirectContext* context, AHardwareBuffer
isOutputBuffer);
mColorType =
GrAHardwareBufferUtils::GetSkColorTypeFromBufferFormat(desc.format);
if (!mBackendTexture.isValid() || !desc.width || !desc.height) {
- LOG_ALWAYS_FATAL("Failed to create a valid texture. [%p]:[%d,%d]
isProtected:%d "
+ ALOGE("Failed to create a valid texture. [%p]:[%d,%d] isProtected:%d "
"isWriteable:%d format:%d",
this, desc.width, desc.height, createProtectedImage,
isOutputBuffer,
desc.format);
```

## 8 Appendice: références officielles (certaines nécessitent l'APFE) {#8-appendix-official-referencessome-require-apfe}

- [Provisoire4.0](https://developers.google.com/widevine/drm/specification/provisioning-4?hl=zh-cn)
- [Provisoire des options4.0](https://developers.google.com/widevine/drm/specification/provisioning-4/options?hl=zh-cn#device_key_database_model)
- [Test / téléchargement RSE](https://docs.partner.android.com/gms/building/integrating/att-keys/rkp?hl=zh-cn#extract_and_upload_the_widevine_csr)
- [ FAQ RKP](https://docs.partner.android.com/gms/building/integrating/att-keys/rkp-faqs?hl=zh-cn#upload-update)
- [ArmSoM](https://docs.armsom.org/)

{% endraw %}
