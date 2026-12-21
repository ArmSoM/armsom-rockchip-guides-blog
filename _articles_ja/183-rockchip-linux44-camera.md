---
title: RockchipLinux 4.4カメラ:V4L2、ISP、3Aおよびアプリケーション
description: RockchipLinux 4.4カメラ:V4L2、ISP、3A、アプリケーション・V2.0.0
excerpt: RockchipLinux 4.4カメラ:V4L2、ISP、3Aおよびアプリケーション
translation_key: 183-rockchip-linux44-camera
slug: 183-rockchip-linux44-camera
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



プラットホームの参照: ベンダV2.0.0、RK3399、RK3326/PX30、RK3288、RK312x/PX3SE、RK180x; Linux 4.4。 カメラドライバー、センサーの統合、キャプチャ、デバッグは、以下の完全な技術章でカバーされます。 特定のArmSoMボード/BSP/SDK/kernelの組み合わせは、検証されていない:回路図、インターフェイス、電源/クロック、ドライバ、IQファイルをチェックします。 ベンダーの材料、ArmSoMテストではなく、ハードウェアのコマンドが実行されていない例と測定値です。 ZHは中国オリジナルの図を使用しています。EN/RU/DEは英語の原物を使用します。



技術的なpreface:このガイドはISP/CIFのドライバーの構造、センサーの開発/porting、上部層のダバッギング、適用APIおよび3Aの統合をカバーします。 ドライバーはV4L2インターフェイスをターゲットとし、ポートやアプリケーション用のインタフェースを提供します。V4L2ツールとコンセプトの知識が必要です。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)



| SoC | カーネル | ISP | CIF |
| --- | --- | --- | --- |
| RK3399 | 4.4 | 2 | — |
| RK3326/PX30 | 4.4 | 1 | 1 |
| RK3288 | 4.4 | 1 | 1 |
| RK312x/PX3SE | 4.4 | — | 1 |
| RK180x | 4.4 | 1 | 1 |



<!-- en PDF p.4; unit 0 -->

## 1. . 歴史版の紹介と頭字語 {#1-historical-version-introduction-and-acronyms}

<!-- en PDF p.4; unit 1 -->

### 1.1 頭字語 {#11-acronyms}

<!-- en PDF p.4; unit 2 -->

3Aは、オートフォーカス(AF)、オート露出(AE)、オートホワイトバランス(AWB)アルゴリズム、algorithms.soライブラリを指します。 Async サブデバイスは、センサー、MIPI DPHY などのメディアコントローラー構造下にある V4L2 サブデバイスを指します。 バイエル・ロー、または未加工バイエルは、デバイス(センサーまたはISP)から出力されるRGGB、BGGR、GRBGのデータフレーム形式を表します。 Buildroot は、Rockchip がリリースした Buildroot の一連の Linux SDK ベースを参照します。 カメラは、Rockchipセットと接続されたセンサーでVIPまたはISPで構成された完全なシステムと、この文書のドライバを参照してください。 CIF、センサーからデータを受け取り、記憶に保存するのに使用されるRKの破片のVIPモジュール。 データを転送するだけ、ISP機能無し。 DVPは、並列データ転送インタフェースで、デジタルビデオポートの略語です。 エンティティティは、メディアコントローラーフレームワークの各ノードを参照します。 FCC または FourCC は 4 つの文字 (FCC) コードで、Linux カーネルの 4 文字で表す画像形式を指します。 詳細は、FourCCの章を参照してください。 HSYNCは、DVPインターフェイスの線同期信号を参照します。 ISP、画像を受信し、処理するために使用されるイメージ信号処理。 ハードウェアとISPドライバーを全般的に参照します。 IOMMU、入力出力メモリ管理ユニット、この文書では、Rockchipチップのiohmuモジュールを意味し、物理的にフラグメントされたメモリページをcifまたはispの目に見える連続記憶にマッピングするために使用されています。 ハードウェアとIMMUドライバーを全般的に参照します。 IQ、画像の品質、この文書では、Bayer Raw Camera がデバッグした IQ xml を参照します。 3Aチューニングに使用されます。 主にトポロジー管理に用いられるLinuxカーネル用のメディアフレームワークであるMedia Controller。 MIPI は、このドキュメントの一般的な MIPI プロトコルを参照します。 MIPI-DPHY は、このドキュメントの Rockchip チップの MIPI-DPHY プロトコルに準拠する MIPI-DPHY プロトコルまたはコントローラーを指します。 MP、メインパスは、RockchipISPの出力ノードを指します。これにより、フル解像度画像を出力でき、一般的には画像や画像のキャプチャに使用されます。 PCLKはセンサーから出力されるピクセル時計です。 Pipeline は、このドキュメントのメディアコントローラー内の各エンティティティティティティティティティティティティティの相互接続によって形成されるリンクを指します。 RKCIFは、CIFの運転名を参照します。 RKISP1は、ISPドライバの名前を参照します。

<!-- en PDF p.5; unit 3 -->

SP、Self Path は、1080p 解像度のみ出力できる Rockchip ISP の出力ノードを指します。 ユーザスペースは、Linux のユーザスペース (Linux カーネル スペースに相対的な) です。 V4L2、Video4Linux2、Linuxカーネルの動画処理モジュール。 VIPは、Rockchipの動画入力プロセッサーを参照し、CIFのエイリアスとして使用しました。 VSYNC、DVPインターフェイスのフィールド同期信号。

<!-- en PDF p.5; unit 4 -->

### 1.2 ISPおよびCIFのドライバーの歴史的版 {#12-historical-versions-of-isp-and-cif-drivers}

<!-- en PDF p.5; unit 5 -->

本ドキュメントに記載のRKISP1およびRKCIFドライバは、メディアコントローラー、V4L2フレームワーク、VB2、センサーを非同期サブデバイスとして登録しています。 それぞれのコードは、ドライバー/メディア/プラットフォーム/ロックチップ/isp1/と、それぞれドライバ/メディア/プラットフォーム/ロックチップ/シフ/ディレクトリにあります。 センサーコードは、ドライバ/メディア/i2cディレクトリにあります。 以前のバージョンは、継続的に更新されず、サポートされていない。 詳細は以下です。

<!-- en PDF p.5; unit 6 -->

| ドライブ名 | タイプ | カーネル | 本記事のスコープ内 | コードの場所 |
| --- | --- | --- | --- | --- |
| RKISP1 | ISP | 4.4 | はい | ドライバー/メディア/プラットフォーム/ロックチップ/isp1 |
| RKCIF | CIF | 4.4 | はい | ドライバー/メディア/プラットフォーム/ロックチップ/シフ |
| RK-ISP10 | ISP | 4.4 | いいえ | ドライバー/メディア/プラットフォーム/ rk-isp10/ |
| RK- カムシス | CIF | 4.4 | いいえ | ドライバー/メディア/ビデオ |

<!-- en PDF p.5; unit 7 -->

### 1.3 よくある質問 ドキュメント {#13-faq-documents}

<!-- en PDF p.5; unit 8 -->

一般的にこのドキュメントは、顧客デバッグセンサーをより速く便利に推奨するので、同じディレクトリにある「Rockchip_Trouble_Shooting_Linux4.4_Camera_CN」というFAQ文書です。

<!-- en PDF p.5; unit 9 -->

## 2. . センサードライバーの開発と移植 {#2-sensor-driver-development-and-porting}

<!-- en PDF p.5; unit 10 -->

センサードライバは、ドライバ/media/i2cディレクトリにあります。 この章で説明したセンサードライバは、メディアコントローラーの属性です。そのため、ドライバ/media/i2c/soc_cameraディレクトリのドライバは適用されません。 センサードライバとRKCIFまたはRKISP1ドライバは、最大範囲に独立しており、2つは非同期的に登録され、接続関係はdtsのリモートエンドポイントによって宣言されます。 そのため、この章で説明したセンサードライバは、RKCIFとRKISP1の両方に適用されます。

<!-- en PDF p.6; unit 11 -->

メディアコントローラー構造では、センサーは、一般的にサブデバイスとして使用され、Rkcif、Rkisp1、またはパッドを介してMipi Dphyドライバとリンクされています。 主にセンサードライバーコード、dts設定、およびセンサードライバーを移植する際にデバッグする方法をご紹介します。 この章では、センサードライバの開発とポートを5つの部分にまとめ、vdd、リセット、パワーダウン、クラックなど、データシートに従って電源オンシーケンスを書きます。 センサーレジスタの設定で必要な解像度とフォーマットを出力します。 struct で必要なコールバック関数を書く v4l2_subdev_ops 、一般にを含む set_fmt, get_fmt, s_stream, s_power . . . fps、露出、ゲイン、テストパターンなどの設定用のv4l2コントローラーを追加。 プローブ()関数を記述し、メディアコントロールとサブデバイス初期化コードを追加します。 ドライバーのコーディングが完了したら、適切な習慣として、対応するドキュメントを追加する必要があります。 ドキュメント/デビストツリー/バインド/メディア/i2c/を参照できます。 このようにして、この文書に従ってボードレベルのdtsを素早く設定できます。 一般的に、ボードレベルのdtsでは、センサードライバの参照には、以下のものが必要となる:正しいclkとio muxの設定。 回路図に応じて、電源オンのシーケンスに必要なレギュレータとgpioを設定します。 ポートサブノードを追加して、cifまたはispとの接続を確立します。 この章では、 ov5695 と ov2685 をセンサードライバを分析するための例として取ります。

<!-- en PDF p.6; unit 12 -->

### 2.1 電源オンシーケンス {#21-power-on-sequence}

<!-- en PDF p.6; unit 13 -->

異なるセンサーには、異なる電源オンシーケンス要件があります。 たとえば、OVセンサーのほとんどが厳しいタイミング要件を持たない場合があります。 MCLk、vdd、リセット、およびパワーダウン状態が正しい限り、I2C通信は正しく実行でき、電力のシーケンスと遅延を心配することなく画像が出力できます。 しかし、非常に厳しい電源オン要件を持つセンサーは数多くあります。 例えば、OV2685は厳密に順守して電源をつけなければなりません。 センサーメーカーが提供するデータシートでは、通常は電源オンシーケンス図があり、注文時にのみ構成する必要があります。 センサーに電力を供給するために、_ov5695_power_on() が使用される例として drivers/media/i2c/ov5695.c を取りなさい。 以下はコードです。(削除)

<!-- en PDF p.6; unit 14 -->

```text
static int __ov5695_power_on(struct ov5695 *ov5695)
{
  int ret;
  u32 delay_us;
  struct device *dev = &ov5695->client->dev;

  ret = clk_set_rate(ov5695->xvclk, OV5695_XVCLK_FREQ);

  if (clk_get_rate(ov5695->xvclk) != OV5695_XVCLK_FREQ)
   dev_warn(dev, "xvclk mismatched, modes are based on 24MHz\n");
  ret = clk_prepare_enable(ov5695->xvclk);
```

