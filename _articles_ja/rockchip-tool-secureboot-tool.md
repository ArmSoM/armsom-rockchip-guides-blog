---
title: SecureBootTool 1.85:歴史あるRockchipセキュアブートワークフローを理解します
description: SecureBootToolは、歴史あるRockchipセキュリティツールチェーンに属しています。 バンドルされたアプリケーションノートは、eFuseのプロビジョニング、ファームウェアのアップグレードとテストをカバーします。
excerpt: SecureBootToolは、歴史あるRockchipセキュリティツールチェーンに属しています。 バンドルされたアプリケーションノートは、eFuseのプロビジョニング、ファームウェアのアップグレードとテストをカバーします。
translation_key: rockchip-tool-secureboot-tool
slug: rockchip-tool-secureboot-tool
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- SecureBootTool のセキュリティ
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![SecureBootTool のセキュリティ](/assets/rockchip-tools/flows/secureboot-tool-en.svg)

## 歴史の安全なブートの塗布のノートV1.2 {#historical-secure-boot-application-note-v12}

この2016マニュアルでは、RK3126、RK3128、RK3228、RK3288、RK3368をリストしています。 それは一般的なRK35xxの設定ではありません。 特長は、セキュアブートROM、SHA256 / SHA160、RSA2048 / RSA1024、RSAパブリックキーとセキュアブートRockusbアップグレードのOTP検証を含みます。 最小バージョン:Miniloader 2.19、U-Boot 2.17、EfuseTool 1.35、SecureBootTool 1.75、RKBatchTool 1.8。

### 1. . 信頼チェーンと署名構成 {#1-trust-chain-and-signing-configuration}

ROM、ブート画像、および後段の検証を下図に示します。 Windowsツールでは、チップを選択し、3188の前のチップで他のチップを使用して、eFuseレベルまたはソフトウェアモードを選択します。 ソースは、他の古いチップを除く、eFuseレベルのサポートのための3128、3288、3228および3368をリストします。 UIは単語の暗号化を使用しています。 ファームウェアの機密性で署名検証を混同しないでください。

3188 以降は loaderex=false と 1024-bit キーを使用します。 3128/3288/3228/3368 は、上記最小 loader/U-Boot のバージョンで以下を使用します。 鍵は1024か2048だけ受け入れます。

```ini
[Options]
Loaderex=true
Key=2048
```

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p05-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p05-f01.webp" alt="ブート画像の署名と検証フロー" width="1248" height="815" style="width:100%;max-width:1248px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図1: ブートイメージ署名と検証フロー</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p06-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p06-f01.webp" alt="SecureBootToolメインウィンドウ" width="900" height="600" style="width:100%;max-width:900px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図2: SecureBootToolメインウィンドウ</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p07-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p07-f01.webp" alt="ターゲットチップを選択" width="256" height="71" style="width:100%;max-width:256px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図3: ターゲットチップを選択</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p07-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p07-f02.webp" alt="eFuseまたはソフトウェアモードを選択" width="216" height="84" style="width:100%;max-width:216px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図4: eFuseまたはソフトウェアモードを選択します</strong></figcaption>
</figure>

### 2. . RSAキーの生成、保存、読み込み {#2-generate-save-and-load-rsa-keys}

ソースは、製品設計ごとに1つのキーペアを要求し、後でファームウェアを再使用し、別々にバックアップします。 生成、確認、保存、それからその場所からそれをロードします。 OpenSSL `.pem` RSA2048キーがサポートされています。 鍵を失うことは、将来の署名されたアップグレードと回復を防ぐことができます。 スクリーンショットは、生産鍵管理システムではなくワークフローを実証します。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p09-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p09-f01.webp" alt="生成されたキーペアの保存を確認します" width="897" height="594" style="width:100%;max-width:897px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図5: 生成されたキーペアの保存の確認</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p10-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p10-f01.webp" alt="鍵の保存ディレクトリを選択します。" width="906" height="596" style="width:100%;max-width:906px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図6: キーストレージディレクトリを選択します</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p11-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p11-f01.webp" alt="保存された秘密鍵ファイルをロードする" width="969" height="775" style="width:100%;max-width:969px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図7:保存されたプライベートキーファイルをロードする</strong></figcaption>
</figure>

### 3. . ファームウェアの準備と署名 {#3-prepare-and-sign-firmware}

boot.imgとrecovery.imgの両方にはカーネルが含まれている必要があります。 ソースターミナルスクリーンショットは、RK3288 Android 4.4の次のことを実証します。 NANDファームウェアにはミニローダーとuboot.imgも必要です。 保存したRSAキーをロードし、ファームウェアを選択し、成功結果を保持します。 オリジナルの繰り返しセクション番号3.5; ワークフローはここに注文されます。

