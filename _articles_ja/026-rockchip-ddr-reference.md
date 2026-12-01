---
title: 'Rockchip DDR リファレンス ベンダー リスト: フル マトリックスとアプリケーション ノート'
description: 完全に編集可能なコンポーネント テーブル、オリジナルのステータス定義、ArmSoM ハードウェア選択に関する技術ノート。ボードレベルの検証が必要です。
translation_key: 026-rockchip-ddr-reference
slug: 026-rockchip-ddr-reference
lang: ja
date: '2026-10-15'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: production
products:
- Sige7
- CM5
tags:
- Rockchip
- AVL
- DDR リファレンス
- ハードウェア
keywords: 'Rockchip DDR リファレンス ベンダー リスト: フル マトリックスとアプリケーション ノート、ArmSoM、BSP'
excerpt: 完全に編集可能なコンポーネント テーブル、オリジナルのステータス定義、ArmSoM ハードウェア選択に関する技術ノート。ボードレベルの検証が必要です。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}
# Rockchip DDR リファレンス ベンダー リスト: フル マトリックスとアプリケーション ノート

<style>.article-content{overflow-wrap:anywhere}.article-content img{aspect-ratio:auto;width:auto;max-width:100%;margin:20px 0}.article-content table{font-size:13px}.article-content th,.article-content td{white-space:nowrap}.article-content mark{background:#fff2a8;color:inherit}</style>

これは、ArmSoMプロジェクト用のプラットフォームレベルのコンポーネント選択リファレンスで、すべてのArmSoMボードで検証された交換可能な部品のリストではありません。 Sige7(RK3588)とCM5(RK3576)は、SOCの正確な列、回路図、ポップステッドBOM、パッケージ、パワーレール、ボードリビジョンを参照してください。 ボードレベルの信号の完全性および生産検証は必要とされます。 ソースは、ユニバーサルSDK/BSPまたはカーネルバージョンを指定しません。リリースされたBSP、ブートファームウェア、ドライバにマッチし、パート固有のノートをクリアします。 本記事ではハードウェアテストが行なわれず、ソースの状態や例はArmSoM測定ではありません。

出典: `Rockchip_DDR_Reference_Vendor_List_ver3.01.pdf`、V3.01。

中国語と英語のフォルダーで提供されるファイルはバイトが同一で、主に英語です。 3 つのエディションはすべて同じオリジナルの図を使用しています。個別の中国語の図はありません。表紙・法文・改訂履歴は省略しております。技術的な脚注は保持されます。

[ArmSoM Sige7](https://docs.armsom.org/armsom-sige7)・[ArmSoM CM5](https://docs.armsom.org/armsom-cm5)・[編集ノート](/docs/rockchip-avl-ddr-reference/EDITORIAL-NOTES.md)

## 1. . このリストを読む方法 {#1-how-to-read-this-list}

ステータス シンボルは、ボードの自動承認ではなく、ソース検証の範囲を表します。空のセルは空のままです。それらをサポートとして解釈しないでください。部品番号、接尾辞、数量、プラットフォームのステータスは保持されます。 EOL は製品寿命の終了を意味します。 AUTO と IT は、新たに認定された資格ではなく、ソース ラベルとして保持されます。

| シンボル | この文書での意味 |
| --- | --- |
| S/A | サンプルはテスト済みで適用可能ですが、マージンが小さい場合やその他のリスクがある場合は、生産検証が必要です。 |
| N/A | 該当しません。 |
| 空の | 評価されません。 |

- Rockchip は、限られた数のベンダー サンプルを検証します。製造前に、適用される安全性およびセキュリティ要件を含む製品レベルの検証を実行します。

- リファレンス モデルを変更せずに、Rockchip DRAM エリア PCB リファレンス レイアウトおよびレイアウト ルールに従ってください。

- DRAM の部品番号には、通常、ハイフンで区切られた 2 つのセクションが含まれます。最初のセクションでは、メモリのタイプ、密度、構成、およびパッケージが説明されます。 2 番目は通常、データ レートを示します。 ESMT、RAYSON、CXMT、BIWIN、Kingston、Foresee、Goldkey などのベンダーの場合、2 番目のセクションにはその他の重要な情報も含まれています。

- ソースでは、√、T/A、または S/A とマークされている場合、同じ最初の部品番号セクションを持つ部品がサポートされているものとして扱われ、データ レートのみを表すサフィックスは無視されます。 DRAM データシートで実際のデータ レートを確認し、必要に応じてカーネル menuconfig を構成します。他の情報を運ぶサフィックスを無視しないでください。

- 元の PDF は更新内容を黄色で強調表示します。このエディションでは、可能な場合は、値が入力された表セルの黄色の強調表示が保持されます。

- ソースには、アプリケーション ノートで別途指定がない限り、リストされている DDR 製品にはソフトウェアの変更が必要ないと記載されています。必ず、正確なパーツとプラットフォームに添付されている注記を適用してください。

- テストはプラットフォーム固有です。あるプラットフォームからの結果を別のプラットフォームの検証として使用してはなりません。

参照リストのガイダンスには、Rockchip にはリストされている DDR 製品の大量生産の経験がないと記載されています。サンプル結果は製品認定ではありません。

## 2. . 応用ノート {#2-application-notes}

### [1] {#1}

RK3568/RK3566では、ローダーをrk3568_ddr_xxxMHz_v1.09.bin / rk3566_ddr_xxxMHz_v1.09.binに更新します。

### [2] {#2}

LPDDR4/LPDDR4X の結合されたプロダクトのために、LPDDR4 モードだけ承認されます;安定した LPDDR4X 操作は保証されません。 VDDQ は 1.1V である、0.6V ではないです。

### [3] {#3}

LPDDR4/LPDDR4Xの性能はRV1126/RV1109に不十分です;使用の前に評価して下さい。

### [4] {#4}

DDR製品がプラットフォームの最高よりも低い周波数をサポートしている場合は、マッチング周波数を自分で設定します。 Rockchip_Developer_Guide_DDR_CN の「修改DDR bin文件」または「Rockchip_Developer_Guide_DDR_EN の DDR ビン ファイルを修正」を参照してください。

## 完全な互換性テーブル {#complete-compatibility-tables}

テーブルはトレーサビリティのためにソース ページごとに区切られており、短縮されません。水平にスクロールして、すべての SoC 列を表示します。重複するソース エントリは、競合する重複も含めて保持されます。

### 消費者 — ソース ページ 6 {#consumer--source-page-6}

| メーカー | 部品番号 | 商品の状態 | 密度 | 組織 | タイプ | パッケージ | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO CPU&#95;RAM | RK3399PRONPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G /RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GCAI | GDF08G16LP0-M12 |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GCAI | GDT42A32BF0-T3E |  | 8Gビット | 256M×32 | LPDDR3 | 178ボール |  |  |  |  |  |  |  |  |  |  |  |  | N/A | N/A |  |  |  |  |  |  |  |  |
| GCAI | GD81B32MJ0-41M2 | EOL | 8Gビット | 256M×32 | LPDDR4 | 200ボール |  |  |  |  |  |  |  | S/A [3] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GCAI | GD82B32MJ0-41M2 | EOL | 16Gビット | 512M×32 | LPDDR4 | 200ボール |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| GCAI | GD82D32MJ0-42C2 |  | 16Gビット | 512M×32 | LPDDR4/LPDDR4X | 200ボール |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A |  |  | N/A |  | N/A |  |  | N/A |  |  |  |  |  |  |
| GCAI | GD82D32MJ0-42M3 |  | 16Gビット | 512M×32 | LPDDR4X | 200ボール |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GCAI | GDA2D32MJ0-42M6 |  | 24Gビット | 768M×32 | LPDDR4X | 200ボール |  |  |  | S/A |  | S/A | S/A | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| GCAI | GDB2D32MJ0-42M7 |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  | S/A [1][2] |  | S/A [1][2] | S/A [1][2] | N/A |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| GCAI | GD84D32MJ0-42C2 |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ディリ | DD4N08GBCDSO2-C2 |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| ディリ | DN4H16GCCPDI4-D2 |  | 16Gビット | 512M×32 | LPDDR4X | 200ボール |  | S/A | <mark>N/A</mark> | <mark>N/A</mark> | S/A | <mark>N/A</mark> | <mark>N/A</mark> | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  |  |  |  |  |  |
| ディリ | DN4H16GCBPDI4-C7 |  | 16Gビット | 512M×32 | LPDDR4X | 200ボール |  |  | <mark>N/A</mark> | <mark>N/A</mark> | S/A [4] | <mark>N/A</mark> | <mark>N/A</mark> | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  |  |  |  |  |  |
| ディリ | DN4H32GCCPQI4-D2 |  | 32Gビット | 1024M×32 | LPDDR4X | 200ボール |  | S/A | <mark>N/A</mark> | <mark>N/A</mark> | S/A | <mark>N/A</mark> | <mark>N/A</mark> | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  |  |  |  |  |  |
| ディリ | <mark>DN4H32GVBPQI4-C7</mark> |  | <mark>32Gビット</mark> | <mark>1024M×32</mark> | <mark>LPDDR4X</mark> | <mark>200ボール</mark> |  |  | <mark>N/A</mark> | <mark>N/A</mark> |  | <mark>N/A</mark> | <mark>N/A</mark> | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  | <mark>N/A</mark> |  |  | <mark>N/A</mark> |  |  |  |  |  |  |
| YEESTOR | SGA128M16A8HC-G03 |  | 2Gビット | 128M×16 | DDR3L | 96ボール |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ICMAX | IMD128M16R322J8LY |  | 2Gビット | 128M×16 | DDR3L | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |
| ICMAX | IMD256M16R30HG8GNF-107 |  | 4Gビット | 256M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  | S/A |  |  | S/A |  | N/A | N/A |  | S/A |  |  |  |  |  |  |
| ICMAX | IMD256M16R324J8LY |  | 4Gビット | 256M×16 | DDR3L | 96ボール |  |  |  |  |  |  |  | S/A |  |  | S/A |  | S/A | S/A |  | S/A |  | S/A |  |  |  |  |
| ICMAX | IMD512M16R31AG8GPF |  | 8Gビット | 512M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  | S/A |  |  |  |  |  |  |
| ICMAX | IMD256M16R4ABD8LY |  | 4Gビット | 256M×16 | DDR4 | 96ボール |  |  | N/A | N/A |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |  |  |  |
| ICMAX | IMD256M16R4ZAD8TB |  | 4Gビット | 256M×16 | DDR4 | 96ボール |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ICMAX | IMD512M16R4DBD8LY |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ICMAX | IMD512M16R4AZD8JY |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  | N/A | N/A |  | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |  |  |  |
| ICMAX | IMD512M16R4FCD8TB |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |
| ICMAX | IMH256M32Z1D1DNP |  | 8Gビット | 256M×32 | LPDDR4 | 200ボール |  |  |  |  |  |  |  | S/A [3] |  |  | S/A |  |  |  |  | S/A |  |  |  |  |  |  |
| ICMAX | IMH512M32H2D2ENA |  | 16Gビット | 512M×32 | LPDDR4X | 200ボール |  |  |  |  | S/A [4] | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ICMAX | IMH512M32Z2D2ENP |  | 16Gビット | 512M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| TMTC | TN4G16D3CSEP-EK |  | 4Gビット | 256M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  | S/A |  |  |  |  |  |  |
| TMTC | TN8G16D4DSA4-GZ |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| TMTC | TM8G32MD4LSA1-I4 |  | 8Gビット | 256M×32 | LPDDR4 | 200ボール |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  | S/A |  |  |  |  |  |  |
| TMTC | TH16G32MD4LQM1-I4 |  | 16Gビット | 512M×32 | LPDDR4 | 200ボール |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |

### 消費者 — ソース ページ 7 {#consumer--source-page-7}

| メーカー | 部品番号 | 商品の状態 | 密度 | 組織 | タイプ | パッケージ | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO CPU&#95;RAM | RK3399PRONPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229/PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G /RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ゴールドキー | GH4061600HRL-1833 |  | 4Gビット | 256M×16 | DDR3L | 96ボール |  |  |  |  |  |  |  |  |  | S/A |  | S/A | S/A | S/A |  |  |  |  |  |  |  |  |
| ゴールドキー | GE4062666HD |  | 4Gビット | 256M×16 | DDR4 | 96ボール |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ゴールドキー | GE8062666ND |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| ゴールドキー | GE8062400HD-1833 |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  | S/A |  |  |  |  |  |
| ゴールドキー | L4D32H71-06242 |  | 32Gビット | 1024M×32 | LPDDR4 | 200ボール |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| イオレックス | EM47DM1688SBA |  | 2Gビット | 128M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| イオレックス | EM47EM0888SBA-150 |  | 2Gビット | 256M×8 | DDR3 | 78ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  | N/A | N/A | S/A |
| イオレックス | EM47EM1688SBA-150 |  | 4Gビット | 256M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| イオレックス | EM47EM1688SBB-150A |  | 4Gビット | 256M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  | S/A | S/A | S/A |
| イオレックス | EM47FM0888SBA-150 |  | 4Gビット | 512M×8 | DDR3 | 78ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A | S/A |  |
| イオレックス | EM47FM0888SBA-150A |  | 4Gビット | 512M×8 | DDR3 | 78ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A | S/A |  |
| イオレックス | EM47EM3288MBA-125 |  | 8Gビット | 256M×32 | DDR3 | 136ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  | S/A |
| イオレックス | EM49FM1688PBA-075 |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  |  |  |  |  | S/A |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |
| イオレックス | EM45FM3288LBA-187F |  | 16Gb/2チャンネル | 256M×32×2Ch | LPDDR2 | 220ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  | N/A |
| 斧 | H2A301G1656BC6C |  | 1Gビット | 64M×16 | DDR2 | 84ボール |  |  |  |  |  |  |  |  | S/A | N/A | N/A | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A | N/A |
| 斧 | H2A401G1666BFBC |  | 1Gビット | 64M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 斧 | H2A402G1666BFBC |  | 2Gビット | 128M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A | S/A |  |
| 斧 | H2A404G1666CFMC |  | 4Gビット | 256M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  |  |  | S/A |  | S/A | S/A | S/A |  |  |  |  |  |  |  |  |
| 斧 | H2A404G0866CD8C |  | 4Gビット | 512M×8 | DDR3 | 78ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  | S/A |
| シンカー | SNB2816S21PS13 |  | 2Gビット | 128M×16 | DDR3L | 96ボール |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| シンカー | SNB5616S21PS13 |  | 4Gビット | 256M×16 | DDR3L | 96ボール |  |  |  |  |  |  |  | S/A |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |
| プロモス | V59C1G01168QBASXJ25 |  | 1Gビット | 64M×16 | DDR2 | 84ボール |  |  |  |  |  |  |  |  |  | N/A | N/A | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A | N/A |
| プロモス | 電圧:V73CAG01808RA JI9 |  | 1Gビット | 128M×8 | DDR3 | 78ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| プロモス | V59C1G02168QB |  | 2Gビット | 128M×16 | DDR2 | 84ボール |  |  |  |  |  |  |  |  |  | N/A | N/A | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A | N/A |
| QCHP | QN3B128M16H-13A |  | 2Gビット | 128M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN3R256M16M-16G |  | 4Gビット | 256M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| QCHP | QN4A256M16M-26G |  | 4Gビット | 256M×16 | DDR4 | 96ボール |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN4A512M16M-26E |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  |  |  |  |  | S/A |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |
| QCHP | <mark>QN4A1GM16S-32J</mark> |  | <mark>16Gビット</mark> | <mark>1024M×16</mark> | <mark>DDR4</mark> | <mark>96ボール</mark> |  |  |  |  |  | <mark>S/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN4LPD512M32M-32H |  | 16Gビット | 512M×32 | LPDDR4 | 200ボール |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| QCHP | QNLP4D512M32S-32I |  | 16Gビット | 512M×32 | LPDDR4 | 200ボール |  |  | <mark>S/A</mark> | <mark>N/A</mark> |  | <mark>N/A</mark> | <mark>N/A</mark> |  |  |  | S/A |  |  |  |  | S/A |  |  |  |  |  |  |
| QCHP | QNLP4D512M32T-37I |  | 16Gビット | 512M×32 | LPDDR4X | 200ボール |  |  |  |  | S/A [4] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QNLP4D1GM32T-42I |  | 32Gビット | 1024M×32 | LPDDR4X | 200ボール |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN4LPXD1GM32SP-32H |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN4XLPE32GM16H-42I |  | 32Gビット | 1024M×32 | LPDDR4X | 200ボール |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN4LPXD1536M32SP-32H |  | 48Gビット | 1536M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| QCHP | QN4XLPE64GM16H-42J |  | 64Gビット | 2048M×32 | LPDDR4X | 200ボール |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### 消費者 — ソース ページ 8 {#consumer--source-page-8}

| メーカー | 部品番号 | 商品の状態 | 密度 | 組織 | タイプ | パッケージ | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO CPU&#95;RAM | RK3399PRONPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229 /PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G /RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| XINCUN | XCCB128M16FP-EKNAH |  | 2Gビット | 128M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |
| XINCUN | XCCC128M16FP-EKNAB |  | 2Gビット | 128M×16 | DDR3L | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| XINCUN | XCCC256M16FP-EKNAY |  | 4Gビット | 256M×16 | DDR3L | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| XINCUN | XCCB256M16DP-EKNAH |  | 4Gビット | 256M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |
| XINCUN | XCCC256M16EP-EKNAY |  | 4Gビット | 256M×16 | DDR3L | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| HIKSEMI | HSED4HB04G-JD3 |  | 4Gビット | 256M×16 | DDR4 | 96ボール |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| HIKSEMI | HSED4HB08G-JD4 |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| HIKSEMI | HSEL4XSA2G-HD8 |  | 16Gビット | 512M×32 | LPDDR4X | 200ボール |  |  |  |  | S/A [4] | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| HIKSEMI | HSEL4XFA4G-CA9M |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| HIKSEMI | HSEL4XFA4G-HD9 |  | 32Gビット | 1024M×32 | LPDDR4X | 200ボール |  | S/A |  |  | S/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| HIKSEMI | <mark>HSEL4XFA4G-CA8M</mark> |  | <mark>32Gビット</mark> | <mark>1024M×32</mark> | <mark>LPDDR4/LPDDR4X</mark> | <mark>200ボール</mark> |  |  |  | <mark>S/A</mark> |  | <mark>S/A</mark> | <mark>S/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DBTC | DS4D82FBFCENY |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| DBTC | DS4D162FBFCENY |  | 16Gビット | 1024M×16 | DDR4 | 96ボール |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DBTC | DL4008E2FSCE2GHY |  | 8Gビット | 256M×32 | LPDDR4 | 200ボール |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DBTC | DL4X16E3FDEE2GHY |  | 16Gビット | 512M×32 | LPDDR4X | 200ボール |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DBTC | DL4X16E3FSEE2GMR |  | 16Gビット | 512M×32 | LPDDR4X | 200ボール |  |  |  | S/A | N/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DBTC | DL4X32E3CQEE2GCX |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| KEYMOS | KL4X162BD-C2B |  | 16Gビット | 512M×32 | LPDDR4X | 200ボール |  |  |  | N/A | N/A | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| KEYMOS | KL4X164CD-C7A |  | 16Gビット | 512M×32 | LPDDR4/LPDDR4X | 200ボール |  | S/A |  | S/A | S/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| KEYMOS | KL4X322BQ-C7B |  | 32Gビット | 1024M×32 | LPDDR4X | 200ボール |  |  |  | N/A | N/A | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| KEYMOS | KL4X321CD-D2B |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  | S/A |  |  | S/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ネソル | S5RG2G20CMS-MGCJ |  | 32Gビット | 512M×64 | LPDDR4 | 366ボール |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  | N/A |  |  |  |  |  |  |
| MT.MOSET | ED3E25608CE-P9 |  | 2Gビット | 256M×8 | DDR3 | 78ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  | S/A | N/A | S/A |
| sMART | S4B2G0846C-HYH9 |  | 2Gビット | 256M×8 | DDR3 | 78ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  | S/A |
| sMART | S4B2G0846D-HYK0 |  | 2Gビット | 256M×8 | DDR3 | 78ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  | S/A |
| WINS | VP5TQ2G1635FFP-F9 |  | 2Gビット | 128M×16 | DDR3 | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | N/A | N/A |  |
| ISDT | IL2BR20E8H |  | 16Gb/2チャンネル | 256M×32×2Ch | LPDDR2 | 220ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| YXSC | YX3H2816AB-M9LC |  | 2Gビット | 128M×16 | DDR3L | 96ボール |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| YXSC | YX3H4816AB-M9LC |  | 4Gビット | 256M×16 | DDR3L | 96ボール |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| YXSC | YX4H8A16AB-NCMC |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| YXSC | YX4LA816BC-MGPE |  | 16Gビット | 512M×32 | LPDDR4X | 200ボール |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### 消費者 — ソース ページ 9 {#consumer--source-page-9}

| メーカー | 部品番号 | 商品の状態 | 密度 | 組織 | タイプ | パッケージ | RK3506/RK2118 | RK3576 | RK3528 | RK3562 | RK3588/RK3588S | RK3568 | RK3566 | RV1126/RV1109 | RV1108/RK3308/RK3308B-S | RK3228H | RK3399 | RK3328 | RK3326S/PX30S | RK3326/PX30 | RK1808/RK1806 | RK3399PRO CPU&#95;RAM | RK3399PRONPU&#95;RAM | RK3288 | RK3368/RK3228A/RK3228B/RK3229 /PX5 | RK2928/RK3028A/RK3128/PX3-SE | RK2926/RK3026/RK3036/RK3036G /RK3126 | RK3066/RK3066A/PX2/RK3168/RK3188/PX3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KOWIN | KAD3N2M33BNT |  | 4Gビット | 256M×16 | DDR3L | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |
| KOWIN | KAD4N3M46GUT |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| KOWIN | KAL3S3C55FN2 |  | 8Gビット | 256M×32 | LPDDR3 | 178ボール |  |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |
| KOWIN | KALXX4S43AY2 |  | 16Gビット | 512M×32 | LPDDR4/LPDDR4X | 200ボール |  | S/A |  | S/A | S/A | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| KOWIN | KALXX5S43AY2 |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DWマイクロ | DWCT536HLC0-OB |  | 16Gビット | 512M×32 | LPDDR4/LPDDR4X | 200ボール |  |  | S/A |  |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DWマイクロ | DWCT536HLC0-OD |  | 16Gビット | 512M×32 | LPDDR4/LPDDR4X | 200ボール |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DWマイクロ | DWCTA36HLC0-OB |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  |  |  | S/A | S/A |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| DWマイクロ | DWCTA36HLC0-OD |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DWマイクロ | DWCTB36HLC0-OD |  | 64Gビット | 2048M×32 | LPDDR4/LPDDR4X | 200ボール |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GSTO | GSD02GHFB3-E3N3C |  | 2Gビット | 128M×16 | DDR3L | 96ボール |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  | N/A | N/A |  |  |  |  |  |  |  |  |
| GSTO | GSD04GHFB4-E3N3C |  | 4Gビット | 256M×16 | DDR3L | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |
| GSTO | GSD04GHGB5-S3L3C |  | 4Gビット | 256M×16 | DDR4 | 96ボール |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| GSTO | GSD08GHGB6-S3L3C |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| アートメム | ATL4X12324M102 |  | 12Gビット | 384M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  |  |  |  |  |  |  |  |  |  | N/A |  |  |  |  |  |  |  |  |  |
| BIIE | BI4D4G16M00-DL1 |  | 4Gビット | 256M×16 | DDR4 | 96ボール |  |  |  |  |  |  |  |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |
| BIIE | BI4D4G16M00-DL2 |  | 4Gビット | 256M×16 | DDR4 | 96ボール |  |  |  | N/A |  | N/A | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIIE | BI4D8G1666-DL1 |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| BIIE | BI4D8G1666-DL2 |  | 8Gビット | 512M×16 | DDR4 | 96ボール |  |  | N/A | N/A |  | N/A | N/A | N/A |  | N/A |  | N/A | N/A | N/A | N/A |  | N/A |  |  |  |  |  |
| BIIE | BI16G32MD4PDC1-J1 |  | 16Gビット | 512M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| BIIE | BI32G32MD4PQC1-J1 |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ロックフォー | MC4X1GM32BQ200A-32T |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  | S/A |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ロックフォー | MC4X1GM32BQ200A-42T |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ロックフォー | MC4X2GM32CQ200A-42T |  | 64Gビット | 2048M×32 | LPDDR4/LPDDR4X | 200ボール |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| ロックフォー | MC5D1GM32DQ315B-64T |  | 32Gビット | 1024M×32 | LPDDR5 | 315ボール |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 長江石工 | MSP4C0D5I-032G |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| バリクン | SPMNBBQMCM-MJXU |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  |  |  | S/A | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| JSC | JSL5HCG329TKA-03 |  | 32Gビット | 1024M×32 | LPDDR5 | 315ボール |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| JSC | JSL5HDG32ATKA-03 |  | 64Gビット | 2048M×32 | LPDDR5 | 315ボール |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| <mark>TWSC</mark> | TEL4XCC32ACY-32G |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  |  |  |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| <mark>TWSC</mark> | <mark>TEL4XMA32ACX-32G</mark> |  | <mark>32Gビット</mark> | <mark>1024M×32</mark> | <mark>LPDDR4/LPDDR4X</mark> | <mark>200ボール</mark> |  |  |  | <mark>S/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| XUNSHAN | XSRGBQCA1MG-L |  | 32Gビット | 1024M×32 | LPDDR4/LPDDR4X | 200ボール |  | S/A |  |  | S/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| TSEM | T5LC32BQBM-CP |  | 64Gビット | 2048M×32 | LPDDR5 | 315ボール |  | N/A |  |  | N/A |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| <mark>PLUSE</mark> | <mark>PSX4S0D4S-32G</mark> |  | <mark>32Gビット</mark> | <mark>1024M×32</mark> | <mark>LPDDR4/LPDDR4X</mark> | <mark>200ボール</mark> |  | <mark>S/A</mark> |  |  | <mark>S/A</mark> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

### 工業用および幅広い温度 — 出典 10 ページ {#industrial-and-wide-temperature--source-page-10}

ソースにはセクション ヘッダーが提供されますが、コンポーネント行は提供されません。

<table><thead><tr><th>メーカー</th><th>部品番号</th><th>商品の状態</th><th>密度</th><th>組織</th><th>タイプ</th><th>パッケージ</th><th>RK3506J</th><th>RK3576J</th><th>RK3528</th><th>RK3562J</th><th>RK3588J</th><th>RK3568J</th><th>RK3566</th><th>RV1126K</th><th>RV1108K1 RK3308J</th><th>RK3228H</th><th>RK3399</th><th>RK3328</th><th>RK3326S/PX30S</th><th>RK3358J</th><th>RK1808K</th><th>RK3399PRO CPU&#95;RAM</th><th>RK3399PRONPU&#95;RAM</th><th>RK3288</th></tr></thead><tbody></tbody></table>

## 公式リファレンス {#official-references}

[Rockchipレッドマイン](https://redmine.rock-chips.com/documents/49)

一部の Redmine リソースには、承認されたアカウントが必要です。このエディションは提供されたバージョンに基づいており、それが最新リリースであると主張するものではありません。

{% endraw %}