<!-- en PDF p.7; unit 15 -->

```text
  if (!IS_ERR(ov5695->reset_gpio))
   gpiod_set_value_cansleep(ov5695->reset_gpio, 1);

  ret = regulator_bulk_enable(OV5695_NUM_SUPPLIES, ov5695->supplies);

  if (!IS_ERR(ov5695->reset_gpio))
   gpiod_set_value_cansleep(ov5695->reset_gpio, 0);

  if (!IS_ERR(ov5695->pwdn_gpio))
   gpiod_set_value_cansleep(ov5695->pwdn_gpio, 1);

  /* 8192 cycles prior to first SCCB transaction */
  delay_us = ov5695_cal_delay(8192);
  usleep_range(delay_us, delay_us * 2);

  return 0;
}
```

<!-- en PDF p.7; unit 16 -->

OV5695の電源オンシーケンスは、次のように簡単に記述され、最初にxvclk(mclk)を提供します。 次にリセットピンを有効にします。 各チャネルのvddに電力を供給します。 ここには、vdd、vodd、vddが厳密な順序を持たないため、regulator_bulkが使用されます。 vdd 間で厳しい要件がある場合、別途処理する必要があります。OV2685 ドライバーコードを参照してください。 センサーのリセットとパワーダウンピンを、作業状態に設定します。 リセットまたはパワーダウンは、それらのいずれかが必要である可能性があります。 センサーパッケージやハードウェア回路図の実際のニーズに合わせて構成します。 最後に、ov5695、電源オンが完了する前に遅延される8192のクラック サイクルのタイミング要件に応じて。 データシートで要求されるように、多くのセンサーが正常に動作することができないにもかかわらず、ベンダーが推奨するシーケンスに応じて動作する最も信頼性が高いことは間違いなくありません。 同様に、データシートにパワーダウンシーケンスが設置され、必要に応じて実装する必要があります。

<!-- en PDF p.7; unit 17 -->

#### 2.1.1 電源オンシーケンスが正しいかどうかを確認します {#211-check-whether-the-power-on-sequence-is-correct}

<!-- en PDF p.7; unit 18 -->

.probe() ステージでは、ov5695 の ov5695_check_sensor_id() などのチップ ID を読み込みます。 チップIDが正しく読み取れる場合は、一般的に電源オンシーケンスが正しいと判断し、センサーはi2c通信を正常に実行できます。

<!-- en PDF p.8; unit 19 -->

### 2.2 センサー初期化 登録リスト {#22-sensor-initialization-register-list}

<!-- en PDF p.8; unit 20 -->

OV5695とOV2685の両者は、ov5695_modeを指示し、センサーの異なる初期化モードを表すために使用されるov2685_modeを指示します。つまり、センサーは異なる解像度、異なるfpsなどの画像を出力することができます。 モードは、解像度、Mbusコード、fps、初期化リストなどを含むことができます。 初期化リストを登録し、ベンダーが直接提供したように記入してください。 リストが最後にREG_NULLで終了していることに注意する必要があります。 REG_NULLはレジスタアドレスと競合しないことに注意してください。

<!-- en PDF p.8; unit 21 -->

### 2.3 v4l2_subdev_opsのコールバック機能 {#23-the-v4l2_subdev_ops-callback-function}

<!-- en PDF p.8; unit 22 -->

v4l2_subdev_opsコールバック機能は、センサードライバのロジック制御のコアです。 コールバック機能には豊富なインタフェースが搭載されており、詳細はカーネルコードinclude/media/v4l2- subdev.h をご覧ください。 センサードライバには、少なくとも次のコールバック関数が含まれていることを推奨します。.open() は、ユーザースペースを介して /dev/v4l-subdev? ノードを開くときに .open() 関数を呼び出すでしょう。 アプリケーションのレイヤーがセンサーの制御を別々に設定する必要がある場合は、.open() を実行する必要があります。 .s_power()、電源と電源オフを含みます。 .s_stream()、設定ストリームです。 ストリームをオンにし、オフストリームを含む。 一般的に、このレジスタを出力イメージにするために設定します。.enum_mbus_code()は、ドライバーがサポートするmbus_codeを列挙します。.enum_frame_size()は、ドライバでサポートされている解像度を列挙します。 .get_fmt()、現在のセンサーによって選択した形式/サイズを返します。 .get_fmt()が欠落している場合、現在の設定されたセンサーのエンティティティティをメディアctlツールで見つけることができません。 .set_fmt()、センサーのフォーマット/サイズを設定します。 上記コールバックでは、.s_power() と .s_stream() がより複雑になります。 ov5695 ドライバー コードでは、pm_runtime は電力を管理するために使われます。 .s_stream() で v4l2_ctrl_handler_setup() を使用して、実際に制御情報を設定(v4l2 は、センサーが電源オフ時に更新される場合があります)、レジスタに書き込みます。

<!-- en PDF p.8; unit 23 -->

### 2.4 V4l2 コントローラー {#24-v4l2-controller}

<!-- en PDF p.8; unit 24 -->

特にRAW BYAYERセンサーでは、露出、ゲイン、およびブランクを動的に更新するためにv4l2コントローラー機能を実装する必要があります。 一般的な生バイエルセンサーが必要です。 OV5695のドライバーコードでは、制御がサポートされ、最大および最低の価値を置くために使用されるov5695_initialize_controls()。v4l2_ctrl_opsを指示して下さい、ov5695_set_ctrl()のコールバック機能を指定すると、この機能によって各制御に価値を置くことができます。

<!-- en PDF p.9; unit 25 -->

### 2.5 プローブ機能と登録媒体のエンティティとv4l2 {#25-probe-function-and-registration-media-entity-and-v4l2}

<!-- en PDF p.9; unit 26 -->

サブデベロッパ

<!-- en PDF p.9; unit 27 -->

プローブ機能では、まず、レギュレータ、gpio、clkなどの情報を取得してセンサーを電源オンおよびオフにします。 次に、メディアエンティティティティ、v4l2 サブデベロッパ、v4l2 コントローラー情報を登録します。 v4l2 subdev の登録は非同期です。 いくつかのキー関数は、次のようになります。 パラメータにv4l2サブデベロッパとして登録したv4l2_i2c_subdev_init()、コールバック関数が提供されます。 ov5695_initialize_controls() は v4l2 制御を初期化します。 media_entity_init()は、メディアエンティティティティとして登録され、OV5695は、ソースパッドと呼ばれる1つの出力しかありません。 v4l2_async_register_subdev()は、センサーが非同期的に登録する必要があることを宣言します。 RKISP1とRKCIFのSub Deviceを非同期的に登録するので、この呼び出しが必要です。

<!-- en PDF p.9; unit 28 -->

### 2.6 dts 例: MIPI センサー {#26-dts-example-mipi-sensor}

<!-- en PDF p.9; unit 29 -->

ハードウェア設計によると、キーは、ピンクチル(iomux)、クラック、gpio、リモートポートを構成することです。 次の例は、rk3326-evb-lp3-v10-linux.dts の OV5695 dts ノードです。

<!-- en PDF p.9; unit 30 -->

```text
ov5695: ov5695@36 {
  compatible = "ovti,ov5695";
  reg = <0x36>;

  clocks = <&cru SCLK_CIF_OUT>;
  clock-names = "xvclk";

  avdd-supply = <&vcc2v8_dvp>;
  dovdd-supply = <&vcc1v8_dvp>;
  dvdd-supply = <&vdd1v5_dvp>;

  /*reset-gpios = <&gpio2 14 GPIO_ACTIVE_HIGH>;*/
  pwdn-gpios = <&gpio2 14 GPIO_ACTIVE_HIGH>;

  rockchip,camera-module-index = <0>;
  rockchip,camera-module-facing = "back";
  rockchip,camera-module-name = "TongJu";
  rockchip,camera-module-lens-name = "CHT842-MD";

  port {
   ucam_out: endpoint {
     remote-endpoint = <&mipi_in_ucam>;
     data-lanes = <1 2>;
   };
  };
};
```

<!-- en PDF p.10; unit 31 -->

Note: pinctrl, 必要なピンのiomuxを初期化, この例には、リセットピンの初期化と、Clkのiomuxが含まれています. クロックとして名前を指定, xvclk (ドライバは、xvclkという名前の時計を読みます), すなわち, 24Mクロック. vdd供給, OV5695は3つの電源を必要とします. ポートサブノードは、mipi_in_wcam への接続を宣言するエンドポイントを定義します。 同様に、 mipi dphy は wcam_out を参照します。 データレーンは、OV5695 が 2 つのレーンを使用することを指定します。 wcam_out ノードでは、データレーンは一致する必要があります。

<!-- en PDF p.10; unit 32 -->

### 2.7 dts 例:DVPセンサー {#27-dts-example-dvp-sensor}

<!-- en PDF p.10; unit 33 -->

Mipiセンサーと比べ、DVPセンサーのdtsのデータ車線の設定はなく、エンドポイントはcifに接続され、残りの部分も同じです。 たとえば、arch/arm64/boot/dts/rockchip/rk3326-evb-lp3-v10-linux.dtsでgc2155を取る, gc2155のdtsノードでは, cif_inへのリモートエンドポイントポイント. データレーンパラメーターの設定は不要です。

<!-- en PDF p.10; unit 34 -->

### 2.8 センサーのデバッグ {#28-sensor-debugging}

<!-- en PDF p.10; unit 35 -->

センサードライバーのポートをクリアした後、正常に動作しているかどうか確認する必要があります。 デバッグプロセス中に問題が発生した場合は、FAQ文書に従ってトラブルシューティングを行ってください。

<!-- en PDF p.10; unit 36 -->

#### 2.8.1 センサーが正常に登録されているかどうか {#281-whether-the-sensor-is-registered-successfully}

<!-- en PDF p.10; unit 37 -->

センサーデバッグの重要なポイントは、i2cが正常に通信でき、チップIDが正しいかどうかです。 正しい場合、電源オンシーケンスに問題がないことを示します。 関連するログは通常、ドライバーで印刷されます。 異なるセンサーのログは同じではありません。ここでは例をとりません。 次に、センサーが既にエンティティティとして登録されているかどうかをメディアctlトポロジーで確認します。 センサーが正常に登録されている場合。

<!-- en PDF p.10; unit 38 -->

#### 2.8.2 キャプチャイメージツールから出力される {#282-is-there-any-output-from-capture-image-tools}

<!-- en PDF p.10; unit 39 -->

キャプチャツール(v4l2-ctl、gstreamer、カメラアプリなど)で画像をキャプチャしてください。

<!-- en PDF p.11; unit 40 -->

#### 2.8.3 コントロールが有効かどうかを確認します {#283-check-whether-the-control-is-effective}

<!-- en PDF p.11; unit 41 -->

v4l2-ctl を使用して、ゲイン、露出、ブランクなどの関連パラメータを設定し、センサーの制御が有効であるかを確認するために写真を生成します。 例えば、画像の明るさが増加するかどうか、ゲインや露出を増加させる。フレームレートが減少するかどうかをブランクを増やす。

