---
title: 'ArmSoM の可聴周波調整: 口径測定、ループバックおよび Rockit VQE を得て下さい'
description: クリーンなオーディオ出力をキャリブレーションし、スイープをキャプチャし、ADCゲインを設定し、6つの図形、完全なコマンド、AIノイズリダクションJSONでRockit VQE信号を検査します。
excerpt: クリーンなオーディオ出力をキャリブレーションし、スイープをキャプチャし、ADCゲインを設定し、6つの図形、完全なコマンド、AIノイズリダクションJSONでRockit VQE信号を検査します。
translation_key: rockchip-audio-algorithm-effect-tuning
slug: rockchip-audio-algorithm-effect-tuning
lang: ja
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
reference_products:
- P2pro
tags:
- ArmSoM
- Rockchip
- オーディオ
- VQE
- AEC
- ロキット
- RV1106
- RV1103
date: '2026-11-23'
last_modified_at: '2026-12-01'
image: /assets/audio-effect-tuning/figure-01.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

オーディオチューニングは、音響とキャプチャ/プレイバックパスで始まり、アルゴリズムに移動します。 クリップされた入力、不一致のエコー参照または歪んだラウドスピーカーは、ノイズリダクション設定を繰り返し変更することで確実に解決できません。 このガイドは、クリーンな出力校正、スイープ録画、ADCゲイン、VQE構成および診断データを通して製品要件から進みます。

技術的な内容は、付属のRockchipオーディオアルゴリズムエフェクトチューニングガイドV1.0.0(2024-08-12)に従っており、6つの技術的な図、コマンド、構成フィールド、パラメータ例をすべて保持します。 コマンドは、ソースの**RV1106/RV1103 + Rockit**設定を記述します。 他のArmSoMプロジェクトはワークフローを使用できますが、名前、パス、ゲインマッピングを制御することはP2 Proまたは他のボードのデフォルト設定ではありません。 Oscilloscope および録音の結果は新しい ArmSoM のハードウェア測定ではなく源の例です。

## 1. . 製品とチューニングターゲットを定義する {#1-define-the-product-and-tuning-targets}

製品を IPC、会議のピックアップシステム、または別の音声デバイス、必要なマイクとスピーカーの数、および双方向の呼び出しをサポートするかどうかを識別します。 ソースは、一般的に、複数のマイクと会議システムを使用して、IPCを記述しています。これらは、制限はありません。 4つのマイクロホンでは、リニアまたは円形トポロジーを指定します。

| アイテム | ソースガイドとプロジェクトレコード |
| --- | --- |
| ピックアップと再生 | ピックアップ範囲を定義します。例えば3〜10 m、再生ラウドネス。 これは、ボードの能力要求ではなく、要件例です。 |
| マイクロホン | アナログまたはデジタルマイクを識別します。 ソースは、エレクレットアナログマイクと遠距離ピックアップについて議論 |  コンポーネントデータと組み立てられたシステムテストを使用して部品を選択します。 |
| コンポーネントメトリック | ソースは、マイクロフォンSNRを通常≥65 dBとアナログ感度≧32 dBV 5メートルを超えるピックアップを示唆しています。 データシート参照条件をチェック |  組み立てられたシステムSNRテストではありません。 |
| ラウドスピーカー | 記録力および負荷、例えば2 W @ 8 Ω。 |
| 構造と参照 | 記録MICの港の直径、MIC/SPKの位置、間隔および配分。 ハードウェアやソフトウェアの参照キャプチャを特定する |  ソースノートソフトウェアキャプチャは共通です。 |
| サンプルレート | 典型的なソース設定は8 kHzか16 kHzです。 騒音低減と凍結検知には16 kHz以上が必要です。 |

遠距離作業におけるアナログマイクのソースの好みは、すべてのアナログマイクがあらゆるデジタルワンを上回るという証拠ではなく、アプリケーションガイダンスです。 感度、コンポーネントノイズ、フロントエンドゲイン、音響を共に評価。

## 2. . AEC の理解: 端、遠い端および参照の近くで {#2-understand-aec-near-end-far-end-and-reference}

[![図1:音響エコー解除ワークフロー](/assets/audio-effect-tuning/figure-01.webp)](/assets/audio-effect-tuning/figure-01.webp)

