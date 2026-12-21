---
title: RockchipAndroidデバイスIDの認証:生産プログラミングと検証
description: RockchipAndroidデバイスIDの認証:生産プログラミングと検証 — アンドロイド / Rockchip
excerpt: RockchipAndroidデバイスIDの認証:生産プログラミングと検証 — アンドロイド / Rockchip
translation_key: 264-rockchip-device-id-attestation
slug: 264-rockchip-device-id-attestation
lang: ja
date: '2026-10-30'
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

ArmSoM 開発者向けプラットフォームリファレンス ソース: RK-YH-YF-780 V1.0.0. SoC、Android SDK/BSP、カーネルの設定、ベンダーのツールをボードにマッチさせる。 ソースは特定のArmSoMボードやカーネルリリースのサポートを確立しません。 ArmSoM ハードウェア検証は行いません。 たとえばスクリーンショットは、ArmSoMテスト結果ではなくソースからあります。

## ソーススコープ {#source-scope}

V1.0.0はRK3399、RK3326、RK3562、RK3568、RK3588およびRK3576を人間の特徴をもつ14かそれ以上動かします。 SDK、TEE、製造ツールは、手順をサポートする必要があります。 中国語のソースPDFのみが利用可能です。3つの元の数字は、すべての言語で使用されます。

## 1 概要 {#1-overview}

ID の認証により、シリアル番号や IMEI などのハードウェア識別子がデバイスに証明できます。 デバイスアイデンティティをプロビングすることで、真のゼロタッチリモートプロビジョニングなどのユースケースがより安全になります。リモートパーティーは、意図したデバイスに偽装者ではなく会話していることを確立できます。

出荷前に、ハードウェア識別子のコピーは、信頼できる実行環境(TEE)のみがアクセスできるように作成されます。 ユーザーは、ブートローダのロックを解除し、システムソフトウェアとAndroidフレームワークによって報告された識別子を変更することができますが、その方法でTEE-heldコピーを操作することはできません。 そのため、元のハードウェア識別子を証明し、アイデンティティの偽装を防ぎます。 プログラミング、検証、関連する予防策を説明します。

## 2 プログラミングと検証 {#2-programming-and-verification}

### 2.1 ハードウェア識別子 {#21-hardware-identifiers}

サポートされている識別子は次のとおりです。

1. ブランド名: `Build.BRAND`
2. 装置名: `Build.DEVICE`
3. 製品名: `Build.PRODUCT`
4. メーカー: `Build.MANUFACTURER`
5. モデル: `Build.MODEL`
6. シリアル番号
7. あらゆるラジオのIMEI
8. すべてのラジオのMEID

すべてのAndroidデバイスには、この機能に必要な最初の6つの識別子があります。 細胞ラジオを内蔵したデバイスは、IMEIやMEIDの認証もサポートしなければなりません。 各プロパティは、**32バイト**に制限されます。製品プロパティの設定とGMSアプリケーション情報の提供時にこの制限を守ってください。

### 2.2 プログラミングシーケンス {#22-programming-sequence}

![典型的なキーボックスとIDの認証設定シーケンス](/assets/localized/figures/en/68a2679e5f62b51854c1.webp)

*タイジカルキーボックスとID認証設定シーケンス — 中国語ソースPDF、元の図、p。 郵便番号

`RKDevInfoWriteTool` と ID の認証で設定されたシリアル番号は同じデバイスで同一でなければなりません。 お客様は、対応するRockchipインターフェイスを使用してツールをカスタマイズできます。 次の図はリファレンスプログラミングシーケンスです。

![参照の生産のプログラミングの順序](/assets/localized/figures/en/ac76666c3fd4425683dc.webp)

*参考生産プログラミングシーケンス — 中国ソースPDF、元の図、p。 .* .*

依存関係:

- RKP CSR の生成には、デバイスシリアル番号プロパティが必要です。シリアル番号を最初にプログラムします。
- RKP CSR の生成サービスは、Android が正常に開始した後にのみ実行されます。

RKP CSR 生成は、シリアル番号の保存が空の値から書かれた値に変更されたり、保存されたシリアル番号が以前のCSRに使用したものと異なる場合にトリガーされます。

#### 2.2.1 ID の証明を書く {#221-write-id-attestation}

`RKDevInfoTool-for-IDATTE-V1.0.0`か`rk_vendor_storage`を使用して下さい。

![RKDevInfoTool IDの認証ダイアログ](/assets/localized/figures/en/4cc10f35d2cb1c59bbe7.webp)

*RKDevInfoTool ID認証ダイアログ — 中国語のソースPDF、元の図、p。 必須項目

コマンドラインの例は以下のとおりです。 ツール使用については、`vendorstorage-tutorial` を参照してください。 **IDの認証プロパティは、ひとつの操作で一緒に記述する必要があります。複数の操作を個別に記述することはできません**

```text
rk_vendor_storage.exe -w -i 21 -v "rockchip;rk3562_tgo;rk3562_tgo;rockchip;rk3562_tgo;rk83991906;;;"
```

#### 2.2.2 ID の証明を検証する {#222-verify-id-attestation}

確認方法は2つあります。 最初に、シリアルログを調べます。

```text
write_id_attestation_to_secure_storage size=288
write id attestation : ret=0
```

次に、VTSテストを実行します。

```sh
data/local/tmp/VtsAidlKeyMintTargetTest --gtest_filter=PerInstance/AttestKeyTest.EcdsaAttestationID/0_android_hardware_security_keymint_IKeyMintDevice_default
```

ソースディレクトリ`hardware/interfaces/security/keymint/aidl/vts/functional`で`mm`を実行して`VtsAidlKeyMintTargetTest`ビルドします。 ソースは、主要な`/`なしで実行可能パスを記述します。この転写は、そのパスを保存し、オプションとテスト名でPDFラインラップに参加します。 ターゲットの実際の場所を確認します。

ユーザ変更を防ぐため、書面によるIDの認証は変更できません。 繰り返し書き出しは、この元のログメッセージを生成する:

```text
id attestation already exsit,you cannot update it!
```

変更が必要な場合は、ソースはファームウェアの書き込みツールを使用して指示します**消去ALL** 再び記述する前に操作。 普通のプロパティの更新ではなく、破壊的な消去です。

## 3 付録 {#3-appendix}

元の付録は、`1.`と`2.`のみの空のアイテムを含みます。参照や技術的なコンテンツはそれらに従うことはありません。 再建や発明されたものは何もありません。

関連公式ドキュメント: [ArmSoM](https://docs.armsom.org/)・[Rockchip](https://www.rock-chips.com/)

{% endraw %}
