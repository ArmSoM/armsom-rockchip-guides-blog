---
title: rk_sign_toolおよびsign_tool:署名されたRockchipファームウェアの準備と検証
description: 署名は、確立された信頼チェーンのためのブートアーティファクトを用意します。 パブリックキーハッシュを OTP/eFuse にプログラミングするとは別々です。
excerpt: 署名は、確立された信頼チェーンのためのブートアーティファクトを用意します。 パブリックキーハッシュを OTP/eFuse にプログラミングするとは別々です。
translation_key: rockchip-tool-rk-sign-tool
slug: rockchip-tool-rk-sign-tool
lang: ja
date: '2026-11-15'
author: ArmSoM
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- ツール
- rk_sign_toolおよびsign_tool
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

![rk_sign_toolおよびsign_tool](/assets/rockchip-tools/flows/rk-sign-tool-en.svg)

## sign_tool V1.0:署名、検証および外部署名 {#sign_tool-v10-signing-verification-and-external-signing}

このセクションでは、完全なバンドルされたコマンドライン署名マニュアルを変換します。 たとえば、`sign_tool` を使用します。`rk_sign_tool` のバージョンごとに同じオプションは使用していません。 署名は OTP/eFuse のプログラミングと異なっています。 フラグ`0x20`は、ミニローダーOTPライティングを有効にし、マッチングセキュアブート設計から検討する必要があります。

| SoC | ダイジェスト | 会員規約 | パンディング |
|---|---|---|---|
| 3229, 3228h, 3368, 3228, 3288, 3399, 3328 | SHA256 | RSA2048 | NOPADD |
| 所在地: 〒102-0083 東京都千代田区九段北2丁目6番1号 御堂筋ビル3F | SHA256 | RSA2048 | PSSPADD |

### 1. . 準備方法 {#1-preparation}

RSA2048キーペアを生成し、`--bits=2048` またはソースのデフォルトで明示的に生成します。 チップを選択し、秘密鍵をロードします。 変更されていない場合は、これらの選択肢が保存され、繰り返されない必要があります。 以下に`1126`とファイル名が例です。

```text
sign_tool kk --bits=2048
sign_tool kk
sign_tool cc --chip=1126
sign_tool.exe lk --key private_key.pem --pubkey public_key.pem
```

フラグと中間データディレクトリの次のオプション。 外部の署名に入力することも可能です。 2つの`kk`コマンドは、キーを2回生成するための指示ではなく、代替手段です。

```text
sign_tool ss --flag=0x20
sign_tool ss --out .\data_out
```

### 2. . 署名と5つのオブジェクトタイプを検証 {#2-sign-and-verify-five-object-types}

完全な更新イメージは、その loader/uboot/boot/trust コンポーネントが署名され、再梱包され、より長い。 A/B のスキームでは、ツールが起動してはならない: `setting.ini` に `exclude_boot_sign=true` を設定してください。 ローダーサインは、アンパック/リパック中にセキュリティ構造をインサートします。 IDBlock は mkimage で生成され、ブート構造、DDR 初期化、ブートコードが含まれています。 DDR-test の設定と uboot/trust/boot イメージの動作は、別のコマンドです。

```text
sign_tool sf --firmware update.img
sign_tool vf --firmware update.img

sign_tool sl --loader miniloader.bin
sign_tool vl --loader miniloader.bin

sign_tool sb --idb 1126_idblock.bin
sign_tool vb --idb 1126_idblock.bin

sign_tool sd --cfg 1126_ddr_test.cfg
sign_tool vd --cfg 1126_ddr_test.cfg

sign_tool si --img uboot.img
sign_tool vi --img uboot.img
```

### 3.1 署名するデータを抽出 {#31-extract-data-to-sign}

抽出は公開鍵のみを使用できます。 抽出物と出力ディレクトリを設定し、セクション2から任意の署名操作を実行します。例はupdate.imgから抽出します。

```text
sign_tool ss --extract
sign_tool ss --out wait_sign_dir
sign_tool sf --firmware update.img
```

### 3.2 外部に署名する {#32-sign-externally}

