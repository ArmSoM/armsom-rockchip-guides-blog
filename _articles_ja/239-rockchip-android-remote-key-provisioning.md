---
title: RockchipのAndroidリモートキープロビジョニング:抽出、アップロード、テストとエラー
description: RockchipのAndroidリモートキープロビジョニング:抽出、アップロード、テスト、エラー - V1.1、CSR、KeyMint、GTS
excerpt: RockchipのAndroidリモートキープロビジョニング:抽出、アップロード、テストとエラー
translation_key: 239-rockchip-android-remote-key-provisioning
slug: 239-rockchip-android-remote-key-provisioning
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
- RKP
- キーミント
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipのAndroidリモートキープロビジョニング:抽出、アップロード、テストとエラー

ArmSoMプラットフォーム参照:中国のRockchipAndroidリモートキープロビジョニングガイド、文書747、V1.1ドラフト、16ページの完全な技術的なコンテンツ。 カバーはバイリンガルですが、技術的な体は中国です。 別々の英語ソースは、このバッチに存在しません。英語、ロシア語、ドイツ語は中国語を翻訳し、4つの数字で9つの元の数字を使用します。 ArmSoM のハードウェアやライブ Google アカウントがテストされていない。 現在のGMS/VSRポリシー、APIおよびツールは、2023ガイドと一致しないと主張しています。 実際のBSP、安全なハードウェアおよび認定パートナーの要件を確認してください。

## 源の曖昧さと運用境界 {#source-ambiguities-and-operating-boundaries}

- このページ-15 は、セキュア・ブート/テスト・対の生産ルールが疑わしいと所定の位置にフラグを立てています。 `is_test=true`の登録は、カジュアルプローブではなく、永久に行われます。 登録したデバイスが常に生産証明書を取得しているクレームは、永久的なテスト登録から区別する必要があります。
- ページの 10 暗号化キーをプライベートキーに呼び出します。 ページ 13 は、暗号化を言います “デバイス公開鍵に”。 これらは、非推奨の暗号記述です。 本ディスカッションでは、デバイス秘密鍵をエクスポートする権限ではなく、CSRにおけるデバイス公開鍵データを懸念しています。 Android 14 は、そのデータの HAL 暗号化を削除しても、秘密鍵が読みやすくなります。
- ソースのカールペイロードは、引用されたJSONプロパティ名が欠けています。 実行可能でないと、保存されず、認証された API スキーマを正しい前にチェックします。 相対的な `./data/local/tmp/...` パスの作業ディレクトリを確認します。 ソース擬似コードはC/Pythonの構文と混同したラッピングをミックスします。条件を明示し、コンパイル可能なコードではありません。
- PDFソフトラップは、フラグ、ハッシュ、プレースホルダー、エラーコードを変更することなく、長いコマンド、JSON文字列、クレデンシャルパス、gtest_filterに結合されました。 ジットの権限は、コード履歴として残っています。連絡先情報には触れません。 OAuth の同意、アップロード、更新、登録は外部状態を変更します。ここで実行されたものはどれもありませんでした。
- 公開鍵の内容は、任意のCSR変更を許さない:書き込みを制限し、冗長ストレージを維持します。 OAuth 認証、サービスアカウントキー、キャッシュされたトークンを保護します。 共有コンピューターで`--cache-token`を使用しないでください。 ルートをテストするには、製造の信頼を確立してはならない。デバイスをリセットすると、ユーザデータが削除される。
- 「Xデバイス」はXを付与しません。サンプルレートは発生しません。 遅延クレームと RemoteProvisioner/API/GMS ルールは、サービス保証ではなく、ソースの日付を記述します。

## 概要 {#overview}

リモートキープロビジョニング(RKP)は、工場から空気を上回るまでプロビジョニングを動かすキー管理を導入しています。 工場の公共キー抽出、ワイヤレス証明書のプロビジョニングと短命証明書を組み合わせます。 Androidの認証インフラの一環として、信頼チェーンを強化し、脆弱性後にデバイスをより回復可能にします。

![RKP 2 の特長](/docs/rockchip-android-remote-key-provisioning/assets/unspecified-p002-figure-01.webp)

図1. RKPワークフロー

OEM工場は、各デバイスからユニークな公共キーを抽出します。メーカーは、それをGoogleのバックエンドにアップロードします。 独自の秘密鍵を所有しているプロビジョニングサーバーに提供することで、デバイス要求の認証キー。 サーバは、デバイス用の公開鍵とサイン証明書を検証します。

