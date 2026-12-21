---
title: RockchipLinux 4.4カメラのトラブルシューティング
description: RockchipLinux 4.4 カメラのトラブルシューティング・V1.0.1
excerpt: RockchipLinux 4.4カメラのトラブルシューティング
translation_key: 185-rockchip-linux44-camera-troubleshooting
slug: 185-rockchip-linux44-camera-troubleshooting
lang: ja
date: '2026-10-24'
category: camera
tags:
- ArmSoM
- Rockchip
- カメラ
- ISP
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}



プラットフォーム参照: ベンダーV1.0.1、RK3xxx、Linux 4.4 +。 カメラドライバー、センサーの統合、キャプチャ、デバッグは、以下の完全な技術章でカバーされます。 特定のArmSoMボード/BSP/SDK/kernelの組み合わせは、検証されていない:回路図、インターフェイス、電源/クロック、ドライバ、IQファイルをチェックします。 ベンダーの材料、ArmSoMテストではなく、ハードウェアコマンドが実行されていない例と測定値です。 ZHは中国オリジナルの図を使用しています。EN/RU/DEは英語の原物を使用します。



[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)



<!-- en PDF p.5; unit 0 -->

## 1. . センサーが点灯しているかどうか {#1-whether-the-sensor-is-lighted-up}

<!-- en PDF p.5; unit 1 -->

### 1.1 センサーIDは認識できません、I2Cコミュニケーション {#11-sensor-id-cannot-be-recognized-i2c-communication}

<!-- en PDF p.5; unit 2 -->

失敗

<!-- en PDF p.5; unit 3 -->

センサーIDが認識されていない場合、RKISPやRKCIFでは何もできないが、センサーの電源オンシーケンスは要件を満たしていない。 注文は下記項目をご確認ください。

<!-- en PDF p.5; unit 4 -->

1. センサーの7ビットi2cスレーブIDは正しいですか? 間違いで8ビットと書かれているの?

<!-- en PDF p.5; unit 5 -->

2. 24M mclkが出力されているか、電圧振幅が正しいか?

<!-- en PDF p.5; unit 6 -->

3. センサーの電源オンシーケンスが、avdd、dvdd、パワーダウン、リセットなど、要件を満たしているかどうか。

<!-- en PDF p.5; unit 7 -->

#### 1.1.1 7ビットアドレスとは {#111-what-is-7-bits-address}

<!-- en PDF p.5; unit 8 -->

8bitの最小重要なビット(LSB)はR / Wを表し、7bitはi2cスレーブIDです。

<!-- en PDF p.5; unit 9 -->

#### 1.1.2 24M mclkおよびvdd電源はの後で検出できません {#112-the-24m-mclk-and-vdd-power-supply-cannot-be-detected-after}

<!-- en PDF p.5; unit 10 -->

パワーオン

<!-- en PDF p.5; unit 11 -->

センサードライバの実装では、mclkと電源は一般的に必要なときにのみオンになっているため、起動後にデフォルトでmclkと電源がオフになります。 デバッグするときは、ドライバーのpower_off()関数の実装をコメントアウトして、電源オフになりず、測定に便利です。

<!-- en PDF p.5; unit 12 -->

#### 1.1.3 24M mclk はまだ検出できません {#113-the-24m-mclk-still-cannot-be-detected}

<!-- en PDF p.5; unit 13 -->

振動子を使用するときは、オシロスコープの帯域幅が十分かどうかを確認してください。 少なくとも48Mの帯域幅を推奨します。

<!-- en PDF p.5; unit 14 -->

1. センサーが正しくmclkを開けないときは、drivers/media/i2c/ov5695.cのmclkの動作を参照してください。

<!-- en PDF p.5; unit 15 -->

2. 他のモジュールでgpioが占有されると、カーネルログにいくつかのヒントがあります。 ioコマンドを使用して、ピン ctrl レジスタの設定が正しいか確認することもできます。

<!-- en PDF p.6; unit 16 -->

#### 1.1.4 mclkがありますが、電圧振幅は間違っており、異なる {#114-there-is-a-mclk-but-the-voltage-amplitude-is-wrong-and-different}

<!-- en PDF p.6; unit 17 -->

実際のパワードメインから

<!-- en PDF p.6; unit 18 -->

io-domainsの誤設定によるものです。 一般的に、io-domainsの電圧は1.8vですまたは

<!-- en PDF p.6; unit 19 -->

3.3vは、回路図設計に応じて。 回路図をチェックし、io-domains を以下のように変更します。

<!-- en PDF p.6; unit 20 -->

```text
&io_domains {
    status = "okay";

    vccio1-supply = <&vcc1v8_soc>;
    vccio2-supply = <&vccio_sd>;
    vccio3-supply = <&vcc1v8_dvp>;
    vccio4-supply = <&vcc_3v0>;
    vccio5-supply = <&vcc_3v0>;
};
```

<!-- en PDF p.6; unit 21 -->

上記の例では、vccio3 の io ポートは vcc1v8_dvp によって供給され、そのパワードメインは

<!-- en PDF p.6; unit 22 -->

1.8v なので検出された mclk も 1.8v である必要があります。 起動プロセスでは、io_domainsはセンサーよりも初期化される場合があります。 センサーIDの読み込みが失敗すると、次のように数回再試行してみてください。

<!-- en PDF p.6; unit 23 -->

```text
diff --git a/drivers/media/i2c/ov7251.c b/drivers/media/i2c/ov7251.c
index e0c608f..7842812 100644
--- a/drivers/media/i2c/ov7251.c
+++ b/drivers/media/i2c/ov7251.c
@@ -961,7 +961,8 @@ static int ov7251_check_sensor_id(struct ov7251 *ov7251,
                              OV7251_REG_VALUE_16BIT, &id);
        if (id != CHIP_ID) {
                dev_err(dev, "Unexpected sensor id(%06x), ret(%d)\n", id, ret);
-               return -ENODEV;
+               return -EPROBE_DEFER;
        }
```

<!-- en PDF p.6; unit 24 -->

センサーが初期化されると io_domains が初期化されていない場合、デフォルト値が io_domains が使用されます。 デフォルト値が実際のハードウェア電源ドメインと異なる場合、mclkの電圧は期待に合わない。 今回で-EPROBE_DEFER を戻すと、後続のブートプロセスでセンサーの試用を再び試みることができます。

<!-- en PDF p.6; unit 25 -->

