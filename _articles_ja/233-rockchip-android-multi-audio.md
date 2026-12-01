---
title: RockchipAndroidマルチオーディオ開発者ガイド
description: RockchipAndroidマルチオーディオ開発者ガイド — V1.0.0
excerpt: RockchipAndroidマルチオーディオ開発者ガイド
translation_key: 233-rockchip-android-multi-audio
slug: 233-rockchip-android-multi-audio
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
- オーディオ
- 多彩オーディオ
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipAndroidマルチオーディオ開発者ガイド

中国のRK-KF-YF-320 V1.0.0ソース(8ページ)の完全な技術的なテキスト。 応用テーブルは、すべてのチップ/オールカーネルのバージョン、Android 12: 歴史のスコープ、現在の互換性保証ではなく、言います。 中国語の元帳のみが、英語の元図はありません。 ソースにはビットマップやテクニカルテーブルはありません。すべてのコミットレコード、パッチツリー、構成、API例、ログは編集可能のままです。 法的・連絡、聴衆、リビジョン、コンテンツの複製等は省略されます。 パッチやハードウェアテストは実行されません。

ソースの問題が保持: カバー日付は、いくつかの5月2022コミットの日付を優先します。 PRIMARY = 57とSPDIF_1 =89の二重コメントは、その小数値で不一致; フレームワーク/avmediaは通常のディレクトリ区切り文字を欠きます。 「3.1」には、対応する番号付き見出しはありません。 コミットハッシュ、コード値、日付は推測しません。 コールオーダー、カードマッピング、パスの説明は、グレーコードのフォーマットから翻訳されたプロスに移行しました。 パッチの抜粋は、ソースラインのラップを保持し、直接適用可能なパッチを検証していません。 マルチオーディオテストとfocusChangeHint = 3変更ルーティング/フォーカスポリシー; 生成デフォルトとしてそれらを処理するのではなく、製品のレビュー。

<!-- source:cn p2 unit:0 -->

## 背景: {#background}

<!-- source:cn p2 unit:1 -->

Android は、デフォルトで同時の AudioTrack ストリームをミックスします。 複数のサウンドカードでも、既製のインターフェイスは、各カードを同時に異なるオーディオを出力させることができません。AudioPolicyは、定義済みのポリシーの下で最高優先カードを選択します。 Android は複数のデバイスタイプを定義しますが、既存のコードは複数の HDMI デバイスなどの同じタイプの複数のカードを区別できません。 利用可能なサウンドカードをより使いやすくし、ユーザーエクスペリエンスを向上させるために、RKはMultiAudioを開発しました。

<!-- source:cn p2 unit:2 -->

## RKマルチアウディオ {#rk-multiaudio}

<!-- source:cn p2 unit:3 -->

マルチオーディオは、複数のHDMI/DP接続のインサート/取り外しの検出をサポートしています。

<!-- source:cn p3 unit:4 -->

オーディオを PRIMARY/HDMI/SPDIF に分離します。 HDMI_0/HDMI_1/.../HDMI_N の出力と DP_0/DP_1/.../DP_N の出力を分離します。パッケージ名でサードパーティのプレーヤーのためのカードを選択します。カード選択をカード選択し、カード選択用の Java インターフェイスを提供します。 実際の要件に応じてこれらの機能を使用します。

<!-- source:cn p3 unit:5 -->

### 必須 SDKコード {#required-sdk-code}

<!-- source:cn p3 unit:6 -->

システム/メディア

<!-- source:cn p3 unit:7 -->

```text
commit 6c0705147c3f3e80d469096eead9bfd23dee7c69 (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Mon Nov 29 10:21:17 2021 +0800

    Audio: Add define for hdmi/hdmi_1/spdif/spdif_1

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I2862278abf20de0e51417564a5e6c15b2b32faed
```

<!-- source:cn p3 unit:8 -->

フレームワーク/av

<!-- source:cn p3 unit:9 -->

