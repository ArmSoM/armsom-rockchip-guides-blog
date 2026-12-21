---
title: Rockchip Android 自動車開発
description: RockchipAndroid自動車構成:マルチディスプレイとユーザー、システムUI、VHAL、車両ダミー、AAOSオーディオ。 SDK固有の洞窟とのプラットフォーム参照。
excerpt: RockchipAndroid自動車構成:マルチディスプレイとユーザー、システムUI、VHAL、車両ダミー、AAOSオーディオ。 SDK固有の洞窟とのプラットフォーム参照。
translation_key: 247-rockchip-android-automotive
slug: 247-rockchip-android-automotive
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

# Rockchip Android 自動車開発

ソース:RockchipAndroid自動車開発者ガイド、RK-KF-YF-792、V1.1.0、21ページ、中国語のみ; このリビジョン更新表示構成。 ラベルは英語である実際の中国系建築図を使用しています。 これらは、ArmSoMハードウェア/車両テストではなく、Rockchip SDKの設定例です。 コマンドとパッチは実行されていない。 ドライバー・ディストリビューションルール、パワー・ポリシー、車両統合には製品固有の安全検証が必要です。例は生産承認ではありません。

Android Automotiveは、プリインストールされたIVIアプリケーションとオプションの2分の1分の1のAndroidアプリを実行しているAndroidプラットフォームです。 無料のコードは、コア情報機能を提供します。 実装者は、一般的なAndroidフレームワーク、言語、APIがより広い開発者エコシステムを再利用しながら、製品をカスタマイズできます。 Androidのフォークや並列プラットフォームではありません。携帯電話/タブレットでリポジトリ/コードを共有し、セキュリティ、互換性、ツーリング、およびインフラストラクチャを10年以上開発し、車両固有の要件/フィードを追加して、フルスタック情報処理プラットフォームを形成します。 ガイドは機能と構成を文書化します。

| チップ | カーネル | アンドロイド |
| --- | --- | --- |
| RK3588 | 5.10 | 12 |
| RK3588/RK3576 | 6.1 | 14 |

## 1 AAOSプラットフォーム {#1-aaos-platform}

タブレットSDKは、AOSPを使用しています。自動車SDKは、Googleの自動車UI、差別化されたドライバ/パッセンジャー権限、複数のディスプレイ/タッチ/バックライト、オーディオゾーン、クラスターサポートでAAOSを使用します。 一部のクラスターパッチはRedmineを通じて供給されました。 運転席と複数の乗客を独立して操作することを可能にします。 上部のインターフェースは、標準のGoogle APIです。参照:https://source.android.com/docs/devices/automotive. Car APIには、CarSensorManagerが含まれています。サポートされたAPIはパッケージ/サービス/車/車載ライブラリに住んでいます。 CarService:packages/services/Car/; 車APK:packages/apps/Car/;車HAL OEM-propertyインターフェイス:ハードウェア/インターフェイス/自動車/車両/車/。

![車両HALとAAOSアーキテクチャ](/docs/rockchip-android-automotive/images/aaos-architecture.webp)

車両HALとAAOSアーキテクチャ - 元のソース図、PDFページ4(CN)。

## 2.1 ヘッドレスマルチユーザーモード {#21-headless-multiuser-mode}

デフォルトSDKは、異なるユーザーで同じアプリを含む独立したディスプレイ/タッチ制御と独立したアプリで、最大5人の乗客をサポートしています。 device/rockchip/common/car/packages_car.mk でヘッドレスシステムユーザモードを有効にします。 参考:https://source.android.google.cn/docs/devices/admin/multi-user?hl=zh-cn#android-automotive-multi-user.

```make
PRODUCT_SYSTEM_DEFAULT_PROPERTIES += \
    ro.fw.mu.headless_system_user?=true
```

## 2.2 ユーザを有効にする {#22-enable-users}

2つのCarService booleansをtrueに設定します。 フレームワークの上限と同時に実行中のユーザ数は、両方9です。これは6つの占有/表示ゾーンとは異なるものです。 パスは、一般的なもののないAndroid14フレームワークパスを含むAndroidバージョンごとに保存されます。

| 設定 | アンドロイド14 | アンドロイド12 |
| --- | --- | --- |
| 車両サービス | device/rockchip/common/car/overlay/packages/services/Car/service/res/values/config.xml | device/rockchip/rk3588/rk3588m_car/overlay/packages/services/Car/service/res/values/config.xml |
| フレームワーク | device/rockchip/car/overlay/frameworks/base/core/res/res/values/config.xml | device/rockchip/rk3588/rk3588m_car/overlay/frameworks/base/core/res/res/values/config.xml |

```xml
<bool name="enablePassengerSupport">true</bool>
<bool name="enableProfileUserAssignmentForMultiDisplay" translatable="false">true</bool>
<integer name="config_multiuserMaximumUsers">9</integer>
<integer name="config_multiuserMaxRunningUsers">9</integer>
```