#### 1.1.5 センサーの電源オンシーケンスが出会うかどうかを確認します {#115-check-whether-the-power-on-sequence-of-sensor-meets-the}

<!-- en PDF p.6; unit 26 -->

条件:

<!-- en PDF p.6; unit 27 -->

センサーのデータシートは、各電源の電力オンシーケンスと間隔要件を詳細に説明しています。 振動子による要件を満たしているかどうかを確認してください。 regulator_bulk を使用して、ドライバ内の電源を管理できる ov5695 などの一部のセンサーの電源 vdd の時系列要件はありません。しかし、一部のセンサーには、ov2685.c などのシーケンシャル要件が搭載されています。これは、複数のレギュレータを使用して、ドライバーに個別に制御できます。このような avdd_regulator 、dovdd_regulator など。 是非、ご応募ください。

<!-- en PDF p.7; unit 28 -->

### 1.2 exp_def、hts_defのデフォルト値は何ですか、および {#12-what-are-the-default-values-of-exp_def--hts_def--and}

<!-- en PDF p.7; unit 29 -->

センサードライバーのvts_def

<!-- en PDF p.7; unit 30 -->

センサーベンダーの連絡先情報がある場合は、お問い合わせください。 それ以外の場合は、データシートから対応するレジスタを見つけて、登録リストから初期化時に設定した値を見つけて下さい。 たとえば、ov2685.c を 取ります。

<!-- en PDF p.7; unit 31 -->

```text
#define OV2685_REG_VTS                  0x380e

...

        {0x380e, 0x05},
        {0x380f, 0x0e},

...

                .vts_def = 0x050e,
```

<!-- en PDF p.7; unit 32 -->

0x380e と 0x380f は vts 対応レジスタです。 初期化時に設定した値は0x050eで、vts_defは0x050eです。 exp と hts はデフォルト値を使用し、データシートから直接見つけることができます。 露出やフレームレートを調整するアプリケーションが気に入らない場合は、exp, hts, vtsは必要ありません。 一般的に、RAW形式のセンサーは、これらの3つのパラメータが必要です。

<!-- en PDF p.7; unit 33 -->

### 1.3 link_freqおよびpixel_rateの価値があるべき何 {#13-what-should-be-link_freq-and-pixel_rate-values}

<!-- en PDF p.7; unit 34 -->

link_freqは、MIPIの実周波数を指す。 注意: 24M mclk ではなく、MIPI dn/dp の clk ではない。 ベンダーから最初にチェックするか、データシートが関連するパラメータを持っているかを確認します。 一般的に、link_freqの実際の値は、単位で以下の式の計算結果よりも少ない(Hz)

<!-- en PDF p.7; unit 35 -->

```text
width * height * fps * bits_per_pixel / lanes / 2
```

<!-- en PDF p.7; unit 36 -->

link_freqの実際の値がわからない場合は、オシロスコープで測定できます。 pixel_rateは、秒単位で送信されるピクセル数を指します。 link_freqが決定した後、次の式を計算するために使用できる:

<!-- en PDF p.7; unit 37 -->

```text
link_freq * 2 * lanes / bits_per_pixel
```

<!-- en PDF p.7; unit 38 -->

### 1.4 センサーを確かめる方法はつけられます {#14-how-to-make-sure-a-sensor-is-lighted-up}

<!-- en PDF p.7; unit 39 -->

まず、センサーIDが認識できるので、i2cの読み書きに異常がないはずです。 今回は、名前や解像度などのセンサーの詳細な情報については、メディアctl -p -d /dev/media0 でチェックできるはずです。

<!-- en PDF p.8; unit 40 -->

第二に、上層層が画像をキャプチャすると、MIPI/ISPエラーを報告せずにデータを出力できなければいけません。また、アプリケーションレイヤーはフレームを受け取ることができます。

<!-- en PDF p.8; unit 41 -->

### 1.5 センサー AVL リスト {#15-sensor-avl-list}

<!-- en PDF p.8; unit 42 -->

RGBセンサーAVLはhttps://redmine.rockchip.com.cn/projects/rockchip_camera_module_ support_list/cameraにあります。 サポートリストにセンサーモジュールの詳細な情報が表示されます。 YUVセンサーなどの他の非RGBセンサーなら、カーネルソースコードのドライバ/media/i2c/ディレクトリを直接見つけることができます。 ドライバーはRockchipで全チューニングされています。

<!-- en PDF p.8; unit 43 -->

## 2. . MIPI/ISP 異常 {#2-mipiisp-abnormal}

<!-- en PDF p.8; unit 44 -->

センサーチューニングの初期段階では、次の問題が頻繁に遭遇する:

<!-- en PDF p.8; unit 45 -->

1. フレームデータが受信されず、ISP/MIPI でエラーが報告されていない

<!-- en PDF p.8; unit 46 -->

2. MIPI エラーログの印刷を続けます

<!-- en PDF p.8; unit 47 -->

3. ISPレポートPIC_SIZE_ERROR

<!-- en PDF p.8; unit 48 -->

4. MIPI エラー時折エラー

<!-- en PDF p.8; unit 49 -->

5. MIPI はエラーを報告し、クラッシュするまでエラーを報告します。

<!-- en PDF p.8; unit 50 -->

### 2.1 MIPI で設定する必要があるパラメーター {#21-what-parameters-need-to-be-set-in-mipi}

<!-- en PDF p.8; unit 51 -->

センサーとISP間のMIPI通信では4つのパラメータを設定する必要があります。4 MIPIパラメータの正しさを確認してください。

<!-- en PDF p.8; unit 52 -->

1. センサー出力の決断

<!-- en PDF p.8; unit 53 -->

2. センサーからの出力イメージのフォーマットはYUVかRGB RAW、8ビット、10ビット、または12ビットです

<!-- en PDF p.8; unit 54 -->

3. センサーのMIPIから出力されるink_freq

<!-- en PDF p.8; unit 55 -->

4. センサーに複数のMIPIレーンがある場合、dtsで正しく設定されていることを確認してください

<!-- en PDF p.8; unit 56 -->

### 2.2 フレームデータが受信されず、エラーが報告されない {#22-no-frame-data-is-received-and-no-error-is-reported}

<!-- en PDF p.8; unit 57 -->

ISP/MIPI から

<!-- en PDF p.8; unit 58 -->

1. カーネルログに MIPI に関するエラーがないか確認します。 例えば、dmesg\| grep MIPI でエラーがないかご確認ください。

