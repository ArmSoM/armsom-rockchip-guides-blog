---
title: Rockchipベンダーストレージ:Android AIDL、永続性および製造データ
description: 永続ストレージ、GKI RAMコピー、AIDLキャッシュの区別、サービス統合、顧客ID、応答時間、およびパワーサイクルの受け入れを確認します。
excerpt: 永続ストレージ、GKI RAMコピー、AIDLキャッシュの区別、サービス統合、顧客ID、応答時間、およびパワーサイクルの受け入れを確認します。
translation_key: rockchip-vendor-storage-android-aidl-guide
slug: rockchip-vendor-storage-android-aidl-guide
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
- ベンダーストレージ
- アンドロイド
- AIDL
- GKI
- BSP
- ArmSoM
content_type: platform-reference
evidence_label: プラットフォームの参照
image: /assets/engineering-guides-20261117/vendor-storage-en.webp
social_image: /assets/engineering-guides-20261117/vendor-storage-en.webp
social_image_alt: VendorStorage:データパスを識別する
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

**ベンダーストレージは、小さなアイデンティティ、校正、製造記録に適していますが、成功したAPIコールは必ずしも永続性を証明しません。** ファーストは、実際のメディアアクセス、GKI RAMコピー、Androidサービスのファイルキャッシュを区別します。

このArmSoMガイドは、付属のAndroid 16 AIDL V2の例を再編成します。 その新規サービスが取得されず、この作業でコンパイルされていないSDKの実装と、その名前は統合によってブランチに対して検証されます。 古いAPIについては、既存の[ベンダーストレージV1.3の記事](/ja/articles/100-rockchip-vendor-storage-v13/)を参照してください。

![VendorStorage:データパスを識別する](/assets/engineering-guides-20261117/vendor-storage-en.svg)

## 1. . 正しいデータパスを選択 {#1-select-the-correct-data-path}

| 社会招聘 | 典型的な記入項目ポイント | まずは、 |
| --- | --- | --- |
| Uブート | `vendor_storage_read()` / `vendor_storage_write()` | 初期化、起動中およびブランチレイアウト |
| 非GKIカーネル | `rk_vendor_read()` / `rk_vendor_write()` | バックエンドとエラー処理を登録 |
| GKIのRAMモジュール | `ram_vendor_storage` | ブートスナップショットでも、書き込みがメディアに到達するかどうか |
| Linux のユーザスペース | `/dev/vendor_storage`およびioctl | カーネル ABI、サイズ制限、権限 |
| Android AIDLサービス | `IVendorStorage`, `libvendor_storage` | バージョン、VINTF、メディアサポート、SELinux |
| AIDLファイルキャッシュ | `runWithCached()` | ファイルのパスとライフサイクル、 VendorStorage NVM とは異なる |

