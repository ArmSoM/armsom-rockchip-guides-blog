---
title: Rockchip RKIPC:製品データフロー、アプリケーション開発、完全なAPIおよびiniパラメーター
description: Rockchip RKIPC:製品データフロー、アプリケーション開発、完全なAPIとiniパラメーター — V1.7.5
excerpt: Rockchip RKIPC:製品データフロー、アプリケーション開発、完全なAPIおよびiniパラメーター
translation_key: 173-rockchip-linux-rkipc
slug: 173-rockchip-linux-rkipc
lang: ja
date: '2026-10-24'
category: linux
author: ArmSoM 編集部 · Rockchip 資料に基づく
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

# Rockchip RKIPC:製品データフロー、アプリケーション開発、完全なAPIおよびiniパラメーター

プラットホームの参照:CN/EN V1.7.5、RK-KF-YF-937。 本ドキュメントでは、RKIPCアプリケーション開発について説明しています。 ソーススコープ: RV1126/RV1109 Linux4.19; RK3588 Linux5.10/6.1; RV1103/RV1106/RV1103B Linux5.10; RK3576/RV1126B Linux6.1。 実際のArmSoM SoC、BSP、カメラ/ISP、メディアライブラリを検証します。ハードウェアの検証やユニバーサルボードサポートのクレームはありません。 中国語は中国語の数字を使用しています。EN/RU/DEは英語の数字を使用します。

ソースの曖昧性: rkmedia/rockit製品列のメディアライブラリ依存性がスワップ表示されます。 rk_event_ri_set_position_yはXとして記述されています。 frame_rate/frame_rate_in入力/出力説明は検証を必要とします; MAX_SCENARIO_NUM=2は、記述として保持され、シナリオ2を使用しません。 CN audo_gain_enabledはEN auto_gain_enabledと異なり、すべてのコードはCNの保留中のBSP検証に従います。 元の識別子 deivce_name/is_presistent_text/muliti は変更されません。 パスワード=YWRtaW4= は Base64 で、安全な暗号化ではありません。 クラウドキーはソースの例だけです。プロダクションの認証情報を交換し、保護します。 リセット、アップグレード、メディアの変更はサービスを停止する場合があります。実行されていない場合。

