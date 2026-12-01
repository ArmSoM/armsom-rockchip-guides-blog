---
title: SDDiskTool 1.78:SDのブート、改善およびPCBA媒体を区別して下さい
description: SDDiskToolは、Rockchipリムーバブルメディアをさまざまな目的のために作成します。 そのインターフェイスは改善のファームウェア、PCBAテストおよびSDのブートを提供します。
excerpt: SDDiskToolは、Rockchipリムーバブルメディアをさまざまな目的のために作成します。 そのインターフェイスは改善のファームウェア、PCBAテストおよびSDのブートを提供します。
translation_key: rockchip-tool-sd-disk-tool
slug: rockchip-tool-sd-disk-tool
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- SDディスクツール
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![SDディスクツール](/assets/rockchip-tools/flows/sd-disk-tool-en.svg)

SDDiskToolは、Rockchipリムーバブルメディアをさまざまな目的のために作成します。 そのインターフェイスは改善のファームウェア、PCBAテストおよびSDのブートを提供します。 これらは、任意のLinuxディストリビューションディスクイメージを書くことは等しくありません。

## 意図した結果を選択します。 {#select-the-intended-result}

SD Boot は、サポートされているイメージを起動するために使用されるメディアを用意します。 アップグレードメディアは、ボードのストレージを記述するファームウェア更新パスを実行できます。 PCBAメディアは、テストワークフローに所属しています。 準備されたカードを差し込む前に、ターゲットのブートローダが何をするかを確認します。 カードを作成してボードを更新する別のステージです。

## 準備のシーケンス {#preparation-sequence}

1. コンテンツが消去できる取り外し可能なカードを使用してください。 ドライブレターだけでなく、容量とデバイスアイデンティティでそれを識別します。
2. ツールでは、インターフェイスラベルが記述するので、取り外し可能なディスク、機能モードおよび一致のファームウェアを選択します。
3. 必要なSDKファイルを供給します。 パッケージは、`SDBoot.bin`と`sd_boot_config.config`を欠落させるための明示的なエラーを報告します。
4. 新規作成前のターゲットを見直し、選択したディスク上のデータが失われるソースの確認状態です。
5. 成功後、安全に注射し、ボードの文書化された起動優先順位と電源オンシーケンスに従う。

## トラブルシューティングと復元 {#troubleshooting-and-restore}

取り外し可能なディスクなし、ボリュームをロック/解除することができない、欠落したファームウェアとフォーマット障害は別々の段階です。 ボリュームを保持し、再試行する前に選択したデバイスを確認したアプリケーションを閉じます。 復元はカードに破壊されます。それは、ボードの以前のデータの回復ではありません。

## バージョンと受諾 {#version-and-acceptance}

1.78 ノートは、バックアップ GPT を書くときにアドレスアクセスエラーを修正します。 イヤーリーノートアドレスは、パーティションと大きなファームウェアの処理を成長させます。 それらの修正から普遍的な互換性を妨げないでください。 意図した起動/更新結果を確認し、既知の回復方法を保存します。 正常に作成されたカードは、提供されたファームウェアが特定のArmSoMボードにマッチしていることを証明しません。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/sd-disk-tool)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| ウィンドウズ/ 1.78 | `SDDiskTool_v1.78.zip` | `4b4a8349c102b2b791ce2ae6f179c94aa81962e788df7232b603e9bb76549d08` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- SDDiskTool_v1.78.zip: English.ini と revision.txt; RockchipSDカードブートガイド

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [RockchipSDカードブート:アップグレード、ブート、修理、BCBガイド](/ja/articles/087-rockchip-sd-card-boot/)
- [RKDevToolのダウンロードとワークフロー:ローダー、パーティション、update.img](/ja/articles/rockchip-tool-rkdevtool/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
