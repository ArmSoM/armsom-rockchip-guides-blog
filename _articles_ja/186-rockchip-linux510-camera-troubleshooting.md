---
title: RockchipLinux 5.10カメラのトラブルシューティング:センサー、MIPI、3A、高速ブートとAOV
description: RockchipLinux 5.10カメラのトラブルシューティング:センサー、MIPI、3A、高速ブートとAOV・V1.0.3
excerpt: RockchipLinux 5.10カメラのトラブルシューティング:センサー、MIPI、3A、高速ブートとAOV
translation_key: 186-rockchip-linux510-camera-troubleshooting
slug: 186-rockchip-linux510-camera-troubleshooting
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



プラットホームの参照: ベンダV1.0.3、RV1106/RV1103/RV1103B/RV1106B; Linux 5.10+。 カメラドライバー、センサーの統合、キャプチャ、デバッグは、以下の完全な技術章でカバーされます。 特定のArmSoMボード/BSP/SDK/kernelの組み合わせは、検証されていない:回路図、インターフェイス、電源/クロック、ドライバ、IQファイルをチェックします。 ベンダーの材料、ArmSoMテストではなく、ハードウェアコマンドが実行されていない例と測定値です。 ZHは中国オリジナルの図を使用しています。EN/RU/DEは英語の原物を使用します。



[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)



<!-- en PDF p.5; unit 0 -->

## 1. . センサー関連の問題 {#1-sensor-related-issues}

<!-- en PDF p.5; unit 1 -->

### 1.1 センサーID 検出されない、I2C コミュニケーション失敗 {#11-sensor-id-not-detected-i2c-communication-failure}

<!-- en PDF p.5; unit 2 -->

センサーIDが検出されていない場合、RKISPやRKCIFに関係がないため、要件を満たしていないセンサーのパワーアップシーケンスによるものです。 下記注文にてトラブルシューティングを行ってください。

<!-- en PDF p.5; unit 3 -->

1. センサーの7ビットI2CスレーブIDは正しいですか? 8ビットIDとして誤って記述されていないことを確認してください。

<!-- en PDF p.5; unit 4 -->

2. 正しく出力されるmclkであり、電圧振幅は適切ですか? 一般的には、24MHzで動作しますが、27MHzも利用可能です。

<!-- en PDF p.5; unit 5 -->

3. 主にavdd、dvdd、パワーダウン、リセットを含む、必要な要件を満たすセンサーの電源アップシーケンスです。

<!-- en PDF p.5; unit 6 -->

#### 1.1.1 7ビットアドレスとは {#111-what-is-the-7-bits-address}

<!-- en PDF p.5; unit 7 -->

8ビットの中で最も重要なビット(LSB)はR / Wを表し、7ビットはi2cスレーブIDを表します。

<!-- en PDF p.5; unit 8 -->

#### 1.1.2 24M mclkおよびVDDの力を検出することを可能にしないで下さい {#112-unable-to-detect-24m-mclk-and-vdd-power-after-booting}

<!-- en PDF p.5; unit 9 -->

センサードライバの実装では、mclkと電源は、必要に応じてのみ有効になります。したがって、それらは起動後にオフにすることがデフォルトです。 デバッグ目的では、ドライバーのpower_off()機能の実装についてコメントアウトできます。これにより、電力を削減し、測定を容易にします。

<!-- en PDF p.5; unit 10 -->

#### 1.1.3 それでも 24M の mclk を検出できません。 {#113-still-unable-to-detect-24m-mclk}

<!-- en PDF p.5; unit 11 -->

振動子を使用するときは、オシロスコープの帯域幅が十分かどうかを確認してください。 少なくとも48Mの帯域幅を持つことをお勧めします。

<!-- en PDF p.5; unit 12 -->

1. センサーが正しくmclkを有効にしていません。 drivers/media/i2c/ov5695.cのmclkの操作を参照してください。

<!-- en PDF p.5; unit 13 -->

2. gpioは他のモジュールによって占有されるかもしれません。 そのような場合、カーネルログは一般的に対応するプロンプトを提供します。 ioコマンドでピンCtrlレジスタの設定が正しいか確認することもできます。

<!-- en PDF p.6; unit 14 -->

#### 1.1.4 センサーの電源アップシーケンスを確認します {#114-verifying-the-power-up-sequence-of-the-sensor}

<!-- en PDF p.6; unit 15 -->

センサーのデータシートは、電源ごとのパワーアップシーケンスとタイミングの要件の詳細な説明を典型的に提供します。 これらの要件が満たされているかどうかを確認するには、オシロスコープを使用してください。 ov5695などの一部のセンサーは、電源のvddの特定のタイミング要件がない場合、ドライバはregulator_bulkを使用して電源を管理できます。 しかし、ov2685.cのような他の、特定の順次要件を持っていて、そのドライバは、avdd_regulatorやdovdd_regulatorなどの電源を制御するために、複数の規制当局を使用しています。 実際の状況に応じて、適切な方法をお選びください。

<!-- en PDF p.6; unit 16 -->

### 1.2 exp_def、hts_def のデフォルト値は何ですか、および {#12-what-are-the-default-values-for-exp_def--hts_def--and}

<!-- en PDF p.6; unit 17 -->

センサードライバーのvts_def

<!-- en PDF p.6; unit 18 -->

センサーメーカーの連絡先情報がある場合は、その情報を入手するために連絡してください。 それ以外の場合は、Datasheet を参照して、対応するレジスタを見つけ、レジスタリストから初期化時に設定した値を見つけます。 ov2685.cを例に挙げる:

<!-- en PDF p.6; unit 19 -->

```text
#define OV2685_REG_VTS                  0x380e

...

        {0x380e, 0x05},
        {0x380f, 0x0e},

...

                .vts_def = 0x050e,
```

<!-- en PDF p.6; unit 20 -->

VTSに対応するレジスタは0x380eと0x380fで、初期化時に設定した値は0x050eなので、vts_defは0x050eです。 exp と hts のデフォルト値は、Datasheet に直接表示できます。 露出やフレームレートを調整するアプリケーションが期待されていない場合は、exp、hts、vtsを使用する必要はありません。 一般的に、RAW形式は3つのパラメータを要求します。

<!-- en PDF p.6; unit 21 -->

### 1.3 link_freqおよびpixel_rateの価値が何であるか {#13-what-should-the-values-of-link_freq-and-pixel_rate}

<!-- en PDF p.6; unit 22 -->

なるほど

<!-- en PDF p.6; unit 23 -->

link_freqは、MIPIクロックの実際の周波数を指します。 24Mのmclkではなく、MIPI dn/dpクロックではないことに注意してください。 製造元から問い合わせる、または関連するパラメータのデータシートをチェックするのが最善です。 一般的に、link_freqの実際の値は、単位が(Hz)である場合、次の式で計算された結果よりも少なくてはならない。

<!-- en PDF p.6; unit 24 -->

```text
link_freq = width * height * fps * bits_per_pixel / lanes / 2
```

<!-- en PDF p.7; unit 25 -->

link_freqの実際の値がまだ不明な場合は、オシロスコープで測定できます。 pixel_rateは、秒単位で送信されるピクセル数を指します。 link_freqが固定されると、次の式で計算できます。

<!-- en PDF p.7; unit 26 -->

```text
pclk = link_freq * 2 * lanes / bits_per_pixel
```

<!-- en PDF p.7; unit 27 -->

### 1.4 センサーがリットアップしているかどうかを判断する方法 {#14-how-to-determine-if-the-sensor-is-lit-up}

<!-- en PDF p.7; unit 28 -->

まず、センサーIDを認識する必要があります。つまり、I2Cの読み込みと書き込みに異常がないはずです。 この時点で、メディアctl -p -d /dev/media0 を使用すると、名前や解像度などのセンサーの特定の情報を見ることができます。 以下に示すように:

<!-- en PDF p.7; unit 29 -->

```text
# media-ctl -p -d /dev/media0 | tail -n 30
                -> "rkcif_tools_id2":0 []
        pad11: Source
                -> "stream_cif_mipi_id0":0 []
                -> "stream_cif_mipi_id1":0 []
                -> "stream_cif_mipi_id2":0 []
                -> "stream_cif_mipi_id3":0 []
                -> "rkcif_scale_ch0":0 []
                -> "rkcif_scale_ch1":0 []
                -> "rkcif_scale_ch2":0 []
                -> "rkcif_scale_ch3":0 []
                -> "rkcif_tools_id0":0 []
                -> "rkcif_tools_id1":0 []
                -> "rkcif_tools_id2":0 [ENABLED]

- entity 58: rockchip-csi2-dphy0 (2 pads, 2 links)
             type V4L2 subdev subtype Unknown flags 0
             device node name /dev/v4l-subdev1
        pad0: Sink
                [fmt:SBGGR10_1X10/2688x1520@10000/300000 field:none]
                <- "m00_b_sc450ai 4-0030":0 [ENABLED]
        pad1: Source
                -> "rockchip-mipi-csi2":0 [ENABLED]

- entity 63: m00_b_sc450ai 4-0030 (1 pad, 1 link)
             type V4L2 subdev subtype Sensor flags 0
             device node name /dev/v4l-subdev2
        pad0: Source
                [fmt:SBGGR10_1X10/2688x1520@10000/300000 field:none]
                -> "rockchip-csi2-dphy0":0 [ENABLED]
```

<!-- en PDF p.7; unit 30 -->

メディアctl や v4l2-ctl がコンパイルされていない場合、システムにパッケージ化されていない場合は、関連するセンサーが正常に検出されるかどうかを確認するには、dmesg を使用してカーネルログを印刷する必要があります。 第二に、アプリケーションレイヤーで画像をキャプチャする際には、MIPI/ISP関連のエラーを報告することなくデータを出力することができ、アプリケーションレイヤーはフレームを受け取ることができます。

<!-- en PDF p.8; unit 31 -->

### 1.5 センサーの刻印された出力を設定する方法 {#15-how-to-set-sensor-cropped-output}

<!-- en PDF p.8; unit 32 -->

大きい解像度から出力用に小さいものまでセンサーをクロップする必要がある場合があります。 センサードライバとIQファイルを変更することで達成できるもの 主にxxxx_get_selectionインターフェイスの実装を構成することによって、センサードライバファイルを変更します。 たとえば、sc530aiセンサーを取込むと、センサーの解像度を2880x161616から2560x1440の作物出力に変更し、変更されたコードは以下の通りです。

<!-- en PDF p.8; unit 33 -->

```text
  +++ b/drivers/media/i2c/sc530ai.c
  @@ -1593,8 +1593,8 @@ static int sc530ai_open(struct v4l2_subdev *sd, struct
v4l2_subdev_fh *fh)
   }
   #endif

  -#define DST_WIDTH 2880
  -#define DST_HEIGHT 1616
  +#define DST_WIDTH 2560
  +#define DST_HEIGHT 1440
```

<!-- en PDF p.8; unit 34 -->

対応するセンサーIQファイル内の解像度をクロップされた出力解像度に変更します。 IQファイル内の解像度を変更する手順については、セクション4を参照してください。 センサーIQファイルの解像度を修正する方法.

<!-- en PDF p.8; unit 35 -->

### 1.6 i2ctransferツールの使用 {#16-usage-of-the-i2ctransfer-tool}

<!-- en PDF p.8; unit 36 -->

センサードライバは、I2Cデバイスとして、デバッグ中にセンサーのレジスタ値への読み書きを必然的に要求します。 i2ctransferツールを使用する一般的な方法を紹介します。

<!-- en PDF p.8; unit 37 -->

```text
# i2ctransfer -f -y 4 w3@0x32 0x43 0x24 0x18

4: Represents the I2C bus ID (which can be 0, 1, 2, 3, ...)
w: Represents write
3: Represents writing 3 Bytes
0x32: Represents the I2C device address
The following three data represent the data to be written, where 0x4324 is
assumed to be a 16-bit register address, and 0x18 is the value to be written.

# i2ctransfer -f -y 4 w1@0x30 0x08 r3

4: Represents the I2C bus number (which can be 0, 1, 2, 3, ...)
w: Indicates write
1: Indicates writing 1 Byte
0x30: Represents the I2C device address
r: Represents read
3: Represents reading 3 Bytes

This command means to read 3 Bytes from the address offset by 0x08 from 0x30,
where the number following r indicates the number of bytes to be read.
```

<!-- en PDF p.9; unit 38 -->

i2c-toolsの他の使用については、ブログ記事:https://blog.csdn.net/qq_42952079/artiのcle/details/125217208を参照することができます。 注意: Linuxプラットフォームには、32ビット、64ビットの異なるバージョンがあり、i2ctransferのバージョンはそれに応じて異なる場合があります。 このツールが利用できない場合は、開発チームからダウンロードまたは入手できます。

<!-- en PDF p.9; unit 39 -->

### 1.7 センサーAVLリスト {#17-sensor-avl-list}

<!-- en PDF p.9; unit 40 -->

RGBセンサーAVLは、センサーモジュールに関する詳細情報を表示するhttps://redmine.rockchip.com.cn/projects/rockchip_camera_mo dule_support_list/cameraにあります。 YUVセンサーなどの他の非RGBセンサーでは、ドライバ/media/i2c/ディレクトリのカーネルソースコードを直接確認することができます。 Rockchip が発行するドライバーはデバッグ済みです。

<!-- en PDF p.9; unit 41 -->

### 1.8 センサードライバーのデバッグリファレンス文書 {#18-sensor-driver-debugging-reference-document}

<!-- en PDF p.9; unit 42 -->

RV1106/RV1103 SDK の新しいセンサーをデバッグするとき、次のドライバ開発ドキュメントを参照することができます。: /docs/zh/isp/&lt;Rockchip_Driver_Guide_VI_CN_v1.1.5.pdf&gt;.

<!-- en PDF p.9; unit 43 -->

## 2. . MIPI / ISP異常 {#2-mipi--isp-anomalies}

<!-- en PDF p.9; unit 44 -->

センサーデバッグの初期段階では、いくつかの一般的な問題が頻繁に遭遇します。

<!-- en PDF p.9; unit 45 -->

1. 受信したフレームデータなし、ISP/MIPI で観察されたエラーなし。

<!-- en PDF p.9; unit 46 -->

2. MIPI エラーの継続的なログ。

<!-- en PDF p.9; unit 47 -->

3. ISPはPIC_SIZE_ERRORを報告します。

<!-- en PDF p.9; unit 48 -->

4. 時折MIPIエラー。

<!-- en PDF p.9; unit 49 -->

5. システムクラッシュにつながる永続的なMIPIエラー。

<!-- en PDF p.9; unit 50 -->

### 2.1 置くべきMIPI変数 {#21-mipi-parameters-to-set}

<!-- en PDF p.9; unit 51 -->

センサーとISPの通信では、4つのパラメータを設定する必要があります。 MIPI の4つのパラメーターの正しい点を確認してください。 センサーによる出力されるセンサーのイメージのフォーマットによって出力される決断のサイズは、YUVかRGB RAW、8ビット、10ビットまたは12ビットセンサーのMIPIによって出力される実際のlink_freqセンサーの内の2つの場所で正しく構成される必要があるセンサーによって使用されるMIPI車線の数、

<!-- en PDF p.10; unit 52 -->

### 2.2 受信したフレームデータなし、ISP/MIPI で観察されるエラーなし {#22-no-frame-data-received-no-errors-observed-in-ispmipi}

<!-- en PDF p.10; unit 53 -->

1. カーネルログに MIPI 関連のエラーがないか確認します。例えば、dmesg \| grep MIPI を使ってエラーメッセージをチェックします。

<!-- en PDF p.10; unit 54 -->

2. カーネルログ内のセンサーのI2C読み取り/書き込み失敗がないことを確認してください。 センサーがレジスタを構成できなかった場合、正しく出力を初期化し有効化しない場合があります。

<!-- en PDF p.10; unit 55 -->

3. MIPI の clk やデータ行に信号出力がない場合、物理的に測定します。 信号がない場合、センサーの初期化やハードウェアの問題の観点から解析することをお勧めします。