## 2.3 入居者とディスプレイ {#23-occupants-and-displays}

上記 CarService config.xml パスを使用して、占有ゾーンと表示割り当てを行います。 ゾーンごとに、occupantZoneId が一意に署名しました。 occupantTypeは、キャラチャントゾーンマネージャです。OCCUPANT_TYPE_*(DRIVER、FRONT_PASSENGER、REAR_PASSENGER)。 seatRowはシート列です。 seatSideは左/中央右(ソースtypo rgith)、または左/右ドライブ中立性のためのドライバ/センター/ oppositeDriverです。 ハンドリングが未指定の場合、左手ドライブは左にドライバーを想定しています。 割り当てられたら、DEFAULT_DISPLAYはドライバーの地帯に常に属しなければ。

```xml
<string-array translatable="false" name="config_occupant_zones">
<item>occupantZoneId=0,occupantType=DRIVER,seatRow=1,seatSide=driver</item>
<!--
<item>occupantZoneId=1,occupantType=DRIVER,seatRow=1,seatSide=driver</item> -->
<item>occupantZoneId=1,occupantType=FRONT_PASSENGER,seatRow=1,seatSide=oppositeDriver</item>
<item>occupantZoneId=2,occupantType=REAR_PASSENGER,seatRow=2,seatSide=left</item>
<item>occupantZoneId=3,occupantType=REAR_PASSENGER,seatRow=2,seatSide=right</item>
<item>occupantZoneId=4,occupantType=REAR_PASSENGER,seatRow=3,seatSide=left</item>
<item>occupantZoneId=5,occupantType=REAR_PASSENGER,seatRow=3,seatSide=right</item>
</string-array>
<string-array translatable="false" name="config_occupant_display_mapping">
<item>displayPort=0,displayType=MAIN,occupantZoneId=0</item>
<item>displayPort=1,displayType=MAIN,occupantZoneId=1</item>
<!--
<item>displayPort=1,displayType=INSTRUMENT_CLUSTER,occupantZoneId=0</item> -->
<item>displayPort=2,displayType=MAIN,occupantZoneId=2</item>
<item>displayPort=3,displayType=MAIN,occupantZoneId=3</item>
<item>displayPort=4,displayType=MAIN,occupantZoneId=4</item>
<item>displayPort=5,displayType=MAIN,occupantZoneId=5</item>
</string-array>
```

displayPortは、ダンプsysディスプレイからユニークな物理的なポートIDです。 任意displayUniqueIdも発見されています。 VirtualDisplay IDにはバーチャルがあります。<package>:<ID> クラスタのフォームと必要です。 displayTypeは、MAINやINSTRUMENT_CLUSTERなどのCarworkingZoneManager.DISPLAY_TYPE_*を使用しています。 occupantZoneIdは、ゾーンに戻ってリンクします。 ダンプsysのカーサービスが占有/表示および占有/ユーザー関係、利用可能なゾーンとAudioZone構成をexposes 。 pmリストユーザーはUserInfoカウント/状態を表示します。 ダンプsysのユーザーは、名前、状態、権限、開始時刻、制限、表示結合を示します。

```sh
dumpsys display
dumpsys carservice
pm list users
dumpsys user
```

## 2.4 HWCディスプレイ構成 {#24-hwc-display-configuration}

RK3588は4ビデオポートとデフォルトto4スクリーンです。 RK3576は3ports/3screensを持っています。 RK3588 6スクリーンモードは、RKDocs/common/display/Rockchip_Developer_Guide_Android_Car_MultiDisplay_CN.pdfで説明されたHWCのステッチされたマルチディスプレイを使用します。 デフォルトプライマリ DSI と拡張 eDP/HDMI-A はハードウェアにマッチしなければなりません。vendor.hwc.device.primary は、実際のプライマリインターフェイスの名前を付ける必要があります。それ以外の場合は起動アニメーションのタイミングとマルチディスプレイのパフォーマンスが苦しむ必要があります。 チップの例は同じプロパティを使用します。

```make
PRODUCT_PROPERTY_OVERRIDES += vendor.hwc.device.primary=DSI
PRODUCT_PROPERTY_OVERRIDES += vendor.hwc.device.extend=HDMI-A,eDP
```

## 2.5 バックライトと明るさ API {#25-backlights-and-brightness-apis}

display_settings.xmlは表示ID/バックライトパスを定義します。デフォルトはEVBに一致し、製品のために適応する必要があります。 以下に、識別子1はポートID,0に固有のIDに名前を一致させます。 ポートを取得する:* またはローカル:* ダンプsys ディスプレイまたはダンプsys SurfaceFlinger から; ID は displayPort/displayUniqueId または CarOccupantZoneService で config_occupant_display_mapping にマッチしなければならず、表示が見つかりません。 backlightPathは、その画面とDTSに一致しなければなりません。 DSIの例は、/sys/class/backlight/backlight/brightnessです。 ソースポート4パスedp2lvds_backligh1は、後者の許可例に存在するtを欠いています。 ソースの一貫性として保持されます。