<!-- en PDF p.11; unit 42 -->

## 3. . ツールのデバッグと一般的なコマンド {#3-debugging-tools-and-commonly-used-commands}

<!-- en PDF p.11; unit 43 -->

一般的に使われているキャプチャツールを中心に紹介します。 ほとんどのコマンドは比較的長いので、よりフレンドリーに読むためには、エスケープ文字\は複数の行にコマンドラインを分割するために使われます。 ユーザーは、直接コピーして貼り付けることができますが、ユーザーが1行にコマンドを入力した場合は、エスケープ文字\ を削除してください。

<!-- en PDF p.11; unit 44 -->

### 3.1 v4l-utilsの {#31-v4l-utils}

<!-- en PDF p.11; unit 45 -->

Rockchip がリリースした Linux SDK では、デフォルトで v4l-utils パッケージが統合されています。 ユーザーはビルドルートのビルディングスイッチを介してv4l-utilsパッケージをオンまたはオフすることができます。 など:

<!-- en PDF p.11; unit 46 -->

```text
# grep -rn LIBV4L_UTILS - buildroot/configs/rockchip/camera.config
BR2_PACKAGE_LIBV4L_UTILS=y
```

<!-- en PDF p.11; unit 47 -->

ユーザーは、www.linuxtv.orgの公式ウェブサイト上で構築するためのソースコードも取得できます。 v4l-utils パッケージは、次のように、Ubuntuシステムの下にあるaptツールを使用して直接インストールできます。

<!-- en PDF p.11; unit 48 -->

```text
# sudo apt-get install v4l-utils
```

<!-- en PDF p.11; unit 49 -->

### 3.2 メディアctlを使用してトポロジーを取得 {#32-use-media-ctl-to-get-topology}

<!-- en PDF p.11; unit 50 -->

メディアctlは v4l-utils パッケージのツールです。 主に、フォーマット、作物、リンク機能など、メディアフレームワークの各組織の情報をチェックし、設定するために使用されます。 カメラ機能の拡張を柔軟に実現します。 通常のアプリケーションの場合、特定のエンティティティ情報を設定する必要はありません。デフォルトは使用してください。

<!-- en PDF p.11; unit 51 -->

#### 3.2.1 表示トポロジ {#321-display-topology}

<!-- en PDF p.11; unit 52 -->

以下はトポロジーを表示するコマンドです。 Note: cif と isp が有効になっているか、複数の isps が有効になっているか、USB カメラがインサートされると、 /dev/media0 や /dev/media1、 /dev/media2 などの複数のメディアデバイスがインストールされている場合があります。

<!-- en PDF p.12; unit 53 -->

```text
# media-ctl -p -d /dev/media0
```

<!-- en PDF p.12; unit 54 -->

開発者の主な関心事は、センサーのエンティティティを見つけるかどうかです。 センサーのエンティティティが発見されていない場合、センサー登録の問題があることを意味しています。 よくあるご質問(FAQ)をご覧ください。 例えば、ov5695カメラをRK3326 SDKボードに接続した後、次の出力(削除あり)を見ることができます。

<!-- en PDF p.12; unit 55 -->

```text
# media-ctl -p -d /dev/media1
- entity 9: m00_b_ov5695 2-0036 (1 pad, 1 link)
     type V4L2 subdev subtype Sensor flags 0
     device node name /dev/v4l-subdev2
   pad0: Source
       [fmt:SBGGR10_1X10/2592x1944@10000/300000 field:none]
       -> "rockchip-mipi-dphy-rx":0 [ENABLED,DYNAMIC]
```

<!-- en PDF p.12; unit 56 -->

ov5695 の実体情報から確認できます。エンティティフルの名前は、m00_b_ov5695 2-0036 です。 V4L2 サブデバイド(サブデバイス)センサーです。 その対応するノードは /dev/v4l-subdev2 で、アプリケーション(v4l2-ctl など)が開き、設定できます。 出力(ソース)ノードが1つだけあって、これは Pad0 です。 その出力フォーマットは、SBGGR10_1X10/2592x1944@10000/300000 フィールド:none]で、SBGGR10_1X10は1つのmbus-codeの省略であり、次のセクションでは一般的なmbus-codeをリストします。 そのソース Pad0 は、 "rockchip-mipi-dphy-rx" の ( -&gt;) パッド0 にリンクされ、その現在の状態は ENABLED です。 DYNAMICは、ステータスをDISABLEDに変更することができることを意味します。 同じISPまたはCIFが同時に2つのセンサーに接続されている場合は、次の例(削除)に示すように、それらのうちの1つだけがENABLEDです。

<!-- en PDF p.12; unit 57 -->

```text
[root@rk3326_64:/]# media-ctl -p -d /dev/media1
-entity 9: irs16x5c 1-003d (1 pad, 1 link)
     type V4L2 subdev subtype Sensor flags 0
     device node name /dev/v4l-subdev2
   pad0: Source
       [fmt:SBGGR12_1X12/224x1557@10000/300000 field:none]
       -> "rockchip-mipi-dphy-rx":0 [ENABLED,DYNAMIC]

-entity 10: irs16x5c 2-003d (1 pad, 1 link)
      type V4L2 subdev subtype Sensor flags 0
      device node name /dev/v4l-subdev3
   pad0: Source
       [fmt:SBGGR12_1X12/224x1557@10000/300000 field:none]
       -> "rockchip-mipi-dphy-rx":0 [DYNAMIC]
```

<!-- en PDF p.12; unit 58 -->

上記の例では:

<!-- en PDF p.13; unit 59 -->

2つのセンサーirs16x5cは両方「rockchip-mipi-dphy-rx」:0を受け取りましたが、エンタライ9のみがENABLEDです。 リンク全体が動作を停止したときにのみセンサーを切り替える必要があります。つまり、キャプチャプロセス中にパイプライン内の各エンティティの設定を変更することはできません。

<!-- en PDF p.13; unit 60 -->

#### 3.2.2 スイッチ センサー {#322-switch-sensor}

<!-- en PDF p.13; unit 61 -->

複数のセンサーが接続されている場合は、次のコマンドで切り替えることができます。

<!-- en PDF p.13; unit 62 -->

```text
# media-ctl -d /dev/media0 \
  -l '"ov5695 7-0036":0->"rockchip-sy-mipi-dphy":0[0]'
# media-ctl -d /dev/media0 \
  -l '"ov2685 7-003c":0->"rockchip-sy-mipi-dphy":0[1]'
```

<!-- en PDF p.13; unit 63 -->

コマンドの形式は、メディア・ctl -l'"エンティティティ名":pad-&gt;"エンティティティ名":pad[Status]'です。 リンク全体では、特別な文字の&gt; [ ] のために、単一の引用符を使用する必要があります。 囲みの名前は、スペースが間にあるため、ダブルクォートを使用する必要があります。 ステータスは、アクティブまたはアクティブのステータスを 0 または 1 に表示できます。

<!-- en PDF p.13; unit 64 -->

#### 3.2.3 フォーマットとエンティティのスズを修正 {#323-modify-the-format-and-sze-of-entity}

<!-- en PDF p.13; unit 65 -->

第一次例: OV5695は複数の解像度出力をサポートしており、デフォルトでは2592x1944です。 出力解像度を1920x1080に変更します。

<!-- en PDF p.13; unit 66 -->

```text
# media-ctl -d /dev/media1 \
  --set-v4l2 '"m00_b_ov5695 2-0036":0[fmt:SBGGR10_1X10/1920x1080]'
```

<!-- en PDF p.13; unit 67 -->

OV5695の出力を変更した後、rkisp1-isp-subdevのサイズとビデオデバイスクロップはそれに応じて変更する必要があります。 前のステージのサイズが大きいため、そのステージのサイズが大きくなることはありません。

<!-- en PDF p.13; unit 68 -->

```text
# media-ctl -d /dev/media1 \
  --set-v4l2 '"rkisp1-isp-subdev":0[fmt:SBGGR10_1X10/1920x1080]'
# media-ctl -d /dev/media1 \
  --set-v4l2 '"rkisp1-isp-subdev":0[crop:(0,0)/1920x1080]'
# media-ctl -d /dev/media1 \
  --set-v4l2 '"rkisp1-isp-subdev":2[crop:(0,0)/1920x1080]'
# v4l2-ctl -d /dev/video1 \
  --set-selection=target=crop,top=0,left=0,width=1920,height=1080
```

<!-- en PDF p.13; unit 69 -->

2番目の例: 生のベイヤセンサーでは、rkisp1 はデフォルトで yuv 形式を出力し、rkisp1-isp-subdev の fmt がセンサーの fmt に変更され、MP ノードは生の画像を出力できるようにします。

<!-- en PDF p.13; unit 70 -->

```text
# media-ctl -d /dev/media1 \
  --set-v4l2 '"rkisp1-isp-subdev":2[fmt:SBGGR10/2592x1944]'
```

<!-- en PDF p.13; unit 71 -->

上記の例では、注意すべき点がいくつかあります。

<!-- en PDF p.14; unit 72 -->

特別な文字に注意を払い、シングルまたはダブルクォートを使用する必要があります。 引用符でスペースを追加または削除しないでください。 詳細は、メディア・ctl --help でご確認ください。

<!-- en PDF p.14; unit 73 -->

#### 3.2.4 一般的に使用されるmbus-codeのフォーマット {#324-commonly-used-mbus-code-formats}

<!-- en PDF p.14; unit 74 -->

Mbus-code は、Mpi dphy を介して送信するイメージ形式や、ISP 内のサブモジュール間で送信するフォーマットなど、物理的なバスで伝送するために使用される形式を記述するメディア バス ピクセル コードの略です。 特にFourCCからMbus-codeを区別する必要があります。 後者は、メモリに保存された画像形式を指します。 Mbus-code は、カーネルの include/uapi/linux/media-bus-format.h で定義されます。 以下は、この文書で一般的に使用される複数のMbus-codeをリストします。

<!-- en PDF p.14; unit 75 -->

| カーネルで定義されるマクロ | Mubs-code の省略 | タイプ | バックナンバー | バス幅 | サンプル |
| --- | --- | --- | --- | --- | --- |
| MEDIA_BUS_FMT_SBGGR8_1X8 | SBGGR8_1X8 | バイエル・ロー | 8 | 8 | 1 |
| MEDIA_BUS_FMT_SRGGB8_1X8 | SRGGB8_1X8 | バイエル・ロー | 8 | 8 | 1 |
| MEDIA_BUS_FMT_SBGGR10_1X10 | SBGGR10_1X10 | バイエル・ロー | 10 | 10 | 1 |
| MEDIA_BUS_FMT_SRGGB10_1X10 | SRGGB10_1X10 | バイエル・ロー | 10 | 10 | 1 |
| MEDIA_BUS_FMT_SBGGR12_1X12 | SBGGR12_1X12 | バイエル・ロー | 12 | 12 | 1 |
| MEDIA_BUS_FMT_SRGGB12_1X12 | SRGGB12_1X12 | バイエル・ロー | 12 | 12 | 1 |
| MEDIA_BUS_FMT_YUYV8_2X8 | YVYU8_2X8 | YUV 422の特長 | 16 | 8 | 2 |
| MEDIA_BUS_FMT_UYUV8_2X8 | UYUV8_2X8 | YUV 422の特長 | 16 | 8 | 2 |
| MEDIA_BUS_FMT_Y8_1X8 | Y8_1X8 | YUVグレー | 8 | 8 | 1 |
| MEDIA_BUS_FMT_RGB888_1X24 | RGB888_1X24 | RGB 888の特長 | 24 | 24 | 1 |