<!-- en PDF p.10; unit 56 -->

4. MIPI信号の出力がない場合、エラーやデータが受信されていない場合:もう一度設定する必要があるMIPIパラメータが2.1を確認してください。I2C通信エラーがないことを確認してください。センサーの初期化リストがセンサーに完全に書かれていることを確認し、センサードライバでは、MIPを有効にすることによってMIPIの最終出力はs_stream()機能です。 この関数の前に、特にs_power() の前に、MIPI信号出力は許可されていないことを確認してください。 これはs_stream()の前に、MIPIのコントローラーはまだデータを受け取る準備が整っているのでです。 s_stream() 前の出力データは、MIPIプロトコルの SOT 信号の損失につながる可能性があります。 カメラセンサーの端に時計車を連続モードから非連続モードへ切り替えることも可能です。

<!-- en PDF p.10; unit 57 -->

### 2.3 コマンドの正しい、タイムアウトエラーを選択 {#23-command-correct-select-timeout-error}

<!-- en PDF p.10; unit 58 -->

生データをキャプチャする際にデータが返されない状況に遭遇するのは一般的で、シリアルポートを通して報告されたエラーはなく、キャプチャプロセス中に「タイムアウトを選択」を示すエラーが発生します。 この問題は、次の通りデバッグできます。

<!-- en PDF p.10; unit 59 -->

1. DPHYステータス dphyの停止状態をチェックして、任意の着信データがあるかどうかを判断する TRM を参照します。 例えば、RK3588 CSI0 をチェックするとき:

<!-- en PDF p.10; unit 60 -->

```text
io -4 -l 0x100 0xfdd30000
```

<!-- en PDF p.10; unit 61 -->

上記10回を継続的に読み込む必要があります。 MIPI シグナルが認識されると、対応するストップ状態は 0 と 1 の間で交互にすべきである。

<!-- en PDF p.10; unit 62 -->

2. MIPI信号を測定する oscilloscope を使用して、MIPI チャネル信号の存在を確認します。

<!-- en PDF p.10; unit 63 -->

3. センサー登録確認 センサーの MIPI 出力レジスタが正常であることを確認します。 i2c ツールは、i2ctransfer を使用する推奨事項で読み込むために使用できます。

<!-- en PDF p.10; unit 64 -->

4. チップのスリープとリセットピンを確認します。チップのスリープとリセットピンレベルが正常であることを確認します。

<!-- en PDF p.11; unit 65 -->

### 2.4 MIPI エラー {#24-mipi-error}

<!-- en PDF p.11; unit 66 -->

#### 2.4.1 MIPIエラーメッセージ詳細テーブル {#241-mipi-error-message-detail-table}

<!-- en PDF p.11; unit 67 -->

RK3288/RK3399/RK3368 の場合、エラーメッセージテーブルは次のようになります。

<!-- en PDF p.11; unit 68 -->

| エラービット(ビット) | 略語 | 説明 |
| --- | --- | --- |
| 25 | ADD_DATA_OVFLW | 追加データ FIFO オーバーフローが発生しました |
| 24 | FRAME_END | 正常なフレームは、間違いではなく受け取りました |
| 23 | ERR_CS | Checksum エラー |
| 22 | ERR_ECC1 | 1-bit ECC エラー |
| 21 | ERR_ECC2 | 2-bit ECCエラー |
| 20 | ERR_PROTOCOL | 現在のパケット内でパケットが検出される |
| 19:16 | ERR_CONTROL | PPIインターフェイス制御エラーが発生し、レーンごとの1ビット |
| 15:12 | ERR_EOT_SYNC | MIPI EOT(トランスミッション終了)の同期、1ビット/レーン |
| 11:8 | ERR_SOT_SYNC | MIPI SOT(トランスミッション開始)の同期、1ビット/レーン |
| 7:4 | ERR_SOT | MIPI SOT(トランスミッション開始)、車線1ビット |
| 3:0 | SYNC_FIFO_OVFLW | 同期 FIFO オーバーフローが発生し、車線1ビット |

<!-- en PDF p.11; unit 69 -->

RK3326/PX30/RK1808 の場合、次の3つのエラーメッセージテーブルが続きます。

<!-- en PDF p.11; unit 70 -->

| ERR1 エラービット(ビット) | 略語 | 説明 |
| --- | --- | --- |
| 28 | ERR_ECC | ECC のヘリコプター |
| 27:24 | ERR_CRC | クルーズ・ヘリコプター |
| 23:20 | ERR_FRAME_DATA | フレーム伝送が完了しますが、少なくとも1つのCRCの間違いは含まれていました |
| 19:16 | ERR_F_SEQ | フレーム番号は予想通り連続しません |
| 15:12 | ERR_F_BNDRY | フレームの開始およびフレームの端は一致しません |
| 11:8 | ERR_SOT_SYNC | MIPI PHY SOT(トランスミッション開始) 同期エラー |
| 7:4 | ERR_EOT_SYNC | MIPI PHY EOT(トランスミッション終了) 同期エラー |

<!-- en PDF p.12; unit 71 -->

| ERR2 エラービット(ビット) | 略語 | 説明 |
| --- | --- | --- |
| 19:16 | ERR_CONTROL |  |
| 15:12 | ERR_ID |  |
| 11:8 | ERR_ECC_CORRECTED |  |
| 7:4 | ERR_SOTHS | フィ・ソスエラー |
| 3:0 | ERR_ESC | HY ESC エラー |

<!-- en PDF p.12; unit 72 -->

一般的なエラー解析は、以下のサブセクションで詳細に行われます。

<!-- en PDF p.12; unit 73 -->

#### 2.4.2 SOT/SOT_SYNC エラーを処理する方法 {#242-how-to-handle-sotsot_sync-errors}

<!-- en PDF p.12; unit 74 -->

SOT(トランスミッション開始)とSOT_SYNC(トランスミッション同期の開始)は、MIPI(モバイル産業プロセッサインターフェイス)インタフェースで発生するエラーの種類です。 SOT信号はMIPI_D-PHY_Specificationに準拠する必要があります。 詳細な分析については、オンラインでこのPDF文書を検索し、次のセクションを参照してください。 高速データ伝送の開始-伝送シーケンスHSデータ伝送バースト高速クロック伝送グローバル操作タイミングパラメータは、一般的に、センサーが他のプラットフォームで正常に使用されている場合、MIPIプロトコルに従わない可能性は低いです。 お客様が推奨される:まず、センサーメーカーが、MIPIインターフェースのデータ伝送で使用しているかどうかを確認し、link_freqを再確認します。 SOTタイミングのThs-settleは、MIPI受信機側で正しく設定する必要があるため、link_freqは重要なので、複数のレーンが使用される場合は、センサーメーカーが1レーントランスミッションに変更できるかどうかを確認してください。 物理的な接続を確認してください。MIPIインターフェイスの物理的接続が良好であることを確認します。 ケーブル、コネクターおよび接触が緩く、傷つかないか、または悪い接触があるかどうか点検して下さい。 物理的な接続の問題は、データ伝送エラーや通信の中断につながることができます。 電源を確認します。MIPIインターフェースの電源の安定性を確認してください。 電力線の接続が正常であることおよび電源電圧レベルが指定の条件を満たしていることを確認します。 電源の問題は、通信エラーやプロトコル異常につながることができます。 タイミングパラメータを調整します。MIPIインターフェースのタイミングパラメータは通信安定性に不可欠です。 より安定した通信を実現するために、クロック周波数やデータライン遅延などのパラメータを調整してみてください。 これにより、デバイス仕様やメーカーの推奨事項を適切に最適化するための参照が必要になる場合があります。

<!-- en PDF p.13; unit 75 -->

調整。 プロトコル設定を確認してください。MIPIインターフェイスのプロトコル設定が正しいことを確認し、デバイス間で通信プロトコルと一致させます。 クロック周波数、データライン遅延、通信モードなどの設定が含まれています。 プロトコル構成が要件を満たしていることを確認するためにMIPIインターフェイスの仕様と関連文書を参照してください。 エラーログを分析:システムまたはデバイスのエラーログを調べて、SOTとSOT_SYNCエラーに関する詳細情報をご覧ください。 エラーログには、問題を見つけるのに役立つエラー、場所、およびタイムスタンプの種類に関する情報が含まれている場合があります。 ツールや機器のデバッグ: MIPI インターフェイスのデバッグツールや機器を使用してください。, ロジックアナライザなど, プロトコルアナライザ, または信号発生器, MIPI インターフェイスの信号と通信プロセスを監視および解析します。. これらのツールは、SOTとSOT_SYNCエラーの発見と解決に役立つ、より詳細なデバッグ機能を提供できます。 物理的な接続の問題、電源の問題、誤ったプロトコル設定など、さまざまな理由でSOTとSOT_SYNCエラーが発生する可能性があることに留意すべきです。 そのため、問題解決方法は特定の状況に応じて変化する場合があります。 トラブルシューティングプロセスでは、ハードウェア、ソフトウェア、通信の要因を考慮すると便利です。これらのエラーを特定し解決するためのステップバイステップのトラブルシューティングと検証を実行します。

<!-- en PDF p.13; unit 76 -->

#### 2.4.3 CRC/Checksum(CS)とECC/ECC1/ECC2エラーを処理する方法 {#243-how-to-handle-crcchecksum-cs-and-eccecc1ecc2-errors}

<!-- en PDF p.13; unit 77 -->

ECC エラーと CS チェックエラーの発生は、送信中にデータが不完全であることを示します。 推奨:ハードウェア信号のトラブルシューティングを優先します。 複数のレーンを使用する場合は、センサーメーカーが1レーントランスミッションに切り替える方法を持っているかどうかを確認してください。 複数のレーン間の同期がうまく管理できないため、ECCエラーが発生することがあります。 物理的な接続を確認してください: MIPI インターフェイスの物理的接続がケーブル、コネクタ、ジョイントを含む正常であることを確認します。 どんなに緩やかで、破損している、または悪い連絡先の問題でもチェックしてください。 電源を確認します。MIPIインターフェースへの電源が安定していることを確認してください。 電源ラインが適切に接続されているか、電圧レベルが仕様を満たしているかどうかを確認してください。 タイミングの設定を確認してください。MIPIインターフェイスの正しい操作は、クロック周波数やデータライン遅延などのタイミングパラメータの正しい構成が必要です。 タイミング構成が装置の条件に一致し、正常な範囲内のあることを確かめて下さい。 プロトコル設定をチェック: MIPI インターフェイスは、MIPI D-PHY や MIPI C-PHY などの異なるプロトコルを使用します。 プロトコルの設定が正しいことを確認し、デバイス間での通信プロトコルと一致させます。 エラーログを分析:システムまたはデバイスのエラーログをチェックして、ECCのエラーに関する詳細情報を入手してください。 エラーログには、問題の検索に役立つエラー、場所、タイムスタンプの種類に関する情報が含まれている場合があります。

<!-- en PDF p.14; unit 78 -->

ツールと機器のデバッグ: ロジックアナライザ、プロトコルアナライザ、シグナルジェネレータなどのMIPIインターフェースのデバッグツールと機器を使用して、MIPIインターフェイスの信号と通信プロセスを監視および解析します。 これらのツールは、ECC エラーの原因を特定するためのより深いデバッグ機能を提供できます。 機器メーカーやテクニカルサポートチームに相談してください。上記の手順が問題の解決しない場合は、MIPIインターフェイスに関連する機器メーカーまたはテクニカルサポートチームに相談して、援助とアドバイスを行います。 それらは通常より深い理解および専門知識を持っていて、特定の装置および適用の解決を提供できます。 ハードウェアの故障、信号の干渉、構成の間違いなど、ECCのエラーは様々な要因によって引き起こされる可能性があることに留意すべきです。 そのため、問題の解決方法は特定の状況に応じて変化する場合があります。 トラブルシューティングプロセスでは、ハードウェア、ソフトウェア、通信に関する要因を検討し、ステップバイステップの調査と検証を行い、ECCエラーを特定および解決するのが役立ちます。

<!-- en PDF p.14; unit 79 -->

#### 2.4.4 ERR_PROTOCOL/ERR_F_BNDRY の間違いを扱う方法 {#244-how-to-handle-err_protocolerr_f_bndry-errors}

<!-- en PDF p.14; unit 80 -->

このエラーは、予想されるETT/SOTが受信されていないことを示します。 SOTとEOTは、マッチングペアに表示されるはずです。 実際の測定波形のチェックをおすすめします。 プロトコル設定を確認してください。MIPIインターフェイスのプロトコル設定が正しいことを確認し、デバイス間で通信プロトコルに一致させます。 クロック周波数、データライン遅延、通信モードなどの設定が含まれています。 プロトコル構成が要件を満たしていることを確認するためにMIPIインタフェース仕様と関連するドキュメントを参照してください。 電源を確認します。MIPIインターフェースへの電源の安定性を確認してください。 電源線接続が正常であり、供給電圧レベルが仕様に準拠していることを確認してください。 電力問題は通信エラーやプロトコル異常につながることができます。 物理的な接続を点検して下さい:MIPIインターフェイスへの物理的接続がよいことを保障します。 緩み、破損、または不当に接触したケーブル、コネクタ、およびジョイントのチェック。 物理的な接続の問題は、データ伝送エラーや通信の中断につながることができます。 タイミングパラメータを調整します。: MIPI インターフェイスのタイミングパラメータは通信安定性に不可欠です。 より安定した通信を実現するために、クロック周波数やデータライン遅延などのパラメータを調整してみてください。 デバイス仕様やメーカーの推奨事項を適切に最適化し、調整を行う必要があります。 エラーログを分析: システムまたはデバイスエラーログを見直し、ERR_PROTOCOLとERR_F_BNDRYエラーに関する詳細情報を学習します。 エラーログには、問題の特定に役立つエラー、位置、タイムスタンプの種類に関する情報が含まれている場合があります。 デバッグツールと機器:MIPIインターフェイスのデバッグツールや機器を利用します。例えば、ロジックアナライザ、プロトコルアナライザ、シグナルジェネレータなど、MIPIインターフェースの信号と通信プロセスを監視および解析します。 これらのツールは、ERR_PROTOCOL と ERR_F_BNDRY エラーの発見と解決に役立つより深いデバッグ機能を提供できます。

<!-- en PDF p.15; unit 81 -->

ERR_PROTOCOL と ERR_F_BNDRY のエラーは、プロトコルの不一致、物理的接続の問題、および誤ったタイミングパラメータ設定など、さまざまな理由で引き起こすことができることを指摘すべきです。 そのため、特定の状況に応じて問題の解決方法は変化する場合があります。 トラブルシューティングプロセスでは、ハードウェア、ソフトウェア、通信に関する要因を検討し、ステップバイステップのデバッグと検証、これらのエラーを見つけて解決するのが役立ちます。

<!-- en PDF p.15; unit 82 -->

#### 2.4.5フレームは普通受け取ることができますが、時折MIPIの間違い {#245-frames-can-be-normally-received-but-occasionally-mipi-errors}

<!-- en PDF p.15; unit 83 -->

パワー

<!-- en PDF p.15; unit 84 -->

MIPI エラーの場合、上記のエラー説明を参照してください。 信号関連の問題については、ハードウェア信号から解析するのがおすすめです。 特に、フレームキャプチャの初期にMIPIエラーのみが発生した場合、電源プロセス中にセンサーがMIPI信号を出力する可能性がありますが、これらの信号はプロトコルに適合しないため、エラーが発生します。 この場合、次のようにプロセスを変更してみてください。センサーの完全初期化をs_power()関数に指定します。 MIPI 受信機は、この時点ではまだデータを受信し始めていないので、すべてのデータを無視します。 s_power() 関数の最後に、stop_stream() を呼び出すと同等なセンサーの出力をオフにします。 start_stream() および stop_stream() 関数では、MIPI 出力をオンまたはオフにします。

<!-- en PDF p.15; unit 85 -->

#### 2.4.6 多くのMIPIの間違いかシステムクラッシュ {#246-many-mipi-errors-or-even-system-crash}

<!-- en PDF p.15; unit 86 -->