<!-- en PDF p.8; unit 59 -->

2. カーネルログにセンサーのi2c読み込みと書き込み失敗があるかどうかを確認します。 センサーがレジスタを構成できなかった場合、センサーは正しく初期化されず、出力を有効にしない場合があります。

<!-- en PDF p.8; unit 60 -->

3. MIPIのクラックやデータラインから出力された情報があるかどうかを測定します。 センサーの初期化やハードウェアの解析をお勧めしております。

<!-- en PDF p.9; unit 61 -->

4. 測定中のMIPI信号出力はありますが、エラーが報告されず、データを受信できません。セクション2.1に従って確認してください。 MIPIで設定する必要があるパラメータは、I2C通信ではエラーがないことを確認し、センサーレジスタ初期化リストはセンサーに書かれています センサードライバ、最後にMIPI出力を有効にするにはs_stream() です。 この機能の前に、特にs_power()は、MIPI信号出力がないことを確認してください。 そのため、MIPI コントローラーは s_stream() の前にデータを受信する準備は整えていません。 s_stream() の前にデータが出力されると、MIPIプロトコルヘッダSOT信号の損失が発生することがあります。 カメラセンサー側の時計車を継続モードから継続しないために切り替えます。

<!-- en PDF p.9; unit 62 -->

### 2.3 MIPIエラー {#23-mipi-error}

<!-- en PDF p.9; unit 63 -->

#### 2.3.1 詳細な MIPI エラーメッセージテーブル {#231-the-detailed-mipi-error-message-table}

<!-- en PDF p.9; unit 64 -->

RK3288/RK3399/RK3368 の場合、エラーメッセージテーブルは次のようになります。

<!-- en PDF p.9; unit 65 -->

| エラービット(ビット) | 略語 | 説明 |
| --- | --- | --- |
| 25 | ADD_DATA_OVFLW | 追加のデータ fifo のオーバーフローが発生しました |
| 24 | FRAME_END | 誤りではなくフレームが通常受信されます |
| 23 | ERR_CS | checksum エラー |
| 22 | ERR_ECC1 | 1-bit ecc エラー |
| 21 | ERR_ECC2 | 2-bit ecc エラー |
| 20 | ERR_PROTOCOL | パケットは現在のパケット内で検出される |
| 19:16 | ERR_CONTROL | PPIインターフェイス制御エラーが発生し、レーンごとの1ビット |
| 15:12 | ERR_EOT_SYNC | MIPI EOT(トランスミッション終了)の同期、1ビット/レーン |
| 11:8 | ERR_SOT_SYNC | MIPI SOT(トランスミッション開始)の同期、1ビット/レーン |
| 7:4 | ERR_SOT | MIPI SOT(トランスミッション開始)、車線1ビット |
| 3:0 | SYNC_FIFO_OVFLW | 同期 fifo のオーバーフローが発生した、車線ごとの 1 ビット |

<!-- en PDF p.9; unit 66 -->

RK3326/PX30/RK1808 の場合、次の3つのエラーメッセージテーブルが続きます。

<!-- en PDF p.10; unit 67 -->

| ERR1 エラービット(ビット) | 略語 | 説明 |
| --- | --- | --- |
| 28 | ERR_ECC | ECC のヘリコプター |
| 27:24 | ERR_CRC | クルーズ・ヘリコプター |
| 23:20 | ERR_FRAME_DATA | フレーム伝送は完了しますが、少なくとも1つのCRCの間違いは含まれています |
| 19:16 | ERR_F_SEQ | フレーム番号は、期待に合わない継続的ではありません |
| 15:12 | ERR_F_BNDRY | フレームの開始およびフレームの端は一致しません |
| 11:8 | ERR_SOT_SYNC | MIPI PHY SOT(トランスミッション開始) 同期エラー |
| 7:4 | ERR_EOT_SYNC | MIPI PHY EOT(トランスミッション終了) 同期エラー |

<!-- en PDF p.10; unit 68 -->

| ERR2 エラービット(ビット) | 略語 | 説明 |
| --- | --- | --- |
| 19:16 | ERR_CONTROL |  |
| 15:12 | ERR_ID |  |
| 11:8 | ERR_ECC_CORRECTED |  |
| 7:4 | ERR_SOTHS | フィ・ソスエラー |
| 3:0 | ERR_ESC | HY ESC エラー |

<!-- en PDF p.10; unit 69 -->

よく遭遇した問題の分析については、以下の章をご覧ください。

<!-- en PDF p.10; unit 70 -->

#### 2.3.2 SOT/SOT_SYNCエラーに対処する方法 {#232-how-to-deal-with-sotsot_sync-errors}

<!-- en PDF p.10; unit 71 -->

SOT信号はMIPI_D-PHY_Specificationに準拠する必要があります。 詳細な分析が必要な場合は、インターネットから直接PDF文書を検索し、次の項目に焦点を合わせることが推奨されます。

<!-- en PDF p.10; unit 72 -->

1. 高速データ伝送

<!-- en PDF p.10; unit 73 -->

2. トランスミッションシーケンスの始動

<!-- en PDF p.10; unit 74 -->

3. HSデータ伝送バースト

<!-- en PDF p.10; unit 75 -->

4. 高速クロック伝送

<!-- en PDF p.10; unit 76 -->

5. グローバルオペレーションタイミングパラメータは、一般的には、センサーが他のプラットフォームで調整されている場合、MIPIプロトコルに準拠しない可能性はほとんどありません。 お客様には、次のことを推奨します。

<!-- en PDF p.10; unit 77 -->

1. センサーが実際にMIPIインターフェイスにデータを送信しているかどうかを最初にセンサーベンダーに確認して下さい

<!-- en PDF p.10; unit 78 -->

2. link_freqが正しいか確認して下さい。 SOTシーケンスのThs-settleは、MIPI受信側で正しく設定する必要があるため、link_freqは重要なことです。

<!-- en PDF p.11; unit 79 -->

3. 複数のレーンが使用される場合は、センサーベンダーが伝送用に1レーンに変更できるかご確認ください。

<!-- en PDF p.11; unit 80 -->

#### 2.3.3 CRC/CheckSum(CS)、ECC/ECC1/ECC2のエラーに対処する方法 {#233-how-to-deal-with-crcchecksumcs-eccecc1ecc2-errors}

<!-- en PDF p.11; unit 81 -->

