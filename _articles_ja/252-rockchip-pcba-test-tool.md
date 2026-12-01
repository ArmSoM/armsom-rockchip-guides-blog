---
title: RockchipPCBAテストツール開発者ガイド
description: RockchipPCBAテストツール開発者ガイド
excerpt: RockchipPCBAテストツール開発者ガイド
translation_key: 252-rockchip-pcba-test-tool
slug: 252-rockchip-pcba-test-tool
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- Rockchip
- ArmSoM
- アンドロイド
- PCBA
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipPCBAテストツール開発者ガイド

バイリンガルRK-KF-YF-264 V1.3の完全テクニカルエディション:概要、テスト、構成、パラメータ/テスト拡張機能、インターフェイス、回転およびビルド/実行時間指示。 技術的なバージョンのコンテキストは、Android 5.0 以降 Bluetooth 自動検出と Android 10.0 のサポートを V1.3 保ちます。 歴史的ソーススコープです。対象のBSPを検証します。 ハードウェアテストは行いません。 中国語/英語はそれぞれのソース・パスに従う。ロシア語/ドイツ語は完全な翻訳である。 ソースに技術的な画像やテーブルが存在しません。発明されていない。 カバー日付、免責条項、連絡先の詳細、聴衆およびリビジョン履歴を削除しました。

監査:ページ継続が加わります。インターフェイスの説明は、コメントから完全に翻訳された賛辞に移動しました。中国語の短いコメントはローカライズされました。 ソースの問題は保持:UST HOST/USB HOST、test_cong.cfg/test_config.cfg、Expample、Boardconfig.mkのケーシング、未使用プログラムステートメント対症例1/case2構成、およびカテゴリ=1にもかかわらず、自動テスト下でコーデック配置。 曲線module_args引用符、エラー/n、......と未導入条件は、直接コンパイル可能なプログラムではなく、ソース例に属しています。 中国語は、英語の「ノイズ」よりも具体的に音響フィードバックを記述します。ロシア/ドイツは、その特異性を保持します。 消去データをフォーマット:メディアを検証し、バックアップをバックアップします。 録音のプライバシーと音声テスト中に聴覚を保護します。 試験、書式設定、ビルドの実行は行いません。

<!-- source:bilingual p2 unit:0 -->

## 概要 {#overview}

<!-- source:bilingual p2 unit:1 -->

PCBAのテスト ツールは生産の効率を改善するために生産の間にプロダクト特徴の失敗をすぐに識別するのに役立つのに使用されています。 現在のテスト項目はパネル(LCD)、無線(Wi-Fi)、Bluetooth、DDR/eMMCの記憶、SDカード、USBのHOST、キー、スピーカーのイヤホーン(Codec)を含んでいます。

<!-- source:bilingual p2 unit:2 -->

試験項目には、自動試験項目や手動試験項目が含まれます。 無線ネットワーク、DDR/eMMC、イーサネットは自動テスト項目です、キー、SDカード、USBのホスト、コーデックは手動テスト項目です。

<!-- source:bilingual p2 unit:3 -->

ツールは、設定ファイルtest_config.cfgを通してテスト項目を設定し、要件に応じて新しいテスト項目を追加することができます。 詳細は、このドキュメントの「設定手順」を参照してください。

<!-- source:bilingual p3 unit:4 -->

## 試験項目の紹介 {#test-item-introduction}

<!-- source:bilingual p3 unit:5 -->

試験項目は自動テスト項目および手動テスト項目に分けられます。

<!-- source:bilingual p3 unit:6 -->

ネットワーク、メモリなどの自動テスト項目の試験結果を自動的にテストし、判定します。 音声録音、KEY、Uディスク、SDカードなどの手動テスト項目のテスト結果のテストや判断を手助けする人が必要です。

<!-- source:bilingual p3 unit:7 -->

試験項目の異なるテストステータスを別々に表示するために「赤」と「黄色」の2色があります。

<!-- source:bilingual p3 unit:8 -->

黄色:テストまたはテストの下の待っている項目は、テストの後で[PASS]を首尾よく表示します。

<!-- source:bilingual p3 unit:9 -->

レッド:テスト失敗

<!-- source:bilingual p3 unit:10 -->

### 自動テスト項目 {#automatic-test-items}

<!-- source:bilingual p3 unit:11 -->

