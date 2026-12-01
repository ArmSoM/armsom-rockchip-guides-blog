---
title: 'Rockchip UFS 承認ベンダーリスト: RK3576 デバイス選択参照'
description: 完全に編集可能なコンポーネント テーブル、オリジナルのステータス定義、ArmSoM ハードウェア選択に関する技術ノート。ボードレベルの検証が必要です。
translation_key: 030-rockchip-ufs-avl
slug: 030-rockchip-ufs-avl
lang: ja
date: '2026-10-15'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: storage
products: []
tags:
- Rockchip
- AVL
- ufs
- ハードウェア
keywords: 'Rockchip UFS 承認ベンダーリスト: RK3576 デバイス選択参照、ArmSoM、BSP'
excerpt: 完全に編集可能なコンポーネント テーブル、オリジナルのステータス定義、ArmSoM ハードウェア選択に関する技術ノート。ボードレベルの検証が必要です。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip UFS 承認ベンダーリスト: RK3576 デバイス選択参照

<style>.article-content{overflow-wrap:anywhere}.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:20px 0}.article-content table{font-size:13px}.article-content th,.article-content td{white-space:nowrap}.article-content mark{background:#fff2a8;color:inherit}</style>

これは、ArmSoMプロジェクト用のプラットフォームレベルのコンポーネント選択リファレンスで、すべてのArmSoMボードで検証された交換可能な部品のリストではありません。 Sige7(RK3588)とCM5(RK3576)は、SOCの正確な列、回路図、ポップステッドBOM、パッケージ、パワーレール、ボードリビジョンを参照してください。 ボードレベルの信号の完全性および生産検証は必要とされます。 ソースは、ユニバーサルSDK/BSPまたはカーネルバージョンを指定しません。リリースされたBSP、ブートファームウェア、ドライバにマッチし、パート固有のノートをクリアします。 本記事ではハードウェアテストが行なわれず、ソースの状態や例はArmSoM測定ではありません。

このUFSリストにはRK3576カラムのみが含まれています。 CM5はRK3576を使用していますが、その文書化されたオンボードストレージはeMMCです。 リストはCM5またはRK3588ボード上のUFSサポートで使用可能なUFSインターフェイスを確立していません。 回路図とBSPサポートが検証されるまで、カスタムRK3576ハードウェアのリファレンスとしてそれを処理します。

出典: `Rockchip_UFS_Approved_Vendor_List_Ver1.04.pdf`、V1.04。

中国語と英語のフォルダーで提供されるファイルはバイトが同一で、主に英語です。 3 つのエディションはすべて同じオリジナルの図を使用しています。個別の中国語の図はありません。表紙・法文・改訂履歴は省略しております。技術的な脚注は保持されます。

[ArmSoM Sige7](https://docs.armsom.org/armsom-sige7)・[ArmSoM CM5](https://docs.armsom.org/armsom-cm5)・[編集ノート](/docs/rockchip-avl-ufs/EDITORIAL-NOTES.md)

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

### ソースページ 4 {#source-page-4}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | VCC（V） | VCCQ（V） | VCCQ2 （V） | 温度(℃) | RK3576 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KIOXIA | THGJFGT2T85BAB5 | 512Gb TLC×8 | 512GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -40/105 | T/A | AUTO |
| KIOXIA | THGJFGT1T45BAB8 | 512Gb TLC×4 | 256GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -40/105 | T/A | AUTO |
| KIOXIA | THGJFGT0T25BAB8 | 512Gb TLC×2 | 128GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -40/105 | T/A | AUTO |
| KIOXIA | THGJFGG9T15BAB8 | 512Gb TLC×1 | 64GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -40/105 | T/A | AUTO |
| KIOXIA | THGJFGT1E45BAIL | 512Gb TLC×4 | 256GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -25/85 | T/A |  |
| KIOXIA | THGJFGT2T85BAIR | 512Gb TLC×8 | 512GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -25/85 | T/A |  |

### ソースページ5 {#source-page-5}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | VCC（V） | VCCQ（V） | VCCQ2 （V） | 温度(℃) | RK3576 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MICRON | MTFC64GAZAOTD-AIT | 256Gb TLC×2 | 64GB | 3D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| MICRON | MTFC128GAZAOTD-AIT | 256Gb TLC×4 | 128GB | 3D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| MICRON | MTFC256GAZAOTD-AIT | 256Gb TLC×8 | 256GB | 3D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| MICRON | MTFC128GBCAVHF-WT | 512Gb TLC×2 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| MICRON | MTFC128GBCAVTC-AAT | 512Gb TLC×2 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |
| MICRON | MTFC256GBCAVTC-AAT | 512Gb TLC×4 | 256GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |
| MICRON | MTFC256GBEAXHF-WT | 512Gb TLC×4 | 256GB | 3D | 4.0 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| MICRON | MTFC128GBCAYAL-AAT | 512Gb TLC×2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| MICRON | MTFC256GBCAYAL-AAT | 512Gb TLC×4 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |

### ソースページ6 {#source-page-6}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | VCC（V） | VCCQ（V） | VCCQ2 （V） | 温度(℃) | RK3576 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SAMSUNG | KLUDG4UHGC-B0E1 | 512Gb TLC×2 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| SAMSUNG | KLUCG2U1DC-B0F1 | 512Gb TLC×1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | D/A |  |
| SAMSUNG | KLUDG2R1DE-B0F1 | 512Gb TLC×2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | D/A |  |
| SAMSUNG | KLUEG4R1DE-B0F1 | 512Gb TLC×4 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | D/A |  |
| SAMSUNG | KLUCG4J1ZD-C0CQ | 128Gb MLC×4 | 64GB | 2D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| SAMSUNG | KLUDG8J1ZD-C0CQ | 128Gb MLC×8 | 128GB | 2D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| SAMSUNG | KLUDG4UHYB-B0EQ | 256Gb TLC×4 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |
| SAMSUNG | KLUEG8UHYB-B0EQ | 256Gb TLC 8 4 | 256GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |
| SAMSUNG | KLUCG1R1JF-C0F1 | 512Gb TLC×1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| SAMSUNG | KLUDG2R1JF-C0F1 | 512Gb TLC×2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| SAMSUNG | KLUEG2N1JB-C0F1 | 1TB TLC×2 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| SAMSUNG | KLUFG4N1JB-C0F1 | 1Tb TLC x 4 | 512GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | D/A |  |
| SAMSUNG | KLUDG2R1VF-B0FQ | 512Gb TLC×2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A | AUTO |
| SAMSUNG | KLUCG1R1VF-B0FQ | 512Gb TLC×1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A | AUTO |
| SAMSUNG | KLUBG1R1VF-B0FQ | 512Gb TLC×1 | 32GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A | AUTO |

### ソースページ 7 {#source-page-7}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | VCC（V） | VCCQ（V） | VCCQ2 （V） | 温度(℃) | RK3576 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| WD | SDINFDQ6-256G-ZA | 512Gb TLC×4 | 256GB | 3D | 3.1 | 2.5/3.3 | 1.2 | - | -45/85 | T/A | AUTO |

### ソースページ8 {#source-page-8}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | VCC（V） | VCCQ（V） | VCCQ2 （V） | 温度(℃) | RK3576 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| YMTC | YMUS8B4TF1D1C1 | 512Gb TLC×2 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | D/A |  |
| YMTC | YMUS9B4TF2D1C1 | 512Gb TLC×4 | 256GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| YMTC | YMUSAB4TF3D1C1 | 512Gb TLC×8 | 512GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| YMTC | YMUS7B2TE1A2C1 | 512Gb TLC×1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| YMTC | YMUS8B2TE2A2C1 | 512Gb TLC×2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | D/A |  |
| YMTC | YMUS9B2TE3A2C1 | 512Gb TLC×4 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| YMTC | YMUS8B5TH1A1C1 | 1Tb TLC×1 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| YMTC | YMUS9B5TH2A1C1 | 1TB TLC×2 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| YMTC | YMUSAB5TH3A1C1 | 1Tb TLC x 4 | 512GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

### 出典9ページ {#source-page-9}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | VCC（V） | VCCQ（V） | VCCQ2 （V） | 温度(℃) | RK3576 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BIWIN | BWU3AKC26C128G | 512Gb TLC×2 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| BIWIN | BWU3AKC46C256G | 512Gb TLC×4 | 256GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| BIWIN | BWU2A0526B128G | 512Gb TLC×2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| BIWIN | BWU2A0516B064G | 512Gb TLC×1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

### ソースページ10 {#source-page-10}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | VCC（V） | VCCQ（V） | VCCQ2 （V） | 温度(℃) | RK3576 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FORESEE | FEUDME064G-B8A19 | 512Gb TLC×1 | 64GB | 3D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| FORESEE | FEUDME128G-B8A19 | 512Gb TLC×2 | 128GB | 3D | 2.1 | 3.3 | - | 1.8 | -40/105 | T/A | AUTO |
| FORESEE | FEUDME256G-C8H09 | 512Gb TLC×4 | 256GB | 3D | 3.1 | 2.5 | 1.2 |  | -40/105 | T/A | AUTO |
| FORESEE | FEUDNN064G-C2G07 | 512Gb TLC×1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| FORESEE | FEUDNN128G-C2G07 | 512Gb TLC×2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| FORESEE | FEUDNN256G-C2G07 | 512Gb TLC×4 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| FORESEE | FEUDNN512G-C2G07 | 512Gb TLC×8 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

### ソースページ 11 {#source-page-11}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | VCC（V） | VCCQ（V） | VCCQ2 （V） | 温度(℃) | RK3576 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HOSIN | HBE3-1280CHAA | 512Gb TLC×2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

### ソースページ 12 {#source-page-12}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | VCC（V） | VCCQ（V） | VCCQ2 （V） | 温度(℃) | RK3576 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| キングストン | UFS256-CY14 | 512Gb TLC×4 | 256GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| キングストン | UFS128-CY14 | 512Gb TLC×2 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -25/85 | T/A |  |
| キングストン | UFS256-TY7B | 512Gb TLC×4 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| キングストン | UFS128-TY7B | 512Gb TLC×2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

### 出典13ページ {#source-page-13}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | VCC（V） | VCCQ（V） | VCCQ2 （V） | 温度(℃) | RK3576 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PHISON | PSUF22H17-B064SS | 512Gb TLC×1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| PHISON | PSUF22H17-B128SS | 512Gb TLC×2 | 128GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |
| PHISON | PSUF22H17-B256SS | 512Gb TLC×4 | 256GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

### ソースページ 14 {#source-page-14}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | VCC（V） | VCCQ（V） | VCCQ2 （V） | 温度(℃) | RK3576 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SMI | SM671PBD-C8V | 1Tb TLC×1 | 128GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |
| SMI | SM671PBE-C8V | 1TB TLC×2 | 256GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |
| SMI | SM671PBF-C8V | 1Tb TLC x 4 | 512GB | 3D | 3.1 | 2.5 | 1.2 | - | -40/105 | T/A | AUTO |

### 出典15ページ {#source-page-15}

| メーカー | 部品番号 | デバイスサイズ (ビット) | バイトサイズ | プロセス | バージョン | VCC（V） | VCCQ（V） | VCCQ2 （V） | 温度(℃) | RK3576 | 備考 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| レイソン | RS80A64G4M05B | 512Gb TLC×1 | 64GB | 3D | 2.2 | 3.3 | - | 1.8 | -25/85 | T/A |  |

## 公式リファレンス {#official-references}

[Rockchipレッドマイン](https://redmine.rock-chips.com/documents/50)

一部の Redmine リソースには、承認されたアカウントが必要です。このエディションは提供されたバージョンに基づいており、それが最新リリースであると主張するものではありません。

{% endraw %}