| バリアント | display_settings.xml |
| --- | --- |
| デフォルト | device/rockchip/common/display_settings.xml |
| RK3588アンドロイド12 | device/rockchip/rk3588/rk3588m_car/display_settings.xml |
| RK3588アンドロイド14 | device/rockchip/rk3588/rk3588m_u/displays/display_settings.xml |
| RK3576アンドロイド14 | device/rockchip/rk3576/rk3576m_u/displays/display_settings.xml |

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
backlightPath="/sys/class/backlight/edp2lvds_backlight0/brightness"
/>
<display
name="port:2"
shouldShowSystemDecors="true"
shouldShowIme="true"
forcedDensity="160"
backlightPath="/sys/class/backlight/dsi2lvds_backlight1/brightness"
/>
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

init.rc のバックライトノードのシステム所有権を付与します。 その他の表示設定は、フレームワーク/ベース/サービス/コア/ java/com/android/server/wm/DisplayWindowSettingsProvider.java でGoogleによって定義されます。参照:https://source.android.google.cn/docs/core/display/multi_display/recommended-practices?hl=zh-cn#windowing.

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

システムレベルの DisplayManager API は、システム権限を必要とし、ContentProvider への変更を同期させる。マルチユーザーと同一の動作を行う。 ソース参照は、パッケージ/アプリ/車/設定/src/com/android/car/settings/qc/BrightnessSlider.javaです。

```java
DisplayManager mDisplayManager =
context.getSystemService(DisplayManager.class);
//参考代码
packages/apps/Car/Settings/src/com/android/car/settings/qc/BrightnessSlider.java
//设置亮度
float linearFloat = BrightnessSynchronizer.brightnessIntToFloat(linear);
mDisplayManager.setBrightness(displayId, linearFloat);
//获取亮度
float linearFloat = mDisplayManager.getBrightness(displayId);
int linear = BrightnessSynchronizer.brightnessFloatToInt(linearFloat);
```

活動レベルの明るさは0–1であり、出口のシステム値に逆転させる現在の活動だけに影響を与えます;multiuserはこの変更しません。 アクティビティの DisplayId が実際のターゲットであることを確認します。一般的なコンテキストは、間違った表示を参照できます。 設定。システム明るさは0〜255で、システム特権を必要とします。 AAOSマルチユーザーなしでは、非プライマリ画面を調整することはできません。 値の前に手動モードを設定します。 ソース識別子 birghtessValue は、スペルミスと保持されます。

```java
//获取当前Activity亮度(0-1)
float brightness = getWindow().getAttributes().screenBrightness;
//设置当前Activity亮度(0-1)
Window window = getWindow();
WindowManager.LayoutParams lp = window.getAttributes();
lp.screenBrightness = (float)brightness;
window.setAttributes(lp);
```

```java
//获取当前系统亮度（0-255）
Settings.System.getIntForUser(mContext.getContentResolver(),
Settings.System.SCREEN_BRIGHTNESS, defValue, userId);
//设置当前系统亮度
//设置系统背光模式为手动调节
Settings.System.putIntForUser(mContext.getContentResolver(),
Settings.System.SCREEN_BRIGHTNESS_MODE,
Settings.System.SCREEN_BRIGHTNESS_MODE_MANUAL, userId);
//设置系统背光亮度
Settings.System.putIntForUser(mContext.getContentResolver(),
Settings.System.SCREEN_BRIGHTNESS, birghtessValue, userId);
```

## 2.6 入力/表示協会 {#26-inputdisplay-associations}

物理的な港は/vendor/etc/input-port-associations.xmlの表示が付いている入力装置を関連付けます。表示はダンプsysの表示からの表示港です;入力はダンプシスの入力からの装置の位置です。 製品ファイルとRK3588 Android14 の例のフォロー. XML要素が有効なXMLコメントではない後のソース #comments。 注釈付きソーステキストとして保持され、直接解析可能なXMLファイルではありません。

```text
device/rockchip/rk3588/rk3588m_car/input-port-associations.xml
device/rockchip/rk3588/rk3588m_u/displays/input-port-associations.xml
device/rockchip/rk3576/rk3576m_u/displays/input-port-associations.xml
```

```text
<ports>
<port display="0" input="himax-2-0048/input0" /> #DSI0 720P
<port display="1" input="ili210x-5-0041/input0" /> #EDP0 1080P
<port display="2" input="himax-6-0048/input0" /> #DSI1 720P
<port display="3" input="himax-4-0048/input0" /> #DP0 720P
<port display="241" input="ili210x-7-0041/input0" /> #EDP1 1080P
<port display="243" input="himax-8-0048/input0" /> #DP1 720P
</ports>
```

## 2.7 オーディオゾーン {#27-audio-zones}

