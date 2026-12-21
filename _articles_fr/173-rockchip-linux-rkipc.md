---
title: 'Rockchip RKIPC: Flux de données produit, développement d''applications, API complètes et paramètres ini'
description: 'Rockchip RKIPC: Flux de données produit, développement d''applications, API complètes et paramètres ini — V1.7.5'
excerpt: 'Rockchip RKIPC: Flux de données produit, développement d''applications, API complètes et paramètres ini'
translation_key: 173-rockchip-linux-rkipc
slug: 173-rockchip-linux-rkipc
lang: fr
date: '2026-10-24'
category: linux
author: Rédaction ArmSoM · documentation source Rockchip
products: []
tags:
- ArmSoM
- Rockchip
- RKIPC
- Linux
- ISP
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RKIPC: Flux de données produit, développement d'applications, API complètes et paramètres ini

Référence de la plate-forme: CN/EN V1.7.5, RK-KF-YF-937. Ce document décrit le développement de l'application du CPIRK. Portée de la source: RV1126/RV1109 Linux4.19; RK3588 Linux5.10/6.1; RV1103/RV1106/RV1103B Linux5.10; RK3576/RV1126B Linux6.1. Vérifier les bibliothèques de ArmSoM SoC, BSP, camera/ISP et médias; aucune validation matérielle ni réclamation universelle de support de carte. Le chinois utilise des chiffres chinois; EN/RU/DE utilise des chiffres anglais.

Les ambiguïtés de source : les dépendances media-library dans les lignes de produits rkmedia/rockit apparaissent échangées ; rk_event_ri_set_position_y est décrit comme X ; frame_rate/frame_rate_in descriptions input/output doivent être vérifiées ; MAX_SCENARIO_NUM=2 utilise néanmoins le scénario2, conservé tel quel. CN audo_gain_enabled diffère de EN auto_gain_enabled; tout le code suit CN en attente de vérification BSP. Les identifiants originaux deivce_name/is_presistent_text/muliti restent inchangés. mot de passe=YWRtaW4= est Base64, pas un chiffrement sécurisé. Les clés Cloud ne sont que des exemples sources; remplacez et protégez les identifiants de production. La remise à zéro, la mise à niveau et les modifications des médias peuvent interrompre les services; aucun n'est exécuté.