#### DDR/EMMC 容量検出 {#ddremmc-capacity-detection}

<!-- source:bilingual p3 unit:12 -->

DDR/EMMC 機能検出は単位 GB が付いている現在の装置の DDR および EMMC のサイズを自動的に表示する自動テスト項目です。 一般的にDDR機能が 1GB, 2GB, 4GB EMMC の機能がである間、等、 2GB, 4GB, 8GB, 16GB, 32GB, 64GB, 128GB など 以下は、テスト結果の例です。 "システムメモリ: [PASS] { DDR: 2GB 、EMMC: 16GB }”

<!-- source:bilingual p3 unit:13 -->

#### 無線ネットワーク(Wi-Fiテスト) {#wireless-network-wi-fi-test}

<!-- source:bilingual p3 unit:14 -->

Wi-Fiは自動テスト項目です。 周囲のAPを自動的にスキャンし、最も強い信号を持つAPの名前と信号強度を表示します。 AP強度に基づく0～4バーの信号強度表示 試験結果は、`network: [PASS] { “AP WIFI” 信号強度 4 バー }

<!-- source:bilingual p3 unit:15 -->

#### イーサネットテスト {#ethernet-test}

<!-- source:bilingual p3 unit:16 -->

試験方法には2つの試験方法があります。 デフォルトは、ping で Ethernet 通信機能をテストすることです。 5パッケージを送受信し、5パッケージを受け取り、0パッケージが失われます。 ローカルサイトと対象pingウェブサイトは、external/rk-pcba-test/res/test_cong.cfgで変更されます。

<!-- source:bilingual p3 unit:17 -->

ネットワークカードが有効になっているか否かを検知することで、他のテスト方法が判断される。 「inet6 addr: fe80::c8eb:eaff:fe6d:730d/64 Scope:Link」などのネットワークカードが有効になっている場合は、inet6ウェブサイトがあります。

<!-- source:bilingual p3 unit:18 -->

inet6ウェブサイトが検出された場合、Ethernetは正常と見なされます。(この方法はネットワーク通信が正常であるか否か確認できません)。 このメソッドを使用して Ethernet をテストする必要がある場合は、external/rk-pcba-test/lan_test.c を変更する必要があります。 cファイルで「use_ping = 1;」とコメントするだけです。

<!-- source:bilingual p4 unit:19 -->

#### イヤホン/スピーカー(コーデック)テスト {#earphonespeaker-codec-test}

<!-- source:bilingual p4 unit:20 -->

Codec のテストには 2 つのモードがあります。録音中に再生したり、録画前に再生したりします。 録画モード前の再生の試験効率が比較的低く、スピーカー使用時の騒音はありません。 スピーカーを使用するときにこのモードを選択することができます。 録画モードの動作中にテスト効率が高くなりますが、スピーカーを使用するときにノイズがあります。 イヤホンをご使用の際は、このモードを選択できます。 実際の入力に応じて、テスト後の記録ボリュームは0から100%の範囲で変更されます。 “レコードボリューム: [25%]” (モード構成は、このドキュメントの構成指示を参照)。

<!-- source:bilingual p4 unit:21 -->

#### Bluetoothテスト {#bluetooth-test}

<!-- source:bilingual p4 unit:22 -->

Bluetooth のテストは自動テスト項目です。 検出が有効になったら、テスト結果に従って自動的にパスかFAILを検出し、表示します。

<!-- source:bilingual p4 unit:23 -->

Bluetooth のテストはデフォルトでポート /dev/ttyS0 を使用します。 実際に使用したポートがttyS0でなければ、設定ファイルを変更する必要があります。hardware/broadcom/libbt/conf/rockchip/rksdk/bt_vendor.confは、実際に使用したポートにbt_vendor.confでUartPortを変更します。

<!-- source:bilingual p4 unit:24 -->

### 手動テスト項目 {#manual-test-items}

<!-- source:bilingual p4 unit:25 -->

#### SDカードテスト {#sd-card-test}

<!-- source:bilingual p4 unit:26 -->

SDカードを投入後、自動検出を行います。 検出後、画面はSDカードが渡されたか否かが表示されます。 渡ればSDカードの容量情報が表示されます。

<!-- source:bilingual p4 unit:27 -->

SDカードはFAT32フォーマットでなければなりません。 フォーマットはサポートしていません。 カード全体に1つの仕切りしか持たない。 カードが要件を満たしていない場合は、フォーマットで標準形式にフォーマットしてください。

<!-- source:bilingual p4 unit:28 -->

#### USB のホスト テスト {#usb-host-test}

<!-- source:bilingual p4 unit:29 -->

USB HOST は、通常、U ディスクを使用してテストを行います。 Uディスクを差し込み、自動的に検出します。 検出後、パスかどうかを表示し、ディスクの容量情報を表示します。

<!-- source:bilingual p4 unit:30 -->

SDカードと同様に、UディスクはFAT32形式でなければなりません。 フォーマットはサポートしていません。 カード全体に1つの仕切りしか持たない。 要件を満たしていない場合は、フォーマットで標準形式にしてください。

<!-- source:bilingual p5 unit:31 -->

## 設定ファイル 指示 {#configuration-file-instruction}

<!-- source:bilingual p5 unit:32 -->

PCBA は、設定スクリプト test_config.cfg で設定されているすべてのテスト項目を「Android SDK」/bootable/recovery/pcba_core/res/test_config.cfg で構成します。 ユーザーは、プロジェクトハードウェア構成に応じてtest_config.cfgファイルを構成できます。どのモジュールがテストの相対的なパラメータをテストし、転送するかを決定します。

<!-- source:bilingual p5 unit:33 -->

スクリプトは、セグメント、キー、値で構成される ini ファイルフォーマットを使用します。 一般的には、モジュール構成を表します。 現在、UTF-8エンコーディングを使用するには、設定ファイルが必要です。その他コンパイル形式は不明なエラーを引き起こす可能性があります。

<!-- source:bilingual p5 unit:34 -->

### 1.3.1 設定ファイル例 {#131-configuration-file-example}

<!-- source:bilingual p5 unit:35 -->

```text
[example]
display_name= "Example"
activated = 1
program = "example.sh"
category = 0
[example]
```

<!-- source:bilingual p5 unit:36 -->

#### [例] / 例 {#example--example}

<!-- source:bilingual p5 unit:37 -->

設定モジュール名を表す例です。 cfgファイル内のモジュール名でなければ変更できません。そうしないと、テストシステムでは起動しないテスト項目が発生します。

<!-- source:bilingual p5 unit:38 -->

#### display_name {#display_name}

<!-- source:bilingual p5 unit:39 -->

display_nameは画面に表示されるテストモジュールの名前を表します。 私達はあなたの条件に従って変えることができます。 名は最大64バイト、nullの場合、テストプログラムが実行されません。

<!-- source:bilingual p5 unit:40 -->

#### 活性酸素 {#activated}

<!-- source:bilingual p5 unit:41 -->

アクティブ化は、このモジュールをテストするかどうかを表すか、 0: このモジュールをテストしないと、 1: このモジュールをテストします。

<!-- source:bilingual p5 unit:42 -->

#### プログラミング {#program}

<!-- source:bilingual p5 unit:43 -->

現在使用していません。 設定する必要はありません。

<!-- source:bilingual p5 unit:44 -->

#### ジャンル {#category}

<!-- source:bilingual p5 unit:45 -->

分類はテスト方法、0を表します:自動テスト、1:手動テスト。

<!-- source:bilingual p5 unit:46 -->

#### 例 {#example}

<!-- source:bilingual p6 unit:47 -->

```text
[Key] // key test
display_name= "Key"
activated = 1 // test this item
program = "keytester"
category = 1 // manual test
```

<!-- source:bilingual p6 unit:48 -->

### 特定のテスト項目の構成 {#configuration-of-specific-test-items}

<!-- source:bilingual p6 unit:49 -->

#### 音声テスト {#audio-test}

<!-- source:bilingual p6 unit:50 -->

```text
[Codec]
display_name= "Codec"
activated = 1 // test this item
program = "case1" //case1, case2
category = 1 // manual test
run_type = 1
delay = 5
volume = 40
```

<!-- source:bilingual p6 unit:51 -->

##### ケース1 {#case1}

<!-- source:bilingual p6 unit:52 -->

録音モードの前に再生する、テスト効率が比較的低い、スピーカーを使用するときにノイズがない場合、このモードを選択することができます。

<!-- source:bilingual p6 unit:53 -->

##### ケース2 {#case2}

<!-- source:bilingual p6 unit:54 -->

再生モードをしながら録画する、テスト効率が高くなります。スピーカーを使うとノイズがつきます。イヤホンを使用するときにこのモードを選択できます。

<!-- source:bilingual p6 unit:55 -->

#### Bluetoothテスト {#bluetooth-test-1}

<!-- source:bilingual p6 unit:56 -->

```text
[bluetooth]
display_name= "bluetooth"
activated = 1
program =
category =
run_type = 1
chip_type = "" ; rk903, mt6622, rda587x, rda5990,rtk8723as
```

<!-- source:bilingual p6 unit:57 -->

chip_typeは対応するBTチップセットタイプを選択しています。 デフォルトでは null で、つまりBT をテストしない。 Android5.0以降は選択する必要はありません。また、システムは自動的に識別されます。

<!-- source:bilingual p6 unit:58 -->

#### センサーテスト {#sensor-test}

<!-- source:bilingual p6 unit:59 -->

```text
[allsensor]
display_name= "allsensor"
activated = 0
program = ""
category = 0
run_type = 1
sensor_type = 39
```

<!-- source:bilingual p7 unit:60 -->

sensor_typeは、選択したセンサータイプです。 1: GSENSOR,2: GYROSCOPE, 4: COMPASS, 8: LSENSOR, 16: センサー, 32: GSENSOR_CALIBRATE. 複数のセンサーをテストする必要がある場合は、センサーの種類に対応する値の合計を計算する必要があります。 sensor_typeのデフォルト値は39、つまり、GSENSOR_CALIBRATE(32)+COMPASS(4)+GYROSCOPE(2)+GSENSOR(1)です。

<!-- source:bilingual p7 unit:61 -->

#### カメラテスト {#camera-test}

<!-- source:bilingual p7 unit:62 -->

```text
[camera]
display_name = "camera"
activated = 1
category = 0
program = ""
number = 2
```

<!-- source:bilingual p7 unit:63 -->

数値は、カメラの量を試験するを表します。 ほとんどのカメラで2台のカメラに対応。

<!-- source:bilingual p7 unit:64 -->

自分でテストモジュールを追加する必要がある場合は、ドキュメント「RK_PCBA_Camera移植说明 v1.0.doc」を参照してください。

<!-- source:bilingual p7 unit:65 -->

## 設定スクリプトパラメータ拡張 {#configuration-script-parameter-extension}

<!-- source:bilingual p7 unit:66 -->

設定スクリプトのtest_config.cfgのテスト項目パラメータをさらに拡張できます。 設定スクリプトで相対パラメーターを転送する必要がある場合は、次のように拡張を実行できます。

<!-- source:bilingual p7 unit:67 -->

```text
[example]
display_name= "Example"
activated = 1
program = "example.sh"
module_args = “xxx”
```

<!-- source:bilingual p7 unit:68 -->

特定のテストプログラムでは、script_fetch api による相対セットパラメータ値を取得できます。

<!-- source:bilingual p7 unit:69 -->

```text
int script_fetch(char *main_name, char *sub_name, int value[], int count);
```

<!-- source:bilingual p7 unit:70 -->

main_name:テストモジュールの名前、test_config.cfgのファイルのテスト項目、例の「例」

<!-- source:bilingual p7 unit:71 -->

sub_name: 作動させた、display_name、module_argsのような主価値、等。

<!-- source:bilingual p7 unit:72 -->

### 値の取得例 {#example-of-fetching-a-value}

<!-- source:bilingual p8 unit:73 -->

```text
if(script_fetch("example", "module_args", (int *)des, 8) == 0)
{
printf("module_args value is: %s\n",des);
}
```

<!-- source:bilingual p8 unit:74 -->

## アイテムの拡張子をテストして下さい {#test-item-extension}

<!-- source:bilingual p8 unit:75 -->

このPCBAプログラムでは、ユーザーは独自のテスト例を拡張することができます。 プロジェクトの要件によりサポートされていないモジュールを使用する必要がある場合は、テストプログラムを自分で追加し、テストフレームワークに統合することができます。

<!-- source:bilingual p8 unit:76 -->

統合メソッドは以下のようにします。

<!-- source:bilingual p8 unit:77 -->

独自のテストプログラムとヘッダファイルを用意します。 試験プログラムは、void * xxxx_test(void *argv、display_callback *hook)フォーマットのインターフェイスとしてパッケージ化する必要があります。

<!-- source:bilingual p8 unit:78 -->

このテスト項目は手動テスト項目か自動テスト項目であり、test_config.cfgの必要な構成を加えて下さい。

<!-- source:bilingual p8 unit:79 -->

rkfactory_test.cpp でテストコードを登録します。

<!-- source:bilingual p8 unit:80 -->

```text
/* new_test.h */
#ifndef _NEW_TEST_H_
#define _NEW_TEST_H_
#include "display_callback.h"
void *new_test(void *argv, display_callback *hook);
#endif
/* new_test.cpp */
void *new_test(void *argv, display_callback *hook) {
struct testcase_info *tc_info = (struct testcase_info *)argv;
char msg[50];
snprintf(msg, sizeof(msg), "%s:[%s..]", "New Test", PCBA_TESTING);
hook->handle_refresh_screen(tc_info->y, msg);
if (/* pass or fail */) {
hook->handle_refresh_screen_hl(tc_info->y, msg, highlight);
}
}
/* rkfactory_test.cpp */
#include "new_test.h"
int start_test_pthread(struct testcase_info *tc_info) {
......
if (!strcmp(tc_info->base_info->name, "new")) {
init_title_lines_for_testcase(tc_info->base_info->name, tc_info);
std::thread *temp = new std::thread(&new_test, tc_info, get_display_hook());
if (!temp) {
printf("create %s test thread error/n", tc_info->base_info->name);
}
}
......
}
```

<!-- source:bilingual p9 unit:81 -->

### インターフェース導入 {#interface-introduction}

<!-- source:bilingual p9 unit:82 -->

msg_index: 表示されるメッセージのインデックス; 通常は作成時にその位置を渡す、メッセージ配列のその場所に対応する。 msg: std::string として供給される表示するメッセージ。

<!-- source:bilingual p9 unit:83 -->

```text
handle_refresh_screen(int msg_index, string msg);
```

<!-- source:bilingual p9 unit:84 -->

ハイライト: メッセージを強調するかどうか、デフォルトハイライトは赤です。 試験が失敗したときに通常は真に合格します。

<!-- source:bilingual p9 unit:85 -->

```text
handle_refresh_screen_hl(int msg_index, string msg, boolean highlight);
```

<!-- source:bilingual p9 unit:86 -->

new_testはモジュールのテスト機能です。

<!-- source:bilingual p9 unit:87 -->

## パネルの回転構成 {#panel-rotation-configuration}

<!-- source:bilingual p9 unit:88 -->

PCBAテストはパネルの回転機能をサポートしています。 異なった景色/肖像画の表示を支える条件に基づいて0°、90°、180°または270°を回して下さい。 0°、180°は縦方向のサポートに使用され、90°と270°は景色を支えます。 デフォルトは 0° です。

<!-- source:bilingual p9 unit:89 -->

パネルの回転の設定はdevice/rockchip/common/Boardconfig.mkにあります

<!-- source:bilingual p9 unit:90 -->

```text
#rotate screen to 0, 90, 180, 270
#0: ROTATION_NONE ORIENTATION_0 : 0
#90: ROTATION_RIGHT ORIENTATION_90 : 90
#180: ROTATION_DOWN ORIENTATION_180: 180
#270: ROTATION_LEFT ORIENTATION_270: 270
# For Recovery Rotation
TARGET_RECOVERY_DEFAULT_ROTATION ?= ROTATION_NONE
```

<!-- source:bilingual p9 unit:91 -->

## ビルド構成とパッケージ {#image-build-configuration-and-packaging}

<!-- source:bilingual p9 unit:92 -->

PCBAテストプログラムは「Android SDK」/bootable/recovery/pcba_coreのディレクトリにあります。 コンパイルは静的リンクされたpcba_coreを回復にします。 pcba_core/resの相対ファイルはコンパイル時に回復のpcbaディレクトリに自動的にコピーされます。

<!-- source:bilingual p9 unit:93 -->

PCBAプログラムがRecoveryシステムで実行されます。 詳細なテストプロセスは: パワーアップ後に回復を入力し、PCBAテストプログラムを起動して、関数のテストを行います。

{% endraw %}