SDKは当初4つのオーディオゾーンを設定しているため、その4つのマップされた占有者だけが、音声/ビデオを独立して再生することができます。 より多くのゾーンと実際の出力デバイス/占有マッピングを追加して、より多くの占有者のための. 下記のバージョンパスでaudio_policy_configuration.xmlとcar_audio_configuration.xmlの両方を変更します。 詳細情報:Rockchip_RK3588M_Developer_Guide_Android12_Audio_CN.md。

| バリアント | XMLファイルの両方のディレクトリ |
| --- | --- |
| RK3588アンドロイド12 | デバイス/ロックチップ/ rk3588/rk3588m_car/ |
| RK3588アンドロイド14 | 装置/ロックの破片/rk3588/rk3588m_u/audio/ |
| RK3576アンドロイド14 | 装置/ロックの破片/rk3576/rk3576m_u/audio/ |

## 2.8 ホットプラグ {#28-hotplug}

Rockchip AAOSは、ディスプレイのホットプラグをサポートしています。 マルチユーザーモードでは、同じインタフェースタイプの占有表示を解除し、再接続します(HDMI/eDP/DP/MIPIなど)は、以前のユーザー/構成を保存し、オープンアプリケーションスタックを復元します。

## 2.9 ストレージ {#29-storage}

マルチユーザーマウントは、シングルユーザーとFUSEと異なるため、シェルにアクセスできないパスがいくつかあります。 AAOSは、FUSEパススルーを/mnt/pass_through/で有効化し、繰り返したユーザースペース/カーネルの移行を削減します。 Environment.getExternalStorageDirectory()は、シェルアクセスできない/storage/emulated/{userid}を、シェルパスとして/mnt/userid/emulated/{userid}を返し、シェルパスとして与えます。 外部 USB ストレージは、MediaProvider API:mount /mnt/pass_through/{userId}/{UID}{userId}、アプリパス /storage/{UUID}{userId} を介してすべてのユーザーにご利用いただけます。 ソースのuseridプレースホルダーのスペルとコンカテーションを保存し、実際のマウントを確認します。 参照:https://source.android.google.cn/docs/core/storage?hl=zh-cnおよびhttps://www.kernel.org/doc/html/latest/filesystems/fuse.html.

## 2.10–2.12 ユーザー権限、プリインストールおよびUX制限 {#210212-user-permissions-preinstalls-and-ux-restrictions}

packages/services/Car/car_product/overlay/frameworks/base/core/res/res/xml/config_user_types.xml での呼び出し、工場出荷時リセット、アプリインストールなどのユーザー機能を設定します。 詳細情報:https://source.android.google.cn/docs/devices/admin/multi-user?hl=zh-cn#user_types. すべてのシステムパッケージは、ユーザの回復/起動時間とメモリを削減するために、すべてのユーザータイプに適していません。 構成:packages/services/Car/car_product/build/preinstalled-packages-product-car-base.xml;参照:https://source.android.google.cn/docs/core/permissions/preinstalled-packages?hl=zh-cn#base.

UX制限段落は、運転中や駐車/出金時に制限なしのドライバーが「表示可能」と文字通り述べています。他の席は制限がありません。 見出しは、UX制限を懸念し、その言葉遣いが曖昧になっている:移動中に制限されていないドライバーの相互作用のための許可としてそれを扱いません。 device/rockchip/common/car/overlay/packages/services/Car/service/res/xml/car_ux_restrictions_map.xmlのプロダクト条件を構成し、運転の安全を検証して下さい。 参考:https://source.android.google.cn/docs/automotive/driver_distraction/guidelines?hl=zh_cn.

## 2.13 障がいのあるマルチユーザを、ミラーリング可能にして下さい {#213-disable-multiuser-and-enable-mirroring}

device/rockchip/common/car/packages_car.mk で ro.fw.mu.headless_system_user=false を設定し、Android12/14 CarService config.xml パスで両方の CarService booleans false を §2.2 から設定します。 複数表示は、マルチユーザを無効化した後にデフォルトで独立しています。 ミラーリングには、以下のバージョン固有の変更を適用します。バージョンは両方とも併用できません。

```make
PRODUCT_SYSTEM_DEFAULT_PROPERTIES += \
    ro.fw.mu.headless_system_user?=false
```

```xml
<bool name="enablePassengerSupport">false</bool>
<bool name="enableProfileUserAssignmentForMultiDisplay" translatable="false">false</bool>
```

Android12:packages/apps/Car/Launcher/AndroidManifest.xmlの二次ホームの意図フィルターを補完し、packages/apps/Car/SystemUI/res/values/config.xmlでconfig_enableBottom2SystemBarを無効にします。

