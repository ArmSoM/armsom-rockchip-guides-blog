---
title: 'Rockchip Android14 自動車SDK: ドライバー、ディスプレイ、構成'
description: 'Rockchip Android14 自動車SDK: ドライバー、ディスプレイ、構成'
excerpt: 'Rockchip Android14 自動車SDK: ドライバー、ディスプレイ、構成'
translation_key: 243-rockchip-android14-car-sdk
slug: 243-rockchip-android14-car-sdk
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android14 自動車SDK: ドライバー、ディスプレイ、構成

このガイドでは、RockchipRK3588M/RK3576M Android14自動車SDKについて説明しています。 一般的なリポジトリ、ビルド、ファームウェア、フラッシュ、パーティションの手順は、Rockchip_Developer_Guide_Android14_SDK_CN.pdfに従う。 ソース:中国V1.0、RK-YH-YF-725,20ページ;ペアリングされた英語のソースなし。 ソース製品表は、カーネル6.10 をチップのどちらでも言うが、コマンドはカーネル-6.1 を使う。どちらもソースの矛盾として保持される。 ハードウェアの例は、ArmSoMボードのサポートやテストを検証していないRockchip EVBです。 コマンドは、ドキュメント例で、ハードウェアに対して実行されていない。

## 1.1 ソースのダウンロード {#11-source-download}

開発者のチェックアウトを初期化するか、サーバーミラーに --mirror を追加してください。

```sh
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/vehicle-manifests.git -m Android14_vehicle.xml
repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo -u https://gerrit.rock-chips.com:8443/Android_U/vehicle-manifests.git -m Android14_vehicle.xml --mirror
```

一部の自動車リポジトリは、別々のブランチと別のマニフェストXMLを使用しますが、ほとんどのコードはタブレットSDKと一致します。 リポジトリの使用量、リポジトリホスティング、コード管理、ランチターゲットの追加は同じです。 旧アドレスは、既存の顧客に対して一時的に保持され、新しいアドレスに徐々に置換される状態です。これは、現在の可用性チェックではなく、歴史的ステートメントです。

## 1.2 建物 {#12-building}

RK3588M 用のフル AAOS ビルド。カーネルのみの開発では、boot.img を再構築して時間を節約します。

```sh
source build/envsetup.sh && lunch rk3588m_u-userdebug && ./build.sh -AUCKuo

cd kernel-6.1/
export PATH=../prebuilts/clang/host/linux-x86/clang-r487747c/bin:$PATH
alias msk='make CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1'
msk ARCH=arm64 rockchip_defconfig rk3588_vehicle.config android-14.config && msk ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3588m_u/boot.img rk3588-vehicle-evb-v22.img
```

対応するRK3576Mとカーネルのみのコマンドは、次のようになります。

```sh
source build/envsetup.sh && lunch rk3576m_u-userdebug && ./build.sh -AUCKuo

cd kernel-6.1/
export PATH=../prebuilts/clang/host/linux-x86/clang-r487747c/bin:$PATH
alias msk='make CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1'
msk ARCH=arm64 rockchip_defconfig rk3576.config rk3576_vehicle.config android-14.config && msk ARCH=arm64 BOOT_IMG=../rockdev/Image-rk3576m_u/boot.img rk3576-vehicle-evb-v10.img -j32
```

## 2.1 ハードウェアアーキテクチャ {#21-hardware-architecture}

自動車EVBは、ベースボードと娘カードを使って、拡張性を発揮します。 ソースバージョンは、RK3588M EVB V22とRK3576M EVB V10です。 RK3588Mは6つのSERDESの表示カード、1つのAHDのカメラ カード、2つのSERDESのカメラ カード、1つのPCIeかSDIO Wi-Fiカード、1つのRK3308の可聴周波カード、1 PCIeモデム/イーサネット/GNSS/FMを、および機内で支えます。 各モジュールは別々に動力を与えられることができます。 将来のEVBリビジョンは、これらの機能を変更することがあります。

![RK3588M自動車EVBブロック図](/docs/rockchip-android14-car-sdk/images/hardware-rk3588m.webp)

RK3588M自動車EVBブロック図 - 元のソース図、PDFページ5(CN)。

次の段落は、ソースのRK3588Mをラベル付けされていますが、RK3576M図を伴います。 3つのSERDESディスプレイカード、3つのSERDESカメラカード、1 PCIe Wi-Fiカード、1 RK2118オーディオカード、1つのMCUカード、1つのPCIeモデム/イーサネットカード、オンボードイーサネット/GNSS / FMおよび個々のモジュール電源制御。 ラベルの不透明度は、別のチップにそれをサイレントに帰属するのではなく保存されます。

