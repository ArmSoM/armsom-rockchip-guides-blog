---
title: 監査Android CAの信頼ストア:eMudhraとArmSoMファームウェアのメンテナンスワークフロー
description: 別のブラウザ、Androidシステム、APEXおよびアプリケーション信託ストアを暗号化し、証明書の識別、パッチレビュー、OTA回帰を計画します。
excerpt: 別のブラウザ、Androidシステム、APEXおよびアプリケーション信託ストアを暗号化し、証明書の識別、パッチレビュー、OTA回帰を計画します。
translation_key: android-ca-trust-store-emudhra-audit
slug: android-ca-trust-store-emudhra-audit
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
- TLS
- CA
- セキュリティー
- ArmSoM
content_type: platform-reference
evidence_label: プラットフォームの参照
image: /assets/engineering-guides-20261117/android-trust-en.webp
social_image: /assets/engineering-guides-20261117/android-trust-en.webp
social_image_alt: 'Android TLS: 確認するための4つのパス'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

** Android の信頼性の維持は、各業務接続の背後にある信頼ストアを識別し、デバイスに救済を提供するという点です。これは、2 つのファイルを削除するだけでなく、単に。** 独自の証明書バンドルを持つ Chrome、システム TLS およびアプリは、同じ ArmSoM の Android デバイス上の異なる更新パスに従うことができます。

このガイドは、カスタムAndroidファームウェアを維持しているチームのためのものです。 コマンドは、認証されたデバイスとSDKを検査します。ArmSoMイメージで完全なセキュリティテストを文書化しません。 提供された記事は、アドバイザリー、ターゲットブランチ、アプリケーション依存関係が救済策を決定しながら、調査リードです。

![Android TLS: 確認するための4つのパス](/assets/engineering-guides-20261117/android-trust-en.svg)

## 1. . 事件の確立と救済策の範囲 {#1-establish-the-incident-and-the-scope-of-a-remedy}

