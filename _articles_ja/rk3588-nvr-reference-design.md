---
title: RK3588 NVRの参照の設計:10 SATAの港、表示およびビデオ捕獲
description: AIM7、Sige7およびLM7のビデオ プロジェクトのためのRK3588 NVR V1.0板、SATAの拡張、表示橋、回復およびインターフェイス限界を、理解して下さい。
excerpt: AIM7、Sige7およびLM7のビデオ プロジェクトのためのRK3588 NVR V1.0板、SATAの拡張、表示橋、回復およびインターフェイス限界を、理解して下さい。
translation_key: rk3588-nvr-reference-design
slug: rk3588-nvr-reference-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- ハードウェア設計
- ArmSoM
image: /assets/hardware-reference-20261110/rk3588-nvr-p12.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

タスク重視のガイドでは、キー仕様、制限、元の図をソースに説明しています。 ページごとの翻訳や、完全ピン/登録マニュアルではありません。 ベンダー例はArmSoM測定ではありません。 実際のボードのリビジョン、スキーマティック、SDK/BSP、カーネル、およびドライバを実際に適用する前にチェックし、この記事では新しいハードウェア検証が行われなかった。

**主なソース:** `Rockchip_RK3588_NVR_User_Guide_V1.0_CN_20220421.pdf`·PDF 49ページ。

## ベンダーの参照ボード、ArmSoM製品構成ではありません {#a-vendor-reference-board-not-an-armsom-product-configuration}

ソースターゲット`RK_NVR_DEMO1_RK3588_LP4XD200P232SD8_V21_20211228.DSN`、RK3588、1 RK806-1、4GB LPDDR4xおよび32GB eMMC。 デフォルトアダプターは12V/3Aです。 これらの値は、AIM7、Sige7、LM7メモリ、入力電圧、ポートカウントに自動的にではなく、その参照設計に属しています。



[![RK3588 NVRシステム図](/assets/hardware-reference-20261110/rk3588-nvr-p12.webp)](/assets/hardware-reference-20261110/rk3588-nvr-p12.webp)

※RK3588 NVRシステム図 — 元の中国図; 対応する英語図は、このバッチに見つかりませんでした。 `Rockchip_RK3588_NVR_User_Guide_V1.0_CN_20220421.pdf`、PDF p。 日 時



## 各コネクタの後ろのパスをマップ {#map-the-path-behind-each-connector}

| 機能 | ソースの実装 | 製品計画チェック |
| --- | --- | --- |
| SATA | 2 JMB575 デバイスは、10 ディスクほどに拡大します | 共有上流帯域幅、ドライバ、ディスクパワー、同時書き込み |
| PCIe | PCIe3.0 x4;PI6C557-05BLE参照時計 | デバイスモード、クロック、リセット、カード、および持続的なスループット |
| ネットワーキング | 2 ギガビット RJ45 ポート RTL8211F-CG | 回収・管理の割り当て、損失および混雑 |
| カメラ | 2×4レーンまたは4×2レーンMIPI DPHY RXを80ピンコネクタで | コネクター、車線、パワーおよびセンサーのドライバー |
| デバッグ/ダウンロード | MINI USB デバッグ、Type-C ファームウェアのダウンロード | 接続する前に別のポートを特定 |

拡張により、Ten SATAポートが作成されます。 それらは10の独立したネイティブRK3588 SATAコントローラーでなく、10ディスクの同時ピークスループットを確立しません。 ディスク起動電流と冷却は、デフォルトアダプタでのみカバーされると仮定できません。



[![RK3588 NVRの参照板レイアウト](/assets/localized/figures/en/814b19053a185327150b.webp)](/assets/localized/figures/en/814b19053a185327150b.webp)

※RK3588 NVR リファレンスボードレイアウト — 元の中国図; 対応する英語図はこのバッチに見つかりませんでした。 `Rockchip_RK3588_NVR_User_Guide_V1.0_CN_20220421.pdf`、PDF p。 日 時



## ブリッジ出力から独立したネイティブHDMI {#separate-native-hdmi-from-bridged-output}