![RK3576M自動車EVBブロック図](/docs/rockchip-android14-car-sdk/images/hardware-rk3576m.webp)

RK3576M自動車EVBブロック図 - 元のソース図、PDFページ5(CN)。

## 2.2.1 追加表示ドライバ {#221-additional-display-drivers}

ベースボード/ドウダーカード設計は、周辺機器に開放されています。 ほとんどのモジュールはサポートされます。新しいドライバや未テストのドライバーは、後続リリースに延期されます。 SERDES は、カーネルと U-Boot の両方で、ドライバ/mfd/display-serdes/ で再設計されました。すべての SERDES ソリューションを収容するという目標があります。 MAXIM、ROHM、Rockchipのソリューションはデバッグされています。さらに改良は継続的です。

```text
drivers/mfd/display-serdes/maxim/
  maxim-max96745.c
  maxim-max96752.c
  maxim-max96755.c
  maxim-max96772.c
  maxim-max96789.c

drivers/mfd/display-serdes/rohm/
  rohm-bu18rl82.c
  rohm-bu18tl82.c

drivers/mfd/rkx110_x120/
  rkx110.c
  rkx120.c
```

MAXIM DSI:max96755/max96789 +max96772/max96752。 eDP/DP:max96745/max96749 + max96752 (リストされたドライバーファイルではなく、proseで示されます)。 RK3588Mは2入力/2出力max96789+max96752および1入力/2出力max96745+max96752を、SERDESのコストを削減します。 ROHM: RK3588/RK3576 DSIはbu18tl82を直接供給します;DP/eDPはLT7911をLVDSにそしてbu18tl82に行きます。 以下は、DTSI リファレンスが MAXIM の 1 つから 1 つ、MAXIM は 2 つから 2 つを分割し、1 つから 2 つ、それぞれ ROHM の 1 つから 1 つの構成を提供します。

```text
/* 以下dtsi支持了MAXIM方案的一进一出的基础方案*/
arch/arm64/boot/dts/rockchip/rk3588-vehicle-serdes-mfd-display-maxim.dtsi
arch/arm64/boot/dts/rockchip/rk3576-vehicle-serdes-mfd-display-maxim.dtsi
/* 以下dtsi支持了MAXIM方案的二进二出和一进二出的一拖二方案*/
arch/arm64/boot/dts/rockchip/rk3588-vehicle-serdes-mfd-display-maxim-split.dtsi
/* 以下dtsi支持了ROHM方案的一进一出的基础方案*/
arch/arm64/boot/dts/rockchip/rk3588-vehicle-serdes-mfd-display-rohm.dtsi
arch/arm64/boot/dts/rockchip/rk3576-vehicle-serdes-mfd-display-rohm.dtsi
```

さらなるソース参照: Rockchip_Developer_Guide_Android_Car_MultiDisplay_CN.pdf。

## 2.2.2 カメラモジュール {#222-camera-modules}

RK3588MはAHD NVP6188およびSERDES MAXIM/THINEのカメラの娘カードを支えます;RK3576MはSERDESだけを支えます。 NVP6188 AHD、THINE thcv244/thcv241およびMAXIM max96714/max96712/max96722各サポート41080P@30の入力。 THINE ドライバーは、特定のカメラモジュールにバインドされます。モジュールの変更には、THINE から更新された初期化シーケンスが必要です。

```text
kernel/drivers/media/i2c/nvp6188.c
kernel/drivers/media/i2c/thcv244.c
kernel/drivers/media/i2c/max96714.c
kernel/drivers/media/i2c/max96712.c
kernel/drivers/media/i2c/max96722.c
```

```text
/*dts for vehicle quick reverse function*/
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-image-reverse.dtsi
/*dts for camera des max96712*/
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-maxim-max96712.dtsi
/*dts for camera des max96722*/
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-maxim-max96722.dtsi
/*dts for ahd camera switch nvp6188*/
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-mipi-nvp6188.dtsi
/*dts for camera des thcv244*/
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-thine_thcv244.dtsi
```

## 2.2.3 ネットワークモジュール {#223-network-modules}

車載Wi-Fi/BTオプションはPCIe CYW89459とSDIO CYW88373です。 UART Bluetoothと娘カードの両方を使用します。 RK3588M EVB V20 から、ベースボードは標準シリアルポート上の 100 ビット Realtek RTL9010A PHY および N303 GNSS をサポートしています。 RM310 PCIe4G はサポートされますが、互換性のない Android コードは SDK のデフォルトでは送信されません。別のパッチは供給できます。

