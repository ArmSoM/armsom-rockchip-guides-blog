---
title: Linux_Diff_Firmware:Rockchipの差動OTAパッケージをビルドする
description: 差分更新は、特定の古いファームウェアから特定の新しいファームウェアに変更を記述します。
excerpt: 差分更新は、特定の古いファームウェアから特定の新しいファームウェアに変更を記述します。
translation_key: rockchip-tool-diff-firmware
slug: rockchip-tool-diff-firmware
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- Linux_Diff_Firmware
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![Linux_Diff_Firmware](/assets/rockchip-tools/flows/diff-firmware-en.svg)

差分更新は、特定の古いファームウェアから特定の新しいファームウェアに変更を記述します。 転送したペイロードを削減できますが、実際の画像に依存します。固定された減速比は約束されません。

## ベースラインの確立 {#establish-the-baseline}

`old.img`と`new.img`の不変なコピーとハッシュキーを保持します。 デプロイされたデバイスは、想定される古いベースラインを実行しなければなりません。 同じ製品、ストレージのレイアウト、およびサポートされた更新メカニズムを確認します。小さなデルタは、関連のないファームウェアを互換性にしません。

## ホストの前提条件と呼び出し {#host-prerequisites-and-invocation}

付属のスクリプトは、`bsdiff`、`rkImageMaker`、`afptool`、`md5sum`をチェックします。 Squashf と ext4 を検出し、独自のディレクトリの下に一時 OLD/NEW/DIFF ディレクトリを作成します。 未梱包画像と生成されたデータの両方に十分な空きスペースを持つコピーを作業します。

```text
./mk-diff-ota.sh old.img new.img diff.img
```

引数の順序は、新しい、出力される古いです。 ターゲットSDKに対するスクリプトのチップマッピングを確認します。 A/B のサポートは TODO のマークです。 パーティション名が存在するため、パッケージはモダン A/B の展開をサポートしていると仮定しないでください。

## 受諾のプロシージャ {#acceptance-procedure}

まずは、テストボード上で、完全な画像が独立して起動していることを確認します。 それから厳密な古いベースラインからデルタをテストし、最終的なシステム版、ファイルおよび精巧なサービスを確認して下さい。 製品のサポートされている回復設計に従って、正しくないベースラインと中断された更新をテストします。 完全な回復イメージを利用できる保って下さい。

## トラブルシューティング {#troubleshooting}

未サポートのファイルシステムでは、ファイルの名前を変更しない、サポートされているパッケージパスが必要です。 不当なユーティリティは、マッチングホストの依存関係をインストールする必要があります。 ベースラインの不一致は解放プロセスの訂正を必要とします。 ログを保存し、ステータスを終了します。デバイス検証の前に生成されたデルタを巧妙なフィールドアップグレードとしてラベル付けしません。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/diff-firmware)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Linux/ディレクトリスナップショット | `linux-diff-firmware-directory-snapshot.zip` | `e13711865267ea4ee1f71c048d356bc5dff2de0f24e3d1b71dcd4cfb159b45b9` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- Linux_Diff_Firmware/mk-diff-ota.shおよび束ねられた包装のユーティリティ

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [afptool と rkImageMaker: Rockchip update.img を理解してパッケージ化](/ja/articles/rockchip-tool-firmware-pack-tools/)
- [Rockchip生産用ファームウェアの書き込み:USB、SD、プログラマー、トラブルシューティング](/ja/articles/147-rockchip-firmware-production/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