※図1:音響エコー解除ワークフロー*

マイクに話しているデバイスは、リモートデバイスにネットワークを介して送信される**Near-end入力**です。 リモート参加者からのスピーチは、ローカルスピーカーによって再生されます。 再生データのソフトウェアやハードウェアキャプチャは、AEC リファレンスとして別の録画チャネルに入ります。 終了したスピーチは、エコーが削除するのを間違えてはいけません。

| シナリオ | デバイスの状態とチェック |
| --- | --- |
| ファーエンドシングルトーク | エンドの周りはサイレントで、遠隔のスピーチを再生し、MICはエコープラスノイズを受け取ります。 別の部屋に、リモート電話/インターコムに自然に話して、そこに戻ってきているスピーチを聞いてください。 パスを有効化した後に、まずこのチェックを行います。 |
| ほぼシングルトーク | 遠隔参加者とローカルスピーカーがサイレントです。 マイクは、エンドのスピーチと環境をキャプチャします |  音声保持と騒音低減をチェック。 |
| ダブルトーク | 参加者全員が話します。 ソースノートは、適応フィルタの発散と弱いエコーキャンセルが可能です。 シングルトークのケースと合わせて有効にしてください。 |

## 3. . カリブレート最大クリーン再生出力 {#3-calibrate-maximum-clean-playback-output}

### 3.1 0 dBFS、1 kHzの正弦波と測定 {#31-measure-with-a-0-dbfs-1-khz-sine-wave}

第一に、大声スピーカーのパワーとインピーダンスを確立し、AO VQE を無効にし、加工されていないテスト信号を再生します。 PAまたはスピーカーターミナル電圧をオシロスコープで測定します。 クラスD出力には数百 kHz のキャリアが含まれている。そのスイッチングピークはオーディオの振幅ではありません。 ソースは、約20 kHzの可聴周波範囲上のキャリアを減らすために、**32 kHz**の周りのカットオフで、各測定ブランチで最初の注文**500Ω + 10 nF** RCローパスを使用します。

[![図2: 差動スピーカー測定とRCブランチ](/assets/audio-effect-tuning/figure-02.jpg)](/assets/audio-effect-tuning/figure-02.jpg)

*図2:差動スピーカー測定とRCブランチ*

RCネットワークは、スピーカー負荷でシリーズの500Ω抵抗ではなく、測定ブランチに設置されています。 ブリッジ出力のP/N端子は駆動可能です。 接続する前に、オシロスコープの接地と差動測定の配置を確認します。駆動端子を接地させることで、短時間で行えます。 出力が低い状態で始まり、ターゲットに増加します。

```sh
rk_mpi_ao_test -i /data/sine1000_16khz_2ch.wav --sound_card_name=hw:0,0 \
  --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2
```

ソースは、ALSAツールを使用してシステムにこの代替手段を提供します。 複数のプレーヤーを同時に使用して下さい1つのプレーバックのパスを、使用します:

```sh
aplay -Dhw:0,0 /data/sine1000_16khz_2ch.wav -r 16000 -c 2 -f S16_LE
```

元の小さなコマンドは、バージョン比較のために保持されます。

```text
tinyplay /data/sine1000_16khz_2ch.wav -r 16000 -c 2 -b 2 -D 0
```