```text
kernel/drivers/net/wireless/rockchip_wlan/infineon/
kernel/drivers/net/wireless/rockchip_wlan/cywdhd/
kernel/drivers/net/phy/realtek.c
hardware/techtotop/gnss
hardware/techtotop/gps
```

## 2.2.4 オーディオモジュール {#224-audio-modules}

RK3308/RK2118 オーディオ 娘カードは、8 人のスピーカーと 4 つのマイクを提供します。 オーディオチップは独立したRTOSシステムを実行し、ファームウェアのフラッシュが必要です。 ホスト主導の書き込みが計画されました。 サポートされている基本には、再生、録音、音声ウェイクアップ、Bluetooth通話、および表示ごとのオーディオを分離するなど、さまざまな画面/ 4つのオーディオストリームが含まれます。 ホストは現在、ファームウェア、ハンドシェーク、構成を登録するために、将来のSPIオーディオドライバが計画されているsimple-card.cを使用しています。 音声HALはサウンドカードのルートを切り替えます。

```text
kernel/sound/soc/generic/simple-card.c
android/hardware/rockchip/audio/alsa_hal
```

## 2.3.1 AAOSサポート {#231-aaos-support}

新機能例では、RK3588M を使用し、RK3576M にアナログで適用します。 タブレットSDKは、AOSPを使用しています。自動車SDKは、AAOSをAndroid14自動車UIとマルチユーザーサポートで使用し、ドライバー/パッセンジャー権限を分離します。 複数のディスプレイ、タッチパネル、バックライト、オーディオゾーン、クラスタがサポートされています。 パッチはREDMINEを通じて供給されました。 運転席・乗客は、独立して操作できます。 上部の API は Google の標準に従います。 ソース参照: https://source.android.com/docs/devices/automotive. 車の API には、 /platform/packages/services/Car/car-lib で CarSensorManager が含まれます。 CarServiceはパッケージ/サービス/車/、APKsのパッケージ/アプリ/車/、OEMの車両-プロパティインターフェイスはハードウェア/インターフェイス/自動車/車/です。 EVSは、リバースとAVMを融合。

![車両HALとAndroid自動車アーキテクチャ](/docs/rockchip-android14-car-sdk/images/aaos.webp)

車両HALとAndroid自動車アーキテクチャ - 元のソース図、PDFページ9(CN)。

## 2.3.2独立したディスプレイとバックライト {#232-independent-displays-and-backlights}

RK3588M UブートはDP/eDP SPLITをサポートし、6つの独立した画面とLOGO1–LOGO6を有効にします。 ロゴがスローブートなので、デフォルトでは2つのDSIロゴのみが有効になっています。DTSで他の人を有効にします。 RK3576M は 3 つの display/three ロゴにデフォルトでデフォルトで設定されています。 AAOSは、表示をユーザに関連付ける。カーネルDTS、HWC、XMLは独立した出力に適応した。 RK3588 は、ほとんどの 6 つの画面にデフォルトで設定します。次の XML を製品に適用します。 ID とバックライトパスを EVB にデフォルトで表示し、同様に適応する必要があります。

```text
device/rockchip/rk3588/rk3588m_u/displays/HwComposerEnv-multidisplay.xml
device/rockchip/rk3588/rk3588m_u/displays/display_settings.xml
```

```xml
<?xml version='1.0' encoding='utf-8' standalone='yes' ?>
<display-settings>
<config identifier="1" />
<display
name="port:0"
backlightPath="/sys/class/backlight/backlight/brightness" />
<display
name="port:1"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/edp2lvds_backlight0/brightness" />
<display
name="port:2"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/dsi2lvds_backlight1/brightness" />
<display
name="port:3"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/dp2lvds_backlight0/brightness" />
<display
name="port:4"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/edp2lvds_backligh1/brightness" />
<display
name="port:5"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/dp2lvds_backlight1/brightness" />
</display-settings>
```

ソースは、バックライトの最後のtなしで1つのノードedp2lvds_backligh1を綴ります。 書面で保持され、実際のDTSに対してチェックされます。

## 2.3.3 多数の接触パネル {#233-multiple-touch-panels}

input-port-associations.xmlは、ディスプレイphysicalPortをタッチデバイス名にバインドします。 EVB は、6つの画面/シックスタッチパネルをサポートし、実際の製品マッピングを使用します。