<!-- en PDF p.14; unit 76 -->

メディアctlは、サポートされているmbusコードをリストできます。

<!-- en PDF p.14; unit 77 -->

```text
# media-ctl --known-mbus-fmts
```

<!-- en PDF p.15; unit 78 -->

#### 3.2.5 ビデオデバイスを検索 {#325-find-video-devices}

<!-- en PDF p.15; unit 79 -->

地質学には複数のエンティティティティがいくつかあります。サブデバイスとビデオデバイスもあります。 旧に対応するデバイスノードは /dev/v4l-subdev で、後者は /dev/video に相当します。 複数のビデオデバイスの場合、ユーザーはどのデバイスが画像を出力できるかを最も懸念しています。

<!-- en PDF p.15; unit 80 -->

```text
# media-ctl -d /dev/media1 -e "rkisp1_selfpath"
/dev/video2
# media-ctl -d /dev/media1 -e "rkisp1_mainpath"
/dev/video1
```

<!-- en PDF p.15; unit 81 -->

上記2つのコマンドは、それぞれリンク/dev/media1のRKISP1のSPおよびMPノードのデバイスパスを表示します。 RKISP1に2つのビデオ出力装置があり、どちらも画像の出力が可能です。 RKCIF に類似しています:

<!-- en PDF p.15; unit 82 -->

```text
# media-ctl -d /dev/media0 -e "stream_cif"
/dev/video0
```

<!-- en PDF p.15; unit 83 -->

上記のコマンドは、リンク/dev/media0 の RKCIF ビデオ デバイスのパスを示します。 RKCIF は 1 つのビデオ出力ノードのみを保有しています。

<!-- en PDF p.15; unit 84 -->

```text
# v4l2-ctl -d /dev/video1 --all
```

<!-- en PDF p.15; unit 85 -->

上記コマンドは、作物、fmt、v4l2 制御など、/dev/video1 の主要パラメーターを示しています。

<!-- en PDF p.15; unit 86 -->

### 3.3 v4l2-ctl による画像のキャプチャ {#33-capture-pictures-by-v4l2-ctl}

<!-- en PDF p.15; unit 87 -->

メディア・クトルの操作は、/dev/medio0 などのメディアデバイスを介し、メディア・トポロジーの各ノードのフォーマット、サイズ、リンクを管理します。 V4l2-ctl ツールは /dev/video0 や /dev/video1 などのビデオデバイス用です。 映像機器のset_fmt、reqbuf、qbuf、dqbuf、stream_on、stream_offなどの一連の操作を行います。 この文書は、主にフレームデータを収集するためにv4l2-ctlを使用して、露出を設定し、利益を得る、VTSなど。 v4l2_control。 最初にv4l2-ctlのヘルプファイルを読むことをお勧めします。 ヘルプ文書には豊富なコンテンツがあり、多くの部分に分けられます。 ストリーミングやビデオの注意を払ってみるべきこと。 ヘルプファイルの要約は次のとおりです。

<!-- en PDF p.15; unit 88 -->

```text
# v4l2-ctl --help
```

<!-- en PDF p.15; unit 89 -->

以下にヘルプ文書を全て確認するため、豊富なコンテンツが比較的豊富です。

<!-- en PDF p.15; unit 90 -->

```text
# v4l2-ctl --help-all
```

<!-- en PDF p.15; unit 91 -->

ストリーミングに関連するパラメータを以下のように確認します。

<!-- en PDF p.16; unit 92 -->

```text
# v4l2-ctl --help-streaming
```

<!-- en PDF p.16; unit 93 -->

以下のようにvidcapに関連するパラメータをチェックします。 主に、get-fmt、set-fmt、等を含んでいます。

<!-- en PDF p.16; unit 94 -->

```text
# v4l2-ctl --help-vidcap
```

<!-- en PDF p.16; unit 95 -->

#### 3.3.1 v4l2-ctl によるフレームのキャプチャ {#331-capture-frames-by-v4l2-ctl}

<!-- en PDF p.16; unit 96 -->

例1:RKCIFで出力したNV12データの1フレームをキャプチャし、640x480の解像度で/tmp/nv12.binに保存します。 データを保存する前に、最初の3フレーム(つまり、最初の3フレームはuserspaceに返されますが、ファイルに保存されません)を捨ててください。

<!-- en PDF p.16; unit 97 -->

```text
# v4l2-ctl -d /dev/video0 \
  --set-fmt-video=width=640,height=480,pixelformat=NV12 \
  --stream-mmap=3 \
  --stream-skip=3 \
  --stream-to=/tmp/nv12.bin \
  --stream-count=1 \
  --stream-poll
```

<!-- en PDF p.16; unit 98 -->

例2:RKISPで出力したNV12データの10フレームをキャプチャし、1920x1080の解像度で/tmp/nv12.binに保存します。

<!-- en PDF p.16; unit 99 -->

```text
# v4l2-ctl -d /dev/video1 \
  --set-selection=target=crop,top=0,left=0,width=1920,height=1080
  --set-fmt-video=width=1920,height=1080,pixelformat=NV12 \
  --stream-mmap=3 \
  --stream-to=/tmp/nv12.bin \
  --stream-count=10 \
  --stream-poll
```

<!-- en PDF p.16; unit 100 -->

パラメータの注意:-d, /dev/video0 デバイスとして動作オブジェクトを指定します。 --set-selection は、入力イメージをクロップするように指定します。 特にRKISP1の前のステージのサイズが変更されると、以前のステージの出力サイズよりも選択が大きくないことを確認してください。 RKCIFの作物は --set-crop パラメーターで設定されます。 --set-fmt-video は、幅と高さとpxielformat (FourCC によって表現) を指定します。 NV12はFourCCで表すピクセル形式です。 --stream-mmapは、mmapのバッファの種類を指定します。つまり、物理的に連続または iommu マッピングされたバッファはカーネルによって割り当てられます。 --stream-skip は、最初の 3 フレームを破棄(ファイルに保存しない)指定します。 --stream-to はフレームデータを保存するファイルパスを指定します。 --stream-count は、フレームの保存先の 3 フレーム数を指定します。 --stream-count は、フレームのキャプチャしたフレーム数を指定します。 --stream-skip で破棄される回数を除きます。 --stream-poll は、このオプションは v4l2-ctl が非同期 IO を使用するため、dqbuf がブロックされていないことを確認するために、dqbuf の前に完了したフレームデータが待ち出すのに "select" を使用します。 それ以外の場合は、dqbuf はデータフレームが到着するまでブロックされます。

<!-- en PDF p.17; unit 101 -->

#### 3.3.2 露光や利益などの制御を設定 {#332-set-controls-like-exposure-and-gain}

<!-- en PDF p.17; unit 102 -->

センサードライバーがv4l2制御を実装する場合、v4l2-ctlは、画像のキャプチャ前に露出、ゲインなどをセットするために使用できます。 RKCIF または RKISP は、サブデバイスの制御を継承します。そのため、 /dev/video3 を介してセンサーの v4l2 制御を見ることができます。 以下は、RK3326 SDK デバイス上の OV5695 の関連設定です。露出、ゲイン、ブランク、test_pattern などを含みます。

<!-- en PDF p.17; unit 103 -->

```text
# v4l2-ctl -d /dev/video1 -l

User Controls

    exposure 0x00980911 (int) : min=4 max=2228 step=1 default=1104 value=1104
      gain 0x00980913 (int) : min=0 max=16383 step=1 default=1024 value=1024

Image Source Controls

vertical_blanking 0x009e0901 (int) : min=1152 max=31687 step=1 default=1152 value=1152
  analogue_gain 0x009e0903 (int) : min=16 max=248 step=1 default=248 value=248

Image Processing Controls

   test_pattern 0x009f0903 (menu): min=0 max=4 default=0 value=0
```

<!-- en PDF p.17; unit 104 -->

これらの制御はv4l2-ctlで変更できます。 例えば、露出やanalogue_gainを以下のように変更します。

<!-- en PDF p.17; unit 105 -->

```text
# v4l2-ctl -d /dev/video3 --set-ctrl'exposure=1216,analogue_gain=10'
```

<!-- en PDF p.17; unit 106 -->

#### 3.3.3 生の画像をキャプチャする {#333-capture-raw-images}

<!-- en PDF p.17; unit 107 -->

RKISP1のMPノードは、生の画像をキャプチャできます。 今回は、ISPはバイパス状態にあり、データをチューニングしません。 例えば、センサーOV5695から生のバイエルデータを出力する。 フォーマットはSBGGR10_1X10で、サイズは2592x1944です。

<!-- en PDF p.17; unit 108 -->

```text
# media-ctl -d /dev/media0 \
  --set-v4l2 '"ov5695 7-0036":0[fmt:SBGGR10_1X10/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":0[fmt:SBGGR10_1X10/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":0[crop:(0,0)/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":2[fmt:SBGGR10_1X10/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":2[crop:(0,0)/2592x1944]'
# v4l2-ctl -d /dev/video4 \
  --set-ctrl 'exposure=1216,analogue_gain=10' \
```

<!-- en PDF p.18; unit 109 -->

```text
--set-selection=target=crop,top=0,left=0,width=2592,height=1944 \
--set-fmt-video=width=2592,height=1944,pixelformat=BG10 \
--stream-mmap=3 \
--stream-to=/tmp/mp.raw.out \
--stream-count=1 \
--stream-poll
```

<!-- en PDF p.18; unit 110 -->

注:4セットのメディアctlは、センサーと一貫性のある出力フォーマットです。 ライン3と5は、クロップとセンサーのサイズを同じように設定し、つまり、クロップなしに設定します。 線6では、画像があまりにも暗い場合は、必要に応じて、余分を調整したり、明るさを増加させることができます。 センサードライバーはv4l2制御を実装する必要があります。 ライン7とライン8、v4l2-ctlは、クロップなしで選択をセットし、出力ピクセルフォーマットFourCCはBG10です。 ISPは生の画像処理を行わないが、まだ0ビットの10ビットデータを0ビットに16ビットに埋め込むことは注目すべきです。 センサー入力の10bitか12bitに関係なく、最終的な上部の層はピクセルごとの16bitです。 ベイア・ローファイルのヘッダに PGM シンボルを追加し、直接 Ubuntu で開くと表示できる pgm イメージに変換されます。 PGMヘッダーの3行を追加してください。 例えば、生画像を pgm 形式に変換します。