ECC エラーと CS チェックエラーが発生したとき、送信中にデータが不完全であったことを意味します。 以下が示唆されている:

<!-- en PDF p.11; unit 82 -->

1. ハードウェア信号を最初にチェック

<!-- en PDF p.11; unit 83 -->

2. 複数のレーンが使用されている場合は、センサーベンダーが伝送用に1レーンに変更できるかどうかを確認してください。 複数のレーンがうまく同期されていないため、ECCのエラーも発生することがあります。

<!-- en PDF p.11; unit 84 -->

#### 2.3.4 ERR_PROTOCOL/ERR_F_BNDRY の間違いと対処する方法 {#234-how-to-deal-with-err_protocolerr_f_bndry-errors}

<!-- en PDF p.11; unit 85 -->

このエラーは、予想されるETT/SOTが受信されていないことを示します。 そして、SOTとEOTはペアで表示されるはずです。 波形のチェックをおすすめします。

<!-- en PDF p.11; unit 86 -->

#### 2.3.5 受信フレーム 通常、しかし MIPI の間違いは時折出現します {#235-receive-frames-normally-but-mipi-errors-appear-occasionally}

<!-- en PDF p.11; unit 87 -->

MIPI エラーの場合、上記エラー説明を参照してください。 ハードウェアから関連したエラーを解析するのが推奨されます。 特に、画像のキャプチャの初期にMIPIエラーが発生した場合、センサーの電源オン時にMIPI信号出力がある可能性はありますが、プロトコルに合致しませんので、エラーが報告されます。 この場合、以下のように変更を試みることができます。

<!-- en PDF p.11; unit 88 -->

1. 完全なセンサーの初期化を s_power() に入れて下さい。 今回、MIPI受信機がデータを受信しはじめていないため、全てのデータは無視されます。

<!-- en PDF p.11; unit 89 -->

2. s_power() 関数の最後に、センサーの出力を他の言葉で消し、stop_stream() を呼び出す

<!-- en PDF p.11; unit 90 -->

3. start_stream() および stop_stream() では、MIPIの出力はオン/オフのみです。

<!-- en PDF p.11; unit 91 -->

#### 2.3.6 多くのMIPIエラーやクラッシュを報告 {#236-report-many-mipi-errors-or-even-crashes}

<!-- en PDF p.11; unit 92 -->

セクション2.3.5受信枠は通常、フレームを受け取りますが、MIPIエラーは時々出現します。 そのため、MIPI信号が要件を満たしていないため、受信側のMIPIのエラーは電圧割込みであり、中断嵐と最終的にクラッシュにつながる。 通常2.3.5受信枠のセクションに従って効果を取るかどうかを調べることができますが、MIPIエラーは時々出現します。

<!-- en PDF p.12; unit 93 -->

#### 2.3.7 ISP PIC_SIZE_ERROR で対処する方法 {#237-how-to-deal-with-isp-pic_size_error}

<!-- en PDF p.12; unit 94 -->

映像サイズのエラーは、期待する行数と列が受信されていないことを示すISPレベルのエラーです。 そのため、すべてのレベルから解像度のサイズを確認してください。 前のレベル(MIPIの場合)がエラーを報告した場合は、MIPI エラーは最初に解決します。 下記項目をご確認ください。

<!-- en PDF p.12; unit 95 -->

1. DDRの頻度は小さいですか。 DDRの頻度が低すぎて応答速度が不足しているときにもこのエラーが発生することがあります。 誤った場合、DDRの頻度を最高周波数に固定してみましょう: echo パフォーマンス &gt; /sys/class/devfreq/dmc/governor

<!-- en PDF p.12; unit 96 -->

2. ISPリンク全体では、後者のステージの解像度が前段よりも大きいケースがあります。 トピックを調べるために、メディアctl -p -d /dev/media0 を使うことができます。この解像度は、センサー == MIPI_DPHY &gt;= isp_sd 入力 &gt;= isp_sd 出力を満たす必要があります。 手動で変更されていない場合は、デフォルトでこの条件を満たす必要があります。

<!-- en PDF p.12; unit 97 -->

3. センサーの出力解像度は正しいですか? ドライバーコードで解像度が小さくなるようにしましょう。 例えば、ov7251.cのデフォルト解像度は640x480です。

<!-- en PDF p.12; unit 98 -->

```text
static const struct ov7251_mode supported_modes[] = {
        {
                .width = 640,
                .height = 480,
```

<!-- en PDF p.12; unit 99 -->

320x240などの幅と高さを小さくするには、登録設定は変更する必要はありません。センサーの構成サイズが実際の出力サイズを超えるかどうかを確認します。

<!-- en PDF p.12; unit 100 -->

```text
static const struct ov7251_mode supported_modes[] = {
        {
                .width = 320,
                .height = 240,
```

<!-- en PDF p.12; unit 101 -->

## 3. . キャプチャイメージについて {#3-about-capturing-images}

<!-- en PDF p.12; unit 102 -->

キャプチャ画像に関する一般的な問題を紹介します。

<!-- en PDF p.12; unit 103 -->

### 3.1 写真のキャプチャ方法 {#31-ways-to-capture-pictures}

<!-- en PDF p.12; unit 104 -->

RKISP および RKCIF のドライバーは v4l2 インターフェイスを、映像を捕獲するのに次の方法を使うことができます支えます:

<!-- en PDF p.12; unit 105 -->

1. v4l2-ctl ツールを v4l-utils パッケージで使用して、画像をキャプチャします。 チューニングプロセスでは、画像が正常に出力できるかどうかを確認するには、このツールを使用することをお勧めします。 v4l2-ctl は、写真をキャプチャしてファイルとして保存しますが、画像を解析し、それらを表示することはできません。 パースが必要な場合は、mplayer を Ubuntu/Debian や 7yuv などで使用できます。

<!-- en PDF p.13; unit 106 -->

Windows で使用してください。 v4l2-ctl と mplayer ツールの詳細な手順については、「Rockchip_Developer_Guide_Linux_Camera_CN.pdf」を参照してください。 v4l2-ctl は、詳細な v4l2-ctl --help ドキュメントも付属しています。

<!-- en PDF p.13; unit 107 -->

2. RKが提供するLinux SDKには、qcameraアプリケーションアプリが搭載されています。カメラアプリをデスクトップに直接開くと、ビデオデバイスとプレビューを選択します。このアプリはQtに基づいてデモです。 顧客プロジェクトでは、自社でアプリを開発するのがおすすめです。

