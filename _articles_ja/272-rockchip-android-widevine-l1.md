---
title: Rockchip Android 14 で Widevine L1 を統合し検証
description: Rockchip Android 14 で Widevine L1 を統合し検証
excerpt: Rockchip Android 14 で Widevine L1 を統合し検証
translation_key: 272-rockchip-android-widevine-l1
slug: 272-rockchip-android-widevine-l1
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

中国語 RK-SM-YF-773 V1.0.0 に基づく。 そのテーブルは、RK3326、RK3399、RK3562、RK356x、RK3568、RK3576、RK3588のAndroid14をリストします。 カーネルは指定されていません。 これはArmSoMプラットフォームのリファレンスです。ボードのAndroid BSP、TEE / OEMCrypto、登録と生産キープロセスにマッチします。 L1やGMSの製品を認証しません。 フラッシュ、登録、アップロード、ハードウェアテストは行いません。 英語版PDFは存在しません。英語/ロシア語/ドイツ語は同じソースコードを保持していますが、既に英語を上回っています。

## 1 スコープ {#1-scope}

ワイドバインDRMクライアントをデバイス/SoCに統合し、GMS/AOSPとAndroid14 LRの区別により、IRの初期リリースと検証とトラブルシューティングが改善されます。

## 2 エコシステム {#2-ecosystem}

赤い箱のCDMおよびOEMCrypto HALに焦点を合わせて下さい:

![ワイドブインエコシステム(ソースベクトル図)](/docs/rockchip-android-widevine-l1/images/pdf-p03-1.webp)

ワイドブインエコシステム(ソースベクトル図)

### 2.1 L1の要件 {#21-l1-requirements}

1. 厳密にはWidevine Level1のセキュリティ要件を満たしています。
2. 迎合的な L1 OEMCrypto を使用して下さい; 普通チップセットの売り手によって供給される多用性がある OEMCrypto と CDM を造ります。 デバイスメーカーは、そのベンダーからビルドを取得します。
3. ブランド/モデルを登録することで、有効なシステム ID を取得。 レコードは、生産前に統合および RELEASED の間に IN_TESTING です。
4. 認証:2.0 は、キーボックスをリクエストします。4.0 は、ソースの「密送」データをアップロードし、クラウドプロジェクトとアップロードキーを作成します。 このあいまいなソースの用語は、インターフェイス仕様に対してチェックする必要があります。
5. リリース前の統合テストを完了します。

### 2.2 L3の要求 {#22-l3-requirements}

Level3の要件に従い、WidevineのプレビルドL3ライブラリを使用します。 デバイスファミリー登録、鍵箱、証明書のリクエストは必要ありません。 適切なプラットフォームを選択します。レコードは別々のデータベースを使用し、交換できません。 ワイドバイン・インテグレーション・コンソールは、AOSP/CE(Linux) を運用しています。APFE は GMS/GAS/AAOS に対応しています。

## 3 Android DRMの統合 {#3-android-drm-integration}

### 3.1 GMSの特長 {#31-gms}

GMS 要求SDKには、デフォルトでベンダー/ワイドバインが含まれています。 GAS/AAOS 自動車機器は、関連するパートナーチームからソフトウェア/ドキュメントアクセスを取得しています。 クライアントコード、テスト、管理プラットフォームは別々です。

### 3.2 AOSPの特長 {#32-aosp}

GMS なしで AOSP を直接サポートする Widevine 。 ソースワークフロー:

![AOSP 統合ワークフロー(ソースベクトル図)](/docs/rockchip-android-widevine-l1/images/pdf-p05-2.webp)

AOSP 統合ワークフロー(ソースベクトル図)

### 3.2.1 L1 ワークフロー {#321-l1-workflow}