<!-- en PDF p.18; unit 111 -->

```text
# cat > /tmp/raw.pgm << EOF
P5
2592 1944
65535
EOF

# cat /tmp/mp.raw.out >> /tmp/raw.pgm
```

<!-- en PDF p.18; unit 112 -->

注: 行2、P5は固定識別子です。 ライン3は、スペース文字で区切る生の画像の解像度を示します。 ライン4は深さ、65535は16bitです。 8bitの場合、それに応じて255に変更します。 行 7、pgm ファイルのヘッダーの最後に生データを追加します。 pgm ヘッダーに 3 行のみあることに注意してください。空白行を追加しないでください。

<!-- en PDF p.18; unit 113 -->

#### 3.3.4 一般的にFourCCのフォーマットを使用 {#334-commonly-used-fourcc-formats}

<!-- en PDF p.18; unit 114 -->

FourCCは4文字(32ビット)で画像形式を名前付けるのに、Four Character Codes の略です。 Linuxカーネルでは、マクロ定義は次のようになります。

<!-- en PDF p.18; unit 115 -->

```text
#define v4l2_fourcc(a,b,c,d) \
  (((__u32)(a)<<0)|((__u32)(b)<<8)|((__u32)(c)<<16)|((__u32)(d)<<24))
```

<!-- en PDF p.19; unit 116 -->

FourCC で定義された形式は、画像や動画がメモリに保存される形式です。 mbus-code から区別される必要があります。 一般的にこの文書で使用されているいくつかのフォーマットは以下に記載されています。 より詳細な定義については、カーネルコードのvideodev2.hを参照してください。

<!-- en PDF p.19; unit 117 -->

| カーネルで定義されるマクロ | フォーCC |
| --- | --- |
| V4L2_PIX_FMT_NV12 | NV12 |
| V4L2_PIX_FMT_NV21 | NV21 |
| V4L2_PIX_FMT_NV16 | NV16 |
| V4L2_PIX_FMT_NV61 | NV61 |
| V4L2_PIX_FMT_NV12M | NM12 |
| V4L2_PIX_FMT_YUYV | YUYV |
| V4L2_PIX_FMT_YUV420 | YU12 |
| V4L2_PIX_FMT_SBGGR10 | BG10 |
| V4L2_PIX_FMT_SGBRG10 | GB10 |
| V4L2_PIX_FMT_SGRBG10 | BA10 |
| V4L2_PIX_FMT_SRGGB10 | RG10 |
| V4L2_PIX_FMT_GREY | GREY |

<!-- en PDF p.19; unit 118 -->

### 3.4 UbuntuのmplayerでYUV画像を表示 {#34-display-yuv-images-by-mplayer-in-ubuntu}

<!-- en PDF p.19; unit 119 -->

前のセクションでいくつかのコマンドは、フレームデータをキャプチャし、ファイルとして保存します。これは、Ubuntu環境のmplayerによって解析できます。 mplayerはaptでインストールできます。

<!-- en PDF p.19; unit 120 -->

```text
# sudo apt-get install mplayer
```

<!-- en PDF p.19; unit 121 -->

NV12の画像を640x480サイズで以下のように再生します。

<!-- en PDF p.19; unit 122 -->

```text
# W=640; H=480; mplayer /tmp/nv12.bin -loop 0 -demuxer rawvideo -fps 30 \
  -rawvideo w=${W}:h=${H}:size=$((${W}*${H}*3/2)):format=NV12
```

<!-- en PDF p.19; unit 123 -->

以下のような640x480サイズでYUYV画像を再生します。

<!-- en PDF p.19; unit 124 -->

```text
# W=640; H=480; mplayer /tmp/yuyv.bin -loop 0 -demuxer rawvideo -fps 30 \
  -rawvideo w=${W}:h=${H}:size=$((${W}*${H}*2)):format=YUY2
```

<!-- en PDF p.19; unit 125 -->

上記の例では、W と H は変数で、それ以降の参照を容易にするために幅と高さを指定します。

<!-- en PDF p.20; unit 126 -->

fps は再生速度を指定します。 fps が 1 の場合、1 秒で 1 フレームが再生されます。サイズは各フレームのサイズを参照します。フォーマットは、フォーマットを参照します。mplayer -rawvideo format=help はサポートされるすべてのフォーマットを表示できます。 Windowsでは、7yuvのような用具はイメージを解析するのに使用することができます。

<!-- en PDF p.20; unit 127 -->

### 3.5 GStreamerの使用 {#35-gstreamer-usage}

<!-- en PDF p.20; unit 128 -->

Rockchip がリリースした Linux SDK では、GStreamer を使用して、カメラの画像とエンコーディングをプレビューできます。 v4l2src プラグインは、ビデオデバイスから画像を取得するために使用できます。 デフォルトでは、rkisp_3A_serverはチューニングを開始し、通常の明るさと色で画像を取得できるようにします。

<!-- en PDF p.20; unit 129 -->

#### 3.5.1 GStreamer のイメージを表示して下さい {#351-display-images-with-gstreamer}

<!-- en PDF p.20; unit 130 -->

画面にカメラ画像を表示するコマンドです。

<!-- en PDF p.20; unit 131 -->

```text
# export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/gstreamer-1.0
# export XDG_RUNTIME_DIR=/tmp/.xdg
# gst-launch-1.0 v4l2src device=/dev/video1 ! \
  video/x-raw,format=NV12,width=2592,height=1944,framerate=30/1 ! kmssink
```

<!-- en PDF p.20; unit 132 -->

#### 3.5.2 GStreamer とビデオと画像のエンコーディング {#352-videos-and-images-encoding-with-gstreamer}

<!-- en PDF p.20; unit 133 -->

Linux SDK にはハードウェアエンコーディングも搭載しています。 以下のコマンドは、カメラデータをファイルへエンコードし保存することができます。

<!-- en PDF p.20; unit 134 -->

```text
# gst-launch-1.0 v4l2src device=/dev/video1 num-buffers=100 ! \
  video/x-raw,format=NV12,width=1920,height=1088,framerate=30/1 ! \
  videoconvert ! mpph264enc ! h264parse ! mp4mux ! \
  filesink location=/tmp/h264.mp4
```

<!-- en PDF p.20; unit 135 -->

```text
# gst-launch-1.0 -v v4l2src device=/dev/video1 num-buffers=10 ! \
  video/x-raw,format=NV12,width=1920,height=1080 ! mppjpegenc ! \
  multifilesink location=/tmp/test%05d.jpg
```

<!-- en PDF p.20; unit 136 -->

注意: mppjpegenc と mpph264enc エンコーダは、ロックチップモッププラグインが提供するハードウェアエンコードです。 mpp エンコーダは 16 のアライメントで高さを必要とします。そのため、カーネルはこのパッチを含まなければなりません: fea937b015e7 メディア: ロックチップ: isp1/cif: queue_setup に 16 に設定高さアライメント.

<!-- en PDF p.21; unit 137 -->

### 3.6 板はスクリーンなしでデバッグします {#36-boards-debugging-without-screen}

<!-- en PDF p.21; unit 138 -->

RockchipLinux SDKは、librkuvc.soを提供します。このインターフェイスにより、ボードはUVcカメラとして使用でき、USB OTGケーブルでPCに接続することができます。 アプリケーション開発の章では、参照のためにサンプルコードが与えられます。

<!-- en PDF p.21; unit 139 -->

### 3.7 デバッグスイッチをオンにする {#37-turn-on-debugging-switch}

<!-- en PDF p.21; unit 140 -->

RKISP1 または RKCIF ドライバーには、以下のコマンドでオンにすることができます v4l2_dbg() ログがいくつか含まれています。

<!-- en PDF p.21; unit 141 -->

```text
# echo 1 > /sys/module/video_rkcif/parameters/debug
```

<!-- en PDF p.21; unit 142 -->

または

<!-- en PDF p.21; unit 143 -->

```text
# echo 1 > /sys/module/video_rkisp1/parameters/debug
```

<!-- en PDF p.21; unit 144 -->

また、VB2とV4L2はデバッグスイッチも搭載しています。 VB2関連のログは以下のように開きます。

<!-- en PDF p.21; unit 145 -->

```text
# echo 7 > /sys/module/videobuf2_core/parameters/debug
```

<!-- en PDF p.21; unit 146 -->

VB2 ログは、主に reqbuf、qbuf、dqbuf、バッファの状態の変更など、バッファローテーションを含みます。 vb2 モジュールスイッチは一般的なスイッチであり、vb2(VPU/ISPなど)を使用する他の関連ログも出力を有効にしておくべきだと指摘すべきです。 ioctl 呼び出しなどの v4l2 関連のログを開きます。 以下のコマンドは、関連するすべてのv4l2ログを開きます。

<!-- en PDF p.21; unit 147 -->

```text
# echo 0x1f > /sys/class/video4linux/video0/dev_debug
```

<!-- en PDF p.21; unit 148 -->

ログの小さな部分だけを開くこともできます。 カーネルのマクロは、各ビットごとにログが有効化するかどうかを定義します。 必要なログに対応するビットをオンにします。 これらのマクロは、カーネルヘッダファイル include/media/v4l2-ioctl.h で定義されます。

<!-- en PDF p.21; unit 149 -->

```text
/* Just log the ioctl name + error code */
#define V4L2_DEV_DEBUG_IOCTL     0x01
/* Log the ioctl name arguments + error code */
#define V4L2_DEV_DEBUG_IOCTL_ARG   0x02
/* Log the file operations open, release, mmap and get_unmapped_area */
#define V4L2_DEV_DEBUG_FOP      0x04
/* Log the read and write file operations and the VIDIOC_(D)QBUF ioctls */
#define V4L2_DEV_DEBUG_STREAMING   0x08
/* Log poll() */
#define V4L2_DEV_DEBUG_POLL      0x10
```

<!-- en PDF p.22; unit 150 -->

## 4. . 3A統合方法 {#4-3a-integration-method}

<!-- en PDF p.22; unit 151 -->

このセクションの内容は、RKISP1 にのみ適用されます。 RKCIFはISP機能なしで、3Aを必要としません。 3Aをサポートするため、過去のバージョンで多くの方法が追加され、librkisp.soライブラリのアプリケーションプログラムリンクを提供できます。 rkisp、rkv4l2src gstreamerプラグインをGStreamerをサポートするように書きます。 しかし、上記の方法はアプリケーションに問題があり、VLCやChromeブラウザなどの既存のプログラムには有効に適応しません。 RKISP1 v0.1.5 ドライバーと camera_engine_rkisp v2.2.0 バージョンの後、rkisp_3A_server プロセスが追加され、3A チューニングを自動的にトリガーおよび完了します。 このようにして、アプリケーションは3Aライブラリlibrkisp.soを必要としませんが、データフローのみを担当しています。 GStreamerのv4l2srcプラグインは直接使用できます。vlcなどのオープンソースツールも直接使用でき、通常の3A画像を得ることができます。