ファイルを秘密鍵で署名し、元のファイル名の下の`wait_sign_dir`に結果を戻します。 PSS の例は変更されていない引数で 1 つのコマンドラインに復元されます。 NOPADD では、ゼロ充填 256 バイトのバッファを作成し、SHA256 の消化を最後の 32 バイトにコピーし、2 番目のコマンドを実行します。 チップテーブルにアルゴリズムを合わせます。

```text
openssl pkeyutl -sign -in to_sign.bin -inkey privatekey.pem -out signed.bin -pkeyopt digest:sha256 -pkeyopt rsa_padding_mode:pss -pkeyopt rsa_pss_saltlen:-1

openssl rsautl -sign -in to_sign.bin -inkey privatekey.pem -raw -out signed.bin
```

### 3.3 署名を注入する {#33-inject-signatures}

```text
sign_tool ss --inject
sign_tool sf --firmware update.img
```

ツールは、以前に設定したディレクトリからシグネチャを読み、対応する場所にそれらを注入します。 マッチング`v*`コマンドで後方確認します。 この記事では、署名、OTPプログラミング、デバイスフラッシュが行なわれていません。

## 適応性・検証 {#applicability-and-verification}

付属のツールコレクションのドキュメンテーションベースのワークフローです。 ご使用前に基板、SOC、キャリア、SDK/BSP、ホストアーキテクチャを必ず確認します。 フラッシュ、プロビジョニング、書き込みやハードウェアテストの登録は行いません。 あらゆるArmSoM製品に対するサポートは、パッケージの可用性が確立しません。

## GitHubツールディレクトリ、バージョン、SHA-256 {#github-tool-directory-versions-and-sha-256}

マッチング GitHub ディレクトリを開き、必要なホスト/バージョンを選択し、ファイルハッシュを検証し、ディレクトリ全体を抽出します。 リポジトリディレクトリのオープンリンク

[GitHubでツールディレクトリを開きます](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/rk-sign-tool)

| プラットフォーム/バージョン | ファイル | SHA-256 |
|---|---|---|
| Linux/1.42 の | `rk_sign_tool_v1.42_linux.zip` | `799a0fad6e363b141e244580479ed8434e05c070d924db8a289e277e50a7ca1d` |
| Linux/ディレクトリスナップショット | `rk_sign_tool-linux-directory-snapshot.zip` | `db3cd185e5e38b886be0a162a92d3400368acfb5684744b8e91af5ef9cdeb06e` |
| macOS / 1.2 | `sign_tool_v1.2_mac.zip` | `30ee08cb35681b735f1636bcc9215af64c4b6b5ca303a0889509be32209ea8ed` |

[GitHub・catalog.json](https://github.com/ArmSoM/rockchip-tools/blob/main/catalog.json)・[SHA256SUMS](https://github.com/ArmSoM/rockchip-tools/blob/main/SHA256SUMS)

## ソース文書と数字 {#source-documents-and-figures}

- sign_tool用户使用手册 .pdfの

## 関連するワークフローを続行 {#continue-with-the-related-workflow}

- [Rockchipセキュアブートアプリケーションガイド:署名、eFuse、OTP、検証](/ja/articles/105-rockchip-secure-boot/)
- [RockchipLinuxセキュアブート開発者ガイド](/ja/articles/203-rockchip-linux-secure-boot/)
- [EfuseTool 1.42: トレーサブルセキュアブートプロビジョニングステーションを用意](/ja/articles/rockchip-tool-efuse-tool/)
- [Rockchipツールのダウンロードとワークフローインデックス](/ja/articles/rockchip-tools-download-guide/)

## 正しいArmSoMボードのドキュメントを見つける {#find-the-correct-armsom-board-documentation}

板およびキャリアの条件のために、プロダクト マニュアルを最初に使用して下さい。 以下は、このアーカイブされたツールがこれらの製品で検証されているという声明ではなく、プラットフォーム参照です。

[ArmSoM Docs](https://docs.armsom.org/)・[Sige7](https://www.armsom.org/sige7)/ [Docs](https://docs.armsom.org/armsom-sige7)・ [CM5](https://www.armsom.org/cm5)/ [Docs](https://docs.armsom.org/armsom-cm5)

{% endraw %}