```diff
diff --git a/AndroidManifest.xml b/AndroidManifest.xml
index c7078b89..cf3d8235 100644
--- a/AndroidManifest.xml
+++ b/AndroidManifest.xml
@@ -126,11 +126,11 @@
android:exported="true"
android:enabled="true"
android:configChanges="orientation|screenSize|smallestScreenSize|screenLayout|colorMode|density">
- <intent-filter>
+ <!--<intent-filter>
<action android:name="android.intent.action.MAIN" />
<category
android:name="android.intent.category.SECONDARY_HOME" />
<category android:name="android.intent.category.DEFAULT"
/>
- </intent-filter>
+ </intent-filter>-->
</activity>
<service
android:name=".homescreen.audio.telecom.InCallServiceImpl"
android:permission="android.permission.BIND_INCALL_SERVICE"
```

```diff
diff --git a/res/values/config.xml b/res/values/config.xml
index 6b2ffe1f..f8c44cfa 100644
--- a/res/values/config.xml
+++ b/res/values/config.xml
@@ -31,7 +31,7 @@
<bool name="config_enableLeftSystemBar">false</bool>
<bool name="config_enableRightSystemBar">false</bool>
<bool name="config_enableBottomSystemBar">true</bool>
- <bool name="config_enableBottom2SystemBar">true</bool>
+ <bool name="config_enableBottom2SystemBar">false</bool>
<!-- Configure the type of each system bar. Each system bar must have
a unique type. -->
<!-- STATUS_BAR = 0-->
```

アンドロイド14:config_localDisplaysMirrorContent = trueをpackages/services/Car/car_product/overlay/frameworks/base/core/res/res/values/config.xmlで設定し、packages_car.mkからマルチディスプレイ二次ホームテストランチャーを削除します。 ソースは、PRODUCT_PACKAGES行を続けて makefile エントリにコメントします。 実際のツリーの構文を作る結果を確認します。

```diff
diff --git a/car_product/overlay/frameworks/base/core/res/res/values/config.xml b/car_product/overlay/frameworks/base/core/res/res/values/config.xml
index 59053739cc..c38c29eecb 100644
--- a/car_product/overlay/frameworks/base/core/res/res/values/config.xml
+++ b/car_product/overlay/frameworks/base/core/res/res/values/config.xml
@@ -23,7 +23,7 @@
<!-- The dreams feature (screensavers) is not supported in android
auto -->
<bool name="config_dreamsSupported">false</bool>
<!-- Disable local-display-mirror-content -->
- <bool name="config_localDisplaysMirrorContent">false</bool>
+ <bool name="config_localDisplaysMirrorContent">true</bool>
<!-- Enable multi-user. -->
<bool name="config_enableMultiUserUI">true</bool>
<!-- Maximum number of supported users -->
```

```diff
diff --git a/car/packages_car.mk b/car/packages_car.mk
index 6c820a44..afb91b85 100644
--- a/car/packages_car.mk
+++ b/car/packages_car.mk
@@ -164,7 +165,7 @@ PRODUCT_PACKAGES += \
libcarservicehelperjni \
com.android.car.procfsinspector \
com.android.permission \
- MultiDisplaySecondaryHomeTestLauncher \
+ #MultiDisplaySecondaryHomeTestLauncher \
```

## 3ランチャーの実装 {#3-launcher-implementation}

AAOSは、デフォルトで独立したディスプレイと異なる:Android14 config_localDisplaysMirrorContent=false フレームワーク上に配置します。 デフォルトでない表示は、SeconaryLauncher を使用します。 Android12はCarLauncherで実装し、User10としてすべての二次起動を実行します。 CarOccupantManagerを使用して、表示の実際のユーザーを取得し、そのUserIdで操作を実行します。 Android14 は、Car職業管理者がマッピングしたユーザーとして既に実行されている MultiDisplaySecondaryHomeTestLauncher を利用しているため、現在のプロセスユーザを使用します。 すべてのランチャーアクションは、現在のユーザーを考慮しなければなりません。 AOSP/AAOSアプリ API は、一般に UserId を受け入れる必要があります。 ユーザ操作やデータが矛盾する可能性がある前に、ユーザーのロック解除を待ちます。 コード:Android14パッケージ/サービス/車/テスト/マルチディスプレイ二次ホームテストランチャー、アンドロイド12パッケージ/アプリ/車/ランチャー。

## 4 システムのUIの違い {#4-systemui-differences}

Android12には1つのシステムUIプロセスがあります。CarSystemBarはpackages/apps/Car/SystemUI/res/values/config.xmlでconfig_enableBottom2SystemBar =trueで有効にされた二次バーを作成します。 Android14 は、ユーザごとに SystemUI を作成します。CarSystemBar は、オーバーレイマネージャと config_enableBottomSystemBar=true を device/rockchip/common/car/overlay/packages/services/Car/car_product/rro/CarSystemUIPassengerRRO/res/values/config.xml で使用しています。 SystemBarConfig は、通知パネル:BottomSystemBar では、ボトム通知パネルビュー仲介者が必要です。 コード:パッケージ/アプリ/カー/システムUI/src/com/android/systemui/car/systembar/SystemBarConfigs.java.