```xml
device/rockchip/rk3588/rk3588m_u/displays/input-port-associations.xml
<ports>
<port display="0" input="himax-2-0048/input0" /> #DSI0 720P
<port display="1" input="ili210x-5-0041/input0" /> #EDP0 1080P
<port display="2" input="himax-6-0048/input0" /> #DSI1 720P
<port display="3" input="himax-4-0048/input0" /> #DP0 720P
<port display="241" input="ili210x-7-0041/input0" /> #EDP1 1080P
<port display="243" input="himax-8-0048/input0" /> #DP1 720P
</ports>
```

## 2.3.4 複数のオーディオゾーン {#234-multiple-audio-zones}

リリースは4つのオーディオゾーンを設定します。設定されたゾーンを持つ占有者のみが、独自にオーディオ/ビデオを再生できます。 より多くの占有者のためのゾーンを追加;出力デバイスと各ゾーンから占有マッピングを指定します。 Rockchip_Developer_Guide_Android14_Car_Audio_CN.pdf を参照して下さい。

```text
device/rockchip/rk3588/rk3588m_u/audio/car_audio_configuration.xml
device/rockchip/rk3588/rk3588m_u/audio/audio_policy_configuration.xml
```

## 2.3.5 EVS {#235-evs}

EVS(Enhanced View System)は、初期のリバースとサラウンドビューのためのAndroid Automotiveフレームワークです。 ソースは、Google EVSがすべての文書化された機能を実行していないことを警告します。: カメラグループとロジカルマルチカメラはこのソーススナップショットでサポートされていない。

![EVSアーキテクチャ](/docs/rockchip-android14-car-sdk/images/evs.webp)

EVSアーキテクチャ - 元のソース図、PDFページ11(CN)。

```text
hardware/interfaces/automotive/evs #HIDL接口
├── 1.0
├── 1.1
├── common
└── OWNERS
packages/services/Car/cpp/evs/ #EVS实现
├── Android.bp
├── apps #Native C++ 示例应用，支持环视，快速倒车
├── manager #EVS服务，AAOS官方源码
├── OWNERS
├── sampleDriver #EVS HAL具体实现，已经适配 RK3588 VICAP 接口
└── support_library #可用于算法实现，目前不使用
packages/services/Car/tests/CarEvsCameraPreviewApp #默认Java层EVS示例APK
packages/services/Car/tests/SampleRearViewCamera/ #示例倒车APK
device/rockchip/rk3588/rk3588m_u/overlay/packages/services/Car/service/res/values/config.xml
```

HIDL インターフェイスは自動車/evs の下にあります。 C++ 実装では、ネイティブなサラウンドビュー/リバースサンプルが含まれているため、マネージャは AAOS サービスが上流で、sampleDriver は EVS HAL が RK3588 VICAP に適応し、support_library は未使用のアルゴリズム拡張ポイントです。 CarEvsCameraPreviewApp は、デフォルトの Java EVS サンプルです。SampleRearViewCamera は、逆転の例です。 config.xmlはプロダクト上敷です。 参照: Rockchip_Developer_Guide_Automotive_Camera.pdf。

## 2.3.6 AVMサラウンドビュー {#236-avm-surround-view}

RK3588Mは4カメラまたは8カメラAVM、デフォルト4カメラをサポートしています。 Camera360 および Common/product デバイスのディレクトリに存在するコードです。 古いAPKは、avm_settings.xmlを介してカメラID調整を可能にします. BOARD_CAMERA360_SUPPORTは、AVM を有効/無効化します。 参照: Rockchip_Developer_Guide_Around_View_Monitor_CN.pdf。

```text
packages/apps/Camera360/
device/rockchip/common/
device/rockchip/rk3588/
packages/apps/Camera360/AppData_rk/avm_settings.xml
```

```xml
<?xml version="1.0"?>
<rk_avm_algo>
<camera>
<camera_number>4</camera_number>
<car_model>/data/AppData_rk/Content/models/ferrari.dae</car_model>
<calib_result>/data/AppData_rk/output</calib_result>
<file_content>/data/AppData_rk/Content</file_content>
<camera1>
<dev_id>0</dev_id>
</camera1>
<camera2>
<dev_id>1</dev_id>
</camera2>
<camera3>
<dev_id>2</dev_id>
</camera3>
<camera4>
<dev_id>3</dev_id>
</camera4>
</camera>
</rk_avm_algo>
```

```make
BOARD_CAMERA360_SUPPORT := true
```

## 2.3.7 カーネル初期の逆転 {#237-kernel-early-reversing}