現在の[TinyALSAソース](https://github.com/tinyalsa/tinyalsa/blob/master/utils/tinyplay.c)は、`-b`をビット深さとして定義します。 `-b 2`は一般的な16ビット設定ではありません。 WAV フォーマットはヘッダから来ます。 ローカルヘルプとカードの選択肢をチェックして、次の操作を行ってください。

```sh
tinyplay /data/sine1000_16khz_2ch.wav -D 0 -d 0
```

### 3.2 差動電圧からの電力を計算する {#32-calculate-power-from-differential-voltage}

[![図3:RCフィルタリング後の最大クリーンサイン波](/assets/audio-effect-tuning/figure-03.webp)](/assets/audio-effect-tuning/figure-03.webp)

※ 火力3:RCフィルタリング後最大クリーンサイン波*

黄色と緑色はP/N端子の波形です。ピンクはオシロスコープで計算された違いです。 ソースは、**9.8 Vピークツーピーク**を**8Ω**に使用して、**1.5 W**の設計目標を確認してください。 正弦波のため:

```text
Vrms = Vpp / (2 × sqrt(2))
P = Vrms² / R = Vpp² / (8 × R)
P = 9.8² / (8 × 8) ≈ 1.50 W
```

`V²/R`に直接ピークからピーク電圧を差し込みません。 この計算は、任意のプログラムのオーディオまたは完全な熱/信頼性テストのための平均的な電力ではなく、示された正弦波と負荷を記述します。

## 4. . 再生/録画およびコーデックゲインをスワイプ {#4-sweep-playbackrecording-and-codec-gain}

### 4.1 RV1106/RV1103のデジタル ループバックの構成 {#41-configure-rv1106rv1103-digital-loopback}

これらは、SoCの内部のデジタルループバックを有効にします。 ファームウェアがコントロールを露出し、ツールを使用することを確認します。 `Mode2`は他のプラットフォームに適用しない。 ソースは、パスの詳細は `Rockchip_Developer_Guide_Linux_RV1106_ACodec_CN.pdf` を参照します。

```sh
rk_mpi_amix_test --control "I2STDM Digital Loopback Mode" --value "Mode2"
```

```sh
tinymix set "I2STDM Digital Loopback Mode" "Mode2"
```

`tinymix` 構文をインストールしたバージョンにマッチします。 処理が無効にされたら、スイープを使用して、すべての波形をフルスケールに強制するのではなく、最大のクリーンな記録振幅のためのハードウェアADC / DACゲインを調整します。

### 4.2 処理されていない録画を保存 {#42-save-the-unprocessed-recording}

ソースは、デフォルトのRockit例の出力`/tmp/cap_out.pcm`の** 1 MB**制限をメモします。 録画が長い場合は、キャプチャを起動するために使用される環境でダンプパスを設定し、VQEなしでキャプチャを開始します。 必要なセグメントを取得した後、利用可能な`/tmp`スペースを確認し、停止します。

```sh
export rt_debug_cap_file=/tmp/dbg_capin.pcm
rk_mpi_ai_test --sound_card_name=hw:0,0 --device_rate 16000 --device_ch 2 \
  --out_rate 16000 --out_ch 2 --output /tmp
```

別のターミナルでは、AO VQE と 0 dBFS の掃引をまだ無効にして下さい:

```sh
rk_mpi_ao_test -i /data/sweep_16k_20_8000_16b_2ch.wav --sound_card_name=hw:0,0 \
  --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2
```

[![図4:時間と周波数ドメインの自己再生のスイープ](/assets/audio-effect-tuning/figure-04.png)](/assets/audio-effect-tuning/figure-04.png)

*図4:時間と周波数ドメインのセルフプレイバックスイープ*

レコードの例は**2ch**:左はMICキャプチャであり、右はデジタルループバックです。 この設定では、参照PCMは再生用に送信されたPCMと一致します。 この順序は、例に所属し、他の画像で再びマッピングを検証します。

[![図5:スイープ録画でクリップする](/assets/audio-effect-tuning/figure-05.webp)](/assets/audio-effect-tuning/figure-05.webp)

*図5:スイープ録画でクリップ*

[![図6:拡大されたクリップされた波形](/assets/audio-effect-tuning/figure-06.webp)](/assets/audio-effect-tuning/figure-06.webp)

*図6:拡大されたクリッピング波形*

後処理が復元できないため、廃棄した情報をクリッピングします。 まず、クリーンな再生を確認し、ソースに記載されているようにCodecのフロントエンドアナログゲインを減らし、測定を繰り返します。

### 4.3 ADC ALCの利益:読まれ、調節し、そして繰り返して下さい {#43-adc-alc-gain-read-adjust-and-repeat}

```sh
rk_mpi_amix_test --control "ADC ALC Left Volume"
```

ソース出力例:

```text
cmd parse result:
sound control id     : 0
control name         : ADC ALC Left Volume
control value        : (null)
list controls        : 0
list contents        : 0
Get current control value: 22
List the control values:
22 (range 0->31)
```

ソースのRV1106 ACodecマッピングでは、**22 → +24 dB**、**1.5 dB**ステップ。 **14 → +12 dB** に削減すると、**12 dB** でゲインが下がり、その例で切り抜きます。 値14は、普遍的なハードウェア勧告ではなく、校正結果です。

```sh
rk_mpi_amix_test --control "ADC ALC Left Volume" --value "14"
```

```text
cmd parse result:
sound control id     : 0
control name         : ADC ALC Left Volume
control value        : 14
list controls        : 0
list contents        : 0
```

## 5. .. VQEライブラリ、JSON、AIノイズモデルをチェック {#5-check-vqe-libraries-json-and-the-ai-noise-model}

クリーンな入力を得られると、処理を統合します。 ソースSDKは、これらのデフォルトパスを使用します。ファイルの存在だけでは、マッチングバージョン、ABIまたは設定が証明されていません。

```text
/oem/usr/lib/librkaudio_vqe.so
/oem/usr/lib/librkaudio_common.so
/oem/usr/share/vqefiles/config_aivqe.json
```

実際のモデルファイルは、AIノイズ低減のために`config_aivqe.json`で`ainr.model_path`にマッチしなければなりません。 以下は、ソースの`ainr`オブジェクトのすべてのフィールドと値を保持し、外部の括弧で有効なJSON例を形成します。 設定ファイル全体に置換するものではありません。

```json
{
  "ainr": {
    "status": "enable",
    "mode": 1,
    "datrs_optm": 2,
    "pregain": "float:8.00",
    "mini_gain": "float:0.006",
    "alpha1": "float:0.6",
    "alpha2": "float:0.8",
    "preserve1": "float:1.05",
    "preserve2": "float:5.0",
    "preserve3": "float:0.6",
    "preserve4": "float:0.95",
    "sfs_enable": 1,
    "Sup_Freq1": 6000,
    "Sup_Freq2": -3588,
    "Sup_Energy1": "float:100000.0",
    "Sup_Energy2": "float:100000.0",
    "eq_enable": 1,
    "speech_eq": 1,
    "eq_frqs_hz": "0 800 1500 4000 4100 4200 8000 -1 -1 -1 -1",
    "eq_gains": "1.0 1.0 1.0 1.0 0.36 0.1786 0.1786 0 0 0 0",
    "model_path": "/oem/usr/share/vqefiles/rkaudio_model_ainr.rknn"
  }
}
```

`Sup_Freq2: -3588`、`float:` 文字列、EQ 配列は供給されるように保持されます。 フィールド名から有効範囲を渡すか、サイレントに値を変更しないでください。 実際のモデルパスは:

```text
/oem/usr/share/vqefiles/rkaudio_model_ainr.rknn
```

## 6. .. ダンプ信号とランタイムパラメータ {#6-dump-signals-and-runtime-parameters}

アプリケーションを起動する前に変数を設定します。 Rockit/libraryバージョンでサポートされているものを選択します。 従来のパス変数と、新しい自動ネーミングは有効化されません。 もともと`//`の後に説明が進み、シェルは追加の引数としてそれらを扱いません。

### 6.1 レガシー・ロイト・ダンプ・パス {#61-legacy-rockit-dump-paths}

```sh
export rt_debug_cap_file=/tmp/dbg_capin.pcm
export rt_debug_skv_out_file=/tmp/dbg_skvout.pcm
export rt_debug_skv_ao_out_file=/tmp/dbg_ao_skvout.pcm
export rt_debug_playback_file=/tmp/dbg_playback_out.pcm
```

| 変数 | 輸出信号 |
| --- | --- |
| `rt_debug_cap_file` | 処理前のキャプチャ。 |
| `rt_debug_skv_out_file` | AI VQE の後の捕獲。 |
| `rt_debug_skv_ao_out_file` | AO VQE の後のデータ。 |
| `rt_debug_playback_file` | AO処理の後にデータが、ソース設定でデジタルループバックにマッチする見込みです。 |

### 6.2 パラメーターログと新しいダンプ {#62-parameter-logs-and-newer-dumps}

```sh
export rt_dump_skv_param=true
export RKAUDIO_SKV_DUMP_CONF=true
export rt_dump_skv_inout=true
export rt_dump_skv_ao_inout=true
```

ソースリスト `rt_dump_skv_param` 一般的なRockit AI VQE パラメーターのロギングと `RKAUDIO_SKV_DUMP_CONF` 新規アルゴリズムライブラリの 新しい Rockit の使用 `rt_dump_skv_inout` とりあえず `rt_dump_skv_ao_inout` AIとAOの入力/出力ダンプを `/tmp` , これらの例のファイル名:

```text
/tmp/dbg-skv-in-2ch-16000.pcm
/tmp/dbg-skv-out-1ch-16000.pcm
/tmp/dbg-skv-ao-in-2ch-16000.pcm
/tmp/dbg-skv-ao-out-1ch-16000.pcm
```

## 7. . AI VQEを有効にし、AOの再生を確認してください {#7-enable-ai-vqe-and-check-ao-playback}

ここでは、オーディオ入力とAOは音声出力を意味します**。 「AI VQE」はニューラルネットワークのノイズ低減を自動的に意味しません。 たとえば、`--out_ch 1` 以降、2 つのチャネルを出力します。

```sh
rk_mpi_ai_test --sound_card_name=hw:0,0 --device_rate 16000 --device_ch 2 \
  --out_rate 16000 --out_ch 1 --output /tmp --vqe_enable 1 \
  --vqe_cfg /oem/usr/share/vqefiles/config_aivqe.json
```

同時に、再生側の準備済みリモートスピーチを再生します。 以下のいずれかを選択します。最初の葉 AO VQE 無効; 第二は、再生構成を有効にします。

```sh
rk_mpi_ao_test -i /userdata/remote_voice.wav --sound_card_name=hw:0,0 \
  --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2
```

```sh
rk_mpi_ao_test -i /userdata/remote_voice.wav --sound_card_name=hw:0,0 \
  --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2 \
  --vqe_cfg /oem/usr/share/vqefiles/config_aovqe.json --vqe_enable=1
```

パラメータログを、AI/AO処理前後にPCMと一緒に保存します。 実際のサンプルレート、チャンネル数、サンプル形式で、Audacityにインポートします。 PCMにはWAVヘッダーがないため、誤ったインポート設定は速度を歪めるか、チャンネルの解釈を解除できます。 マークの問題タイムスタンプと参照、生のMICと残りのエコーのための処理された出力を比較し、終了したスピーチとダブルトークの抑制を損傷しました。

## 8. . ArmSoMプロジェクトで再現性をチューニングする {#8-make-tuning-reproducible-in-an-armsom-project}

P2 Pro に基づく音声プロジェクトは、シーケンスアコースティックス/ハードウェア → 生のキャプチャ/プレイバック → 参照 → 処理に従うことができます。 キャプチャフレームワークを選択する前に、製品インターフェイスとBSPを確認してください。 RV1106/RV1103 `ADC ALC` マッピングと Rockit パスは、ボード固有の設定を置き換えません。 オーディオ、モデル、ライブラリは、このPDFに埋め込まれていないので、マッチングSDKリソースを入手してください。

繰り返して、ハードウェア/画像のバージョン、スピーカー、マイク、ゲイン、JSON、モデルバージョン、環境変数、生ファイル、故障タイムスタンプごとに1つのパラメータグループを変更します。 シングルトーク、エンドシングルトーク、ダブルトークのほぼオンデマンドをリテストします。 可聴エコー無しで1つの呼び出しは、完全な受諾テストではありません。 音響受入チェックのために、下記のマイクロホンアレイガイドで続けてください。

- [マイクロホンアレイ試験と受入](/ja/articles/rockchip-microphone-array-test/)
- [RockchipRV ACodecガイド](/ja/articles/024-rockchip-rv-acodec/)
- [VQEモジュール、インターフェース、パラメータ](/ja/articles/178-rockchip-audio-vqe/)
- [Rockitのランタイムおよびマルチメディア インターフェイス](/ja/articles/194-rockchip-rockit-runtime/)
- [P2 音声とネットワークの音声](/ja/articles/p2pro-voice-audio-applications/)
- [P2 Pro — ArmSoM](https://www.armsom.org/product-page/p2pro)
- [P2 Pro — Docs](https://docs.armsom.org/armsom-p2pro)
