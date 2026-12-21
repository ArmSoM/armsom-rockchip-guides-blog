---
title: RockchipのAndroidワイドバイン:L1プロジェクトの準備とKeyboxワークフロー
description: RockchipAndroidワイドバイン:L1プロジェクトの準備とKeyboxワークフロー — Android / Rockchip
excerpt: RockchipAndroidワイドバイン:L1プロジェクトの準備とKeyboxワークフロー — Android / Rockchip
translation_key: 262-rockchip-widevine-project-preparation
slug: 262-rockchip-widevine-project-preparation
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

ArmSoM 開発者向けプラットフォームリファレンス ソース: カバー V1.0/リビジョン テーブル V2.0. SoC、Android SDK/BSP、カーネルの設定、ベンダーのツールをボードにマッチさせる。 ソースは特定のArmSoMボードやカーネルリリースのサポートを確立しません。 ArmSoM ハードウェア検証は行いません。 たとえばスクリーンショットは、ArmSoMテスト結果ではなくソースからあります。

## ソースコードとスコープ {#source-version-and-scope}

これは、歴史あるRockchipのAndroid Widevineプロジェクトスタートガイドです。 そのカバーはV1.0を言います。リビジョンテーブルにはV2.0とKeyboxアプリケーション手順の追加が含まれています。 ラベルはここに保持されます。完全な技術的なボディは使用されます。 特定の SoC、SDK リリース、カーネルバージョンを指定していません。 ワイドバインL1は、TrustZoneと適切なWidevine L1 Android SDKを備えたプラットフォームが必要です。 本資料は、現在ライセンス条件、ポータルの動作、認証、またはArmSoM製品の適格性を確立しません。 中国語PDFのみが提供され、全ての言語でオリジナル図(一部英語ラベル)が再利用できます。

## 1 概要 {#1-overview}

### 1.1 ワイドバイン {#11-widevine}