このため、ベンダーソフトウェア要件(VSR)12以降でチップセットでAndroid 13以降で起動するデバイスは、RKPをサポートする必要があります。 主要なステップは、Android Partner API の設定、証明書署名リクエスト(CSR)の抽出、CSR のアップロードです。

クイックスタート: Android Partner API が既に設定されている場合、RKP フローを次のコマンドで完了します。 CSR を抽出します。

```text
adb shell  rkp_factory_extraction_tool --output_format build+csr > csrs.json
```

CSR のアップロード:

```text
./device_info_uploader.py --credentials /secure/storage/cred.json --json-csr csrs.json --cache-token --company-id COMPANY_ID
```

GTSテストを実行します。

```text
run gts -m GtsGmscoreHostTestCases
```

注意: このガイドの時点で、RKPは工場の認証鍵を交換するのではなく、サプリメントを補充します。

認証キーが以下のように規定されているかどうかを確認してください。

```text
adb push VtsAidlKeyMintTargetTest /data/local/tmp/
adb shell chmod +x /data/local/tmp/VtsAidlKeyMintTargetTest
adb shell
su
./data/local/tmp/VtsAidlKeyMintTargetTest --gtest_filter=PerInstance/AttestKeyTest.RsaAttestedAttestKeys/0_android_hardware_security_keymint_IKeyMintDevice_default
```

`hardware/interfaces/security/keymint/aidl/vts/functional` で `mm` を実行することで VtsAidlKeyMintTargetTest を構築します。

## 1. . Android Partner API の設定 {#1-configure-the-android-partner-api}

Android Partner API は、Google Cloud プロジェクト (GCP) API でユーザーアカウントをサポートしているAPIです。 他のパートナーAPIサービスで`cred.json`として保存された認証情報は再利用できます。 初めてのユーザーは、Android Partner API セットアップ手順に従う必要があります。GCP プロジェクトに OAuth 2.0 クライアント ID を作成した後、`cred.json` としてダウンロードします。

参照された設定資料へのアクセスは、EMADA、TMADA、TMADAなどのMADAの署名者や、GMSの配布ライセンスで制限されます。 手順を丁寧にご確認下さい。 新しく設定された API では、まず Android Partner API のアクティベーションをリクエストし、 GCP で有効化します。

## 2. . 証明書の署名の要求を抽出して下さい {#2-extract-certificate-signing-requests}

製造では、全ての装置から、公開鍵を含むCSRを抽出します。 コマンドラインメソッドと工場ツールのメソッドを連携してサポートします。

### .2.1.(日) コマンドラインメソッド {#21-command-line-method}

グーグルのリファレンス`rkp_factory_extraction_tool`はSDKから構築されたファームウェアに統合されています。 出力を別のファイルに書き込む。 デバイスCSRを抽出する:

```text
adb shell  rkp_factory_extraction_tool --output_format build+csr > csrs.json
```

ソースは `system/security/provisioner/rkp_factory_extraction_tool.cpp` です。必要に応じてカスタマイズします。

#### コマンドラインフラグ {#command-line-flags}

工場抽出ツールは、これらのフラグを受け入れる:

| 旗 | 説明 |
| --- | --- |
| --test_mode | 実行するテストモード; アンダーリーリング IRemotelyProvisionedComponent は、エピヘムアルキーを生成します。 アップロードには、結果のペイロードは適していません。 |
| --self_test | 試験モードのCSRを取得し、同じロジックVTSを使用してチップセットを検証します。 |
| --output_format | csr(デフォルト): CBOR証明書要求構造。 build+csr: ビルド指紋とCBOR証明書のリクエストを含むJSON文字列、どのデバイスから来たCSRを追跡します。 |

#### 出口コード {#exit-codes}

抽出ツールは、これらの出口コードを使用します。

| 郵便番号 | 結果発表 |
| --- | --- |
| 0 | 成功 |
| 1 | 期待外れた実行エラー; stderr の説明。 |
| -1 | Invalid コマンド・ライン引数; stderr の説明。 |

### . 2.2. 工場ツール方法 {#22-factory-tool-method}

ディレクトリに次のコミットが含まれていることを確認してください。

`hardware/rockchip/keymaster4`：

