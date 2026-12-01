---
title: 'Rockchip フラッシュ承認ベンダー リスト: SPI NOR、SPI NAND、および SLC'
description: 完全に編集可能なコンポーネント テーブル、オリジナルのステータス定義、ArmSoM ハードウェア選択に関する技術ノート。ボードレベルの検証が必要です。
translation_key: 028-rockchip-flash-avl
slug: 028-rockchip-flash-avl
lang: ja
date: '2026-10-15'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products:
- Sige7
- CM5
tags:
- Rockchip
- AVL
- フラッシュ
- ハードウェア
keywords: 'Rockchip フラッシュ承認ベンダー リスト: SPI NOR、SPI NAND および SLC、ArmSoM、BSP'
excerpt: 完全に編集可能なコンポーネント テーブル、オリジナルのステータス定義、ArmSoM ハードウェア選択に関する技術ノート。ボードレベルの検証が必要です。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip フラッシュ承認ベンダー リスト: SPI NOR、SPI NAND、および SLC

<style>.article-content{overflow-wrap:anywhere}.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:20px 0}.article-content table{font-size:13px}.article-content th,.article-content td{white-space:nowrap}.article-content mark{background:#fff2a8;color:inherit}</style>

これは、ArmSoMプロジェクト用のプラットフォームレベルのコンポーネント選択リファレンスで、すべてのArmSoMボードで検証された交換可能な部品のリストではありません。 Sige7(RK3588)とCM5(RK3576)は、SOCの正確な列、回路図、ポップステッドBOM、パッケージ、パワーレール、ボードリビジョンを参照してください。 ボードレベルの信号の完全性および生産検証は必要とされます。 ソースは、ユニバーサルSDK/BSPまたはカーネルバージョンを指定しません。リリースされたBSP、ブートファームウェア、ドライバにマッチし、パート固有のノートをクリアします。 本記事ではハードウェアテストが行なわれず、ソースの状態や例はArmSoM測定ではありません。

出典: `Rockchip_Flash_Approved_Vendor_List_Ver2.03.pdf`、V2.03。

中国語と英語のフォルダーで提供されるファイルはバイトが同一で、主に英語です。 3 つのエディションはすべて同じオリジナルの図を使用しています。個別の中国語の図はありません。表紙・法文・改訂履歴は省略しております。技術的な脚注は保持されます。

[ArmSoM Sige7](https://docs.armsom.org/armsom-sige7)・[ArmSoM CM5](https://docs.armsom.org/armsom-cm5)・[編集ノート](/docs/rockchip-avl-flash/EDITORIAL-NOTES.md)

## 1. . このリストを読む方法 {#1-how-to-read-this-list}

ステータス シンボルは、ボードの自動承認ではなく、ソース検証の範囲を表します。空のセルは空のままです。それらをサポートとして解釈しないでください。部品番号、接尾辞、数量、プラットフォームのステータスは保持されます。 EOL は製品寿命の終了を意味します。 AUTO と IT は、新たに認定された資格ではなく、ソース ラベルとして保持されます。

| シンボル | この文書での意味 |
| --- | --- |
| √ | 十分にテストされており、適用可能であり、大量生産されています。 |
| T/A | 十分にテストされており、適用可能であり、大量生産の準備ができています。 |
| S/A | サンプルは信頼性テストに合格しました。量産前にはプラットフォームの互換性テストが依然として必要です。 |
| D/A | データシートに従って適用可能。サンプルはまだテストが必要です。 |
| N/A | 該当しません。 |

## 2. . ドライバーチェックと検証リクエスト {#2-driver-checks-and-validation-requests}

### 1. U-Boot MTD フレームワークでの SPI NAND サポートを確認するにはどうすればよいですか? {#1-how-can-i-check-spi-nand-support-in-the-u-boot-mtd-framework}

U-Boot ソース ディレクトリで次のコマンドを実行します。

```text
grep -rn "SPINAND_INFO(" drivers/mtd/nand/spi
```

### 2. SPI NOR サポートを確認するにはどうすればよいですか?ソースの英語の質問には SPL と書かれていますが、中国語の質問には U-Boot MTD と書かれています。実際のブート パスを確認します。 {#2-how-can-i-check-spi-nor-support-the-source-english-question-says-spl-while-the-chinese-question-says-u-boot-mtd-verify-your-actual-boot-path}

次のソース ファイルを調べます。

```text
drivers/mtd/spi/spi-nor-ids.c
```

### 3. rkflash での SPI NAND サポートを確認するにはどうすればよいですか? {#3-how-can-i-check-spi-nand-support-in-rkflash}

次のファイルでspi_nand_tbl配列を調べます。

```text
drivers/rkflash/sfc_nand.c
```

### 4. rkflash での SPI NOR サポートを確認するにはどうすればよいですか? {#4-how-can-i-check-spi-nor-support-in-rkflash}

次のファイルでspi_flash_tbl配列を調べます。

```text
drivers/rkflash/sfc_nor.c
```

### 5. 顧客はどのようにしてデバイスの検証をリクエストできますか? {#5-how-can-a-customer-request-device-validation}

Rockchip Redmine を通じてリクエストを送信します。

## 3. . デバイスフットノート {#3-device-footnotes}

**注意*1**: これらの 2 プレーン デバイスは互換性がない場合があります。

**注意*2**: ページ プログラムのみがサポートされています。ブロックデバイスパーティションに登録されたファイルシステムのみがサポートされます。

**注*3**: セキュアフラッシュ。データセキュリティパーティションとしてサポートされています。

**注*4**: SPI NAND には ECC が組み込まれていません。

**注*5**: ベンダーパッチ: https://redmine.rock-chips.com/attachments/2309011

## 完全な互換性テーブル {#complete-compatibility-tables}

テーブルはトレーサビリティのためにソース ページごとに区切られており、短縮されません。水平にスクロールして、すべての SoC 列を表示します。重複するソース エントリは、競合する重複も含めて保持されます。

### ソースページ8 {#source-page-8}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ギガデバイス | GD55B01GE | 1Gb | 128MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD55B01GE | 1Gb | 128MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25Q512MC | 512Mb | 64MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| ギガデバイス | GD25Q512MD | 512Mb | 64MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25B512ME | 512Mb | 64MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25Q256C | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| ギガデバイス | GD25Q256D | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25Q256E | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25F256F | 256Mb | 32MB | 2.7V-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25Q128C | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | T/A | T/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| ギガデバイス | GD25Q127C | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25Q128E | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25Q64C | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25Q64E | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25Q64E | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25Q32C | 32Mb | 4MB | 2.7V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ギガデバイス | GD25Q16C | 16Mb | 2MB | 2.7V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ギガデバイス | GD25Q16E | 16Mb | 2MB | 2.7V-3.6V | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25Q40C | 4Mb | 512KB | 2.7V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ギガデバイス | GD55LB02GE | 2Gb | 256MB | 1.65V-2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD55LB02GF | 2Gb | 256MB | 1.65V-2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD55LB01GE | 1Gb | 128MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD55LT01GE | 1Gb | 128MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25LB512ME | 512Mb | 64MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25LT512MEY2G | 512Mb | 64MB | 1.65V-2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25LB256E | 256Mb | 32MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25LQ256D | 256Mb | 32MB | 1.65V~2.0V | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ギガデバイス | GD25LQ255E | 256Mb | 32MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25LB256FYIGR | 256Mb | 32MB | 1.65V-2.0V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25LQ128ESIGR | 128Mb | 16MB | 1.65V-2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25LQ128EWIGR | 128Mb | 16MB | 1.65V-2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25LQ64C | 64Mb | 8MB | 1.65V~2.0V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ギガデバイス | GD25LQ64E | 64Mb | 8MB | 1.65V-2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ギガデバイス | GD25LQ32E | 32Mb | 4MB | 1.65V~2.0V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ギガデバイス | GD25LX256E | 256Mb | 32MB | 1.65V~2.0V | N/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR | OPI |

### 出典9ページ {#source-page-9}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ギガデバイス | GD9FU4G8F4B | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | T/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ギガデバイス | GD9FU2G8F2AMGI | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ギガデバイス | GD9FU1G8F2AMG | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ギガデバイス | GD9F4GxF2A | 4Gb | 512MB | 1.7V~1.95V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | T/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ギガデバイス | GD9FU4G8F3AMGI | 4Gb | 512MB | 1.7V~1.95V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | T/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ギガデバイス | GD9FS1G8F2AMG | 1Gb | 128MB | 1.7V~1.95V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ギガデバイス | GD9FU1G8F2DMGI | 1Gb | 128MB | 1.7V~1.95V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | T/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ギガデバイス | GD5F4GQ6UEYIG | 4Gb | 512MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F4GQ4UAYIG | 4Gb | 512MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F4GM8UEYIG | 4Gb | 512MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F4GM8REY2G | 4Gb | 512MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F2GQ4UBxIG | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | EOL |
| ギガデバイス | GD5F2GQ4UCxIG | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NAND |  |
| ギガデバイス | GD5F2GQ5UEYIG | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F2GM7UEYIG | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F2GM7UEYIG | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F1GQ4UAYIG | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F1GQ4UBYIG | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F1GQ4UCYIG | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NAND |  |
| ギガデバイス | GD5F1GQ5UEYIG | 1Gb | 128MB | 2.3V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F1GQ4UEYIH | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F1GM7UEYIG | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F1GM7REYIG | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F1GM9UEYIG | 1Gb | 128MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD9FU4G8F4DMG | 4Gb | 512MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F2GQ5REYIG | 2Gb | 256MB | 1.7V~2.0V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F2GM7REYIG | 2Gb | 256MB | 1.7V~2.0V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ギガデバイス | GD5F1GQ5REYIG | 1Gb | 128MB | 1.7V~2.0V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |

### ソースページ10 {#source-page-10}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ウィンボンド | W25Q512JV | 512Mb | 64MB | 2.7V-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ウィンボンド | W25Q256FV | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| ウィンボンド | W25Q256JVFIQ | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ウィンボンド | W25Q128JV | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ウィンボンド | W25Q128FV | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| ウィンボンド | W25Q64FV | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ウィンボンド | W25Q64JV | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ウィンボンド | W25Q32FV | 32Mb | 4MB | 2.7V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ウィンボンド | W25Q32JV | 32Mb | 4MB | 2.7V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ウィンボンド | W25Q16DV | 16Mb | 2MB | 2.7V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ウィンボンド | W25Q16JV | 16Mb | 2MB | 2.7V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ウィンボンド | W25Q80DV | 8Mb | 1MB | 2.7V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ウィンボンド | W25X40CL | 4Mb | 512KB | 2.3V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ウィンボンド | W25Q41CL | 4Mb | 512KB | 2.3V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ウィンボンド | W25Q256JWEQ | 256Mb | 32MB | 1.70V~1.95V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ウィンボンド | W25Q128JWSQ | 128Mb | 16MB | 1.70V~1.95V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ウィンボンド | W25Q64FW | 64Mb | 8MB | 1.65V~1.95V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| ウィンボンド | W25Q64JWSSIQ | 64Mb | 8MB | 1.7V~1.95V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ウィンボンド | W25Q32JW | 32Mb | 4MB | 1.7V~1.95V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |

### ソースページ 11 {#source-page-11}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ウィンボンド | W29N04GVSIAA | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ウィンボンド | W29N04GVSIAF | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ウィンボンド | W29N2KVSIAF | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ウィンボンド | W29N02KVSIAF | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ウィンボンド | W29N01HVxINF | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC | EOL |
| ウィンボンド | W29N01HVSINA | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC | EOL |
| ウィンボンド | W29N01HVSINF | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC | EOL |
| ウィンボンド | W25N08LWZEIG | 8Gb | 1MB | 1.7V-1.95V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ウィンボンド | W25N04KVZEIR | 4Gb | 512MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ウィンボンド | W25N02KVZEIR | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ウィンボンド | W25N01GV | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ウィンボンド | W25N01GVZEIG | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ウィンボンド | W25N01KVZEIR | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ウィンボンド | W25Q01JVIM | 1Gb | 128MB | 2.7V-3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ウィンボンド | W25N512GVEIG | 512Mb | 64MB | 2.7v-3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ウィンボンド | W25N04LWZEIG | 4Gb | 512MB | 1.7V-1.95V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ウィンボンド | W25N02KWZEIR | 2Gb | 256MB | 1.70V~1.95V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ウィンボンド | W25N01GWZEIG | 1Gb | 128MB | 1.70V~1.95V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ウィンボンド | W25N01JWZEIG | 1Gb | 128MB | 1.70V~1.95V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ウィンボンド | W25N01KWZPIG | 1Gb | 128MB | 1.7V-1.95V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |

### ソースページ 12 {#source-page-12}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MXIC | MX30LF4G28AD-TI | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| MXIC | MX30LF4G28AD-TI | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| MXIC | MX30LF2G28AD-TI | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| MXIC | MX30LF1G28AD-TI | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| MXIC | MX30UF4G18AC-TI | 4Gb | 512MB | 1.7V~1.95V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| MXIC | MX30UF2G18AC-TI | 2Gb | 256MB | 1.7V~1.95V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| MXIC | MX30UF1G18AC-TI | 1Gb | 128MB | 1.7V~1.95V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| MXIC | MX66L1G45GMI-08G | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| MXIC | KH25L12833FM2I | 128Mb | 16MB | 2.7V-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25L51245GZ2I-08G | 512Mb | 64MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25LM51245GXDR00 | 512Mb | 64MB | 2.7V~3.6V | N/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR | OPI |
| MXIC | MX25L25635F | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25L25639F | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25L25645GM2I-08G | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25L25645GMI-08G | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25L12835F | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25L12839F | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25L12850F | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25L12833FM2I-10G | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25L12833FMI-10G | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX256433F | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25L6433F | 64Mb | 8MB | 2.65V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25L6433FM2I-08G | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25L3233FM2I-08G | 32Mb | 4MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25U51245GZ4I00 | 512Mb | 64MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25U25645GZ4I-00 | 256Mb | 32MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | N/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25U25671G | 256Mb | 32MB | 1.65V-2.0V | S/A | S/A | S/A | S/A | N/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25U12832F | 128Mb | 16MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25U12872F | 128Mb | 16MB | 1.65V-2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25U6432F | 64Mb | 8MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25U3232F | 32Mb | 4MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| MXIC | MX25LM25645GXDR00 | 256Mb | 32MB | 2.7V~3.6V | N/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR | OPI |

### 出典13ページ {#source-page-13}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MXIC | MX35LF4GE4AD-Z4I | 4Gb | 512MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| MXIC | MX35LF2GE4AB | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | EOL |
| MXIC | MX35LF2GE4AB-MI | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | EOL |
| MXIC | MX35LF2GE4AD-Z4I | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| MXIC | MX35LF1GE4AB-Z4I | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| MXIC | MX35LF1GE4AB | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| MXIC | MX35UF4GE4AD-Z4I | 4Gb | 512MB | 1.7V~1.95V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| MXIC | MX35UF2GE4AC-Z4I | 2Gb | 256MB | 1.7V~1.95V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| MXIC | MX35UF2GE4AD-Z4I | 2Gb | 256MB | 1.7V~1.95V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| MXIC | MX35UF1GE4AC-Z4I | 1Gb | 128MB | 1.7V~1.95V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |

### ソースページ 14 {#source-page-14}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 東芝 | TC58CVG2S0HRAIJ | 4Gb | 512MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| 東芝 | TC58CVG1S3HQAIE | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| 東芝 | TC58CVG1S3HRAIJ | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| 東芝 | TC58CVG0S3HQAIE | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| 東芝 | TC58CVG0S3HRAIJ | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| 東芝 | TC58NVG2SOHTAIO | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| 東芝 | TC58NVG1S3HTA00 | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| 東芝 | TC58BVG1S3HTA00 | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| 東芝 | TC58NVG0S3HTA00 | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| 東芝 | TC58NVG0S3HBAI4 | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC | BGA63 |
| 東芝 | TC58NVG0S3HBAI6 | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC | BGA67 |
| 東芝 | TC58BVG0S3HTA00 | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC | BGA67 |
|  |  |  |  |  |  |  |  |  |  |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| MICRON | MT29F4G08ABAEA | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| MICRON | MT29F4G08ABAEAWP | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| MICRON | MX29F2G08ABAEA | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | T/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| MICRON | MT29F1G08ABAEA | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| MICRON | MT29F1G01ZAC | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| AXEME | H7A12G21B1CN | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| AXEME | H7A11G21B1CH | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| AXEME | H7A6EM26B7CT | 256Mb | 64MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| AXEME | H7A5DM26BACT | 128Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| SAMSUNG | K9F4G08U0F | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| SAMSUNG | K9F2G08U0F | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| SAMSUNG | K9F1G08U0F | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |

ソースには、このページに部品番号のないステータスのみの行が含まれています。元の位置に保持されます。デバイスとの関連付けは未確認です。

### 出典15ページ {#source-page-15}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| XTX | XT26G08DWSIGA | 8Gb | 1GB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | PN27G04ABGITG | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | T/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC | BGA24 |
| XTX | PN27G04BBGITG | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC | BGA24 |
| XTX | PN27G02ABGITG | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC | BGA24 |
| XTX | PN27G02BBGITG | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | T/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC | BGA24 |
| XTX | PN27G01BBGITG | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | √ | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC | BGA24 |
| XTX | PN27G01BBGITG | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC | BGA24 |
|  |  |  |  |  |  |  |  |  |  |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| XTX | XT27G04CTSIGA | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| XTX | XT27G04CTSIGA | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC | BGA24 |
| XTX | XT27G04ATSIGA | 4Gb | 512MB | 2.7V-3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| XTX | XT27G02ATSIGA | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| XTX | XT27G02ETSIGA | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| XTX | XT27G01ATSIGA | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| XTX | XT26G04AWSEGA | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | S/A | N/A | S/A | T/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NAND |  |
| XTX | XT26G04CWSIGA | 4Gb | 512MB | 2.7V~3.6V | N/A | T/A | T/A | T/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26G04DWSIGA | 4Gb | 512MB | 2.7V~3.6V | N/A | T/A | T/A | T/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26G04DWSIGA-B | 4Gb | 512MB | 2.7V~3.6V | N/A | T/A | T/A | T/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26G02AWSEGA | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | EOL |
| XTX | XT26G02BWSIGA | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | EOL |
| XTX | XT26G02CWSIG | 2Gb | 256MB | 2.7V~3.6V | N/A | T/A | T/A | T/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26G02DWSIGA | 2Gb | 256MB | 2.7V~3.6V | N/A | T/A | T/A | T/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26G12DWSIGA | 2Gb | 256MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26G01AWSEGA | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | EOL |
| XTX | XT26G01BWSEGA | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | EOL |
| XTX | XT26G01CWSIGA | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26G11CWSIG | 1Gb | 128MB | 2.3V~3.6V | N/A | T/A | T/A | T/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26G01DWSIGA | 1Gb | 128MB | 2.7V~3.6V | N/A | T/A | T/A | T/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26G11DWSIGA | 1Gb | 128MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26G11CWSIGA-B | 1Gb | 128MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26Q04DWSIGA | 4Gb | 512MB | 1.7V~1.95V | N/A | T/A | T/A | T/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26Q04DWSIGT-B | 4Gb | 512MB | 1.7V-1.95V | N/A | T/A | T/A | T/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26Q14DWSIGA | 4Gb | 512MB | 1.7V-1.95V | N/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26Q02DWSIGA | 2Gb | 256MB | 1.7V~1.95V | N/A | T/A | T/A | T/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26Q12DWSIGA | 2Gb | 256MB | 1.7V-1.95V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| XTX | XT26Q01DWSIGA | 1Gb | 128MB | 1.7V~1.95V | N/A | T/A | T/A | T/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |

ソースには、このページに部品番号のないステータスのみの行が含まれています。元の位置に保持されます。デバイスとの関連付けは未確認です。

### 出典16ページ {#source-page-16}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| XTX | XT25F256BSFIGU | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| XTX | XT25F128BSSIGU | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| XTX | XT25F128A | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| XTX | XT25F128F | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |
| XTX | XT25F64BSSIGU-5 | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| XTX | XT25F64F | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |
| XTX | XT25F32BSOIGU-S | 32Mb | 4MB | 2.7V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |
| XTX | XT25F32F | 32Mb | 4MB | 2.7V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |
| XTX | XT25F16BSOIGU | 16Mb | 2MB | 2.7V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |
| XTX | XT25Q256FWSIGT | 256Mb | 32MB | 1.65V-2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| XTX | XT25Q128DSSIGU | 128Mb | 16MB | 1.7V~2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| XTX | XT25Q128FSSIGU | 128Mb | 16MB | 1.7V-2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| XTX | XT25Q64DSSIGU | 64Mb | 8MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| XTX | XT25Q64FSSIGU | 64Mb | 8MB | 1.65V-2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |

### ソースページ 17 {#source-page-17}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HYF | HYF4GQ4UAACBE | 4Gb | 512MB | 2.9V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| HYF | HYF2GQ4UDACAE | 2Gb | 256MB | 2.9V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| HYF | HYF2GQ4UAACAE | 2Gb | 256MB | 2.9V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| HYF | HYF2GQ4UHCCAE | 2Gb | 256MB | 2.9V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| HYF | HYF1GQ4UDACAE | 1Gb | 128MB | 2.9V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| HYF | HYF1GQ4UPACAE | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| HYF | HYF2GQ4UTACAE | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| HYF | HYF4GQ4IAACBE | 4Gb | 512MB | 1.7V-1.95V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| HYF | HYF2GQ4IAACAE | 2Gb | 256MB | 1.70V~1.98V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| HYF | HYF1GQ4IDACAE | 1Gb | 128MB | 1.70V~1.98V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| UINIC | SCN01SA1T1AI7A | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| UINIC | SCN00SA1T1A16A | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| UINIC | SCFECS1G20AG21I | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| UINIC | SCN00SA3W1AI8A | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |

### 出典18ページ {#source-page-18}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ESMT | F59L4G81XB | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ESMT | F59L4G81KA | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ESMT | F59L2G81XA | 2Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ESMT | F59L2G81A | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ESMT | F59L2G81KA | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ESMT | F59L1G81MA | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ESMT | F59L1G81MB | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ESMT | F50L4G41XB | 4Gb | 512MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ESMT | F50L2G41LB | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NAND |
| ESMT | F50L2G41KA | 2Gb | 256MB | 2.3V~3.6V | N/A | T/A | T/A | T/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ESMT | F50L1G41LB | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ESMT | F50L1G41XA | 1Gb | 128MB | 2.3V~3.6V | N/A | T/A | T/A | T/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ESMT | F50L1G41LC | 1Gb | 128MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ESMT | EN25QH256A | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | N/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ESMT | EN25QX256A | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | N/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ESMT | EN25QH128A | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ESMT | EN25QX128A | 128Mb | 16MB | 3.0V~3.6V | S/A | S/A | S/A | S/A | N/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ESMT | EN25QH64A | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ESMT | EN25QX64A | 64Mb | 8MB | 2.7V-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ESMT | EN25QH32B | 32Mb | 4MB | 2.7V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |
| ESMT | EN25S64A | 64Mb | 8MB | 1.65V~1.95V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ESMT | EN25S32A | 32Mb | 4MB | 1.65V~1.95V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |

### 出典19ページ {#source-page-19}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FORESEE | FS33ND04GS108TFI0 | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| FORESEE | FSNS8B004G | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| FORESEE | FS33ND02GH208TFC0 | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| FORESEE | FS33ND02GS208TFI0 | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| FORESEE | FSNS8A001G-TWT | 2GB | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| FORESEE | FSNS8A002G-TWT | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| FORESEE | FS33ND01GS108TF10 | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| FORESEE | FS33ND01GH308TFC0 | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| FORESEE | FSNS8A001G-TWT | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| FORESEE | FS35ND04G-S2Y2 | 4Gb | 512MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| FORESEE | F35SQB004G | 4Gb | 512MB | 2.7V-3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| FORESEE | FS35ND02G-S3Y2 | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| FORESEE | F35SQA002G-WWT | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| FORESEE | F35SQB002G | 2Gb | 256MB | 2.7V-3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| FORESEE | FS35ND01G-S1Y2 | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| FORESEE | F35SQA001G-WWT | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| FORESEE | F35SQB001G | 1Gb | 128MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| FORESEE | F35SQA512M-WWT | 512Mb | 64MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| FORESEE | F35UQA002G-WWT | 2Gb | 256MB | 1.7V~1.95V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| FORESEE | F35UQA001G-WWT | 1Gb | 128MB | 1.7V~1.95V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| FORESEE | F35UQA512M | 512Mb | 64MB | 1.7V~1.95V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| PUYA | PY25Q512HB | 512Mb | 64MB | 2.7V-3.6V | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| PUYA | PY25Q256HB | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| PUYA | PY25Q128HA | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| PUYA | PY25Q64HA | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| PUYA | PY25Q256LC | 256Mb | 32MB | 1.65V-2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| PUYA | PY25Q128LA | 128Mb | 16MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| PUYA | PY25F128LA | 128Mb | 16MB | 1.65V-2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| PUYA | PY25Q64LB | 64Mb | 8MB | 1.65V-2.0V | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |

### ソースページ 20 {#source-page-20}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ドシリコン | FMND4G08U3C-IA | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | S/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ドシリコン | DSND4G08U3C-IA | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ドシリコン | FMND4G08U3C-IA | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ドシリコン | FMND2G08U3D-IA | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ドシリコン | FMND1G08U3D-IA | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ドシリコン | DS25Q4DN | 1Gビット | 128MB | 2.7V-3.6V | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |
| ドシリコン | DS25Q4CB | 512Mb | 64MB | 2.7V-3.6V | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |
| ドシリコン | FM25Q128AI3 | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |
| ドシリコン | DS25Q4AA-13IA1 | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ドシリコン | FM25Q64A | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |
| ドシリコン | DS25Q64A | 64Mb | 8MB | 2.7V-3.6V | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | SPI NOR |
| ドシリコン | FM25M4AA-1AIB1R | 128Mb | 16MB | 1.65V~1.95V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ドシリコン | DS25M4AB-1AIB4 | 128Mb | 16MB | 1.65V~1.95V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ドシリコン | FM25M64C-1AIB1R | 64Mb | 8MB | 1.65V~1.95V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ドシリコン | DS25M64E | 64Mb | 8MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ドシリコン | DS35Q8GM-IG | 8Gb | 512MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35Q4GB-IB | 4Gb | 512MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35Q4GE-IB | 4Gb | 512MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35Q2GBS | 2Gb | 256MB | 2.7V-3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35Q1GA-IB | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35Q1GB-IB | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35Q1GD-IB | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35Q12B-IB | 512Mb | 64MB | 2.3V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35Q12C-IB | 512Mb | 64MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35M4GB-IB | 4Gb | 512MB | 1.7V~1.95V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35M4GB-A2B | 4Gb | 512MB | 1.7V-1.95V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35M2GA-A2B | 2Gb | 256MB | 1.7V-1.95V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35M1GA-IBR | 1Gb | 128MB | 1.65V~1.95V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35M1GB-IB | 1Gb | 128MB | 1.7V~1.95V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35M12B-IB | 512Mb | 64MB | 1.7V~1.95V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ドシリコン | DS35M12C-IB | 512Mb | 64MB | 1.7V~1.95V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |

### ソースページ 21 {#source-page-21}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| XMC | XM25QH256B | 256Mb | 32MB | 2.3V~3.6V | S/A | S/A | S/A | S/A | N/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| XMC | XM25QH256CHIQ | 256Mb | 32MB | 2.3v-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| XMC | XM25QH256D | 256Mb | 32MB | 2.3V-3.6V | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| XMC | XM25QH128A | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| XMC | XM25QH128B | 128Mb | 16MB | 2.3V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| XMC | XM25QH128CHIQ | 128Mb | 16MB | 2.3v-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| XMC | XM25QH128DHIG | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| XMC | XM25QH64A | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| XMC | XM25QH64B | 64Mb | 8MB | 2.3V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| XMC | XM25QH64CHIQ | 64Mb | 8MB | 2.3v-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| XMC | XM25QH64DHIG | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| XMC | XM25QH32C | 32Mb | 4MB | 2.3V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| XMC | XM25QH32DHIG | 32Mb | 4MB | 2.7V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| XMC | XM25QU256C | 256Mb | 32MB | 1.65V~1.95V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| XMC | XM25QU128C | 128Mb | 16MB | 1.65V~1.95V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| XMC | XM25QU64C | 64Mb | 8MB | 1.65V~1.95V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| XMC | XM25LU64CHIG | 64Mb | 8MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| GSTO | GSS02GPAK0 | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | T/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| GSTO | GSS01GPAK0 | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | T/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| GSTO | GSS02GSAK1 | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| GSTO | GSS02GSAX1 | 2Gb | 256MB | 2.7V-3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| GSTO | GSS01GSAK1 | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| GSTO | GSS01GSAX1 | 1Gb | 128MB | 2.7V-3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| GSTO | GSS01GSBX1 | 1Gビット | 128MB | 1.7V-1.95V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |

### ソースページ 22 {#source-page-22}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FUDAN | FM25G02D | 2Gb | 256MB | 2.7V-3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| FUDAN | FM25S01 | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | EOL |
| FUDAN | FM25S01A | 1Gb | 128MB | 2.3V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | EOL |
| FUDAN | FM25S01BI3-DND-A-G3 | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | EOL |
| FUDAN | FM25LS01 | 1Gb | 128MB | 1.7V~1.95 | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | EOL |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | EOL |
| FUDAN | FM25Q256I3 | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| FUDAN | FM25Q128A-SOB-T-G | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| FUDAN | FM25Q128AI3 | 128Mb | 16MB | 2.3V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | EOL |
| FUDAN | FM25Q64-SOB-T-G | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| FUDAN | FM25Q64AI3 | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ISSI | IS37SML01G1 | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | N/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | EOL |
| ISSI | IS34ML08G088 | 8Gb | 1GB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ISSI | IS34ML01G081-TLI | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ISSI | IS25LP512M | 512Mb | 64MB | 2.30V~3.60V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| ISSI | IS25LP032D | 32Mb | 4MB | 2.3V~3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |
| ISSI | IS25WP512M | 512Mb | 64MB | 1.65V~1.95V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |

ソースには、このページに部品番号のないステータスのみの行が含まれています。元の位置に保持されます。デバイスとの関連付けは未確認です。

### 出典23ページ {#source-page-23}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ICMAX | IMS2G083ZZF1-WP | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ICMAX | IMS1G083ZZF1-WP | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| AXIA | AX20NV2G811TA110 | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| AXIA | AX20NV1G811TA110 | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| NORMEM | NM25Q128EVB | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |  |
| BIWIN | BWJX08K-2Gb | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| BIWIN | BW9F1G08U0F | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ゼンテル | ANV2GA30ATS-BI | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | T/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ゼンテル | ANV1GA30ATS-BI | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | T/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| YXSC | TX25G01-DND-A-G | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| YXSC | YX21F1G08U3D | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | N/A | N/A | T/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| ETRON | EM73E044SNA-G | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | N/A | N/A | N/A | S/A | N/A | S/A | T/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NAND |  |
| ETRON | EM73E044VCE-OH | 4Gb | 512MB | 3.0V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ETRON | EM73D044VCE-FH | 2Gb | 256MB | 3.0V~3.6V | N/A | N/A | N/A | N/A | T/A | N/A | N/A | N/A | S/A | N/A | S/A | T/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NAND |  |
| ETRON | EM73D044VCS-H | 2Gb | 256MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| ETRON | EM73C044VCC-H | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SPI NAND | EOL |
| ETRON | EM73C044VCF-OH | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SPI NAND |  |
| ETRON | EM73C044VCG-H | 1Gb | 128MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |  |
| MIRA | PSU2GA30BT-G11A | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| MIRA | PSU1GA30BT-G11A | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |  |
| MIRA | PSU1GS20BN | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SPI NAND |  |
| ジャイアントテック | GT25Q40D | 32Mb | 4MB | 1.65V3.6V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR |  |

### ソースページ 24 {#source-page-24}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UNIM | UM19A1HISW | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| UNIM | TX25G01 | 1Gb | 128MB | 2.7v-3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| UNIM | UM19A0HCSW | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| UNIM | UM19A0HISW | 1Gb | 128MB | 2.7V-3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| UNIM | UM19A9HISW | 512Mb | 64MB | 2.7V-3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| UNIM | UM19A1LISW | 2Gb | 256MB | 1.7V~1.95V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| UNIM | UM19A0LCSW | 1Gb | 128MB | 1.7V~1.95V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| UNIM | UM19A0LISW | 1Gb | 128MB | 1.7V-1.95V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| UNIM | UM19A9LISW | 512Mb | 64MB | 1.7V-1.95V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| XINCUN | XCSP4AXPK-IT | 4Gb | 512MB | 3.0V~3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| XINCUN | XCSP4AAPK-IT | 4Gb | 512MB | 3.0V-3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| XINCUN | XCSP2AAPK-IT | 2Gb | 256MB | 3.0V~3.6V | N/A | N/A | N/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | N/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| XINCUN | XCSP1AAPK | 1Gb | 128MB | 3.0V~3.6V | N/A | N/A | N/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | N/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| JSC | JS28U1GQSCAHG-83 | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NAND |
| ゼッタ | ZDND1G08U3D | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | T/A | N/A | N/A | N/A | N/A | N/A | SLC |
| CFX | GM25Q128APIC | 128Mb | 16MB | 3.0V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| シリコンゴー | SGM7000I-S24W1GH | 1Gb | 128MB | 2.7v-3.6V | N/A | N/A | N/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | N/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ATO | AFND2G08U3 | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ATO | AFND1G08U3 | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| ATO | ATO25D1GA-1 | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | N/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ATO | AFND1G08U3-CKA | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | S/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| スカイハイ | S34ML08G101TFI20 | 8Gb | 1024MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SLC |
| スカイハイ | S34ML04G200TFI00 | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| スカイハイ | S34ML04G300TFI00 | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| スカイハイ | S34ML08G301TFI00 | 8Gb | 512MB | 2.7v-3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| スカイハイ | S34ML02G2 | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| スカイハイ | S34ML02G300TFI000 | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| スカイハイ | S34ML01G2 | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |

### 出典25ページ {#source-page-25}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ズビット | ZB35Q04BYIG | 4Gb | 512MB | 2.7V-3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ズビット | ZB35Q01BYIG | 1Gb | 128MB | 2.7V-3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| ズビット | ZB25Q256ASJG | 256Mb | 32MB | 2.7V-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ズビット | ZB25VQ128A | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ズビット | ZB25VQ128DSJG | 128Mb | 16MB | 2.3V-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ズビット | ZB25VQ64A | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ズビット | ZB25VQ64DSJG | 64Mb | 8MB | 2.3V-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ズビット | HS25Q64DSIG | 64Mb | 8MB | 2.7V-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| ズビット | ZB25LQ128 | 128Mb | 16MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| BOYA | BY25Q256FSEIG | 256Mb | 32MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| BOYA | BY25FQ256ESSIG | 256Mb | 32MB | 2.7V-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| BOYA | BY25FQ256ELSIG | 256Mb | 32MB | 2.7V-3.6V | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| BOYA | BY25Q128ASSIG | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| BOYA | BY25Q128ESSIG | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| BOYA | BY25Q64ESSIG | 64Mb | 8MB | 2.7V-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| BOYA | BY25FQ64ESSIG | 64Mb | 8MB | 2.7V-3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| BOYA | BY25FQ128ELSIG | 128Mb | 16MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| BOYA | BY25FQ32ELSIG | 32Mb | 4MB | 1.65V~2.0V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A |  |
| BOYA | BY25FQ64ELSIG | 64Mb | 8MB | 1.65V~2.0V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| HIKSEMI | HSENSD04ATIG | 4Gb | 512MB | 2.7V-3.6V | N/A | N/A | N/A | N/A | T/A | S/A | N/A | N/A | S/A | T/A | S/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | SLC |
| HIKSEMI | HSESDFDSW4G | 4Gb | 512MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| HIKSEMI | HSESYHDSW2G | 2Gb | 256MB | 2.7V-3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |
| HUAHONG | BH25Q128AS | 128Mb | 16MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| HUAHONG | BH25Q64BS | 64Mb | 8MB | 2.7V~3.6V | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR |
| キングストン | SPI004-SDEG | 4Gb | 512MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND |

### 出典26ページ {#source-page-26}

| メーカー | 部品番号 | ビットサイズ | バイトサイズ | 電圧 | RK2108 | RK2116 | RK2118 | RV1106/RV1103 | RV1108/RV1107 | RV1109/RV1126 | RV1126B/BP | RV1103B/RV1106B | RK3036 | RK3308 | RKPX30/RK3326 | RK1808 | RK1820 | RK3566/RK3568 | RK3588/RK3588s | RK3528 | RK3562 | RK3576 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MICRON | MT29F2G01ABA | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A&#42;1 | S/A&#42;1 | S/A&#42;1 | S/A | T/A&#42;1 | N/A | N/A | S/A | S/A&#42;1 | S/A&#42;1 | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;1 |
| XTX | XT26G02ELGIGA | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A&#42;1 | S/A&#42;1 | S/A&#42;1 | S/A | T/A&#42;1 | S/A | T/A&#42;1 | S/A | S/A&#42;1 | S/A&#42;1 | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;1 |
| ESMT | F50L2G41XA | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A&#42;1 | S/A&#42;1 | S/A&#42;1 | S/A | T/A&#42;1 | S/A | T/A&#42;1 | S/A | S/A&#42;1 | S/A&#42;1 | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;1 |
| ドシリコン | DS35Q4GM | 4Gb | 512MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A&#42;1 | S/A&#42;1 | S/A&#42;1 | S/A | T/A&#42;1 | S/A | T/A&#42;1 | S/A | S/A&#42;1 | S/A&#42;1 | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;1 |
| ドシリコン | DS35Q2GA-IB | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A&#42;1 | S/A&#42;1 | S/A&#42;1 | S/A | T/A&#42;1 | S/A | T/A&#42;1 | S/A | S/A&#42;1 | S/A&#42;1 | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;1 |
| ドシリコン | DS35Q2GB-IB | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A&#42;1 | S/A&#42;1 | S/A&#42;1 | S/A | T/A&#42;1 | S/A | T/A&#42;1 | S/A | S/A&#42;1 | S/A&#42;1 | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;1 |
| ドシリコン | DS35M2GA-IB | 2Gb | 256MB | 1.7V~2.0V | N/A | S/A | S/A | S/A | T/A | S/A&#42;1 | S/A&#42;1 | S/A&#42;1 | S/A | T/A&#42;1 | S/A | T/A&#42;1 | S/A | S/A&#42;1 | S/A&#42;1 | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;1 |
| FUDAN | FM25S02A | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | S/A&#42;1 | S/A&#42;1 | S/A&#42;1 | S/A | T/A&#42;1 | S/A | T/A&#42;1 | S/A | S/A&#42;1 | S/A&#42;1 | S/A | S/A | S/A | S/A | SPI NAND | EOL |
| PUYA | P25Q32SH | 32Mb | 4MB | 2.3V-3.6V | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | 注&#42;2 |
| PUYA | P25Q64SU-WXH-IR | 64Mb | 8MB | 1.65V-3.60V | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NOR | 注&#42;2 |
| ウィンボンド | W25Q12PWSSIM | 128Mb | 16MB | 1.65V~1.95V | S/A | S/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NOR | 注&#42;2 |
| ウィンボンド | W77Q128JWSIQ | 128Mビット | 16MB | 1.7V-1.95V | N/A | N/A | N/A | S/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | S/A | N/A | 安全なNOR | 注&#42;3 |
| MXIC | MX35LF4G24AD | 4Gb | 512MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NAND | 注&#42;4 |
| MXIC | MX35LF2G14AC-Z4I | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NAND | 注&#42;4 |
| MXIC | MX35LF2G24AD | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NAND | 注&#42;4 |
| MXIC | MX30UFXG2xAD | 2Gb | 256MB | 1.65V~1.95V | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NAND | 注&#42;4 |
| MXIC | MX35LF1G24AD | 1Gb | 128MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NAND | 注&#42;4 |
| ゼンテル | ANV1GCP0CLG | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;5 |
| HYF | HYF1GQ4UTXCAE | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;5 |
| YXSC | YX25G1E | 1Gb | 128MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;5 |
| GSTO | GSS01GSAM0 | 1Gb | 128MB | 2.7V-3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;5 |
| スカイハイ | S35ML02G3 | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;5 |
| ゼンテル | ANV2GCP0CLG | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;5 |
| YXSC | YX25G2E | 2Gb | 256MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;5 |
| ETRON | EM73D044VCE-H | 2Gb | 256MB | 2.7V~3.6V | N/A | N/A | N/A | N/A | T/A | N/A | N/A | N/A | S/A | N/A | S/A | T/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | SPI NAND | 注&#42;5 |
| スカイハイ | S35ML04G3 | 4Gb | 512MB | 2.7V~3.6V | N/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;5 |
| ゼンテル | ANV4GCP0CLG-BI | 4Gb | 512MB | 2.7V-3.6V | N/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | SPI NAND | 注&#42;5 |

## 公式リファレンス {#official-references}

[Rockchipレッドマイン](https://redmine.rock-chips.com/documents/46)

一部の Redmine リソースには、承認されたアカウントが必要です。このエディションは提供されたバージョンに基づいており、それが最新リリースであると主張するものではありません。

{% endraw %}