このページは、IT6161からHDMI1.4b、IT6563FNからHDMI2.0、および2 HDMI2.1出力までのMIPIを記述します。 p. の一覧 12は、pとして3つのHDMI出力を言います。 13 は 1 つの HDMI1.4、1 つの HDMI2.0 および 2 つの HDMI2.1 をリストします。 残留残量を記録したままの不在。 この記事では、仲裁モードで4つの出力が同時動作することを主張することなく、個々のパスをフォローします。

監視壁やマルチディスプレイ端子、リストの解像度、リフレッシュ、カラーフォーマット、出力ごとにソース。 ディスプレイコントローラー、ブリッジ、コネクタ、BSPを一緒にチェックします。 最大インターフェース機能が完全な同時並列ではありません。

## カメラから録画までのパイプラインを予算 {#budget-the-pipeline-from-camera-to-recording}

システムを捕獲、解読/画像処理、任意推論、符号化、ディスクの執筆およびローカル表示に分けて下さい。 記録ストリームカウント、ビットレート、バッファリング、レイテンシ、回復の各ステージで。 ネットワークカメラと生のMIPIキャプチャは、さまざまな帯域幅とソフトウェアパスを使用します。

ストレージテストは、円の録音、フルディスク、削除/失敗したドライブ、突然の電力損失およびインデックスの回復をカバーする必要があります。 同時I/Oでは、総計スループットと最遅くのストリームを、シングルドライブベンチマークだけ保持します。 RAID/filesystem ポリシーは、このEVB マニュアルによって既に配信されていない機能ではなく、システム設計の後に選択されます。

## 回復または書き込みする前に構成を保存します {#preserve-configuration-before-recovery-or-flashing}

Windows ドライバーの例は `DriverAssitant_v5.1.1` です。 ローダーモードの場合、ソースは Type-C を PC に接続し、電源オン/リセット時にRECOVERY を保持し、ローダー検出後にリリースします。 MASKROMは、対応するボタンと確認済みのツール検出を使用します。 ローダー、パラメータ、Ubootなどのファイルは、ボードとストレージのマッチングセットを形成する必要があります。 データをバックアップします。

これらは、参照ボードの手順です。 ADCピン、12Vステップ、またはArmSoMボードにショートメソッドを転送しないでください。 製造回収計画は、アクセス可能なダウンロードポート、シリアルログ、バージョンレコードを必要とします。

## 拡張前のI2Cおよび電圧を点検して下さい {#check-i2c-and-voltage-before-expansion}

ページ 23 リスト ES8311 で I2C3 で `0x18`, 1.8V; FUSB302BMPX で I2C6 で `0x22`, 3.3V ; と HYM8563TS で I2C6 で `0x51`, 3.3V. IT6161 として表示 `0x98` ; このガイドは、Linux 7ビットアドレスではないと仮定しません。 デバイスの慣習、多重化、電圧ドメイン、およびプルアップを検証して、拡張機能を接続する前に確認します。

最終ページでは、テンプレートから「RK3588S EVB」の単語が保存されます。 このNVRデザインのRK3588 IDを変更しません。

## ArmSoMで開発スコープを削減 {#reduce-development-scope-with-armsom}

Sige7は、フルボードアプリケーション始動ポイントを提供します。 AIM7とLM7は、異なるモジュール/キャリアアプローチのサポート評価を提供します。 ストレージの拡張、ビデオ入力、冷却を選択する前に、実際のインターフェイスとソフトウェアを確認します。 このガイドは、これらの製品にデフォルトで10 SATAコネクタを要求したり、NVRソフトウェアを完成させません。


## 製品と開発リソース {#products-and-development-resources}

- **AIM7** — [製品](https://www.armsom.org/aim7)・[ドキュメント](https://docs.armsom.org/armsom-aim7)
- **Sige7** — [製品](https://www.armsom.org/sige7)・[ドキュメント](https://docs.armsom.org/armsom-sige7)
- **LM7** — [製品](https://www.armsom.org/lm7)・[ドキュメント](https://docs.armsom.org/armsom-lm7)


## さらなる読書 {#further-reading}

- [RK3588ハードウェア検証](/ja/articles/rk3588-hardware-test-report/)