```text
commit 2a1c90a031f02964c05a66ba8aa971da528782e8
Author: Wu Liangqing <wlq@rock-chips.com>
Date:   Fri May 19 01:26:20 2023 +0000

    add rockchip_rkp_factory_extraction_tool arm32 version.

    Signed-off-by: Wu Liangqing <wlq@rock-chips.com>
    Change-Id: Id511b1e9277eec1073c0ae523e3065826811d9cd
```

`device/rockchip/common`：

```text
commit 5b2b3c61d51e93cee1ce42e937ee1cace5b258fd
Author: Bian Jin chen <kenjc.bian@rock-chips.com>
Date:   Sat May 6 15:48:30 2023 +0800

    gms : Add rockchip_rkp_factory_service for factory MP.

    Signed-off-by: Bian Jin chen <kenjc.bian@rock-chips.com>
    Change-Id: I86f8a7a78dad7e62e78ebc6e938e9259178d1e04
```

1. デバイスシリアル番号を最初に書き、再起動します。 シリアル番号で最初の起動時に、`rockchip_rkp_factory_service`は、ベンダーのパーティションでデバイスのRKP CSRを生成します。 直接取得できません。

2. `RKTools\windows\KeyboxWriter-v1.55.7z`からKeyboxWriter-v1.55を開き、Googleキーを選択して書きます。

![rkp 5](/assets/localized/figures/en/7c63755cdfab75b11bd3.webp)

3. RKP CSR が保存される PC ディレクトリーをオープンし、選択します。

![rkp 5](/docs/rockchip-android-remote-key-provisioning/assets/unspecified-p005-figure-02.webp)

4. デバイスをローダーの書き込みモードにしてから、[スタート]をクリックします。

![RKP 6の特長](/assets/localized/figures/en/2d5e93bf177e61640859.webp)

下記のように、RKP CSR は構成されたフォルダに保存されます。

![RKP 6の特長](/assets/localized/figures/en/0a85456cd6642ac0c980.webp)

CSRファイル名の形式:

`serial-number-specific-time.json` (シリアル番号がタイムスタンプに続く)

重要:

1. シリアル番号を書く前にGoogleキーを書くと、RKP CSRが読み取れないためエラーが発生します。

![RKP 7の特長](/assets/localized/figures/en/ce5f34abc47bf28a85ba.webp)

2. シリアル番号を記述した後、通常再起動し、リブートローダーモードを繰り返し、キーボックスライターでRKP CSRを取得。

## 3. . 証明書の署名リクエストをアップロードする {#3-upload-certificate-signing-requests}

このページでは、GoogleのバックエンドにCSRをアップロードするセクションについて説明します。

1. 環境を準備します。 必要な依存関係をインストールします。

```text
pip3 install google-auth==2.13.0 requests==2.28
```

`device_info_uploader.py`をダウンロード.

2. 抽出した`csrs.json`ファイルを使用します。

3. アップロードコマンドで`COMPANY_ID`を検索:Androidパートナーの承認に署名し、ビルド>メタデータの下で会社のメタデータを検査します。 以下に例を示します。

![RKP 7の特長](/docs/rockchip-android-remote-key-provisioning/assets/unspecified-p007-figure-02.webp)

図2. パートナー承認における会社ID

4. デバイス情報をアップロードする。 `batchUpload` は、新規デバイスや`batchUpdate` で既存の登録を更新します。 3つの呼び出しオプションは、GCP ユーザアカウントを `device_info_uploader.py` でフォローします。 GCP サービスアカウントは、そのスクリプトで、または curl を使用して Android パートナー API 呼び出しを指示します。

### オプション1:GCPアカウントでdevice_info_uploader.py {#option-1-device_info_uploaderpy-with-a-gcp-account}

このオプションは、アップロードスクリプトを使用します。

1. この例のようにスクリプトを実行します。

```text
./device_info_uploader.py --credentials /secure/storage/cred.json --json-csr csrs.json --cache-token --company-id COMPANY_ID
```

`--credentials`認証は、ローカルにインストールされたJavaScript対応ブラウザが必要です。 SSHなどのリモート端末セッションでは、サービスアカウントを利用します。Google Cloudで作成し、JSONキーをダウンロードし、`--credentials-keyfile keyfile.json`で認証します。

`/secure/storage/cred.json`をクレデンシャルファイルパスに置き換えます。 `--cache-token`は、ローカルディスク上の認可トークンを保存します。 共有コンピューターなどのストレージが安全でない場合があります。