これは、通常、フレームを受信する可能性が2.4.5に記載されている問題のより厳しいケースかもしれませんが、時折遭遇者MIPIエラー。 現象の理由は、MIPI信号が要件を満たしていないことであり、 MIPI受信機側のいくつかのエラーは、水平にトリガーされ、中断嵐につながり、最終的にシステムがクラッシュする原因です。 通常フレームを受け取るには2.4.5 Ableで記述されたメソッドを試すことができますが、通常は有効かどうかを確認するには、時々Encounters MIPIエラー。

<!-- en PDF p.15; unit 87 -->

#### 2.4.7 ISP PIC_SIZE_ERRORのハンドルの方法 {#247-how-to-handle-isp-pic_size_error}

<!-- en PDF p.15; unit 88 -->

映像サイズエラーは、期待する行数と列が受信されていないことを示すISPレベルのエラーです。 そのため、全てのレベルで解像度のサイズを確認してください。 前のレベル(つまり、MIPI)からエラーが起きた場合は、最初に解決すべきです。 DDRの周波数が低すぎるか、次の項目を確認してください。 DDRの頻度が低すぎると、応答速度が十分でない場合があります。このエラーにもつながります。 エラーがパーシスストかどうかを確認するには、DDRを最高周波数に設定してください。

<!-- en PDF p.15; unit 89 -->

```text
echo performance > /sys/class/devfreq/dmc/governor
```

<!-- en PDF p.16; unit 90 -->

ISPチェーン全体に、上流レベルよりも下流レベルの解像度が大きい状況でも。 メディアctl -p -d /dev/media0 を使って、トポロジー構造を見ることができます。 解像度は、条件センサー == MIPI_DPHY &gt; = isp_sd 入力 &gt; = isp_sd出力を満たす必要があります。 手動で変更されていない場合は、デフォルトではこの条件を満たす必要があります。 センサーの出力解像度サイズが正しいかどうか。 ドライバーコードの解像度を強制的に減らそう。 例えば、ov7251.cではデフォルトの解像度は640x480で、

<!-- en PDF p.16; unit 91 -->

```text
static const struct ov7251_mode supported_modes[] = {
          {
                  .width = 640,
                  .height = 480,
```

<!-- en PDF p.16; unit 92 -->

たとえば幅と高さの両方を320x240に減らし、登録設定を変更する必要はありません。 実際の出力サイズを超えたセンサーの構成サイズが確認できる。

<!-- en PDF p.16; unit 93 -->

```text
static const struct ov7251_mode supported_modes[] = {
        {
                .width = 320,
                .height = 240,
```

<!-- en PDF p.16; unit 94 -->

## 3. . 画像関連の問題の入手 {#3-obtaining-image-related-issues}

<!-- en PDF p.16; unit 95 -->

主に画像キャプチャに関する一般的な問題に対処します。

<!-- en PDF p.16; unit 96 -->

### 3.1 キャプチャイメージで使用できるメソッド {#31-what-methods-are-available-for-capturing-images}

<!-- en PDF p.16; unit 97 -->

RKISP と RKCIF ドライバーは、次の通りに画像をキャプチャするために使用できる v4l2 インターフェイスをサポートしています。v4l2-ctl ツールを使用して、v4l-utils パッケージから画像をキャプチャします。 デバッグプロセス中にこのツールを最初に使用して、画像が正常に出力されるかどうかを確認することを推奨します。 v4l2-ctl ツールは、キャプチャした画像をファイルに保存することができますが、画像の解釈と表示は行いません。 解釈が必要な場合は、mplayerのようなツールをUbuntu/Debian環境で使用でき、7yuvなどのツールはWindows上で使用できます。 v4l2-ctl およびmplayer ツールの詳細な情報については、「Rockchip_Developer_Guide_Linux_Camera_CN.pdf」を参照してください。 v4l2-ctl ツールは、包括的な v4l2-ctl --help ドキュメントも付属しています。 ブロックマルチメディアライブラリで提供されているデモバイナリプログラムを使用して、画像をキャプチャして保存します。

<!-- en PDF p.17; unit 98 -->

```text
Common commands include:
# Capture raw image
rk_mpi_vi_test -w 1920 -h 1080 -d 0 -c 0 -m 0 -l 10 -n /dev/video0 -f 131076

# Capture yuv image from the mainpath channel and save it to a file. The file
directory is /data/test_0_0_0.bin, which can be opened with tools like 7yuv.
The file name is based on the dev id, pipe id, and chn id.
rk_mpi_vi_test -w 1920 -h 1080 -d 0 -c 0 -m 0 -l 10 -o 1

# Capture yuv image from the mainpath channel, encode it, and write it to a
file. The file is saved in /data/venc_0.bin, and the file name is related to
the chn id.
rk_mpi_vi_test -w 1920 -h 1080 -d 0 -c 0 -m 1 -l 10 -o 1
...
```

<!-- en PDF p.17; unit 99 -->

他のデモについては、ロックマルチメディア開発のドキュメントを参照し、デモヘルプコマンドを使用して、それらを使用する方法を学びます。 リアルタイムプレビュー 開発中、キャプチャストリームのリアルタイムプレビューが必要な場合は、SDKで提供される簡単なデモを使用できます。

<!-- en PDF p.17; unit 100 -->

```text
# Use the simple_vi_bind_venc_rtsp demo for real-time preview via rtsp
(configure the board-side IP with tools like vlc or potplayer).
simple_vi_bind_venc_rtsp -I 0 -w 1920 -h 1080 (rtsp://ip/live/0)
```

<!-- en PDF p.17; unit 101 -->

### 3.2 キャプチャされた画像の色の誤りと明るさ {#32-incorrect-color-and-brightness-in-captured-images}

<!-- en PDF p.17; unit 102 -->

センサーによっては、異なるアプローチが必要です。

<!-- en PDF p.17; unit 103 -->

1. RGGBやBGGRなどのRAW RGB形式でセンサー出力する場合、3A(Auto Exposure、Auto Focus、Auto White Balance)は正しく機能しなければなりません。 詳細は3A関連事項をご覧いただけます。 3Aが正しく動作しているか確認したら、再度確認して、解析や表示に使用するフォーマットが正しいことを確認し、UVコンポーネントが逆にされていないことを確認してください。

<!-- en PDF p.17; unit 104 -->

2. RGB565 や RGB888 などの YUV フォーマットや RGB 形式でセンサー出力すると、ISP (Image Signal Processor) はバイパスモードです。 誤りがあった場合は、センサーの出力形式が正しく設定されていることを確認し、UVコンポーネントが逆にされていないことを確認してください。 すべてが順調に思える場合は、センサーメーカーにご連絡いただくことをお勧めします。 明るさが明らかに偽りの場合、センサーメーカーにお問い合わせください。

<!-- en PDF p.18; unit 105 -->

### 3.3 ISPのトポロジーとは何か、メディアの使用方法 {#33-what-is-the-topology-of-isp-and-how-to-use-the-media-}

<!-- en PDF p.18; unit 106 -->

ctl コマンド

<!-- en PDF p.18; unit 107 -->

RKISP または RKCIF は複数のセンサーに接続でき、時間分割の多重化が同時に、RKISP はまた複数のレベルのクロップ機能を備えています。 そのため、チェーンのような方法で様々なノードがリンクされ、各ノードがメディアctlコマンドでそれぞれ個別にパラメータを設定できます。 より包括的なメディア・クチルの使用については、ドキュメント「Rockchip_Developer_Guide_Linux_Camera_CN.pdf」を参照してください。

<!-- en PDF p.18; unit 108 -->

#### 3.3.1 ISP の複数のセンサーを接続する方法 {#331-how-to-connect-multiple-sensors-for-an-isp}

<!-- en PDF p.18; unit 109 -->

複数のセンサーを接続できますが、時間分割の多重化だけを通すことで。 dts の設定により、複数のセンサーを MIPI DPHY に接続し、その後、メディア ctl がセンサー間で切り替えることができるようになります。

<!-- en PDF p.18; unit 110 -->

### 3.4 ISPのIdenticalによって捕獲されるRAWイメージはあります {#34-are-raw-images-captured-by-isp-identical-to-the}

<!-- en PDF p.18; unit 111 -->

オリジナル

<!-- en PDF p.18; unit 112 -->

ISP が、バイパスモードでセンサー RAW イメージ(RGGB、BGGR など)をキャプチャすると、8ビットアライメントが必要です。 ビット深さが8ビット未満の場合、0ビットで低ビットを埋めます。元のイメージが8ビットまたは16ビットの場合、元の画像が10ビットまたは12ビットの場合は、各ピクセルは16ビットを作るために、下ビットに満たされるゼロになります。 MPに対応した動画デバイスのみRAW画像出力が可能。RAW画像出力はSPでは対応しておりません。

<!-- en PDF p.18; unit 113 -->

### 3.5 ISPのデュアルパス(MP、SP)を同時出力する方法 {#35-how-to-simultaneously-output-dual-paths-mp-sp-in-isp}

<!-- en PDF p.18; unit 114 -->

RKISPはSPとMPを介したデュアル出力で、センサーから1枚の画像がSPとMPによって別々に処理でき、変換をクロップしてフォーマットし、同時に出力することができることを意味する。 SPとMPは、ドキュメント「Rockchip_Developer_Guide_Linux_Camera_CN.pdf」で詳細に異なるビデオ処理能力を持っています。 同時に出力は、SPとMPの出力をRGBまたはYUV形式で出力する場合のみ可能です。 MP が RAW イメージデータを出力した場合、SP はイメージを出力できません。

<!-- en PDF p.18; unit 115 -->

### 3.6 ISPは増幅機能を持っています {#36-does-isp-have-an-amplification-feature}

<!-- en PDF p.18; unit 116 -->

ハードウェアではこの機能が利用できますが、使用はお勧めできません。 ドライバーのデフォルトでは無効になっています。

<!-- en PDF p.19; unit 117 -->

### 3.7 ISPは回転機能を持っています {#37-does-isp-have-a-rotation-feature}

<!-- en PDF p.19; unit 118 -->

ナンバー 回転機能が必要な場合は、次の操作をお勧めします。フリップやミラー操作の場合、センサーにこの機能がある場合に最初にチェックします。 いったん、直接使用してください。 一番効率的な方法です。 センサーフリップや鏡が使えなくなった場合は、RGAモジュールの使用を検討してください。 そのコードとデモは、外部/linux-rga/ディレクトリにあり、関連するドキュメントはdocs/ディレクトリにあります。

<!-- en PDF p.19; unit 119 -->

### 3.8グレースケール(GREY)イメージをキャプチャする方法 {#38-how-to-capture-grayscale-grey-images}

<!-- en PDF p.19; unit 120 -->

ISP が YUV を出力できるとき、またはセンサー出力が Y8 グレースケールイメージの場合、アプリケーションは V4L2_PIX_FMT_GREY フォーマット(FourCC コード GREY 付き)を使用して画像を直接キャプチャできます。

<!-- en PDF p.19; unit 121 -->

### 3.9 MP、SP、BPを区別する方法 {#39-how-to-distinguish-mp-sp-and-bp}

<!-- en PDF p.19; unit 122 -->

以下に示すように、メディアctl -p -d /dev/media0(複数のメディアデバイスがある場合、また、/dev/media1、/dev/media2)を試すことができます。

<!-- en PDF p.19; unit 123 -->

```text
# media-ctl -p -d /dev/media0
...
- entity 2: rkisp1_mainpath (1 pad, 1 link)              // Indicates that this
entity is MP (MainPath)
            type Node subtype V4L flags 0
            device node name /dev/video1                 // The corresponding
device node is /dev/video1
        pad0: Sink
                <- "rkisp1-isp-subdev":2 [ENABLED]

- entity 3: rkisp1_selfpath (1 pad, 1 link)              // Indicates that this
entity is SP (SelfPath)
            type Node subtype V4L flags 0
            device node name /dev/video2                 // The corresponding
device node is /dev/video2
        pad0: Sink
                <- "rkisp1-isp-subdev":2 [ENABLED]
...
```

<!-- en PDF p.19; unit 124 -->

場合によっては、メディア-ctl コマンドが利用できない場合は、/sys/ ノードから以下のように検索できます。

<!-- en PDF p.20; unit 125 -->

```text
# grep '' /sys/class/video4linux/video*/name
/sys/class/video4linux/video0/name:stream_cif
/sys/class/video4linux/video1/name:rkisp1_mainpath       # MP node corresponds to
/dev/video1
/sys/class/video4linux/video2/name:rkisp1_selfpath       # SP node corresponds to
/dev/video2
/sys/class/video4linux/video3/name:rkisp1_rawpath
/sys/class/video4linux/video4/name:rkisp1_dmapath
/sys/class/video4linux/video5/name:rkisp1-statistics
/sys/class/video4linux/video6/name:rkisp1-input-params
```

<!-- en PDF p.20; unit 126 -->

RV1106 / RV1103プラットフォームでは、BPとMP用のダウンサンプリングチャンネルやBP用のダウンサンプリングチャンネルもあります。

<!-- en PDF p.20; unit 127 -->

```text
# media-ctl -p -d /dev/media1
...
- entity 6: rkisp_mainpath (1 pad, 1 link)
            type Node subtype V4L flags 0
            device node name /dev/video11
        pad0: Sink
                <- "rkisp-isp-subdev":2 [ENABLED]

- entity 12: rkisp_selfpath (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video12
        pad0: Sink
                <- "rkisp-isp-subdev":2 [ENABLED]

- entity 18: rkisp_bypasspath (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video13
        pad0: Sink
                <- "rkisp-isp-subdev":2 [ENABLED]

- entity 24: rkisp_mainpath_4x4sampling (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video14
        pad0: Sink
                <- "rkisp-isp-subdev":2 [ENABLED]

- entity 30: rkisp_bypasspath_4x4sampling (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video15
        pad0: Sink
                <- "rkisp-isp-subdev":2 [ENABLED]
 ...
```

<!-- en PDF p.20; unit 128 -->

### 3.10 画像分割問題 {#310-image-splitting-issue}

<!-- en PDF p.20; unit 129 -->

フェノメノン: MIPI チャネルが干渉されると、分割画面の問題が発生します。 再現も簡単です。ミピチャネルのデータやクロックラインを干渉するだけで、分割画面が実現でき、分割位置は毎回変化します。

<!-- en PDF p.21; unit 130 -->

ソリューション:起動時に画面を分割すると、起動時に2つのシナリオがあります。これは、デバイスが画像を取得する前にリセットされていないためです(ソフトリセットとハードリセットが必要)。 RN6725V1のリセットは、以下の図に示されています。

<!-- en PDF p.21; unit 131 -->

![オリジナル図・EN PDF p.21](/docs/rockchip-linux510-camera-troubleshooting/assets/en-p021-figure-01.webp)

```c
ret = rn6752_write(client, 0x80, 0x31);
usleep_range(200, 500);
ret |= rn6752_write(client, 0x80, 0x30);
if (ret)
{
    dev_err(&client->dev, "rn6752 soft reset failed\n");
    return ret;
}
```

<!-- en PDF p.21; unit 132 -->

操作中の画面を分割し、画像が正常に動作し、ハードウェア部分で干渉されると、分割画面にもつながることができます。 例えば、CSI0 に接続したときに画面を分割するが、CSI1 に接続されたときではなく、CSI0 チャネルは VICP モジュールを通過するので、CSI1 は ISP モジュールに直接接続されているためです。 これにより、VICP が画像異常検知機能を有効にしなかったことによるものです。 この問題を解決するには、 CIF チャネルに異常検知機能を追加してください。 特定の操作については、VICAP異常リセットの設定を参照してください。

<!-- en PDF p.21; unit 133 -->

### 3.11 ISP周波数を増加させる方法 {#311-how-to-increase-isp-frequency}

<!-- en PDF p.21; unit 134 -->

RV1106/RV1103プラットフォームでは、遅いデータ出力、遅いISP処理速度、および特定のシナリオでシステムラグなどの問題に対処するため、ISP周波数を増加させる必要がある場合があります。 次の手順は、次の手順を実行できます。