```text
commit d239c978d8b4edfbce0dbaad9a89f7460644b0a9 (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Wed Apr 27 11:20:27 2022 +0800

    MultiAudio: Add route for output of spdif/hdmi/spdif_1/hdmi_1

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I8c24e894682bdb44243d03d5df4f7acd148d307b
```

<!-- source:cn p3 unit:10 -->

フレームワーク/ベース

<!-- source:cn p3 unit:11 -->

```text
commit ab4cdd3f83534908b6523d006cf1edc1e33d5396 (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Wed Apr 27 10:48:57 2022 +0800

    Audio: add multiaudio support for tablet

    1. add support for hdmi_1/spdif_1
    2. add plug in/out uevent support for hdmi/hdmi_1/spdif/spdif_1
    3. fix volume ajust and save

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I7c09273791fe95c8853c70b9cd22cace424cc28b
```

<!-- source:cn p3 unit:12 -->

装置/ロックチップ/共通

<!-- source:cn p4 unit:13 -->

```text
commit eb55d8057b2505ba3adc640e65a23d026f1843e3 (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Mon Nov 29 10:13:49 2021 +0800

    add multiaudio support for tablet

    1. audio_policy: separate hdmi and spdif from primary
    2. audio_policy: add support for hdmi_1 and spdif_1
    3. automake for hdmi/spdif/hdmi_1/spdif_1 hal

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I8a5c7287d6abf14d90eea2ed6d4e8d762e0a667c
```

<!-- source:cn p4 unit:14 -->

ベンダー/ロックチップ/共通

<!-- source:cn p4 unit:15 -->

```text
commit efacda0a974fad003eb5d9e08de44642c49a7d8f (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Thu Apr 28 11:28:49 2022 +0800

    vpu: librkmultiaudio: add init version

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I2d3a4973f964c7c8379fa281dedde7bf7b05f3a9
```

<!-- source:cn p4 unit:16 -->

ハードウェア/インターフェイス

<!-- source:cn p4 unit:17 -->

```text
commit 6d6bdc031705c0560d20bac28ae3cfd758763bc8 (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Wed Apr 27 11:15:20 2022 +0800

    Audio: Add spdif/hdmi/hdmi_1/spdif_1 in devicefactory

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I65802c82f85133cd4a10a78149210bba6f7ca986
```

<!-- source:cn p4 unit:18 -->

ハードウェア/ロックチップ/オーディオ

<!-- source:cn p4 unit:19 -->

```text
commit 0ea8e9bb709a7cd576bfe585b60f97b9b250001f (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Thu May 12 16:09:57 2022 +0800

    [MultiAudio]: Add multiaudio support for tablet sdk

    Separating HDMI0/HDMI1/DP0/DP1 to their own hal modules so that they
    can work independently at the same time

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I519802684fb09602954bfdea115a3de891667859
```

<!-- source:cn p4 unit:20 -->

ビルド/作成

<!-- source:cn p5 unit:21 -->

```text
commit 0a3eb78a77087fffbc3a3e0e45f005661efcf4b1 (HEAD)
Author: shine.liu <shine.liu@rock-chips.com>
Date:   Wed May 11 09:58:00 2022 +0800

    envsetup: Add BOARD_SUPPORT_MULTIAUDIO env definitions

    Signed-off-by: shine.liu <shine.liu@rock-chips.com>
    Change-Id: I2adc1b3fc79ff88eb9a4284a4956f1e341c2e7cf
```

<!-- source:cn p5 unit:22 -->

このコードがRK Android 12 SDKに統合されているソースの状態です。 コードを同期し、上記のコミットが現在あることを確認します。

<!-- source:cn p5 unit:23 -->

### パッチ {#patches}

<!-- source:cn p5 unit:24 -->

コードを同期させると、不便な場合は、対応するディレクトリーに下のパッチを適用します。

<!-- source:cn p5 unit:25 -->