[ArmSoM Docs](https://docs.armsom.org/)

## 1. . フレームワーク全体 {#1-overall-framework}

![総合的ソースアーキテクチャ](/docs/rockchip-linux-rkipc/assets/en-p007-figure-01.webp)

## 2. . 製品の種類 {#2-types-of-product}

| ソースディレクトリ | 外部の依存関係 | 機能性 |
| --- | --- | --- |
| rv1103_ipc | 岩石, rkaiq | RV1103/RV1103Bプラットフォーム用のIPC製品、Webおよびrtsp / rtmpプレビュー、動的パラメータ変更、およびラッピングはデフォルトで有効です。 |
| rv1106_ipc | 岩石, rkaiq | RV1106/RV1103Bプラットフォーム用のIPC製品、Webおよびrtsp / rtmpプレビュー、無効なパッケージで動的パラメータ変更をサポートします。 |
| rv1106_battery_ipc_client | 岩石, rkaiq | RV1103/RV1106プラットフォーム用のバッテリー駆動製品、Webおよびrtsp / rtmpプレビュー、動的パラメータ変更をサポートし、クイックデュアルプロセス起動のクライアントとして機能します。 |
| rv1106_battery_ipc_tuya | 岩石, rkaiq | RV1103/RV1106プラットフォーム用のバッテリー駆動製品で、Tuyaモバイルアプリによるプレビューをサポートし、スリープ&スリープ機能付き。 |
| rv1106_dual_ipc | 岩石, rkaiq | RV1103/RV1106/RV1103Bのプラットホームのためのプロダクトをステッチする双眼カメラは、Webおよびrtsp/rtmpの下検分、動的変数変更を支えます。 |
| rv1106_aiisp | 岩石, rkaiq | のispに基づいて、RV1103/RV1106/RV1103Bプラットフォーム用のIPC製品、Webおよびrtsp / rtmpプレビュー、動的パラメータ変更をサポートしています。 |
| rk3588_ipc | 岩石, rkaiq | RK3588プラットフォーム用のシングルカメラIPC製品、Webおよびrtsp / rtmpプレビュー、動的パラメータ変更をサポートしています。 |
| rk3588_muliti_ipc | 岩石, rkaiq | RK3588プラットフォーム用のマルチカメラIPC製品、Webおよびrtsp / rtmpプレビュー、動的パラメータ変更をサポートしています。 |
| rv1126_ipc_rkmedia | 岩石, rkaiq | rkmediaに基づくRV1126/RV1109プラットフォーム用のIPC製品、Webおよびrtsp / rtmpプレビュー、動的パラメータ変更をサポートしています。 |
| rv1126_ipc_rockit | 簡単なメディア、rkaiq | ロケットに基づいて、RV1126/RV1109プラットフォーム用のIPC製品、Webおよびrtsp / rtmpプレビュー、動的パラメータ変更をサポートしています。 |
| rv1126_battery_ipc | 岩石, rkaiq | RV1126/RV1109プラットフォーム用のバッテリー駆動製品で、Tuyaモバイルアプリによるプレビューをサポートし、スリープ&スリープ機能付き。 |
| rv1126_dual_ipc | 岩石, rkaiq | RV1126/RV1109プラットフォーム用の双眼鏡ステッチ製品、Webおよびrtsp / rtmpプレビュー、動的パラメータ変更をサポートしています。 |
| rv1126_snapshot | 簡単なメディア、rkaiq | RV1126/RV1109プラットフォーム用のスナップショット型製品、オフラインフレーム、ローカルイメージ/ビデオキャプチャ、画面表示をサポートしています。 |
| rv1126_aiisp | 岩石, rkaiq | Aiispに基づいて、RV1126/RV1109プラットフォーム用のIPC製品、Webおよびrtsp / rtmpプレビュー、動的パラメータ変更をサポートしています。 |
| rk3576_ipc | 岩石, rkaiq | RK3576プラットフォーム用のシングルカメラIPC製品、Webおよびrtsp / rtmpプレビュー、動的パラメータ変更をサポートしています。 |
| rk3576_muliti_ipc | 岩石, rkaiq | RK3576プラットフォーム用のマルチカメラIPC製品、Webおよびrtsp / rtmpプレビュー、動的パラメータ変更をサポートしています。 |

| ソースディレクトリ | 外部の依存関係 | 機能性 |
| --- | --- | --- |
| rk3576_dv | 岩石, rkaiq | RK3576プラットフォームでスポーツDV製品の場合、ローカルの撮影/録画、デコード再生、画面表示をサポートしています。 |
| rv1126b_ipc | 岩石, rkaiq | RV1126Bプラットフォーム用のシングルカメラIPC製品、Webおよびrtsp / rtmpプレビュー、動的パラメータ変更をサポートしています。 |
| rv1126b_dual_ipc | 岩石, rkaiq | RV1126Bプラットフォーム用のマルチカメラIPC製品、Webおよびrtsp / rtmpプレビュー、動的パラメータ変更をサポートしています。 |
| rv1126b_dv | 岩石, rkaiq | RV1126BプラットフォームでスポーツDV製品の場合、ローカルの撮影/録画、デコード再生、画面表示をサポートしています。 |

### 2.1 RV1103 パソコン {#21-rv1103-ipc}

![2.1 RV1103 IPC — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-1.webp)

### 2.2 RV1106 IPC {#22-rv1106-ipc}

![2.2 RV1106 IPC — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-2.webp)

### 2.3 RV1106電池IPCの顧客 {#23-rv1106-battery-ipc-client}

![2.3 RV1106電池IPCの顧客 — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-3.webp)

### 2.4 RV1106電池IPC Tuya {#24-rv1106-battery-ipc-tuya}

![2.4 RV1106バッテリーIPC Tuya — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-4.webp)

### 2.5 RV1106の二重IPC {#25-rv1106-dual-ipc}

![2.5 RV1106デュアルIPC — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-5.webp)

### 2.6 RV1106 AIISP {#26-rv1106-aiisp}

![2.6 RV1106 AIISP — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-6.webp)

### 2.7 RK3588 IPC {#27-rk3588-ipc}

![2.7 RK3588 IPC — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-7.webp)

### 2.8 RK3588マルチIPC {#28-rk3588-multi-ipc}

![2.8 RK3588マルチIPC — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-8.webp)

### 2.9 RV1126 IPC Rkmedia {#29-rv1126-ipc-rkmedia}

![2.9 RV1126 IPC Rkmedia — ソース・データフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-9.webp)

### 2.10 RV1126 IPCのRockit {#210-rv1126-ipc-rockit}

![2.10 RV1126 IPC Rockit — ソース・データフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-10.webp)

### 2.11 RV1126電池IPC {#211-rv1126-battery-ipc}

![2.11 RV1126電池IPC — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-11.webp)

### 2.12 RV1126の二重IPC {#212-rv1126-dual-ipc}

![2.12 RV1126 デュアルIPC — ソース・データフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-12.webp)

### 2.13 RV1126のスナップショット {#213-rv1126-snapshot}

![2.13 RV1126スナップショット — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-13.webp)

### 2.14 RV1126 AIISP {#214-rv1126-aiisp}

![2.14 RV1126 AIISP — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-14.webp)

### 2.15 RK3576 IPC {#215-rk3576-ipc}

![2.15 RK3576 IPC — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-15.webp)

### 2.16 RK3576の多IPC {#216-rk3576-multi-ipc}

![2.16 RK3576マルチIPC — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-16.webp)

### 2.17 RK3576 DVの {#217-rk3576-dv}

![2.17 RK3576 DV — ソース・データフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-17.webp)

### 2.18 RV1126B IPC {#218-rv1126b-ipc}

![2.18 RV1126B IPC — ソースデータフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-18.webp)

isp.0.enhancement: distortion_correction=FEC がデフォルトで「FEC close」で、異なるデータフローに従います。

### 2.19 RV1126Bの二重IPC {#219-rv1126b-dual-ipc}

![2.19 RV1126B デュアルIPC — ソース・データフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-19.webp)

### 2.20 RV1126B DVの {#220-rv1126b-dv}

![2.20 RV1126B DV — ソース・データフロー](/docs/rockchip-linux-rkipc/assets/en-flow-2-20.webp)

## 3. . コード構造 {#3-code-structure}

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

## 4. . 開発ルール {#4-development-rules}

0. 純粋なCコードの実装。

1. モジュラー設計:主要な機能簡潔に保って下さい、さまざまなモジュールの入口そしてdeinit機能を呼ぶ。 モジュールは、独自の機能を管理するとともに、登録済みのコールバック関数で異なる部分が実装されます。

2. パラメータを管理するために、iniparser を使う: 複雑なパッケージを避けてください。モジュールは、ini ファイル内のパラメーターを読み書きする方法を決定します。

3. common/log.h を使用してログを出力します。

4. 再利用可能な最大化: 可能な限り、共通ディレクトリに再使用可能なコードを配置します。 プラットフォームの差やビジネスロジックが再利用可能な場合、各srcディレクトリには、プラットフォーム固有のマクロチェックを回避するために独自のコピーが必要です。

5. ソースコードのコンパイルを優先: ソースコードコンパイル、静的ライブラリ、そして最後に動的ライブラリを使用する。

## 5. .. 新規パラメータ開発プロセス {#5-new-parameter-development-process}

ウェブフロントエンド→Webバックエンド→RKIPC→低レベルモジュール→パラメータ保存 ヒューアを例にまとめて、フロントエンドは基本的に実装され、修正する必要はありません。 ウェブバックエンドのapp/ipcweb-backend/src/image_api.cppでは、「iHue」のようなJSON文字列が50個届きます。 次に、app/ipcweb-backend/src/socket_client で既存の関数を rKIPC にリモートコールできるようにします。 RKIPCでは、対応する機能は、設定を適用するには、app/rkipc/src/server でパッケージ化され、保存する必要があります。 ペア(get/set)で関数を追加することをお勧めします。 RKIPCは主に外部呼び出しや初期化のために関数をパッケージ化するために使われます。 以下にいくつかの例があります。

### 5.1 フィールドを ini ファイルに追加する {#51-adding-the-hue-field-to-the-ini-file}

```text
[isp.0.adjustment]
hue = 50
```

### 5.2 ISPモジュールにセット/get機能を追加 {#52-adding-setget-function-to-isp-module}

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

### 5.3 サーバー モジュールのパッケージのソケット機能 {#53-package-socket-functions-in-the-server-module}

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

### 5.4 Webバックエンドに関連した判断を追加する {#54-add-related-judgments-to-the-web-back-end}

ipcweb-backendは主にWebフロントエンドからのデータ受信を判断し、データの取得/設定を行い、変更は次の通りです。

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

### 5.5 関連するJudgmentsをWebフロントエンドに追加する {#55-add-related-judgments-to-the-web-front-end}

html と ts ファイルを Web のフロントエンドに変更し、オプションのレイアウトと get/set を追加します。 は、app/ipcweb-ng/src/app/config/shared/isp の html と ts を参照できます。メインコンテンツは以下の通りです。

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

## 6. .. モジュールAPIの紹介 {#6-module-api-introduction}

### 6.1 ネットワーク モジュール {#61-network-module}

| 関数名 | 機能性 |
| --- | --- |
| rk_network_init | ネットワークモジュールの初期化 |
| rk_network_deinit | ネットワークモジュールの決定 |
| rk_network_ipv4_set | IPv4 の設定 |
| rk_network_ipv4_get | IPv4 設定の取得 |
| rk_network_dns_get | 現在の有線ネットワークDNSを取得する |
| rk_network_dns_set | 現在の有線ネットワーク DNS の設定 |
| rk_network_get_mac | デバイスMACアドレスを取得する |
| rk_network_set_mac | デバイス MACアドレスの設定 |

| 関数名 | 機能性 |
| --- | --- |
| rk_network_nicspeed_get | NIC速度を取得する |
| rk_network_nicspeed_set | NIC速度の設定 |
| rk_network_nicspeed_support_get | 対応するNIC速度を取得する |
| rk_ethernet_power_set | オン/オフのイーサネットを回して下さい |
| rk_nic_state_get | 現在のNIC状態を取得する |
| rk_wifi_power_get | 現在のWi-Fi状態を取得する |
| rk_wifi_power_set | オン/オフ Wi-Fi |
| rk_wifi_scan_wifi | すぐにWi-Fiをスキャン |
| rk_wifi_get_list | Wi-Fiネットワークリストを入手 |
| rk_wifi_connect_with_ssid | SSID で Wi-Fi ネットワークに接続する |
| rk_wifi_forget_with_ssid | SSID で Wi-Fi ネットワークを強制的に取得 |

### 6.2 包まれたモジュール {#62-packaged-module}

| 関数名 | 機能性 |
| --- | --- |
| rkmuxer_init | ユーザモジュールの初期化 |
| rkmuxer_deinit | 仮想モジュールの脱硝 |
| rkmuxer_write_video_frame | ビデオフレームを書く |
| rkmuxer_write_audio_frame | オーディオフレームを書く |

### 6.3 ストレージ モジュール {#63-storage-module}

| 関数名 | 機能性 |
| --- | --- |
| rk_storage_init | ストレージモジュールの初期化 |
| rk_storage_deinit | ストレージモジュールの初期化 |
| rk_storage_write_video_frame | ビデオフレームを書く |
| rk_storage_write_audio_frame | オーディオフレームを書く |
| rk_storage_record_start | 録音開始 |
| rk_storage_record_stop | 録画を停止する |
| rk_storage_record_status_get | 録画ステータスの取得 |

### 6.4 OSDモジュール {#64-osd-module}

rkmediaとrockitライブラリ間のOSD実装の違いにより、OSDモジュールのビジネスロジックを抽象化し、ビデオモジュールからデカップリングすることでコールバック登録アプローチが使用されます。 関連する関数を登録することで、一貫した上レベルのロジックを維持しながら、異なる実装を使用することができます。

| 関数名 | 機能性 |
| --- | --- |
| rk_osd_cover_create_callback_register | カバーを作成するコールバックを登録する |
| rk_osd_cover_destroy_callback_register | カバーを破壊するためのコールバックを登録する |
| rk_osd_bmp_create_callback_register | BMPを作成するためにコールバックを登録する |
| rk_osd_bmp_destroy_callback_register | BMPを破壊するためのコールバックを登録する |
| rk_osd_bmp_change_callback_register | BMPの変更のためのコールバックを登録する |
| rk_osd_init | OSDモジュールの初期化 |
| rk_osd_deinit | OSDモジュールの初期化 |
| rk_osd_restart | OSDモジュールの再起動 |
| fill_image | 画像を埋める |
| fill_text | テキストイメージを生成し、埋めます |
| generate_date_time | ワイドな文字タイムスタンプを生成 |
| rk_osd_get_font_size | フォントサイズの取得 |
| rk_osd_set_font_size | フォントサイズの設定 |
| rk_osd_get_font_color | フォントカラーの取得 |
| rk_osd_set_font_color | フォントカラーの設定 |
| rk_osd_get_font_path | フォントファイルパスを取得する |
| rk_osd_set_font_path | フォントファイルパスを設定する |
| rk_osd_get_enabled | ステートを有効にします |
| rk_osd_set_enabled | セットは州を可能にします |
| rk_osd_get_position_x | X ポジションの取得 |
| rk_osd_set_position_x | X の位置をセット |
| rk_osd_get_position_y | Y ポジションの取得 |
| rk_osd_set_position_y | Y の位置を置いて下さい |
| rk_osd_get_height | 身長をゲット |
| rk_osd_set_height | 設定高さ |
| rk_osd_get_width | の幅を手に入れよう |
| rk_osd_set_width | 設定幅 |
| rk_osd_get_display_text | テキストを表示 |

| 関数名 | 機能性 |
| --- | --- |
| rk_osd_set_display_text | 表示テキストを設定する |
| rk_osd_get_image_path | 画像をファイルパスで取得 |
| rk_osd_set_image_path | 画像ファイルパスの設定 |

### 6.5 システム モジュール {#65-system-module}

現在、初期のINIファイルでは/usr/share/rkipc.iniはデフォルトで設定されています。 /userdata に rkipc.ini がない場合、起動スクリプトはコピーします。 工場出荷時リセット時に /usr/share/rkipc.ini は /userdata/rkipc.ini にコピーされます。

| 関数名 | 機能性 |
| --- | --- |
| rk_system_init | システムモジュールを初期化 |
| rk_system_deinit | システムモジュールの脱硝 |
| rk_system_reboot | 再起動 |
| rk_system_factory_reset | 工場出荷時リセット |
| rk_system_export_log | ログをエクスポート |
| rk_system_export_db | 設定ファイルをエクスポートする |
| rk_system_import_db | 設定ファイルをインポートする |
| rk_system_upgrade | システムアップグレード |
| rk_system_get_user_num | ユーザ数を取得する |
| rk_system_set_user_num | ユーザ数の設定 |
| rk_system_get_user_level | ユーザー権限レベルの取得 |
| rk_system_set_user_level | ユーザー権限レベルを設定する |
| rk_system_get_user_name | ユーザー名をゲット |
| rk_system_set_user_name | ユーザー名を設定する |
| rk_system_get_password | パスワードの取得(暗号化) |
| rk_system_set_password | パスワードの設定(暗号化) |
| rk_system_add_user | ユーザを追加 |
| rk_system_del_user | ユーザ削除 |

### 6.6 イベント モジュール {#66-event-module}

rv1126_ipc_rkmedia 専用バージョンで対応しています。

| 関数名 | 機能性 |
| --- | --- |
| rk_event_init | イベントモジュールの初期化 |
| rk_event_deinit | イベントモジュールの決定 |
| rk_event_ri_get_enabled | 地域侵入を把握し、ステータスを有効化 |
| rk_event_ri_set_enabled | 地域侵入をセットすることでステータスが有効 |
| rk_event_ri_get_position_x | 地域侵入X座標を取得する |
| rk_event_ri_set_position_x | 設定領域の侵入X座標 |
| rk_event_ri_get_position_y | 地域侵入を得られる Y座標 |
| rk_event_ri_set_position_y | 設定領域の侵入 Y座標 |
| rk_event_ri_get_width | 地域侵入幅を取得する |
| rk_event_ri_set_width | 設定領域侵入幅 |
| rk_event_ri_get_height | 地域侵入高さを取得する |
| rk_event_ri_set_height | 設定領域の侵入高さ |
| rk_event_ri_get_proportion | 地域侵入の比率を得る |
| rk_event_ri_set_proportion | 設定領域の侵入の比率 |
| rk_event_ri_get_sensitivity_level | 地域侵入感度レベルを取得する |
| rk_event_ri_set_sensitivity_level | 設定領域の侵入感度レベル |
| rk_event_ri_get_time_threshold | 地域侵入時間閾値を取得する |
| rk_event_ri_set_time_threshold | 設定領域の侵入時間閾値 |

### 6.7 RTMPのストリーミング モジュール {#67-rtmp-streaming-module}

| 関数名 | 機能性 |
| --- | --- |
| rk_rtmp_init | RTMPモジュールの初期化 |
| rk_rtmp_deinit | RTMPモジュールの脱硝 |
| rk_rtmp_write_video_frame | ビデオフレームを書く |
| rk_rtmp_write_audio_frame | オーディオフレームを書く |

### 6.8 RTSPのストリーミング モジュール {#68-rtsp-streaming-module}

| 関数名 | 機能性 |
| --- | --- |
| create_rtsp_demo | ハンドルを作成する |
| rtsp_new_session | URL に基づくセッションの作成 |
| rtsp_set_video | ビデオストリームフォーマットを設定する |
| rtsp_set_audio | オーディオストリームフォーマットの設定 |
| rtsp_sync_video_ts | ビデオタイムスタンプの同期 |
| rtsp_sync_audio_ts | オーディオタイムスタンプの同期 |
| rtsp_del_session | セッションを削除 |
| rtsp_del_demo | ハンドルの削除 |
| rtsp_tx_video | ビデオフレームを送信 |
| rtsp_tx_audio | オーディオフレームを送信します |
| rtsp_do_event | 業務の遂行 |

### 6.9 ISPモジュール {#69-isp-module}

| 関数名 | 機能性 |
| --- | --- |
| rk_isp_init | 単一カメラを初期化 |
| rk_isp_deinit | 単一カメラを脱着 |
| rk_isp_group_init | 多カメラを初期化 |
| rk_isp_group_deinit | 多カメラを脱硝 |
| rk_isp_set_frame_rate | フレーム率の設定 |
| rk_isp_get_contrast | コントラストをゲット |
| rk_isp_set_contrast | セットの対照 |
| rk_isp_get_brightness | 明るさを得る |
| rk_isp_set_brightness | 明るさの設定 |
| rk_isp_get_saturation | 飽和を得る |
| rk_isp_set_saturation | 飽和セット |
| rk_isp_get_sharpness | シャープネスをゲット |
| rk_isp_set_sharpness | シャープネスの設定 |
| rk_isp_get_hue | ゲットー |
| rk_isp_set_hue | 設定hue |
| rk_isp_get_exposure_mode | 露出モードの取得 |
| rk_isp_set_exposure_mode | 露出モードを設定する |
| rk_isp_get_gain_mode | ゲインモードの取得 |
| rk_isp_set_gain_mode | ゲインモードを設定する |
| rk_isp_get_exposure_time | 露出時間を取得する |
| rk_isp_set_exposure_time | 露出時間の設定 |
| rk_isp_get_exposure_gain | 暴露利益を得る |
| rk_isp_set_exposure_gain | 露出の利益を置いて下さい |
| rk_isp_get_hdr | HDRモードの取得 |
| rk_isp_set_hdr | HDRモードを設定する |
| rk_isp_get_blc_region | バックライトモードの取得 |

| 関数名 | 機能性 |
| --- | --- |
| rk_isp_set_blc_region | バックライトモードを設定する |
| rk_isp_get_hlc | ハイライト抑制モードをゲット |
| rk_isp_set_hlc | ハイライト抑制モードを設定する |
| rk_isp_get_hdr_level | HDR レベルを取得する |
| rk_isp_set_hdr_level | HDR レベルを設定する |
| rk_isp_get_blc_strength | バックライトの強度を得る |
| rk_isp_set_blc_strength | バックライトの強さを置いて下さい |
| rk_isp_get_hlc_level | ハイライト抑制レベルをゲット |
| rk_isp_set_hlc_level | ハイライト抑制レベルの設定 |
| rk_isp_get_dark_boost_level | ダークエリアの拡張レベルを取得する |
| rk_isp_set_dark_boost_level | 暗い区域の強化のレベルを置いて下さい |
| rk_isp_get_white_blance_style | 白色バランスモードの取得 |
| rk_isp_set_white_blance_style | 白いバランス モードを置いて下さい |
| rk_isp_get_white_blance_red | 取得ホワイトバランスRゲイン |
| rk_isp_set_white_blance_red | 白色バランスRゲインの設定 |
| rk_isp_get_white_blance_green | 白色バランスGゲインをゲット |
| rk_isp_set_white_blance_green | 白色バランスGゲインの設定 |
| rk_isp_get_white_blance_blue | 取得ホワイトバランスBゲイン |
| rk_isp_set_white_blance_blue | ホワイトバランスBゲインの設定 |
| rk_isp_get_noise_reduce_mode | 騒音低減モードをゲット |
| rk_isp_set_noise_reduce_mode | ノイズリダクションモードの設定 |
| rk_isp_get_dehaze | モードを解凍する |
| rk_isp_set_dehaze | モードを絞り込む |
| rk_isp_get_gray_scale_mode | グレースケール範囲の取得 |
| rk_isp_set_gray_scale_mode | グレースケール範囲の設定 |
| rk_isp_get_distortion_correction | 歪み補正モードの取得 |
| rk_isp_set_distortion_correction | 歪み補正モードの設定 |
| rk_isp_get_spatial_denoise_level | 空間的な偏向レベルを取得する |

| 関数名 | 機能性 |
| --- | --- |
| rk_isp_set_spatial_denoise_level | 空間の偏向レベルを設定する |
| rk_isp_get_temporal_denoise_level | 一時的な偏向レベルを取得する |
| rk_isp_set_temporal_denoise_level | 一時的な偏向レベルを設定する |
| rk_isp_get_dehaze_level | 解凍レベルをゲット |
| rk_isp_set_dehaze_level | 絞りレベルの設定 |
| rk_isp_get_ldch_level | LDCHレベルを取得する |
| rk_isp_set_ldch_level | LDCHレベルを設定する |
| rk_isp_get_power_line_frequency_mode | パワーライン周波数モードを取得する |
| rk_isp_set_power_line_frequency_mode | 電源線の頻度モードを置いて下さい |
| rk_isp_get_image_flip | 画像フリップを取得する |
| rk_isp_set_image_flip | 設定イメージフリップ |
| rk_isp_get_af_mode | 自動フォーカスモードの取得 |
| rk_isp_set_af_mode | 自動焦点モードを設定する |
| rk_isp_get_zoom_level | ズームレベルを取得する |
| rk_isp_set_zoom_level | ズームレベルを設定する |
| rk_isp_af_zoom_in | ズームイン |
| rk_isp_af_zoom_out | ズームアウト |
| rk_isp_af_focus_in | 焦点を合わせて下さい |
| rk_isp_af_focus_out | フォーカスアウト |

### 6.10 可聴周波モジュール {#610-audio-module}

| 関数名 | 機能性 |
| --- | --- |
| rkipc_audio_init | オーディオモジュールの初期化 |
| rkipc_audio_deinit | オーディオモジュールの脱硝 |
| rk_audio_restart | オーディオモジュールの再起動 |
| rk_audio_get_bit_rate | ビットレートの取得 |
| rk_audio_set_bit_rate | ビットレートの設定 |
| rk_audio_get_sample_rate | サンプルレートを入手 |
| rk_audio_set_sample_rate | サンプルレートの設定 |
| rk_audio_get_volume | ボリュームをゲット |
| rk_audio_set_volume | 設定ボリューム |
| rk_audio_get_enable_vqe | 音声3Aアルゴリズムでステータスを有効化 |
| rk_audio_set_enable_vqe | 音声3Aアルゴリズムを設定することで、ステータスが有効 |
| rk_audio_get_encode_type | エンコーディングタイプを取得する |
| rk_audio_set_encode_type | 設定エンコーディングタイプ |

### 6.11ビデオ モジュール {#611-video-module}

| 関数名 | 機能性 |
| --- | --- |
| rk_video_init | ビデオ モジュールを初期化 |
| rk_video_deinit | ビデオモジュールの脱硝 |
| rk_video_restart | ビデオ モジュールを再起動する |
| rk_video_get_gop | Iフレーム間隔を取得する |
| rk_video_set_gop | Iフレーム間隔の設定 |
| rk_video_get_max_rate | ビットレートの最大値を取得する |
| rk_video_set_max_rate | ビットレートの最大値を設定する |
| rk_video_get_RC_mode | レート制御モードの取得 |
| rk_video_set_RC_mode | 設定速度制御モード |
| rk_video_get_output_data_type | エンコーディングタイプを取得する |
| rk_video_set_output_data_type | 設定エンコーディングタイプ |
| rk_video_get_rc_quality | レート制御品質をゲット |
| rk_video_set_rc_quality | 一定率制御の質 |
| rk_video_get_smart | スマートなエンコーディングステータスを取得する |
| rk_video_set_smart | スマートエンコーディングステータスの設定 |
| rk_video_get_gop_mode | GOPモードの取得 |
| rk_video_set_gop_mode | GOPモードを設定する |
| rk_video_get_stream_type | ストリーム名を取得する |
| rk_video_set_stream_type | ストリーム名を設定する |
| rk_video_get_h264_profile | H.264プロファイルを入手 |
| rk_video_set_h264_profile | H.264 プロファイルを設定する |
| rk_video_get_resolution | 解像度を入手 |
| rk_video_set_resolution | 解像度の設定 |
| rk_video_get_frame_rate | 入力フレーム率の取得 |
| rk_video_set_frame_rate | 入力フレーム率の設定 |
| rk_video_get_frame_rate_in | 出力フレーム率の取得 |

| 関数名 | 機能性 |
| --- | --- |
| rk_video_set_frame_rate_in | 出力フレーム率の設定 |
| rk_video_get_rotation | 回転角度をゲット |
| rk_video_set_rotation | 回転角度の設定 |
| rk_video_get_smartp_viridrlen | smartPのバーチャルIフレームの長さを得て下さい |
| rk_video_set_smartp_viridrlen | smartPのバーチャルIフレームの長さを置きます |

#### 6.11.1 IVSモジュール {#6111-ivs-module}

| 関数名 | 機能性 |
| --- | --- |
| rk_video_get_md_switch | モーション検出スイッチの状態をゲット |
| rk_video_set_md_switch | モーション検出スイッチの状態を設定する |
| rk_video_get_md_sensebility | モーション検出の感度を得る |
| rk_video_set_md_sensebility | モーション検出の感度を設定 |
| rk_video_get_od_switch | プライバシーマスクスイッチの状態を取得する |
| rk_video_set_od_switch | プライバシーマスクのスイッチの状態を設定する |

#### 6.11.2 JPEG モジュール {#6112-jpeg-module}

| 関数名 | 機能性 |
| --- | --- |
| rk_video_get_enable_cycle_snapshot | タイム スナップショット スイッチの状態を取得する |
| rk_video_set_enable_cycle_snapshot | タイムタイムされたスナップショットスイッチの状態を設定する |
| rk_video_get_image_quality | 映像の質を得られる |
| rk_video_set_image_quality | 映像の質を置いて下さい |
| rk_video_get_snapshot_interval_ms | スナップショット間隔をゲット |
| rk_video_set_snapshot_interval_ms | スナップショット間隔の設定 |
| rk_video_get_jpeg_resolution | JPEG解像度の取得 |
| rk_video_set_jpeg_resolution | JPEG解像度の設定 |
| rk_take_photo | 写真のキャプチャ |

### 6.12 変数管理モジュール {#612-parameter-management-module}

| 関数名 | 機能性 |
| --- | --- |
| rk_param_get_int | 整数パラメータを取得する |
| rk_param_set_int | 整数パラメータの設定 |
| rk_param_get_string | 文字列パラメータの取得 |
| rk_param_set_string | 文字列パラメータを設定する |
| rk_param_save | 現在のパラメータをファイルに保存する |
| rk_param_init | 指定された ini ファイルから初期化 |
| rk_param_deinit | デイニシャライズ |
| rk_param_reload | 現在の設定を保存せずにパラメータをリロード |

### 6.13 プレイバックおよび表示モジュール {#613-playback-and-display-module}

| 関数名 | 機能性 |
| --- | --- |
| rk_player_create | 再生モジュールを作成する |
| rk_player_destroy | 破壊的な再生モジュール |
| rk_player_play | プレイを開始 |
| rk_player_pause | ポーズプレイ |
| rk_player_stop | プレイを中止する |
| rk_player_set_file | 再生するファイルを設定する |
| rk_player_get_photo | JPEGイメージを解析する |
| rk_player_release_photo | JPEGを解析するために使用されるリソースを解放します |
| rk_player_video_seek | ビデオが再生を開始する時間を設定します |
| rk_player_get_video_duration | ビデオの合計期間を取得する |
| rk_player_get_video_position | ビデオの現在の位置を取得する |
| rk_player_audio_seek | オーディオが再生を開始する時刻を設定します |
| rk_player_get_audio_duration | オーディオの合計期間を取得する |
| rk_player_get_audio_position | オーディオの現在の位置を取得する |

### 6.14 UVCモジュール {#614-uvc-module}

重要なスクリプトは、:common\uvc\rkipc_usb_config.sh にあります。デフォルトでは、1つのUVCのみが実行され、1つの解像度とフォーマットのみがサポートされています。 複数のチャンネルやフォーマットが必要な場合。 スクリプトの次の判断を参考に、それらを自分で追加してください。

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

主要なコード:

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

## 7. ini 変数 導入 {#7-ini-parameter-introduction}

注意:製品の種類や定義のバリエーションにより、特定の製品に特定のパラメーターが指定され、いくつかのパラメータの意味は異なる場合があります。 こちらのセクションは参考のみでご提供しております。実際のiniファイルでのコメントについては、正確な情報をご確認ください。

### 7.1 可聴周波モジュール {#71-audio-module}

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

### 7.2 ビデオ モジュール {#72-video-module}

Video.sourceセクションは、いくつかのデータストリームとモジュールの機能を制御するために使用され、回転などのすべてのストリームに適用される機能も使用されます。 Video.x セクションには、アプリケーションシナリオに応じて各モジュールの詳細なパラメータが含まれています。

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

#### 7.2.1 IVSモジュール {#721-ivs-module}

```text
[ivs]
smear = 0 ; 详细请参考rockit⽂档说明
weightp = 0 ; 详细请参考rockit⽂档说明
md = 1 ; 移动侦测
od = 1 ; 遮挡检测
md_sensibility = 3 ; 移动侦测灵敏度，可选值: 1 2 3
```

#### 7.2.2 JPEG モジュール {#722-jpeg-module}

```text
[video.jpeg]
width = 1920 ; jpeg的宽度，卷绕模式下⽆效
height = 1080 ; jpeg的⾼度，卷绕模式下⽆效
jpeg_buffer_size = 1048576 ; 1024KB
jpeg_qfactor = 70 ; jpeg图像质量
enable_cycle_snapshot = 0 ; 使能定时抓拍
snapshot_interval_ms = 1000 ; 定时抓拍间隔，单位为毫秒
```

### 7.3 ISPモジュール {#73-isp-module}

は、isp.0 で、0 はシナリオ番号、scenario_id = cam_id * MAX_SCENARIO_NUM + current_scenario_id を表します。 例えば、MAX_SCENARIO_NUM が 2 の場合、カメラ 0 のシーン 2 には 0*2+2=2 の scenario_id があり、カメラ 2 用のシーン 1 には 2+1=5 の scenario_id があります。 init_from_iniは主にIQの調整のために使用されます。 値が0の場合、初期化時に、iniファイルからパラメータがIQパラメータを上書きしません。 実際の効果はIQファイルパラメータに基づいています。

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

### 7.4 ストレージ モジュール {#74-storage-module}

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

### 7.5 装置情報モジュール {#75-device-information-module}

一般的に変更されていないデバイス情報を保存するために使用されます。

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

### 7.6 機能セット モジュール {#76-capability-set-module}

このページでは、Webフロントエンドがご利用いただくために、この機能セットをご用意いたしました。 必要に応じて、オプションと範囲をWebページで変更する必要がある場合は、手動でJSON形式に変換し、それらを追加し、INIファイルに埋め込む前にそれらを割くことができます。 INIファイル内の行ごとの1024文字のデフォルト制限により、分割する必要がある。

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

### 7.7 ユーザー モジュール {#77-user-module}

```text
[user.0]
user_name = admin ; ⽤⼾名
password = YWRtaW4= ; 加密后的⽤⼾密码
user_level = 1 ; ⽤⼾等级，administrator=0 operator=1 user=2
```

### 7.8 OSDモジュール {#78-osd-module}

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

### 7.9 イベントモジュール {#79-event-module}

rv1126_ipc_rkmedia 専用バージョンで対応しています。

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

### 7.10 ROI モジュール {#710-roi-module}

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

### 7.11 地域クリップ モジュール {#711-region-clip-module}

```text
[region_clip.1]
enabled = 0
position_x = 0
position_y = 0
width = 640
height = 480
```

### 7.12 Tuyaのクラウド プラットフォーム モジュール {#712-tuya-cloud-platform-module}

```text
[tuya]
enable = 0 ; 是否使能涂鸦云平台功能
use_ini_key = 0 ; 是否使⽤ini内的设备三元组
product_key = 4wrrx6gmxh1czhcv
uuid = tuya943c2c4f36a4217c
auth_key = WZUXGSw3Mf0D8C1699rD0Tqi4JUO1M3B
```

### 7.13 AVSのスプライシング モジュール {#713-avs-splicing-module}

注意: RK3588 に固有のオプションは [video.source] モジュールと一致しています。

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

### 7.14 ネットワーク モジュール {#714-network-module}

```text
[network.ntp]
enable = 1 ; 是否使能⽹络时间同步
refresh_time_s = 60 ; ntp刷新时间，单位秒
ntp_server = 119.28.183.184 ; ntp服务器地址
```

### 7.15 プレイバックおよび表示モジュール {#715-playback-and-display-module}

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

## オリジナルのイニコメントのローカライズされた説明 {#localized-explanations-of-original-ini-comments}

### オーディオ.0 {#audio0}

可聴周波; card_nameは音カードの名前、encode_typeのエンコーディング、フォーマットのサンプルフォーマット、sample_rateのサンプリング率、チャネルの計算、frame_sizeのサンプル サイズおよびbit_rateビットレートです。入力は現在mic_inだけを支えます。容積は入っています;enable_aedは音を検出します、enable_bcdの氷晶を、鳴らします enable_vqeは、オーディオ3Aとvqe_cfgがその構成を見つけます。

### ビデオソース {#videosource}

enable_aiqは、AIQ、enable_voディスプレイを使用可能にします。 vo_dev_id:0 HDMI、3 MIPIのプラットフォームに依存します。 enable_jpegは捕獲を可能にします;enable_venc_0/1/2は/第1流れ/第3流れを始動させました。 enable_npuは、NPU、npu_fpsの入力速度を有効にします。 enable_wrapは、ラッピングが可能で、buffer_lineはラインカウント、デフォルトハーフハイト(ハーフフレームラップ)です。 enable_rtsp/rtmpは下検分を可能にします;回転は0/90/180/270を受け入れます。

### 動画.0 / 動画.1 {#video0--video1}

buffer_sizeは出力バッファサイズ(推奨W*h/2)、buffer_countのカウントです。 enable_refer_buffer_shareは参照/復元フレームを共有します。 stream_type/video_typeは、ストリーム名/型をWebインターフェイスに識別します。 max_width/max_heightは主流の緩衝を割り当てます;幅/高さセット次元。 rc_mode/rc_qualityはビットレート制御および質を置きました;src_frame_rate_den/numは入力レートのdenominator/numerator、dst_frame_rate_den/num出力です。中間/max/min_rateはRockitを参照します。 output_data_typeは、ビデオエンコーディングでスマートでスマートなエンコーディングです。h264_profileはH.264プロファイルです。 ギャップはIフレーム間隔です。 smartp_viridrlen仮想Iフレーム長さ; gop_mode GOPモード。 stream_smooth は現在未使用です。 必要に応じて、下記の高度なコーディングパラメータが追加されます。Rockit/MPP. Video.1 input_buffer_countはRV1106固有のもので、ラップモードで1つのバッファをサポートしています。

### ivs / video.jpeg(動画) {#ivs--videojpeg}

smear/weightp: Rockit を参照してください。 md は動きを検出します、od occlusion; md_sensibility は 1/2/3 を受け入れます。 JPEGの幅/高さはラップモードでは非効果的です。 jpeg_buffer_size=1048576は1024KBをラベル付けされています。 jpeg_qfactorは品質、enable_cycle_snapshotの定期的なキャプチャとsnapshot_interval_msミリ秒単位でその間隔です。

### ISP {#isp}

シナリオ: ノーマル/カスタム1. init_from_ini ini を使って IQ 初期化をオーバーライドします。 normal_scene/custom1_scene IQ の初期/秒のシーンに対応 sub_scene . . . IRカットGPIO番号はN=X*32+Y*8+Z:X= gpioX 、Y=0/1/2/...のための RK_PA/B/C/..., Z=RK_PYZ ; 開く GPIO71 =gpio2 RK_PA7 , 閉じる GPIO70 =gpio2 RK_PA6.

### isp.0.adjustment/露出 {#isp0adjustment--exposure}

コントラスト、明るさ、彩度、シャープネス、fps、ヒューはコントラスト、明るさ、彩度、シャープネス、フレームレート、色相を意味します。 exposure_mode/gain_modeは暴露/余剰モードです;exposure_time/exposure_gainは暴露時間/gainです。

### .night_to_dayの {#isp0night_to_day}

night_to_dayは昼/夜モードを選択します。 現在未使用: night_to_day_filter_level 感度、night_to_day_filter_time フィルター時間、dawn_time/dusk_time 夜明け/夕暮れ/夕暮れ、ircut_filter_action トリガー状態、over_exposure_suppress 抑制および over_exposure_suppress_type モード、brightness_adjustment_mode および distance_level。 fill_light_mode:IRの赤外線かLED;light_brightnessは満たされた明るさです。

### .b.b.b./white_blance {#isp0blc--white_blance}

blc_region/blc_strength制御バックライト補正/強度。 wdr/wdr_levelは、広いダイナミックレンジモード/強度を意味し、未使用です。 hdr/hdr_levelは、高いダイナミックレンジモード/強度を意味します。 hlc/hlc_levelは、ハイライトを抑制します。 dark_boost_levelは暗い領域を強化します。 position_x/y と blc_region_width/high はバックライト領域座標と寸法を定義します。 white_blance_styleは白色バランスを選択; white_blance_red/green/blueはR/G/Bコンポーネントです。

### 発行日:video_adjustment/auto_focus {#isp0enhancement--video_adjustment--auto_focus}

noise_reduce_mode と denoise_level はノイズリダクション/レベルを選択します。空間/temporal_denoise_level は空間/一時的レベルの値です。dehaze/dehaze_level はヘイズを取り除きます。dis (デジタル安定化) と image_rotation は未使用です。 gray_scale_modeは灰色の範囲です;distortion_correctionは歪みを訂正します;ldch_levelは側面のゆがみの訂正です。 image_flipミラー/フリップ;scene_modeは屋内/屋外です;power_line_frequency_modeはビデオ主要な頻度を置きます。 af_modeは自動焦点モードです;zoom_levelの拡大/減少;focus_levelの焦点のレベル。

### ストレージ/ストレージ.0 {#storage--storage0}

mount_pathは、宿泊施設から数メートル離れたところにあります。 free_size_del_min自動削除が始まります。free_size_del_maxよりも、停止します(MB)。 num_limit_enableは、自由空間制限を優先してファイル数を制限します。 storage.0 では、ストリームのレコードを有効にします。 folder_name ディレクトリ; file_format mp4/flv/ts; file_duration 秒; video_quota 未使用; file_max_num 最大ファイル数。

### user.0 / osd の {#user0--osd}

user_name/passwordはユーザー名/パスワードです。 user_level:administ0/operator1/user2. enable_osd は OSD を有効にします。属性の透明度/点滅は未使用です。 font_size、font_color_mode、font_color、アライメント、境界、font_path制御フォントサイズ/カラーモード/アライメント/境界/フォントファイル。 normalized_screen_width/heightはWeb正規化の寸法です。 osd.Nタイプ:channelName、dateTime、文字、privacyMaskまたは画像。 有効に領域; position_x/yセットの場所; display_textはテキストです。 date_styleは日付のフォーマット、time_style 24/12h、display_week_enabledは平日を表示します;image_pathはイメージを見つけます。

### .regional_invasion/roi.0/チューヤ {#eventregional_invasion--roi0--tuya}

有効化することで、侵入イベントが有効化し、面積の閾値1〜100、sensitivity_level感度1〜100、time_threshold秒です。 ROI stream_typeは、ストリーム、ID領域ID、名前のカスタム名、quality_level品質向上を識別します。 Tuya はクラウドを有効化します。 use_ini_key は、ini からデバイス認証トリプルを選択します。

### エイブス {#avs}

フォーマット:0 nv12/1 fbc; sensor_numカメラカウント; source_width /高さ1カメラの寸法; avs_width /高さステッチ寸法。 avs_mode:0 は、非曲げられた 1 縦の分解された、2 横の分解されない、3 2×2 曲げられませんでした。同期は同期されたフレームの順序数を要求します。 CN param_source:0 CALIB/1 LUT/2 XML-to-LUT; ENは、代わりに0 LUT/1 CALIB - 未解決のソースの競合を言います。 calib_file_pathはPTO、mesh_alpha_pathの生成された網、middle_lut_pathの中間のLUTです。 projection_mode:0 方程式円筒/リクライニング/2円筒/3立方体。 center_x/yは出力映写の中心、通常イメージ センターです。 fov_x/y 視野、ori_rotation_* 初期回転、回転回転出力回転。

### ネットワーク.ntp/表示 {#networkntp--display}

NTP はネットワーク時間の同期を可能にします。 refresh_time_s 秒; ntp_server サーバーアドレス。 dev_id/layer_id は、デバイス/レイヤーを識別します。幅/高さの寸法; fps フレームレート; intf_type デバイスタイプ; play_chn_id 再生チャネル; play_chn_priority 優先オーバーレイ低優先チャネル.

ソースコードの懸念:rk_isp_get_hue(int cam_id、int *value)は、ポインタのサイズを読み取り、sock_read(fd, value,sizeof(value)))を使用します。 sizeof(*value) に変更されていないため、プロトコルとターゲットアーキテクチャを検証します。 コードツリーのコメントは、一般的なオーディオ/イベント/ISP/log/network/OSD/parameter/RTMP/RTSP/socket/storage/system/Tuyaモジュール、一般的なユーティリティ機能、フォントファイル、パッケージ化された認識アルゴリズム、ツールチェーンのバリアントとライセンスを識別します。 rkipc.iniには、パラメータ、RkLunch.shが初期化し、RkLunch-stop.shは決定し、ビデオにはビデオビジネスロジックが含まれています。

{% endraw %}