## 5 中断し、目覚め {#5-suspend-and-wake}

VMCUは、一般的に自動車の電力/周辺機器を制御しているため、AAOSはAOSPと異なる。 ダンプsys car_service の中断/再開と模倣して下さい。 ホストの中断中は、ハートビート、モデム、Wi-Fi、Bluetoothなどの不適切なウェイクソースを無効にします。 説明アーキテクチャでは、VMCU割込みがSOCを目覚めさせ、リモートエンジン始動などのリモートモデムイベントを聴くことができます。 AP が機能する処理をしている場合、モデムウェイクソースを追加します。 カーネルまたはCarPowerManagerService.java doHandleFinish() を適応させ、RTC/Wi-Fi/Ethernet/Bluetooth の二次スタンバイウェイクソースを無効にします。必要に応じて、handleWaitForVhal() の周辺機器を復元します。

SDK には、デフォルトでは power_policy.xml はありません。すべての出力はオンです。 製品のポリシーを定義する:https://source.android.com/docs/automotive/power/power_policy?hl=zh-cn;の概要:https://source.android.google.cn/docs/automotive/power?hl=zh_cn. ソースリファレンス(ただし、埋め込まれていません) https://source.android.com/static/docs/devices/automotive/images/automotive_power_deep_sleep.png?hl=zh-cn. Android14は、個々の二次表示を中断することができます。 API は、クラス名の typo を明らかにした CarPowerManster.setDisplayPowerState(displayid,false/true) として印刷されます。 ソースのトレーサビリティを保持し、実際の SDK API を確認します。 シェルフォームは以下です。

```sh
dumpsys car_service suspend
dumpsys car_service resume
dumpsys car_service set-display-state displayid false/true
```

## 6 ディスプレイ間でアプリの移動 {#6-move-apps-between-displays}

AAOSは、一般的に2つ以上のディスプレイを持っていますが、それら間の相互作用はほとんどありません。 Rockchip は、アプリのマルチフィンガースワイプマイグレーションを別の表示に追加します。 コード:services/core/java/com/android/server/wm/FingersDisplayAnimationEventListener.java; 設定:device/rockchip/common/car/config_three_fingers.xml、 /system/etc/config_three_fingers.xmlにインストール。 onPointerEventはジェスチャーを計算し、適応することができます。

```xml
<?xml version="1.0" encoding="utf-8"?>
<config>
<!-- option value:
OFF : don't use this feature
PARTIAL : only white app list can use
FULL : only black app list don't user
-->
<log-enable>true</log-enable>
<enable>PARTIAL</enable>
<finger-num>3</finger-num>
<min-swipe-distance-ratio>0.05</min-swipe-distance-ratio>
<effective-distance-ratio>0.5</effective-distance-ratio>
<white-app-lists>
<package>com.bilibili.bilithings</package>
<package>com.android.car.settings</package>
<package>android.rk.RockVideoPlayer</package>
</white-app-lists>
<black-app-lists>
<package>com.android.car.carlauncher</package>
<package>com.android.car.mapsplaceholder</package>
<package>com.android.systemui</package>
<package>com.android.permissioncontroller</package>
<package>com.android.car.developeroptions</package>
</black-app-lists>
<location>
<display>
<uniqueId>local:0</uniqueId>
<top>local:1</top>
<left>local:2</left>
<right>local:3</right>
<bottom>local:0</bottom>
</display>
<display>
<uniqueId>local:1</uniqueId>
<top>local:2</top>
<left>local:3</left>
<right>local:1</right>
<bottom>local:0</bottom>
</display>
<display>
<uniqueId>local:2</uniqueId>
<top>local:3</top>
<left>local:2</left>
<right>local:0</right>
<bottom>local:1</bottom>
</display>
<display>
<uniqueId>local:3</uniqueId>
<top>local:3</top>
<left>local:0</left>
<right>local:1</right>
<bottom>local:2</bottom>
</display>
</location>
</config>
```

| パラメータ | 意味 |
| --- | --- |
| 有効にする | 無効にオフ; PARTIALの許可リストのみ(ソースの勧告); 完全なすべてのデニリストを除く |
| 指数 | 指の数 |
| 最小スワイプ距離ラティオ | 最低のswipeのfraction;アクティブにする0.05×1080=54 |
| 効果的な距離-ratio | しきい値のコミット;0.5×1080=540、より大きい移動アプリ、より少ないリターンのアニメーション |
| ホワイトアプリ一覧 / ブラックアプリ一覧 | 許可リスト/デニズリスト |
| 位置/表示 | 物理的な整理/表示記入項目 |
| uniqueId | ソース表示ユニークID |
| 上部/下/左/右 | ターゲット 上下左右のスワイプのためのTraftId |

## 7 クラスター {#7-cluster}