<!-- en PDF p.21; unit 135 -->

```text
# cat /proc/clk/summary | grep isp
        clk_core_isp3p2       1        1        0   339428572          0     0
 50000
        aclk_isp3p2           1        1        0   339428572          0     0
 50000
        hclk_isp3p2           1        1        0   148500000          0     0
 50000
        isp0clk_vicap         2        2        0           0          0     0
 50000
```

<!-- en PDF p.21; unit 136 -->

設定されたクランク率: echo [clk_name] [rate(Hz)] &gt; /proc/clk/rate たとえば:

<!-- en PDF p.22; unit 137 -->

```text
# echo clk_core_isp3p2 420000000 > /proc/clk/rate

# cat /proc/clk/summary | grep isp
            aclk_isp3p2           1        1        0   339428572          0
0  50000
            hclk_isp3p2           1        1        0   148500000          0
0  50000
            clk_core_isp3p2       1        1        0   420000000          0
0  50000
            isp0clk_vicap         2        2        0           0          0
0  50000
```

<!-- en PDF p.23; unit 138 -->

## 4. . 3A関連課題 {#4-3a-related-issues}

<!-- en PDF p.23; unit 139 -->

センサーが RGGB、BGGR などの RAW BAYER RGB であるときなど、3A チューニングが必要な場合は、RKISP で画像処理を行う必要があります。 camera_engine_rkaiqのバージョンによっては、3A処理方法の違いがあります。 camera_engine_rkaiqの最新バージョンにアップグレードするのはいつでも可能です。 既にサポートリストにインストールされているモジュールがサポートリストにあるかどうかを最初に確認します。もし、ディレクトリメディア/isp/camera_engine_rkaiq/rkaiq/iqfiles/ で対応するjsonファイルがあるか確認し、それ以外の場合は、ビジネスウィンドウにモジュールデバッグリクエストを行なってください。

<!-- en PDF p.23; unit 140 -->

### 4.1 camera_engine_rkaiqのバージョンを確認する方法 {#41-how-to-confirm-the-version-of-camera_engine_rkaiq}

<!-- en PDF p.23; unit 141 -->

ソースコードからチェック

<!-- en PDF p.23; unit 142 -->

```text
# grep RK_AIQ_VERSION_REAL media/isp/camera_engine_rkaiq/rkaiq/RkAiqVersion.h

#define RK_AIQ_VERSION_REAL_V "v5.0x5.0"
```

<!-- en PDF p.23; unit 143 -->

#### 4.1.1 必要なrkispカーネルドライババージョンを確認する方法 {#411-how-to-confirm-the-required-rkisp-kernel-driver-version-for}

<!-- en PDF p.23; unit 144 -->

camera_engine_rkaiq

<!-- en PDF p.23; unit 145 -->

camera_engine_rkispは、rkispカーネルドライバの特定のバージョンを要求し、rkispドライバが最新であることを確認してください。 カーネルソースコードからISPドライババージョンをチェック

<!-- en PDF p.23; unit 146 -->

```text
# grep RKISP_DRIVER_VERSION drivers/media/platform/rockchip/isp/version.h
```

<!-- en PDF p.23; unit 147 -->

カーネルログからISPドライババージョンをチェック

<!-- en PDF p.23; unit 148 -->

```text
  # dmesg | grep "version"

dmesg | grep "version"
[    0.848252] udevd[65]: starting version 3.2.7
[    3.889404] imx415 4-001a: driver version: 00.01.08
[    3.967388] os04a10 4-0036: driver version: 00.01.05
[    4.084418] sc4336 4-0030-3: driver version: 00.01.01
[    4.114867] sc3336 4-0030-1: driver version: 00.01.01
[    4.152066] sc530ai 4-0030: driver version: 00.01.01
[    4.180572] sc200ai 4-0030-6: driver version: 00.01.09
[    4.237776] rkcif rkcif-mipi-lvds: rkcif driver version: v00.02.00
[    4.260419] rkisp rkisp-vir0: rkisp driver version: v02.05.00
```

<!-- en PDF p.24; unit 149 -->

### 4.2 camera_engine_rkaiqのアップグレード {#42-upgrading-camera_engine_rkaiq}

<!-- en PDF p.24; unit 150 -->

プロセスは3つの部品から成ります:

<!-- en PDF p.24; unit 151 -->

1. SDKのメディア/isp/camera_engine_rkaiqディレクトリにあるcamera_engine_rkaiqは、gitやrepoツールを使用して直接更新することができます。 SDK内の他のディレクトリに影響を与えずにこのディレクトリだけを更新することができます。

<!-- en PDF p.24; unit 152 -->

2. カーネルは、メディア/isp/camera_engine_rkaiq ディレクトリにある git ログをチェックすることで、camera_engine_rkaiq の要件に基づいてアップグレードされるべきです。カーネルの rkisp ドライバーのバージョン番号が必須です。 たとえば:

<!-- en PDF p.24; unit 153 -->

```text
 # git log
commit 3d71d22e1e1cc080cd299b914e4e8daac2a58329
Author: ZhongYichong <zyc@rock-chips.com>
Date:   Sun Feb 18 10:17:18 2024 +0800

    release v5.0x5.0

    cherry-pick:
    6227d46 Revert "fastboot: remove rk_aiq_uapi2_sysctl_preInit_tb_info"
    f8efdd6 Revert "fastboot: _first_awb_cfg use pointer replace struct"
```

<!-- en PDF p.24; unit 154 -->

### 4.3 3Aが普通働いたら確認する方法 {#43-how-to-confirm-if-3a-is-working-normally}

<!-- en PDF p.24; unit 155 -->

画像をキャプチャすることで、画像の色や露出が正常かどうかを確認します。 同時に、実行中のプロセスがrkisp_3A_serverというバックグラウンドで次のものになっているかを確認してください。

<!-- en PDF p.24; unit 156 -->

```text
# ps -ef | grep rkisp_3A_server
  706 root      9176 S    /usr/bin/rkisp_3A_server --mmedia=/dev/media1
  746 root      2408 S    grep rkisp_3A_server
# pidof rkisp_3A_server
706
```

<!-- en PDF p.24; unit 157 -->

プロセスID 706はrkisp_3A_serverです。

<!-- en PDF p.24; unit 158 -->

#### 4.3.1 rkisp_3A_serverプロセスは検出しません {#431-no-rkisp_3a_server-process-detected}

<!-- en PDF p.24; unit 159 -->

まず、実行ファイル /usr/bin/rkisp_3A_server の存在を確認します。 存在しない場合は、camera_engine_rkaiqのバージョンとコンパイルを確認してください。 /var/log/syslog 内の rkisp_3A 関連のエラーをチェックしてください。 エラーが見つからない場合は、特定のエラーと、センサーモジュールのIQファイル(xxx.json)の不一致を見つけることができないかどうかを確認してください。 シェルでrkisp_3A_server --mmedia=/dev/media0を実行します(複数の /dev/media デバイスがある場合、 /dev/videoに対応するものを選択します)。別のシェルから画像をキャプチャします。 rkisp_3A_serverに対応したエラー情報を入手してください。

<!-- en PDF p.25; unit 160 -->

#### 4.3.2 rkisp_3A_serverの使い方 {#432-how-is-rkisp_3a_server-started}

<!-- en PDF p.25; unit 161 -->

Linux SDK では、rkisp_3A_server はスクリプト /etc/init.d/S40rkisp_3A で起動し、バックグラウンドで実行されます。 /etc/init.d/S40rkisp_3Aファイルが検出されていない場合は、ビルドルートパッケージコンパイルスクリプトのcamera_engine_rkispのバージョンとビルドルートパッケージコンパイルスクリプトを確認してください。

<!-- en PDF p.25; unit 162 -->

#### 4.3.3 センサーIQ構成ファイル名とパスを決定する方法 {#433-how-to-determine-the-sensor-iq-configuration-file-name-and-path}

<!-- en PDF p.25; unit 163 -->

センサーIQファイルは、Sc200aiなどのセンサータイプから構成されています。 モジュール名は、例えば rv1106g2 rk evb ボードで、名前は "CMK-OT2115-PC1": ロックチップ、カメラモジュール名 = "CMK-OT2115-PC1"; モジュールレンズ名は、dts で定義されます。 たとえば、次の "30IRC-F16": ロックチップ、カメラモジュールレンスの名前 = "30IRC-F16"; 上記例では、iqファイル名はsc200ai_CMK-OT2115-PC1_30IRC-F16.jsonで、 /etc/iqfiles/ディレクトリに格納されます。 ケースが敏感であることに注意して下さい。

<!-- en PDF p.25; unit 164 -->

### 4.4 露出を手動で調整する方法 {#44-how-to-manually-adjust-exposure}

<!-- en PDF p.25; unit 165 -->

マニュアル露出が必要な場合は、rkisp_3A_server プロセスを最初に終了する必要があります。 続いて、rkisp_demo.cppプログラムやlibrkisp_api.soのソースコードを参照して下さい。

<!-- en PDF p.25; unit 166 -->

### 4.5 librkaiq ログを有効にする方法 {#45-how-to-enable-librkaiq-log}

<!-- en PDF p.25; unit 167 -->

環境変数 persist_camera_engine_log を設定することにより、対応するビットは以下を表します。

<!-- en PDF p.25; unit 168 -->

```text
bits:    23-20   19-16 15-12  11-8  7-4   3-0
module: [xcore]  [ISP] [AF]   [AWB] [AEC] [NO]

0: error
1: warning
2: info
3: verbose
4: debug
```

<!-- en PDF p.25; unit 169 -->

例えば、ISP と AWB のデバッグログを有効にします。

<!-- en PDF p.25; unit 170 -->

```text
# /etc/init.d/S40rkisp_3A stop
# export persist_camera_engine_log=0x040400
# /usr/bin/rkisp_3A_server &
```

<!-- en PDF p.26; unit 171 -->

### 4.6 センサーIQファイルでの解像度の修正方法 {#46-how-to-modify-resolution-in-sensor-iq-file}

<!-- en PDF p.26; unit 172 -->

既にセンサーに対応するIQエフェクトファイルを持っていると仮定すると、このファイルの解像度を変更して別のIQファイルを取得する必要があります。これらの手順に従うことができます。 sensor_calibフィールドの幅と高さを目的の寸法に変更します。 元のIQファイル内の元の解像度のキーワードを検索し、想定されるターゲット解像度サイズでそれらすべてを置き換えます。 LSC モジュール配列の修正 lsc_v2 を検索し、配列 lsc_sect_size_x と lsc_sect_size_y を変更します。 lsc_sect_size_x配列の各要素はdst_width/16であり、合計16要素があります。 lsc_sect_size_y配列の各要素はdst_height/16で、合計16要素があります。注記:複数のシナリオの存在(昼間、夜間、HD)のため、 lsc_v2のlsc_sect_size_xとlsc_sect_size_yはIQファイルで変更する必要があります。

<!-- en PDF p.26; unit 173 -->

## 5. .. 応用開発関連 {#5-application-development-related}

<!-- en PDF p.26; unit 174 -->

C 言語リファレンスデモRKは、rkisp_demoツールとソースコードを含むLinux SDKを提供します。 rkisp_demoは、画像のキャプチャのためのシンプルなツールです。 v4l2-ctl ツールと同様に、rkisp_demo は画像を表示しません。主にソースコードの参考として提供されています。 ソースコードは、&lt;SDK&gt;/media/isp/camera_engine_rkaiq/rkisp_demoディレクトリにあります。 RKが提供するIPC SDKには、サンプルのデモソースコードと簡単なデモソースコードが含まれます。 サンプルデモは、ロック・マルチメディア・ライブラリとrkaiqライブラリに基づいてRKによって開発されたサンプルプログラムです。 さまざまなモジュールや機能に関連したアプリケーションを提供します。 ソースコードは、&lt;SDK&gt;/media/samples/example ディレクトリにあります。

<!-- en PDF p.26; unit 175 -->

```text
.
├── audio
│   ├── Makefile
│   ├── sample_ai_aenc.c
│   └── sample_ai.c
├── avs
│   ├── Makefile
│   ├── sample_avs.c
│   └── sample_multi_vi_avs.c
├── common
│   ├── fillimage.c
│   ├── isp2.x
```

<!-- en PDF p.27; unit 176 -->

```text
│   ├── isp3.x
│   ├── lib
│   ├── loadbmp.c
│   ├── loadbmp.h
│   ├── Makefile
│   ├── sample_comm_aenc.c
│   ├── sample_comm_ai.c
│   ├── sample_comm_ao.c
│   ├── sample_comm_avs.c
│   ├── sample_comm.c
│   ├── sample_comm.h
│   ├── sample_comm_iva.c
│   ├── sample_comm_ivs.c
│   ├── sample_comm.o
│   ├── sample_comm_rgn.c
│   ├── sample_comm_tde.c
│   ├── sample_comm_venc.c
│   ├── sample_comm_vi.c
│   ├── sample_comm_vo.c
│   ├── sample_comm_vpss.c
├── demo
│   ├── Makefile
│   ├── sample_demo_aiisp.c
│   ├── sample_demo_dual_aiisp.c
│   ├── sample_demo_dual_camera.c
│   ├── sample_demo_dual_camera_wrap.c
│   ├── sample_demo_multi_camera_eptz.c
│   ├── sample_demo_vi_avs_venc.c
│   ├── sample_demo_vi_venc.c
│   └── sample_rv1103_dual_memory_opt.c
├── Makefile
├── out
│   ├── bin
│   └── install_to_userdata
├── test
│   ├── Makefile
│   ├── sample_ai_aenc_adec_ao_stresstest.c
│   ├── sample_avs_stresstest.c
│   ├── sample_demo_aiisp_stresstest.c
│   ├── sample_demo_dual_aiisp_stresstest.c
│   ├── sample_demo_vi_avs_venc_stresstest.c
│   ├── sample_demo_vi_venc_stresstest.c
│   ├── sample_isp_stresstest.c
│   ├── sample_mulit_isp_stresstest.c
│   ├── sample_rgn_stresstest.c
│   ├── sample_venc_stresstest.c
│   ├── sample_vpss_stresstest.c
│   └── source
├── venc
│   ├── Makefile
│   ├── sample_multi_vi_avs_osd_venc.c
│   └── sample_vi_vpss_osd_venc.c
├── vi
│   ├── Makefile
│   ├── sample_multi_vi.c
│   ├── sample_vi.c
```

<!-- en PDF p.28; unit 177 -->

```text
│   └── sample_vi_eis.c
└── vo
    ├── Makefile
    └── sample_vi_vo.c
```

<!-- en PDF p.28; unit 178 -->

デモディレクトリは、アプリケーション例を生成し、テストディレクトリはストレステストアプリケーション例を提供します。 一般的な、VI、VO、VENC、AUDIO、AVSなどの機能モジュールに準じるほかのディレクトリは、

<!-- en PDF p.28; unit 179 -->

## 6. .. 速いブート 関連 {#6-fast-boot-related}

<!-- en PDF p.28; unit 180 -->

### 6.1 DTSの修正 {#61-dts-modification}

<!-- en PDF p.28; unit 181 -->

1. 特定のデバイスボードのハードウェア回路図に基づいて、センサー関連の接続関係、電源オン/オフピン、およびパワードメイン構成を正しく設定します。

<!-- en PDF p.28; unit 182 -->

2. 正しくrkisp_thunderbootの速いブートの記憶配分を構成し、センサーの実際の決断およびVICAPオフライン フレームの緩衝の数に従ってramdisk_rおよびramdisk_cのサイズそしてオフセットを構成して下さい。 RV1106/RV1103:

<!-- en PDF p.28; unit 183 -->

```text
&rkisp_thunderboot {
    /* reg's offset MUST match with RTOS */
    /*
    * vicap, capture raw10, ceil(w*10/8/256)*256*h *4(buf num)
    * e.g. 2304x1296: 0xf30000
    */
 // 2560 x 1440: 0x1248000
    reg = <0x00860000 0x1248000>;

&ramdisk_r {
reg = <0x1aa8000 (10 * 0x00100000)>;
};

&ramdisk_c {
    reg = <0x24a8000 (5 * 0x00100000)>;
};
```