以下に`csrs.json`をフォーマットします。これは`rkp_factory_extraction_tool --output_format build+csr`のstdout形式です。

```text
{"build_fingerprint":"YOUR_FINGERPRINT","csr":"YOUR_CERTIFICATE_REQUEST"}
```

2. ログインURLを印刷するスクリプトを待ってください。

3. 新規ブラウザタブにURLをコピーして、Googleのサインインを開きます。 御社の企業アカウントを、`android-partner-api@company.com`形式で選択してください。

![rkp 8 の](/docs/rockchip-android-remote-key-provisioning/assets/unspecified-p008-figure-01.webp)

図3. 口座を選択

4. 選択 パートナーデバイス情報の表示および管理にテストアプリケーションへのアクセスを許可します。

![RKP 9の特長](/docs/rockchip-android-remote-key-provisioning/assets/unspecified-p009-figure-01.webp)

図4. Googleアカウントへのアクセスを許可する

### オプション2:GCPサービスアカウントでdevice_info_uploader.py {#option-2-device_info_uploaderpy-with-a-gcp-service-account}

`device_info_uploader.py` と `csrs.json` と、サービスアカウント認証からダウンロードした `my-project-0000000000-ffffffffffff.json` キーファイルを実行します。

```text
./device_info_uploader.py --credentials-keyfile /secure/storage/my-project-0000000000-ffffffffffff.json --json-csr csrs.json --company-id COMPANY_ID
```

### オプション3:curlを使用して直接AndroidパートナーAPI呼び出し {#option-3-direct-android-partner-api-call-using-curl}

たとえば、curl を使用して API を呼び出して、このソースのようにファイルをアップロードします。

```text
curl -s -X POST -H "Content-Type: application/json" -H "$(oauth2l header --json /secure/storage/cred.json androidPartner)" -H "X-GFE-SSL: yes" -d '{company_id: COMPANY_ID, device_payloads: [{certificate_payloads: [{certificate_signing_request: "CERTIFICATE_SIGNING_REQUEST"}]}]}' https://androidpartner.googleapis.com/v1/devices:batchUpload
```

`/secure/storage/cred.json`を資格情報パスに置き換え、`COMPANY_ID`はAndroidパートナー企業IDと`CERTIFICATE_SIGNING_REQUEST`を抽出ツールによって生成されたCBORエンコード証明書要求で置き換えます。

## 4. . 試験と検証 {#4-test-and-validation}

デバイス検証: ソースは、各サンプルデバイスを接続することを推奨します(テキストは、Xを指定せずに「各Xデバイス」と言います)外部ネットワークにXTS `AttestationRootHostTest`を実行します。 成功したテストは、有効なGoogleの認証証明書の正しい登録と受領を示しています。 デバイスがテストステーションに到達する前に、公開鍵をアップロードします。

抽出/アップロードの信頼性は100%でなければなりません:Googleにアップロードされた公開鍵なしで、デバイスは、認証キーを取得できません。 アップロード前に整合性を維持するために冗長で抽出されたデータを保存します。

データセキュリティ: ソースは、抽出されたデータをGoogleのバックエンドにのみアクセス可能なキーで暗号化し、暗号化されたコンテンツが公開鍵データであり、機密性の高いストレージを必要としないと述べています。 この言葉はあいまいです。編集警告を参照してください。 書き込みアクセスを制限するので、攻撃者は偽造デバイス公開鍵を工場データベースに差し込むことはできません。 アップロードを認証するために使用されるパートナーAPIの資格情報を制限し、保護します。

## 5. .. RKP API エラー {#5-rkp-api-errors}

下記のCSRアップロードエラーにより、RKPテストの診断に役立ちます。

### 特定のエラー {#specific-errors}

#### 会社のIDでユーザー権限が拒否されました {#user-permission-denied-for-company-id}

ユーザーが指定した会社にアップロードする許可がない場合、占領者。 メッセージ:このCSRはアップロードされなかった。`{USER}`は、`{COMPANY_ID}`のデバイス情報をアップロードできない。 問題のファイルやTAMへの連絡は、アクセスのために行います。

コード 7 (権限拒否), HTTP 403 禁止.

#### すでに存在するキー {#key-already-exists}

