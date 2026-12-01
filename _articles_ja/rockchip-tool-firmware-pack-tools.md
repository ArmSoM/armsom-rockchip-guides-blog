---
title: 'afptool と rkImageMaker: Rockchip update.img を理解し、パッケージ化'
description: lockdev パッケージングディレクトリは、パッケージファイルでリストされているファイルのパッケージを afptool と組み合わせて、rkImageMaker は、ローダーとチップ情報でペイロードする機能を組み合わせています。
excerpt: lockdev パッケージングディレクトリは、パッケージファイルでリストされているファイルのパッケージを afptool と組み合わせて、rkImageMaker は、ローダーとチップ情報でペイロードする機能を組み合わせています。
translation_key: rockchip-tool-firmware-pack-tools
slug: rockchip-tool-firmware-pack-tools
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- dfptool、rkImageMakerおよびロックデベロッパ
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![dfptool、rkImageMakerおよびロックデベロッパ](/assets/rockchip-tools/flows/firmware-pack-tools-en.svg)

Rockdev パッケージングディレクトリは、2つのジョブを組み合わせます。`afptool` は、`package-file` がリストしたファイルをパッケージ化し、`rkImageMaker` は、ローダーとチップ情報でペイロードする機能を組み合わせています。 パックされたファームウェアのコンテナは、ディスクイメージとは異なる。

## 凝集した入力ツリーを用意する {#prepare-a-coherent-input-tree}

パーティションイメージと`Image/`のロード機をマッチングします。 `Image/parameter` または `Image/parameter.txt` を供給し、トップレベルの `package-file` を確認します。 参照されたファイル名は存在しなければならず、その意図したパーティションはパラメータに一致しなければなりません。 同じボードビルドから全てのコンポーネントを保管します。

## プラットフォームスクリプトに従う {#follow-the-platform-script}

付属のRK3588スクリプトは、次の2つのステージを実行します。

```text
./afptool -pack ./ Image/update.img
./rkImageMaker -RK3588 Image/MiniLoaderAll.bin Image/update.img update.img -os_type:androidos
```

これは、`-os_type:androidos`を含む元のRK3588の例です。 それは普遍的なLinuxのレシピではありません。 `Image/update.img`は中間ペイロードであり、トップレベルの`update.img`は最終コンテナです。 スクリプトの期待するロックデフディレクトリから実行します。 他の SoC や OS の設定で、実際の SDK のスクリプトを選択します。

## 配布前の視点 {#inspect-before-distribution}

README は、`output` に抽出したファイルを抽出した `unpack.sh` を記述しています。 別の作業ディレクトリを使用して、新しいイメージの古い抽出は間違いにならないようにします。 未梱包のファイル在庫、ローダー、パーティション名、画像の長さを解放入力と比較し、最終的なSHA-256を録画します。

## 一般的な包装の失敗 {#common-packaging-failures}

パラメータとパッケージファイルがRK3588スクリプトで明示的にチェックされていることを忘れないでください。 パーティションよりも大きい非存在パスまたはイメージは、入力ステージで修正する必要があります。 フラッシュ時にチップのフラグが表面だけにならないため、リリース前にターゲット識別子の問題を検査する理由です。

Linux ディレクトリのスナップショット、macOS ロックデビット 2.1 と Windows RKImageMaker の日付パッケージは別々に保存されます。 同じフラグを露出しない必要があります。 `update.img` の構築は、コンテナの生成を証明する: 起動、ストレージ、リカバリ、および生産で使用する前に、意図したボード上の動作を更新する。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/firmware-pack-tools)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Linux/ディレクトリスナップショット | `rockdev-linux-directory-snapshot.zip` | `06049f3eb612de5d1a3866bffe4b1d8d7dabaef4fd38b07decd79380f5af5a36` |
| macOS / 2.1 | `rockdev_v2.1_mac.zip` | `af29d720edba7a0f082f984d57adf5a09b81a8df6deebf7f158aeedabd4018e7` |
| ウィンドウズ/20230109 | `RKImageMaker_20230109.zip` | `887863bb2563ba0ab9c77b846a26f47fe7774f95152d66253c4de910419591cd` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- Linux_Pack_Firmware/rockdev/readme.txt; rk3588-mkupdate.sh; unpack.sh
- rockdev_v2.1_mac.zip と RKImageMaker_20230109.zip

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [Firmware_Merger:フラットRK、フラットGPT、コンパクトGPT画像](/ja/articles/rockchip-tool-firmware-merger/)
- [upgrade_tool ダウンロード: コマンドラインRockchipファームウェアワークフロー](/ja/articles/rockchip-tool-upgrade-tool/)
- [Rockchip生産用ファームウェアの書き込み:USB、SD、プログラマー、トラブルシューティング](/ja/articles/147-rockchip-firmware-production/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