<!-- en PDF p.13; unit 108 -->

3. gstreamer の v4l2src プラグインを使用して、 /dev/video デバイスから画像を取得し、画面に表示します。 RK が提供する Linux SDK には、ディレクトリ /rockchip_test/camera/ の下のスクリプトがいくつか含まれています。 まずは参照してください。 注意: RK は、rkisp、rkv4l2src などの複数の gstreamer isp プラグインの複数のバージョンを提供しており、サポートされていない。 直接gstreamerに付属するv4l2srcプラグインを使用してください。 主理由は3Aです。rkispやrkv4l2srcで調整する必要はありません。 rkispによって運転される細部v4l2インターフェイスのための第4章について3Aはより標準化されます参照して下さい

<!-- en PDF p.13; unit 109 -->

4. vlc などのオープンソースツールは、apt で vlc をインストールした後、Debian システムで使用されます。次のコマンドを使用して、画面にカメライメージを表示できます。

<!-- en PDF p.13; unit 110 -->

```text
vlc v4l2:///dev/video1:width=640:height=480
```

<!-- en PDF p.13; unit 111 -->

注意: ビデオ ユーザー グループまたは root スーパーユーザ権限の許可が必要です。

<!-- en PDF p.13; unit 112 -->

### 3.2 キャプチャされた画像の色が間違っており、 {#32-the-color-of-the-captured-image-is-wrong-and-the}

<!-- en PDF p.13; unit 113 -->

明るさは明らかに暗いですかより軽くです

<!-- en PDF p.13; unit 114 -->

センサーの種類に応じて:

<!-- en PDF p.13; unit 115 -->

1. RGGB、BGGRなどのRAW RGBの出力がセンサーの場合 普通に動くのは3Aが必要です。 チャプター4 チャプター3Aについて 3Aが正常に動作しているときは、解析/表示画像が正しいか、UVコンポーネントが逆転しているかを確認してください。

<!-- en PDF p.13; unit 116 -->

2. センサーが出力される場合、またはRGB565、RGB888のようなRGBは、この時点でISPはバイパス状態にある場合、色が間違っている場合は、センサーの出力フォーマットが誤って設定されているかどうか、UVコンポーネントが逆にされているかどうかを確認してください。 正しいと確認した際は、センサーベンダーに接触することをお勧めします。明るさが明らかに間違っている場合は、センサーベンダーにお問い合わせください

<!-- en PDF p.14; unit 117 -->

### 3.3 ISPトポロジーとメディアクタルの使い方 {#33-what-is-isp-topology-and-how-to-use-media-ctl}

<!-- en PDF p.14; unit 118 -->

コマンド

<!-- en PDF p.14; unit 119 -->

RKISP または RKCIF は複数のセンサー、時間軸の多重化に接続することができます。同時に、RKISP はまた複数のレベルの切断機能を備えています。 そのため、各ノードはトポロジーによって接続され、メディア・クトルでパラメータを個別に設定できます。 メディア・クトルの使用について、Rockchip_Developer_Guide_Linux_Camera_CN.pdfのドキュメントに詳細が記載されています。

<!-- en PDF p.14; unit 120 -->

#### 3.3.1 1つのISPが複数のセンサーに接続する方法 {#331-how-does-one-isp-connect-to-multiple-sensors}

<!-- en PDF p.14; unit 121 -->

複数のセンサーを接続できますが、複数のセンサーを同時接続するだけで接続できます。 dts の設定により、複数のセンサーを MIPI DPHY にリンクした後、メディアctl でセンサーを切り替えることができます。

<!-- en PDF p.14; unit 122 -->

### 3.4 キャプチャされたRAW画像がそのまま同じかどうか {#34-whether-captured-raw-images-are-exactly-the-same-as}

<!-- en PDF p.14; unit 123 -->

オリジナルイメージ

<!-- en PDF p.14; unit 124 -->

ISP が RAW 画像をキャプチャ (RGGB、BGGR など) をバイパスモードにすると、8bit のアライメントが必要です。8bit 未満の場合、低ビットは 0 で埋められます。これは 8bit、16bit オリジナル画像、アプリケーションによってキャプチャされた画像が元のもので、10bit、12bit 元の画像が入力されていない場合、 各ピクセルの低ビットは、MPに対応したビデオデバイスのみがRAW画像を出力できるため、RAW画像出力をサポートできません。

<!-- en PDF p.14; unit 125 -->

### 3.5 ISP出力2チャンネル(MP、SP)の使い方 {#35-how-does-isp-output-two-channels-mp-sp}

<!-- en PDF p.14; unit 126 -->

同時通訳

<!-- en PDF p.14; unit 127 -->

RKISPは、SPとMPの2つの出力をそれぞれに分けて、センサー、SP、MPの画像から切り出し、変更することができます。同時に出力します。 SPとMPの詳細な映像処理機能については、「Rockchip_Developer_Guide_Linux_Camera_CN.pdf」をご覧ください。 SPとMPの両方の出力RGBまたはYUVのみが同時に出力できます。 MP が RAW 画像を出力すると、SP から出力されない

<!-- en PDF p.14; unit 128 -->

### 3.6 ISPは機能を拡大します {#36-does-isp-have-amplify-function}

<!-- en PDF p.14; unit 129 -->

ハードウェア上での対応はありますが、使用はお勧めできません。 ドライバーのデフォルトでオフにしてもOKです。

<!-- en PDF p.15; unit 130 -->

### 3.7 ISPは回転機能を持っていません {#37-does-isp-have-rotation-function}

<!-- en PDF p.15; unit 131 -->

ナンバー 回転機能が必要な場合は、次のことをお勧めします。フリップなら、ミラーは、センサーがこの機能を持っているかどうかを最初にチェックします。そうなら、直接使用してください。 これは、センサーフリップ、ミラー、RGAモジュールが考慮されていない場合、最も効率的なことです。そのコードとデモは、外部/linux-rga/ディレクトリにあり、関連する文書はdocs/ディレクトリにあります。

<!-- en PDF p.15; unit 132 -->

### 3.8 グレーイメージをキャプチャする方法 {#38-how-to-capture-a-gray-image}

<!-- en PDF p.15; unit 133 -->

ISP が YUV やセンサー出力を出力できる限り Y8 グレー画像で、アプリケーションは V4L2_PIX_FMT_GREY (GREY の FourCC) 形式を使用して画像を直接キャプチャできます。

