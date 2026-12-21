---
title: RockchipのAndroid SDKの選択:フルSDK、SSI、GRFの説明
description: Androidシステム/ベンダーの配信を把握し、ソースコードバージョンの行列を読み込み、インストールした画像を識別し、再現可能なArmSoMアップグレードの受諾計画を定義します。
excerpt: Androidシステム/ベンダーの配信を把握し、ソースコードバージョンの行列を読み込み、インストールした画像を識別し、再現可能なArmSoMアップグレードの受諾計画を定義します。
translation_key: rockchip-android-sdk-ssi-grf-selection
slug: rockchip-android-sdk-ssi-grf-selection
lang: ja
date: '2026-11-17'
author: ArmSoM
category: android
products: []
reference_products:
- Sige7
- AIM7
- LM7
- CM5
- Sige5
tags:
- アンドロイド
- SDK
- SSI
- GRF
- RK3588
- RK3576
- RK3572
content_type: platform-reference
evidence_label: プラットフォームの参照
image: /assets/engineering-guides-20261117/android-sdk-en.webp
social_image: /assets/engineering-guides-20261117/android-sdk-en.webp
social_image_alt: 'Androidのアップグレード: デリバリーモデルを識別'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

**Android版のRockchipが実行できるかを尋ねるとき、配信がフルSDKであるか、または別々に配信されたシステムとハードウェアコンポーネントかどうかを尋ねます。** Androidリリース番号は、ソースレイアウト、ビルドエントリポイント、ベンダーベースラインまたはアップグレード手順を特定しません。

このガイドはArmSoM Androidプロジェクトの選択と配信をサポートしています。 下の行列は、ArmSoM イメージ・ダウンロード・リスト、GMS 認定リスト、または現在のメーカーのコミットメントではなく、提供されたサードパーティのスナップショットです。 ボードのドキュメンテーション、SDKリリースノート、テスト結果は実際の製品に適用される。

![Androidのアップグレード: デリバリーモデルを識別](/assets/engineering-guides-20261117/android-sdk-en.svg)

## 1. . 異なるレベルで3つの用語 {#1-three-terms-at-different-levels}

| 用語集 | 工学的意味 | 意味しないもの |
| --- | --- | --- |
| 完全なSDK | ワンデリバリーはシステムとハードウェア側のビルド入力を供給します | 統合なしで各ボードが機能する |
| SSI | 共有システムイメージ | ベンダーは、任意のシステムとペアリングできます。 |
| GRF | Googleの要件凍結、冷凍ベンダーの要件に関する | すべてのドライバーを交換するファームウェアファイル |