RK3588M は、Android がデフォルトで起動する前にカーネルのリバースを終了します。実際の製品は、シナリオに従ってトリガーします。 次のオプションを有効にし、DTS で video_port/plane を選択します。 YUVカメラのみがRAW、DVP、MIPI以外のカメラで対応しています。 カーネルはストリームを解釈するので、EVS HALは入手できません。これらの実装は、このリリースで相互に排他的です。 カーネルモードは、EVSがより速く始まります。 共存はここに配信されません。 参照: Rockchip_Android_Fast_Reverse_Image_System_Developer_Guide_CN.pdf。

```text
kernel/drivers/video/rockchip/vehicle/
kernel/drivers/phy/rockchip/
kernel/drivers/gpu/drm/rockchip/
```

```text
CONFIG_ROCKCHIP_DRM_DIRECT_SHOW=y
CONFIG_VIDEO_REVERSE_IMAGE=y
```

```dts
vehicle,crtc_name = "video_port3";
vehicle,plane_name = "Esmart3-win0";
```

## 3.1 DTSの設定 {#31-dts-configuration}

ハードウェアに合ったボードDTSを選択します。 RK3588M V10は1つのPMICを使用します;V20/V21/V22は2つを使用します。 デフォルト: V10には6つのROHMディスプレイ、NVP6188 4カメラ、PCIe Wi-Fi、RK3308オーディオ、カネルの逆転。 V20はWi-FiをSDIOに変更します。 V21 / V22は4つのROHMディスプレイをタッチ、MAX96712 4カメラ、PCIe Wi-Fi、RK3308オーディオ、EVSの反転を使用します。 RK3576M V10は接触、MAX96712 4のカメラ、PCIe Wi-Fi、RK2118の可聴周波、EVSの逆転を用いる3つのMAXIMの表示を使用します。

```text
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-v10.dts
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-v20.dts
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-v21.dts
kernel/arch/arm64/boot/dts/rockchip/rk3588-vehicle-evb-v22.dts
kernel/arch/arm64/boot/dts/rockchip/rk3576-vehicle-evb-v10.dts
```

娘カードは交換できます。 RK3576M ディスプレイ SERDES を MAXIM から ROHM に変更するには、下記の内容を変更してください。 ハードウェアの他のモジュールを同様に構成します。

```diff
--- a/arch/arm64/boot/dts/rockchip/rk3576-vehicle-evb-v10.dts
+++ b/arch/arm64/boot/dts/rockchip/rk3576-vehicle-evb-v10.dts
@@ -8,7 +8,7 @@
#include "rk3576-vehicle-evb.dtsi"
#include "rk3576-vehicle-evb-v10-nca9539-io-expander.dtsi"
-#include "rk3576-vehicle-serdes-mfd-display-maxim.dtsi"
+#include "rk3576-vehicle-serdes-mfd-display-rohm.dtsi"
#include "rk3576-vehicle-evb-maxim-max96712-dphy0.dtsi"
#include "rk3576-android.dtsi"
```

## 3.2独立した表示構成 {#32-independent-display-configuration}

画面カウントとインターフェイスのEVBとは異なる場合があります。 パッチは6つのディスプレイを4つに減らします。 モード:0=Noneはスクリーン、1 =スライスのステッチ スクリーン、2=Presentationの使用独立したスクリーンを映します。 コネクタは内部登録コネクタの個数です。 プレゼンテーションには、Type/TypeIdのみが必要です。その他の設定は不要です。 ソースは、この選択されたコネクタを分割画面表示に呼び出します。 文字要素名 DsiplayMode が保持されます。 ソースの「DrmHwc2多屏拼接异显功能说明.pd」をさらに詳しく説明しています。

