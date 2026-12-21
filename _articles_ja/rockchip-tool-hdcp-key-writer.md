---
title: HDCPキーライター:パッケージ認証キーとデバイスプロビジョニング
description: HDCPキーライタープログラムがRockchipの.skf形式で用意されたキー素材を認定しました。 ツールをダウンロードすることは、HDCP認証情報やライセンスを提供していません。
excerpt: HDCPキーライタープログラムがRockchipの.skf形式で用意されたキー素材を認定しました。 ツールをダウンロードすることは、HDCP認証情報やライセンスを提供していません。
translation_key: rockchip-tool-hdcp-key-writer
slug: rockchip-tool-hdcp-key-writer
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- HDCPキーライター
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![HDCPキーライター](/assets/rockchip-tools/flows/hdcp-key-writer-en.svg)

## HDCPキーライターV1.0.1:構成とパッケージ {#hdcp-key-writer-v101-configuration-and-packaging}

ツールの規定は、特別にパッケージされた`.skf`ファイルからHDCPキーをライセンスしました。 マニュアルV1.0.1はパッケージ1.0.5と異なる。 このセクションでは、HdcpKeyPack の例と KeyConvertor のイラストがすべて保存されます。 ファイル名と例のログは、実際のキーではなく表示されます。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/e1ef88b767b1/p02-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/e1ef88b767b1/p02-f01.webp" alt="HDCPキーライターメインウィンドウとログを書きます" width="894" height="569" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図1:HDCPキーライターメインウィンドウとログを書きます</strong></figcaption>
</figure>

### 1. . 一般およびHDCPの設定 {#1-general-and-hdcp-settings}

| 設定 | 意味 |
|---|---|
| 書き込み後に再起動（写后重启 / Reboot） | 書き直した後に再起動するかどうか |
| 強制書き込み（强制写入 / Force write） | 通常、事前に規定するチェックと書き込みデバイスをスキップします。 マニュアルでは、HDCP の読み込みバックが削除されたため、このオプションが必要です。 こちらのバージョンはバージョンのみです。 |
| 1 回だけ書き込み（单次写入 / Single write） | 有効: 各回に書き込みを押下します。 無効: デバイスを差し込むと、自動的に書き込みが開始されます |
| 設定をロック（锁定配置 / Lock configuration） | メインウィンドウでプログラミングアイテムを有効にすることを防ぎます |
| ADB 対応（支持 ADB / ADB support） | プログラミングの前に `adb reboot loader` を実行します |
| 互換モード 1 / 2 | 脚本プラットフォームモード; 失敗時にソースは、それらのいずれかを試してみることを示唆しています |
| RK3588 | コントローラーとキーの暗号化が異なるため、RK3588選択を明示 |
| HDCP / AES | 各HDCP項目を別々に有効化します。 RK3588 では、AES の輸送暗号化はキーごとに独立して有効になります |

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/e1ef88b767b1/p02-f02.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/e1ef88b767b1/p02-f02.webp" alt="一般的な設定とHDCP書き込みオプション" width="894" height="566" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図2:一般的な設定とHDCP書き込みオプション</strong></figcaption>
</figure>

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/e1ef88b767b1/p03-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/e1ef88b767b1/p03-f01.webp" alt="AES 転送暗号化を有効にして HDCP キーを転送" width="849" height="364" style="width:100%;max-width:849px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図3: AES 転送暗号化を有効にして HDCP キーを転送</strong></figcaption>
</figure>

### 2. . HdcpKeyPackの特長 {#2-hdcpkeypack}

同行する抽出スクリプトは、ファイルごとに1つのHDCP2.3キーを生成します。 ソース例には、それぞれ1000バイトの10ファイルがあります。 `hdcpkeys`に置き、スカーフにパックします。 `--pack`パッケージ、`--in`は出力ファイルの入力ディレクトリと`--out`を選択します。 既存の出力は上書きされ、生産のバッチを最初に保持します。

```text
HdcpKeyPack.exe --pack --in .\hdcpkeys --out .\hdcp.skf
```

```text
Current dir is D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\
output filename is .\hdcp.skf
dest file exist, will be overwrite
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_0737C22DEC.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_32DC5BF80C.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_4D64BA99B4.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_55EEC3E501.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_62CCAA07DB.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_9D3355F824.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_AA113C1AFE.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_B29B45664B.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_CD23A407F3.bin size is 1000
file D:\rktools\002-windows\003-hdcp\RKDevInfoTool\bin\.\hdcpkeys\fw_hdcp_receivers_F8C83DD213.bin size is 1000
10 file packed to .\hdcp.skf[CRC: 0xC75F3091]
```

### 3. . キーコンバーター {#3-keyconvertor}

最後のソースページでは、KeyConvertorファイルの選択と変換の設定を、完全な注釈付きスクリーンショットで説明しています。別のコマンドラインオプションなしで。 元の図は以下です。 ライセンスされた入力フォーマットに合った変換を選択します。HDCPバージョン、受信機/送信ロール、チップオプションは混入しません。

KeyConvertor の数値は元のものを選択します。 `.bin` 、出力ファイルごとの抽出の範囲そしてキーを置き、そしてエキスをかちりと鳴らして下さい。 その例は、ファイルごとに3つのキーを分割します `1-3`, `4-6`, `7-9` とりあえず `10-10` , それぞれの結果のビンをスケフに変換して、 `separate_key` ディレクトリ。 これらは、生産のクォータではなく、例です。

<figure style="margin:1.6rem 0">
<a href="/assets/rockchip-tools/manuals/e1ef88b767b1/p05-f01.webp" target="_blank" rel="noopener" aria-label="View full-size image"><img src="/assets/rockchip-tools/manuals/e1ef88b767b1/p05-f01.webp" alt="KeyConvertor抽出、グループ化および変換結果" width="894" height="693" style="width:100%;max-width:894px;height:auto;margin:0 auto"></a>
<figcaption style="margin-top:.6rem;font-size:.9em;line-height:1.55"><strong>図4: KeyConvertor抽出、グループ化および変換結果</strong></figcaption>
</figure>

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/hdcp-key-writer)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| ウィンドウズ/ 1.0.5 | `Rockchip_HdcpKey_Writer_V1.0.5-clean.zip` | `39291cd73a8b979de8e70c0109cffecd40f72e26788951a72296449de67c6e3b` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- Rockchip_User_Guide_HDCP_Key_Flash.pdf

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [RKDevInfoWriteTool:管理されたシリアル番号とMACのプロビジョニング](/ja/articles/rockchip-tool-devinfo-write/)
- [RK3588 HDCP 開発者ガイド: キー、ファームウェア、HDMI/DP 構成およびトラブルシューティング](/ja/articles/046-rockchip-rk3588-hdcp/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