<!-- en PDF p.15; unit 134 -->

### 3.9 RGB イメージでサポートされているフォーマット {#39-which-formats-are-supported-by-rgb-images}

<!-- en PDF p.15; unit 135 -->

まず、SP は RGB 出力のみをサポートできるので、フォーマットは V4L2_PIX_FMT_XBGR32、V4L2_PIX_FMT_RGB565 です。 XBGR32(対応するFourCCはXR24)には、R、G、B、Xの4つのコンポーネントが含まれており、Xコンポーネントは常に0です。 RGB888 をサポートしていません。つまり、24bit 形式の出力です。

<!-- en PDF p.15; unit 136 -->

### 3.10 素早く画面なしでボードをプレビューする方法 {#310-how-to-quickly-preview-a-board-without-screen}

<!-- en PDF p.15; unit 137 -->

SDK の外部/uvc_app/ディレクトリは、ボードを UVc カメラにシミュレートする機能を提供します。 ディレクトリ内の導入ファイルとコードを参照して下さい。 基板がPCに接続された後、USBカメラが認識でき、画像のプレビューができます。

<!-- en PDF p.15; unit 138 -->

### 3.11 SPとMPを区別する方法 {#311-how-to-distinguish-sp-and-mp}

<!-- en PDF p.15; unit 139 -->

メディアctl -p -d /dev/media0 (複数のメディアデバイスがある場合、 /dev/media1、 /dev/media2 も試すことができます) は、トポロジーを参照し、出力の部分を次のようにリストするために使用できます。

<!-- en PDF p.15; unit 140 -->

```text
# media-ctl -p -d /dev/media0
...
- entity 2: rkisp1_mainpath (1 pad, 1 link)              //Means the entity is
MP(MainPath)
            type Node subtype V4L flags 0
            device node name /dev/video1                 //The corresponding
device node is/dev/video1
        pad0: Sink
                <- "rkisp1-isp-subdev":2 [ENABLED]

- entity 3: rkisp1_selfpath (1 pad, 1 link)              //Means the entity is
SP(SelfPath)
            type Node subtype V4L flags 0
```

<!-- en PDF p.16; unit 141 -->

```text
            device node name /dev/video2                 //The corresponding
device node is/dev/video2
        pad0: Sink
                <- "rkisp1-isp-subdev":2 [ENABLED]
...
```

<!-- en PDF p.16; unit 142 -->

いくつかのケースでは、メディアctlコマンドがない場合、/sys/ ノードを以下のように検索できます。

<!-- en PDF p.16; unit 143 -->

```text
# grep '' /sys/class/video4linux/video*/name
/sys/class/video4linux/video0/name:stream_cif
/sys/class/video4linux/video1/name:rkisp1_mainpath       # Corresponding MP
node/dev/video1
/sys/class/video4linux/video2/name:rkisp1_selfpath       # Corresponding SP
Node/dev/video2
/sys/class/video4linux/video3/name:rkisp1_rawpath
/sys/class/video4linux/video4/name:rkisp1_dmapath
/sys/class/video4linux/video5/name:rkisp1-statistics
/sys/class/video4linux/video6/name:rkisp1-input-params
```

<!-- en PDF p.16; unit 144 -->

## 4. . 3Aについて {#4-about-3a}

<!-- en PDF p.16; unit 145 -->

センサが3Aチューニングを必要とする場合、RAW BAYER RGBフォーマットの RGGB, BGGR など。センサーから出力するフォーマットは、RKISPでは画像処理を行う必要があります。 camera_engine_rkispのバージョンによっては、3A処理方法が異なります。 camera_engine_rkispを最新バージョンにアップグレードするのが推奨されます。 まずは、サポートリストにあるモジュールがサポートリストにあるかどうかを確かめてください。サポートリストに既にある方は、外部/camera_engine_rkisp/iqfiles/ディレクトリに対応するxmlファイルがないか確認します。それ以外の場合は、ビジネスでモジュールチューニングアプリケーションを適用するかご確認ください。

<!-- en PDF p.16; unit 146 -->

### 4.1 camera_engine_rkispのバージョンを確認する方法 {#41-how-to-confirm-the-version-of-camera_engine_rkisp}

<!-- en PDF p.16; unit 147 -->

1. ソースコードからチェック

<!-- en PDF p.16; unit 148 -->

```text
  # grep CONFIG_CAM_ENGINE_LIB_VERSION interface/rkisp_dev_manager.h
  define CONFIG_CAM_ENGINE_LIB_VERSION "v2.2.0"           # The output v2.2.0 is
the version number of librkisp.so
```

<!-- en PDF p.16; unit 149 -->

2. 実行ログから確認

<!-- en PDF p.16; unit 150 -->

```text
  # persist_camera_engine_log=0x4000 rkisp_3A_server --mmedia=/dev/media1 | grep
"CAM ENGINE LIB VERSION"
        CAM ENGINE LIB VERSION IS v2.2.0                # The output v2.2.0 is
the version number of librkisp.so
```

<!-- en PDF p.17; unit 151 -->

バージョン番号がv2.2.0より下がっている場合は、v2.2.0 または新しいバージョンにアップグレードしてください。

<!-- en PDF p.17; unit 152 -->

#### 4.1.1 rkispカーネルドライバのバージョン番号を確認する方法 {#411-how-to-confirm-the-version-number-of-rkisp-kernel-driver}

<!-- en PDF p.17; unit 153 -->

必要はcamera_engine_rkispによって

<!-- en PDF p.17; unit 154 -->

camera_engine_rkispはカーネルドライババージョンの要件を持っているので、rkispドライバが最新であることを確認する必要があります。

<!-- en PDF p.17; unit 155 -->

1. カーネルソースコードからISPドライババージョンをチェック

<!-- en PDF p.17; unit 156 -->

```text
  # grep RKISP1_DRIVER_VERSION drivers/media/platform/rockchip/isp1/version.h
  define RKISP1_DRIVER_VERSION KERNEL_VERSION(0, 1, 0x5) # The output v0.1.5 is
the version number of the rkisp driver
```

<!-- en PDF p.17; unit 157 -->

2. カーネルログからISPドライババージョンをチェック

<!-- en PDF p.17; unit 158 -->

```text
# dmesg  | grep "rkisp1 driver version"
[    0.867864] rkisp1 ff4a0000.rkisp1: rkisp1 driver version: v00.01.05
```

<!-- en PDF p.17; unit 159 -->