公開鍵がアップロードされたCSRをアップロードしても失敗しました。 「このCSRはアップロードされていませんでした。 既に存在するデバイス公開鍵。 既存のキーのデータを変更するために、BatUpdate を呼び出すようにしてください。コード 6 (すでに存在)、HTTP 400 Bad Request です。 update API を使用して、キーに関連付けられているデバイス情報を変更します。

#### キーが存在しません {#key-does-not-exist}

存在しないキーをアップデート: CSR がアップロードされていない、デバイス公開鍵が見つかりません。まず、BacheUpload を呼び出すことができます。 コード 5 (未発見), HTTP 400.

#### CSR版の欠損 {#missing-csr-version}

版のないCSRが失敗しない: アップロードされていないCSR; バージョンが欠落している; 正しいフィールドが存在していることを確認してください。 コード3(無効引数)、HTTP 400。 製造元の検証が行われるかどうかをバージョンで判断します。

#### 製造業者が見つかりませんでした {#manufacturer-not-found}

製造メーカーは抽出できません。 CSR版1は、警告で正常にアップロードされます。メーカー情報はVSR12のオプションですが、VSR13から要求されます。将来のチップセットでそれを構成するための工場ツールを用意してください。 これはHTTP 200の成功です。 CSR版2以降は、VSR13 のメーカー情報、コード3、HTTP 400 からメーカー情報が必要です。

#### 製造業者の許可は拒否しました {#manufacturer-permission-denied}

ユーザーは、このメーカーの許可を欠きます。 CSR版1は、`{MANUFACTURER}`の許可なしに、VSR12のCSRアップロードが引き続き受け付けています。VSR13+の正しい許可を得ます。 HTTP 200 の成功。 CSR版2以降はアップロードされていません。`{MANUFACTURER}`の許可は拒否され、Androidパートナー承認のメーカーのレポートを登録してアップロードします。 コード 7, HTTP 403. 新規または未登録のメーカーに最初にアップロードする場合は、その情報をポータルに含めたレポートを提出してください。

#### 同一リクエストの重複キー {#duplicate-key-in-the-same-request}

一度生成するよりも同じキーをアップロード:リクエストに見つかったデバイス公開鍵を複製; 既にアップロードされたキー。 コード 3、HTTP 400。

#### CSRの最大数 {#maximum-csr-count}

生成物につき5000以上のCSRリクエストをアップロード:最大カウントに達し、DevicePayloadごとの5000以上のCSRをアップロードしないでください。 コード 3、HTTP 400。

#### CSRを宣言できない {#cannot-deserialize-csr}

無効なCSR:アップロードされていない;登録時に証明書署名の要求を優先することはできません。破損していないことを確認してください。 コード 3、HTTP 400。

### 一般的なエラー {#general-errors}

**締切が過ぎる:** 余りに多くのキーは期限を期限切れに引き起こします。 メッセージ:期限を超えた場合、要求ごとに少数のCSRに再試行、永続的な場合はGoogle TAMに連絡してください。 コード4、HTTP 504ゲートウェイタイムアウト。

**内部エラー:** ソースは、このGoogleエンジニアリング調査を必要とする未修正のエラーを呼び出します。 メッセージ:内部エラー。 コード 13.

**未認証:** ユーザ認証が欠落している; パートナーAPIの設定を参照してください。 メッセージ:未確認。 コード 16, HTTP 401.

**排出される資源:** たとえば、ユーザクォータが到達したか、ファイルシステム領域が排出される。 後退します。 コード 8 (RESOURCE_EXHAUSTED), HTTP 429 Too 多くのリクエスト.

**サービスが利用できなくなった場合:** は、過渡する可能性があります。 バックオフに再試行してください。 メッセージ: サービスの利用できなくなった。 コード14(有効)、HTTP 503。

**中立:**

操作は、通常、失敗したシーケンサチェックや退屈なトランザクションなどの通貨による中止となりました。 メッセージ:中絶された。 コード 10 (ABORTED), HTTP 409 のコンプリート.

#### Google Cloud Platformサービスが無効に {#google-cloud-platform-service-disabled}

パートナードメインアカウントでGCPプロジェクトを作成すると、「管理者に連絡してG Suite Adminコンソールでサービスを有効にしてください」が生成できます。 ソースは、プロジェクト作成のためのパートナードメインアカウントを偽造します。 企業アカウントを使用してください。 Googleワークスペースのユーザーは、アカウントのGCPを有効にするために、IT管理者に依頼する必要があります。