<!-- en PDF p.22; unit 152 -->

### 4.1 rkisp_3A_server {#41-rkisp_3a_server}

<!-- en PDF p.22; unit 153 -->

カーネルのRKISP1ドライバ、camera_engine_rkisp、および関連するスタートアップスクリプトを含みます。 最新のRockchip Linux SDKに更新したら、次の3つのメインパーツを含む3Aはデフォルトで既に統合されています。RKISP1のドライババージョンはv0.1.5以降です。 バージョン番号は、kernel/drivers/media/platform/rockchip/isp1/version.h で定義されています。 camera_engine_rkisp パッケージは v2.2.0 以降に更新されます。 パスは外部/camera_engine_rkispにあります。 camera_engine_rkisp ビルドスクリプトとセルフスターティングスクリプトのパスは、ビルドルート/パッケージ/Rockchip/camera_engine_rkisp ビルドする camera_engine_rkisp が組み込まれているファイルは次のとおりです。

<!-- en PDF p.22; unit 154 -->

```text
/usr/bin/rkisp_3A_server
/usr/lib/librkisp.so
/usr/lib/librkisp_api.so
/usr/lib/rkisp/
      ├── ae
      │ └── librkisp_aec.so
      ├── af
      │ └── librkisp_af.so
      └── awb
        └── librkisp_awb.so
/etc/iqfiles/
/etc/init.d/S40rkisp_3A
```

<!-- en PDF p.22; unit 155 -->

注:

<!-- en PDF p.23; unit 156 -->

rkisp_3A_server 、実行可能ファイルであり、必要に応じて監視および開始3A調整を担当しています。 librkisp.so 3Aのメインインターフェイスを実装し、それぞれaec、af、awbリンクライブラリを呼び出します。 後者は、iqfilesディレクトリーを開き、iqパラメーターとXMLファイルをセンサーに保存しません。 S40rkisp_3A ブートスクリプトは rkisp_3A_server 起動時に起動できるので、別の起動方法を除いて、Rockchipが提供するDebianシステムの他のロジックはLinux SDKと同じです。

<!-- en PDF p.23; unit 157 -->

### 4.2 rkisp_3A_serverのログを有効にします {#42-enable-rkisp_3a_server-log}

<!-- en PDF p.23; unit 158 -->

環境変数の宣言でログを有効にします。例えば、AEC ログを以下のように開きます。

<!-- en PDF p.23; unit 159 -->

```text
# export persist_camera_engine_log=0x40
```

<!-- en PDF p.23; unit 160 -->

上記行を /etc/init.d/S40rkisp_3A に追加すると、ログは /var/log/messages に保存されます。 ログが多ければ、メッセージファイルは /var/log/messages.0 や /var/log/messages.1 などの複数のファイルに分割されます。 ユーザーがログをパックするときは、すべてのログをパックするのを忘れないでください。例えば:

<!-- en PDF p.23; unit 161 -->

```text
# tar zcvf /tmp/camera-log.tar.gz /var/log/messages*
```

<!-- en PDF p.23; unit 162 -->

ログは、以下のモジュールに従って開くことができます。

<!-- en PDF p.23; unit 163 -->

```text
bits: 31-28 27-24 23-20 19-16 15-12 11-8 7-4 3-0
module: [u]  [u]  [xcore] [ISP] [AF] [AWB] [AEC] [NO]
   *[u] means unused now.
each module log has following ascending levels:
   0: error
   1: warning
   2: info
   3: verbose
   4: debug
   5: low1
   6-7: unused, now the same as debug
```

<!-- en PDF p.23; unit 164 -->

特別な注意: ユーザーがターミナルでrkisp_3A_serverを起動し、ログを開く必要がある場合は、ログが大きすぎるため、ログをファイルにリダイレクトすることをお勧めします。それは、直接遅くデバイスに印刷することはできません(シリアルポート、シェルのデフォルト出力など)。

<!-- en PDF p.23; unit 165 -->

```text
# /etc/init.d/S40rkisp_3A stop
# export persist_camera_engine_log=0x40
# /usr/bin/rkisp_3A_server --mmedia=/dev/media0 > /tmp/log 2>&1
```

<!-- en PDF p.23; unit 166 -->

上記のように、サービスを停止し、環境変数を設定し、コマンドを実行してrkisp_3A_serverを起動し、ログを/tmp/logファイルにリダイレクトします。

<!-- en PDF p.24; unit 167 -->

![出典技術図・EN PDF p.24](/docs/rockchip-linux44-camera/assets/en-p024-vector-01.webp)

### 4.3 XMLローディング加速機能 {#43-xml-loading-acceleration-function}

<!-- en PDF p.24; unit 168 -->

起動や画像の表示を高速にする必要がある製品については、xml ローディング加速を提供します。 マクロ定義を開くことで

<!-- en PDF p.24; unit 169 -->

```text
# make menuconfig

│ │ --- Rockchip BSP packages                    │ │
│ │ [*] Rockchip Camera Engine for linux               │ │
│ │ [*] Rockchip Camera Engine 3A service run in booting       │ │
│ │   Specify a directory to store xml speed up bin (disabled) ---> │ │
│ │ ()  Rockchip Camera Engine IQ xml file             │ │
```

<!-- en PDF p.24; unit 170 -->

rootfs が書き込み可能かどうかに応じて、オプション ディレクトリを指定して xml の速度を bin に格納します。

<!-- en PDF p.24; unit 171 -->

```text
│ │       (X) disabled             │ │
│ │       ( ) /etc/iqfiles-db          │ │
│ │       ( ) /userdata/iqfiles-db        │ │
```

<!-- en PDF p.24; unit 172 -->

rootfs がのみ読み込まれた場合は、 /userdata/iqfiles-db のみ選択できます。 このオプションは、xml bin を格納するためのディレクトリと、その場所にあるファイルシステムが書き込み可能であるように指定します。

<!-- en PDF p.24; unit 173 -->

### 4.4 rkisp_3A_serverの実行シーケンス {#44-execution-sequence-of-rkisp_3a_server}

<!-- en PDF p.24; unit 174 -->

rkisp_3A_serverのシーケンス図は以下の通りです。

<!-- en PDF p.24; unit 175 -->

userspace_app kernel_rkisp1_driver rkisp_3A_server 3A_Tunning_Thread は画像をキャプチャする開始

<!-- en PDF p.24; unit 176 -->

配列の転写: スタートキャプチャ → RAW は 3A → チューニングスレッド → スレッド開始 → メッセージ/タイムアウト キャプチャー; 連続画像出力とチューニング; 終了キャプチャ → 終了 → 終了 → チューニング → メッセージ/タイムアウト エンド キャプチャを終了する準備が整います。

<!-- en PDF p.24; unit 177 -->

終了する準備は終了します チューニング スレッド チューニング スレッド メッセージまたはタイムアウト、終了 キャプチャ画像

<!-- en PDF p.24; unit 178 -->

userspace_app kernel_rkisp1_driver rkisp_3A_server 3A_Tunning_Threadの特長

<!-- en PDF p.25; unit 179 -->

## 5. .. アプリケーション開発 {#5-applications-development}

<!-- en PDF p.25; unit 180 -->

v4l2-ctl、GStreamer、VLCなどを通じて直接画像をキャプチャしプレビューするだけでなく、ユーザーはV4L2インターフェイスに基づいてプログラムを作成して画像をキャプチャし、それらを処理することができます。 アプリケーションは、librkisp.soライブラリを単独でリンクして、より豊かな画像情報を得ることができます。例えば: 手動で暴露時間を制御し、利益を得る。 一定区域のための露出の重量そして点のメーターで計ることを置いて下さい。 各領域の平均明るさ、画像全体のヒストグラムなどの明るさ統計を取得します。 最大限のfpsを制御し、画質を改善するために得ます。 上記機能はすべてlibrkisp.soにリンクした後で入手できます。 そのため、rkisp_3A_server プロセスは最初は停止し、3A 初期化とアプリケーションで起動する必要があります。

<!-- en PDF p.25; unit 181 -->

```text
# /etc/init.d/S40rkisp_3A stop
```

<!-- en PDF p.25; unit 182 -->

または直接S40rkisp_3Aを削除して下さい。

<!-- en PDF p.25; unit 183 -->

```text
# rm /etc/init.d/S40rkisp_3A
```

<!-- en PDF p.25; unit 184 -->

### 5.1 librkisp_api.soインターフェイス使用法 {#51-librkisp_apiso-interface-usage}

<!-- en PDF p.25; unit 185 -->

より速く使うためには、camera_engine_rkispはrkisp_apiインターフェイスを提供します。これはlibrkisp_api.soに組み込まれ、直接呼ばれることができます。 参照として使うこともできます。 その主な API 宣言は、rkisp_api.h ヘッダーファイルにあります。 最初の例は、1920x1080の画像を開いてください。

<!-- en PDF p.25; unit 186 -->

```text
int test_capture_mmap_quick()
{
  const struct rkisp_api_ctx *ctx;
  const struct rkisp_api_buf *buf;
  int count = 10;

  ctx = rkisp_open_device("/dev/video1", 0);
  if (ctx == NULL)
   return -1;

  rkisp_set_fmt(ctx, 1920, 1080, ctx->fcc);

  if (rkisp_start_capture(ctx))
   return -1;

  do {
   buf = rkisp_get_frame(ctx, 0);
```

<!-- en PDF p.26; unit 187 -->

```text
   /* Deal with the buffer */

   rkisp_put_frame(ctx, buf);
  } while (count--);

  rkisp_stop_capture(ctx);
  rkisp_close_device(ctx);

  return 0;
}
```

<!-- en PDF p.26; unit 188 -->

上記コードでは、3Aチューニングに引き続きrkisp_3A_serverを使用する必要があります。 より多くの3A関連情報を取得したい場合、開いたときにパラメータを変更します。

<!-- en PDF p.26; unit 189 -->

```text
ctx = rkisp_open_device("/dev/video1", 1);
```

<!-- en PDF p.26; unit 190 -->

取得したバグには、統計情報が含まれている。 2番目の例では、例えば、ov5695のデフォルト出力解像度を1920x1080に変更します。

<!-- en PDF p.26; unit 191 -->

```text
const struct rkisp_api_ctx *ctx;

ctx = rkisp_open_device("/dev/video1", 0);
if (ctx == NULL)
  return -1;
rkisp_set_sensor_fmt(ctx, 1920, 1080, MEDIA_BUS_FMT_SBGGR10_1X10);
```

<!-- en PDF p.26; unit 192 -->

### 5.2 DMA Bufferによるメモリ共有 {#52-share-memory-by-dma-buffer}

<!-- en PDF p.26; unit 193 -->