SSIは、システム、system_ext、製品およびベンダー/odm がインターフェイスと互換性の制約を保持しながら、互換性のあるデバイス間でシステムを再利用することができます。 [AOSP SSI](https://source.android.com/docs/core/architecture/partitions/shared-system-image)

BSP エンジニアは、HAL、VINTF、カーネルおよびボードリソースに焦点を合わせています。 アプリケーションチームはフレームワークの動作、パーミッション、ABI、APIの変更に重点を置いています。 別々のビルドは、両側を同時に再帰する必要性を取除いません。

## 2. . バージョン行列をソーススナップショットとして読みます {#2-read-the-version-matrix-as-a-source-snapshot}

以下は、供給されたチップ・バイ・チップ範囲を、リリースパッケージの入手先として保持します。 ソースは、**2026-11-06**の日付です。 対応するブランチは、ここで取得および構築されていない。 Android 16/17 のコンビネーションは検証されたサポートとして提示されません。 ダッシュとは、決してリストされていない、不可能であることを意味しています。

| チップファミリー | ソース:SDKのフルでAndroidバージョン | ソース: SSI + GRF の Android 版 |
| --- | --- | --- |
| RK3572 / RK3572S | 16 | 17 |
| RK3576 | 14, 15 | 16, 17 |
| RK3588 / RK3588S | 12–15 | 16, 17 |
| RK3568 / RK3566 | 11–15 | 16, 17 |
| RK3562 | 13–15 | 16, 17 |
| RK3399 | 6–15 | 16, 17 |
| RK3399PRO | 8, 9 | — |
| RK3326 / RK3326-S | 8–15 | 16, 17 |
| PX30 / PX30-S | 8–15 | 16, 17 |
| RK3368 | 5–11 | — |
| RK3288W | 5–12 | — |
| RK3126C | 8–10 | — |
| RK312X | 5–7 | — |
| PX5 | 6, 8 | — |
| PX3SE | 7 | — |

マイナーリリース、ボード、周辺機器は、各マイナーリリースの構成や、各リリースの構成、および、各バージョンの構成はしておりません。 ソースの別のAndroid-by-versionテーブルは、このチップリストの外部のRK3528にも言及しています。 一貫性はサポート約束を追加するために使用されます。 購入またはアップグレードする前に、正確なマニフェスト、リリースノート、製品イメージを入手してください。

## 3. . Android 16/17ブランチの違いを検証 {#3-verify-android-1617-branch-differences}

ソースは、Android 16 ベンダーとペアリングされた SSI として、完全な SDK および複数の他のプラットフォームとして RK3572 の Android 16 について説明しています。 調査された配達を記述する。それは人間の特徴をもつ主要な版だけから推測できません。 `rk3572_a16-*`、`ssi_16_arm64`、`rkbuild`、`build.sh -M / -T`などの名称は、実際のSDKで確認する必要があります。

ソースは、これらのAndroid 17ベンダーの要件をリストします。, 保存 ** トレーサビリティのみ**:

| プラットフォーム | ベンダーSDK | ソース最小限のリリース | SSIリリース |
| --- | --- | --- | --- |
| RK3572 | アンドロイド 16 | RKR5+ | RKR1 / RKR2 |
| RK3588 / RK3576 | アンドロイド 14 | RKR9+ | RKR1 / RKR2 |
| RK3568 / RK3566 / RK3562 / RK3399 / RK3326 / PX30 | アンドロイド 14 | RKR10+ | RKR2 |

Android API レベルとベンダー API レベルは、変更できない数システムではありません。 AOSP は、別々のベンダーインターフェイスの凍結と API 識別子を指定します。 [AOSP API フラグ](https://source.android.com/docs/core/architecture/api-flags)

## 4. . デバイスを点検し、ソースをピン留めします {#4-inspect-the-device-then-pin-the-source}

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.vendor.build.fingerprint
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell getprop ro.product.first_api_level
adb shell getprop ro.board.first_api_level
adb shell getprop ro.board.api_level
adb shell getprop ro.vendor.api_level
adb shell getprop ro.board.api_frozen
adb shell uname -a
```

システムAndroidバージョンの置換ではなく、空のプロパティを利用できなくなったままに記録します。 `ro.build.version.release` は、ベンダービルドの起源ではなく、システムリリースを識別します。 指紋、カーネルバージョン、イメージハッシュ、ボードリビジョンの両方を保持します。

既に保有しているSDKをrootから調べる:

```bash
repo manifest -r -o manifest-pinned.xml
find device/rockchip -name AndroidProducts.mk -o -name BoardConfig.mk
rg -n 'ssi_16_arm64|rk3572_a16|GRF|VINTF|PRODUCT_SHIPPING_API_LEVEL' \
  device/rockchip build.sh
rg -n 'getopts|rkbuild|merge|vendor|system' build.sh
```

`repo manifest`はローカルリビジョンレコードを書きます。 これらのコマンドはビルドもフラッシュもできません。 行方不明のパスは、ブランチレイアウトが異なることを示します。リリースの指示は最初に確認します。 別のSDKのランチターゲットや`build.sh`オプションは適用されません。

## 5. .. 開発パスを2つに分ける作業 {#5-divide-work-across-the-two-development-paths}

| 業務内容 | システム側チェック | ハードウェア側チェック |
| --- | --- | --- |
| アプリのアップグレード | 権限、背景制限、フレームワーク API、WebView | カメラ、メディア、センサー HAL の動作 |
| 新規キャリア | 特徴 フラグと製品構成 | DTS、力、時計、表示、接触およびネットワーキング |
| イメージアセンブリ | 仕切り内容、署名、OTAおよびロールバック | 起動/ベンダー/odm、VINTFおよびカーネルの互換性 |
| メンテナンス | セキュリティの更新とアプリの依存関係 | BSP は、ファームウェア、ドライバ、ベンダーの更新を修正します。 |

SSIは、互換性境界が保持される場合にのみ、重複したメンテナンスを削減できます。 `system.img`単独で交換することは完了したプラットホームのアップグレードではありません。 AVB、SELinux、またはブートを取得するためのインターフェイスチェックを無効にすることは、受け入れていません。

## 6. .. ArmSoMプロジェクトへのアクセシビリティ {#6-acceptance-for-an-armsom-project}

CM5/Sige5 や Sige7/AIM7/LM7 の既知の作業イメージにアプリケーションベースラインを組み込むことで、新しい SDK の組み合わせを評価することができます。 ブート、カバー表示および接触、ネットワークの接続、カメラ、可聴周波/ビデオ、NPUの貯蔵、中断/再開およびOTA。 製品の要件に合った互換性テストを選択します。テストを渡すと、商用認証を取得するのは異なる結果です。

ピン留めされたマニフェスト、ビルドオプション、システム/ベンダー/ブートペアリング、署名とロールバックプラン、結果およびサポートされていない機能を提供します。 リリース番号のクレームではなく、再現可能なエンジニアリング配信に「Androidサポート」をオンにします。

ソース: [SDK/GRF アンケート](https://mp.weixin.qq.com/s/_M3UC7uYivdxHesFIhAVTw)と上記の AOSP リファレンス。 [Android CA メンテナンス](/ja/articles/android-ca-trust-store-emudhra-audit/)と[VendorStorage 統合](/ja/articles/rockchip-vendor-storage-android-aidl-guide/)を続行します。

## 製品の読み出し {#products-and-further-reading}

RK3588 ベースの [Sige7](https://www.armsom.org/sige7)、 [AIM7](https://www.armsom.org/aim7)、または [LM7](https://www.armsom.org/lm7) でArmSoMの評価を開始します。 または RK3576 ベースの [CM5](https://www.armsom.org/cm5) および [Sige5](https://www.armsom.org/sige5)。 [Sige7](https://docs.armsom.org/armsom-sige7)、[CM5](https://docs.armsom.org/armsom-cm5)、[Sige5](https://docs.armsom.org/armsom-sige5)のドキュメントでインターフェイスと利用可能な画像をチェックします。 これらのリンクは、製品選択をサポートし、ここで説明するすべてのSDKの組み合わせを認証しません。