[Rockchip 開発-6.1 実装](https://github.com/rockchip-linux/kernel/blob/develop-6.1/drivers/soc/rockchip/sdmmc_vendor_storage.c)は、古いカーネルパスの参照です。 Android 16 AIDLサービスのプレゼンスや同一メディアサポートは証明できません。

## 2. . 構造とID: これはファイルシステムではありません {#2-structure-and-ids-this-is-not-a-filesystem}

VendorStorage には、ヘッダ、エントリインデックス、ペイロードが一般的に含まれています。 検証、整合性情報、冗長コピーは、有効なコンテンツを選択するのに役立ちます。 地域規模、スロット数、オフセット、容量はメディアやSDKに依存します。eMMCレイアウトをUFS、SPI NORまたはNANDに転送し、未使用の分野を上書きしないでください。

供給されたブランチは、顧客 ID として **156-256** を記述します。 初期の文書は、すべての範囲を同一に定義しません。 プロジェクトの割り当てテーブルを維持する前に、ターゲットヘッダーとベンダーの契約を確認します。

| コンテンツ | デザインルール |
| --- | --- |
| シリアル番号、MACs、校正 | 割り当てられた ID を使用して、工場データを保存 |
| カスタム構成 | フォーマットのバージョン、サイズ、バイト順、整合性ルールを定義する |
| ストリング | 定規のセマティクスおよび名誉のリターン長を任命して下さい |
| バイナリレコード | `strlen()` でサイズを差し込み、文字列として印刷しないでください。 |
| キーかDRM材料 | 関連するセキュリティ設計を使用してください。通常の VendorStorage は、自動的に機密または分離されていません |

計画形式移行。 古い画像は、obsolete 構造サイズでそれを読み込むのではなく、より新しいレコードを拒否または安全に解釈しなければなりません。

## 3. . Androidサービスの統合の4つのレイヤーをチェック {#3-check-four-layers-of-android-service-integration}

ソースの存在、インターフェイスのバージョン、パッケージおよびデバイスアクセシビリティを確認します。

```bash
export SDK_ROOT=/path/to/android-sdk
rg -n 'BOARD_VENDOR_STORAGE_SERVICE|IVendorStorage|runWithCached' \
  "$SDK_ROOT/vendor/rockchip" "$SDK_ROOT/device/rockchip"
rg -n 'vendorstorage-V2-ndk|libvendor_storage|AidlVendorStorageClient' \
  "$SDK_ROOT/vendor/rockchip"
adb shell ls -l /vendor/bin/hw/rockchip.aidl.vendorstorage-service
adb shell service check rockchip.aidl.vendorstorage.IVendorStorage/default
adb shell ls -l /dev/vendor_storage
```

これらは検索と読み取り専用クエリです。 欠落したサービスは、パッケージ、VINTF宣言、異なるインスタンス名、または異なるアーキテクチャを意味することができます。 供給された例では、これらのコンポーネントを使用します。

| コンポーネント | お名前(例) | 役割・役割 |
| --- | --- | --- |
| 業務内容 | `rockchip.aidl.vendorstorage-service` | リクエストのバインド処理 |
| インスタンス | `rockchip.aidl.vendorstorage.IVendorStorage/default` | ディスカバリーとVINTF宣言 |
| バックエンドライブラリ | `libvendor_storage` | メディアアクセス |
| NDKインターフェイス | `rockchip.aidl.vendorstorage-V2-ndk` | 冷凍AIDL版にマッチ |
| クライアント例 | `AidlVendorStorageClient` | 開発検査 |

ソースSDKは、この統合フラグを使用します。 ターゲットビルドルールが消費する場合のみ動作します。

```makefile
BOARD_VENDOR_STORAGE_SERVICE := true
```

入口、互換性のマトリックス、SEPolicy、ライブラリもチェックできます。 `disabled` と `oneshot` は通常のレイジー-HAL 動作であることができます。プロセスが常に見えないため、永久的な残余力を強制しないでください。 同じインスタンスのパッケージングのコンピュレーションの実装を避けます。

## 4. . バインダーの成功は完全な応答ではないです {#4-binder-success-is-not-the-complete-response}

付属のインタフェースには、以下が含まれます。

```aidl
VendorStorageResponse run(in VendorStorageRequest request);
VendorStorageResponse runWithCached(in VendorStorageRequest request, String cachePath);
```

リクエストには、`id`、`cmd`、`buf`、`buf_size`が含まれています。 読み書き前に `CMD_INIT` で初期化し、操作固有の応答セマティクスを持っています。 各レイヤーをチェック:

1. サービスの宣言と取得可能、境界付き待機と故障処理。
2. バインダートランザクションが成功し、非nullプロキシのみが不十分です。
3. `buf_size`は、非負的であり、実際のベクトルと呼び出し主の容量の両方で。
4. `CMD_READ`は期待するレコードを返します。 短い読み込みを明示的に処理します。
5. `CMD_WRITE` と `CMD_INIT` の成功フォーマットは、対象バージョンにマッチします。 供給された例はゼロ評価バイトを1つ使用し、別のリリースで契約を想定しない。

同期応答の代替として`registerCallback()`を使用しないでください。 生成されたインターフェイス、サービス、テストクライアントを一致させるのではなく、バージョン間で分離した`.so`をコピーする。

## 5. .. 割り当てられた顧客 ID を検証 {#5-validate-an-allocated-customer-id}

以下は、CLIの読み込み専用例です。 最初に使用を調べる;**read ID 156 は、割り当てられた非感心テストレコードの場合のみです**。 構文が異なる場合はブランチのヘルプに従ってください。

```bash
adb shell AidlVendorStorageClient
adb shell AidlVendorStorageClient r156
```

書き込みには、独立したテストデバイス、割り当てられたID、ブランチのサポートされているAPIを使用します。 以前の値を保存し、短いバージョンのレコードを書いて、バイトを読んで比較し、再起動して読み直し、パワーサイクルを読み取り、元の元を復元します。 戻りコードと長さを各ステップで記録します。 工場MAC、シリアル、校正、セキュリティフィールドを試用書に使用しないでください。

| シンプトム | 第一次調査 |
| --- | --- |
| 読みやすくなりました。再起動後に失われた | バックアップまたは一時キャッシュ |
| 力損失ではなく、温暖な再起動を生き残る | 永続的なパス、書き込み完了とメディアの動作 |
| コンテンツの正確性 | クライアントバッファ、エントリー容量、長さのセマティックス |
| シェルから動作し、アプリ内で失敗します | サービス検出、ドメイン、SELinux のデニアルログ |
| OTA後の変更 | レイアウト、移行、またはメーカのオーバーライティング製造データ |

## 6. .. ライフサイクル、パーミッション、Uボットハンドオフのキャッシュ {#6-cache-lifecycle-permissions-and-u-boot-handoff}

`runWithCached()`ファイルでは、`/data`に住んでいるだけでは製造データ永続性が取得されません。 工場出荷時リセット、ユーザデータ消去、アプリ再インストール、OTAを個別に定義します。 サービスはキャッシュパスを制約しなければなりません。アプリケーションは任意のシステムファイルアクセスを得るべきではありません。

必要なサービスとデータへのアクセスをビジネスドメインにのみ付与します。また、シェルやすべてのアプリへのアクセスを空白文字で書き込むことはできません。 U-BootとAndroid共有フィールドの場合、レイアウト、ID、および双方の初期化を比較します。

```bash
rg -n 'vendor_storage_init|vendor_storage_read|vendor_storage_write' u-boot
rg -n 'rk_vendor_read|rk_vendor_write|ram_vendor_storage' kernel*
```

ID レジストリ、フォーマットのバージョン、サポートメディア、サービスバージョン、許可ポリシー、および電源損失/OTA レコードを配信します。 スクリーンショットのアンロードされた図は、元のフロー図に置き換えられます。利用可能なソースとパラメータは発明されていません。 [付属記事](https://mp.weixin.qq.com/s/hv_oSAa7SZSpjwOI16nBQw)

## 製品の読み出し {#products-and-further-reading}

RK3588 ベースの [Sige7](https://www.armsom.org/sige7)、 [AIM7](https://www.armsom.org/aim7)、または [LM7](https://www.armsom.org/lm7) でArmSoMの評価を開始します。 または RK3576 ベースの [CM5](https://www.armsom.org/cm5) および [Sige5](https://www.armsom.org/sige5)。 [Sige7](https://docs.armsom.org/armsom-sige7)、[CM5](https://docs.armsom.org/armsom-cm5)、[Sige5](https://docs.armsom.org/armsom-sige5)のドキュメントでインターフェイスと利用可能な画像をチェックします。 これらのリンクは、製品選択をサポートし、ここで説明するすべてのSDKの組み合わせを認証しません。