<!-- en PDF p.28; unit 184 -->

RV1103B / RV1106B:

<!-- en PDF p.28; unit 185 -->

```text
&rkisp_thunderboot {
    /* reg's offset MUST match with RTOS */
    /*
     * vicap, capture raw10, ceil(w*10/8/256)*256*h *3(buf num) +
sizeof(rkisp_thunderboot_resmem_head)
     * In RV1103B the size of rkisp_thunderboot_resmem_head is 0x9000, and it
is 0x6000 in RV1103/RV1106
     * e.g. 2688x1520: 0xf96000(raw picture size) + 0x9000 = 0xf9f000
     */
```

<!-- en PDF p.29; unit 186 -->

```text
    reg = <0x00860000 0xf9f000>;
};

&ramdisk_r {
    reg = <0x17ff000 (10 * 0x00100000)>;
};

&ramdisk_c {
    reg = <0x21ff000 (4 * 0x00100000)>;
};
```

<!-- en PDF p.29; unit 187 -->

### 6.2カーネルセンサードライバ {#62-kernel-sensor-driver}

<!-- en PDF p.29; unit 188 -->

1. Rockchip_RV1106_RV1103_Quick_Start_Linux_Battery_IPC_Doorbell_CN.md に従って、現在の Sensor ドライバーに高速起動方式をサポートするコードを追加します。この方式では、start stream インターフェースでセンサーのレジスター列を設定せず、ストリーム開始用レジスターだけを書き込みます。

<!-- en PDF p.29; unit 189 -->

```text
static int __sc401ai_start_stream(struct sc401ai *sc401ai)
{
    int ret;

    if (!sc401ai->is_thunderboot) {
        ret = sc401ai_write_array(sc401ai->client, sc401ai->cur_mode->reg_list);
        if (ret)
            return ret;

        /* In case these controls are set before streaming */
        ret = __v4l2_ctrl_handler_setup(&sc401ai->ctrl_handler);
        if (ret)
            return ret;
    }

    // Only write the start stream register.
    return sc401ai_write_reg(sc401ai->client,
                             SC401AI_REG_CTRL_MODE,
                             SC401AI_REG_VALUE_08BIT,
                             SC401AI_MODE_STREAMING);
}
```

<!-- en PDF p.29; unit 190 -->

2. センサードライバは、露出、ゲイン、VBLANKインターフェイスを適切に設定する必要があります。そうしないと、異常な画面条件が発生することがあります。

<!-- en PDF p.29; unit 191 -->

```text
static int sc401ai_set_ctrl(struct v4l2_ctrl *ctrl)
{
    ......

    switch (ctrl->id) {
    case V4L2_CID_EXPOSURE:  // Exposure
        if (sc401ai->cur_mode->hdr_mode == NO_HDR) {
```

<!-- en PDF p.30; unit 192 -->

```text
        val = ctrl->val << 1;
        /* 4 least significant bits of exposure are fractional part */
        ret = sc401ai_write_reg(sc401ai->client,
                                 SC401AI_REG_EXPOSURE_H,
                                 SC401AI_REG_VALUE_08BIT,
                                 SC401AI_FETCH_EXP_H(val));
        ret |= sc401ai_write_reg(sc401ai->client,
                                  SC401AI_REG_EXPOSURE_M,
                                  SC401AI_REG_VALUE_08BIT,
                                  SC401AI_FETCH_EXP_M(val));
        ret |= sc401ai_write_reg(sc401ai->client,
                                  SC401AI_REG_EXPOSURE_L,
                                  SC401AI_REG_VALUE_08BIT,
                                  SC401AI_FETCH_EXP_L(val));
    }
    break;
case V4L2_CID_ANALOGUE_GAIN:  // Analog Gain
    if (sc401ai->cur_mode->hdr_mode == NO_HDR)
        ret = sc401ai_set_gain_reg(sc401ai, ctrl->val);
    break;
case V4L2_CID_VBLANK:  // VBLANK, affects frame rate
    ret = sc401ai_write_reg(sc401ai->client,
                             SC401AI_REG_VTS_H,
                             SC401AI_REG_VALUE_08BIT,
                             (ctrl->val + sc401ai->cur_mode->height)
                             >> 8);
    ret |= sc401ai_write_reg(sc401ai->client,
                              SC401AI_REG_VTS_L,
                              SC401AI_REG_VALUE_08BIT,
                              (ctrl->val + sc401ai->cur_mode->height)
                              & 0xff);
    if (!ret)
        sc401ai->cur_vts = ctrl->val + sc401ai->cur_mode->height;
    sc401ai_modify_fps_info(sc401ai);
    break;
case V4L2_CID_TEST_PATTERN:  // pattern test mode
    ret = sc401ai_enable_test_pattern(sc401ai, ctrl->val);
    break;
case V4L2_CID_HFLIP:  // Horizontal mirror
    ret = sc401ai_read_reg(sc401ai->client, SC401AI_FLIP_MIRROR_REG,
                            SC401AI_REG_VALUE_08BIT, &val);
    ret |= sc401ai_write_reg(sc401ai->client,
                              SC401AI_FLIP_MIRROR_REG,
                              SC401AI_REG_VALUE_08BIT,
                              SC401AI_FETCH_MIRROR(val, ctrl->val));
    break;
case V4L2_CID_VFLIP:  // Vertical flip
    ret = sc401ai_read_reg(sc401ai->client, SC401AI_FLIP_MIRROR_REG,
                            SC401AI_REG_VALUE_08BIT, &val);
    ret |= sc401ai_write_reg(sc401ai->client,
                              SC401AI_FLIP_MIRROR_REG,
                              SC401AI_REG_VALUE_08BIT,
                              SC401AI_FETCH_FLIP(val, ctrl->val));
    break;

    ......
```

<!-- en PDF p.31; unit 193 -->

```text
    }

    pm_runtime_put(&client->dev);
    return ret;
}
```

<!-- en PDF p.31; unit 194 -->

### 6.3 MCU RTTセンサードライバ関連の問題 {#63-mcu-rtt-sensor-driver-related-issues}

<!-- en PDF p.31; unit 195 -->

RTTセンサードライバーの開発にあたり、以下の点に注意すべき点を挙げます。

<!-- en PDF p.31; unit 196 -->

1. RTTセンサードライバでは、低解像度と高リゾリューションの両方のレジスタ構成には、センサーを制御する設定が有効であるか、または、センサーを制御してストリームを開始できる登録は含まれていません。 設定すると、RTTフェーズ中に異常なAEのコンバージェンスが発生します。 カーネルに切り替えて、高解像度画像でストリームをフェッチすると、できません。

<!-- en PDF p.31; unit 197 -->

```text
static const uint8_t g_sc401ai_2560x1440_30fps_reg_table[] = {
    ......
    0x3,  0x36,  0xf9,  0x14,
    // 0x3,  0x01,  0x00,  0x01,  // The 0x0100 register, which used to start
stream of the sensor, should not be configured
    0x3a,
}
```

<!-- en PDF p.31; unit 198 -->

2. RTTセンサードライバーの露出値とゲイン値の計算は、カーネルセンサードライバで使用されるメソッドに従うべきです。

<!-- en PDF p.31; unit 199 -->

### 6.4 センサーIQファイル {#64-sensor-iq-files}

<!-- en PDF p.31; unit 200 -->

正しいIQファイルを使用するには、JSON 形式から BIN 形式に次の形式で IQ ファイルを変換します。

<!-- en PDF p.31; unit 201 -->

```text
./media/isp/release_camera_engine_rkaiq_rv1106_arm-rockchip830-linux-
uclibcgnueabihf/host/j2s4b input_json_file output_bin_file
```

<!-- en PDF p.31; unit 202 -->

IQファイルを変更した後に素早くコンパイルするには: IQ BINファイルは、出力/出力/ media_out/isp_iqfilesディレクトリに直接配置できます。

<!-- en PDF p.31; unit 203 -->

```text
cd output/out/media_out/isp_iqfiles
```

<!-- en PDF p.31; unit 204 -->

変換用のj2s4bツールを使用します。

<!-- en PDF p.31; unit 205 -->

```text
../host/j2s4b mis2032_CMK-OT2115-PC1_30IRC-F16.json mis2032_CMK-OT2115-
PC1_30IRC-F16.bin
```

<!-- en PDF p.31; unit 206 -->

メタパーティションをコンパイルし、メタパーティションファームウェアをフラッシュします。

<!-- en PDF p.31; unit 207 -->

```text
cd -
./build.sh meta
```

<!-- en PDF p.32; unit 208 -->

あるいは、IQ BINファイルをボードにプッシュし、SDKのドキュメントを参照し、メタパーティションパラメータsensor_iq_binを更新し、効果を取るために再起動します。 ファースト・フレームのファースト・フレームの問題は、高速ブートのストリームで緑色を示す: AWB や異常暴露の可能性を検討し、JSON ファイルで earlierAwbAct 機能を有効にすることができます。

<!-- en PDF p.32; unit 209 -->

```text
"earlierAwbAct": {
  "enable": 1,
  ...
}
```

<!-- en PDF p.32; unit 210 -->

同時に、CAC モジュールを無効にします。

<!-- en PDF p.32; unit 211 -->

```text
"cac_v11": {
  "SettingPara": {
    "enable": 0,
  }
}
```

<!-- en PDF p.32; unit 212 -->

### 6.5 問題の決断 {#65-issue-resolution}

<!-- en PDF p.32; unit 213 -->

#### 6.5.1 は主要なカメラ センサーの構成の間違いを見つけませんでした {#651-not-found-main-camera-sensor-configuration-error}

<!-- en PDF p.32; unit 214 -->

ファームウェアをコンパイルする際に、以下の通りメインカメラセンサーの設定が見つからない場合、問題が発生する可能性があります。

<!-- en PDF p.32; unit 215 -->

```text
[build_meta.sh:error] Not found main camera sensor config, please add
[support_sensors] in build_meta.sh
```

<!-- en PDF p.32; unit 216 -->

解像度ステップ: まず、iqファイルが存在しているかどうかを確認し、build_meta.shスクリプトがサポートされているセンサーを追加したことを確認してください。 ボードレベルの設定を変更して、RK_CAMERA_SENSOR_IQFILESを現在のセンサーのIQファイルに設定します。 対応するセンサー用のIQ binファイルを出力/出力/media_out/isp_iqfilesディレクトリに直接配置し、カーネルとファームウェアをコンパイルします。 ブートパーティションを再フラッシュします。

<!-- en PDF p.32; unit 217 -->

#### 6.5.2 軽い感受性の構成問題 {#652-light-sensitivity-configuration-issues}

<!-- en PDF p.32; unit 218 -->

rtt 操作中、次のエラーが発生しました。

<!-- en PDF p.33; unit 219 -->

```text
Meta: ok
## Verified-boot: 0

iq_bin_mode=0
scene(day) frmRate: mode=0, val=25, keep fps
scene(night) frmRate: mode=1, val=25, update fps=15
load iq bin file finished!
gc5603-sensor_0 cur resolution, width 1480, height 832, fps 60!
gc5603-sensor_0 find dst resolution, width 2880, height 1616, fps 15!
[FASTAE]: fps/hts/vts: RTT=[60, 3223, 875], MainAIQ=[15, 3200, 3500]
[AELIB]: fastae: 3.0.5
[FASTAE]: ADC run failed! can't find rk_adc0 device!
Illegal instruction
```

<!-- en PDF p.33; unit 220 -->

一般的には、メタの光感度設定の誤差によるものです。 タイプの軽い感受性は下記のものを含んでいます:ソフトウェア ライト感受性、アナログ ライト感受性、デジタル ライト感受性。

<!-- en PDF p.33; unit 221 -->

```text
typedef enum  {
    ALS_TYPE_NONE    = 0,   // Software Light Sensitivity
    ALS_TYPE_ANALOG  = 1,   // Analog Light Sensitivity
    ALS_TYPE_DIGITAL = 2,   // Digital Light Sensitivity
} eALS_TYPE;
```

<!-- en PDF p.33; unit 222 -->

procject/make_meta/sensor_init/xxx_init.c:実際のプロジェクトで選択した光感度のタイプに応じて正しいタイプを設定します。

<!-- en PDF p.33; unit 223 -->

```text
.als_type = ALS_TYPE_ANALOG,
.als_value = FIX2INT16(10.0),
```

<!-- en PDF p.33; unit 224 -->

注意: アナログ ライト感受性を置くとき ALS_TYPE_ANALOG 、関連するセンサーのボード構成は、SDK/sysdrv/source/mcu/rt-thread/bsp/rockchip/ が有効になっている必要があります。 xxx_mcu 板/: CONFIG_RT_USING_SARADC =y ソフトウェア ライト感受性を置くとき ALS_TYPE_NONE 、関連するセンサーのボード構成には、次の設定が有効になっているべきではありません。 # CONFIG_RT_USING_SARADC 設定されていない

<!-- en PDF p.33; unit 225 -->

#### 6.5.3 カーネルクラッシュ {#653-kernel-crash}

<!-- en PDF p.33; unit 226 -->

RTT が起動してカーネルの起動に切り替えた後、rk_csirx_irq1_handler 例外でクラッシュします。 ホストドライバーが適切に登録されているのは、RTT運用フェーズではMIPIエラーが発生します。 この時点で、err1 の割り込みが入っていますが、RTT はほぼ終了しているため、RTT はホストクロックをオフにし、割込み時にレジスタにアクセスしたときにエラーが発生します。

<!-- en PDF p.34; unit 227 -->

```text
[    0.274655] [<b037486c>] (rk_csirx_irq1_handler) from [<b022e2a7>]
(__handle_irq_event_percpu+0x25/0x7e)
        [    0.275490] [<b022e2a7>] (__handle_irq_event_percpu) from [<b022e30f>]
(handle_irq_event_percpu+0xf/0x30)
        [    0.276334] [<b022e30f>] (handle_irq_event_percpu) from [<b022e34b>]
(handle_irq_event+0x1b/0x28)
        [    0.277121] [<b022e34b>] (handle_irq_event) from [<b02300d9>]
(handle_fasteoi_irq+0x57/0x90)
        [    0.277864] [<b02300d9>] (handle_fasteoi_irq) from [<b022df6f>]
(__handle_domain_irq+0x4b/0x64)
        [    0.278630] [<b022df6f>] (__handle_domain_irq) from [<b02ee983>]
(gic_handle_irq+0x41/0x4e)
        [    0.279375] [<b02ee983>] (gic_handle_irq) from [<b0208d13>]
(__irq_svc+0x53/0x7c)
```

<!-- en PDF p.34; unit 228 -->

ソリューション: 割込み例外処理を含むために、rkcifドライバを更新します。

<!-- en PDF p.34; unit 229 -->

#### 6.5.4 レンズなしでセンサーの出力効果を確認する方法 {#654-how-to-confirm-the-output-effect-of-a-sensor-without-a-lens}

<!-- en PDF p.34; unit 230 -->

レンズなしでセンサーの効果を確認すると、パターンテストモードをアクティブにして、カラーバーやグレースケール画像を表示して出力イメージの品質をチェックすることができます。 起動フローインターフェイスにパターンモードのコードを追加し、開始フローレジスタの設定を行います。 SC200AIを例に挙げる:

<!-- en PDF p.34; unit 231 -->

```text
#define SC200AI_REG_TEST_PATTERN    0x4501
#define SC200AI_TEST_PATTERN_BIT_MASK   BIT(3)
...
static int sc200ai_enable_test_pattern(struct sc200ai *sc200ai, u32 pattern)
{
    u32 val = 0;
    int ret = 0;

    ret = sc200ai_read_reg(sc200ai->client, SC200AI_REG_TEST_PATTERN,
                           SC200AI_REG_VALUE_08BIT, &val);
    if (pattern)
        val |= SC200AI_TEST_PATTERN_BIT_MASK;
    else
        val &= ~SC200AI_TEST_PATTERN_BIT_MASK;

    ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_TEST_PATTERN,
                             SC200AI_REG_VALUE_08BIT, val);
    return ret;
}

static int sc200ai_set_ctrl(struct v4l2_ctrl *ctrl)
{
    ...
    case V4L2_CID_TEST_PATTERN:
        ret = sc200ai_enable_test_pattern(sc200ai, ctrl->val);
```

