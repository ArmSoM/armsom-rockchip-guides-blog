---
title: RK3568 EVBのデバッグおよびインターフェイス:回復からSige3の評価への
description: RK3568 EVB の電源、Loader/Maskrom、1.5M シリアルデバッグ、オーディオスイッチ、SATA および Sige3 にメソッドを適用する前に共有を表示。
excerpt: RK3568 EVB の電源、Loader/Maskrom、1.5M シリアルデバッグ、オーディオスイッチ、SATA および Sige3 にメソッドを適用する前に共有を表示。
translation_key: rk3568-evb-interface-debugging
slug: rk3568-evb-interface-debugging
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige3
tags:
- RK3568
- ハードウェア設計
- ArmSoM
image: /assets/hardware-reference-20261110/rk3568-evb-p11.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

タスク重視のガイドでは、キー仕様、制限、元の図をソースに説明しています。 ページごとの翻訳や、完全ピン/登録マニュアルではありません。 ベンダー例はArmSoM測定ではありません。 実際のボードのリビジョン、スキーマティック、SDK/BSP、カーネル、およびドライバを実際に適用する前にチェックし、この記事では新しいハードウェア検証が行われなかった。

**主なソース:** `Rockchip_RK3568_EVB_User_Guide_V1.0_CN.pdf`·PDF 43ページ.

## Sige3 から参照構成を分離 {#separate-the-reference-configuration-from-sige3}

手動ターゲット`RK_EVB1_RK3568_DDR4P216SD6_V10_20200908`:RK809-5のパワー管理、2GB DDR4、32GB eMMCおよび12V/2Aのキットのアダプター。 Sige3 は RK3568B2 として文書化されます。 自社製品ドキュメントからメモリ、電源入力、コネクタ、ファームウェアを確認します。



[![RK3568 EVB システム接続](/assets/hardware-reference-20261110/rk3568-evb-p11.webp)](/assets/hardware-reference-20261110/rk3568-evb-p11.webp)

※RK3568 EVBシステム接続 — 元の中国図、対応する英語図はこのバッチに見つかりませんでした。 `Rockchip_RK3568_EVB_User_Guide_V1.0_CN.pdf`、PDF p。 お電話でのお問い合わせ



## デバッグセッションの最初のレコード {#records-for-the-first-debug-session}

ボードのリビジョンと接続; レコード供給、画像およびダウンロードツール。 USB デバッグを PC に接続し、COM を識別します。 ソースは、RTS/CTS がチェックされていない状態で、UART2 から FT232RL まで `1500000` で使用しています。 ガルブレッド出力、チェックレート、ポート、配線、および電圧で、ブートが失敗したことを隠蔽する前に。



[![RK3568 EVB フロントインターフェースレイアウト](/assets/hardware-reference-20261110/rk3568-evb-p13.webp)](/assets/hardware-reference-20261110/rk3568-evb-p13.webp)

*RK3568 EVB フロントインターフェースレイアウト — 元の中国図; 対応する英語図はこのバッチで見つかりませんでした。 `Rockchip_RK3568_EVB_User_Guide_V1.0_CN.pdf`、PDF p。 日 時



## ローダー対マスロム {#loader-versus-maskrom}

積込み機のプロシージャは検出の後でパワー・オン/リセットおよび解放の間に回復を握るUSB3.0 OTGを接続します。 ソースはエントリー条件として低`SARADC_VIN0`を記述します。 参照 MASKROM ボタンは eMMC のブートの失敗を引き起こします; マニュアルは `eMMC_D0` の地上の状態を記述しますが、仲裁板を短くするのではなく、実際の修正のための文書化されたボタンのプロシージャを使用して下さい。

検出の後で、一致の積込み機、変数、Ubootおよび他のイメージを、書く前にバックアップ選ぶ。 ドライバーの例は`SDK\RKTools\windows\Release_DriverAssitant`の下のものです。 ソースの`Rcovery`のスペルは、実際のファームウェアファイル名を推測するために使用されていない、編集の問題として保持されます。

画像を ADB を有効にした場合、起動後に接続を確認してください。

```sh
adb devices
adb shell
```

シリアル出力は起動初期の状態を確認するために使えます。ADB には、起動済みのシステムとサービスが必要です。両者は用途が異なり、互いの代わりにはなりません。

## ハードウェアとソフトウェアの共有インターフェイスのレビュー {#review-shared-interfaces-in-hardware-and-software}

| 機能 | ソースの説明 | チェック |
| --- | --- | --- |
| カメラ | 1×4レーンまたは2×2レーン MIPI CSI | ドライバー、時計、力、調整およびコネクター |
| ディスプレイ | MIPI DSI/LVDS、第2 MIPI、HDMI、eDP/VGA | eDP/VGAの選択および人口は、ちょうどコネクターの計算の選択を、選ばします |
| 拡張機能 | 共有 CIF/EBC/RGMII/BT656 リソース | レジスタとpimux §3.19 |
| PCIe | PCIe3.0、2レーン、RCモード | カード、参照の時計、リセット、供給および交渉 |
| SATA | データを分離し、電源接続を | デフォルト 12V パスは以下のように、ポップアップしません。 |

このページは、SATA 12Vの電源を別々に要求します。 システム12Vからのディスクをフィードする規定は、設定位置として識別されたFB8301でデフォルトでは接続されていない。 これは、Sige3変更命令ではなくEVBアセンブリオプションです。 接続されたSATAケーブルはディスクの電源を確立しません。

## サイレントオーディオはルーティングの問題になる可能性があります {#silent-audio-may-be-a-routing-issue}

に . 36、S7000は3-6と4-5OFFで1-8と2-7を位置し、通常のMICパスを選択します。 逆転すると、スピーカーのループバックを選択します。 S1900/S1901 は I2S1 パスも選択します。 アナログ/デジタルルーティングの変更を切り替えるので、ソフトウェアのボリュームは1つの原因となります。

キャプチャ、再生、ループバックを完全に重複する前に個別に検証します。 スキーマティック、スイッチの状態およびミキサーの構成を一緒に保って下さい。 これらのコンポーネントの参照は、Sige3 ではなく、その EVB にのみ適用されます。

## I2C はアドレスリストよりも多く {#i2c-is-more-than-an-address-list}

ページ 21 リスト RK809 -5 で `0X20` とりあえず TCS4525 でん `0X1C` 両方 I2C0 の 3.3V ;カメラI2C4はあります 1.8V 未指定のアドレスで。 複数のアドレスが展開されます `TBD` . . . アドレスの競合を単独でチェックするのではなく、デバイスを追加する前に、供給ドメインとプルアップを確認します。

## Sige3 にメソッドを適用 {#apply-the-method-to-sige3}

注文パワー→シリアル→ダウンロード→ストレージ→シングルインターフェイス→同時負荷を再利用しますが、Sige3ピン、ストレージ、デバイスツリー、画像バージョンでそれをポップアップします。 持続的な熱負荷、パワー損失および中断/再開テストを加えて下さい。 ソースPPに残っているRK3399ヘッダー。 17–18は、このRK3568ガイドの主題の変更ではなく、テンプレートエラーです。


## 製品と開発リソース {#products-and-development-resources}

- **Sige3** — [製品](https://www.armsom.org/sige3)・[ドキュメント](https://docs.armsom.org/armsom-sige3)


## さらなる読書 {#further-reading}

- [RK3568 リソースと選択](/ja/articles/rk3568-datasheet-v12/)