複数のモジュール間でバッファをシェアすることで、メモリのコピーを減らし、効率性を向上させることができます。 DMA Buffer は詳細な方法です。 DMA Bufferは、カメラ、RGA(画像処理モジュール)、DRM(表示)、MPP(コーディング)のメモリを共有できます。 デフォルトでは、rkisp_api は、カーネルからメモリを割り当てる mmap を使用します。 メモリをユーザスペースにエクスポートし、他のモジュールの DMA Buffer として使用できます。 逆に、他のモジュールからDMAバッファも受け入れ、カーネルがデータをフレームを収集するときに、ターゲットバッファに直接書き込むこともできます。 最初の例では、MMAP を使用して DMA Buffer を他のモジュールにエクスポートします。

<!-- en PDF p.26; unit 194 -->

```text
const struct rkisp_api_ctx *ctx;
const struct rkisp_api_buf *buf;

ctx = rkisp_open_device("/dev/video1", 0);
if (ctx == NULL || rkisp_start_capture(ctx))
  return -1;

rkisp_get_frame(ctx, 0);
printf("size: %d, dmabuf fd: %d\n", buf->size, buf->fd);
```

<!-- en PDF p.27; unit 195 -->

上記の例では、buf-&gt;fd は他のモジュールで直接使用できる DMA バッファ記述子です。 しかし、その点に注意を払う必要があります。バッファが使用される前に、rkisp_put_frame()は呼び出せません。 バッファを使わずに、rkisp_put_frame() を呼び出すことを忘れないでください。 2番目の例: 他のモジュールの DMA Buffer を使用して、カーネルが収集したカメラデータは、ターゲットバッファに直接入力します。

<!-- en PDF p.27; unit 196 -->

```text
int test_capture_ext_dmabuf()
{
  ctx = rkisp_open_device("/dev/video1", 0);
  if (ctx == NULL)
   return -1;

  for (i = 0, ret = 0; i < buf_count; i++) {
   if (drmGetBuffer(dev.drm_fd, width, height, FORMAT, &buf[i]))
     goto out;
   dmabuf_fd[i] = buf[i].dmabuf_fd;
  }
  rkisp_set_fmt(ctx, width, height, ctx->fcc);
  rkisp_set_buf(ctx, buf_count, dmabuf_fd, buf[0].size);

  if (rkisp_start_capture(ctx))
   goto out;

  buf = rkisp_get_frame(ctx, 0);
  printf("The ext buf fd is: %d\n", buf->fd);
  rkisp_put_frame(ctx, buf);

  rkisp_stop_capture(ctx);

out:
  while (--i >= 0)
   drmPutBuffer(dev.drm_fd, &buf[i]);

  rkisp_close_device(ctx);
}
```

<!-- en PDF p.27; unit 197 -->

上記の例では、rkisp_set_buf()は、DRM DMA Bufferを直接使用するためのカメラに与え、BufferはDRMインターフェイスを介して割り当てられます。 ここでは、主にrkisp_apiインターフェースの使用方法を紹介します。 drmGetBuffer()やdrmPutBuffer()などの機能は、詳細はリストされません。

<!-- en PDF p.27; unit 198 -->

### 5.3セットエリア 露出重量 {#53-set-area-exposure-weight}

<!-- en PDF p.27; unit 199 -->

特別な場合によっては、デフォルトのグローバル露出が最善の効果を得ることができません。 ユーザーは、メーターのキー領域を変更し、この領域の重み値を増やして、エリアの最高の明るさを得ることができます。 もちろん、この時期に他のエリアは暗くなっても構いません。 例えば、次の2つのケース:バックライトの下の顔認識。 HDRがない場合、バックライトは顔の面積を暗くし、有益な認識ではありません。 今回は、顔の領域が検出された後、エリアの体重が顔をクリアにする増加することができます。

<!-- en PDF p.28; unit 200 -->

掃除人が地面に物体を認識する。 今回は、画像の下部部分はアプリケーションに関心があり、オブジェクトの反射の違いにより、上面と下面部の明るさが異なることが多いです。この時点で、画像の下部部分のメーター重量が増加する可能性があります。 例えば、設定の重みインターフェイスを呼び出します。

<!-- en PDF p.28; unit 201 -->

```text
unsigned char weights[] = {
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
  1, 1, 5, 9, 15, 31, 15, 5, 1,
};
rkisp_set_expo_weights(ctx, weights, 81);
```

<!-- en PDF p.28; unit 202 -->

上記の例では、9x9配列を定義し、各要素の値は、画像の81領域に対応する[1,31]です。 値が大きいほど、地域の重量が大きい。

<!-- en PDF p.28; unit 203 -->

### 5.4 librkuvc.soによるUVCカメラに模倣して下さい {#54-simulate-to-an-uvc-camera-by-librkuvcso}

<!-- en PDF p.28; unit 204 -->

Rockchip Linux SDK は、外部/uvc_app にあるソースコードである librkuvc.so ライブラリを統合しています。 カメラ画像を取得した後、librkuvc.soでPCに圧縮・送信できます。 例えば、librkuvc.so を呼び出します。

<!-- en PDF p.28; unit 205 -->

```text
#include "uvc_control.h"
#include "uvc_video.h"

int test_uvc_mmap()
{
  const struct rkisp_api_ctx *ctx;
  const struct rkisp_api_buf *buf;
  uint32_t flags = 0;
  int extra_cnt = 0;

  ctx = rkisp_open_device("/dev/video1", 0);

  if (ctx == NULL)
   return -1;

  if (rkisp_set_fmt(ctx, 640, 480, V4L2_PIX_FMT_NV12))
   return -1;

  if (rkisp_start_capture(ctx))
   return -1;
```

<!-- en PDF p.29; unit 206 -->

```text
  flags = UVC_CONTROL_LOOP_ONCE;
  uvc_control_run(flags);

  do {
   buf = rkisp_get_frame(ctx, 0);
   extra_cnt++;
   uvc_read_camera_buffer(buf->buf, buf->fd, buf->size, &extra_cnt, sizeof(extra_cnt));

   rkisp_put_frame(ctx, buf);
  } while (1);

  uvc_control_join(flags);

  rkisp_stop_capture(ctx);
  rkisp_close_device(ctx);

  return 0;
}
```

<!-- en PDF p.29; unit 207 -->

上記の例では、カメラドライバーがメモリを割り当て、UVCエンコーディングにDMA Bufferが付与されます。

<!-- en PDF p.29; unit 208 -->

```text
# GCC=buildroot/output/rockchip_rk3326_64/host/bin/aarch64-buildroot-linux-gnu-gcc
# SYSROOT=buildroot/output/rockchip_rk3326_64/staging
# ENGINE=external/camera_engine_rkisp
# $GCC --sysroot=$SYSROOT camera_uvc.c \
   -L$ENGINE/build/lib/ -lrkisp -lrkisp_api \
   -L $SYSROOT/usr/lib/ -lrkuvc \
   -I $SYSROOT/usr/include/uvc/ \
   -I./ \
   -o camera_uvc
```

<!-- en PDF p.29; unit 209 -->

camera_uvcを /usr/bin ディレクトリにビルドしてコピーし、開発ボードに以下のように呼び出します。

<!-- en PDF p.29; unit 210 -->

```text
# /usr/bin/uvc_MJPEG.sh
# /usr/bin/camera_uvc
```

<!-- en PDF p.29; unit 211 -->

注意すべき点はいくつかあります。uvc_MJPEG.shは起動後に初期化される必要があります。 640x480, 1280x720, 1920x1080, 2560x1440の解像度をサポートし、 /usr/bin/uvc_MJPEG.sh をアップデートしてご確認ください。 ハードウェア要件:mppエンコーディングは、16に整列するバッファの高さを必要とします。それ以外の場合は、メモリアクセスオーバーランが発生します。

<!-- en PDF p.30; unit 212 -->

## 6. .. RKISP1ドライバの紹介 {#6-rkisp1-driver-introduction}

<!-- en PDF p.30; unit 213 -->

RKISP1のドライバコードは、ドライバ/メディア/プラットフォーム/ロックチップ/isp1ディレクトリにあります。 主に、ハードウェア構成、割込み処理、制御バッファの回転、制御サブデバイス(Mpi dphy やセンサーなど)の電源とオフ機能を実行するための v4l2 / メディアフレームワークに基づいています。 ドライバーの各ファイルの内容を簡単な紹介として紹介します。

<!-- en PDF p.30; unit 214 -->

```text
# tree drivers/media/platform/rockchip/isp1/
drivers/media/platform/rockchip/isp1/
├── capture.c  #Contains the configuration of mp/sp and vb2, frame interrupt processing
├── dev.c   #Include probe, sensor registration, clock, pipeline, iommu
├── isp_params.c #3A Related parameter settings
├── isp_stats.c #3A related statistics
├── regs.c   #register related read and write operations
├── rkisp1.c  #corresponding to rkisp-isp-sd entity, including receiving data from mipi/dvp and crop
function
```

<!-- en PDF p.30; unit 215 -->

Mipi Dphy のコードは drivers/phy/rockchip/phy-rockchip-mipi-rx.c にあります。 また、v4l2 サブデバイスです。 下の図のノードは、センサーからISP出力まで、ユーザーが開発と使用中に遭遇する接続図です。

<!-- en PDF p.31; unit 216 -->

![出典技術図・EN PDF p.31](/docs/rockchip-linux44-camera/assets/en-p031-vector-01.webp)

Userspace アプリケーション

<!-- en PDF p.31; unit 217 -->

MP: 主要な道のビデオ装置SP: 自己パスのビデオ デバイスの記憶インターフェイス記憶インターフェイス

<!-- en PDF p.31; unit 218 -->

MpOutResize SpOutResize の仕様

<!-- en PDF p.31; unit 219 -->

作物の自作のパスの主な道

<!-- en PDF p.31; unit 220 -->

Isp サブデバイス ISP アウト 作物

<!-- en PDF p.31; unit 221 -->

作物でISP

<!-- en PDF p.31; unit 222 -->

DVPセンサーMIPI DPHY

<!-- en PDF p.31; unit 223 -->

MIPIセンサー A MIPIセンサー B

<!-- en PDF p.31; unit 224 -->

上記に示すように、RKISP1には以下のような機能があります。 MIPIまたはDVPインターフェイスに適応できます。 MIPIセンサーに接続するときにMIPI DPHYが必要です。 複数のセンサーを接続できますが、同時に1つだけアクティブにすることができます。 画像をISPに入力した後、MPとSPの2つの出力に分けることができます。 MPとSPを同じ生画像に基づいて処理した後、2つのチャネルを同時に出力することができます。 MPはメインパスを表します。4416x3312までのフル解像度の画像を出力できます。 MPは、yuvや生の画像を出力でき、MPのみが生の画像を出力できます。

<!-- en PDF p.32; unit 225 -->

セルフパスのSPスタンド 1920x1080 解像度まで対応可能 SPは、yuvやrgb画像が出力できますが、生の画像では出力できません。 MPとSPの両方が、それぞれに影響を与えない機能のクロップとリサイズを持っています。 MPとSP出力機能の比較は以下の通りです。