<!-- en PDF p.35; unit 232 -->

```text
        break;
    ...
}
```

<!-- en PDF p.35; unit 233 -->

#### 6.5.5 カーネルは、連続的にブート後にMIPIサイズERRORを印刷します {#655-kernel-continuously-prints-mipi-size-error-after-booting}

<!-- en PDF p.35; unit 234 -->

RTT 段階の間に構成される実際のイメージの幅そして高さが正しいことを保障します。 マニュアルの説明に対してセンサーレジスタの設定を慎重にチェックします。

<!-- en PDF p.35; unit 235 -->

#### 6.5.6 解凍を停止できなかった: decompress@ff520000 {#656-failed-to-stop-decompress-decompressff520000}

<!-- en PDF p.35; unit 236 -->

カーネルの減圧障害を示す "decompress@ff520000、ret=-119" を "停止できなかった場合、問題の解決を試みることは、カーネルの減圧失敗を示す、最大周波数の修正によって spi_nor sysdrv/source/uboot/u- ファイル内のノード boot/arch/arm/dts/rv1106-evb2.dts 、それを減らすために 100MHz または下がります。

<!-- en PDF p.35; unit 237 -->

```text
&spi nor {
        spi-max-frequency = <125000000> to spi-max-frequency = <100000000>
```

<!-- en PDF p.35; unit 238 -->

#### 解凍を停止する失敗 6.5.7: decompress@ff520000、ret=-110 {#657-failed-to-stop-decompress-decompressff520000-ret-110}

<!-- en PDF p.35; unit 239 -->

カーネル展開時に "Failed to stop decompress: decompress@ff520000, ret=-110" が発生する場合は、ramdisk と CMA（Contiguous Memory Allocator）のサイズを調整し、どちらも大きく設定しすぎていないか確認してください。

<!-- en PDF p.35; unit 240 -->

#### 6.5.8 自動開始にない速いブートの適用を置く方法 {#658-how-to-set-fast-boot-applications-not-to-auto-start}

<!-- en PDF p.35; unit 241 -->

起動時に自動的に高速ブートアプリケーションを起動するようにカーネルブートスクリプトが設定されている場合、開発とデバッグ中に不便を引き起こすことがあります。 以下のメタコマンドを使用して、起動しない高速ブートアプリケーションを設定できます。

<!-- en PDF p.35; unit 242 -->

```text
make_meta --update --meta_path /dev/block/by-name/meta --cmdline NoAuto=1
```

<!-- en PDF p.35; unit 243 -->

AE ログ印刷を有効にします。また、自動起動ではなく高速ブートアプリケーションを設定しながら、.

<!-- en PDF p.35; unit 244 -->

```text
make_meta --update --meta_path /dev/block/by-name/meta --cmdline "persist_camera_engine_log=0x1ff4 NoAuto=1"
```

<!-- en PDF p.35; unit 245 -->

注意: 現在、RV1106/RV1103/RV1103B/RV1106B SDK は、このコマンドをサポートしています。

<!-- en PDF p.36; unit 246 -->

#### 6.5.9 高速ブートプロセス中にカーネルのログ印刷を設定する方法 {#659-how-to-set-up-kernel-log-printing-during-the-fast-boot-process}

<!-- en PDF p.36; unit 247 -->

方法1:対応するdtsの起動パラメータでloglevel=8を修正し、カーネルを再コンパイルし、ブートパーティションファームウェアをフラッシュします。 方法2:起動した後、シリアルポートを介してコマンドを入力してください

<!-- en PDF p.36; unit 248 -->

```text
make_meta --update --meta_path /dev/block/by-name/meta --cmdline "loglevel=8"
```

<!-- en PDF p.36; unit 249 -->

#### 6.5.10 センサーがアドバンスの出力データかどうか確認する方法 {#6510-how-to-confirm-whether-sensor-outputs-data-in-advance-after}

<!-- en PDF p.36; unit 250 -->

RTT は大きいイメージの構成に転換します

<!-- en PDF p.36; unit 251 -->

RTT が大きい画像シーケンスに切り替える際は、センサーが事前にデータを出力するかどうかを確認する必要があります。 これは、カーネルを入力せずに1ながらsplによって保持することができ、そしてoscilloscopeを使用してセンサー関連のMIPIデータ波形を測定することができます。 cd sysdrv/source/uboot/u-boot:

<!-- en PDF p.36; unit 252 -->

```text
git diff common/spl/spl.c
diff --git a/common/spl/spl.c b/common/spl/spl.c
index 6836796b4e..070388c066 100644
--- a/common/spl/spl.c
+++ b/common/spl/spl.c
@@ -739,4 +739,5 @@ void spl_cleanup_before_jump(struct spl_image_info
*spl_image)

        us = (get_ticks() - gd->sys_start_tick) / 24UL;
        printf("Total: %ld.%ld ms\n\n", us / 1000, us % 1000);
+       while(1);
}
```

<!-- en PDF p.36; unit 253 -->

#### 6.5.11 高速ブート中にオフラインのフレームの問題を簡単に配置する方法 {#6511-how-to-quickly-locate-offline-frame-issues-during-the-fast-boot}

<!-- en PDF p.36; unit 254 -->

フェーズ

<!-- en PDF p.36; unit 255 -->

デバッグスイッチを予約しました。 アクティベーション後、最初の15フレームのFS / FE割込みやバッファの回転などのデバッグ情報を印刷できます。 フレームスプライシングやフレームエラーが発生した場合は、関連するログを分析することですぐに問題が起こります。 活動方法:

<!-- en PDF p.37; unit 256 -->

```text
diff --git a/drivers/media/platform/rockchip/cif/dev.c
b/drivers/media/platform/rockchip/cif/dev.c
index c3b59414eede3..bb616b1897b58 100644
--- a/drivers/media/platform/rockchip/cif/dev.c
+++ b/drivers/media/platform/rockchip/cif/dev.c
@@ -1957,7 +1957,7 @@ int rkcif_plat_init(struct rkcif_device *cif_dev, struct
device_node *node, int
        cif_dev->sensor_linetime = 0;
        cif_dev->early_line = 0;
        cif_dev->is_thunderboot = false;
-       cif_dev->rdbk_debug = 0;
+       cif_dev->rdbk_debug = 3;

        cif_dev->resume_mode = 0;
        memset(&cif_dev->channels[0].capture_info, 0, sizeof(cif_dev->channels[0].capture_info));
```

<!-- en PDF p.37; unit 257 -->

#### 6.5.12 RTT ステージで小さな画像をキャプチャする方法とチェック {#6512-how-to-capture-small-images-at-the-rtt-stage-and-check-the}

<!-- en PDF p.37; unit 258 -->

効果

<!-- en PDF p.37; unit 259 -->

dts では、すべての rkisp、 rkcif をコメントアウトします。 と mipi: 無効な csi2_dphy_hw:disabled csi2_dphy0:disabled mipi0_csi2:disabled rkcif:disabled rkcif_mipi_lvds:disabled rkcif_mipi_lvds_sditf:disabled rkisp:disabled rkisp_vir0:disabled コマンド io -rf /tmp/1.yuv -l 393216 0x866000 0 は、小さな画像データを保存します。これは、最後の 5 フレームのデータのみを保存できます。 fastae_max_run_frame=5 を設定することで変更を強制することができます。

<!-- en PDF p.37; unit 260 -->

```text
[STREAM]: L 0, 1, 0, 0x866000, 783360, 0x45d, 0x8000, tick:59
[STREAM]: L 1, 2, 0, 0x926000, 783360, 0x45d, 0x8000, tick:76
[STREAM]: L 2, 3, 0, 0x9e6000, 783360, 0x45d, 0x8000, tick:87
[STREAM]: L 3, 4, 0, 0xaa6000, 783360, 0x45d, 0x1828, tick:98
[STREAM]: L 4, 5, 0, 0xb66000, 783360, 0x45d, 0x48d, tick:109
```

<!-- en PDF p.37; unit 261 -->

たとえば、RTTステージ中に保存されたデータの最後の数フレームを表す0x866000、0x926000などアドレス。

<!-- en PDF p.37; unit 262 -->

#### 6.5.13 ファースト フレームのイメージ色の異常 {#6513-first-frame-image-color-abnormality}

<!-- en PDF p.37; unit 263 -->

最初のフレームイメージが暗すぎるか、あまりにも緑色すぎると、通常、誤ったIQファイルが原因で異常なAWB(自動白バランス)につながり、異常を引き起こします。 次のRTTログでは、Lomaの明るさは非常に小さい値を持ち、暗く最初のフレームになります。

<!-- en PDF p.38; unit 264 -->

```text
[FASTTAE]: >>> als type: 1, als value: 0xa0000, night mode: 0
start_stream 278 tick 23
[isp_0]:rk_isr_hw_set_vicap_clk enable is 1
[FASTAE]: set_firstae 1733 tick 23
[STREAM]: L 0, 1, 0, 0x866000, 178r400, 0x2, 0x40, tick:43
[AELIB]: 1,luma=1.0000,setpoint=60.0000,curexp=0.0000,newexp=0.0000,T?
8.0000,G=1.0000,ispG=1.0000,regT=2,regG=64

[STREAM]: L 1, 2, 0, 0x9b80000 1382400, 0x2, 0x40, tick:62
[AELIB]:2,luma=1.0000,setpoint=60.0000,curexp=0.0000,newexp=0.0000,T=0.0000,G=1.0
000,ispG=1.0000 regT=2,regG=64

[STREAM]: L 2, 3, 0, 0xb0a000, 138r400, 0x2, 0x40, tick:80
[AELIB]: 3,luma=1.0000,setpoint=60.0000,curexp=0.0000 ==========fastae is
match===========
```

<!-- en PDF p.38; unit 265 -->

ソリューション: IQ ファイルの earlierAwbAct パラメータが有効化され、正しく設定されているかどうかを確認します。 以下に示すように:

<!-- en PDF p.38; unit 266 -->

```text
"earlierAwbAct":    {
        "enable":   1,
        "mode": "CALIB_AWB_EARLACT_XYREG_FIXED",
        "xyRegion": [{
        "normal":   [-161, 286, 81, -95],
        "big":  [-161, 286, 112, -125]
        }, {
        "normal":   [-803, -161, 135, -199],
        "big":  [-803, -161, 185, -224]
        }, {
        "normal":   [-1467, -796, 121, -78],
        "big":  [-1559, -796, 136, -93]
        }, {
        "normal":   [-2062, -1535, 65, -130],
        "big":  [-2017, -1535, 130, -130]
        }]
    }
```

<!-- en PDF p.38; unit 267 -->

注: クイックスタートアプリケーションでは、JSON の earlierAwbAct 機能を有効にして、できるだけ早く AWB を調整する必要があります。 通常、AWBは2フレームを計算し、結果を計算します。 AWB が高速でなければ、初期の AWB 値を使用し、WB ゲインは緑色のカラーで1つになります。 速い起動のために、調整中は、初期設定時にAUTOモードが選択され、対応するパラメータが入力されている必要があります。

<!-- en PDF p.39; unit 268 -->

## 7. . AOV関連 {#7-aov-related}

<!-- en PDF p.39; unit 269 -->

### 7.1 センサーハードウェアスタンバイモードをサポートする方法 {#71-how-to-support-sensor-hardware-standby-mode}

<!-- en PDF p.39; unit 270 -->

スタンバイモードとは、センサーが電力消費を削減するために、スリープモードまたはリセットモードにある状態を指します。 Sleep Mode センサーは、画像データストリームを止め、低電力状態で動作し、現在のレジスタ値を維持します。 たとえば、SC200AI を取るには、スリープモードに入る2つの方法があります。

<!-- en PDF p.39; unit 271 -->

1. PWDNを低く引き、I2Cの読み込みと書き込みがサポートされていない点で。

<!-- en PDF p.39; unit 272 -->

2. ストリームコントロールレジスタを0に書き込み、I2Cの読み込みと書き込みがサポートされています。 リセットモード センサーは、画像データストリームを止め、低電力状態で動作し、すべてのレジスタをリセットします。 たとえば、SC200AI を取るには、リセットモードを入力する2つの方法があります。

<!-- en PDF p.39; unit 273 -->

1. XSHUTDN を Low にします。この状態では I2C の読み書きはできません。

<!-- en PDF p.39; unit 274 -->

2. ソフトでリセットレジスタを1にし、このリセットモードは150nsの最後に読みます。 ハードウェアスタンバイモード:PWDNピンを低く引っ張ることで、スリープモードに入るセンサーを参照し、I2Cが読みやすく、書き込み不可能な低電力状態で動作する。 dts で SC200AI を例にすると、センサーノードは、属性ロックチップ、カメラモジュールstb = &lt;1&gt; を追加して、ハードウェアスタンバイモードをサポートします。 この属性の値は、ハードウェアスタンバイモードがサポートされているか、サポートを示す1と0がサポートされていないかを示します。

<!-- en PDF p.39; unit 275 -->

```text
sc200ai: sc200ai@30 {
    compatible = "smartsens,sc200ai";
    status = "okay";
    reg = <0x30>;
    ...
    rockchip,camera-module-stb = <1>;
    port {
        sc200ai_out: endpoint {
            remote-endpoint = <&csi_dphy_input1>;
            data-lanes = <1 2>;
        };
    };
};
```

<!-- en PDF p.39; unit 276 -->

センサードライバープローブインターフェイスでは、この属性値の解析を追加して、ハードウェアスタンバイモードがサポートされているかどうかを判断し、sc200ai- &gt;standby_hwメンバー変数に保存する必要があります。

<!-- en PDF p.40; unit 277 -->

ハードウェアスタンバイモードがサポートされている場合、ioctl処理インタフェースでは、quick_streamコマンドは、ストリームの開始と停止状態に応じて、関連するPWDN GPIOを上下に引きます。 睡眠中およびウェイクアップ中、v4l2 ioctlコマンドは、暴露をリセットし、レジスタを獲得するなどのために発行されます。

<!-- en PDF p.40; unit 278 -->

```text
    case RKMODULE_SET_QUICK_STREAM:
        stream = *((u32 *)arg);
        if (sc200ai->standby_hw) { // hardware standby
            if (stream) {
                if (!IS_ERR(sc200ai->pwdn_gpio))
                    gpiod_set_value_cansleep(sc200ai->pwdn_gpio, 1);
                ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_ON);

                ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);

                dev_info(&sc200ai->client->dev, "quickstream, streaming on: exit standby mode\n");
                sc200ai->is_standby = false;
            } else {
                ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);

                ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_OFF);

                if (!IS_ERR(sc200ai->pwdn_gpio))
                    gpiod_set_value_cansleep(sc200ai->pwdn_gpio, 0);

                dev_info(&sc200ai->client->dev, "quickstream, streaming off: enter standby mode\n");
                sc200ai->is_standby = true;
            }
        } else {    // software standby
            ...
        }
```

<!-- en PDF p.40; unit 279 -->

詳しくはSC200AIドライバーをご覧ください。 ソフトウェアスタンバイモード:ソフトウェアスタンバイモードは、スリープ&amp;ウェイクアップを入力すると、完全なセンサーレジスタ構成が書かれ、その後、センサーのioctlインターフェイスで、quick_streamコマンドは、ストリームレジスタのスリープ&amp;ウェイクアップモードを構成するために直接処理されます。

<!-- en PDF p.40; unit 280 -->

```text
......
} else {    // software standby
        if (stream) {
            ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_ON);

            ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);
```

<!-- en PDF p.41; unit 281 -->

```text
            dev_info(&sc200ai->client->dev, "quickstream, streaming on: exit soft standby mode\n");
       } else {
           ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                                   SC200AI_REG_VALUE_08BIT,
SC200AI_MODE_SW_STANDBY);

           ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                                    SC200AI_REG_VALUE_08BIT,
SC200AI_MIPI_CTRL_OFF);
           dev_info(&sc200ai->client->dev, "quickstream, streaming off: enter soft standby mode\n");
        }
}
```