```text
./mkimage.sh ota
TARGET_PRODUCT=rk3288
TARGET_HARDWARE=rk30board
system filesystem is ext4
make ota images...
create boot.img with kernel... done.
create recovery.img with kernel... done.
create misc.img.... done.
```

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p12-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p12-f01.webp" alt="カーネルを含むブートとリカバリ画像の構築" width="728" height="161" style="width:100%;max-width:728px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図8: カーネルを含むブートとリカバリ画像のビルド</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p07-f03.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p07-f03.webp" alt="サイン用ファームウェアで署名を開始" width="222" height="60" style="width:100%;max-width:222px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図9: サイン用ファームウェアで署名を開始</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p13-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p13-f01.webp" alt="ファームウェアを選択してサインインします" width="963" height="784" style="width:100%;max-width:963px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図10: ファームウェアを選択して署名する</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p14-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p14-f01.webp" alt="成功のプロンプトに署名するファームウェア" width="888" height="594" style="width:100%;max-width:888px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図11: 成功プロンプトに署名するファームウェア</strong></figcaption>
</figure>

### 4. . eFuseプログラミング {#4-efuse-programming}

eFuse ツールを開き、署名済みの生産ファームウェアを選択し、[スタート] を押します。 空白のデバイスは、`maskromrockusb` で USB を上回る電力を供給し、自動プログラミングをトリガーします。複数のデバイスがサポートされています。 RK312XはeFuseの別の力が付いている据え付け品を、RK3288 PCBA提供しますソフトウェア制御された力を必要とします。 バッチの前に、プログラム1つの装置は、署名されたファームウェアをアップグレードし、すべての機能を確認します。 eFuseは、通常のボードでカジュアルに試用する手順ではなく、不可逆なプロビジョニングです。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p15-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p15-f01.webp" alt="eFuse ツールを開きます" width="1224" height="744" style="width:100%;max-width:1224px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図12: eFuse ツールを開きます</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p16-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p16-f01.webp" alt="署名された生産のファームウェアを選択します。" width="1206" height="792" style="width:100%;max-width:1206px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図13:署名された生産ファームウェアを選択</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p17-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p17-f01.webp" alt="ツールを起動し、デバイスを待ちます" width="1303" height="789" style="width:100%;max-width:1303px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図14: ツールを起動し、デバイスを待ちます</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p18-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p18-f01.webp" alt="eFuseプログラミング結果の見解" width="868" height="657" style="width:100%;max-width:868px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図15:eFuseプログラミング結果の調べ</strong></figcaption>
</figure>

### 5. .. アップグレードと検証 {#5-upgrade-and-verify}

マッチング生産ツールで、署名されたファームウェアをアップグレードします。 セキュアブートがeFuseプログラミングなしで有効化されていないソース状態。 その負のテストは、符号なしのファームウェアを記述します: ブートは失敗し、`maskromrockusb`に残り、Loaderのアップグレード後にツールエラーを報告する必要があります。 元のスクリーンショットは従います。ArmSoM測定ではありません。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p20-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p20-f01.webp" alt="バッチツールで署名されたファームウェアをロードする" width="868" height="682" style="width:100%;max-width:868px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図16: バッチツールで署名されたファームウェアをロードする</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p21-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p21-f01.webp" alt="署名されたファームウェアのアップグレードを成功させる" width="868" height="683" style="width:100%;max-width:868px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図17: 署名されたファームウェアのアップグレードが成功</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/094883c784c1/p22-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/094883c784c1/p22-f01.webp" alt="署名されていないファームウェアによる否定的な検証" width="868" height="682" style="width:100%;max-width:868px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図18: 署名されていないファームウェアによる否定的な検証</strong></figcaption>
</figure>

### 6. .. 一般的なエラー {#6-common-errors}

eFuse プログラミングエラーは、既にプロビジョニングされているかどうかを確認します。 繰り返し書き込みでトラブルシューティングを行いません。キー、ファームウェアバージョン、ターゲットチップ、運用レコードを保持し、マッチングチップのドキュメントを参照してください。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/secureboot-tool)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| ホストが確認/ 1.85 | `SecureBootTool_v1.85_foruser.zip` | `d241ccc7503a3202c68a036f51cdd7f5d2db2a7594eb749ec19e2ffb2c67681a` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- Rockchipセキュアブートアプリケーション Note_v1.2_20160202.pdf

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [Rockchipセキュアブートアプリケーションガイド:署名、eFuse、OTP、検証](/ja/articles/105-rockchip-secure-boot/)
- [RockchipLinuxセキュアブート開発者ガイド](/ja/articles/203-rockchip-linux-secure-boot/)
- [rk_sign_tool と sign_tool: 署名済みのRockchipファームウェアの準備と検証](/ja/articles/rockchip-tool-rk-sign-tool/)
- [EfuseTool 1.42: トレーサブルセキュアブートプロビジョニングステーションを用意](/ja/articles/rockchip-tool-efuse-tool/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