### 4.2 camera_engine_rkispをアップグレードする方法 {#42-how-to-upgrade-camera_engine_rkisp}

<!-- en PDF p.17; unit 160 -->

部品は3つあります:

<!-- en PDF p.17; unit 161 -->

1. camera_engine_rkispの本体は、SDKの外部/camera_engine_rkispディレクトリにあり、gitやrepoツールで直接更新できます。 他のSDKでディレクトリに影響を与えずにディレクトリを更新することができます。

<!-- en PDF p.17; unit 162 -->

2. カーネルは、外部/camera_engine_rkisp ディレクトリの git log をチェックすることで、camera_engine_rkisp の要件に応じてアップグレードされ、カーネルの rkisp ドライバーのバージョン番号が確認できます。 たとえば:

<!-- en PDF p.17; unit 163 -->

```text
# git log
commit e456a50a5524792d64dac384604d4136a697deac
Author: ZhongYichong <zyc@rock-chips.com>
Date:   Mon Jul 1 11:26:32 2019 +0800

    librkisp: v2.2.0

    (BY ZSQ: UPDATE v2.2.0 iq version: from v1.4.0 to v1.5.0)

    3A lib version:
      af:  v0.2.17
      awb: v0.0.e
      aec: v0.0.e
    iq version: v1.5.0
    iq magic version code: 706729
```

<!-- en PDF p.18; unit 164 -->

```text
matched rkisp1 driver version:
  v0.1.5                 # The needed kernel driver version is v0.1.5

Change-Id: I3d2adb949dadec259b9ba587a3e3b2770a1c155d
Signed-off-by: ZhongYichong <zyc@rock-chips.com>
Signed-off-by: Shunqian Zheng <zhengsq@rock-chips.com>
```

<!-- en PDF p.18; unit 165 -->

3. ビルドルートの camera_engine_rkisp のコンパイルスクリプトは、ビルドルート/パッケージ/ロックチップ/ camera_engine_rkisp のディレクトリにあります。 ビルドルート全体をアップデートするのが便利でなければ、このディレクトリを単独で更新できます。

<!-- en PDF p.18; unit 166 -->

### 4.3 3Aが動作しているかどうかを適切に確認する方法 {#43-how-to-confirm-whether-3a-is-working-properly}

<!-- en PDF p.18; unit 167 -->

camera_engine_rkispが既にv2.2.0以降バージョンであることを確認してください。 画像をキャプチャすることで、画像の色や露出が正常かどうかを確認します。 同時に、背景にrkisp_3A_serverプロセスがあるかどうかを調べることにより、次のようになります。

<!-- en PDF p.18; unit 168 -->

```text
# ps -ef | grep rkisp_3A_server
  706 root      9176 S    /usr/bin/rkisp_3A_server --mmedia=/dev/media1
  746 root      2408 S    grep rkisp_3A_server
# pidof rkisp_3A_server
706
```

<!-- en PDF p.18; unit 169 -->

処理番号 706 が rkisp_3A_server であることがわかります。

<!-- en PDF p.18; unit 170 -->

#### 4.3.1 rkisp_3A_serverプロセスが見つからなかった {#431-did-not-found-the-rkisp_3a_server-process}

<!-- en PDF p.18; unit 171 -->

1. 最初に /usr/bin/rkisp_3A_server 実行ファイルが存在するかどうかを確認します。そうでない場合は、camera_engine_rkisp のバージョンを確認し、それをビルドしてください。

<!-- en PDF p.18; unit 172 -->

2. /var/log/syslog に rkisp_3A 関連のエラーがないか確認してください。 もしそうなら、詳細なエラーが何であるか、センサーモジュールに対応したxmlが見つけられていないか、一致しないかを確認してください。

<!-- en PDF p.18; unit 173 -->

3. シェルでrkisp_3A_server --mmedia=/dev/media0を実行します(複数の /dev/media デバイスがある場合、 /dev/videoに対応するものを選択します)。別のシェルから写真をキャプチャし、rkisp_3A_serverに対応するエラーメッセージを取得する

<!-- en PDF p.18; unit 174 -->

#### 4.3.2 rkisp_3A_serverを始める方法 {#432-how-to-start-rkisp_3a_server}

<!-- en PDF p.18; unit 175 -->

Linux SDK では、rkisp_3A_server はスクリプト /etc/init.d/S40rkisp_3A で起動し、バックグラウンドで実行されます。 /etc/init.d/S40rkisp_3Aファイルが検出されていない場合は、ビルドルートパッケージコンパイルスクリプトのcamera_engine_rkispのバージョンとビルドルートパッケージコンパイルスクリプトを確認してください。

<!-- en PDF p.19; unit 176 -->

#### 4.3.3 センサーIQの設定の名前とパスを確かめる方法 {#433-how-to-make-sure-the-name-and-path-of-sensor-iq-configuration}

<!-- en PDF p.19; unit 177 -->

ファイル(xml)

<!-- en PDF p.19; unit 178 -->

センサーのiqファイルは3つの部品から成っています、

<!-- en PDF p.19; unit 179 -->

1. センサーのタイプ、ov5695のような、imx327

<!-- en PDF p.19; unit 180 -->

2. モジュール名は、例えば、rk3326/px30 rk evbボードで定義され、名前は "TongJu":ロックチップ、カメラモジュール名 = "TongJu"です。

<!-- en PDF p.19; unit 181 -->

3. モジュールレンズ名は、dts で定義されている、例えば、次の "CHT842-MD": ロックチップ、カメラモジュールの名前 = "CHT842-MD"; 上記の例の iqファイル名は: /etc/iqfiles/ディレクトリに格納される ov5695_TongJu_CHT842-MD.xml. ケースに敏感なことに注意して下さい。

<!-- en PDF p.19; unit 182 -->

### 4.4 マニュアルで露出する方法 {#44-how-to-manually-expose}

<!-- en PDF p.19; unit 183 -->

マニュアル露出の場合、rkisp_3A_serverプロセスは最初に終了しなければなりません。 すると、rkisp_demo.cppプログラムやlibrkisp_api.soのソースコードを参照することができます。

<!-- en PDF p.19; unit 184 -->

### 4.5 librkispログを開く方法 {#45-how-to-open-librkisp-log}

<!-- en PDF p.19; unit 185 -->

環境変数 persist_camera_engine_log を設定することで、対応するビットは以下のようにリストされます。

<!-- en PDF p.19; unit 186 -->