<!-- en PDF p.41; unit 282 -->

### 7.2 塗りつぶしライトの制御 {#72-controlling-the-fill-light}

<!-- en PDF p.41; unit 283 -->

AOVモードでは、塗りつぶしの光をコントロールすることができます。 各センサーは1つの盛り土ライトを制御でき、PWMとGPIOの両タイプはライトを埋めます。 コントロール設定は、次の通りです。

<!-- en PDF p.41; unit 284 -->

1. ボードレベルの構成DTSにlight_ctlノードを追加し、ノードプロパティで、実際のハードウェア接続に基づいて、PWMとフィルライトのGPIOに対応する制御デバイスまたはピンを追加します。 ここでは例を示します。 フィラーライトはpwm7デバイスによって制御され、0のインデックスを持ち、gpioは使用されていません。

<!-- en PDF p.41; unit 285 -->

```text
/ {
    model = "Rockchip RV1106G EVB2 V10 Board";
    compatible = "rockchip,rv1106g-evb2-v10", "rockchip,rv1106";

    chosen {
        bootargs = "loglevel=0 rootfstype=erofs rootflags=dax console=ttyFIQ0 root=/dev/rd0 snd_soc_core.prealloc_buffer_size_kbytes=16 coherent_pool=0 driver_async_probe=dwmmc_rockchip";
    };
    ...
    light_ctrl: light-ctl {
        compatible = "rockchip,light-ctl";
        pwms=<&pwm7 0 25000 0>;
        light-gpios =<&gpio3 RK_PD2 GPIO_ACTIVE_HIGH>;
        rockchip,module-index = <0>;
        status = "okay";
    };
};
```

<!-- en PDF p.41; unit 286 -->

2. カーネルの設定で CONFIG_LIGHT_CTL 設定を有効にします。

<!-- en PDF p.41; unit 287 -->

3. センサードライバに関連した制御インタフェースを追加します。

<!-- en PDF p.41; unit 288 -->

```text
 #include <linux/clk.h>
@@ -40,8 +41,9 @@
 #include "../platform/rockchip/isp/rkisp_tb_helper.h"
```

<!-- en PDF p.42; unit 289 -->

```text
 #include "cam-tb-setup.h"
 #include "cam-sleep-wakeup.h"
+#include "light_ctl.h"

-#define DRIVER_VERSION         KERNEL_VERSION(0, 0x01, 0x09)
+#define DRIVER_VERSION         KERNEL_VERSION(0, 0x01, 0x10)

 #ifndef V4L2_CID_DIGITAL_GAIN
 #define V4L2_CID_DIGITAL_GAIN      V4L2_CID_GAIN
@@ -192,6 +194,7 @@ struct sc200ai {
    bool            is_standby;
    struct preisp_hdrae_exp_s init_hdrae_exp;
    struct cam_sw_info  *cam_sw_inf;
+   struct rk_light_param   light_ctl_param;
 };

 #define to_sc200ai(sd) container_of(sd, struct sc200ai, subdev)
@@ -1191,6 +1194,8 @@ static long sc200ai_ioctl(struct v4l2_subdev *sd,
unsigned int cmd, void *arg)
    u32 i, h, w;
    long ret = 0;
    u32 stream = 0;
+   int rt = 0;
+   struct rk_light_param *light_param;

    switch (cmd) {
    case RKMODULE_GET_MODULE_INFO:
@@ -1238,6 +1243,22 @@ static long sc200ai_ioctl(struct v4l2_subdev *sd,
unsigned int cmd, void *arg)

        stream = *((u32 *)arg);

+       dev_err(&sc200ai->client->dev, "%s: quick_stream = %d\n",
+           __func__, stream);
+       // light control
+       if (stream) {
+           sc200ai->light_ctl_param.light_enable = true;
+           rt = light_ctl_write(sc200ai->module_index,
+                        &sc200ai->light_ctl_param);
+       } else {
+           sc200ai->light_ctl_param.light_enable = false;
+           rt = light_ctl_write(sc200ai->module_index,
+                        &sc200ai->light_ctl_param);
+       }
+
+       dev_err(&sc200ai->client->dev, "%s: light_ctl_write ret:%d\n",
+            __func__, rt);
+
        if (sc200ai->standby_hw) { // hardware standby
            if (stream) {
                if (!IS_ERR(sc200ai->pwdn_gpio))
@@ -1284,6 +1305,18 @@ static long sc200ai_ioctl(struct v4l2_subdev *sd,
unsigned int cmd, void *arg)
        ch_info = (struct rkmodule_channel_info *)arg;
        ret = sc200ai_get_channel_info(sc200ai, ch_info);
        break;
```

<!-- en PDF p.43; unit 290 -->

```text
+
+   case RKCIS_CMD_FLASH_LIGHT_CTRL:
+       light_param = (struct rk_light_param *)arg;
+       dev_err(&sc200ai->client->dev,
+           "%s: RKCIS_CMD_FLASH_LIGHT_CTRL type: %s enable: %s\n",
+           __func__,
+           light_param->light_type == LIGHT_PWM ? "pwm" : "gpio",
+           light_param->light_enable ? "enable" : "disable");
+
+       memcpy(&sc200ai->light_ctl_param, light_param, sizeof(*light_param));
+
+       break;
    default:
        ret = -ENOIOCTLCMD;
        break;
@@ -1304,6 +1337,7 @@ static long sc200ai_compat_ioctl32(struct v4l2_subdev
*sd,
    struct rkmodule_channel_info *ch_info;
    long ret;
    u32 stream = 0;
+   struct rk_light_param *light_param = NULL;

    switch (cmd) {
    case RKMODULE_GET_MODULE_INFO:
@@ -1400,6 +1434,19 @@ static long sc200ai_compat_ioctl32(struct v4l2_subdev
*sd,
        }
        kfree(ch_info);
        break;
+   case RKCIS_CMD_FLASH_LIGHT_CTRL:
+       light_param = kzalloc(sizeof(*light_param), GFP_KERNEL);
+       if (!light_param) {
+           ret = -ENOMEM;
+           return ret;
+       }
+       ret = copy_from_user(light_param, up, sizeof(*light_param));
+       if (!ret)
+           ret = sc200ai_ioctl(sd, cmd, light_param);
+       else
+           ret = -EFAULT;
+       kfree(light_param);
+       break;
    default:
        ret = -ENOIOCTLCMD;
        break;
@@ -1451,6 +1498,10 @@ static int __sc200ai_stop_stream(struct sc200ai
*sc200ai)
        sc200ai->is_first_streamoff = true;
        pm_runtime_put(&sc200ai->client->dev);
    }
+   sc200ai->light_ctl_param.duty_cycle = 0;
+   sc200ai->light_ctl_param.light_enable = false;
+   light_ctl_write(sc200ai->module_index,
+           &sc200ai->light_ctl_param);
    return sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                 SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);
```

<!-- en PDF p.44; unit 291 -->

```text
 }
@@ -1973,6 +2024,7 @@ static int sc200ai_initialize_controls(struct sc200ai
*sc200ai)
    sc200ai->subdev.ctrl_handler = handler;
    sc200ai->has_init_exp = false;
    sc200ai->is_standby = false;
+   sc200ai->light_ctl_param.duty_cycle = 0;

    return 0;
```

<!-- en PDF p.44; unit 292 -->

4. アプリケーションコード例:

<!-- en PDF p.44; unit 293 -->

```text
--- a/sample_aov_vi.c
+++ b/sample_aov_vi.c
@@ -572,6 +572,19 @@ int main(int argc, char *argv[]) {
        if (!ctx->vi.bIfQuickStart) {
                RK_MPI_VI_StartPipe(ctx->vi.u32PipeId);
        }
+
+       // Enable VI light
+       VI_LIGHT_CTL_PARAM_S tLightCtlParam;
+       printf("%s - VI_LIGHT_CTL_PARAM_S size:%d\n", __func__,
sizeof(VI_LIGHT_CTL_PARAM_S));
+       memset(&tLightCtlParam, 0, sizeof(tLightCtlParam));
+       tLightCtlParam.light_enable = RK_TRUE;
+       tLightCtlParam.light_type = LIGHT_TYPE_PWM;
+       tLightCtlParam.duty_cycle = 25000;
+       tLightCtlParam.period = 25000;
+       tLightCtlParam.polarity = 0;
+
+       RK_MPI_VI_DevEnableLight(ctx->vi.s32DevId, ctx->vi.s32DevId,
&tLightCtlParam);
+
        if (s32ViFrameMode == 0)
                pthread_create(&vi_thread_id, 0, vi_get_stream, (void *)
(&ctx->vi));
```

<!-- en PDF p.44; unit 294 -->

### 7.3 AOV開発リファレンス文書 {#73-aov-development-reference-document}

<!-- en PDF p.44; unit 295 -->

AOVに関する詳細な開発文書については、「Rockchip_RV1106_Developer_Guide_Linux_AOV_CN.md」をご覧ください。

## ソースコードの相違点 {#source-code-differences}

メインテキストは言語ソースに従います。 RU/DEはENに従う。 他のソースからの異なるコードのフラグメントは、コメント/レイアウトの違いを含む、以下に保存されます。 これらは、結合された実行スクリプトではなく独立した例です。 ソースパラメータは無声に過渡されませんでした。

CN PDF p.6・28**

```text
# media-ctl -p -d /dev/media0 | tail -n 30
                -> "rkcif_tools_id2":0 []
        pad11: Source
                -> "stream_cif_mipi_id0":0 []
                -> "stream_cif_mipi_id1":0 []
                -> "stream_cif_mipi_id2":0 []
```

CN PDF p.7・29**

```text
                -> "stream_cif_mipi_id3":0 []
                -> "rkcif_scale_ch0":0 []
                -> "rkcif_scale_ch1":0 []
                -> "rkcif_scale_ch2":0 []
                -> "rkcif_scale_ch3":0 []
                -> "rkcif_tools_id0":0 []
                -> "rkcif_tools_id1":0 []
                -> "rkcif_tools_id2":0 [ENABLED]

- entity 58: rockchip-csi2-dphy0 (2 pads, 2 links)
             type V4L2 subdev subtype Unknown flags 0
             device node name /dev/v4l-subdev1
        pad0: Sink
                [fmt:SBGGR10_1X10/2688x1520@10000/300000 field:none]
                <- "m00_b_sc450ai 4-0030":0 [ENABLED]
        pad1: Source
                -> "rockchip-mipi-csi2":0 [ENABLED]

- entity 63: m00_b_sc450ai 4-0030 (1 pad, 1 link)
             type V4L2 subdev subtype Sensor flags 0
             device node name /dev/v4l-subdev2
        pad0: Source
                [fmt:SBGGR10_1X10/2688x1520@10000/300000 field:none]
                -> "rockchip-csi2-dphy0":0 [ENABLED]
```

CN PDF p.7・33**

```text
+++ b/drivers/media/i2c/sc530ai.c
@@ -1593,8 +1593,8 @@ static int sc530ai_open(struct v4l2_subdev *sd, struct
v4l2_subdev_fh *fh)
 }
 #endif

-#define DST_WIDTH 2880
-#define DST_HEIGHT 1616
+#define DST_WIDTH 2560
+#define DST_HEIGHT 1440
```

CN PDF p.8・37**

```text
# i2ctransfer -f -y 4 w3@0x32 0x43 0x24 0x18

4：代表 IIC 的总线号(对应的可为0,1,2,3...)
w：代表写
3：代表写 3 Byte
0x32：代表 IIC 设备地址
后边三个数据代表要写的数据,这⾥0x4324假如为16bit的寄存器地址，0x18为要写⼊的值。

# i2ctransfer -f -y 4 w1@0x30 0x08 r3

4：代表 IIC 的总线号(对应的可为0,1,2,3...)
w：表⽰写
1：表⽰写 1 Byte
0x30：代表 IIC 设备地址
r：代表读取
3：代表读取 3 Byte

这句代表的意思是从0x30地址上偏移0x08之后读取3个Byte，r后数字表⽰读取的个数。
```

CN PDF p.14・84**

```text
static const struct ov7251_mode supported_modes[] = {
        {
                .width = 640,
                .height = 480,
```

CN PDF p.15・91**

```text
常⻅命令有：
# 取 raw 图
rk_mpi_vi_test -w 1920 -h 1080 -d 0 -c 0 -m 0 -l 10 -n /dev/video0 -f 131076

# 从 mainpath 通道取 yuv 图，并保存在⽂件中。⽂件⽬录 /data/test_0_0_0.bin,可使⽤
7yuv等⼯具打开。⽂件命名根据 dev id， pipe id， chn id相关。
rk_mpi_vi_test -w 1920 -h 1080 -d 0 -c 0 -m 0 -l 10 -o 1

# 从 mainpath 通道取 yuv 图，并并编码，写⽂件。⽂件保存在/data/venc_0.bin,⽂件命名跟
chn id 有关。
rk_mpi_vi_test -w 1920 -h 1080 -d 0 -c 0 -m 1 -l 10 -o 1
...
```

CN PDF p.15・93**

```text
# 使⽤ simple_vi_bind_venc_rtsp demo，通过rtsp 实时预览(使⽤vlc 或 potplayer⼯具配
置板端IP).
simple_vi_bind_venc_rtsp -I 0 -w 1920 -h 1080 (rtsp://ip/live/0)
```

CN PDF p.17 · 116**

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
...
```

CN PDF p.17 · 118**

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

CN PDF p.20・134**

```text
#grep RK_AIQ_VERSION_REAL media/isp/camera_engine_rkaiq/rkaiq/RkAiqVersion.h

#define RK_AIQ_VERSION_REAL_V "v5.0x5.0"
```

CN PDF p.20・139**

```text
  # dmesg  | grep "version"

dmesg | grep "version"
[    0.848252] udevd[65]: starting version 3.2.7
[    3.889404] imx415 4-001a: driver version: 00.01.08
[    3.967388] os04a10 4-0036: driver version: 00.01.05
[    4.084418] sc4336 4-0030-3: driver version: 00.01.01
[    4.114867] sc3336 4-0030-1: driver version: 00.01.01
[    4.152066] sc530ai 4-0030: driver version: 00.01.01
[    4.180572] sc200ai 4-0030-6: driver version: 00.01.09
[    4.237776] rkcif rkcif-mipi-lvds: rkcif driver version: v00.02.00
[    4.260419] rkisp rkisp-vir0: rkisp driver version: v02.05.00
```

CN PDF p.24・166**

```text
.
├── audio
│   ├── Makefile
│   ├── sample_ai_aenc.c
│   └── sample_ai.c
├── avs
│   ├── Makefile
│   ├── sample_avs.c
│   └── sample_multi_vi_avs.c
├── common
│   ├── fillimage.c
│   ├── isp2.x
│   ├── isp3.x
│   ├── lib
│   ├── loadbmp.c
│   ├── loadbmp.h
│   ├── Makefile
│   ├── sample_comm_aenc.c
│   ├── sample_comm_ai.c
│   ├── sample_comm_ao.c
│   ├── sample_comm_avs.c
│   ├── sample_comm.c
│   ├── sample_comm.h
│   ├── sample_comm_iva.c
│   ├── sample_comm_ivs.c
│   ├── sample_comm.o
│   ├── sample_comm_rgn.c
│   ├── sample_comm_tde.c
│   ├── sample_comm_venc.c
│   ├── sample_comm_vi.c
│   ├── sample_comm_vo.c
│   ├── sample_comm_vpss.c
├── demo
│   ├── Makefile
│   ├── sample_demo_aiisp.c
│   ├── sample_demo_dual_aiisp.c
│   ├── sample_demo_dual_camera.c
```

CN PDF p.25・167**

```text
│   ├── sample_demo_dual_camera_wrap.c
│   ├── sample_demo_multi_camera_eptz.c
│   ├── sample_demo_vi_avs_venc.c
│   ├── sample_demo_vi_venc.c
│   └── sample_rv1103_dual_memory_opt.c
├── Makefile
├── out
│   ├── bin
│   └── install_to_userdata
├── test
│   ├── Makefile
│   ├── sample_ai_aenc_adec_ao_stresstest.c
│   ├── sample_avs_stresstest.c
│   ├── sample_demo_aiisp_stresstest.c
│   ├── sample_demo_dual_aiisp_stresstest.c
│   ├── sample_demo_vi_avs_venc_stresstest.c
│   ├── sample_demo_vi_venc_stresstest.c
│   ├── sample_isp_stresstest.c
│   ├── sample_mulit_isp_stresstest.c
│   ├── sample_rgn_stresstest.c
│   ├── sample_venc_stresstest.c
│   ├── sample_vpss_stresstest.c
│   └── source
├── venc
│   ├── Makefile
│   ├── sample_multi_vi_avs_osd_venc.c
│   └── sample_vi_vpss_osd_venc.c
├── vi
│   ├── Makefile
│   ├── sample_multi_vi.c
│   ├── sample_vi.c
│   └── sample_vi_eis.c
└── vo
    ├── Makefile
    └── sample_vi_vo.c