ドライバーは、config_occupant_display_mapping で構成された追加のクラスター表示を占有し、起動時に CarOccupantService によって解決します。 ClusterOsDouble は VHAL コマンドを受信し、ギア、RPM、速度、冷却温度などをレンダリングします。C ClusterHomeSample 用の VirtualDisplay を提供しているため、二次アプリのクラッシュはコアのインストゥルメントデータを破壊しません。 このアプリをシンプルかつ安定的に保ちます:vehicle 値と VirtualDisplay は、複雑なコンテンツではなく、複雑なコンテンツではありません。

ClusterHomeSample は、センターの仮想表示を管理するデフォルトクラスターホームサービス UI です。 config_clusterHomeActivityをpackages/services/Car/service/res/values/config.xmlに置き換えて、別のAPKを選択してください。 .ClusterHomeActivit(yを従う)のソース値が終了します。実際のアクティビティ名を確認してください。 クラスタManager で取得した VirtualDisplay と ClusterState を使用して、サンプルに基づいて独自のナビゲーション/音楽/設定/電話 UI を実行します。 クラスターパッチのソース連絡先:zhijun.xie@rock-chips.com / tao.weng@rock-chips.com; 連絡はここに行いません。

```xml
<string name="config_clusterHomeActivity" translatable="false">com.android.car.cluster.home/.ClusterHomeActivit</string>
```

## 8 製品パッケージを削除します {#8-remove-product-packages}

RockchipのPRODUCT_REMOVE_PACKAGESマクロは、すべてのソース宣言を検索することなく、不要なPRODUCT_PACKAGESを削除します。 事例:

```make
PRODUCT_REMOVE_PACKAGES += \
    Contacts \
    Music \
    android.hardware.lights-service.rockchip
```

## 9車 ハロゲン {#9-vehicle-hal}

VHALは、整数型や変更モードの許可など、OEM導入車両の特性とメタデータを定義します。 インターフェイスは、関数を表すプロパティに読み、書き込み、購読します。 参照:https://source.android.google.cn/docs/automotive/vhal?hl=zh_cn. SDKはハードウェア/インターフェイス/自動車/車載および車ダミーのハードウェア/ロックチップ/rvcamでネイティブAAOS VHALを供給します。 このパッチで後者を有効にします。

```diff
#device/rockchip/common
diff --git a/car/pre_google_car.mk b/car/pre_google_car.mk
index d85f017a..228be91f 100644
--- a/car/pre_google_car.mk
+++ b/car/pre_google_car.mk
@@ -56,7 +56,7 @@ $(call inherit-product, device/rockchip/common/car/packages_generic_system.mk)
PRODUCT_PACKAGES += \
android.hardware.broadcastradio-service.default
-SOONG_CONFIG_rvcam_has_vhal := false
+SOONG_CONFIG_rvcam_has_vhal := true
ifneq ($(strip $(SOONG_CONFIG_rvcam_has_vhal)), true)
PRODUCT_PACKAGES += \
```

アンドロイド14は、AIDL HALとHIDL HALを交換することを推奨します。したがって、車両HALはAIDLを使用しています。 HIDLフォールバックが必要な場合は、ソースはマニフェスト、サービスパッケージ、互換性のマトリクス8と9に変更を提供します。 これは、すべてのSDKリビジョンの検証パッチではなく、ソースパッチの抜粋です。

```diff
# device/rockchip/common
diff --git a/car/manifest.xml b/car/manifest.xml
index 30a042f4..bd4a56b6 100644
--- a/car/manifest.xml
+++ b/car/manifest.xml
@@ -14,10 +14,19 @@
limitations under the License.
-->
<manifest version="1.0" type="framework">
- <hal format="aidl">
+ <!-- <hal format="aidl">
<name>android.hardware.automotive.vehicle</name>
<version>2</version>
<fqname>IVehicle/default</fqname>
+ </hal> -->
+ <hal format="hidl">
+ <name>android.hardware.automotive.vehicle</name>
+ <transport>hwbinder</transport>
+ <version>2.0</version>
+ <interface>
+ <name>IVehicle</name>
+ <regex-instance>.*</regex-instance>
+ </interface>
</hal>
<hal format="aidl">
<name>android.hardware.broadcastradio</name>
diff --git a/car/pre_google_car.mk b/car/pre_google_car.mk
index d85f017a..88adf69d 100644
--- a/car/pre_google_car.mk
+++ b/car/pre_google_car.mk
@@ -60,7 +60,8 @@ SOONG_CONFIG_rvcam_has_vhal := false
ifneq ($(strip $(SOONG_CONFIG_rvcam_has_vhal)), true)
PRODUCT_PACKAGES += \
- android.hardware.automotive.vehicle@V1-default-service
+ android.hardware.automotive.vehicle@2.0-default-service
+ # android.hardware.automotive.vehicle@V1-default-service
endif
# Car init.rc
# hardware/interfaces/compatibility_matrices
diff --git a/compatibility_matrices/compatibility_matrix.8.xml b/compatibility_matrices/compatibility_matrix.8.xml
index 5ea075a377..2f12b12869 100644
--- a/compatibility_matrices/compatibility_matrix.8.xml
+++ b/compatibility_matrices/compatibility_matrix.8.xml
@@ -92,6 +92,14 @@
<instance>default</instance>
</interface>
</hal>
+ <hal format="hidl" optional="true">
+ <name>android.hardware.automotive.vehicle</name>
+ <version>2.0</version>
+ <interface>
+ <name>IVehicle</name>
+ <regex-instance>.*</regex-instance>
+ </interface>
+ </hal>
<hal format="aidl" optional="true">
<name>android.hardware.automotive.vehicle</name>
<version>1-2</version>
diff --git a/compatibility_matrices/compatibility_matrix.9.xml b/compatibility_matrices/compatibility_matrix.9.xml
index 188746d79b..15098f814c 100644
--- a/compatibility_matrices/compatibility_matrix.9.xml
+++ b/compatibility_matrices/compatibility_matrix.9.xml
@@ -101,6 +101,14 @@
<instance>default</instance>
</interface>
</hal>
+ <hal format="hidl" optional="true">
+ <name>android.hardware.automotive.vehicle</name>
+ <version>2.0</version>
+ <interface>
+ <name>IVehicle</name>
+ <regex-instance>.*</regex-instance>
+ </interface>
+ </hal>
<hal format="aidl" optional="true">
<name>android.hardware.automotive.remoteaccess</name>
<interface>
```