```diff
--- a/rk3588m_u/HwComposerEnv-multidisplay.xml
+++ b/rk3588m_u/HwComposerEnv-multidisplay.xml
@@ -31,8 +31,7 @@
| 3840 | 1920 | - FbWidth = 5760
- ConnectorCnt = 4
-->
- <DsiplayMode Mode="2" FbWidth="0" FbHeight="0" ConnectorCnt="2">
- <Connector>
+ <DsiplayMode Mode="2" FbWidth="0" FbHeight="0" ConnectorCnt="0">
<!--
Example 1 - Slicing-6x1 1920x1080:
Type-TypeId can be obtained through the following process:
@@ -74,28 +73,5 @@
Type-TypeId = DSI-1
Type-TypeId = DSI-2
-->
- <Type>DP</Type>
- <TypeId>1</TypeId>
- <SrcX>0</SrcX> <!-- Framebuffer x 0ffset -->
- <SrcY>0</SrcY> <!-- Framebuffer y 0ffset -->
- <SrcW>0</SrcW> <!-- Framebuffer Width -->
- <SrcH>0</SrcH> <!-- Framebuffer Height-->
- <DstX>0</DstX> <!-- unuse , reserved -->
- <DstY>0</DstY> <!-- unuse , reserved -->
- <DstW>0</DstW> <!-- unuse , reserved -->
- <DstH>0</DstH> <!-- unuse , reserved -->
- </Connector>
- <Connector>
- <Type>eDP</Type>
- <TypeId>1</TypeId>
- <SrcX>0</SrcX> <!-- Framebuffer x 0ffset -->
- <SrcY>0</SrcY> <!-- Framebuffer y 0ffset -->
- <SrcW>0</SrcW> <!-- Framebuffer Width -->
- <SrcH>0</SrcH> <!-- Framebuffer Height-->
- <DstX>0</DstX> <!-- unuse , reserved-->
- <DstY>0</DstY> <!-- unuse , reserved-->
- <DstW>0</DstW> <!-- unuse , reserved-->
- <DstH>0</DstH> <!-- unuse , reserved-->
- </Connector>
</DsiplayMode>
</HwComposerEnv>
```

## 3.3 Androidボードの設定 {#33-android-board-configuration}

BoardConfig.mkはEVBモジュールに一致しなければなりません。 スクリプトは、PRODUCT_KERNEL_DTS に従って異なるファイルをコピーします。製品は同じアプローチに従うかもしれません。 ソース例は、V21 HWC と EVS ファイル/ MAX96712-TXD を選択しました。そうしないと、デフォルトの HWC と V20/NVP6188-AHD ファイルを選択します。 V21 をビルドするには、DTS と SDIO Wi-Fi フラグメントを PCIe フラグメントに置き換えます。 このガイドがAndroid14の場合であっても、例えばandroid-11.configを保持します。 意図したソースブランチに対してそれを検証します。

```make
ifeq ($(strip $(PRODUCT_KERNEL_DTS)), rk3588-vehicle-evb-v21)
PRODUCT_COPY_FILES += $(LOCAL_PATH)/HwComposerEnv-four-multidisplay.xml:vendor/etc/HwComposerEnv-multidisplay.xml
PRODUCT_PROPERTY_OVERRIDES += persist.vendor.rockchip.evs.cam=MAX96712-TXD
PRODUCT_COPY_FILES += $(LOCAL_PATH)/evs/evs_configuration_v21.xml:$(TARGET_COPY_OUT_VENDOR)/etc/automotive/evs/evs_configuration_override.xml
else
PRODUCT_COPY_FILES += $(LOCAL_PATH)/HwComposerEnv-multidisplay.xml:vendor/etc/HwComposerEnv-multidisplay.xml
PRODUCT_PROPERTY_OVERRIDES += persist.vendor.rockchip.evs.cam=NVP6188-AHD
PRODUCT_COPY_FILES += $(LOCAL_PATH)/evs/evs_configuration_v20.xml:$(TARGET_COPY_OUT_VENDOR)/etc/automotive/evs/evs_configuration_override.xml
endif
```

```diff
diff --git a/rk3588m_u/BoardConfig.mk b/rk3588m_u/BoardConfig.mk
index 5978929..d7e278a 100755
--- a/rk3588m_u/BoardConfig.mk
+++ b/rk3588m_u/BoardConfig.mk
@@ -39,8 +39,8 @@ ifeq ($(strip $(BOARD_USES_AB_IMAGE)), true)
endif
PRODUCT_UBOOT_CONFIG := rk3588-ab
-PRODUCT_KERNEL_DTS := rk3588-vehicle-evb-v20
-PRODUCT_KERNEL_CONFIG := rockchip_defconfig android-11.config sdio_wifi_cywdhd.config
+PRODUCT_KERNEL_DTS := rk3588-vehicle-evb-v21
+PRODUCT_KERNEL_CONFIG := rockchip_defconfig android-11.config pcie_wifi_infineon.config
PRODUCT_KERNEL_CONFIG += rk3588_vehicle.config
```

## 3.4 マルチユーザー構成 {#34-multiuser-configuration}