[ArmSoM Docs](https://docs.armsom.org/)

## 1. Cadre général {#1-overall-framework}

![Architecture générale des sources](/docs/rockchip-linux-rkipc/assets/en-p007-figure-01.webp)

## 2. Types de produits {#2-types-of-product}

| Répertoire des sources | Dépendances extérieures | Fonctionnalité |
| --- | --- | --- |
| rv1103_ipc | - Le rockit, rkaiq | Produit IPC pour la plate-forme RV1103/RV1103B, prend en charge l'aperçu web et rtsp/rtmp, la modification dynamique des paramètres et l'emballage est activé par défaut. |
| rv1106_ipc | - Le rockit, rkaiq | Produit IPC pour la plate-forme RV1106/RV1103B, prend en charge l'aperçu web et rtsp/rtmp, la modification dynamique des paramètres, avec un enveloppement désactivé. |
| rv1106_battery_ipc_client | - Le rockit, rkaiq | Produit alimenté par batterie pour les plateformes RV1103/RV1106, prend en charge l'aperçu web et rtsp/rtmp, la modification dynamique des paramètres, sert de client pour le démarrage rapide du double processus. |
| rv1106_battery_ipc_tuya | - Le rockit, rkaiq | Produit alimenté par batterie pour les plateformes RV1103/RV1106, prend en charge l'aperçu via l'application mobile Tuya, avec la fonctionnalité sleep&wake. |
| rv1106_dual_ipc | - Le rockit, rkaiq | Produit de couture pour caméra jumelle pour les plateformes RV1103/RV1106/RV1103B, prend en charge l'aperçu web et rtsp/rtmp, modification dynamique des paramètres. |
| rv1106_aiisp | - Le rockit, rkaiq | Produit IPC pour les plateformes RV1103/RV1106/RV1103B, basé sur aiisp, supporte web et l'aperçu rtsp/rtmp, modification de paramètre dynamique. |
| rk3588_ipc | - Le rockit, rkaiq | Produit IPC pour caméra unique pour la plate-forme RK3588, prend en charge l'aperçu web et rtsp/rtmp, modification de paramètre dynamique. |
| rk3588_muliti_ipc | - Le rockit, rkaiq | Multi caméras produit IPC pour la plate-forme RK3588, prend en charge web et rtsp/rtmp prévisualisation, modification de paramètre dynamique. |
| rv1126_ipc_rkmedia | - Le rockit, rkaiq | Produit IPC pour les plateformes RV1126/RV1109, basé sur rkmedia, supporte l'aperçu web et rtsp/rtmp, modification de paramètre dynamique. |
| rv1126_ipc_rockit | média facile, rkaiq | Produit IPC pour les plateformes RV1126/RV1109, basé sur rockit, supporte web et l'aperçu rtsp/rtmp, modification de paramètre dynamique. |
| rv1126_battery_ipc | - Le rockit, rkaiq | Produit alimenté par batterie pour les plateformes RV1126/RV1109, prend en charge l'aperçu via l'application mobile Tuya, avec la fonctionnalité sleep&wake. |
| rv1126_dual_ipc | - Le rockit, rkaiq | Produit de couture pour caméra Binoculaire pour plateformes RV1126/RV1109, prend en charge web et rtsp/rtmp prévisualisation, modification de paramètre dynamique. |
| rv1126_snapshot | média facile, rkaiq | Produit de type Snapshot pour les plateformes RV1126/RV1109, prend en charge les images hors ligne, capture d'images/vidéos locales, écran. |
| rv1126_aiisp | - Le rockit, rkaiq | Produit IPC pour les plateformes RV1126/RV1109, basé sur aiisp, supporte web et l'aperçu rtsp/rtmp, modification de paramètre dynamique. |
| rk3576_ipc | - Le rockit, rkaiq | Produit IPC pour caméra unique pour la plate-forme RK3576, prend en charge l'aperçu web et rtsp/rtmp, modification de paramètre dynamique. |
| rk3576_muliti_ipc | - Le rockit, rkaiq | Multi caméras produit IPC pour la plate-forme RK3576, prend en charge web et rtsp/rtmp prévisualisation, modification de paramètre dynamique. |

| Répertoire des sources | Dépendances extérieures | Fonctionnalité |
| --- | --- | --- |
| rk3576_dv | - Le rockit, rkaiq | Pour les produits sport DV sur la plateforme RK3576, il prend en charge la photographie/enregistrement local, le décodage de la lecture et l'affichage d'écran. |
| rv1126b_ipc | - Le rockit, rkaiq | Produit IPC pour caméra unique pour la plate-forme RV1126B, prend en charge l'aperçu web et rtsp/rtmp, modification de paramètre dynamique. |
| rv1126b_dual_ipc | - Le rockit, rkaiq | Multi caméras produit IPC pour la plate-forme RV1126B, prend en charge web et rtsp/rtmp prévisualisation, modification de paramètre dynamique. |
| rv1126b_dv | - Le rockit, rkaiq | Pour les produits sport DV sur la plateforme RV1126B, il prend en charge la photographie/enregistrement local, le décodage de la lecture et l'affichage d'écran. |

### 2.1 IPC RV1103 {#21-rv1103-ipc}

![2.1 IPC RV1103 — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-1.webp)

### 2.2 IPC RV1106 {#22-rv1106-ipc}

![2.2 IPC RV1106 — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-2.webp)

### 2.3 Client de la batterie IPC RV1106 {#23-rv1106-battery-ipc-client}

![2.3 Client de la batterie IPC RV1106 — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-3.webp)

### 2.4 Tuya de la batterie RV1106 {#24-rv1106-battery-ipc-tuya}

![2.4 Batterie RV1106 IPC Tuya — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-4.webp)

### 2.5 RV1106 Dual-IPC {#25-rv1106-dual-ipc}

![2.5 RV1106 Dual-IPC — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-5.webp)

### 2.6 RV1106 AIISP {#26-rv1106-aiisp}

![2.6 RV1106 AIISP — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-6.webp)

### 2.7 IPC RK3588 {#27-rk3588-ipc}

![2.7 RK3588 IPC — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-7.webp)

### 2.8 RK3588 Multi-IPC {#28-rk3588-multi-ipc}

![2.8 RK3588 Multi-IPC — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-8.webp)

### 2.9 RV1126 IPC Rkmedia {#29-rv1126-ipc-rkmedia}

![2.9 RV1126 IPC Rkmedia — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-9.webp)

### 2.10 Rockit IPC RV1126 {#210-rv1126-ipc-rockit}

![2.10 Rockit IPC RV1126 — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-10.webp)

### 2.11 Pile IPC RV1126 {#211-rv1126-battery-ipc}

![2.11 Pile IPC RV1126 — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-11.webp)

### 2.12 RV1126 Dual-IPC {#212-rv1126-dual-ipc}

![2.12 RV1126 Dual-IPC — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-12.webp)

### 2.13 Capture d'écran RV1126 {#213-rv1126-snapshot}

![2.13 Capture d'image RV1126 — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-13.webp)

### 2.14 RV1126 AIISP {#214-rv1126-aiisp}

![2.14 RV1126 AIISP — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-14.webp)

### 2.15 IPC RK3576 {#215-rk3576-ipc}

![2.15 IPC RK3576 — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-15.webp)

### 2.16 RK3576 Multi-IPC {#216-rk3576-multi-ipc}

![2.16 RK3576 Multi-IPC — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-16.webp)

### 2.17 RK3576 DV {#217-rk3576-dv}

![2.17 RK3576 DV — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-17.webp)

### 2.18 IPC RV1126B {#218-rv1126b-ipc}

![2.18 IPC RV1126B — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-18.webp)

C'est "FEC close" par défaut, quand isp.0.enhancement: distortion_correction=FEC, il suivra un flux de données différent.

### 2.19 RV1126B Dual-IPC {#219-rv1126b-dual-ipc}

![2.19 RV1126B Dual-IPC — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-19.webp)

### 2.20 RV1126B DV {#220-rv1126b-dv}

![2.20 RV1126B DV — Flux de données source](/docs/rockchip-linux-rkipc/assets/en-flow-2-20.webp)

## 3. Structure du code {#3-code-structure}

```text
├── CMakeLists.txt
├── common # 通⽤模块
│   ├── audio # ⾳频处理模块
│   ├── common.h # ⼀些通⽤函数功能
│   ├── event # 事件处理模块
│   ├── isp # 图像处理模块
│   ├── log.h # ⽇志管理
│   ├── network # ⽹络模块
│   ├── osd # OSD模块
│   │   ├── image.bmp # logo图⽚
│   │   └── SourceHanSansEN.ttf # 字体库
│   ├── param # 参数管理模块
│   ├── region_clip # 区域裁剪模块
│   ├── rockiva # 周界算法模块，⼈脸⼈形识别
│   ├── roi # 感兴趣区域模块
│   ├── rtmp # rtmp推流模块
│   ├── rtsp # rtsp推流模块
│   ├── socket_server # socket服务端
│   ├── storage # 存储模块
│   └── system # 系统管理模块
│   └── tuya_ipc # 涂鸦IPC模块
├── format.sh # 格式化脚本
├── lib # 存放32/64位版本，不同⼯具链的预编译库
│   ├── aarch64-rockchip1031-linux-gnu
│   └── arm-rockchip830-linux-gnueabihf
│   └── arm-rockchip830-linux-uclibcgnueabihf
├── LICENSE # 版权声明
└── src
    ├── rk3576_ipc
    ├── rk3576_multi_ipc
    ├── rk3588_ipc
    │   ├── CMakeLists.txt
    │   ├── main.c
    │   ├── rkipc.ini # 参数⽂件
    │   ├── RkLunch.sh # 初始化脚本
    │   ├── RkLunch-stop.sh # 反初始化脚本
    │   └── video # 视频业务逻辑
    │       ├── video.c
    │       └── video.h
    ├── rk3588_multi_ipc
    ├── rv1103_ipc
    ├── rv1106_aiisp_ipc
    ├── rv1106_battery_ipc_client
    ├── rv1106_battery_ipc_tuya
    ├── rv1106_dual_ipc
    ├── rv1106_ipc
    ├── rv1106_v4l2_drm
    ├── rv1106_wakeup_ipc
    ├── rv1126_aiisp_ipc
    ├── rv1126_battery_ipc
    ├── rv1126_dual_ipc
    ├── rv1126_ipc_rkmedia
    ├── rv1126_ipc_rockit
    └── rv1126_snapshot
```

## 4. Règles de développement {#4-development-rules}

0. Mise en œuvre du code C pur.

1. Conception modulaire : Conservez la fonction principale concise, appelant les fonctions init et deinit de différents modules. Les modules gèrent leurs propres fonctionnalités et des parties différenciées sont mises en œuvre par le biais de fonctions de rappel enregistrées.

2. Utilisez iniparser pour gérer les paramètres : Évitez les paquets complexes ; les modules décident quand et comment lire/écrire les paramètres dans le fichier ini.

3. Utilisez common/log.h pour afficher le journal.

4. Maximiser la réutilisabilité : Dans la mesure du possible, placer le code réutilisable dans le répertoire commun. Si les différences de plate-forme et la logique d'entreprise empêchent la réutilisation, chaque répertoire src devrait avoir sa propre copie pour éviter des contrôles macro trop spécifiques à la plate-forme.

5. Prioriser le calcul du code source : d'abord utiliser la compilation du code source, puis les bibliothèques statiques, et enfin les bibliothèques dynamiques.

## 5. Nouveau processus de développement du paramètre {#5-new-parameter-development-process}

Web Front-end → Web Back-end → RKIPC → Modules de niveau inférieur → Sauvegarde des paramètres En prenant la teinte comme exemple, le front-end a été fondamentalement implémenté et n'a pas besoin d'être modifié. Dans le app/ipcweb-backend/src/image_api.cpp du back-end web, une chaîne JSON comme "iHue":50 sera reçue. Ensuite, utilisez les fonctions préexistantes dans app/ipcweb-backend/src/socket_client pour faire un appel à distance vers RKIPC. Dans RKIPC, les fonctions correspondantes doivent être emballées dans app/rkipc/src/serveur pour appliquer et enregistrer les paramètres. Il est recommandé d'ajouter des fonctions en paires (get/set). RKIPC est principalement utilisé pour le paquetage des fonctions pour les appels externes et pour l'initialisation. Voici quelques exemples :

### 5.1 Ajout du champ de teinte au fichier ini {#51-adding-the-hue-field-to-the-ini-file}

```text
[isp.0.adjustment]
hue = 50
```

### 5.2 Ajout de la fonction set/get au module ISP {#52-adding-setget-function-to-isp-module}

```text
diff --git a/src/isp/isp.c b/src/isp/isp.c
index e59fdd3..7877ae9 100644
--- a/src/isp/isp.c
+++ b/src/isp/isp.c
@@ -165,6 +165,22 @@ int rk_isp_set_sharpness(int cam_id, int value) {
   return ret;
 }

+int rk_isp_get_hue(int cam_id, int *value) {
+  RK_ISP_CHECK_CAMERA_ID(cam_id);
+  int ret = rk_aiq_uapi_getHue(g_aiq_ctx[cam_id], value);
+  *value = (int)(*value / 2.55);
+
+  return ret;
+}
+
+int rk_isp_set_hue(int cam_id, int value) {
+  RK_ISP_CHECK_CAMERA_ID(cam_id);
+  int ret = rk_aiq_uapi_setHue(g_aiq_ctx[cam_id], (int)(value * 2.55)); // value[0,255]
+  rk_param_set_int("isp.0.adjustment:hue", value);
+
+  return ret;
+}
+
 // exposure
 // night_to_day
 // blc
@@ -180,6 +196,7 @@ int rk_isp_set_from_ini(int cam_id) {
   rk_isp_set_brightness(cam_id, iniparser_getint(g_ini_d_, "isp.0.adjustment:brightness", 50));
   rk_isp_set_saturation(cam_id, iniparser_getint(g_ini_d_, "isp.0.adjustment:saturation", 50));
   rk_isp_set_sharpness(cam_id, iniparser_getint(g_ini_d_, "isp.0.adjustment:sharpness", 50));
+  rk_isp_set_hue(cam_id, iniparser_getint(g_ini_d_, "isp.0.adjustment:hue", 50));
   LOG_INFO("end\n");

   return ret;
diff --git a/src/isp/isp.h b/src/isp/isp.h
index e77c9fc..0d3835a 100644
--- a/src/isp/isp.h
+++ b/src/isp/isp.h
@@ -9,4 +9,6 @@ int rk_isp_get_saturation(int cam_id, int *value);
 int rk_isp_set_saturation(int cam_id, int value);
 int rk_isp_get_sharpness(int cam_id, int *value);
 int rk_isp_set_sharpness(int cam_id, int value);
+int rk_isp_get_hue(int cam_id, int *value);
+int rk_isp_set_hue(int cam_id, int value);
 // exposure
```

### 5.3 Fonctions de prise de paquets dans le module serveur {#53-package-socket-functions-in-the-server-module}

```text
diff --git a/src/server/server.c b/src/server/server.c
index 6613b90..52692c9 100644
--- a/src/server/server.c
+++ b/src/server/server.c
@@ -236,6 +236,40 @@ int ser_rk_isp_set_sharpness(int fd) {
   return 0;
 }

+int ser_rk_isp_get_hue(int fd) {
+  int err = 0;
+  int cam_id;
+  int value;
+
+  if (sock_read(fd, &cam_id, sizeof(cam_id)) == SOCKERR_CLOSED)
+    return -1;
+  err = rk_isp_get_hue(cam_id, &value);
+  LOG_DEBUG("value is %d\n", value);
+  if (sock_write(fd, &value, sizeof(value)) == SOCKERR_CLOSED)
+    return -1;
+  if (sock_write(fd, &err, sizeof(int)) == SOCKERR_CLOSED)
+    return -1;
+
+  return 0;
+}
+
+int ser_rk_isp_set_hue(int fd) {
+  int err = 0;
+  int cam_id;
+  int value;
+
+  if (sock_read(fd, &cam_id, sizeof(cam_id)) == SOCKERR_CLOSED)
+    return -1;
+  if (sock_read(fd, &value, sizeof(value)) == SOCKERR_CLOSED)
+    return -1;
+  LOG_DEBUG("value is %d\n", value);
+  err = rk_isp_set_hue(cam_id, value);
+  if (sock_write(fd, &err, sizeof(int)) == SOCKERR_CLOSED)
+    return -1;
+
+  return 0;
+}
+
 static const struct FunMap map[] = {
     {(char *)"rk_isp_set", &ser_rk_isp_set},
     {(char *)"rk_video_set", &ser_rk_video_set},
@@ -247,7 +281,9 @@ static const struct FunMap map[] = {
     {(char *)"rk_isp_get_saturation", &ser_rk_isp_get_saturation},
     {(char *)"rk_isp_set_saturation", &ser_rk_isp_set_saturation},
     {(char *)"rk_isp_get_sharpness", &ser_rk_isp_get_sharpness},
-    {(char *)"rk_isp_set_sharpness", &ser_rk_isp_set_sharpness}
+    {(char *)"rk_isp_set_sharpness", &ser_rk_isp_set_sharpness},
+    {(char *)"rk_isp_get_hue", &ser_rk_isp_get_hue},
+    {(char *)"rk_isp_set_hue", &ser_rk_isp_set_hue}
 };

 static void *rec_thread(void *arg) {
```

### 5.4 Ajouter les jugements connexes à la version Web {#54-add-related-judgments-to-the-web-back-end}

Le ipcweb-backend est principalement utilisé pour juger les données entrantes de la première extrémité du web, puis Get/Set data, la modification est la suivante:

```text
diff --git a/src/image_api.cpp b/src/image_api.cpp
index 475e17d..edac2de 100644
--- a/src/image_api.cpp
+++ b/src/image_api.cpp
@@ -20,15 +20,17 @@ nlohmann::json image_specific_resource_get(std::string string) {
       nlohmann::json::object(); /* one of all the same resources */
   minilog_debug("%s: string is %s\n", __func__, string.c_str());
   if (!string.compare(PATH_IMAGE_ADJUSTMENT)) {
-    int brightness, contrast, saturation, sharpness;
+    int brightness, contrast, saturation, sharpness, hue;
     rk_isp_get_brightness(0, &brightness);
     rk_isp_get_contrast(0, &contrast);
     rk_isp_get_saturation(0, &saturation);
     rk_isp_get_sharpness(0, &sharpness);
+    rk_isp_get_hue(0, &hue);
     specific_resource.emplace("iBrightness", brightness);
     specific_resource.emplace("iContrast", contrast);
     specific_resource.emplace("iSaturation", saturation);
     specific_resource.emplace("iSharpness", sharpness);
+    specific_resource.emplace("iHue", hue);
   } else if (!string.compare(PATH_IMAGE_EXPOSURE)) {

   } else if (!string.compare(PATH_IMAGE_NIGHT_TO_DAY)) {
@@ -84,6 +86,10 @@ void image_specific_resource_set(std::string string, nlohmann::json data) {
       value = atoi(data.at("iSharpness").dump().c_str());
       rk_isp_set_sharpness(0, value);
     }
+    if (data.dump().find("iHue") != data.dump().npos) {
+      value = atoi(data.at("iHue").dump().c_str());
+      rk_isp_set_hue(0, value);
+    }
   } else if (!string.compare(PATH_IMAGE_EXPOSURE)) {

   } else if (!string.compare(PATH_IMAGE_NIGHT_TO_DAY)) {
diff --git a/src/socket_client/client.cpp b/src/socket_client/client.cpp
index 448e847..7f84b4f 100644
--- a/src/socket_client/client.cpp
+++ b/src/socket_client/client.cpp
@@ -182,4 +182,36 @@ int rk_isp_set_sharpness(int cam_id, int value) {
   cli_end(fd);

   return ret;
 }
+
+int rk_isp_get_hue(int cam_id, int *value) {
+  int fd;
+  int ret = 0;
+
+  fd = cli_begin((char *)__func__);
+  /* Transmission parameters */
+  sock_write(fd, &cam_id, sizeof(cam_id));
+  sock_read(fd, value, sizeof(value));
+
+  sock_read(fd, &ret, sizeof(ret));
+  /* End transmission parameters */
+  cli_end(fd);
+
+  return ret;
+}
+
+int rk_isp_set_hue(int cam_id, int value) {
+  int fd;
+  int ret = 0;
+
+  fd = cli_begin((char *)__func__);
+  /* Transmission parameters */
+  sock_write(fd, &cam_id, sizeof(cam_id));
+  sock_write(fd, &value, sizeof(value));
+
+  sock_read(fd, &ret, sizeof(ret));
+  /* End transmission parameters */
+  cli_end(fd);
+
+  return ret;
+}
diff --git a/src/socket_client/client.h b/src/socket_client/client.h
index 11fdd1c..0c09913 100644
--- a/src/socket_client/client.h
+++ b/src/socket_client/client.h
@@ -8,4 +8,6 @@ int rk_isp_set_brightness(int cam_id, int value);
 int rk_isp_get_saturation(int cam_id, int *value);
 int rk_isp_set_saturation(int cam_id, int value);
 int rk_isp_get_sharpness(int cam_id, int *value);
 int rk_isp_set_sharpness(int cam_id, int value);
+int rk_isp_get_hue(int cam_id, int *value);
+int rk_isp_set_hue(int cam_id, int value);
\ No newline at end of file
```

### 5.5 Ajouter les jugements connexes à la version frontale du Web {#55-add-related-judgments-to-the-web-front-end}

Modifier les fichiers html et ts dans la partie avant du web, et ajouter l'option mise en page et get/set. Le code peut se référer aux html et ts de l'application/ipcweb-ng/src/app/config/shared/isp, le contenu principal étant le suivant:

```text
<form class="form" [formGroup]="imageForm">
      <div id=ispGrp role="tablist">
        <div class="card" *ngFor="let cardTitle of cardList">
          <div id="ispGrp1Header" class="card-header" (click)="onSelectCard(cardTitle)">
            <label>{{ groupNameDict[cardTitle] | translate }}</label>
          </div>
          <div class="card-body card-block form-group" [id]="cardTitle"
[formGroupName]="groupNameDict[cardTitle]">
            <ng-container *ngIf="capDict[cardTitle][layoutKey]">
              <ng-container *ngFor="let layoutItem of capDict[cardTitle][layoutKey]
[cardTitle]">
                <div class="form-row my-1" *ngIf="checkType(capDict[cardTitle]
[pageLayoutKey][layoutItem], 'range')">
                  <label class="col-3">{{ transferControlName(layoutItem) | translate }}
</label>
                  <input class="col-6 custom-range" [formControlName]="layoutItem"
type="range" (ngModelChange)="onRangeChange($event, cardTitle, layoutItem)"
(mouseup)="onSubmitPart(cardTitle, layoutItem, 'range')" [min]="getRange(capDict[cardTitle]
[pageLayoutKey][layoutItem], 'min')" [max]="getRange(capDict[cardTitle][pageLayoutKey]
[layoutItem], 'max')" [step]="getRange(capDict[cardTitle][pageLayoutKey][layoutItem],
'step')">
                  <input class="col-2 form-control" [formControlName]="layoutItem"
type="number" (ngModelChange)="onRangeChange($event, cardTitle, layoutItem)"
(blur)="onSubmitPart(cardTitle, layoutItem, 'number')" [id]="layoutItem">
                  <label class="alarm-tip pat1"
*ngIf="imageForm.get(groupNameDict[cardTitle]).get(layoutItem).errors?.min ||
imageForm.get(groupNameDict[cardTitle]).get(layoutItem).errors?.max ||
imageForm.get(groupNameDict[cardTitle]).get(layoutItem).errors?.isNumberJudge">{{'ranges' |
translate}}({{getRange(capDict[cardTitle][pageLayoutKey][layoutItem], 'min')}}~
{{getRange(capDict[cardTitle][pageLayoutKey][layoutItem], 'max')}})</label>
                </div>
                <div class="form-row my-1" *ngIf="checkType(capDict[cardTitle]
[pageLayoutKey][layoutItem], 'options') && isItemEnable(layoutItem)">
                  <label class="col-3 form-group-text mt-1">{{
transferControlName(layoutItem) | translate }}</label>
                  <select class="custom-select col-md-8" [formControlName]="layoutItem"
(ngModelChange)="updateDynamicCap(cardTitle, layoutItem, $event)" [id]="layoutItem">
                    <option *ngFor="let opItem of htmlOptionFilter(layoutItem,
capDict[cardTitle][pageLayoutKey][layoutItem]['options'])" [value]="opItem">{{
htmlOptionTransfer(layoutItem, opItem) | translate }}</option>
                  </select>
                </div>
                <div class="form-row my-1" *ngIf="checkType(capDict[cardTitle]
[pageLayoutKey][layoutItem], 'input') && capDict[cardTitle][pageLayoutKey][layoutItem]
['input']==='time'">
                  <label class="col-3">{{ transferControlName(layoutItem) | translate }}
</label>
                  <input type="time" step=1 [formControlName]="layoutItem"
(blur)="onSubmitPart(cardTitle, layoutItem, 'time')" [id]="layoutItem">
                </div>
              </ng-container>
            </ng-container>
          </div>
        </div>
      </div>
    </form>
```

```text
imageForm = this.fb.group({
    id: [''],
    imageAdjustment: this.fb.group({
      iBrightness: [''],
      iContrast: [''],
      iSaturation: [''],
      iSharpness: [''],
      iHue: ['']
    })
});

get imageAdjustment(): FormGroup {
    return this.imageForm.get('imageAdjustment') as FormGroup;
}

submitOne(groupName: string, isReboot: boolean = false, isAppRestart = false) {
    if (!this.isInit || this.lock.checkLock('submitOne')) {
      return;
    }
    this.lock.lock('submitOne');
    this.pfs.formatInt(this.imageForm.value[groupName]);
    const path = this.group2path[groupName];
    this.cfgService.setImageInterfacePart(this.imageForm.value[groupName], path,
this.imageForm.value['id']).subscribe(
      res => {
        this.resError.analyseRes(res, 'saveFail');
        this.setAlarmTip(res, groupName);
        this.imageForm.get(groupName).patchValue(res);
        if (isReboot) {
          this.tips.setCTPara('restart');
        } else if (isAppRestart) {
          this.tips.setRbTip('appRestart');
        } else {
          this.tips.showSaveSuccess();
        }
        this.lock.unlock('submitOne');
      },
      err => {
        if (isReboot) {
          this.tips.setCTPara('close');
        }
        this.tips.showSaveFail();
        this.lock.unlock('submitOne');
      }
    );
  }
```

## 6. Introduction de l'API du module {#6-module-api-introduction}

### 6.1 Module réseau {#61-network-module}

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_network_init | Initialiser le module réseau |
| rk_network_deinit | Déinitialiser le module réseau |
| rk_network_ipv4_set | Configuration IPv4 |
| rk_network_ipv4_get | Configuration IPv4 |
| rk_network_dns_get | Obtenez le réseau filaire actuel DNS |
| rk_network_dns_set | Définir le réseau filaire actuel DNS |
| rk_network_get_mac | Obtenez l'adresse MAC du périphérique |
| rk_network_set_mac | Définir l'adresse MAC du périphérique |

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_network_nicspeed_get | Obtenez la vitesse NIC |
| rk_network_nicspeed_set | Régler la vitesse NIC |
| rk_network_nicspeed_support_get | Obtenez le soutien des vitesses NIC |
| rk_ethernet_power_set | Allumer/éteindre Ethernet |
| rk_nic_state_get | Obtenir l'état actuel de la NIC |
| rk_wifi_power_get | Obtenir l'état actuel de Wi-Fi |
| rk_wifi_power_set | Allumer/éteindre le Wi-Fi |
| rk_wifi_scan_wifi | Scanner immédiatement Wi-Fi |
| rk_wifi_get_list | Obtenir la liste des réseaux Wi-Fi |
| rk_wifi_connect_with_ssid | Connexion au réseau Wi-Fi avec SSID |
| rk_wifi_forget_with_ssid | Oubliez le réseau Wi-Fi avec SSID |

### 6.2 Module emballé {#62-packaged-module}

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rkmuxer_init | Initialiser le module de matrice |
| rkmuxer_deinit | Déinitialisez le module de matrice |
| rkmuxer_write_video_frame | Écrire le cadre vidéo |
| rkmuxer_write_audio_frame | Écrire le cadre audio |

### 6.3 Module de stockage {#63-storage-module}

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_storage_init | Initialiser le module de stockage |
| rk_storage_deinit | Désinitialisez le module de stockage |
| rk_storage_write_video_frame | Écrire le cadre vidéo |
| rk_storage_write_audio_frame | Écrire le cadre audio |
| rk_storage_record_start | Démarrer l'enregistrement |
| rk_storage_record_stop | Arrêter l'enregistrement |
| rk_storage_record_status_get | Obtenir l'état d'enregistrement |

### 6.4 Module OSD {#64-osd-module}

En raison des différences dans l'implémentation de l'OSD entre les bibliothèques rkmedia et rockit, et pour résumer la logique opérationnelle du module OSD et le découpler du module vidéo, une approche d'enregistrement callback est utilisée. En enregistrant les fonctions pertinentes, différentes implémentations peuvent être utilisées tout en maintenant une logique cohérente de niveau supérieur.

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_osd_cover_create_callback_register | Inscrivez-vous pour créer une couverture |
| rk_osd_cover_destroy_callback_register | Inscrivez-vous pour détruire une couverture |
| rk_osd_bmp_create_callback_register | Inscrivez-vous pour créer un BMP |
| rk_osd_bmp_destroy_callback_register | Inscrivez-vous pour détruire un BMP |
| rk_osd_bmp_change_callback_register | Inscrivez-vous pour changer un BMP |
| rk_osd_init | Initialiser le module OSD |
| rk_osd_deinit | Désinitialisez le module OSD |
| rk_osd_restart | Redémarrer le module OSD |
| fill_image | Remplir l'image |
| fill_text | Générer et remplir l'image texte |
| generate_date_time | Générer un horodatage à caractère large |
| rk_osd_get_font_size | Obtenir la taille de la police |
| rk_osd_set_font_size | Définir la taille de la police |
| rk_osd_get_font_color | Obtenez la couleur de la police |
| rk_osd_set_font_color | Définir la couleur de la police |
| rk_osd_get_font_path | Obtenir le chemin du fichier de police |
| rk_osd_set_font_path | Définir le chemin du fichier de police |
| rk_osd_get_enabled | Obtenir l'état d'activation |
| rk_osd_set_enabled | Définir l'état d'activation |
| rk_osd_get_position_x | Position X |
| rk_osd_set_position_x | Régler la position X |
| rk_osd_get_position_y | Position Y |
| rk_osd_set_position_y | Position de la position Y |
| rk_osd_get_height | Obtenez la hauteur |
| rk_osd_set_height | Régler la hauteur |
| rk_osd_get_width | Obtenez la largeur |
| rk_osd_set_width | Régler la largeur |
| rk_osd_get_display_text | Obtenir le texte d'affichage |

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_osd_set_display_text | Définir le texte d'affichage |
| rk_osd_get_image_path | Obtenir le chemin du fichier image |
| rk_osd_set_image_path | Définir le chemin du fichier image |

### 6.5 Module système {#65-system-module}

Actuellement, le fichier INI initial est /usr/share/rkipc.ini par défaut. Quand il n'y a pas de rkipc.ini dans /userdata, le script de démarrage le copiera là-bas. Lors d'une réinitialisation en usine, /usr/share/rkipc.ini sera copié sur /userdata/rkipc.ini.

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_system_init | Initialiser le module système |
| rk_system_deinit | Déinitialiser le module système |
| rk_system_reboot | Redémarrer |
| rk_system_factory_reset | Réinitialisation de l'usine |
| rk_system_export_log | Registres d'exportation |
| rk_system_export_db | Exporter les fichiers de configuration |
| rk_system_import_db | Importer les fichiers de configuration |
| rk_system_upgrade | Mise à niveau du système |
| rk_system_get_user_num | Obtenir le nombre d'utilisateurs |
| rk_system_set_user_num | Définissez le nombre d'utilisateurs |
| rk_system_get_user_level | Obtenez le niveau de permission de l'utilisateur |
| rk_system_set_user_level | Définir le niveau de permission de l'utilisateur |
| rk_system_get_user_name | Obtenir un nom d'utilisateur |
| rk_system_set_user_name | Définir le nom d'utilisateur |
| rk_system_get_password | Obtenir le mot de passe (encrypté) |
| rk_system_set_password | Définir le mot de passe (encrypté) |
| rk_system_add_user | Ajouter un utilisateur |
| rk_system_del_user | Supprimer l' utilisateur |

### 6.6 Module événementiel {#66-event-module}

Actuellement, uniquement pris en charge pour rv1126_ipc_rkmedia.

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_event_init | Initialiser le module événementiel |
| rk_event_deinit | Déinitialiser le module d'événement |
| rk_event_ri_get_enabled | Obtenir le statut d'intrusion de la région |
| rk_event_ri_set_enabled | Définir l'intrusion dans la région en permettant l'état |
| rk_event_ri_get_position_x | Obtenir la coordination de l'intrusion de la région X |
| rk_event_ri_set_position_x | Définir la région intrusion X coordonnées |
| rk_event_ri_get_position_y | Obtenir la coordination de l'intrusion de la région Y |
| rk_event_ri_set_position_y | Définir la région intrusion coordonnées Y |
| rk_event_ri_get_width | Obtenir la largeur de l'intrusion de la région |
| rk_event_ri_set_width | Régler la largeur d'intrusion de la région |
| rk_event_ri_get_height | Obtenez la hauteur d'intrusion de la région |
| rk_event_ri_set_height | Hauteur de l'intrusion dans la région définie |
| rk_event_ri_get_proportion | Obtenir la proportion d'intrusion dans la région |
| rk_event_ri_set_proportion | Pourcentage d'intrusion dans la région définie |
| rk_event_ri_get_sensitivity_level | Obtenez le niveau de sensibilité à l'intrusion dans la région |
| rk_event_ri_set_sensitivity_level | Définir le niveau de sensibilité à l'intrusion dans la région |
| rk_event_ri_get_time_threshold | Obtenez le seuil de temps d'intrusion de la région |
| rk_event_ri_set_time_threshold | Définir le seuil de temps d'intrusion de la région |

### 6.7 Module de streaming RTMP {#67-rtmp-streaming-module}

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_rtmp_init | Initialiser le module RTMP |
| rk_rtmp_deinit | Désinitialiser le module RTMP |
| rk_rtmp_write_video_frame | Écrire le cadre vidéo |
| rk_rtmp_write_audio_frame | Écrire le cadre audio |

### 6.8 Module de streaming RTSP {#68-rtsp-streaming-module}

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| create_rtsp_demo | Créer la poignée |
| rtsp_new_session | Créer une session basée sur URL |
| rtsp_set_video | Définir le format du flux vidéo |
| rtsp_set_audio | Définir le format du flux audio |
| rtsp_sync_video_ts | Synchroniser les horodatages vidéo |
| rtsp_sync_audio_ts | Synchroniser les horodatages audio |
| rtsp_del_session | Supprimer la session |
| rtsp_del_demo | Supprimer la poignée |
| rtsp_tx_video | Transmettre le cadre vidéo |
| rtsp_tx_audio | Transmettre le cadre audio |
| rtsp_do_event | Exécution |

### 6.9 Module FSI {#69-isp-module}

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_isp_init | Initialiser une caméra unique |
| rk_isp_deinit | Déinitialiser une seule caméra |
| rk_isp_group_init | Initialiser les caméras multiples |
| rk_isp_group_deinit | Déinitialisez les caméras multiples |
| rk_isp_set_frame_rate | Définir le taux d'image |
| rk_isp_get_contrast | Obtenez le contraste |
| rk_isp_set_contrast | Définissez le contraste |
| rk_isp_get_brightness | Obtenez la luminosité |
| rk_isp_set_brightness | Régler la luminosité |
| rk_isp_get_saturation | Obtenez la saturation |
| rk_isp_set_saturation | Régler la saturation |
| rk_isp_get_sharpness | Obtenez la netteté |
| rk_isp_set_sharpness | Réglez la netteté |
| rk_isp_get_hue | Te faire voir |
| rk_isp_set_hue | Définir la teinte |
| rk_isp_get_exposure_mode | Mode d'exposition |
| rk_isp_set_exposure_mode | Régler le mode d'exposition |
| rk_isp_get_gain_mode | Obtenir le mode gain |
| rk_isp_set_gain_mode | Définir le mode gain |
| rk_isp_get_exposure_time | Obtenir le temps d'exposition |
| rk_isp_set_exposure_time | Régler le temps d'exposition |
| rk_isp_get_exposure_gain | Obtenez un gain d'exposition |
| rk_isp_set_exposure_gain | Définir le gain d'exposition |
| rk_isp_get_hdr | Obtenir le mode HDR |
| rk_isp_set_hdr | Régler le mode HDR |
| rk_isp_get_blc_region | Obtenir le mode rétroéclairage |

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_isp_set_blc_region | Régler le mode rétroéclairage |
| rk_isp_get_hlc | Obtenir le mode suppression des surlignements |
| rk_isp_set_hlc | Définir le mode suppression des surlignements |
| rk_isp_get_hdr_level | Obtenez le niveau HDR |
| rk_isp_set_hdr_level | Définir le niveau HDR |
| rk_isp_get_blc_strength | Obtenez la force du rétroéclairage |
| rk_isp_set_blc_strength | Régler la résistance du rétroéclairage |
| rk_isp_get_hlc_level | Obtenez le niveau de suppression des points forts |
| rk_isp_set_hlc_level | Définir le niveau de suppression du point culminant |
| rk_isp_get_dark_boost_level | Obtenez un niveau d'amélioration de la zone sombre |
| rk_isp_set_dark_boost_level | Définir le niveau d'amélioration de la zone sombre |
| rk_isp_get_white_blance_style | Obtenir le mode de balance blanche |
| rk_isp_set_white_blance_style | Définit le mode de balance blanche |
| rk_isp_get_white_blance_red | Obtenez un gain R d'équilibre blanc |
| rk_isp_set_white_blance_red | Définir le gain R d'équilibre blanc |
| rk_isp_get_white_blance_green | Obtenez un gain de solde G blanc |
| rk_isp_set_white_blance_green | Jeu blanc équilibre G gain |
| rk_isp_get_white_blance_blue | Obtenez un gain de solde B blanc |
| rk_isp_set_white_blance_blue | Jeu blanc équilibre B gain |
| rk_isp_get_noise_reduce_mode | Obtenir le mode de réduction du bruit |
| rk_isp_set_noise_reduce_mode | Régler le mode de réduction du bruit |
| rk_isp_get_dehaze | Obtenez le mode de déhaze |
| rk_isp_set_dehaze | Réglez le mode de haze |
| rk_isp_get_gray_scale_mode | Obtenez une plage de grayscale |
| rk_isp_set_gray_scale_mode | Définir la plage de grayscale |
| rk_isp_get_distortion_correction | Obtenir le mode de correction de distorsion |
| rk_isp_set_distortion_correction | Régler le mode de correction de distorsion |
| rk_isp_get_spatial_denoise_level | Obtenez un niveau de dénoise spatiale |

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_isp_set_spatial_denoise_level | Définir le niveau de dénoise spatiale |
| rk_isp_get_temporal_denoise_level | Obtenez le niveau de dénoise temporel |
| rk_isp_set_temporal_denoise_level | Définir le niveau de dénoise temporel |
| rk_isp_get_dehaze_level | Obtenez le niveau de dhaze |
| rk_isp_set_dehaze_level | Définir le niveau de dhaze |
| rk_isp_get_ldch_level | Obtenez un niveau LDH |
| rk_isp_set_ldch_level | Définir le niveau de PMAH |
| rk_isp_get_power_line_frequency_mode | Obtenir le mode de fréquence de ligne d'alimentation |
| rk_isp_set_power_line_frequency_mode | Régler le mode de fréquence de ligne d'alimentation |
| rk_isp_get_image_flip | Retirez l'image |
| rk_isp_set_image_flip | Définissez l'image en mode flip |
| rk_isp_get_af_mode | Obtenir le mode de mise au point automatique |
| rk_isp_set_af_mode | Définir le mode de mise au point automatique |
| rk_isp_get_zoom_level | Obtenir le niveau de zoom |
| rk_isp_set_zoom_level | Définir le niveau de zoom |
| rk_isp_af_zoom_in | Zoom dans |
| rk_isp_af_zoom_out | Zoom arrière |
| rk_isp_af_focus_in | Accent sur les |
| rk_isp_af_focus_out | Concentrez-vous sur vous |

### 6.10 Module audio {#610-audio-module}

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rkipc_audio_init | Initialiser le module audio |
| rkipc_audio_deinit | Désinitialisez le module audio |
| rk_audio_restart | Redémarrer le module audio |
| rk_audio_get_bit_rate | Obtenez le débit binaire |
| rk_audio_set_bit_rate | Régler le débit binaire |
| rk_audio_get_sample_rate | Obtenir le taux d'échantillonnage |
| rk_audio_set_sample_rate | Définir le taux d'échantillonnage |
| rk_audio_get_volume | Obtenez du volume |
| rk_audio_set_volume | Définissez le volume |
| rk_audio_get_enable_vqe | Obtenir un algorithme audio 3A activer l'état |
| rk_audio_set_enable_vqe | Définir l'algorithme audio 3A pour activer l'état |
| rk_audio_get_encode_type | Obtenir le type d'encodage |
| rk_audio_set_encode_type | Définir le type d'encodage |

### 6.11 Module vidéo {#611-video-module}

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_video_init | Initialiser le module vidéo |
| rk_video_deinit | Désinitialisez le module vidéo |
| rk_video_restart | Redémarrer le module vidéo |
| rk_video_get_gop | Obtenir l'intervalle I-frame |
| rk_video_set_gop | Régler l'intervalle d'images I |
| rk_video_get_max_rate | Obtenez le débit maximal |
| rk_video_set_max_rate | Définir le débit maximal |
| rk_video_get_RC_mode | Mode de contrôle de la vitesse |
| rk_video_set_RC_mode | Réglage du mode de contrôle de la vitesse |
| rk_video_get_output_data_type | Obtenir le type d'encodage |
| rk_video_set_output_data_type | Définir le type d'encodage |
| rk_video_get_rc_quality | Obtenez la qualité du contrôle des tarifs |
| rk_video_set_rc_quality | Définir la qualité du contrôle des tarifs |
| rk_video_get_smart | Obtenez un état d'encodage intelligent |
| rk_video_set_smart | Définir l'état d'encodage intelligent |
| rk_video_get_gop_mode | Obtenir le mode GOP |
| rk_video_set_gop_mode | Définir le mode GOP |
| rk_video_get_stream_type | Obtenir le nom du flux |
| rk_video_set_stream_type | Définir le nom du flux |
| rk_video_get_h264_profile | Obtenez le profil H.264 |
| rk_video_set_h264_profile | Définir le profil H.264 |
| rk_video_get_resolution | Obtenez une résolution |
| rk_video_set_resolution | Définir la résolution |
| rk_video_get_frame_rate | Obtenir le taux de trame d'entrée |
| rk_video_set_frame_rate | Définir le taux de trame d'entrée |
| rk_video_get_frame_rate_in | Obtenez le taux de sortie |

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_video_set_frame_rate_in | Définir le taux de trame de sortie |
| rk_video_get_rotation | Obtenir l'angle de rotation |
| rk_video_set_rotation | Régler l'angle de rotation |
| rk_video_get_smartp_viridrlen | Obtenez la longueur virtuelle de l'image I de smartP |
| rk_video_set_smartp_viridrlen | Définir la longueur virtuelle de l'image I de smartP |

#### 6.11.1 Module IVS {#6111-ivs-module}

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_video_get_md_switch | Obtenir l'état du commutateur de détection de mouvement |
| rk_video_set_md_switch | Régler l'état du commutateur de détection de mouvement |
| rk_video_get_md_sensebility | Obtenir une sensibilité à la détection de mouvement |
| rk_video_set_md_sensebility | Régler la sensibilité de détection de mouvement |
| rk_video_get_od_switch | Obtenir le statut de commutateur de masque de confidentialité |
| rk_video_set_od_switch | Définir le statut de l'interrupteur de masque de confidentialité |

#### 6.11.2 Module JPEG {#6112-jpeg-module}

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_video_get_enable_cycle_snapshot | Obtenir l'état de l'instantané timed |
| rk_video_set_enable_cycle_snapshot | Définir l'état du snapshot timed |
| rk_video_get_image_quality | Obtenez la qualité de l'image |
| rk_video_set_image_quality | Définir la qualité de l'image |
| rk_video_get_snapshot_interval_ms | Obtenir l'intervalle d'instantané |
| rk_video_set_snapshot_interval_ms | Définir l'intervalle d'instantané |
| rk_video_get_jpeg_resolution | Obtenez la résolution JPEG |
| rk_video_set_jpeg_resolution | Définir la résolution JPEG |
| rk_take_photo | Capturer une photo |

### 6.12 Module de gestion des paramètres {#612-parameter-management-module}

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_param_get_int | Paramètres entiers |
| rk_param_set_int | Définir le paramètre entier |
| rk_param_get_string | Obtenir le paramètre chaîne |
| rk_param_set_string | Définir le paramètre chaîne de caractères |
| rk_param_save | Enregistrer les paramètres actuels dans un fichier |
| rk_param_init | Initialiser à partir du fichier ini spécifié |
| rk_param_deinit | Déinitialisation |
| rk_param_reload | Recharger les paramètres sans enregistrer les paramètres actuels |

### 6.13 Module de lecture et d'affichage {#613-playback-and-display-module}

| Nom de la fonction | Fonctionnalité |
| --- | --- |
| rk_player_create | Créer un module de lecture |
| rk_player_destroy | Détruire le module de lecture |
| rk_player_play | Commencez à jouer |
| rk_player_pause | Pause jouant |
| rk_player_stop | Arrête de jouer |
| rk_player_set_file | Définir le fichier à lire |
| rk_player_get_photo | Parse une image JPEG |
| rk_player_release_photo | Libère les ressources utilisées pour analyser JPEG |
| rk_player_video_seek | Réglez l'heure à partir de laquelle la vidéo commence à jouer |
| rk_player_get_video_duration | Obtenez la durée totale de la vidéo |
| rk_player_get_video_position | Obtenez la position actuelle de la vidéo |
| rk_player_audio_seek | Définit l'heure à partir de laquelle l'audio commence à jouer |
| rk_player_get_audio_duration | Obtenez la durée totale de l'audio |
| rk_player_get_audio_position | Obtenez la position actuelle de l'audio |

### 6.14 Module UVC {#614-uvc-module}

Le script important est situé à: common\uvc\rkipc_usb_config.sh, Par défaut, un seul UVC est exécuté, et une seule résolution et un seul format sont pris en charge. Si plusieurs canaux et formats sont requis. Veuillez vous référer au jugement suivant dans le script et les ajouter vous-même.

```text
#uvc config init
uvc_device_config uvc.gs1 "UVC RGB" $FORMAT $WIDTH $HEIGHT
if [ $UVC_MULTI = ONE ];then
   uvc_device_config uvc.gs2 "RK UVC" "H.264" "1920" "1080"
elif [ $UVC_MULTI = TWO ];then
   uvc_device_config uvc.gs2 "RK UVC 1" "H.264" "1920" "1080"
   uvc_device_config uvc.gs3 "RK UVC 2" "H.264" "1920" "1080"
fi
```

Code principal:

```text
uint32_t flags = UVC_CONTROL_LOOP_ONCE;
int open_uvc(int width, int height, int fcc, int fps) {
    LOG_INFO("open uvc %dx%d %d %d\n", width, height, fcc, fps);
    return 0;
}

void close_uvc(void) { LOG_INFO("close_uvc"); }

// init
system("/etc/init.d/S50usbdevice stop"); // stop old usb device
sleep(2); // wait old usb change
system("rkipc_usb_config.sh -f H.264 -w 1920 -h 1080");
sleep(1);
uvc_formats_init(output_data_type, width, height);
register_uvc_open_camera(open_uvc);
register_uvc_close_camera(close_uvc);
uvc_control_run(flags);

// send frame, in video.c
while (g_video_run_) {
    ret = RK_MPI_VENC_GetStream(VIDEO_PIPE_0, &stFrame, 2500);
    if (ret == RK_SUCCESS) {
        void *data = RK_MPI_MB_Handle2VirAddr(stFrame.pstPack->pMbBlk);
        uvc_read_camera_buffer(data, -1, stFrame.pstPack->u32Len, NULL, 0);
        RK_MPI_VENC_ReleaseStream(VIDEO_PIPE_0, &stFrame);
    }
}
uvc_read_camera_buffer(data, -1, stFrame.pstPack->u32Len, NULL, 0);

// deinit
uvc_control_join(flags);
uvc_formats_deinit();
```

## 7. ini Paramètre Introduction {#7-ini-parameter-introduction}

Note : En raison des variations dans les types de produits et les définitions, certains paramètres peuvent être spécifiques à certains produits, et la signification de certains paramètres peut différer. Cette section est fournie à titre de référence seulement; veuillez consulter les commentaires du fichier ini pour obtenir des renseignements exacts.

### 7.1 Module audio {#71-audio-module}

```text
[audio.0]
enable = 1 ; 是否使能⾳频功能
card_name = hw:0,0 ; 声卡名称
encode_type = G711A ; 编码类型
format = S16 ; 格式
sample_rate = 8000 ; 采样率
channels = 1 ; 声道数
frame_size = 1152 ; 采样⼤⼩
bit_rate = 16000 ; ⽐特率
input = mic_in ; 输⼊类型，⽬前仅⽀持mic_in
volume = 50 ; 输⼊⾳量
enable_aed = 0 ; 是否使能声⾳检测
enable_bcd = 0 ; 是否使能哭声检测
enable_vqe = 1 ; 是否使能⾳频3A算法
vqe_cfg = /oem/usr/share/vqefiles/config_aivqe.json ; ⾳频3A算法配置⽂件路径
```

### 7.2 Module vidéo {#72-video-module}

La section video.source est utilisée pour contrôler certains flux de données et fonctionnalités de module, ainsi que des fonctionnalités qui sont appliquées à tous les flux, comme la rotation. Les sections video.x contiennent des paramètres détaillés pour chaque module, selon le scénario d'application.

```text
[video.source]
enable_aiq = 1 ; 是否使能aiq功能
enable_vo = 0 ; 是否使能屏幕显⽰功能
vo_dev_id = 3 ; VO设备ID，0代表hdmi, 3代表mipi，不同平台可能有差异
enable_jpeg = 1 ; 是否使能jpeg拍照功能
enable_venc_0 = 1 ; 是否开启第⼀路码流
enable_venc_1 = 1 ; 是否开启第⼆路码流
enable_venc_2 = 0 ; 是否开启第三路码流
enable_npu = 1 ; 是否使能npu算法
npu_fps = 10 ; npu算法输⼊帧率
enable_wrap = 1 ; 是否使能卷绕功能
buffer_line = 720 ; 卷绕的⾏数，默认为⾼度⼀半，半帧卷绕
enable_rtsp = 1 ; 是否使能rtsp预览
enable_rtmp = 1 ; 是否使能rtmp预览
rotation = 0 ; 旋转⻆度，可选值为0、90、180、270

[video.0]
buffer_size = 1843200 ; 输出buffer⼤⼩，建议值为 w * h / 2
buffer_count = 4 ; 输出buffer个数
enable_refer_buffer_share = 1 ； 是否开启参考帧和重构帧共享
stream_type = mainStream ; 码流名称，供web判断使⽤
video_type = compositeStream ; 码流类型，供web判断使⽤
max_width = 2560 ; 主码流的最⼤宽度，⽤于预先按最⼤分辨率申请buffer
max_height = 1440 ; 主码流的最⼤⾼度，⽤于预先按最⼤分辨率申请buffer
width = 2560
height = 1440
rc_mode = VBR ; 码率控制类型
rc_quality = highest ; 码率控制质量
src_frame_rate_den = 1 ; 输⼊帧率分⺟
src_frame_rate_num = 25 ; 输⼊帧率分⼦
dst_frame_rate_den = 1 ; 输出帧率分⺟
dst_frame_rate_num = 25 ; 输出帧率分⼦
mid_rate = 2048 ; 中间码率，详细请参考rockit⽂档说明
max_rate = 3072 ; 最⼤码率，详细请参考rockit⽂档说明
min_rate = 200 ; 最⼩码率，详细请参考rockit⽂档说明
output_data_type = H.265 ; 视频编码类型
smart = open ; 是否开启智能编码，注意不是smartp
h264_profile = high ; h264的profile
gop = 50 ; I帧间隔
smartp_viridrlen = 25 ; smartP的虚拟I帧⻓度
gop_mode = normalP ; gop模式
stream_smooth = 50 ; 码流平滑度，⽬前未使⽤
; 以下为编码⾼级参数，请按需添加，具体说明请查阅rockit和mpp⽂档
enable_motion_deblur = 1
motion_deblur_strength = 0
enable_motion_static_switch = 0
frame_min_i_qp = 25
frame_min_qp = 26
frame_max_i_qp = 45
frame_max_qp = 48
enable_debreath_effect = 0
debreath_effect_strength = 16
scalinglist = 1
thrd_i = 0,0,0,0,3,3,5,5,8,8,8,15,15,20,25,25
thrd_p = 0,0,0,0,3,3,5,5,8,8,8,15,15,20,25,25
aq_step_i = -8,-7,-6,-5,-4,-3,-2,-1,0,1,2,3,4,7,8,9
aq_step_p = -8,-7,-6,-5,-4,-3,-2,-1,0,1,2,3,4,7,8,9
qbias_enable = 1
qbias_i = 171
qbias_p = 85
flt_str_i = 2
flt_str_p = 2
cu_dqp = 1
anti_ring = 3
anti_line = 3
lambda = 4
lambda_i = 7
atf_str = 2
tmvp_en = 0
static_frm_num = 5
madp16_th = 15
skip16_wgt = 6
skip32_wgt = 6
qbias_arr = 3,6,13,144,144,144,144,3,6,13,144,144,171,144,85,85,85,85
aq_rnge_arr = 8,8,12,12,12,8,8,12,12,12
lgt_chg_lvl = 0

[video.1]
input_buffer_count = 1 ; 输⼊buffer个数，RV1106⽐较特殊，卷绕模式下，⼦码流⽀持单个buffer
```

#### 7.2.1 Module IVS {#721-ivs-module}

```text
[ivs]
smear = 0 ; 详细请参考rockit⽂档说明
weightp = 0 ; 详细请参考rockit⽂档说明
md = 1 ; 移动侦测
od = 1 ; 遮挡检测
md_sensibility = 3 ; 移动侦测灵敏度，可选值: 1 2 3
```

#### 7.2.2 Module JPEG {#722-jpeg-module}

```text
[video.jpeg]
width = 1920 ; jpeg的宽度，卷绕模式下⽆效
height = 1080 ; jpeg的⾼度，卷绕模式下⽆效
jpeg_buffer_size = 1048576 ; 1024KB
jpeg_qfactor = 70 ; jpeg图像质量
enable_cycle_snapshot = 0 ; 使能定时抓拍
snapshot_interval_ms = 1000 ; 定时抓拍间隔，单位为毫秒
```

### 7.3 Module ISP {#73-isp-module}

Dans isp.0 , 0 représente le nombre de scénarios, scenario_id = cam_id * MAX_SCENARIO_NUM + current_scenario_id. Par exemple, lorsque MAX_SCENARIO_NUM est 2, la scène 2 pour la caméra 0 a la scenario_id de 0*2+2=2 , et la scène 1 pour la caméra 2 a la scenario_id de 2*2+1=5 . init_from_ini est principalement utilisé pour le tuning IQ. Lorsque la valeur est 0, les paramètres du fichier ini ne remplaceront pas les paramètres IQ pendant l'initialisation. L'effet réel est basé sur les paramètres de fichier IQ.

```text
[isp]
scenario = normal ; normal or custom1
init_from_ini = 1 ; 是否使⽤ini参数覆盖IQ参数进⾏初始化
normal_scene = day ; 对应IQ⽂件中第⼀个场景的sub_scene字段
custom1_scene = night ; 对应IQ⽂件中第⼆个场景的sub_scene字段
ircut_open_gpio = 71 ; gpio2 RK_PA7 (N=X*32+Y*8+Z; X:gpioX, Y:0/1/2/...(RK_PA/B/C/...)Z:RK_PYZ)
ircut_close_gpio = 70 ; gpio2 RK_PA6

; isp.0
[isp.0.adjustment]
contrast    = 50 ; 对⽐度
brightness  = 50 ; 亮度
saturation  = 50 ; 饱和度
sharpness  = 50 ; 锐度
fps = 25 ; 帧率
hue = 50 ; ⾊调

[isp.0.exposure]
iris_type = auto
exposure_mode = auto ; 曝光模式
gain_mode = auto ; 曝光增益模式
auto_iris_level = 5
auto_exposure_enabled = 1
audo_gain_enabled = 1
exposure_time = 1/6 ; 曝光时间
exposure_gain = 1 ; 曝光增益

[isp.0.night_to_day]
night_to_day = day ; ⽇夜模式
night_to_day_filter_level = 5 ; ⽇夜转换灵敏度，暂未使⽤
night_to_day_filter_time = 5 ; ⽇夜转换过滤时间，暂未使⽤
dawn_time = 07:00:00 ; ⽇出时间，暂未使⽤
dusk_time = 18:00:00 ; ⽇落时间，暂未使⽤
ircut_filter_action = day ; ircut触发状态，暂未使⽤
over_exposure_suppress = open ; 防补光过曝，暂未使⽤
over_exposure_suppress_type = auto ; 防补光过曝模式，暂未使⽤
fill_light_mode = IR ; 补光灯类型，红外IR或LED
brightness_adjustment_mode = auto ; 亮度调节模式，暂未使⽤
light_brightness = 1 ; 补光灯亮度
distance_level = 1 ; 距离等级，暂未使⽤

[isp.0.blc]
blc_region = close ; 背光补偿
blc_strength = 1 ; 背光补偿强度
wdr = close ; 宽动态模式，暂未使⽤
wdr_level = 0 ; 宽动态强度，暂未使⽤
hdr = close ; ⾼动态模式
hdr_level = 50 ; ⾼动态强度
hlc = close ; 强光抑制
hlc_level = 0 ; 强光抑制强度
dark_boost_level = 1 ; 暗区增强级别
position_x = 0 ; 背光补偿区域x坐标
position_y = 0 ; 背光补偿区域y坐标
blc_region_width = 120 ; 背光补偿区域宽度
blc_region_high = 92 ; 背光补偿区域⾼度

[isp.0.white_blance]
white_blance_style = autoWhiteBalance ; ⽩平衡类型
white_blance_red = 50 ; ⽩平衡红⾊分量
white_blance_green = 50 ; ⽩平衡绿⾊分量
white_blance_blue = 50 ; ⽩平衡蓝⾊分量
[isp.0.enhancement]
noise_reduce_mode = close ; 降噪模式
denoise_level = 50 ; 降噪等级
spatial_denoise_level = 50 ; 空域降噪等级
temporal_denoise_level = 50 ; 时域降噪等级
dehaze = close ; 去雾模式
dehaze_level = 0 ; 去雾等级
dis = close ; 电⼦防抖，暂未使⽤
gray_scale_mode = [0-255] ; 灰度范围
image_rotation = close ; 图像旋转⻆，暂未使⽤
distortion_correction = close ; 畸变矫正
ldch_level = 0 ; 横向镜头畸变校正

[isp.0.video_adjustment]
image_flip = close ; 镜像功能
scene_mode = indoor ; 场景模式,室内或室外
power_line_frequency_mode = PAL(50HZ) ; 视频制式

[isp.0.auto_focus]
af_mode = semi-auto ; ⾃动对焦模式
zoom_level = 0 ; 放⼤/缩⼩级别
focus_level = 0 ; 聚焦/失焦级别
```

### 7.4 Module de stockage {#74-storage-module}

```text
[storage]
mount_path = /userdata ; 存储路径
free_size_del_min = 500 ; 剩余空间⼩于此值，则开始⾃动删除⽂件，单位为MB
free_size_del_max = 1000 ; 剩余空间⼤于此值，则停⽌⾃动删除⽂件，单位为MB
num_limit_enable = 1; 是否通过⽂件数量来限制，优先级⾼于剩余空间的限制

[storage.0]
enable = 0 ; 是否使能对应码流录像
folder_name = video0 ; ⽂件夹名称
file_format = mp4 ; ⽂件格式，例如mp4,flv,ts
file_duration = 60 ; ⽂件时⻓，单位为秒
video_quota = 30 ; 视频配额，暂未使⽤
file_max_num = 300 ; 最⼤⽂件数量
```

### 7.5 Module d'information sur l'appareil {#75-device-information-module}

Utilisé pour stocker certaines informations de l'appareil, qui est généralement inchangé.

```text
[system.device_info]
deivce_name = RK IP Camera
telecontrol_id = 88
model = RK-003
serial_number = RK-003-A
firmware_version = V0.2.6 build 202108
encoder_version = V1.0 build 202108
web_version = V2.12.2 build 202108
plugin_version = V1.0.0.0
channels_number = 1
hard_disks_number = 1
alarm_inputs_number = 0
alarm_outputs_number = 0
firmware_version_info = CP-3-B
manufacturer = Rockchip
hardware_id = c3d9b8674f4b94f6
user_num = 1
```

### 7.6 Module de configuration des capacités {#76-capability-set-module}

Cette fonction est fournie pour utilisation par la façade web. Si vous devez modifier les options et les plages de paramètres sur la page Web, vous pouvez les convertir manuellement en format JSON, les ajouter, puis les séparer avant de les remplir dans le fichier INI. En raison de la limite par défaut de 1024 caractères par ligne dans le fichier INI, il peut être nécessaire de le diviser.

```text
[capability.video]
0 = {"disabled":[{"name":"sStreamType","options":{"subStream":{"sSmart":"close"},"thirdStream":{"sSmart":"close"}},"type":"disabled/limit"},{"name":"sSmart","options":{"open":{"iGOP":null,"iStreamSmooth":null,"sH264Profile":null,"sRCMode":null,"sRCQuality":null,"sSVC":null}},"type":"disabled"},{"name":"sRCMode","options":{"CBR":{"sRCQuality":null}},"type":"disabled"},{"name":"sOutputDataType","options":{"H.265":{"sH264Profile":null}},"type":"disabled"},{"name":"unspport","options":{"iStreamSmooth":null,"sVideoType":null},"type":"disabled"}],"dynamic":{"sSmart":{"open":{"iMinRate":{"dynamicRange":{"max":"iMaxRate","maxRate":1,"min":"iMaxRate","minRate":0.125},"type":"dynamicRange"}}},"sStreamType":{"mainStream":{"iMaxRate":{"options":
[256,512,1024,2048,3072,4096,6144],"type":"options"},"sResolution":{"options":
["2560*1440","1920*1080","1280*720"],"type":"options"}},"subStream":{"iMaxRate"
1 = :{"options":[128,256,512],"type":"options"},"sResolution":{"options":
["704*576","640*480","352*288","320*240"],"type":"options"}},"thirdStream":{"iMaxRate":{"options":[256,512],"type":"options"},"sResolution":{"options":
["416*416"],"type":"options"}}}},"layout":{"encoder":
["sStreamType","sVideoType","sResolution","sRCMode","sRCQuality","sFrameRate","sOutputDataType","sSmart","sH264Profile","sSVC","iMaxRate","iMinRate","iGOP","iStreamSmooth"]},"static":{"iGOP":{"range":{"max":400,"min":1},"type":"range"},"iStreamSmooth":{"range":{"max":100,"min":1,"step":1},"type":"range"},"sFrameRate":{"dynamicRange":{"max":"sFrameRateIn","maxRate":1},"options":
["1/2","1","2","4","6","8","10","12","14","16","18","20","25","30"],"type":"options/dynamicRange"},"sH264Profile":{"options":
["high","main","baseline"],"type":"options"},"sOutputDataType":{"options"
2 = :["H.264","H.265"],"type":"options"},"sRCMode":{"options":
["CBR","VBR"],"type":"options"},"sRCQuality":{"options":
["lowest","lower","low","medium","high","higher","highest"],"type":"options"},"sSVC":{"options":["open","close"],"type":"options"},"sSmart":{"options":
["open","close"],"type":"options"},"sStreamType":{"options":
["mainStream","subStream","thirdStream"],"type":"options"},"sVideoType":{"options":
["videoStream","compositeStream"],"type":"options"}}}
[capability.image_adjustment]
0 = {"layout":{"image_adjustment":
["iBrightness","iContrast","iSaturation","iSharpness","iHue"]},"static":{"iBrightness":{"range":{"max":100,"min":0,"step":1},"type":"range"},"iContrast":{"range":{"max":100,"min":0,"step":1},"type":"range"},"iHue":{"range":{"max":100,"min":0,"step":1},"type":"range"},"iSaturation":{"range":{"max":100,"min":0,"step":1},"type":"range"},"iSharpness":{"range":{"max":100,"min":0,"step":1},"type":"range"}}}

[capability.image_blc]
0 = {"disabled":[{"name":"sHLC","options":{"open":{"sBLCRegion":null}},"type":"disabled"},{"name":"sBLCRegion","options":{"open":{"iDarkBoostLevel":null,"iHLCLevel":null,"sHLC":null}},"type":"disabled"}],"dynamic":{"sBLCRegion":{"open":{"iBLCStrength":{"range":{"max":100,"min":0,"step":1},"type":"range"}}},"sHDR":{"HDR2":{"iHDRLevel":{"range":{"max":100,"min":1,"step":1},"type":"range"}},"close":{"sBLCRegion":{"options":
["close","open"],"type":"options"},"sHLC":{"options"
1 = :["close","open"],"type":"options"}}},"sHLC":{"open":{"iDarkBoostLevel":{"range":{"max":100,"min":0,"step":1},"type":"range"},"iHLCLevel":{"range":{"max":100,"min":0,"step":1},"type":"range"}}},"sWDR":{"open":{"iWDRLevel":{"range":{"max":100,"min":0,"step":1},"type":"range"}}}},"layout":{"image_blc":
["sHDR","iHDRLevel","sBLCRegion","iBLCStrength","sHLC","iHLCLevel"]},"static":{"sHDR":{"options":["close","HDR2"],"type":"options"}}}

[capability.image_enhancement]
0 = {"dynamic":{"sDehaze":{"open":{"iDehazeLevel":{"range":{"max":10,"min":0,"step":1},"type":"range"}}},"sDistortionCorrection":{"FEC":{"iFecLevel":{"range":{"max":100,"min":0,"step":1},"type":"range"}},"LDCH":{"iLdchLevel":{"range":{"max":100,"min":0,"step":1},"type":"range"}}},"sNoiseReduceMode":{"2dnr":{"iSpatialDenoiseLevel":{"range":{"max":100,"min":0,"step":1},"type":"range"}},"3dnr":{"iTemporalDenoiseLevel":{"range":{"max":100,"min":0,"step":1},"type":"range"}},"mixnr":{"iSpatialDenoiseLevel":{"range":{"max":100,"min":0,"step":1},"type":"range"},"iTemporalDenoiseLevel":{"range":{"max":100,"min":0,"step":1},"type":"range"}}}},"layout"
1 = :{"image_enhancement":
["sNoiseReduceMode","iSpatialDenoiseLevel","iTemporalDenoiseLevel","sDehaze","iDehazeLevel","sGrayScaleMode","sDistortionCorrection","iLdchLevel","iFecLevel","iImageRotation"]},"static":{"iImageRotation":{"options":[0,90,270],"type":"options"},"sDIS":{"options":
["open","close"],"type":"options"},"sDehaze":{"options":
["open","close","auto"],"type":"options"},"sDistortionCorrection":{"options":
["LDCH","close"],"type":"options"},"sFEC":{"options":
["open","close"],"type":"options"},"sGrayScaleMode":{"options":["[0-255]","[16-235]"],"type":"options"},"sNoiseReduceMode":{"options":
["close","2dnr","3dnr","mixnr"],"type":"options"}}}

[capability.image_exposure]
0 = {"dynamic":{"sExposureMode":{"auto":{"iAutoIrisLevel":{"range":{"max":100,"min":0,"step":1},"type":"range"}},"manual":{"sExposureTime":{"options":
["1","1/3","1/6","1/12","1/25","1/50","1/100","1/150","1/200","1/250","1/500","1/750","1/1000","1/2000","1/4000","1/10000","1/100000"],"type":"options"},"sGainMode":{"options":
["auto","manual"],"type":"options"}}},"sGainMode":{"manual":{"iExposureGain":{"range":{"max":100,"min":1,"step":1},"type":"range"}}}},"layout":{"image_exposure":
["sExposureMode","sExposureTime","sGainMode","iExposureGain"]},"static":{"sExposureMode":{"options":["auto","manual"],"type":"options"}}}

[capability.image_night_to_day]
0 = {"disabled":[{"name":"sNightToDay","options":{"day":{"iLightBrightness":null,"sFillLightMode":null},"night":{"iDarkBoostLevel":null,"iHDRLevel":null,"iHLCLevel":null,"sHDR":null,"sHLC":"close"}},"type":"disabled"}],"dynamic":{"sNightToDay":{"auto":{"iNightToDayFilterLevel":{"options":
[0,1,2,3,4,5,6,7],"type":"options"},"iNightToDayFilterTime":{"range":{"max":10,"min":3,"step":1},"type":"range"}},"schedule":{"sDawnTime":{"input":"time","type":"input"},"sDuskTime":{"input":"time","type":"input"}}},"sOverexposeSuppress":{"open"
1 = :{"sOverexposeSuppressType":{"options":
["auto","manual"],"type":"options"}}},"sOverexposeSuppressType":{"manual":{"iDistanceLevel":{"range":{"max":100,"min":0,"step":1},"type":"range"}}}},"layout":{"image_night_to_day":
["sNightToDay","iNightToDayFilterLevel","iNightToDayFilterTime","sDawnTime","sDuskTime","sFillLightMode","iLightBrightness"]},"static":{"iLightBrightness":{"range":{"max":100,"min":0,"step":10},"type":"range"},"sNightToDay":{"options":
["day","night"],"type":"options"},"sFillLightMode":{"type":"options","options":["IR"]}}}

[capability.image_video_adjustment]
0 = {"layout":{"image_video_adjustment":["sPowerLineFrequencyMode","sImageFlip"]},"static":{"sImageFlip":{"options":
["close","flip","mirror","centrosymmetric"],"type":"options"},"sPowerLineFrequencyMode":{"options":["PAL(50HZ)","NTSC(60HZ)"],"type":"options"},"sSceneMode":{"options":
["indoor","outdoor"],"type":"options"}}}

[capability.image_white_blance]
0 = {"dynamic":{"sWhiteBlanceStyle":{"manualWhiteBalance":{"iWhiteBalanceBlue":{"range":{"max":100,"min":0,"step":1},"type":"range"},"iWhiteBalanceGreen":{"range":{"max":100,"min":0,"step":1},"type":"range"},"iWhiteBalanceRed":{"range":{"max":100,"min":0,"step":1},"type":"range"}}}},"layout":{"image_white_blance":
["sWhiteBlanceStyle","iWhiteBalanceRed","iWhiteBalanceGreen","iWhiteBalanceBlue"]},"static":{"sWhiteBlanceStyle":{"options":
["manualWhiteBalance","autoWhiteBalance","lockingWhiteBalance","fluorescentLamp","incandescent","warmLight","naturalLight"],"type":"options"}}}
```

### 7.7 Module utilisateur {#77-user-module}

```text
[user.0]
user_name = admin ; ⽤⼾名
password = YWRtaW4= ; 加密后的⽤⼾密码
user_level = 1 ; ⽤⼾等级，administrator=0 operator=1 user=2
```

### 7.8 Module OSD {#78-osd-module}

```text
[osd.common]
enable_osd = 1 ; 是否使能osd模块
is_presistent_text = 1
attribute = transparent/not-flashing ; 是否透明和闪烁，暂未使⽤
font_size = 32 ; 字体⼤⼩
font_color_mode = customize ; 字体颜⾊模式
font_color = fff799 ; 字体颜⾊
alignment = customize ; 对⻬模式
boundary = 0 ; 对⻬边界
font_path = /oem/usr/share/SourceHanSansEN.ttf ; 字库路径
normalized_screen_width = 704 ; web前端归⼀化宽度
normalized_screen_height = 480 ; web前端归⼀化⾼度

[osd.0]
type = channelName ; OSD区域类型为通道名称
enabled = 0 ; 是否使能此OSD区域
position_x = 1104 ; OSD区域x坐标
position_y = 640 ; OSD区域y坐标
display_text = Camera 01 ; 显⽰⽂本内容

[osd.1]
type = dateTime ; OSD区域类型为时间戳
enabled = 1
position_x = 16
position_y = 16
date_style = CHR-YYYY-MM-DD ; ⽇期格式
time_style = 24hour ; 24/12⼩时制
display_week_enabled = 0 ; 是否显⽰星期

[osd.2]
type = character ; OSD区域类型为⾃定义⽂本
enabled = 0
position_x = 0
position_y = 0
display_text = null

[osd.3]
type = character
enabled = 0
position_x = 0
position_y = 0
display_text = null

[osd.4]
type = privacyMask ; OSD区域类型为隐私遮盖
enabled = 0
position_x = 0
position_y = 0
width = 0
height = 0
[osd.5]
type = privacyMask
enabled = 0
position_x = 0
position_y = 0
width = 0
height = 0

[osd.6]
type = image ; OSD区域类型为图⽚
enabled = 0
position_x = 16
position_y = 640
image_path = /usr/share/image.bmp ; 图⽚路径
```

### 7.9 Module événementiel {#79-event-module}

Actuellement, uniquement pris en charge pour rv1126_ipc_rkmedia.

```text
[event.regional_invasion]
enabled = 1 ; 是否使能区域⼊侵
position_x = 0
position_y = 0
width = 700
height = 560
proportion = 1 ; 区域占⽐阈值，1~100
sensitivity_level = 90 ; 灵敏度，1~100
time_threshold = 1 ; 时间阈值，单位为秒
```

### 7.10 Module ROI {#710-roi-module}

```text
[roi.0]
stream_type = mainStream ; 码流类型
id = 1 ; 区域id
enabled = 0
name = test ; 区域⾃定义名称
position_x = 0
position_y = 0
width = 0
height = 0
quality_level = 3 ; ROI提升等级
```

### 7.11 Module de clip régional {#711-region-clip-module}

```text
[region_clip.1]
enabled = 0
position_x = 0
position_y = 0
width = 640
height = 480
```

### 7.12 Module de plate-forme Tuya Cloud {#712-tuya-cloud-platform-module}

```text
[tuya]
enable = 0 ; 是否使能涂鸦云平台功能
use_ini_key = 0 ; 是否使⽤ini内的设备三元组
product_key = 4wrrx6gmxh1czhcv
uuid = tuya943c2c4f36a4217c
auth_key = WZUXGSw3Mf0D8C1699rD0Tqi4JUO1M3B
```

### 7.13 Module d'épissage AVS {#713-avs-splicing-module}

Remarque : Actuellement spécifique à RK3588, certaines options sont compatibles avec le module [video.source].

```text
[avs]
format = 1 ; 是否为压缩格式，0 is nv12, 1 is fbc
sensor_num = 6 ; 摄像头个数
source_width = 2560 ; 每个摄像头宽度
source_height = 1520 ; 每个摄像头⾼度
; avs 2:5088*1520 4:5440*2700 6:8192*2700
avs_width = 8192 ; 拼接后宽度
avs_height = 2700 ; 拼接后⾼度
avs_mode = 0 ; avs拼接模式，0为融合拼接, 1为垂直⾮融合拼接, 2为⽔平⾮融合拼接, 3为⽥字形⾮融合拼接
sync = 1 ; avs同步模式，要求所有帧序列号同步
param_source = 0 ; 参数来源, 0 is CALIB, 1 is LUT, 2 is xml to lut
calib_file_path = /oem/usr/share/avs_calib/calib_file.pto ; pto⽂件路径
mesh_alpha_path = /oem/usr/share/avs_calib/ ; ⽣成的mesh表存放路径
middle_lut_path = /oem/usr/share/middle_lut/ ; middle_lut⽂件路径
projection_mode = 0 ; 0为等距柱⾯投影, 1为直线投影, 2为柱⾯投影, 3为⽴⽅体投影
center_x = 4096 ; 投影中⼼在输出图中的位置。⼀般设置为输出图像的中⼼点，表⽰投影中⼼和输出图像中⼼点重合。
center_y = 1800
fov_x = 36000 ; 拼接输出区域的视场⻆
fov_y = 8500
ori_rotation_roll = 0 ; 拼接输出起始旋转⻆度属性
ori_rotation_pitch = 0
ori_rotation_yaw = 0
rotation_roll = 0 ; 拼接输出旋转属性
rotation_pitch = 0
rotation_yaw = 0
enable_jpeg = 0
enable_venc_0 = 1
enable_venc_1 = 1
enable_venc_2 = 1
enable_vo = 0
vo_dev_id = 3 ; 0 is hdmi, 3 is mipi
enable_npu = 1
```

### 7.14 Module réseau {#714-network-module}

```text
[network.ntp]
enable = 1 ; 是否使能⽹络时间同步
refresh_time_s = 60 ; ntp刷新时间，单位秒
ntp_server = 119.28.183.184 ; ntp服务器地址
```

### 7.15 Module de lecture et d'affichage {#715-playback-and-display-module}

```text
[display]
dev_id = 1 ; 显⽰设备id
layer_id = 5 ; 显⽰图层id
width = 240 ; 显⽰设备宽
height = 320 ; 显⽰设备⾼
fps = 30 ; 显⽰帧率
intf_type = LCD ; 显⽰设备类型
play_chn_id = 1 ; 播放通道id
play_chn_priority = 2 ; 播放通道的优先级，⾼优先级的通道会覆盖低优先级通道
```

## Explications localisées des commentaires originaux {#localized-explanations-of-original-ini-comments}

### audio.0 {#audio0}

active l'audio; card_name est le nom de la carte son, encode_type le codage, formater le format de l'échantillon, sample_rate taux d'échantillonnage, canaux nombre de canaux, frame_size taille de l'échantillon et bit_rate débit. entrée prend actuellement en charge mic_in seulement. volume est le volume d'entrée; enable_aed détecte le son, enable_bcd pleurant, enable_vqe permet de localiser sa configuration audio 3A et vqe_cfg.

### vidéo.source {#videosource}

enable_aiq permet l'affichage AIQ; enable_vo. vo_dev_id: 0 HDMI, 3 MIPI, dépendant de la plate-forme. enable_jpeg permet la capture; enable_venc_0/1/2 le premier/deuxième/troisième flux. enable_npu permet à NPU, npu_fps son taux d'entrée. enable_wrap permet l'emballage; buffer_line est le nombre de lignes, demi-hauteur par défaut (enveloppage de demi-cadre). enable_rtsp/rtmp activent l'aperçu; la rotation accepte 0/90/180/270.

### vidéo.0 / vidéo.1 {#video0--video1}

buffer_size est la taille de tampon de sortie (recommandé w*h/2), buffer_count son nombre. enable_refer_buffer_share partage des cadres de référence/reconstruction. stream_type/video_type identifie le nom/type de flux vers l'interface web. max_width/max_height attribue le tampon principal; dimensions de la largeur/hauteur. rc_mode/rc_quality set bitrate control and quality; src_frame_rate_den/num sont des dénominateurs/numérateurs de taux d'entrée, sortie dst_frame_rate_den/num. mi/max/min_rate se réfèrent à Rockit. output_data_type est un encodage vidéo, smart est un encodage intelligent, pas smartp; h264_profile est le profil H.264. gop est l'intervalle I-frame; smartp_viridrlen la longueur virtuelle I-frame; gop_mode mode GOP. stream_smooth est actuellement inutilisé. Les paramètres de codage avancés ci-dessous sont ajoutés au besoin : voir la vidéo Rockit/MPP.1 input_buffer_count est spécifique à RV1106 et prend en charge un tampon en mode wrap.

### ivs / video.jpeg {#ivs--videojpeg}

strear/weightp: voir Rockit. md détecte le mouvement, od occlusion; md_sensibility accepte 1/2/3. La largeur/hauteur du JPEG est inefficace en mode enveloppe; jpeg_buffer_size=1048576 est marqué 1024KB. jpeg_qfactor est de qualité, enable_cycle_snapshot capture périodique et snapshot_interval_ms son intervalle en millisecondes.

### FAI {#isp}

scénario: normal/douane1. init_from_ini remplace l'initialisation IQ par ini. normal_scene/custom1_scene correspondent à la première/seconde scène IQ sub_scene. La numérotation IR-cut GPIO est N=X*32+Y*8+Z: X=gpioX, Y=0/1/2/... pour RK_PA/B/C/..., Z=RK_PYZ; ouvert GPIO71=gpio2 RK_PA7, fermé GPIO70=gpio2 RK_PA6.

### ISP.0.ajustement / exposition {#isp0adjustment--exposure}

contraste, luminosité, saturation, netteté, fps et teinte contraste moyen, luminosité, saturation, netteté, vitesse de l'image et teinte. exposure_mode/gain_mode sont des modes d'exposition/gain; exposure_time/exposure_gain sont des temps/gain d'exposition.

### ISP.0.night_to_day {#isp0night_to_day}

night_to_day sélectionne le mode jour/nuit. Actuellement inutilisé: sensibilité night_to_day_filter_level, temps de filtre night_to_day_filter_time, dawn_time/dusk_time aube/dusk, état de déclenchement ircut_filter_action, suppression over_exposure_suppress et over_exposure_suppress_type son mode, brightness_adjustment_mode et distance_level. fill_light_mode: infrarouge IR ou LED; light_brightness est une luminosité de lumière de remplissage.

### ISP.0.blc / white_blance {#isp0blc--white_blance}

La compensation/résistance du rétroéclairage de contrôle blc_region/blc_strength. wdr/wdr_level est un mode/résistance dynamique moyen à large portée et est inutilisée; hdr/hdr_level est un mode/résistance dynamique moyen à haute portée. hlc/hlc_level supprime les points forts; dark_boost_level améliore les zones sombres. position_x/y et blc_region_width/haute définition des coordonnées et des dimensions de la région rétroéclairage. white_blance_style sélectionne la balance blanche; white_blance_red/vert/bleu sont ses composants R/G/B.

### ISP.0.enhancement / video_adjustment / auto_focus {#isp0enhancement--video_adjustment--auto_focus}

noise_reduce_mode et denoise_level choisissent la réduction/le niveau de bruit; spatial/temporal_denoise_level ses niveaux spatiaux/temporaux. dehaze/dehaze_level supprimer l'haz. dis (stabilisation numérique) et image_rotation sont inutilisés. gray_scale_mode est une plage de gris; distortion_correction corrige la distorsion; ldch_level est une correction de distorsion latérale. Miroirs/dépliants image_flip; scene_mode est intérieur/extérieur; power_line_frequency_mode définit la fréquence du réseau vidéo. af_mode est le mode autofocus; zoom_level élargissement/réduction; niveau de focalisation focus_level.

### stockage / stockage.0 {#storage--storage0}

mount_path est l'emplacement de stockage. Sous free_size_del_min, la suppression automatique démarre; au-dessus de free_size_del_max, elle s'arrête (MB). num_limit_enable limite le nombre de fichiers avec priorité sur les limites de l'espace libre. stockage.0 active les enregistrements qui circulent; répertoire folder_name; file_format mp4/flv/ts; file_duration secondes; video_quota inutilisés; nombre de fichiers maximum file_max_num.

### user.0 / osd {#user0--osd}

user_name/mot de passe sont nom d'utilisateur/mot de passe; user_level: administrateur0/opérateur1/utilisateur2. enable_osd permet la transparence/blinking de l'attribut OSD. est inutilisé. font_size, font_color_mode, font_color, alignement, limite et font_path police de contrôle taille/mode couleur/couleur/alignement/fichier border/font. normalized_screen_width/hauteur sont des dimensions normalisées web. osd.N type: channelName, dateTime, caractère, privacyMask ou image. activé permet la région; position_x/a emplacement de réglage; display_text est texte. date_style est le format de la date, time_style 24/12h, display_week_enabled affiche le jour de semaine; image_path localise l'image.

### event.regional_invasion / roi.0 / tuya {#eventregional_invasion--roi0--tuya}

active permet des événements d'intrusion; proportion est seuil de surface1–100, sensibilité sensitivity_level1–100, time_threshold secondes. ROI stream_type identifie stream, id region ID, nom personnalisé, amélioration de la qualité quality_level. Tuya active le cloud; use_ini_key choisit le triplet de la reconnaissance de périphérique à partir d'ini.

### A. Avs {#avs}

format:0 nv12/1 fbc; nombre de caméras sensor_num; dimensions source_width/hauteur par caméra; dimensions de points avs_width/hauteur. avs_mode:0 mélangé,1 verticale non mélangée,2 horizontale non mélangée,3 2×2 non mélangé. synchronisation nécessite des numéros de séquence d'images synchronisés. CN param_source:0 CALIB/1 LUT/2 XML-to-LUT; EN dit plutôt0 LUT/1 CALIB – conflit source non résolu. calib_file_path est PTO, mesh_alpha_path généré mesh, middle_lut_path intermédiaire LUT. projection_mode:0 équidistant cylindrique/1 rectiligne/2 cylindrique/3 cubique. center_x/y sont des centres de projection de sortie, généralement des centres d'images. fov_x/y champ de vision; ori_rotation_* rotation initiale; rotation_* rotation de sortie.

### network.ntp / affichage {#networkntp--display}

NTP activate permet la synchronisation du temps réseau; refresh_time_s secondes; ntp_server adresse serveur. afficher dev_id/layer_id identifier device/layer; largeur/hauteur dimensions; fps frame rate; intf_type type de périphérique; play_chn_id canal de lecture; play_chn_priority superpose prioritairement un canal moins prioritaire.

Autre source-code préoccupante: rk_isp_get_hue(int cam_id, int *value) utilise sock_read(fd, valeur, taillede(valeur)), en lisant la taille du pointeur. Il n'a pas été modifié en taille de(*valeur); vérifier le protocole et l'architecture cible. Les commentaires de code-tree identifient les modules audio/event/ISP/log/network/OSD/parameter/RTMP/RTSP/socket/storage/system/Tuya, les fonctions d'utilité générale, les fichiers de police, les algorithmes de reconnaissance emballés, les variantes de chaîne d'outils et les licences. rkipc.ini contient des paramètres, RkLunch.sh initialise, RkLunch-stop.sh désinitialise, et vidéo contient la logique d'affaires vidéo.

{% endraw %}