VHAL の実装は同じ app/HAL デバッグメソッドを使用します。 --help は VHAL コマンドを参照します。 --get は INFO_VIN などのプロパティを読みます。 CarServiceは、オプションのゾーン、コンマ区切りのデータと遅延でプロパティイベントを注入することができます。 最終的な例は、AP_POWER_STATE_REQ::SHUTDOWN_PREPAREをシミュレートします。 操業車両のシャットダウンテストは発行しません。 キッチンシンクは、車体HAL特性を読み/セットする。

```text
dumpsys android.hardware.automotive.vehicle.IVehicle/default --help
dumpsys android.hardware.automotive.vehicle.IVehicle/default --get 0x11100100
dumpsys car_service -h
dumpsys car_service inject-vhal-event <PROPERTY_ID in Hex or Decimal> [zone] data(can be comma separated list) [-t delay_time_seconds]
dumpsys car_service inject-vhal-event 289475072 1,0
```

## 10 車両ダミー {#10-vehicle-dummy}

車両ダミーは、一部の車種HALイベントをシミュレートします。 実際の製品は、独自のMCU / CANハードウェアを統合する必要があります。 実装:hardware/rockchip/rvcam/drivers/vehicle-dummy/vehicle_dummy_hw.c。 利用可能なノード:

```text
/sys/devices/platform/vehicle-dummy/ac_on
/sys/devices/platform/vehicle-dummy/auto_on
/sys/devices/platform/vehicle-dummy/defrost_left
/sys/devices/platform/vehicle-dummy/defrost_right
/sys/devices/platform/vehicle-dummy/fan_direction
/sys/devices/platform/vehicle-dummy/fan_speed
/sys/devices/platform/vehicle-dummy/gear
/sys/devices/platform/vehicle-dummy/hvac_on
/sys/devices/platform/vehicle-dummy/power_req
/sys/devices/platform/vehicle-dummy/recirc_on
/sys/devices/platform/vehicle-dummy/seat_temp_left
/sys/devices/platform/vehicle-dummy/seat_temp_right
/sys/devices/platform/vehicle-dummy/temp_left
/sys/devices/platform/vehicle-dummy/temp_right
/sys/devices/platform/vehicle-dummy/turn
```

ターンシグナルデモ:1右、2左、0オフ。

```sh
echo 1 > /sys/devices/platform/vehicle-dummy/turn
echo 2 > /sys/devices/platform/vehicle-dummy/turn
echo 0 > /sys/devices/platform/vehicle-dummy/turn
```

航空方向は、ValHvacFanDirection を参照します。ファンの速度は HVAC_FAN_SPEED を参照します。 ソースは、以下のスラッシュ区切りの代替手段を記述します。:リテラルスラッシュ式ではなく、一つの整数を選択します。 一部シミュレーションは、車両ダミーの実装により行われます。

```text
echo 1/2/3/4/6 > /sys/devices/platform/vehicle-dummy/fan_direction
echo 1/2/3/4/5/6 > /sys/devices/platform/vehicle-dummy/fan_speed
```

## 11 AAOSオーディオ {#11-aaos-audio}

Rockchip AAOS Audio ゾーン構成、音量調整、フォーカス管理、AudioControl は、RKDocs/common/Audio/Rockchip_Developer_Guide_AAOS_Audio_CN.pdf に準拠しています。

{% endraw %}
