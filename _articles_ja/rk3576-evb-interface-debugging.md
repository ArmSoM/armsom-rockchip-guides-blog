---
title: RK3576 EVB1のデバッグ:回復、共有インターフェイスおよびCM5/Sige5は点検します
description: EVB1 マニュアルを使用して、最初の起動、シリアルデバッグ、USB3 ダウンロード、PCIe/USB 共有、I2C 電圧およびカメラの拡張を理解します。
excerpt: EVB1 マニュアルを使用して、最初の起動、シリアルデバッグ、USB3 ダウンロード、PCIe/USB 共有、I2C 電圧およびカメラの拡張を理解します。
translation_key: rk3576-evb-interface-debugging
slug: rk3576-evb-interface-debugging
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- ハードウェア設計
- ArmSoM
image: /assets/hardware-reference-20261110/rk3576-evb-p12.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

タスク重視のガイドでは、キー仕様、制限、元の図をソースに説明しています。 ページごとの翻訳や、完全ピン/登録マニュアルではありません。 ベンダー例はArmSoM測定ではありません。 実際のボードのリビジョン、スキーマティック、SDK/BSP、カーネル、およびドライバを実際に適用する前にチェックし、この記事では新しいハードウェア検証が行われなかった。

**主なソース:** `Rockchip_RK3576_EVB1_User_Guide_V1.0_CN.pdf`·PDF 53ページ。

## 参照のリビジョンを特定する {#identify-the-reference-revision}

マニュアルターゲット`RK_EVB1_RK3576_LP4XD200P132SD6_V10_20231211YWQ_final`。 そのテーブルは、8GB LPDDR4x、128GB UFSとeMMC N / Aをリストし、12V/3Aキットの供給。 これはEVB1構成、CM5かSige5構成ではないです。 ArmSoM製品にはRK3576を使用していますが、マイグレーションは独自の回路図とBSPが必要です。



[![RK3576 EVB1システム図](/assets/hardware-reference-20261110/rk3576-evb-p12.webp)](/assets/hardware-reference-20261110/rk3576-evb-p12.webp)

※RK3576 EVB1システム図 — 中国語のオリジナル図形、対応する英語図はこのバッチに見つかりませんでした。 `Rockchip_RK3576_EVB1_User_Guide_V1.0_CN.pdf`、PDF p。 日 時



## 電源を適用する前のポートを識別します {#identify-ports-before-applying-power}

Type-C は、ダウンロードと DP Alt モードの処理をします。別の Type-C は USB-UART デバッグです。 PC に接続し、COM ポートを識別し、ソースの `1500000` (1.5M) ボードレートを使用します。 シリアルパスがサポートし、ログをリセットすることを確認します。



[![RK3576 EVB1インターフェイスレイアウト](/assets/localized/figures/en/1002bd9a0aab9fc17048.webp)](/assets/localized/figures/en/1002bd9a0aab9fc17048.webp)

*RK3576 EVB1インターフェイスレイアウト — 元の中国図; 対応する英語図は、このバッチで発見されていません。 `Rockchip_RK3576_EVB1_User_Guide_V1.0_CN.pdf`、PDF p。 日 時



## ローダー、MASKROM、USB3のダウンロード {#loader-maskrom-and-usb3-download}

1. 画像を一致させて下さい、積込み機、変数およびUbootを貯蔵および板修正;データをバックアップして下さい。
2. リファレンスボードMASKROMの場合は、ダウンロードタイプCを接続し、MASKROMを保持し、電源を適用すると、スイッチを有効にします。検出後のリリース。
3. ロード機は、検出の後でパワーオン/リセットおよび解放の間に Volume+ (RECOVERY) を保ち。 ソースは、低`SARADC_IN1`とこれを関連付けます。
4. ソースは、ツールv3.28以降が必要です。 `config.ini`のUSB3の設定は下にあります。デバイスサポートはUSB3が選択されているかどうかをまだ決定します。

