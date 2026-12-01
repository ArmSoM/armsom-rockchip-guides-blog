---
title: RockchipLinux ROS:ビルドルートコンパイル、アプリケーション統合、実行
description: RockchipLinux ROS:ビルドルートコンパイル、アプリケーション統合、実行 — V1.0.2
excerpt: RockchipLinux ROS:ビルドルートコンパイル、アプリケーション統合、実行
translation_key: 174-rockchip-linux-ros
slug: 174-rockchip-linux-ros
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ROS
- ビルドルート
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinux ROS:ビルドルートコンパイル、アプリケーション統合、実行

Rockchip Linux SDK の ROS を記述する中国語/英語 V1.0.2 ソースに基づくプラットフォーム参照。 ソーススコープ: RK3XXX、カーネル4.4; RK3308 は例です。 実際のArmSoM SoC、SDK/BSP、カーネルを検証します。各ボードのサポートは、非依存ではありません。 出力はArmSoM測定ではなく、ソース例です。 ソースは技術的な数字はありません。どれも発明されていません。

ソースの違い:英語ページ-5の差分には、余分な`@@ -46,6 +46,7 @@ source`接頭辞があります。 全て4つの言語は、矛盾を記録しながら完全な中国語の差分を使用します。 ビルド出力は rootfs.squashfs です。 テキストをフラッシュすると、中国語で rootfs.img と 英語の Rootfs.img が言います。 交換性を想定してはいけません。実際のSDKのアーティファクトを確認してください。 Config.in は、ソースにインデントが不足している行で、ソース例として保持されます。Kconfig の構文を事前に確認します。 ビルド、フラッシュ、ランタイムコマンドを実行しません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux)

## 1. . プロフィール {#1-overview}

Rockchip Linux SDK は、ソフトウェア開発者がロボットアプリケーションを作成するのに役立つライブラリとツールの範囲を提供する ROS を統合しました。 Rockchipが統合したROSバージョンは、インディゴとキネティックです。

## 2. . ビルド {#2-build}

ビルドルート/configs/rockchipディレクトリの下のros_indigo.configとros_kinetic.configの2つのデフォルト設定があります。 rootf をビルドする前に、rootf に対応する config に ros_xxx.config を追加します。 RK3308 Linux SDK を例に挙げます。 ほかに、buildroot/configs/rockchip_rk3308_release_defconfig を変更します。

```text
diff --git a/configs/rockchip_rk3308_release_defconfig b/configs/rockchip_rk3308_release_defconfig
index f905f16..a2afac1 100644
--- a/configs/rockchip_rk3308_release_defconfig
+++ b/configs/rockchip_rk3308_release_defconfig
@@ -135,3 +135,4 @@ BR2_TARGET_ROOTFS_SQUASHFS=y
 # BR2_TARGET_ROOTFS_TAR is not set
 BR2_PACKAGE_HOST_MKE2IMG=y
 BR2_PACKAGE_HOST_VBOOT_UTILS=y
+#include "ros_indigo.config"
```

./build.sh を実行します。 または最初に、envsetup.sh のソースに対応する rockchip_rk3308_release を選択し、 make を実行します。 初めてのコンパイルは数時間かかります。 コンパイルが完了したら、root/output/rockchip_rk3308_release/images/rootfs.squashfs をビルドして rootfs ファームウェアが生成されます。

## 3. . 新たにROSコードを追加 {#3-add-the-new-ros-code}

ros_sample は、https://github.com/DZain/ROS_Sample.git が外部にプロジェクトを置き、beginner_tutorials に名前を変更しました。 次に、ビルドルートに次のファイルと変更を追加します。

1. vi buildroot/package/rockchip/ros/beginner_tutorials/Config.in は、次の内容を追加します。

```text
config BR2_PACKAGE_BEGINNER_TUTORIALS
bool "beginner tutorials"
select BR2_PACKAGE_ROSCPP
select BR2_PACKAGE_ROSPY
select BR2_PACKAGE_STD_MSGS
select BR2_PACKAGE_GENMSG
help
beginner tutorials
```

Config の select オプションは、プロジェクト内の依存関係に依存します。

2. ヴィ buildroot/package/rockchip/ros/beginner_tutorials/beginner_tutorials.mk

```text
BEGINNER_TUTORIALS_VERSION = 1.0.0
BEGINNER_TUTORIALS_SITE_METHOD = local
BEGINNER_TUTORIALS_SITE = $(TOPDIR)/../external/beginner_tutorials

BEGINNER_TUTORIALS_DEPENDENCIES = roscpp rospy std-msgs genmsg

${eval ${catkin-package}}
```

3. ビルドルートに beginner_tutorials を追加します。

```text
diff --git a/package/rockchip/ros/Config.in b/package/rockchip/ros/Config.in
index e26003aa9f..cb6f6c18e6 100644
--- a/package/rockchip/ros/Config.in
+++ b/package/rockchip/ros/Config.in
@@ -46,6 +46,7 @@ source "package/rockchip/ros/cmake_modules/Config.in"
 source "package/rockchip/ros/rospack/Config.in"
 source "package/rockchip/ros/orocos_kinematics_dynamics/Config.in"
 source "package/rockchip/ros/image-common/Config.in"
+source "package/rockchip/ros/beginner_tutorials/Config.in"
 source "package/rockchip/ros/bond-core/Config.in"
 source "package/rockchip/ros/nodelet-core/Config.in"
```

4. SDK ルートディレクトリのソースコード envsetup.sh をビルドし、既に実行している rockchip_rk3308_release を選択(もし、再度実行する必要はありません)。 設定は、メニュー設定を '/' で設定する検索メニュー、 Config.in で定義された、BEGINNER_TUTORIALS を検索し、選択します。 設定を保存します。 ビルドして作ります。(または、beginner_tutorialsを直接作って下さい。 作って下さい beginner_tutorials-dirclean及び及び作成 beginner_tutorials を使用して再建して下さい)

## 4. . フラッシュ {#4-flashing}

ファームウェアのフラッシュ方法については、Rockchip Linux SDKのリリースドキュメントを参照してください。 詳細はこちらから。 ROS ビルドで生成された Rootfs.img を、対応する rootfs パーティションにダウンロードするだけで便利です。

## 5. .. 実行する {#5-run}

ROSを実行する手順は次のとおりです。

1. 環境変数の設定

```text
source /opt/ros/indigo/setup.sh
```

2. 走る ロスコア

```text
roscore &
```

3. 実行コードは、beginner_tutorials を例に取ります。

```text
rosrun beginner_tutorials talker
```

連続した結果:

```text
[ INFO] [1501923947.458788791]: hello world 0
[ INFO] [1501923947.558904332]: hello world 1
[ INFO] [1501923947.658774958]: hello world 2
[ INFO] [1501923947.758644458]: hello world 3
[ INFO] [1501923947.858779666]: hello world 4
[ INFO] [1501923947.958779291]: hello world 5
```

(beginner_tutorialsコードは、送信するために「トークナー」が使われ、リスナーだけを開いたり、連続して数が蓄積し、リスナーを単独で開くときの現象はありませんが、同時にトークナが開いたとき、2つのプログラム番号が同時に印刷されます)

{% endraw %}