```text
➜  patch tree
.
├── build
│   └── make
│       └── 0001-envsetup-Add-BOARD_SUPPORT_MULTIAUDIO-env-definition.patch
├── device
│   └── rockchip
│       └── common
│           └── 0001-add-multiaudio-support-for-tablet.patch
├── frameworks
│   ├── av
│   │   └── 0001-MultiAudio-Add-route-for-output-of-spdif-hdmi-spdif_.patch
│   └── base
│       └── 0001-Audio-add-multiaudio-support-for-tablet.patch
├── hardware
│   ├── interfaces
│   │   └── 0001-Audio-Add-spdif-hdmi-hdmi_1-spdif_1-in-devicefactory.patch
│   └── rockchip
│       └── audio
│           └── 0001-MultiAudio-Add-multiaudio-support-for-tablet-sdk.patch
├── system
│   └── media
│       └── 0001-Audio-Add-define-for-hdmi-hdmi_1-spdif-spdif_1.patch
└── vendor
    └── rockchip
        └── common
            └── 0001-vpu-librkmultiaudio-add-init-version.patch
```

<!-- source:cn p5 unit:26 -->

### ビルドスイッチ {#build-switch}

<!-- source:cn p5 unit:27 -->

マルチオーディオはSDKのデフォルトで有効になっています。 デバイス/ロックチップ/common で BOARD_SUPPORT_MULTIAUDIO を変更することで無効にできます。

<!-- source:cn p5 unit:28 -->

```text
diff --git a/BoardConfig.mk b/BoardConfig.mk
index 0ddef35..858698f 100755
--- a/BoardConfig.mk
+++ b/BoardConfig.mk
@@ -412,7 +412,7 @@ BOARD_USER_FAKETOUCH ?= true
 endif

 ifeq ($(TARGET_BOARD_PLATFORM_PRODUCT), tablet)
-BOARD_SUPPORT_MULTIAUDIO ?= true
+BOARD_SUPPORT_MULTIAUDIO ?= false
 endif

 #for Camera autofocus support
```

<!-- source:cn p6 unit:30 -->

### 呼び出しとテスト {#invocation-and-testing}

<!-- source:cn p6 unit:31 -->

AudioSessionId でサウンドカードの選択を制御:

<!-- source:cn p6 unit:32 -->

```text
typedef enum {
    PRIMARY        = 57,//1110001
    HDMI           = 65,//1000001 //hdmi0
    SPDIF          = 73,//1001001 //dp0
    HDMI_1         = 81,//1010001 //hdmi1
    SPDIF_1        = 89,//1111001 //dp1
}multi_audio_device_t;
```

<!-- source:cn p6 unit:33 -->

Java インターフェイスの呼び出し

<!-- source:cn p6 unit:34 -->

```text
MediaPlayer mp = new MediaPlayer();
mp.setAudioSessionId(audioSessionId);
mp.setDataSource(...);
```

<!-- source:cn p6 unit:34note -->

setDataSourceの前にsetAudioSessionIdを呼び出します。 出力選択: 57 =スピーカー、65 = HDM、73 = dp、81 = hdmi_1、89 = dp_1。

<!-- source:cn p6 unit:35 -->

アプリのパッケージ名で選択:パッチにはテストケースが含まれます。 試験するには、フレームワーク/av の MultiAudioTest を有効にします。

<!-- source:cn p6 unit:36 -->

```text
diff --git a/media/libaudioclient/include/media/AudioTrack.h
b/media/libaudioclient/include/media/AudioTrack.h
index 53b0be725e..b46a941fe3 100644
--- a/media/libaudioclient/include/media/AudioTrack.h
+++ b/media/libaudioclient/include/media/AudioTrack.h
@@ -35,7 +35,7 @@
 #include "android/media/IAudioTrack.h"
 #include "android/media/IAudioTrackCallback.h"

-#define MultiAudioTest 0
+#define MultiAudioTest 1
 namespace android {

 using content::AttributionSourceState;
```