製品のCar-serviceオーバーレイは、マルチユーザーアクセシビリティ、最大占有率カウント、および display-to-occupantバインディングを設定します。 display_settings.xml は、各画面名とバックライトを設定します。 すべての二次表示を含む:その名前、例えばport:4はconfig_occupant_display_mappingのdisplayPortと同じIDを使用しなければ、表示が見つかりません。 どちらも、任意のIDではなく、dumpsys displayで示されているアドレスから、例えばaddress{port=3}が来る必要があります。 backlightPath は DTS にマッチしなければなりません。 ソースは、DSI の例として /sys/class/backlight/dp2lvds_backlight0/brightness を与えます。 init.car.rc で、すべてのバックライトノードの所有権を付与します。

```text
device/rockchip/rk3588/rk3588m_u/overlay/packages/services/Car/service/res/values/config.xml
device/rockchip/common/display_settings.xml
device/rockchip/rk3588/rk3588m_u/init.car.rc
```

```text
on boot
# backlight
chown system system /sys/class/backlight/backlight/brightness
chown system system /sys/class/backlight/dp2lvds_backlight0/brightness
chown system system /sys/class/backlight/dp2lvds_backlight1/brightness
chown system system /sys/class/backlight/dsi2lvds_backlight1/brightness
chown system system /sys/class/backlight/edp2lvds_backlight0/brightness
chown system system /sys/class/backlight/edp2lvds_backlight1/brightness
```

ユーザのsdcardディレクトリは /mnt/pass_through/{userId}/emulated/{userId} です。

## 3.5 マルチユーザデバッグ {#35-multiuser-debugging}

ユーザとカーサービスを点検し、車両入力をシミュレートするVHALイベントを注入します。

```sh
pm list users
dumpsys car_service
dumpsys car_service inject-vhal-event {Vhal_prop_ID} {Vhal_prop_value}
```

## 3.6 データファイルシステム {#36-data-filesystem}

ext4 と f2f を慎重に評価します。SDK のデフォルトは、データに対して f2fs に値します。 ソースは、https://blog.csdn.net/weixin_43245753/article/details/124427177 をリンクし、この ext4 の例を提供します。 これらの変更は、フォーマット/暗号化/チェックポイントの動作に影響します。データをバックアップし、フラッシュする前に製品を検証します。 更新 Recovery.fstab 余りに, または回復.fstab_AB A/B ファームウェアの. ソースの差分ラベルは、rk3588_sとrk3588m_uを混合します。歴史的な例として保持され、別の製品に対する正しいターゲットの主張ではありません。

```diff
device/rockchip/common$ git diff
diff --git a/scripts/fstab_tools/fstab.in b/scripts/fstab_tools/fstab.in
index 6e78b00..a658332 100755
--- a/scripts/fstab_tools/fstab.in
+++ b/scripts/fstab_tools/fstab.in
@@ -20,6 +20,6 @@ ${_block_prefix}system_ext /system_ext ext4 ro,barrier=1 ${_flags},first_stage_
# For sdmmc
/devices/platform/${_sdmmc_device}/mmc_host* auto auto defaults voldmanaged=sdcard1:auto
# Full disk encryption has less effect on rk3326, so default to enable this.
-/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065 latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,quota,formattable,reservedsize=128M,checkpoint=fs
+#/dev/block/by-name/userdata /data f2fs noatime,nosuid,nodev,discard,reserve_root=32768,resgid=1065 latemount,wait,check,fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized,quota,formattable,reservedsize=128M,checkpoint=fs
# for ext4
-#/dev/block/by-name/userdata /data ext4 discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1 latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M,checkpoint=block
+/dev/block/by-name/userdata /data ext4 discard,noatime,nosuid,nodev,noauto_da_alloc,data=ordered,user_xattr,barrier=1 latemount,wait,formattable,check,fileencryption=software,quota,reservedsize=128M,checkpoint=block
```

```diff
device/rockchip/rk3588$ git diff
diff --git a/rk3588_s/recovery.fstab b/rk3588m_u/recovery.fstab
index 7532217..cf789ac 100755
--- a/rk3588_s/recovery.fstab
+++ b/rk3588_s/recovery.fstab
@@ -7,7 +7,7 @@
/dev/block/by-name/odm /odm ext4 defaults defaults
/dev/block/by-name/cache /cache ext4 defaults defaults
/dev/block/by-name/metadata /metadata ext4 defaults defaults
-/dev/block/by-name/userdata /data f2fs defaults defaults
+/dev/block/by-name/userdata /data ext4 defaults defaults
/dev/block/by-name/cust /cust ext4 defaults defaults
/dev/block/by-name/custom /custom ext4 defaults defaults
/dev/block/by-name/radical_update /radical_update ext4 defaults
```