## 6. .. RKP はよく質問をしました {#6-rkp-frequently-asked-questions}

### デバイス情報アップロード/更新 {#device-information-uploadupdate}

・・・ なぜHTTP 500「内部エラー」を受け取るのですか?** 一部のTEE実装では、要求の誤りをフォーマットし、バックエンドのペイパルの転送を防ぎ、HTTP 500を引き起こします。 問題のリトライと報告

2 . 同じデバイスが異なるCSRを生成する理由 公開鍵は変更されますか?** Android 13 以降では、HAL はパブリックキーのデータを含む CSR の一部を暗号化します。 ランダムネスは、各V1/V2 HAL CSRの暗号文を異なるものにします。 プレーンテキストキーは同一のままである必要があります。 ソースは、CSR検証が要求を復号化できるGoogleバックエンドチームが必要だと述べています。

3。 プレーンテキストデバイスキーを表示するにはどうすればよいですか?** Android 13 以降では、デバイスキーデータは HAL 内で暗号化されます。 ソースはGoogleのバックエンドのみが、Googleのスタッフも直接アクセスできるわけではありませんので、Android 13.で閲覧することはできません。 Android 14 以降、このデータの HAL 暗号化は不要で、アーキテクチャとテストを簡素化します。 つまり、CSRの公開鍵データではなく、秘密鍵をエクスポートする権限を指す。

4 . 製造していないモデル名は使えますか?** デバイス情報におけるモデルやメーカーは、Android Partnerの承認で会社の登録に一致しなければなりません。

### CSRのアップロード {#uploading-csrs}

・・・ 破損したCSRはエラーを生成しますか?** はい。 ドキュメントエラーが返されるAPIは、バックエンドがCSRの暗号化操作を検証します。

2 . 誤ったCSRをキャンセル・変更できますか?**

あり。 `device_info_uploader`は、最新の情報を使用してデバイスを自動的に更新します。そのため、デバイスを更新するために再実行します。

3。 重複したCSRアップロードで何が起こるか?** 通常のアップロードAPIコールは、既にインストール済みのエラーを返します。 更新コールは、メーカーやモデルなどの関連メタデータを変更します。

4 . 積み込み制限はありますか?** API 呼び出しあたりのほとんどの 5,000 の CSR で。 アップロード機は、入力を2,000グループに自動的にバッチ処理します。 例えば、100,000 CSR が、2,000 の API バッチ 50 になる。

5 . アップロードとデバイスの利用期間はどのくらいですか?** ソースは遅延がないと述べています。 RKPは、CSRがGoogleのバックエンドに到達するとすぐに動作します。 これは、測定されたサービス保証ではなく、ソースステートメントです。

6 . Googleのバックエンドに登録されたCSRを調べることはできますか?** ガイドの日付で、Googleはこの機能を検討していました。 アップデートは、非依存のデバイスエラーを明らかにすることができますが、パージを変更します。 同じCSR、または同じデバイスから新しいCSRを`device_info_uploader.py --no-update`とアップロードする。

```text
./device_info_uploader.py --credentials /secure/storage/cred.json --json-csr csrs.json --cache-token --company-id COMPANY_ID --no-update
```

以下のような応答が返されます。

```text
"status": {
        "code": 6,
        "message": "This CSR was not uploaded. Device public key already exists. Please call BatchUpdate to modify an existing key's data."
      }
```

既に、本装置CSRがアップロードされていることを示します。

### 試験・試験 {#testing}

・・・ 試作機器でRKPをテストするにはどうすればよいですか?** 生産装置は、Googleが証明書の要求に署名するために使用される実際の認証証明書を取得します。 初期の試作機器は、製造装置として登録してはならない。 `is_test`を`true`に設定します。この恒久的にデバイスキーをテストデバイスとして登録し、その情報を更新することで生産に変えることはできません。 デバイスをテストすると、テストルートにチェーンする証明書が届きます。 製造証明書が必要な場合は、GTS などで、初期に装置を登録する場合があります。 `--is-test`をアップロード機に渡して、テストデバイスをマークします。

**認証が必要なソース:**「テストデバイスとして有効な安全なブートを備えたマークデバイス、製造装置として無効に安全なブートを持つデバイス」。これは、生産の信頼性要件に矛盾しているようです。 未解決のドラフトソースステートメントとして保持されます。安全なブートを無効にしたり、生産のために無担保デバイスを登録したりするための指示ではありません。 許可されたプラットフォーム所有者が登録不能になる前に、正しいポリシーを確認します。