<!-- source:cn p7 unit:37 -->

RockVideoPlayerとGallery3dは、 また、サードパーティのmxplayerとマルチディスプレイアプリをインストールします。 インストーラはパッチパッケージに含まれています。 試用ケースは、アプリをカードにバインドします。RockVideoPlayerビデオオーディオはHDMI、Gallery3dはhdmi_1を使用し、mxplayerはスピーカーを使用します。 同時に再生できます。

<!-- source:cn p7 unit:38note -->

ソースは、frameworks/avmedia/libaudioclient/AudioTrack.cppでこの実装を見つけます。 要求事項にコードを適応させます。

<!-- source:cn p7 unit:38 -->

```text
#if MultiAudioTest
            String8 tmp = String8(mPackageName);
            if (strstr(tmp.string(), "RockVideoPlayer")) {
                sessionid = (audio_session_t)65;
            } else if (strstr(tmp.string(), "gallery3d")) {
                sessionid = (audio_session_t)81;
            } else if (strstr(tmp.string(), "mxtech")) {
                sessionid = (audio_session_t)57;
            }
#endif
```

<!-- source:cn p7 unit:40 -->

複数の画面でアプリを配置するマルチディスプレイを使用します。 マウスは画面間で移動し、再生をコントロールできるように、次のプロパティを設定します。

<!-- source:cn p7 unit:41 -->

```text
setprop sys.mouse.presentation 1
```

<!-- source:cn p7 unit:42 -->

複数のアプリが複数の画面でビデオを再生するとき、Androidのオーディオフォーカスは再生を停止することができます。 以下のフレームワーク/ベースパッチを適用します。

<!-- source:cn p7 unit:43 -->

```text
diff --git
a/services/core/java/com/android/server/audio/MediaFocusControl.java
b/services/core/java/com/android/server/audio/MediaFocusControl.java
index 9548ada14b8e..d82eb3311aeb 100644
--- a/services/core/java/com/android/server/audio/MediaFocusControl.java
+++ b/services/core/java/com/android/server/audio/MediaFocusControl.java
@@ -899,6 +899,7 @@ public class MediaFocusControl implements
PlayerFocusEnforcer {
                     + " flags=0x" + Integer.toHexString(flags)
                     + " sdk=" + sdk))
                 .printLog(TAG));
+        focusChangeHint = 3;
         // we need a valid binder callback for clients
         if (!cb.pingBinder()) {
             Log.e(TAG, " AudioFocus DOA client for requestAudioFocus(),
aborting.");
```

<!-- source:cn p7 unit:44 -->

## デバッグ {#debugging}

<!-- source:cn p7 unit:45 -->

### サウンドカードをリストする {#list-sound-cards}

<!-- source:cn p8 unit:46 -->

```text
cat proc/asound/cards
```

<!-- source:cn p8 unit:47 -->

```text
rk3588_s:/ # cat proc/asound/cards

 0 [rockchipes8388 ]: rockchip-es8388 - rockchip-es8388
                      rockchip-es8388
 1 [rockchiphdmiin ]: rockchip_hdmiin - rockchip,hdmiin
                      rockchip,hdmiin
 2 [rockchiphdmi0  ]: rockchip-hdmi0 - rockchip-hdmi0
                      rockchip-hdmi0
 3 [rockchiphdmi1  ]: rockchip-hdmi1 - rockchip-hdmi1
                      rockchip-hdmi1
```

<!-- source:cn p8 unit:48 -->

### ドライバーをテストする {#test-the-driver}

<!-- source:cn p8 unit:49 -->

ソースのセクション3.1と呼ばれるRK3588 hdmi0をテストするには、WAVファイルを取得し、実行します。

<!-- source:cn p8 unit:50 -->

```text
tinyplay xxx.wav -D 2 -d 0
```

<!-- source:cn p8 unit:51 -->

通常のオーディオは、hdmi0サウンドカードドライバーが動作していることを示しています。

{% endraw %}