```ini
USB3_TRANSFER=TRUE
```

ソース例で、すべてのソフトウェアリリースの設定ではなく、ソースです。 EVBの12V手順をコピーするのではなく、ボタン、供給およびダウンロードポートのCM5 / Sige5ドキュメントを参照してください。

## 3つの一般的なインターフェイスの間違い {#three-common-interface-mistakes}

**スロット形状はリンク幅ではありません。** ソースは、PCIex4コネクタを記述しますが、1アクティブレーンとUSB3.0ホストとの代替関係をリストします。 拡張カードを選択する前に、サプライ、レーン、PHY、BSPをチェックしてください。コネクターからx4スループットを差し込みません。

**カメラコネクタはユニバーサルプラグアンドプレイではありません。**ガイドはDCPHY / DPHYパス、80pinコネクタ、IMX415例を提供します。 概要は、後述語と異なる1×3トリオスCPHYとしてDCPHYを与えます。 インターフェイスのカウントを追加するのではなく、実際の回路図と正式なチップ情報を使用してモードを確認します。 電源、リセット、クロック、I2C、ドライバーは同意しなければなりません。

** USB のウェイクはハードウェア力に依存します。** ページの 30 リストは、ホスト 5V、USB PHY および発振器が供給したままの抵抗変化をリストします。 ソフトウェアプロパティは、単独でウェイクを保証するものではありません。 EVB のリビジョンにのみ、すべてのレジスタの参照が属しています。



[![RK3576 EVB1の力木](/assets/hardware-reference-20261110/rk3576-evb-p23.webp)](/assets/hardware-reference-20261110/rk3576-evb-p23.webp)

※RK3576 EVB1 の電源ツリー — 元の中国図; 対応する英語図は、このバッチで見つかりませんでした。 `Rockchip_RK3576_EVB1_User_Guide_V1.0_CN.pdf`、PDF p。 日 時 分



## 選択されたI2Cの住所および電圧 {#selected-i2c-addresses-and-voltages}

| EVBバス | デバイス | ソースアドレス | 電圧 |
| --- | --- | --- | --- |
| I2C1_M0 | RK806S-5 | `0x23` | 1.8V |
| I2C2_M0 | HYM8563TS / HUSB311 | `0x51` / `0x4E` | 3.3V |
| I2C3_M0 | ES8388 / ES7202 | `0x11` / `0x30` | 1.8V |
| I2C4_M3 | CAM0 | `0x1A` | 1.8V |

これらは、p から既知のエントリを選択します。 23. . その他のカメラ、タッチ、MicArray エントリには、`TBD` が含まれます。アドレスを発明しないでください。 デバイスを追加する前に、競合、プルアップ用品、睡眠中の逆の電源をチェックします。

## デバッグと移行チェックリスト {#debugging-and-migration-checklist}

マニュアルは、SDカードを差し込み、SDカードとの共有としてCANマークを付けてJTAGの使用を無効にします。 ファンセクションでは、12V/5Vサポート、デフォルト12Vがリストされていますが、EVB1はセンサー速度制御をサポートしていません。 コネクターは閉ループ ファン制御を証明しません。

ADB を有効にするイメージでは、ソースの接続チェックは以下のようになります。

```sh
adb devices
adb shell
```

供給、ダウンロード、シリアル出力、ストレージ、ディスプレイ、ネットワーク、カメラの順番で検証し、コンロとサスペンション/再開。 CM5キャリアとSige5は、独自のピン、ストレージ、ファームウェア、および電力要件を使用します。 EVBはトラブルシューティング方法を提供します。


## 製品と開発リソース {#products-and-development-resources}

- **CM5** — [製品](https://www.armsom.org/cm5)・[ドキュメント](https://docs.armsom.org/armsom-cm5)
- **Sige5** — [製品](https://www.armsom.org/sige5)・[ドキュメント](https://docs.armsom.org/armsom-sige5)