2 . ユーザデバッグは、プロダクションとは異なるテストですか?** 未登録のデバイスがuserdebugを実行したり、engを実行したり、フィードテスト証明書をアップロードせずにプロビジョニングしたりします。 製造の認証のために信頼されなければならないが、テストに適したテストルートへのこれらのチェーン。 ソースは、登録されたデバイスがビルドタイプに関係なく常に生産証明書を受け取ると述べています。これは、それを取り除くようにではなく、以前の永久的なテスト登録区別と一緒に読む必要があります。

3。 出荷要件の対象外で、機器のCSRをアップロードできますか?** はい。 ソースによる内部または第三者のテストのアップロードは許可されています。

4 . AttestationRootHostTest はトレースを離れますか?** はい、しかしユーザーデータを消去すると、このテストで残っているすべてのものを削除します。 消去は、ユーザーデータを破壊します。 最初にバックアップします。

5 . 最低限の要件は何ですか? GTS の手順で記載されている SIM は必須ですか?** ソースは、Google のバックエンドと既にアップロードされたデバイスキーに達するネットワーク接続のみをリストします。SIM を最低限の要件としてリストしません。

6 . Android 12からAndroid 13にデバイスをアップグレードすると、RKP GTSの故障が発生しますか?** ソースは言うまでもありません:要件ターゲットデバイスはAndroid 13.で起動しました 厳密には、以下の擬似コードとして記述されている。

```text
bool is_rkp_supported() {  # not supported on CN-GMS devices  if
has_feature("cn.google.services") AND has_package("com.google.android.gms"):
return false  # supported on T+ with VSR S+  if ro.product.first_api_level >= 33
AND ro.vendor.api_level >= 31:    return true  # otherwise unsupported  return
false}
```

7 . なぜtestFallbackかAtestationRootHostTest.testFallbackKeyは失敗しますか。**これらのテストでは、リモートキーが利用できなくなったときにKeymintが工場で提案されたキーに落ちることができるかどうかを確認します。 ローカルの認証キーがなければ、キーストアはそれをテストするバックアップキーがないため、認証された署名キーを作成できません。 失敗が期待される;ローカルの試行キーが存在し、それから再試行を保障して下さい。

8 . RKP GTSテストが失敗する理由は?**

一般的な原因は、システムイメージからRemoteProvisioner APKの省略です。 ソースは、一般的な AOSP イメージには含まれていません。 RKP は CDD の要件ではなく GMS であるため、GMS デバイスに明示的に含まれている必要があります。 `AttestationRootTest.testRemoteProvisionerInstalled`は取付けを点検します。 不在の場合、システムイメージに含めます。

.9. com.android.remoteprovisioner.RemoteProvisioningException:HTTPエラーステータスが発生したのは、444 ですか?**

このソースの RemoteProvisioningException で定義されているように、444 は、デバイスが Google のバックエンドに登録されていないことを意味します。

## ソース参照リンク(パートナーアクセスが必要な場合があります) {#source-reference-links-partner-access-may-be-required}

- [Googleクラウド認証](https://cloud.google.com/docs/authentication/?hl=zh-cn)

- [AndroidパートナーAPI](https://docs.partner.android.com/gms/building/integrating/att-keys/Setting-Up-Partner-API?hl=zh-cn)

- [GCPサービスアカウント](https://docs.partner.android.com/gms/building/integrating/att-keys/rkp?hl=zh-cn#create-service-account)

- [device_info_uploader.py](https://docs.partner.android.com/static/common/device_info_uploader.py?hl=zh-cn)

- [batchUpload](https://developers.google.com/android-partner/reference/rest/v1/devices/batchUpload?hl=zh-cn)

- [batchUpdate](https://developers.google.com/android-partner/reference/rest/v1/devices/batchUpdate?hl=zh-cn)

- [RemoteProvisioningException.java](https://cs.android.com/android/platform/superproject/+/master:packages/apps/RemoteProvisioner/src/com/android/remoteprovisioner/RemoteProvisioningException.java;l=43;drc=b45a2ea782074944f79fc388df20b06e01f265f7?hl=zh-cn)

[Rockchip](https://www.rock-chips.com/)・[アンドロイド](https://source.android.com/)・[ArmSoM](https://docs.armsom.org/)

{% endraw %}