<!-- en PDF p.32; unit 226 -->

| 出力装置 | 最大解像度 | 対応形式 | 作物/サイズ |
| --- | --- | --- | --- |
| SP | 1920x1080 | YUV, RGB | サポート |
| MP | 4416x3312 | YUV, RAW | サポート |

<!-- en PDF p.32; unit 227 -->

RKISP1には、rkisp1入力パラメータ、rkisp1-statisticsなどの他のノードも3Aチューニング用に特別に使われています。 rkisp1_rawpathとrkisp1_dmapathは特殊なケースで使用され、一般的にApp開発中に使用されません。

<!-- en PDF p.32; unit 228 -->

### 6.1 Rkisp1 dtsボード構成 {#61-rkisp1-dts-board-configuration}

<!-- en PDF p.32; unit 229 -->

RK Linux SDK がリリースされると、チップが ISP をサポートしている場合、rkisp1 ノードは rk3288-rkisp1.dtsi の isp ノードや rkisp1_0 および rkisp1_1 の rk3399.dtsi ノードなど、dtsi で定義されています。 各チップのISP情報について、以下の表に示します。

<!-- en PDF p.32; unit 230 -->

| チップ | DTSノード | MIPI の dfi | IOMMU |
| --- | --- | --- | --- |
| RK3399 | rkisp1_0 | mipi_dphy_rx0 | isp0_mmu |
| RK3399 | rkisp1_1 | mipi_dphy_tx1rx1 | isp1_mmu |
| RK3288 | rkisp1の特長 | mipi_phy_rx0かmipi_phy_tx1rx1 | isp_mmu |
| PX30/RK3326 | rkisp1の特長 | mipi_dphy_rx0 | isp_mmu |
| RK1808 | rkisp1の特長 | mipi_dphy_rx | isp_mmu |

<!-- en PDF p.32; unit 231 -->

上記の表から:RK3399はそれぞれ異なるdphyとmmuに対応する2つの点数を持っています RK3288は1点しかありませんが、ハードウェアのdphyは、ボードレベルの構成中にrx0またはtx1rx1を選択することができます。対応するノードを個別に有効化し、リモートエンドポイントリンク関係を確立する必要があります。 カーネルの既存の構成は、arch/arm64/boot/dts/rockchip/rk3326-evb-lp3-v10-linux.dts、センサー、mipi_dphy_rx0、rkisp1、isp_mmuなどを参照し、リモートエンドポイントアソシエイトノードを設定します。 特に、データレーンパラメータセンサーとmipi_dphy_rx0の両方が同じ値で正しく設定する必要があることを注意することが重要です。

<!-- en PDF p.33; unit 232 -->

## 7. . RKCIF ドライバー紹介 {#7-rkcif-driver-introduction}

<!-- en PDF p.33; unit 233 -->

TODO.

## ソースコードの相違点 {#source-code-differences}

メインテキストは言語ソースに従います。 RU/DEはENに従う。 他のソースからの異なるコードのフラグメントは、コメント/レイアウトの違いを含む、以下に保存されます。 これらは、結合された実行スクリプトではなく独立した例です。 ソースパラメータは無声に過渡されませんでした。

CN PDF p.6・13**

```text
static int __ov5695_power_on(struct ov5695 *ov5695)
{
  int ret;
  u32 delay_us;
  struct device *dev = &ov5695->client->dev;

  ret = clk_set_rate(ov5695->xvclk, OV5695_XVCLK_FREQ);

  if (clk_get_rate(ov5695->xvclk) != OV5695_XVCLK_FREQ)
   dev_warn(dev, "xvclk mismatched, modes are based on 24MHz\n");
  ret = clk_prepare_enable(ov5695->xvclk);

  if (!IS_ERR(ov5695->reset_gpio))
   gpiod_set_value_cansleep(ov5695->reset_gpio, 1);

  ret = regulator_bulk_enable(OV5695_NUM_SUPPLIES, ov5695->supplies);

  if (!IS_ERR(ov5695->reset_gpio))
   gpiod_set_value_cansleep(ov5695->reset_gpio, 0);

  if (!IS_ERR(ov5695->pwdn_gpio))
   gpiod_set_value_cansleep(ov5695->pwdn_gpio, 1);

  /* 8192 cycles prior to first SCCB transaction */
  delay_us = ov5695_cal_delay(8192);
  usleep_range(delay_us, delay_us * 2);

  return 0;
}
```

CN PDF p.8・28**

```text
ov5695: ov5695@36 {
  compatible = "ovti,ov5695";
  reg = <0x36>;

  clocks = <&cru SCLK_CIF_OUT>;
  clock-names = "xvclk";

  avdd-supply = <&vcc2v8_dvp>;
  dovdd-supply = <&vcc1v8_dvp>;
  dvdd-supply = <&vdd1v5_dvp>;

  /*reset-gpios = <&gpio2 14 GPIO_ACTIVE_HIGH>;*/
  pwdn-gpios = <&gpio2 14 GPIO_ACTIVE_HIGH>;

  rockchip,camera-module-index = <0>;
  rockchip,camera-module-facing = "back";
  rockchip,camera-module-name = "TongJu";
  rockchip,camera-module-lens-name = "CHT842-MD";

  port {
   ucam_out: endpoint {
     remote-endpoint = <&mipi_in_ucam>;
```

CN PDF p.9・29**

```text
     data-lanes = <1 2>;
   };
  };
};
```

CN PDF p.10・45**

```text
# grep -rn LIBV4L_UTILS -- buildroot/configs/rockchip/camera.config
BR2_PACKAGE_LIBV4L_UTILS=y
```

CN PDF p.11・56**

```text
[root@rk3326_64:/]# media-ctl -p -d /dev/media1
- entity 9: irs16x5c 1-003d (1 pad, 1 link)
     type V4L2 subdev subtype Sensor flags 0
     device node name /dev/v4l-subdev2
   pad0: Source
       [fmt:SBGGR12_1X12/224x1557@10000/300000 field:none]
       -> "rockchip-mipi-dphy-rx":0 [ENABLED,DYNAMIC]

- entity 10: irs16x5c 2-003d (1 pad, 1 link)
      type V4L2 subdev subtype Sensor flags 0
      device node name /dev/v4l-subdev3
   pad0: Source
       [fmt:SBGGR12_1X12/224x1557@10000/300000 field:none]
       -> "rockchip-mipi-dphy-rx":0 [DYNAMIC]
```

CN PDF p.16・103**

```text
# v4l2-ctl -d /dev/video3 --set-ctrl 'exposure=1216,analogue_gain=10'
```

CN PDF p.16・106**

```text
# media-ctl -d /dev/media0 \
  --set-v4l2 '"ov5695 7-0036":0[fmt:SBGGR10_1X10/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":0[fmt:SBGGR10_1X10/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":0[crop:(0,0)/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":2[fmt:SBGGR10_1X10/2592x1944]'
# media-ctl -d /dev/media0 \
  --set-v4l2 '"rkisp1-isp-subdev":2[crop:(0,0)/2592x1944]'
# v4l2-ctl -d /dev/video4 \
  --set-ctrl 'exposure=1216,analogue_gain=10' \
  --set-selection=target=crop,top=0,left=0,width=2592,height=1944 \
  --set-fmt-video=width=2592,height=1944,pixelformat=BG10 \
  --stream-mmap=3 \
  --stream-to=/tmp/mp.raw.out \
  --stream-count=1 \
  --stream-poll
```

CN PDF p.24・182**

```text
int test_capture_mmap_quick()
{
  const struct rkisp_api_ctx *ctx;
  const struct rkisp_api_buf *buf;
  int count = 10;

  ctx = rkisp_open_device("/dev/video1", 0);
  if (ctx == NULL)
   return -1;

  rkisp_set_fmt(ctx, 1920, 1080, ctx->fcc);

  if (rkisp_start_capture(ctx))
   return -1;

  do {
   buf = rkisp_get_frame(ctx, 0);

   /* Deal with the buffer */

   rkisp_put_frame(ctx, buf);
  } while (count--);

  rkisp_stop_capture(ctx);
  rkisp_close_device(ctx);

  return 0;
}
```

CN PDF p.25・191**

```text
int test_capture_ext_dmabuf()
{
  ctx = rkisp_open_device("/dev/video1", 0);
  if (ctx == NULL)
   return -1;

  for (i = 0, ret = 0; i < buf_count; i++) {
   if (drmGetBuffer(dev.drm_fd, width, height, FORMAT, &buf[i]))
     goto out;
   dmabuf_fd[i] = buf[i].dmabuf_fd;
  }
  rkisp_set_fmt(ctx, width, height, ctx->fcc);
  rkisp_set_buf(ctx, buf_count, dmabuf_fd, buf[0].size);

  if (rkisp_start_capture(ctx))
   goto out;

  buf = rkisp_get_frame(ctx, 0);
  printf("The ext buf fd is: %d\n", buf->fd);
  rkisp_put_frame(ctx, buf);

  rkisp_stop_capture(ctx);

out:
  while (--i >= 0)
   drmPutBuffer(dev.drm_fd, &buf[i]);
```

CN PDF p.26・192**

```text
  rkisp_close_device(ctx);
}
```

CN PDF p.26・200**

```text
#include "uvc_control.h"
#include "uvc_video.h"

int test_uvc_mmap()
{
  const struct rkisp_api_ctx *ctx;
  const struct rkisp_api_buf *buf;
```

CN PDF p.27・201**

```text
  uint32_t flags = 0;
  int extra_cnt = 0;

  ctx = rkisp_open_device("/dev/video1", 0);

  if (ctx == NULL)
   return -1;

  if (rkisp_set_fmt(ctx, 640, 480, V4L2_PIX_FMT_NV12))
   return -1;

  if (rkisp_start_capture(ctx))
   return -1;

  flags = UVC_CONTROL_LOOP_ONCE;
  uvc_control_run(flags);

  do {
   buf = rkisp_get_frame(ctx, 0);
   extra_cnt++;
   uvc_read_camera_buffer(buf->buf, buf->fd, buf->size, &extra_cnt, sizeof(extra_cnt));

   rkisp_put_frame(ctx, buf);
  } while (1);

  uvc_control_join(flags);

  rkisp_stop_capture(ctx);
  rkisp_close_device(ctx);

  return 0;
}
```

CN PDF p.28・210**

```text
# tree drivers/media/platform/rockchip/isp1/
drivers/media/platform/rockchip/isp1/
├── capture.c  #包含 mp/sp 的配置及 vb2,帧中断处理
├── dev.c   #包含 probe、Sensor注册、clock、pipeline、iommu
├── isp_params.c #3A 相关参数设置
├── isp_stats.c #3A 相关统计
├── regs.c   #寄存器相关的读写操作
├── rkisp1.c  #对应 rkisp-isp-sd entity，包含从mipi/dvp接收数据及crop功能
```

{% endraw %}