Googleは、eMudhra中間キーインシデントを確認し、ChromeとAndroid用の別のブロックメカニズムを説明しました。 これは、すべてのAndroidアプリケーションが更新されたことを確立していません。 後続のポリシー変更が受けられました。ファームウェアを出荷する前に、再度確認してください。 [Google セキュリティアドバイザリー](https://blog.google/security/protecting-chrome-and-android-users-from-compromised-emudhra-intermediate-ca-certificates/)

根、中間証明書、公鍵、葉の証明書を区別します。 異なるチェーンで同じキーを置くことができます。 パブリックキーSPKIをブロックし、根を外すと、異なる効果と互換性コストがあります。

スクリーンショットは、`b74d2bd5.0`と`75680d2e.0`を削除し、その環境でemSign ECCルートCA - G3およびAAA認証サービスを特定する提案します。 **ファイル名は普遍的な除去リストではありません。** AAAのルートは他の正当なチェーンをサポートすることがあります。 BSPのメンテナは、効果的なブロックと担保的な影響の両方を見直しなければなりません。

## 2. . 在庫機器およびアプリケーション接続 {#2-inventory-devices-and-application-connections}

```bash
adb devices
adb shell getprop ro.build.fingerprint
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.security_patch
adb shell pm list packages com.google.android.gms
adb shell ls -ld /system/etc/security/cacerts
adb shell ls -ld /apex/com.android.conscrypt/cacerts
```

エラーの保持: 権限拒否と欠落したパスは、自身によるセキュリティ調査ではありません。 Android版とパッチ日付はビルドを識別するが、モジュールやバックポート状態を証明しない。 Android 14以降では、`/system`だけを検査するのではなく、Concryptの稼働状態のルートストアに注意が必要です。 [AOSPコンテクト](https://source.android.com/docs/core/ota/modular-system/conscrypt)

| 接続方法 | 検査の目的 | 受諾テスト |
| --- | --- | --- |
| クロムのウェブページ | ブラウザのバージョン、rootポリシー、および更新のブロック | ターゲットブラウザをテストする |
| Java/Kotlin システム TLS | セキュリティプロバイダ、APEX、アプリネットワーク構成 | 実際のアプリを介したリクエスト |
| ネイティブまたはクロスプラットフォームコンポーネント | TLSライブラリ、組み込みCAバンドル、依存性リビジョン | そのライブラリで陽性およびマイナスのテスト |
| 民間企業サービス | 専用CA、ピン留め、回転機構 | 生産およびバックアップ証明書 |

`com.google.android.gms`の存在は、すべての独立したTLSスタックのアップデート配信やカバレッジを証明するものではありません。 火基礎の指導は、OSの更新だけでなく、アプリケーション依存性を検査する必要があります。 [基礎指導](https://firebase.google.com/support/guides/compromised-emudhra-intermediate-ca)

## 3. . 指紋と公鍵による証明書の識別 {#3-identify-certificates-by-fingerprint-and-public-key}

対象SDKや公開システム証明書から取得した候補者の証明書をワークステーションに点検します。 `candidate.pem`は、新しいルートをインストールする指示ではなく、調査中のファイルです。

```bash
openssl x509 -in candidate.pem -noout \
  -subject -issuer -serial -dates -fingerprint -sha256
openssl x509 -in candidate.pem -noout -subject_hash_old
openssl x509 -in candidate.pem -pubkey -noout |
  openssl pkey -pubin -outform DER |
  openssl dgst -sha256
```

最初のコマンドは、証明書SHA-256指紋を印刷します。 パブリックキーSPKI上の3番目の計算SHA-256。 変更しないでください。 正確なアドバイザリーやメンテナリストと比較します。 対象となるハッシュファイル名は、一致する対象物、コリジョン、数値サフィックスが考慮するものではありません。 [OpenSSL x509参照](https://docs.openssl.org/3.0/man1/openssl-x509/)

それらを解析する前にSDK証明書を割り当てます。 `emudhra`のファイル名を検索するのは不十分です:

```bash
export SDK_ROOT=/path/to/android-sdk
find "$SDK_ROOT/system/ca-certificates" \
  "$SDK_ROOT/external/conscrypt" \
  -type f \( -name '*.0' -o -name '*.pem' -o -name '*.crt' \) -print
```

行方不明のディレクトリを実際のブランチレイアウトに調整します。 ビルドされたイメージとアクティブモジュールを調べる:未使用のソースコピーを変更しても、デバイスが信頼されることはありません。

## 4. . 治療を保守可能な更新パスに {#4-put-the-remedy-into-a-maintainable-update-path}

1. ファームウェアのアイデンティティと影響を受けた接続リストを凍結します。 公正な指紋を保持し、レコードを構築します。
2. マッチングベンダーのパッチやセキュリティ対応アップデートを優先します。 ルートの変更、中間体をブロックするか、アプリケーションの依存性を更新するかを記録します。
3. システム、APEX および独立した束を、署名、AVB および OTA の統合と一緒に点検して下さい。
4. テスト装置で退会し、段階でロールアウトし、回復プロシージャおよび版の追跡を維持して下さい。

証明書やホスト名の確認を無効にすることは、互換性の修正ではありません。 ピニングは、回転、バックアップキー、および故障処理を必要とします。 1つのピン留めされた証明書は、永久的なソリューションではありません。 [Android Network Security Configuration](https://developer.android.com/privacy-and-security/security-config)は、アプリケーション信託アンカーを定義することができますが、関連のないプロセスを修復しません。

## 5. .. ファイルの検査後に接続を検証 {#5-validate-connections-after-inspecting-files}

ワークステーションから自分のサーバーによって送信されたチェーンを観察します。

```bash
openssl s_client -connect your-server.example:443 \
  -servername your-server.example -showcerts \
  -verify_hostname your-server.example -verify_return_error </dev/null
```

管理するサービスでプレースホルダーを交換します。 サーバは、一般的にルートを省略します。 表示される注文または最後の発行者は、デバイスが選択するチェーンを証明しません。 ワークステーションの結果は、Android アプリケーションテストを置き換えることができません。

| チェック | 保持する証拠 |
| --- | --- |
| 正当な HTTPS | アプリケーション、TLSライブラリ、ホスト名、時間、結果 |
| 無効なチェーンまたは間違ったホスト名を制御 | ラボ内の拒絶反応; ファイルの消失は不十分です |
| アップデートと再起動 | 古くから信頼されるまで、落ちることなくアクティブ・レメディーパーシススト |
| 回復と互換性 | 工場出荷時リセット、バックアップ証明書、OTAサービス、クロック同期 |

公共サービスに攻撃する必要はありません。 ライブ影響を受けるサイトの欠如は、ファイル名への検証を制限しません。保守者は、実際のアプリで管理されたポリシーテストとエクササイズの失敗処理を構築できます。 オフライン製品には、将来のネットワーク、サービス、アップデートの計画も必要です。

このガイドでは、一般的な削除ルールを修正し、GMS のカバレッジと正式なソースに対する検証境界を補正する [Android CAの記事の更新](https://mp.weixin.qq.com/s/URwEId_RlZYRRrHSUy5Jig)を動作します。 デバイス証明書は削除されず、特定のファームウェアが修正されると主張されていません。

## 製品の読み出し {#products-and-further-reading}

RK3588 ベースの [Sige7](https://www.armsom.org/sige7)、 [AIM7](https://www.armsom.org/aim7)、または [LM7](https://www.armsom.org/lm7) でArmSoMの評価を開始します。 または RK3576 ベースの [CM5](https://www.armsom.org/cm5) および [Sige5](https://www.armsom.org/sige5)。 [Sige7](https://docs.armsom.org/armsom-sige7)、[CM5](https://docs.armsom.org/armsom-cm5)、[Sige5](https://docs.armsom.org/armsom-sige5)のドキュメントでインターフェイスと利用可能な画像をチェックします。 これらのリンクは、製品選択をサポートし、ここで説明するすべてのSDKの組み合わせを認証しません。
