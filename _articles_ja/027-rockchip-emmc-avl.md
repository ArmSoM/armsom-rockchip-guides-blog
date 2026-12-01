---
title: RockchipeMMCはベンダーリストを承認しました:フルデバイスとSoCマトリックス
description: 完全に編集可能なコンポーネント テーブル、オリジナルのステータス定義、ArmSoM ハードウェア選択に関する技術ノート。ボードレベルの検証が必要です。
translation_key: 027-rockchip-emmc-avl
slug: 027-rockchip-emmc-avl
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
- エムエムシー
- ハードウェア
keywords: RockchipeMMCはベンダーリストを承認しました:完全な装置およびSoCのマトリックス、ArmSoM、BSP
excerpt: 完全に編集可能なコンポーネント テーブル、オリジナルのステータス定義、ArmSoM ハードウェア選択に関する技術ノート。ボードレベルの検証が必要です。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# RockchipeMMCはベンダーリストを承認しました:フルデバイスとSoCマトリックス

<style>.article-content{overflow-wrap:anywhere}.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:20px 0}.article-content table{font-size:13px}.article-content th,.article-content td{white-space:nowrap}.article-content mark{background:#fff2a8;color:inherit}</style>

これは、ArmSoMプロジェクト用のプラットフォームレベルのコンポーネント選択リファレンスで、すべてのArmSoMボードで検証された交換可能な部品のリストではありません。 Sige7(RK3588)とCM5(RK3576)は、SOCの正確な列、回路図、ポップステッドBOM、パッケージ、パワーレール、ボードリビジョンを参照してください。 ボードレベルの信号の完全性および生産検証は必要とされます。 ソースは、ユニバーサルSDK/BSPまたはカーネルバージョンを指定しません。リリースされたBSP、ブートファームウェア、ドライバにマッチし、パート固有のノートをクリアします。 本記事ではハードウェアテストが行なわれず、ソースの状態や例はArmSoM測定ではありません。

出典: `Rockchip_EMMC_Approved_Vendor_List_Ver1.93.pdf`、V1.93。

中国語と英語のフォルダーで提供されるファイルはバイトが同一で、主に英語です。 3 つのエディションはすべて同じオリジナルの図を使用しています。個別の中国語の図はありません。表紙・法文・改訂履歴は省略しております。技術的な脚注は保持されます。

[ArmSoM Sige7](https://docs.armsom.org/armsom-sige7)・[ArmSoM CM5](https://docs.armsom.org/armsom-cm5)・[編集ノート](/docs/rockchip-avl-emmc/EDITORIAL-NOTES.md)

## 1. . このリストを読む方法 {#1-how-to-read-this-list}

ステータス シンボルは、ボードの自動承認ではなく、ソース検証の範囲を表します。空のセルは空のままです。それらをサポートとして解釈しないでください。部品番号、接尾辞、数量、プラットフォームのステータスは保持されます。 EOL は製品寿命の終了を意味します。 AUTO と IT は、新たに認定された資格ではなく、ソース ラベルとして保持されます。

| シンボル | この文書での意味 |
| --- | --- |
| √ | 十分にテストされており、適用可能であり、大量生産されています。 |
| T/A | 十分にテストされており、適用可能であり、大量生産の準備ができています。 |
| S/A | サンプルは信頼性テストに合格しました。量産前にはプラットフォームの互換性テストが依然として必要です。 |
| D/A | データシートに従って適用可能。サンプルはまだテストが必要です。 |
| N/A | 該当しません。 |

## 完全な互換性テーブル {#complete-compatibility-tables}

テーブルはトレーサビリティのためにソース ページごとに区切られており、短縮されません。水平にスクロールして、すべての SoC 列を表示します。重複するソース エントリは、競合する重複も含めて保持されます。

### ソースページ8 {#source-page-8}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ミクロン | MTFC16GAPALBH-IT | 128Gb MLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| ミクロン | MTFC32GAPALBH-IT | 128Gb MLC×2 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| ミクロン | MTFC64GAPALBH-IT | 128Gb MLC×4 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| ミクロン | MTFC128GAPALNS-IT | 128Gb MLC×8 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| ミクロン | MTFC64GAZAQHD-AAT | 128Gb MLC×4 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| ミクロン | MTFC64GBCAQTC-AAT | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| ミクロン | MTFC128GBCAQTC-AAT | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| ミクロン | MTFC128GBCAQTC-WT | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | WT |
| ミクロン | MTFC256GBCAQTC-WT | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | WT |
| ミクロン | MTFC64GBCAQTC-WT | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | WT |

### 出典9ページ {#source-page-9}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KIOXIA | THGBMHG6C1LBAIL | 64Gb MLC x1 | 8GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMHG7C1LBAIL | 128Gb MLC x1 | 16GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMHG7C2LBAIL | 64Gb MLC x2 | 16GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMHG8C4LBAIR | 64Gb MLC x4 | 32GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMHG9C4LBAIR | 128Gb MLC x4 | 64GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMHG8C2LBAIL | 128Gb MLC x2 | 32GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMNG5D1LBAIL | 32Gb MLC×1 | 4GB | 15nm | 5.0 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMJG6C1LBAIL | 64Gb MLC x1 | 8GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMJG7C1LBAIL | 128Gb MLC x1 | 16GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMJG8C2LBAIL | 128Gb MLC x2 | 32GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGAMRG7T13BAIL | 128Gb TLC x1 | 16GB | BICS3 | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMRG8T13BAIL | 256Gb TLC x1 | 32GB | BICS3 | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMRG9T23BAIL | 256Gb TLC x2 | 64GB | BICS3 | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMRT0T43BAIR | 256Gb TLC x4 | 128GB | BICS3 | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGBMJG8C4LBAU8 | 64Gb MLC x4 | 32GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGAMVG7T13BAIL | 128Gb TLC x1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMVG8T13BAIL | 256Gb TLC x1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMVG9T23BAIL | 256Gb TLC x2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMVT0T43BAIR | 256Gb TLC x4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGBMUG6C1LBAIL | 64Gb MLC x1 | 8GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGAMSG9T24BAIL | 256Gb TLC x2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMST0T24BAIL | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGBMTG5D1LBAIL | 32Gb MLC x1 | 4GB | 15nm | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| KIOXIA | THGBMJG7C2LBAU8 | 64Gb MLC x2 | 16GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | IT |  |
| KIOXIA | THGBMJG6C1LBAU7 | 64Gb MLC x1 | 8GB | 15nm | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |  |
| KIOXIA | THGAMST0T25BAIL | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMSG9T15BAIL | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |  |
| KIOXIA | THGAMVT1T83BAB5 | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V | AUTO |
| KIOXIA | THGAMVT0T43BAB8 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V | AUTO |
| KIOXIA | THGAMVG9T23BAB8 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V | AUTO |

### ソースページ10 {#source-page-10}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| サンディスク/WD | SDINBDG4-8GB(-B) | 64Gb MLC×1 | 8GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDG4-16GB(-B) | 64Gb MLC×2 | 16GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDG4-32GB(-B) | 64Gb MLC×4 | 32GB | 15nm | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA4-32GB | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| サンディスク/WD | SDINBDA4-64GB | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| サンディスク/WD | SDINBDG4-16GB-XI1 | 64Gb MLC×2 | 16GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| サンディスク/WD | SDINBDG4-32GB-XI1 | 64Gb MLC×4 | 32GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA6-16G(-I/XI) | 128Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA6-32G (-I/XI)の | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA6-64G (-I/XI) の | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA6-128G (-I/XI)の | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA6-256G (-I/XI) の | 256Gb TLC×8 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA2-16G | 128Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA6-16G-H | 128Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA6-32G-H | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA6-64G-H | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA4-64GB | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| サンディスク/WD | SDINBDA4-128G | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| サンディスク/WD | SDINBDA4-256G | 256Gb TLC×8 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| サンディスク/WD | SDINBDV4-128G | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| サンディスク/WD | SDINBDV4-256G | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| サンディスク/WD | SDINBDV4-64G(-P) | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| サンディスク/WD | SDINBDV4-32G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| サンディスク/WD | SDINBDA6-64G-ZA1 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA6-128G-ZA1 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA6-256G-ZA1 | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDJ4-8G | 64Gb MLC×1 | 8GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDJ4-16G | 64Gb MLC×2 | 16GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| サンディスク/WD | SDINBDA6-32G-ZA | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  | S/A | S/A |  |
| サンディスク/WD | SDINBDI4-64G | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |
| サンディスク/WD | SDINBDI4-128G | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V |

### ソースページ 11 {#source-page-11}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SKハイニックス | H26M51002KPR | 128Gb MLC x1 | 16GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SKハイニックス | H26M62002JPR | 128Gb MLC x2 | 32GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SKハイニックス | H26M74002HMR | 128Gb MLC x4 | 64GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |

### ソースページ 12 {#source-page-12}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| サムスン | KLM4G1FETE-B041 | 32Gb MLC×1 | 4GB | 14nm | 5.1 | 11 x 10 | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| サムスン | KLM8G1GETF-B041 | 64Gb MLC×1 | 8GB | 14nm | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | T/A | T/A | S/A | S/A | S/A |  |
| サムスン | KLMAG1JETD-B041 | 128Gb MLC×1 | 16GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | T/A | S/A | S/A | S/A |  |
| サムスン | KLMBG2JETD-B041 | 128Gb MLC×2 | 32GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | T/A | T/A | S/A | S/A | S/A |  |
| サムスン | KLMCG4JETD-B041 | 128Gb MLC×4 | 64GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | T/A | T/A | S/A | S/A | S/A |  |
| サムスン | KLMCG2UCTB-B041 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| サムスン | KLMDG4UCTB-B041 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| サムスン | KLMCG4JEUD-B04(Q/P) | 128Gb MLC×4 | 64GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| サムスン | KLMDG8JEUD-B04(Q/P) | 128Gb MLC×8 | 128GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| サムスン | KLMDG2RCTE-B041 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| サムスン | KLMCG1RCTE-B041 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| サムスン | KLMDG2RCTE-B041 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| サムスン | KLMEG4RCTE-B041 | 512Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| サムスン | KLMBG1UCTC-B041 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |

### 出典13ページ {#source-page-13}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| YMTC | YMEC6A2TB1A2C3 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC7A2TB2A2C3 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC8A2TB3A2C3 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC7B0TE1A2C3 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC8B0TE2A2C3 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC9B0TE3A2C3 | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC7C0TG1A2C3 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YMTC | YMEC8C0TG2A2C3 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| YMTC | YMEC9C0TG3A2C3 | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |

### ソースページ 14 {#source-page-14}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BIWIN | BWCMMQ511G08G | 64Gb MLC×1 | 8GB | 2D | 5.0 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTASC11P32G | 256Gb TLC×1 | 32GB | 3D | 5.0 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTAK611G16G | 128Gb MLC×1 | 16GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTAK411G32G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTASC21P64G | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | N/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTA1311X32G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTARV11X64G | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTA1321X64G | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTARJ11X32G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | T/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTARI11X32G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTARV21X128G | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTAKJ11X64G | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWCTAKJ21X128G | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWCTA1511X64G | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTAKJ41X256G | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWCMMQ511G08G(5.1) | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | T/A | T/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCMAQB11T08GI | 128Gb MLC×1 | 8GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | IT |
| BIWIN | BWCMARD11G04G | 32Gb MLC×1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTARJ21X64G | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| BIWIN | BWCTA0211X64G | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWCTAKC11X64G | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWEFMI032GN2RJ | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| BIWIN | BWCTAKL21X256G | 1TB TLC×2 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWEFMA128GN1KC | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | AUTO |
| BIWIN | BWCTAKL11X128G | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWCTAKL41X512G | 1Tb TLC x 4 | 512GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWEFMA064GN1KC | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| BIWIN | BWEFMI128GN223 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWEFMA008GN9RE | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| BIWIN | BWCTAQK11X32G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| BIWIN | BWEFMI064GN223 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | IT |
| BIWIN | BWCMAB811G04G | 32Gb MLC×1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |

### 出典15ページ {#source-page-15}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ダーファメモリー | EY3ST264GY3EA | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ダーファメモリー | EY2SM28GY3EA | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ダーファメモリー | EY3ST3128GY3EA | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ダーファメモリー | EY1ST132GY3EA | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ダーファメモリー | EY2SM316GY3EA | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ダーファメモリー | EY2SM14GY3EA | 32Gb MLC×1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| ダーファメモリー | EH1SM28GS4EA | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ダーファメモリー | EH2ST116GS4EA | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ダーファメモリー | EH2ST232GS4EA | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ダーファメモリー | EH2YT264GS4EA | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ダーファメモリー | EH2YT2128GS4EA | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |

### 出典16ページ {#source-page-16}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FORESEE | NCEMASLD-32G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | NCEMASLD-64G | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FSEIASLD-32G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | - |  | EOL |
| FORESEE | FEMDRW032G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN004G-58A42 | 32Gb MLC×1 | 4GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN008G-08A39 | 64Gb MLC×1 | 8GB | 14nm | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRW064G-88A19 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRW032G-88A19 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN016G-58A43 | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN032G-58k73 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN064G-58k72 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN128G-58k72 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FSEIASLD-64G | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | - |  | EOL |
| FORESEE | FSEIASLD-128G | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | - |  | EOL |
| FORESEE | FEMDRM016G-58A43 | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | - |  | EOL |
| FORESEE | FEMDRW008G-88A37 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN032G-A3A55 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN064G-A3A56 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |  |
| FORESEE | FEMDNN008G-58A39 | 64Gb MLC×1 | 8GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | NCEMASLD-128 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN256G-A3A44 | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN064G-A3A44 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRW016G-88A43 | 128Gb MLC×1 | 16GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRM008G-58A39 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | - |  | EOL |
| FORESEE | FEMDRW008G-88A39 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRM016G-88A43 | 128Gb MLC×1 | 16GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN032G-58A46 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | N/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN064G-58A44 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN128G-A3A44 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN128G-A3A56 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |  |
| FORESEE | FEMDRM032G-A3A55 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | - |  | EOL |
| FORESEE | FEMDRW128G-88A19 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN016G-58A46 | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN008G-A3A55 | 256Gb TLC×1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN016G-A3A55 | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRM016G-A3A55 | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRM008G-A3A55 | 256Gb TLC×1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | - | IT | EOL |
| FORESEE | FEMDRM064G-A3A56 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | - | IT | EOL |
| FORESEE | FEMDNN256G-A3A56 | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |  |

### ソースページ 17 {#source-page-17}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FORESEE | FEMDME016G-A8A43 | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | AUTO |  |
| FORESEE | FEMDRM128G-A3A56 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | - | IT | EOL |
| FORESEE | FEMDME008G-A8A43 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | AUTO |  |
| FORESEE | FEMDNN032G-C9A55 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN064G-A3A55 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |  |
| FORESEE | FEMDNN512G-A3A56 | 512Gb TLC×8 | 512GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN064G-A3V01 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN128G-A3V01 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN256G-A3V01 | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |  |
| FORESEE | FEMDNN128G-C9C76 | 1024Gb QLC x1 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  | 注&#42;1 |
| FORESEE | FEMDNN008G-C9A39 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN016G-C9A43 | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDNN256G-C9C76 | 1024Gb QLC x2 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  | 注&#42;1 |
| FORESEE | FEMDNN512G-C9C76 | 1024Gb QLC x4 | 512GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  | 注&#42;1 |
| FORESEE | FEMJNM032G-58C29 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| FORESEE | FEMDRE032G-D8A43 | 128Gb MLC×2 | 32GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT | 注&#42;2 |
| FORESEE | FEMDNN064G-C9A61 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  | 注&#42;2 |
| FORESEE | FEMDNN128G-C9A61 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  | 注&#42;2 |
| FORESEE | FEMDNN256G-C9A61 | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  | 注&#42;2 |
| FORESEE | FEMDNN128G-C9A92 | 1Tb TLC x1 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |  |
| FORESEE | FEMDNN256G-C9A92 | 1Tb TLC x2 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |  |
| FORESEE | FEMDME064G-D8H09 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |  |
| ISOCOM | MEMA016G-M0T00 | 128Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| ISOCOM | MEMA032G-M0D01 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| ISOCOM | MEMDNN032G-M1S07 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| ISOCOM | MEMDNN064G-M1D03 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |

### 出典18ページ {#source-page-18}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HIKSEMI | HSEMSBS2S2B32G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSBS2D2B64G | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSBS3S2B08G | 64Gb MLC×1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSDS6S2B32G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSDS7S2B64G | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSES2S2B16G | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSDS7D2B128G | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSDS7F2B256G | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMSDW5D2B128G | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| HIKSEMI | HSEMTCY2S2B8GG | pSLC | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |
| HIKSEMI | HSEMSCS2F2B128G | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| HIKSEMI | HSEMTEY2S2B16GG | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| HIKSEMI | HSEMTCY2S2B32GG | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| HIKSEMI | HSEMTCY2D2B64GG | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| HIKSEMI | HSEMSBS4S2B04G | 32Gb MLC×1 | 4GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HG-EMC032-N1110 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HG-EMC064-N1110 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HG-EMC032-N1510 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HG-EMC064-N1510 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HG-EMC128-N1510 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HG-EMC008-N1110 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HAH11-1280BRAA | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| HOSIN | HAC21-2560BSAC | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| HOSIN | HAC21-64G0BSAC | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| HOSIN | HAC10-32G0BRAC | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |

### 出典19ページ {#source-page-19}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| キングストン | EMMC32G-T527 | 64Gb TLC×4 | 32GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A |  |
| キングストン | EMMC16G-TB28 | 128Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC32G-TA28 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC64G-TA28 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC08G-MB29 | 64Gb MLC×1 | 8GB | 15nm | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC04G-MK27 | 32Gb MLC×1 | 4GB | 15nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A |  |
| キングストン | EMMC32G-TX29 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A |  |
| キングストン | EMMC64G-TX29 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC128G-TX29 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC16G-TB29 | 128Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC08G-ML36 | 64Gb MLC×1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC32G-TJ30 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC128-TA29 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC64G-TJ30 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC64G-TY29 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| キングストン | EMMC128-TY29 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| キングストン | EMMC256-TY29 | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| キングストン | EMMC32G-PJ30 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC16G-PJ30 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC128-TM30 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC64G-TM30 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC64G-IY29 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | WT |
| キングストン | EMMC08G-MV36 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC16G-WW28 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | WT |
| キングストン | EMMC08G-WV28 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | WT |
| キングストン | EMMC16G-MW28 | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC04G-MT32 | 32Gb MLC×1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| キングストン | EMMC32G-TS0A | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |

### ソースページ 20 {#source-page-20}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KOWIN | KAS03111 | 64Gb MLC×1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KAS04111 | 32Gb MLC×1 | 4GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASA6211 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASA7211 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASG5111 | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASC6311 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASD7311 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASH6311 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASJ7311 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASJ8311 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASG511D | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KAS0311D | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASK62T1 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| KOWIN | KASW7311 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| KOWIN | KASW8311 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |
| KONSEMI | KS81AAB0 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |
| KONSEMI | KS81AAC0 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| KONSEMI | KS81AAD0 | 1Tb TLC×1 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| KONSEMI | KS81AA80 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |

### ソースページ 21 {#source-page-21}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PHISON | PTE4A0YJ-32GE | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0YJ-64GE | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0YJ-X28E | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PNE5A0YG-08GE | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PSE6A0SL-08GE | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |
| PHISON | PTE7A0YJ-32GE | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE7A0YJ-64GE | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0TN-64GE | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0TN-X28E | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0TN-X56E | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE7A0YJ-16GE | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4ABTE-X28X | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| PHISON | PSE2A0SL-08GI | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| PHISON | PTE8A0HR-64GE | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| PHISON | PTE8A0HR-X28E | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE8A0HR-X56E | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE7AAMI-32GI | 256Gb TLC×2 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| PHISON | PTE7ABTO-X56X | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| PHISON | PTE4A0SP-32GE | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0SP-16GE | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE8A0HR-X12E | 512Gb TLC×8 | 512GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| PHISON | PSE2A0SL-08GI | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | IT |
| PHISON | PTE7ABTO-64GX | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| PHISON | PTE7ABTO-X28X | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | AUTO |
| PHISON | PTE7ABTO-X28A | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | AUTO |
| PHISON | PTE4A0TE-32GE | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0YU-64GE | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| PHISON | PTE4A0TE-16GE | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4A0YU-32GE | 512Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| PHISON | PTE4ABTE-32GX | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| コアストレージ | CAD04-32G0BRAC | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| コアストレージ | CAD04-64G0BRAC | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |

### ソースページ 22 {#source-page-22}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SCY | E32GDSAA1ABE00 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E08GDSGF1ABE00 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E16GDH8D1ABE00 | 128Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E32GCYNB1ABE00 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E128BSAA4ABE00 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E128BIB64ABE00 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E64GDSAA2ABE00 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E64GCSAF2ABE00 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E32GCSAF1ABE00 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E32GCSAB1ABE00 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E64GCSAH1ABE00 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| SCY | E128CYNT2ABE00 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| SCY | E64GCYNT1ABE00 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| SCY | E04GDML31ABE00 | 32Gb MLC×1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E64GCSAG1ABE00 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| SCY | E128CSAG2ABE00 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| SCY | E16GCSAB1ABE00 | 128Gb MLC×1 | 16GB | 14nm | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E256CSAG4ABE00 | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| SCY | E16GCYNB1ABE00 | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| SCY | E128GCM7T2ABE00 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| SCY | E64GCM7T1ABE00 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E256CDK52ABE00 | 1TB TLC×2 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| SCY | E64GCH9T1ABE00 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| SCY | E128CSV81ABE00 | 1Tb TLC×1 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| SCY | E256CSV82ABE00 | 1TB TLC×2 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A |  |
| SCY | E128CYNE2ABE00 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| SCY | E512CSV84ABE00 | 1Tb TLC x 4 | 512GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| SCY | E64GCYNE1ABE00 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |
| SMI | SM662PACBE | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| SMI | SM662PBEBFSTV303 | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| SMI | SM662PBDBFSTV303 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| SMI | SM662PBB-C6V | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| SMI | SM662PE8-C4V | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |
| SMI | SM662PEA-C4V | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |

### 出典23ページ {#source-page-23}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| シリコンゴー | SGM8000C-S27B8G | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8000C-S21BAG | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8000C-S03BBG | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | N/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8100C-Y02BBG | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8100C-Y02BCG | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8000C-S03BCG | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8100C-Y02DDG | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8100C-S36BCG | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| シリコンゴー | SGM8100C-S36BDG | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8000C-S30B4G | 32Gb MLC×1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | N/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8005I-S21B8G | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8100C-S32BBG | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8103I-S36BBG | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8000I-S27B8G | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| シリコンゴー | SGM8103J-S36DDG | pMLC | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| シリコンゴー | SGM8103I-S36BCG | pMLC | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |
| シリコンゴー | SGM8000I-S27B8G | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| シリコンゴー | SGM8200C-Y18BDG | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |
| シリコンゴー | SGM8200C-Y18BCG | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8200C-S32BBG | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| シリコンゴー | SGM8000J-S21BAG | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | AUTO |
| シリコンゴー | SGM8000J-S21BBG | 128Gb MLC×2 | 32GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | AUTO |
| シリコンゴー | SGM8105I-Y02B8G | pSLC | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| シリコンゴー | SGM8105I-Y02BAG | pSLC | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| シリコンゴー | SGM8002I-S21BAG | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |
| シリコンゴー | SGM8002J-S21BAG | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | AUTO |
| シリコンゴー | SGM8000I-S21DCG | 128Gb MLC×4 | 64GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| シリコンゴー | SGM8205I-Y18BAG | pSLC | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| シリコンゴー | SGM8200I-Y18BCG | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | IT |

### ソースページ 24 {#source-page-24}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GOKE | XPA72EA0E-008 | 64Gb MLC×1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| GOKE | XPB73EA0E-032 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| GOKE | XPB73EA0E-064 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| GOKE | XPB73EA0E-128 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| GOKE | XSE75EA0E-064 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| GOKE | XSE75EA0E-128 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| GOKE | XPE72EA0I-008 | 64Gb MLC×1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | IT |
| GOKE | XPE76EA0I-008 | 32Gb SLC×2 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | IT |
| GOKE | XPE72EA0I-016 | 64Gb MLC×2 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| XITC | XSC75EA0E-064 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| XITC | XSC75EA0E-128 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| XITC | XPA72EA0I-008 | 64Gb MLC×1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | IT |
| XITC | XPA72EA0I-016 | 64Gb MLC×2 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| XITC | XPF73EA0I-032 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| XITC | XPF73EA0I-064 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A | IT |
| XITC | XPF73EA0E-032 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| XITC | XPF73EA0I-128 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A | IT |
| XITC | XPF73EA0E-064 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| XITC | XPF73EA0E-128 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| XITC | XPA76EA0I-008 | 64Gb MLC×1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| XITC | XPF79EA0I-032 | 256Gb TLC×4 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| XITC | XPF79EA0I-016 | 256Gb TLC×2 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| XITC | XPF79EA0I-008 | 256Gb TLC×1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |

### 出典25ページ {#source-page-25}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| レイソン | RS70B32G4Y01F | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| レイソン | RS70B08G3S03F | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| アートメム | AT70B16G3Y02F | 64Gb MLC×2 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | WT |
| アートメム | AT70B08G3Y02F | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | WT |
| レイソン | RS70B16G4S10F | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| アートメム | AT70B32G3S10F | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | WT |
| レイソン | RS70B32G4S10F | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| レイソン | RS70B64G4S09F | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| レイソン | RS70BT7G4S09F | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| レイソン | RS70B32G4S15G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |
| レイソン | RS70B64G4S16G | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| レイソン | RS70BT7G4S16G | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| アートメム | AT70B08G3Y02F2 | 64Gb MLC×2 | 8GB | pSLC | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | WT |
| レイソン | RS70B16G4S15G | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| レイソン | RS70B64G4M08G | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| レイソン | RS70BT7G4M08G | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| レイソン | RS70BT8G4M08G | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| アートメム | AT70B16G3Y06G | pSLC | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |
| レイソン | RS70B64G4M05G | RS70B64G4M0581G | 2Gb TLC | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A |  |

### 出典26ページ {#source-page-26}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DBTC | D064G1YTCD-E00 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| DBTC | D032G1YTCD-E00 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| DBTC | D032S0S6CD-E00 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| DBTC | D016S0S2CD-E00 | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| DBTC | D016S0S5CD-E00 | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| DBTC | D016C1YJCD-E00 | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D032A2YJCD-E00 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D016A2YJCD-E00 | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D032C1YJCD-E00 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D064S0S6CD-E00 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D128S0S6CD-E00 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D008A2SACD-E00 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| DBTC | D064P2S5CD-E00 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| DBTC | D128P2S5CD-E00 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| ESMT | FC51L08SFY3A | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| ESMT | FC51J16SJTS1SA | pSLC | 16GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| ESMT | FC51J32SJTS1A | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ESMT | FC51J08SJTS1SA | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| ESMT | FC51J32SJTS2A | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| ESSENCORE | ENEAGQ8BE1MR-H9 | 128Gb MLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| ESSENCORE | ENECGQ8BE1MR-HL | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ESSENCORE | ENEDGQ8BE7MR-HL | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| エクアセンド | ESEMSA032GYBG | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |

### 出典27ページ {#source-page-27}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EOREX | EMMF5BB-008GC | 3D TLC×1 | 8GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | - | HS200 | EOL |
| EOREX | EMMF5BB-016GC | 128Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | - | HS200 | EOL |
| EOREX | EMMF5BA-032GC | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | - | HS200 | EOL |
| エトロン | EM74M08LVAGA-H | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| エトロン | EM74K08LVAGA-H | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| グリーンリアント | 85VM1016T-T-W-B1YE | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| グリーンリアント | 85VM1032C-M-I-BZYE | 128Gb MLC×2 | 32GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| グリーンリアント | 85VM1032T-T-W-B1YE | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| ジースター | GSE51BMS8GL | 64Gb MLC×1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  | EOL |
| ジースター | GSE5ABTS16GX | 128Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  | EOL |
| ジースター | GSE5ABTS32GX | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  | EOL |
| ISSI | IS21ES16G-JCLI | 128Gb MLC×1 | 16GB | 2D | 5.0 | 11.5 x 13 | S/A | T/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  | EOL |
| ISSI | IS21ES08GA-JCLI | 64Gb MLC×1 | 8GB | 2D | 5.0 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  | EOL |
| ISSI | IS22TF128G-JCLA (1/2) の | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | AUTO |  |
| ISSI | IS21TF32G-JCLI | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |  |
| ISSI | IS22EF16G-JCLA2 | 64Gb MLC×2 | 16GB | 2D | 5.1 | 11.5 x 13 | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | AUTO |  |
| ISSI | IS21EF04GP-JCLI | 64Gb MLC×1 | 4GB | pSLC | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |  |
| ISSI | IS21EF16G-JCLI | 64Gb MLC×2 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |  |
| ISSI | IS21EF08G-JCLI | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |  |
| JSC | MC08AUA2ASAEA | 64Gb MLC×1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| JSC | MC04AUM1ASAEA | 32Gb MLC×1 | 4GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| JSC | MC08AUM1ASAEA | 64Gb MLC×1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |

### 出典28ページ {#source-page-28}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| キムティゴ | KM310MY1032GxA | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| キムティゴ | KM3MA5032G-A00W | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| キムティゴ | KM3MA6064G | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| キムティゴ | KM3MA6128G | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| メイソンセミ | NPE1A051-032G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| メイソンセミ | NPE1A021-064G | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| メイソンセミ | NPE1A021-128G | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| メイソンセミ | NPE1A091-128G | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| メイソンセミ | NPE1A091-256G | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| メイソンセミ | NPE1A051-064G | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| メイソンセミ | NPE1A051-128G | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| メイソンセミ | NPE1A0A1-032G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| メイソンセミ | NPE1A111-064G | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| ストレージ | MIE3032CH7CC | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ストレージ | MIE3064CH7CC | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ストレージ | MPE3008EH7CC | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| ストレージ | MIE3128CH7CC | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| ストレージ | MWE3032CH7CC | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| ストレージ | MWE3064CH7CC | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| ストレージ | MPE3016EH7CC | 64Gb MLC×2 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| ストレージ | MWE3016CH7 | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| ストレージ | MWE3128CH7 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| ストレージ | MA33256CWG | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| MMY | MME2720G1IA37UB | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| MMY | MME2720H1IA37UB | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| MMY | MME5001G1DH07DA | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| MMY | MME5001G1SH07DA | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |

### ソースページ 29 {#source-page-29}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 | 追加の注意事項 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MXIC | MX52LM08A11XV | 32Gb MLC×2 | 8GB |  | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| MXIC | MX52LM04A11XV | 32Gb MLC×1 | 4GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| MXIC | MX52LM08A11XV | 32Gb MLC×2 | 8GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| ナノウェル | NW-EM064G-S06M0 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| ナノウェル | NW-EM008G-S09D1 | 64Gb MLC×1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |  |
| ナノウェル | NW-EM128G-S06M0 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| ナノウェル | NW-EM032G-S05M0 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| ネタック | NE8GSFY1SBAC-MN00 | 64Gb MLC×1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| ネタック | NEBGS6S2SBAC-MN00 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |  |
| ネタック | NECGS6S2SBAC-MN00 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| スカイハイ | S40FC004C1B1C00000 | 32Gb MLC×1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| スカイハイ | S40FC004C1B1I00000 | 32Gb MLC×1 | 4GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | IT |  |
| スカイハイ | S40FC008C3B1I00000 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |  |
| スカイハイ | S40FC016C3B1I00000 | 128Gb MLC×1 | 16GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | VCCQ : 1.8V | IT |
| SINKER | EMC032TYD-X1PWA | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| SWISSBIT | EM256GB1ED118H111 | 256Gb TLC×8 | 256GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |  |
| TOPDISK | A121-16G | 128Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  | EOL |
| TOPDISK | A132-32G | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | N/A | N/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  | EOL |

### 出典30ページ {#source-page-30}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UDSTORE | UEMDGS23T0 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| UDSTORE | UEMCGS23T0 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMBG104T10-A0S5 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEM8G124M10-A0S5 | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| UDSTORE | UEMAGS23S0 | 128Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| UDSTORE | UEMBGS23T0 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMEG101T10-A0S5 | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMCG101T10-A0S5 | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| UDSTORE | UEMFGS03S0A | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| UDSTORE | UEMDGS03S0A | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| UDSTORE | UEMCGS03S0A | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMBG101T10-A0S5 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMEG105T10-A8S5 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEM8G124M10-A0W5DT | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| TWSC | TEMBG104T10-A0W5DT | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| TWSC | TEMCG102T10-A0S5 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEMEG102T10-A0S5 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEMAGB09T11-A0W5DP | pSLC | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| TWSC | TEMFG105T10-A0S5 | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEMBG101T30-A0S5 | 512Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMAG104T10-A0S5 | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| TWSC | TEMCG101T30-A0S5 | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEMEG101T30-A0S5 | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| TWSC | TEMFG101T30-A0S5 | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| UNIC | UNMEN05GC1C31AS | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | T/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| UNIC | UNMEN06GC2C31AS | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| UNIC | UNMEN07GC4C31BS | 256Gb TLC×4 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |

### 出典31ページ {#source-page-31}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ユニオンメモリー | RETMHSK64GSBB | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| XINCUN | XC08MAAJ-NT | 64Gb MLC×1 | 8GB | 2D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| XINCUN | XC32MAAJ-NTS | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| XTX | XT28EG16GA4YJECGA | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| XTX | XT28EG16GA3MIEIGA | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | T/A | S/A | S/A |  |
| XTX | XT28EG08GA1SLECGA | 64Gb MLC×1 | 8GB |  | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| XTX | XT28EG32GA4YJECGA | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| XTX | XT28EG64GA2TNECGA | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| XTX | XT28EG32GA3MIEIGA | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | IT |
| XTX | XT28EG64GA2YUECGA | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| XTX | XT28EG32GA2YUECGA | 512Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |

### 出典32ページ {#source-page-32}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | パッケージサイズ(mm) | RK328X | RV1126 RV1109 RV1126B | RK3528 | RK3562 | RK3368 RK3368H RKPX5 | RK3308 | RV1106 RV1103 | RK3399/RK3399PRO | RKPX30 RK3326 RK3358 | RK3568 RK3566 | RK3588 | RK3328 RK3228H | RK3576 | RV1108 RV1107 | RK3506 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| YOTTAWIN | DYE032GFTC1 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| YOTTAWIN | DYE064GFTI | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| YOTTAWIN | DYE128GFTI | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSAG2PX-BC | 128Gb MLC×1 | 16GB | 3D | 5.0 | 11.5 x 13 | S/A | S/A | N/A | N/A | S/A | S/A | S/A | S/A | S/A | T/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSBG6PX-AE | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSAG6PX-AE | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSCG6PX-AE | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSDG6PX-AE | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | T/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSCG6PX-AJ | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSAG6PE-AE | 256Gb TLC×1 | 16GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| YXSC | YXSBG6PE-AE | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | IT |
| YXSC | YXSCG6PE-AJ | 256Gb TLC×2 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSEG6PX-AK | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSDG6PX-AK | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSCG6PX-AK | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A |  |
| YXSC | YXSCG6PE-AK | 512Gb TLC×1 | 64GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | IT |
| YXSC | YXSDG6PE-AK | 512Gb TLC×2 | 128GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | IT |
| YXSC | YXSEG6PE-AK | 512Gb TLC×4 | 256GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | IT |
| ZBIT | ZBEM32G03RIF1 | 256Gb TLC×1 | 32GB | 3D | 5.1 | 11.5 x 13 | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | S/A | T/A | S/A | S/A | S/A | S/A | S/A |  |

## 公式リファレンス {#official-references}

[Rockchipレッドマイン](https://redmine.rock-chips.com/documents/50)

一部の Redmine リソースには、承認されたアカウントが必要です。このエディションは提供されたバージョンに基づいており、それが最新リリースであると主張するものではありません。

{% endraw %}