```text
bits:    23-20   19-16 15-12  11-8  7-4   3-0
module: [xcore]  [ISP] [AF]   [AWB] [AEC] [NO]

0: error
1: warning
2: info
3: verbose
4: debug
```

<!-- en PDF p.19; unit 187 -->

例えば、ISP と AWB のデバッグログを開きます。

<!-- en PDF p.19; unit 188 -->

```text
# /etc/init.d/S40rkisp_3A stop
# export persist_camera_engine_log=0x040400
# /usr/bin/rkisp_3A_server --mmedia=/dev/media0
```

<!-- en PDF p.20; unit 189 -->

![出典技術図・EN PDF p.20](/docs/rockchip-linux44-camera-troubleshooting/assets/en-p020-vector-01.webp)

## 5. .. 応用開発 {#5-application-development}

<!-- en PDF p.20; unit 190 -->

### 5.1 C言語参照デモ {#51-c-language-reference-demo}

<!-- en PDF p.20; unit 191 -->

1. RK が提供する Linux SDK には、rkisp_demo ツールとソースコード rkisp_demo が含まれているので、画像のキャプチャに使用できるシンプルなツールです。 v4l2-ctl ツールと同様に、rkisp_demo は画像を表示できません。 主に参照用のソースコードを提供します。 ソースコードは、外部/camera_engine_rkisp/appsディレクトリにあります。 ソースコードが日付外の場合、ソースコードは外部/camera_engine_rkisp/testsディレクトリにあります。

<!-- en PDF p.20; unit 192 -->

2. RK が提供する Linux SDK には、rkisp_api.so 動的リンクライブラリとソースコードが含まれているため、ベースを変更したり、C 言語を使用してプログラムを開発したりできます。ソースコードは、外部/camera_engine_rkisp/apps ディレクトリにあります。 お使いのコードが日付外で、ディレクトリが見つからない場合は、更新してください。

<!-- en PDF p.20; unit 193 -->

### 5.2 DMAバッファと利点は何ですか {#52-what-is-dma-buffer-and-what-are-the-benefits}

<!-- en PDF p.20; unit 194 -->

DMA バッファは、ドライバーが割り当てられたメモリの一部です。 このバッファは複数のカーネルモジュール間で共有してメモリコピーを削減できます。 特に画像処理では、性能を最適化し、DDR負荷を削減できます。 例えば、mpp でカメライメージをエンコードする必要があります。

<!-- en PDF p.20; unit 195 -->

RKISP DMA バッファ共有 MPP コーディング

<!-- en PDF p.20; unit 196 -->

RKISPは他のモジュール(MPP、RGAのような)からDMAの緩衝を受け取り、また他のモジュールにメモリを割り当て、DMAの緩衝を輸出できます。 詳細は、librkisp_api.soライブラリのソースコードを参照してください。

## ソースコードの相違点 {#source-code-differences}

メインテキストは言語ソースに従います。 RU/DEはENに従う。 他のソースからの異なるコードのフラグメントは、コメント/レイアウトの違いを含む、以下に保存されます。 これらは、結合された実行スクリプトではなく独立した例です。 ソースパラメータは無声に過渡されませんでした。

CN PDF p.13 · 108**

```text
# media-ctl -p -d /dev/media0
...
- entity 2: rkisp1_mainpath (1 pad, 1 link)              //表⽰该entity是
MP(MainPath)
            type Node subtype V4L flags 0
            device node name /dev/video1                 //对应的设备节点
是/dev/video1
        pad0: Sink
                <- "rkisp1-isp-subdev":2 [ENABLED]

- entity 3: rkisp1_selfpath (1 pad, 1 link)              //表⽰该entity是
SP(SelfPath)
            type Node subtype V4L flags 0
            device node name /dev/video2                 //对应的设备节点
是/dev/video2
        pad0: Sink
                <- "rkisp1-isp-subdev":2 [ENABLED]
```

CN PDF p.14・109**

```text
...
```

CN PDF p.14・111**

```text
# grep '' /sys/class/video4linux/video*/name
/sys/class/video4linux/video0/name:stream_cif
/sys/class/video4linux/video1/name:rkisp1_mainpath       # MP节点对应/dev/video1
/sys/class/video4linux/video2/name:rkisp1_selfpath       # SP节点对应/dev/video2
/sys/class/video4linux/video3/name:rkisp1_rawpath
/sys/class/video4linux/video4/name:rkisp1_dmapath
/sys/class/video4linux/video5/name:rkisp1-statistics
/sys/class/video4linux/video6/name:rkisp1-input-params
```

CN PDF p.14 · 116**

```text
  # grep CONFIG_CAM_ENGINE_LIB_VERSION interface/rkisp_dev_manager.h
  define CONFIG_CAM_ENGINE_LIB_VERSION "v2.2.0"           # 输出的v2.2.0是
librkisp.so的版本号
```

CN PDF p.14 · 118**

```text
  # persist_camera_engine_log=0x4000 rkisp_3A_server --mmedia=/dev/media1 | grep
"CAM ENGINE LIB VERSION"
        CAM ENGINE LIB VERSION IS v2.2.0                # 输出的v2.2.0是librkisp.so
的版本号
```

CN PDF p.15・122**

```text
  # grep RKISP1_DRIVER_VERSION drivers/media/platform/rockchip/isp1/version.h
  define RKISP1_DRIVER_VERSION KERNEL_VERSION(0, 1, 0x5) # 输出的v0.1.5是rkisp驱动的
版本号
```

CN PDF p.15・129**

```text
# git log
commit e456a50a5524792d64dac384604d4136a697deac
Author: ZhongYichong <zyc@rock-chips.com>
Date:   Mon Jul 1 11:26:32 2019 +0800

    librkisp: v2.2.0

    (BY ZSQ: UPDATE v2.2.0 iq version: from v1.4.0 to v1.5.0)

    3A lib version:
      af:  v0.2.17
      awb: v0.0.e
      aec: v0.0.e
    iq version: v1.5.0
    iq magic version code: 706729

    matched rkisp1 driver version:
      v0.1.5                 # 所需要的kernel驱动版本为v0.1.5

    Change-Id: I3d2adb949dadec259b9ba587a3e3b2770a1c155d
    Signed-off-by: ZhongYichong <zyc@rock-chips.com>
    Signed-off-by: Shunqian Zheng <zhengsq@rock-chips.com>
```

{% endraw %}