1. チップセットベンダーからL1 OEMCryptoを入手してください。
2. [リクエスト統合コンソールアクセス](https://developers.google.com/widevine/drm/device-management/ic-workflow/getting-access?hl=zh-cn)、デバイスを登録し、キーボックスをリクエストします。 ブランド/モデルは、ソースのスペルproduct.ro.manufacturer / product.ro.modelに対応し、SDKのプロパティプレフィックスを確認します。
3. `<branch>/libwvdrmengine`と`<branch>/libwvdrmengine/docs`でCDMソース/ドキュメントを入手してください。 自動ビルド検出のために、AOSP ROOT/vendor/widevine の下に設置します。
4. `sh build_and_run_all_unit_tests.sh`/libwvdrmengine/のWIDEVINE_ROOT/libwvdrmengine/のWVTSの統合テストで実行して下さい;CTSは推薦されます。

### 3.2.2 L3 ワークフロー {#322-l3-workflow}

ライブラリ: ベンダー/ワイドバイン/libwvdrmengine/level3/*/libl3oemcrypto.cpp。 ご家族の登録、鍵箱、証明書のリクエストは不要。

### 3.2.3 L1 を有効にします。 {#323-enable-l1}

プロダクト装置/ロックチップ/rk.../BoardConfig.mk:

```make
BOARD_WIDEVINE_OEMCRYPTO_LEVEL := 1
```

### 3.2.4 GMSサービス(AOSPでは必要ありません) {#324-gms-service-not-needed-for-aosp}

このソースセクションでは、プロビジョニング4.0はGMSを必要としますが、AOSP4.0登録を記述しています。 実際の統合ルートから解決します。 設定後、SDK ルートでランチを実行し、値をチェックします。

```make
BUILD_WITH_GOOGLE_MARKET := true
```

```sh
get_build_var BOARD_WIDEVINE_OEMCRYPTO_LEVEL
get_build_var BUILD_WITH_GOOGLE_MARKET
```

### 3.2.5 ワイドバインリポジトリ {#325-widevine-repository}

Android14 IR のスキップ ベンダー/ワイドバングで、Android14 LR にアップグレードされた古いシステムの場合:

```sh
cp -rf prebuilt/arm64/liboemcrypto_lr.so prebuilt/arm64/liboemcrypto.so
cp -rf prebuilt/arm/liboemcrypto_lr.so prebuilt/arm/liboemcrypto.so
```

デフォルトキーボックスライブラリは、次のプロビジョニング値を記録します。 ハードウェア/ロックチップ/キーマスター4/rockchip_rkp_service に LR ツールを交換した後、デフォルトの CSR のみが抽出されます。

```text
"provisioning":"OEMCrypto_Keybox"
```

```sh
cp -rf bin/arm/rockchip_rkp_factory_extraction_tool_lr bin/arm/rockchip_rkp_factory_extraction_tool
cp -rf bin/arm64/rockchip_rkp_factory_extraction_tool_lr bin/arm64/rockchip_rkp_factory_extraction_tool
```

```json
{"build_fingerprint":"rockchip/rk3562_u/...TXNlLWtleXM=","name":"default","serialno":"rk83991906"}
```

## 4 規定要件 {#4-provisioning-requirements}

デバイス/OEMCryptoによるソース分類:

|デバイス|OEMクリプト|DICE|2.0|3.0|4.0 ノンディス|4.0 ダイス|
|---|---|---|---|---|---|---|
|新着情報|v18+|はい|-|-|-|必須(デフォルト)|
|新着情報|v17+|いいえ|必須(デフォルト)|オプション|オプション|-|
|新着情報|v17 以前|いいえ|必須(デフォルト)|オプション|-|-|
|既存の|v17+|いいえ|必須(デフォルト)|オプション|-|-|

### 4.1 OTAからAndroid14(LR) {#41-ota-to-android14lr}

暫定2.0を使用して、L1キーボックスをフラッシュします。 この省略された例は完全な実際のクレデンシャルではありません。

```xml
<?xml version="1.0"?>
<Widevine>
<NumberOfKeyboxes>1</NumberOfKeyboxes>
<Keybox DeviceID="test-001"><Key>738a1896e6c7ec9fa3079220aaaa132</Key>
<ID>0000000200...</ID><Magic>6b626f78</Magic><CRC>5d6a650a</CRC></Keybox>
</Widevine>
```

以前は、キーボックスと互換性を保持し、ツール1.64でkdbとkdbに変換します。 古いAPFE SKUを再利用するAndroid12/13〜14または新しいプロジェクトをアップグレードするプロジェクトは、キーボックス登録を維持する必要があります。 新規デバイスが機能しても認証が一致しないため、to4.0を切り替えると出荷機器を拒否できます。

### 4.2 Android14 IR {#42-android14-ir}

新しいAndroid14は、次のようにプロビジョニング4.0を使用します。

![出典技術図:PDFページ8、図1(中国語)](/docs/rockchip-android-widevine-l1/images/pdf-p08-3.webp)

出典技術図:PDFページ8、図1(中国語)

1. SoCベンダーはOEMCrypto TAを開発しています。
2. SoCベンダーは、Widevine でチップセットを登録します。
3. ワイドブイン/APFE で装置を登録するOEM。
4. OEMは、KDFのグローバル一意128ビットSoCキーが新しいOEMCryptoキーペアを生成し、信頼の根本として1チップUDSを使用します。
5. OEMは装置を製造します。 焦点 on3および5。

### 4.2.1 デバイスを登録する {#421-register-devices}

チップセット登録(ステップ2)を最初に確認します。 AOSPはWidevineに登録しています。GMSは一般的に、A3plと既存のAPFE製品情報を使用します。 スクリーンショット: デバイスを選択→編集→完成赤のボックス CPU メイク/CPU Model→Register DRM.

![出典技術図:PDFページ9、図1(中国語)](/docs/rockchip-android-widevine-l1/images/pdf-p09-4.webp)

出典技術図:PDFページ9、図1(中国語)

![出典技術図:PDFページ9、図2(中国語)](/docs/rockchip-android-widevine-l1/images/pdf-p09-5.webp)

出典技術図:PDFページ9、図2(中国語)

![出典技術図:PDFページ10、図1(中国語)](/docs/rockchip-android-widevine-l1/images/pdf-p10-6.webp)

出典技術図:PDFページ10、図1(中国語)

![出典技術図:PDFページ10、図2(中国語)](/docs/rockchip-android-widevine-l1/images/pdf-p10-7.webp)

出典技術図:PDFページ10、図2(中国語)

![出典技術図:PDFページ10、図3(中国語)](/docs/rockchip-android-widevine-l1/images/pdf-p10-8.webp)

出典技術図:PDFページ10、図3(中国語)

![出典技術図:PDFページ10、図4(中国語)](/docs/rockchip-android-widevine-l1/images/pdf-p10-9.webp)

出典技術図:PDFページ10、図4(中国語)

フォームの例では、プロビジョニング4.0、キーのアップロード、DICE No、OEM_CRYPTO_V18_5、TEE/TA OTA はい、個々のOTA はい、ロールバック保護 はい、特権デバッグ無効 はい、可聴周波出力シャットダウン いいえ。 LR は Keybox/Verifier キーを使用します。 Fields5.1 デジタル出力サポート(デジタル出力/HDCP がない場合の未指定)と5.2 がデジタルビデオ出力を無効にすると、デバイスを反映し、HDCP_V2_3/Yes をブラインドでコピーしないようにする必要があります。 必須項目は、以下のとおりです。

![出典技術図:PDFページ11、図1(中国語)](/docs/rockchip-android-widevine-l1/images/pdf-p11-10.webp)

出典技術図:PDFページ11、図1(中国語)

### 4.2.2 製造 {#422-manufacturing}

ワイドバインRKPのCSRを抽出・アップロードする前に、シリアル番号とIDの検査をプログラムします。 コマンドを使用してデバッグします。プロダクションは RKDevInfoWriteTool を使用します。 不足している場合、システム/セキュリティ/プロビジョナーでmmでビルドします。

```sh
rkp_factory_extraction_tool64 --output_format build+csr > /sdcard/csr.json
```

シリアル/ID の証明のプログラミングが普通一度再起動した後。 RKPは、ベンダーストレージでCSRを生成し、リエンターローダー、フラッシュアテスティングキーボックス、ツールディレクトリにCSRを読み込む。 ID66/67 が使われています。 デフォルト、広葉樹、非空シリアルノをチェックします。例データは短縮されます。...

```c
#define VENDOR_CSR_SERIAL_ID 66
#define VENDOR_CSR_ID 67
```

![出典技術図:PDFページ12、図1(中国語)](/assets/localized/figures/en/4947a86e1c97e83c9b59.webp)

出典技術図:PDFページ12、図1(中国語)

```json
{"build_fingerprint":"rockchip/rk3562_u/...TXNlLWtleXM=","name":"default","serialno":"rk83991906"}
{"build_fingerprint":"rockchip/rk3562_u/...Vhc2Uta2V5cw==","name":"widevine","serialno":"rk83991906"}
```

CSR 生成は、キーミントを追って、SDK RKDocs/android/Rockchip_Android_Remote_key_Provisioning_Guide をご覧ください。 L1 が有効になっていると、 1 つの抽出物には、キーミントとワイドバインが含まれています。一度アップロードします。

## 5 検証 {#5-verification}

Google/YouTube へのアクセスネットワークに接続します。 証明書のダウンロード(diagram Step3 / 5)の再起動または待機します。

### 5.1 レベル {#51-level}

Drminfo.apk をインストールします。 システム ID は登録に一致しなければなりません。ベンダー/バージョンの違いを無視して下さい。

![出典技術図:PDFページ14、図1(中国語)](/docs/rockchip-android-widevine-l1/images/pdf-p14-12.webp)

出典技術図:PDFページ14、図1(中国語)

![出典技術図:PDFページ15、図1(中国語)](/docs/rockchip-android-widevine-l1/images/pdf-p15-13.webp)

出典技術図:PDFページ15、図1(中国語)

暫定4.0チェックシステムIDは、セキュリティレベル=L1.2147483647だけでなく、証明書なし:登録の確認、CSRアップロード、およびコネクティビティ。8158は、liboemcrypto.soが正しくロードされていないことを意味し、L3が実行されていることを意味する。

### 5.2 ビデオ {#52-video}

ExoPlayerデモ赤ボックス/矢印項目は1分以上再生する必要があります。 フォーマットは、SoCのベンダー/ロックチップ/common/vpu/etc/media_codecs_c2_rk***.xmlとmedia_codecs_secure_rk***.xmlに依存します。

![出典技術図:PDFページ16、図1(中国語)](/docs/rockchip-android-widevine-l1/images/pdf-p16-14.webp)

出典技術図:PDFページ16、図1(中国語)

## 6 よくある質問 {#6-faq}

### 6.1 ファームウェアの登録は同一ですか? {#61-must-registration-firmware-be-identical}

いいえ。同じチップ/プラットフォームとAndroidバージョンが使用できる場合があります。 デバイス名、製品、CPU Make(Rockchip)、CPU Model(actual RK****) がマッチする必要は、少なくとも少なくともデバイス名、製品、CPU Make(Rockchip)、CPU Model(actual RK****) が一致しなければなりません。 ソースは、不完全な情報を認識し、実際の承認結果に従ってください。 プロパティマッピングは以下に保持されます。

### 6.2 L1環境の確認 {#62-confirm-l1-environment}

DrmInfo は L1 を示しています。logcat の検査:

![出典技術図:PDFページ17、図1(中国語)](/docs/rockchip-android-widevine-l1/images/pdf-p17-15.webp)

出典技術図:PDFページ17、図1(中国語)

```text
WVCdm: [cdm_engine.cpp(1089):IsSecurityLevelSupported] level = L1
...
WVCdm: [oemcrypto_adapter_dynamic.cpp(875):Initialize] OEMCrypto_Initialize Level 1 success. I will use level 1.
```

### 6.3 DrmInfoはL1を表示しません {#63-drminfo-does-not-show-l1}

1. DrmInfo の起動/開いてから L1 ライブラリの統合とログを確認します。 IR4.0 と LR2.0 は、以下の規定により異なります。

```text
I/WVCdm: [oemcrypto_adapter_dynamic.cpp(885):Initialize] Level 1 Build Info
(v18): {"soc_vendor":"Rockchip","soc_model":"rk3562","ta_ver":"18.5.0+May 15 2024 14:48:28","uses_opk":true,"tee_os":"Optee","tee_os_ver":"3.13.0","form_factor":"tablet","implementer":"Rockchip","provisioning":"OEMCrypto_BootCertificateChain","is_factory_build":"false","fused":false,"is_debug":false}
```

```text
I/WVCdm: [oemcrypto_adapter_dynamic.cpp(885):Initialize] Level 1 Build Info
(v18): {"soc_vendor":"Rockchip","soc_model":"rk3562","ta_ver":"18.5.0+May 15 2024 14:48:28","uses_opk":true,"tee_os":"Optee","tee_os_ver":"3.13.0","form_factor":"tablet","implementer":"Rockchip","provisioning":"OEMCrypto_Keybox","is_factory_build":"false","fused":false,"is_debug":false}
```

2. For2.0は、キーボックスのプログラミングを確認します。 for4.0登録とネットワーク。 GMSは、Widevineに登録し、広範囲にわたるCSRをアップロードしなければなりません。GMSではサーバーのリーチビリティをチェックします。

```sh
ping remoteprovisioning.googleapis.com
```

RkpdWidevine の証明書の失敗を検索します。500 は通常登録の失敗か、不足している CSR のアップロードを示します。 ソース障害/成功ログ:

```text
2024-04-19 10:38:14.366 2333-2406/? E/RkpdWidevine: Server request for WV certs
failed. Error: 500
2024-04-19 10:38:14.368 2333-2406/? E/RkpdWidevine: WV Provisioning failed.
java.io.IOException: Failed to request WV certs. Error: 500
at
com.android.rkpdapp.provisioner.WidevineProvisioner.sendNetworkRequest(WidevineProvisioner.java:188)
at
com.android.rkpdapp.provisioner.WidevineProvisioner.fetchWidevineCertificate(WidevineProvisioner.java:168)
at
com.android.rkpdapp.provisioner.WidevineProvisioner.provisionWidevine(WidevineProvisioner.java:144)
at
com.android.rkpdapp.provisioner.WidevineProvisioner.doWork(WidevineProvisioner.java:97)
at androidx.work.Worker$1.run(Worker.java:82)
at
java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145)
at
java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:644)
at java.lang.Thread.run(Thread.java:1012)
```

```text
Line 45913: 2024-05-15 20:17:52.504 2947-5376/? I/RkpdWidevine: Starting WV
provisioning. Current attempt: 0
Line 46152: 2024-05-15 20:17:53.843 2947-5376/? I/RkpdWidevine: Provisioning
successful.
```

未解決の起動/DrmInfo logcat およびシリアルログ、登録データ/スクリーンショット、adb バグ報告、RKP CSR を提供している場合。 For4.0 システム ID は 2147483647 と一致の登録と異なる必要があります。 ソースは、ここで「非GMS / APSFE」をミックスし、プラットフォームを2.2で区別します。

### 6.4 画像/緑または破損フレームなしで可聴周波 {#64-audio-without-imagegreen-or-corrupt-frames}

レコードの症状とadbバグ報告; チップXMLファイルin5.2と対応するrk***エントリを確認してください。

### 6.5 どちら2.0と4.0? {#65-both20-and40}

装置ごとの1つのモデルだけ;OEMは選びます。 仕様は、オーディオではなくビデオ出力保護をカバーしています。 レベル1では音声出力保護は必要ありません。

### 6.6 OEMCrypto版 {#66-oemcrypto-version}

ソースは、利用可能な最新の推奨事項です。 新規導入の Fromv18 では、4.0 が必要です。既存のデバイスは tov18+ をアップグレードし、製造時間プロビジョニングを維持しなければなりません。 次の表は、現在の保証ではなく、ソーススナップショットです。

|アンドロイド|バージョン日付|メディアDRM HIDL|CDM|OEMCrypto(新しい)|OEMCrypto (アップグレード)|
|---|---|---|---|---|---|
|アンドロイド15.0 V+|TBD|com.google.android.widevine.nonupdatable com.google.android.widevine.jp com.google.android.widevine.lazy udc-widevine-release の リリース|19.0.0(APEX) 仕様|19.1+|18.1|
|アンドロイド14.0 U +|2023-10|com.google.android.widevine.nonupdatable com.google.android.widevine.nonupdatable com.google.android.widevine.lazy|18.0.0(APEX) の仕様|18.1+|17.1|
|アンドロイド13.0 T +|2022-08|android.hardware.drm-service.widevine (tm-widevine-release) - アダルトアフィリエイトプログラム モデル募集 モデルログイン|17.0.0|17.1|16.3+|
|アンドロイド12.0 S+|2021-10|アンドロイド.hardware.drm@1.4 スク・ワイド・バインリリース|16.1.0|16.3 /16.4|16.3 /16.4|
|アンドロイド11.0 R+|2020-09|アンドロイド.hardware.drm@1.3 rvc-widevine-release|16.0.0|16.3 /16.4|15.x /16.3 /16.4|

HIDLエントリーとAndroid15「TBD」を繰り返し、現在指定されていない状態に更新されます。

### 6.7 アップロードのタイミング {#67-upload-timing}

エンドユーザーが電源を入れる前にデバイス情報をアップロード, 個別にまたはバッチで; Googleのレビューのためのレコードを保持します。.

## 7 付録: Android14 コード環境 {#7-appendix-android14-code-environment}

これらのリポジトリがコミットされているか確認し、RKから欠落しているパッチを入手してください。 技術的なコミットレコード内の投稿者を保存します。

### ベンダー/ワイドバング {#vendorwidevine}

```text
commit 9f0b92744eeaa144629c6c2e0101d40a50160d7e (HEAD)
Author: callen.cai <callen.cai@rock-chips.com>
Date: Wed May 15 15:15:24 2024 +0800
widevine : Add android LR version.
commit bab2013c13fdb22c5f244d38510c998da4c245ba (rk/rk35/mid/14.0/develop,
m/rk35/mid/14.0/develop)
Author: callen.cai <callen.cai@rock-chips.com>
Date: Mon Apr 22 09:07:46 2024 +0800
widevine : update opk to v18.5.
This version support widevine RKP.
```

### 装置/ロックチップ/共通 {#devicerockchipcommon}

```text
commit 56aa6a72e6f00753614fba71edef7261509320d6
Author: callen.cai <callen.cai@rock-chips.com>
Date: Tue Apr 23 16:28:03 2024 +0800
sepolicy : add sepolicy for widevine rkp csr provisioning.
-------------------------------------------------------------
commit b336ed61eff291ee0b9170e9a6415fd248a41428
Author: callen.cai <callen.cai@rock-chips.com>
Date: Tue Dec 19 17:12:08 2023 +0800
media_drm : add PRODUCT_VENDOR_LINKER_CONFIG_FRAGMENTS configuration
for widevine L1.
```

### フレームワーク/av {#frameworksav}

```text
commit 1649daedd5a3fc8bc1a876c512fe657ee4132a80 (HEAD, tag: android-14.0-mid-rkr4, m/rk35/mid/14.0/develop, aosp/rk35/mid/14.0/develop)
Author: Robert Shih <robertshih@google.com>
Date: Wed Jul 12 12:50:41 2023 -0700
DrmRkpAdapter: only return HALs supporting get bcc
commit 0c588a79543ee1ae5a74c7a27bd4731161b8c409
Author: Robert Shih <robertshih@google.com>
Date: Mon Jul 10 11:54:57 2023 -0700
DrmRemotelyProvisionedComponent: assemble csr in adaptor
commit 72cc71abe5b8544f467e2e8e9d7f9930d0dc32e9
Author: Kyle Zhang <kelzhan@google.com>
Date: Thu Jun 15 00:16:42 2023 +0000
Create libmediadrmrkp as drm to irpc adapter library
```

### ハードウェア/ロックチップ/キーマスター4 {#hardwarerockchipkeymaster4}

```text
IR:
commit a6ba57b20d107ccf318fc678a1360fd963c8996e (HEAD)
Author: callen.cai <callen.cai@rock-chips.com>
Date: Mon May 13 17:06:07 2024 +0800
rkp : add sepolicy for get serial number.
commit 7a176bf1ccf45cc0bc67b5dda8b855f6cfc057f3 (tag: android-14.0-mid-rkr4,
rk/rk35/mid/14.0/develop, m/rk35/mid/14.0/develop)
Author: callen.cai <callen.cai@rock-chips.com>
Date: Tue Apr 23 16:24:16 2024 +0800
rkp : support widevine rkp csr provisioning.
LR:
commit c6b01283afafe0ce4d9bf8ba22103ee0e33606dc
Author: callen.cai <callen.cai@rock-chips.com>
Date: Sat Jun 22 10:30:35 2024 +0800
rkp : Add LR version rkp csr tools.
```

### システム・セキュリティ {#systemsecurity}

```text
commit 9b8fc62d77f0d7cf5f79efdaca53c2ee31c96dc0 (HEAD, tag: android-14.0-mid-rkr4, m/rk35/mid/14.0/develop, aosp/rk35/mid/14.0/develop)
Author: Robert Shih <robertshih@google.com>
Date: Mon Jul 10 13:07:35 2023 -0700
rkp_factory_extraction_tool: append drm CSRs
commit 36356e22faf3e78f0fbb90a03a4d750b15402395
Author: Robert Shih <robertshih@google.com>
Date: Wed Jun 28 15:32:45 2023 -0700
Export rkp_factory_extraction_tool on ci
```

### フレームワーク/ネイティブ {#frameworksnative}

ソースは、このマニュアルの変更を要求します。

```diff
diff --git a/libs/renderengine/skia/AutoBackendTexture.cpp b/libs/renderengine/skia/AutoBackendTexture.cpp
index 23c99b0796..acd7ae844b 100644
--- a/libs/renderengine/skia/AutoBackendTexture.cpp
+++ b/libs/renderengine/skia/AutoBackendTexture.cpp
@@ -44,7 +44,7 @@ AutoBackendTexture::AutoBackendTexture(GrDirectContext* context, AHardwareBuffer
isOutputBuffer);
mColorType =
GrAHardwareBufferUtils::GetSkColorTypeFromBufferFormat(desc.format);
if (!mBackendTexture.isValid() || !desc.width || !desc.height) {
- LOG_ALWAYS_FATAL("Failed to create a valid texture. [%p]:[%d,%d]
isProtected:%d "
+ ALOGE("Failed to create a valid texture. [%p]:[%d,%d] isProtected:%d "
"isWriteable:%d format:%d",
this, desc.width, desc.height, createProtectedImage,
isOutputBuffer,
desc.format);
```

## 8 付録: 公式参照(一部APFEが必要) {#8-appendix-official-referencessome-require-apfe}

- [プロビジョニング4.0](https://developers.google.com/widevine/drm/specification/provisioning-4?hl=zh-cn)
- [プロビジョニング4.0オプション](https://developers.google.com/widevine/drm/specification/provisioning-4/options?hl=zh-cn#device_key_database_model)
- [試験・CSRアップロード](https://docs.partner.android.com/gms/building/integrating/att-keys/rkp?hl=zh-cn#extract_and_upload_the_widevine_csr)
- [RKP よくある質問](https://docs.partner.android.com/gms/building/integrating/att-keys/rkp-faqs?hl=zh-cn#upload-update)
- [ArmSoM](https://docs.armsom.org/)

{% endraw %}