## 3.7 ユーザモードの削除 {#37-removing-multiuser-mode}

Step1: device/rockchip/common/car/packages_car.mk では、ヘッドレスシステムユーザモードを無効にします。

```diff
diff --git a/car/packages_car.mk b/car/packages_car.mk
index 458afa9..a580f50 100644
--- a/car/packages_car.mk
+++ b/car/packages_car.mk
@@ -79,7 +79,7 @@ PRODUCT_SYSTEM_DEFAULT_PROPERTIES += \
# Enable headless system user mode
PRODUCT_SYSTEM_DEFAULT_PROPERTIES += \
- ro.fw.mu.headless_system_user?=true
+ ro.fw.mu.headless_system_user?=false
# Enable user pre-creation
PRODUCT_SYSTEM_DEFAULT_PROPERTIES += \
```

Step2: 下記のカーサービスオーバーレイでenablePassengerSupportとenableProfileUserAssignmentForMultiDisplayを無効にします。 Step1～2以降、複数の画面が独立して表示されますが、1つのユーザーをシェアします。 異なる画面は、同じアプリケーションのインスタンスを分離しない、異なるアプリケーションを開くことができます。 代わりにスクリーンをミラーリングするには、step3–4を適用します。

```text
device/rockchip/common/car/overlay/packages/services/Car/service/res/values/config.xml
```

```diff
diff --git a/car/overlay/packages/services/Car/service/res/values/config.xml b/car/overlay/packages/services/Car/service/res/values/config.xml
index b33e8664..e0ee6213 100644
--- a/car/overlay/packages/services/Car/service/res/values/config.xml
+++ b/car/overlay/packages/services/Car/service/res/values/config.xml
@@ -101,11 +101,11 @@
<!-- Configuration to enable passenger support.
If this is set to true and there is a passenger display, a user can
login to the passenger
display and use it as a normal Android user. -->
- <bool name="enablePassengerSupport">true</bool>
+ <bool name="enablePassengerSupport">false</bool>
<!-- Enable profile user assignment per each CarOccupantZone for per
display android user
assignments. This feature is still experimental. -->
- <bool name="enableProfileUserAssignmentForMultiDisplay" translatable="false">true</bool>
+ <bool name="enableProfileUserAssignmentForMultiDisplay" translatable="false">false</bool>
<!-- A name of a camera device that provides the rearview through EVS
service -->
<string name="config_evsRearviewCameraId" translatable="false">0</string>
```

Step3: 二次表示は、通常、SecondaryBottomSystemBarを持っています。 乗客のSystemUIの積み過ぎのconfig_enableBottomSystemBarを無効にして下さい。

```text
device/rockchip/common/car/overlay/packages/services/Car/car_product/rro/CarSystemUIPassengerRRO/res/values/config.xml
```

```diff
diff --git a/car/overlay/packages/services/Car/car_product/rro/CarSystemUIPassengerRRO/res/values/config.xml b/car/overlay/packages/services/Car/car_product/rro/CarSystemUIPassengerRRO/res/values/config.xml
index dd7d86b9..a1932cf7 100644
--- a/car/overlay/packages/services/Car/car_product/rro/CarSystemUIPassengerRRO/res/values/config.xml
+++ b/car/overlay/packages/services/Car/car_product/rro/CarSystemUIPassengerRRO/res/values/config.xml
@@ -18,6 +18,5 @@
<bool name="config_enableTopSystemBar">false</bool>
<bool name="config_enableLeftSystemBar">false</bool>
<bool name="config_enableRightSystemBar">false</bool>
- <bool name="config_enableBottomSystemBar">true</bool>
+ <bool name="config_enableBottomSystemBar">false</bool>
</resources>
```

Step4: 二次的な家を取除き、デフォルトの独立した二次スクリーンを映し出された出力に転換して下さい。 ソースパッチのpackages_car.mkからMultiDisplaySecondaryHomeTestLauncherを削除します。

```diff
diff --git a/car/packages_car.mk b/car/packages_car.mk
index 6c820a44..e77e75ce 100644
--- a/car/packages_car.mk
+++ b/car/packages_car.mk
@@ -164,7 +164,7 @@ PRODUCT_PACKAGES += \
libcarservicehelperjni \
com.android.car.procfsinspector \
com.android.permission \
- MultiDisplaySecondaryHomeTestLauncher \
+ # MultiDisplaySecondaryHomeTestLauncher \
# RROs
PRODUCT_PACKAGES += \
```

{% endraw %}