ソースは、Android 3.0以降に導入されたGoogle DRM機能としてWidevineを導入しています。 [Widevine Website](https://www.widevine.com/)は、製品、技術、文書、Keybox、サポート情報を提供します。 ソースは、次の3つのセキュリティレベルを区別します。

| レベル | セキュアブートローダ | 主規定 | セキュリティハードウェア/TEE | Keyboxとビデオキー処理 | ビデオパス |
|---|---|---|---|---|---|
| L1 | はい | 工場所在地 | はい | キーは、ホストCPUにクリアに露出しません | ハードウェア保護されたビデオ・パス |
| L2 | はい | 工場所在地 | はい | キーは、ホストCPUにクリアに露出しません | レンダリング者に配信されたビデオストリームをクリア |
| L3 | はい | フィールド | いいえ | ホストCPUに露出したクリアキー | デコダーに配信されたビデオストリームをクリア |

![元のセキュリティレベルの比較](/docs/rockchip-widevine-project-preparation/images/p004-01.webp)

*元のセキュリティレベル比較 — 中国ソースPDF、元の図、p。 郵便番号

L2の要求が限られているため、ガイドは主にL1とL3を提供しています。 L3は特別な破片なしで内容およびKeyboxのための基本的な保護を提供しますまたは特別な条件なしで、コンテンツ プロバイダーのための解決の条件は、特別な条件なしで提供します。 L1は、Keybox、暗号化/復号化キーおよび復号化されたストリームのRockchipTrustZoneハードウェア保護を使用します。 コンテンツプロバイダが明示的にTrustZoneとSecure Video Pathを必要とする場合に適用される。

### 1.2 ワイドバンブワークフロー {#12-widevine-workflow}

![暫定、コンテンツ、ライセンスのワークフロー](/docs/rockchip-widevine-project-preparation/images/p005-01.webp)

*中国語のソースPDF、オリジナル図、pの提案、コンテンツ、ライセンスのワークフロー .* .*

1. 暗号化サーバーは、コンテンツライブラリで明確なコンテンツを暗号化し、保存します。 標準的な HTTP サーバーは、暗号化されたコンテンツをクライアントデバイスに配信します。
2. 暫定サーバーは、ユニークなデバイス証明書を配布します。 ガイドは、オプションとしてこのステップを記述し、セキュリティを向上させることを意図しています。 デバイスは、そのWidevine Keyboxを信頼の根本として使用して証明書を入手します。 ライセンス要求のキーボックス自体ではなく、RSA署名証明書を使用します。
3. クライアントはライセンスサーバーからライセンスを要求します。 デバイスを検証した後、サーバーは署名済みで暗号化されたライセンスを送信します。 ライセンス取得後、DRMコンテンツにアクセスできる装置です。

## 2 ワイドバイン L1 開発 {#2-widevine-l1-development}

### 2.1 プロジェクト関係 {#21-project-relationships}

![Google、Rockchip、デバイスメーカーの関係](/docs/rockchip-widevine-project-preparation/images/p006-01.webp)

※Google、Rockchip、デバイスメーカー関係 — 中国原図、原図、p 必須項目

図は、キーボックスの配信をGoogleとSDK/WidevineのパッチをRockchipに割り当て、デバイスメーカーが両方の入力を統合します。

### 2.2 プロジェクト開発シーケンス {#22-project-development-sequence}

![L1プロジェクト開発フロー](/assets/localized/figures/en/ddb8177d7bc2e40bc234.webp)

※L1プロジェクト開発フロー — 中国原発PDF、原図、p. 郵便番号

1. Rockchipプラットフォームを選択。L1はTrustZoneサポートが必要です。
2. Rockchip からワイドバイン L1 アンドロイド SDK を入手してください。
3. ワイドバインとの商用関係を確立し、CDMプラグインに適用します。
4. ワイドブインレベル1は、キーボックスに当てはまります。
5. 関連するRockchipパッチを入手してください。
6. レベル1のパッチとワイドボーンCDMクライアントをSDKに統合します。
7. 開発・テスト
8. 工場生産中、Keyboxをプログラムします。

### 2.3 Keybox アプリケーション手順 {#23-keybox-application-steps}

![Keybox アプリケーションと生産ワークフロー](/docs/rockchip-widevine-project-preparation/images/p008-01.webp)

*Keyboxアプリケーションと生産ワークフロー — 中国ソースPDF、元の図、p。 日 時

元の図の青い箱はOEMの仕事を識別します。 順序を指示して下さい:

1. 会社のメールを使用してGoogleアカウントを作成します。
2. 2048ビットRSA暗号キーとして指定されるPGPのキーを作成します。
3. 統合プラットフォームに登録する。
4. サインイン
5. デバイスを追加します。
6. Googleホワイトリストのモデル、メイク、その他のデバイス情報を供給します。
7. DeviceIdを手動で生成し、アップロードします。
8. インテグレーションプラットフォームは、この情報からKeyboxを生成します。
9. Keyboxをダウンロードして確認します。
10. デバイス上でWidevineレベル1をテストします。
11. プログラミングのKeyboxの後で大量生産されたレベル1/2装置を出荷して下さい。

## 3 よくある質問 {#3-faq}

### 3.1 Widevine_DRM_Getting_Started {#31-widevine_drm_getting_started}

Googleは、メーカーがWidevine L1に適用されるときに、そのGet Started文書を供給しています。 オリジナルのガイドでは、次の参考ポイントを提示します。

1. ワイドブインCDMクライアント、Android側統合プラグインに適用します。 異なるAndroidリリースでは、異なるプラグインを使用します。
2. 組織固有の資格情報に適用されます。 Widevine Cloud License Service へのアクセスには、組織認証の資格が必要です。このガイドでは、インタラクションフロー内の関連認証証明書にリンクされているキーについて説明します。
3. Widevine を組み込んだ Android 製品の場合、レポート ルートは最終アプリケーションに依存し、サーバー側の allowlists を含む場合があります。 プレイストア、Gmail、YouTubeなどのGoogle Appsが必要なデバイスは、Androidのパートナーシップチームに向けられています。 Google AppsのないAOSPデバイスはWidevineに向けられています。
4. 歴史文書はライセンス契約が必要で、Widevineは製品/サービスのライセンス料を請求しません。 これにより、現在の商用または法的条件の確認がされていないソースコンテキストです。
5. ソースはWidevineのウェブサイトに質問を指示します。

### 3.2 Widevine_DRM_Getting_Started_Device_Management {#32-widevine_drm_getting_started_device_management}

主にAOSPをターゲットとする部品です。 ATV認定プロジェクトは、該当するATV要件に従う必要があります。 ソースは、Keyboxアプリケーションが1ヶ月以上未解決のままであれば、Rockchipを援助を求めることを示唆しています。 Googleは、Widevine L1 Keyboxアプリケーションでデバイス管理ガイドを通常提供しています。 要約されたプロセスは:

1. Widevine は、統合プラットフォームを通じてデバイスと Keyboxes を管理します。 アカウントを作成して登録します。Widevine が要求するパブリック PGP キーを発行します。 口座承認後ログインが可能です。
2. Googleアカウントを作成した後、Widevine に統合プラットフォームに登録してください。
3. [統合プラットフォーム](https://integration.widevine.com/) にサインインします。
4. デバイス → 管理で、デバイスを追加したり、既存のデバイスレコードを編集したり、既存のデバイス用の Keyboxes を生成したりする3つのアクションを使用します。 ソースは対応するボタン`GENERATEKEYBOXS`をスペルします。

![デバイス管理インターフェイス](/docs/rockchip-widevine-project-preparation/images/p011-01.webp)

*デバイス管理インターフェイス — 中国ソースPDF、元の図、p。 お電話でのお問い合わせ

### 3.3 Googleの合意検討 {#33-google-agreement-considerations}

ソースは、Widevineチーム要求の企業の背景、従業員数、R&Dスタッフの比率、以前に提供したブランド、将来の製品指示、および申請者が独自のブランドを持っているかどうかを言う。 セキュリティの質問は、キーの保護、安全な起動、および不正な再燃に対する保護に懸念するかもしれません。 ガイドは、そのような回答をRockchipの支援を提供しています。 また、Googleの書面による要求に応じて、ライセンスは7日以内に書面(電子メールを含む)で堅牢性要件に自己認証する必要があるかもしれません(電子メールを含む)。 これらは、歴史的文書の記述であり、プロジェクトに実際に適用されている合意に対してチェックする必要があります。

関連公式ドキュメント: [ArmSoM](https://docs.armsom.org/)・[Rockchip](https://www.rock-chips.com/)

{% endraw %}