```

CN PDF p.26・175**

```text
&rkisp_thunderboot {
    /* reg's offset MUST match with RTOS */
    /*
     * vicap, capture raw10, ceil(w*10/8/256)*256*h *3(buf num) +
sizeof(rkisp_thunderboot_resmem_head)
     * In RV1103B the size of rkisp_thunderboot_resmem_head is 0x9000, and it
is 0x6000 in RV1103/RV1106
     * e.g. 2688x1520: 0xf96000(raw picture size) + 0x9000 = 0xf9f000
     */
    reg = <0x00860000 0xf9f000>;
};

&ramdisk_r {
    reg = <0x17ff000 (10 * 0x00100000)>;
};

&ramdisk_c {
    reg = <0x21ff000 (4 * 0x00100000)>;
};
```

CN PDF p.27 · 178**

```text
static int __sc401ai_start_stream(struct sc401ai *sc401ai)
{
    int ret;

    if (!sc401ai->is_thunderboot) {
        ret = sc401ai_write_array(sc401ai->client, sc401ai->cur_mode->reg_list);
        if (ret)
            return ret;

        /* In case these controls are set before streaming */
        ret = __v4l2_ctrl_handler_setup(&sc401ai->ctrl_handler);
        if (ret)
            return ret;
    }

    // 仅写⼊起流寄存器。
    return sc401ai_write_reg(sc401ai->client,
                SC401AI_REG_CTRL_MODE,
                SC401AI_REG_VALUE_08BIT,
                SC401AI_MODE_STREAMING);
}
```

CN PDF p.27・180**

```text
static int sc401ai_set_ctrl(struct v4l2_ctrl *ctrl)
{
    ......

    switch (ctrl->id) {
    case V4L2_CID_EXPOSURE: // 曝光
        if (sc401ai->cur_mode->hdr_mode == NO_HDR) {
            val = ctrl->val << 1;
            /* 4 least significant bits of expsoure are fractional part */
            ret = sc401ai_write_reg(sc401ai->client,
                        SC401AI_REG_EXPOSURE_H,
                        SC401AI_REG_VALUE_08BIT,
                        SC401AI_FETCH_EXP_H(val));
            ret |= sc401ai_write_reg(sc401ai->client,
                         SC401AI_REG_EXPOSURE_M,
                         SC401AI_REG_VALUE_08BIT,
                         SC401AI_FETCH_EXP_M(val));
            ret |= sc401ai_write_reg(sc401ai->client,
                         SC401AI_REG_EXPOSURE_L,
                         SC401AI_REG_VALUE_08BIT,
                         SC401AI_FETCH_EXP_L(val));
```

CN PDF p.28・181**

```text
        }
        break;
    case V4L2_CID_ANALOGUE_GAIN:    //模拟Gain
        if (sc401ai->cur_mode->hdr_mode == NO_HDR)
            ret = sc401ai_set_gain_reg(sc401ai, ctrl->val);
        break;
    case V4L2_CID_VBLANK:       // VBLANK, 影响帧率
        ret = sc401ai_write_reg(sc401ai->client,
                    SC401AI_REG_VTS_H,
                    SC401AI_REG_VALUE_08BIT,
                    (ctrl->val + sc401ai->cur_mode->height)
                    >> 8);
        ret |= sc401ai_write_reg(sc401ai->client,
                     SC401AI_REG_VTS_L,
                     SC401AI_REG_VALUE_08BIT,
                     (ctrl->val + sc401ai->cur_mode->height)
                     & 0xff);
        if (!ret)
            sc401ai->cur_vts = ctrl->val + sc401ai->cur_mode->height;
        sc401ai_modify_fps_info(sc401ai);
        break;
    case V4L2_CID_TEST_PATTERN: // pattern 测试模式
        ret = sc401ai_enable_test_pattern(sc401ai, ctrl->val);
        break;
    case V4L2_CID_HFLIP:    // ⽔平镜像
        ret = sc401ai_read_reg(sc401ai->client, SC401AI_FLIP_MIRROR_REG,
                       SC401AI_REG_VALUE_08BIT, &val);
        ret |= sc401ai_write_reg(sc401ai->client,
                     SC401AI_FLIP_MIRROR_REG,
                     SC401AI_REG_VALUE_08BIT,
                     SC401AI_FETCH_MIRROR(val, ctrl->val));
        break;
    case V4L2_CID_VFLIP:    // 垂直翻转
        ret = sc401ai_read_reg(sc401ai->client, SC401AI_FLIP_MIRROR_REG,
                       SC401AI_REG_VALUE_08BIT, &val);
        ret |= sc401ai_write_reg(sc401ai->client,
                     SC401AI_FLIP_MIRROR_REG,
                     SC401AI_REG_VALUE_08BIT,
                     SC401AI_FETCH_FLIP(val, ctrl->val));
        break;

      ......
    }

    pm_runtime_put(&client->dev);
    return ret;
}
```

CN PDF p.29・185**

```text
static const uint8_t g_sc401ai_2560x1440_30fps_reg_table[] = {
    ......
    0x3,  0x36,  0xf9,  0x14,
    // 0x3,  0x01,  0x00,  0x01,    // 0x0100 寄存器起流控制寄存器不能配置
    0x3a,
}
```

CN PDF p.29・189**

```text
./media/isp/release_camera_engine_rkaiq_rv1106_arm-rockchip830-linux-
uclibcgnueabihf/host/j2s4b   json⽂件   bin⽂件
```

CN PDF p.29・197**

```text
"earlierAwbAct ":{
    "enable":   1,
    ......
```

CN PDF p.29・199**

```text
"cac_v11":  {
                "SettingPara":  {
                    "enable":   0,
            }
```

CN PDF p.30・207**

```text
Meta: ok
## Verified-boot: 0

iq_bin_mode=0
scene(day) frmRate: mode=0, val=25, keep fps
scene(night) frmRate: mode=1, val=25, update fps=15
load iq bin file finished!
gc5603-sensor_0 cur resulotion, width 1480, height 832, fps 60!
gc5603-sensor_0 find dst resulotion, width 2880, height 1616, fps 15!
[FASTAE]: fps/hts/vts: RTT=[60, 3223, 875], MainAIQ=[15, 3200, 3500]
[AELIB]: fastae: 3.0.5
[FASTAE]: ADC run failed! can't find rk_adc0 device!
Illegal instruction
```

CN PDF p.30・209**

```text
typedef enum  {
    ALS_TYPE_NONE    = 0,   // 软光敏
    ALS_TYPE_ANALOG  = 1,   // 模拟光敏
    ALS_TYPE_DIGITAL = 2,   // 数字光敏
} eALS_TYPE;
```

CN PDF p.31・219**

```text
#define SC200AI_REG_TEST_PATTERN    0x4501
#define SC200AI_TEST_PATTERN_BIT_MASK   BIT(3)
...
static int sc200ai_enable_test_pattern(struct sc200ai *sc200ai, u32 pattern)
```

CN PDF p.32・220**

```text
{
    u32 val = 0;
    int ret = 0;

    ret = sc200ai_read_reg(sc200ai->client, SC200AI_REG_TEST_PATTERN,
                   SC200AI_REG_VALUE_08BIT, &val);
    if (pattern)
        val |= SC200AI_TEST_PATTERN_BIT_MASK;
    else
        val &= ~SC200AI_TEST_PATTERN_BIT_MASK;

    ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_TEST_PATTERN,
                 SC200AI_REG_VALUE_08BIT, val);
    return ret;
}

static int sc200ai_set_ctrl(struct v4l2_ctrl *ctrl)
{
    ...
    case V4L2_CID_TEST_PATTERN:
        ret = sc200ai_enable_test_pattern(sc200ai, ctrl->val);
        break;
    ...
}
```

CN PDF p.32・225**

```text
&spi nor {
        spi-max-frequency = <125000000> 为 spi-max-frequency = <100000000>
```

CN PDF p.36・262**

```text
case RKMODULE_SET_QUICK_STREAM:
```

CN PDF p.37・263**

```text
        stream = *((u32 *)arg);
        if (sc200ai->standby_hw) { // hardware standby
            if (stream) {
                if (!IS_ERR(sc200ai->pwdn_gpio))
                    gpiod_set_value_cansleep(sc200ai->pwdn_gpio, 1);
                ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_ON);

                ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);

                dev_info(&sc200ai->client->dev, "quickstream, streaming on: exit standby mode\n");
                sc200ai->is_standby = false;
            } else {
                ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);

                ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_OFF);

                if (!IS_ERR(sc200ai->pwdn_gpio))
                    gpiod_set_value_cansleep(sc200ai->pwdn_gpio, 0);

                dev_info(&sc200ai->client->dev, "quickstream, streaming off: enter standby mode\n");
                sc200ai->is_standby = true;
            }
        } else {    // software standby
            ...
        }
```

CN PDF p.37・265**

```text
......
} else {    // software standby
        if (stream) {
            ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MIPI_CTRL_ON);

            ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                    SC200AI_REG_VALUE_08BIT, SC200AI_MODE_STREAMING);
            dev_info(&sc200ai->client->dev, "quickstream, streaming on: exit soft standby mode\n");
       } else {
           ret = sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                                   SC200AI_REG_VALUE_08BIT,
SC200AI_MODE_SW_STANDBY);

           ret |= sc200ai_write_reg(sc200ai->client, SC200AI_REG_MIPI_CTRL,
```

CN PDF p.38・266**

```text
                                    SC200AI_REG_VALUE_08BIT,
SC200AI_MIPI_CTRL_OFF);
           dev_info(&sc200ai->client->dev, "quickstream, streaming off: enter soft standby mode\n");
        }
}
```

CN PDF p.38・273**

```text
 #include <linux/clk.h>
@@ -40,8 +41,9 @@
 #include "../platform/rockchip/isp/rkisp_tb_helper.h"
 #include "cam-tb-setup.h"
 #include "cam-sleep-wakeup.h"
+#include "light_ctl.h"

-#define DRIVER_VERSION         KERNEL_VERSION(0, 0x01, 0x09)
+#define DRIVER_VERSION         KERNEL_VERSION(0, 0x01, 0x10)

 #ifndef V4L2_CID_DIGITAL_GAIN
 #define V4L2_CID_DIGITAL_GAIN      V4L2_CID_GAIN
@@ -192,6 +194,7 @@ struct sc200ai {
    bool            is_standby;
```

CN PDF p.39・274**

```text
    struct preisp_hdrae_exp_s init_hdrae_exp;
    struct cam_sw_info  *cam_sw_inf;
+   struct rk_light_param   light_ctl_param;
 };

 #define to_sc200ai(sd) container_of(sd, struct sc200ai, subdev)
@@ -1191,6 +1194,8 @@ static long sc200ai_ioctl(struct v4l2_subdev *sd,
unsigned int cmd, void *arg)
    u32 i, h, w;
    long ret = 0;
    u32 stream = 0;
+   int rt = 0;
+   struct rk_light_param *light_param;

    switch (cmd) {
    case RKMODULE_GET_MODULE_INFO:
@@ -1238,6 +1243,22 @@ static long sc200ai_ioctl(struct v4l2_subdev *sd,
unsigned int cmd, void *arg)

        stream = *((u32 *)arg);

+       dev_err(&sc200ai->client->dev, "%s: quick_stream = %d\n",
+           __func__, stream);
+       // light control
+       if (stream) {
+           sc200ai->light_ctl_param.light_enable = true;
+           rt = light_ctl_write(sc200ai->module_index,
+                        &sc200ai->light_ctl_param);
+       } else {
+           sc200ai->light_ctl_param.light_enable = false;
+           rt = light_ctl_write(sc200ai->module_index,
+                        &sc200ai->light_ctl_param);
+       }
+
+       dev_err(&sc200ai->client->dev, "%s: light_ctl_write ret:%d\n",
+            __func__, rt);
+
        if (sc200ai->standby_hw) { // hardware standby
            if (stream) {
                if (!IS_ERR(sc200ai->pwdn_gpio))
@@ -1284,6 +1305,18 @@ static long sc200ai_ioctl(struct v4l2_subdev *sd,
unsigned int cmd, void *arg)
        ch_info = (struct rkmodule_channel_info *)arg;
        ret = sc200ai_get_channel_info(sc200ai, ch_info);
        break;
+
+   case RKCIS_CMD_FLASH_LIGHT_CTRL:
+       light_param = (struct rk_light_param *)arg;
+       dev_err(&sc200ai->client->dev,
+           "%s: RKCIS_CMD_FLASH_LIGHT_CTRL type: %s enable: %s\n",
+           __func__,
+           light_param->light_type == LIGHT_PWM ? "pwm" : "gpio",
+           light_param->light_enable ? "enable" : "disable");
+
+       memcpy(&sc200ai->light_ctl_param, light_param, sizeof(*light_param));
+
```

CN PDF p.40・275**

```text
+       break;
    default:
        ret = -ENOIOCTLCMD;
        break;
@@ -1304,6 +1337,7 @@ static long sc200ai_compat_ioctl32(struct v4l2_subdev
*sd,
    struct rkmodule_channel_info *ch_info;
    long ret;
    u32 stream = 0;
+   struct rk_light_param *light_param = NULL;

    switch (cmd) {
    case RKMODULE_GET_MODULE_INFO:
@@ -1400,6 +1434,19 @@ static long sc200ai_compat_ioctl32(struct v4l2_subdev
*sd,
        }
        kfree(ch_info);
        break;
+   case RKCIS_CMD_FLASH_LIGHT_CTRL:
+       light_param = kzalloc(sizeof(*light_param), GFP_KERNEL);
+       if (!light_param) {
+           ret = -ENOMEM;
+           return ret;
+       }
+       ret = copy_from_user(light_param, up, sizeof(*light_param));
+       if (!ret)
+           ret = sc200ai_ioctl(sd, cmd, light_param);
+       else
+           ret = -EFAULT;
+       kfree(light_param);
+       break;
    default:
        ret = -ENOIOCTLCMD;
        break;
@@ -1451,6 +1498,10 @@ static int __sc200ai_stop_stream(struct sc200ai
*sc200ai)
        sc200ai->is_first_streamoff = true;
        pm_runtime_put(&sc200ai->client->dev);
    }
+   sc200ai->light_ctl_param.duty_cycle = 0;
+   sc200ai->light_ctl_param.light_enable = false;
+   light_ctl_write(sc200ai->module_index,
+           &sc200ai->light_ctl_param);
    return sc200ai_write_reg(sc200ai->client, SC200AI_REG_CTRL_MODE,
                 SC200AI_REG_VALUE_08BIT, SC200AI_MODE_SW_STANDBY);
 }
@@ -1973,6 +2024,7 @@ static int sc200ai_initialize_controls(struct sc200ai
*sc200ai)
    sc200ai->subdev.ctrl_handler = handler;
    sc200ai->has_init_exp = false;
    sc200ai->is_standby = false;
+   sc200ai->light_ctl_param.duty_cycle = 0;

    return 0;
```

{% endraw %}
