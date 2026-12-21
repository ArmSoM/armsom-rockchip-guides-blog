---
title: RK3506産業インターフェイス:RMII、FlexBus、DSMCおよび制御
description: RK3506産業インターフェイス:RMII、FlexBus、DSMCおよび制御。 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
excerpt: 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
translation_key: rk3506-industrial-bus-hardware-design
slug: rk3506-industrial-bus-hardware-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- CM1
- Forge1
tags:
- RK3506
- ハードウェア設計
- ArmSoM
image: /assets/localized/figures/en/bdd931e32247192fbac6.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3506産業インターフェイス:RMII、FlexBus、DSMCおよび制御

RK3506ハードウェア設計ガイドV1.0(2024-09)に基づく、G2とB/Jをカバー。 パッケージ、メモリ、レール、ピンをバリアントで確認し、ボードのドキュメントに対するCM1/Forge1インターフェイスを検証します。 このページの翻訳は、エンジニアリングのトピックの記事です。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。 実際のSDK/BSP、カーネル、ファームウェアの検証

RK3506ハードウェア設計Guide_V1.0_20240904_CN.pdf**・§2.3.8–2.3.17;§3.3.5–3.3.7

## 2つのMACは2つの終了するイーサネット ポートではないです {#two-macs-are-not-two-finished-ethernet-ports}

RK3506 は 2 つの 10/100Mbps EMACs を統合します。 VCCIO3、RMII1 に VCCIO4 に RMII0 を EMACs に 統合します。 PHY、磁気、RJ45のリセットおよび保護は板設計からまだ来ます。 50MHz 参照の 1 つのドライバーを定義します。: PHY ドライブ時に、SoC で 22Ω を置きます。 MDIOを1.5～1.8kΩで対応するIO供給に引きます。 PHYの25MHzクリスタルと50MHz RMIIクロックは異なる信号です。 PHY を変更する場合、トランスセンターのタップ、ストラップ、タブアップ/タブダウンコネクターのピンオーダーを確認します。

## 並列バスの方向およびパッキングを点検して下さい {#check-parallel-bus-direction-and-packing}

FlexBus0 データは双方向ですが、クロックは出力のみです。FlexBus1 データは入力/出力クロックのみで入力できます。 転送は2/4/8/16bitのパッキングを使用します:3bitデータは4bit貯蔵を使用し、5/6/7bitは8bitを使用します。 少数のピンを配線しても任意の幅モードは作成しません。 文書化した最大値は100MHzです。ADC/DACの併用は28ピンのデータに制限されます。 DSMC ルーティングは、選択したトポロジーに従います。1対2の T ブランチの不一致 <10mil、CLK P/N は、できれば <5mil、CLK-to-CS/DQS と DATA-to-DQS は、<100mil、パス <5in を優先します。

## 検証中のキャリアを含める {#include-the-carrier-in-validation}

RMIIの参照は50Ω±10%、クロック/データ不一致<100milおよび長さ<4in;FlexBusは50Ω±10%、<100milおよび<5inを使用します。 UART、SPI、I2C、PWM、タッチ、CAN のコントローラー信号がフィールドバスに直接接続できないように、個別にマッシング、レベル、外部デバイスを確認します。 モジュールの露出機能から CM1 キャリアを起動し、実際のインターフェースを使用して Forge1 を評価します。 別々にバスをテストし、同時表示更新、ネットワークおよび分野交通を。 成功するトランザクションを受け入れるのではなく、エラーと回復を記録します。

## DSMCマスターインターフェイス接続チェックリスト {#dsmc-master-interface-connection-checklist}

| 信号 | 接続と使用 |
| --- | --- |
| DSMC_DQS1 | 16ビットのみ; SoCで推奨22Ω |
| DSMC_D[15:8] | 16ビットのみ; 直接、シリーズ抵抗フットプリントを予約 |
| DSMC_DQS0 | 8/16-bit; SoCで22Ωを推奨 |
| DSMC_D[7:0] | ダイレクト; リザーブシリーズ抵抗フットプリント |
| DSMC_CLKN | 差動モードのみ; SoCで22Ω、10pFをデバイスで接地させる |
| DSMC_CLKP | 単一エンドモードを支えて下さい;装置で地上に SoC の 10pF の 22Ω |
| DSMC_CSN0–3 | 最大4つのチップが選択します。 直接、デバイスで地面に10pFを予約 |
| DSMC_RDYN / DSMC_RESETN | 直接;装置の条件に従って使用して下さい |
| DSMC_INT0/1 | ハードウェア割込み;直接 |
| DSMC_INT2/3 | ソフトウェア割込み、遅く; 直接 |

ソース: §2.3.8、テーブル2-35、PDF82–84。 マスターは、Xccela/Hyperbus PSRAMまたはFPGAの150MHzクロックまでx8 / x16 DDRをサポートしています。 スレーブは、100MHz までの x8 DDR をサポートしました。 DQS0、D[7:0]、CLKP、CSN0、RDYN と INT を HOST の要件に従って接続します。 これらの抵抗値/コンデンサ値は、デバイスとタイミングの検証を必要とする参照回路推奨事項です。 毎回、最大クロックは保証された動作周波数ではありません。

## 超高速バスと複数軸境界 {#low-speed-buses-and-multiplexing-boundaries}

| インターフェース | ソース制約 |
| --- | --- |
| UART0–5 | UART0はデバッグのためにPMUIOを使用します;UART1–4はRM_IOを使用します;UART5はM0/VCCIO4かM1/VCCIO1を選びます。 UART3/4/5は対応するフロー制御の多重化を提供します。 64バイトのTX/RX FIFO、5〜8ビットデータ。 |
| SPI0/1 | マスター/スレーブ、フル/ハーフの複式アパート、4/8/16ビット、PMUIO/VCCIO1のRM_IO;時計の源、データ/破片選択の直接22Ω。 |
| SPI2APB | スレーブ専用、半二重、8/16ビット、VCCIO3、独自のプロトコル。一般的なSPIマスターではありません。 |
| I2C0–2 | マスター、7/10ビットアドレス、1Mbit/sまでのアドレス、RM_IOは、バス負荷のために大きさで分類される2.2kΩのプルアップを推薦しました。 テーブル2-42オムツn = 2; 賛美とテーブル2-43リスト0 / 1/2。 |
| CAN0/1 | RM_IOによる標準/拡張フレームのCAN 2.0B;CANn_TX、RX直接トランシーバーに要求される外的な4.7kΩのプルアップ。 |

出典:PDF85–90。 ピンミュー、I/O-ドメイン電圧とソフトウェアDTSを一緒にチェックします。 1つの物理的なピンは、すべての代替機能を提供することができません。 リストされたUART料金は115.2kbps、460.8kbps、921.6kbps、1.5Mbps、3Mbpsおよび4Mbpsを含んでいます;時計およびピア装置に従って選ぶ。 DTS で非電力のアナログ PHY 機能を無効にすることで、ソフトウェアが非電力ブロックを有効にしません。

## ソース図とレビューページ {#source-figures-and-review-pages}

中国語のみのオリジナルは、このバッチでご利用いただけます。 同じソースイメージを4言語で使用し、図文を保持する。画像ラベルは翻訳されていない。 編集可能。 ページの数字は、物理的なPDFページです。

[![RK3506の産業インターフェイス:RMII、FlexBus、DSMCおよび制御・PDF 76](/assets/localized/figures/en/bdd931e32247192fbac6.webp)](/assets/localized/figures/en/bdd931e32247192fbac6.webp)

PDF 74 データシート

[![RK3506の産業インターフェイス:RMII、FlexBus、DSMCおよび制御・PDF 79](/assets/localized/figures/en/beca1c7834ff107db949.webp)](/assets/localized/figures/en/beca1c7834ff107db949.webp)

PDF 74 データシート

[![RK3506の産業インターフェイス:RMII、FlexBus、DSMCおよび制御・PDF 83](/assets/localized/figures/en/3a8c0cb96885ca50ed42.webp)](/assets/localized/figures/en/3a8c0cb96885ca50ed42.webp)

PDF 83 のコンバーターをダウンロード

[![RK3506の産業インターフェイス:RMII、FlexBus、DSMCおよび制御・PDF 124](/assets/localized/figures/en/4c5cffd2ec27092dba49.webp)](/assets/localized/figures/en/4c5cffd2ec27092dba49.webp)

PDF 124 データシート

[![RK3506の産業インターフェイス:RMII、FlexBus、DSMCおよび制御・PDF 125](/assets/localized/figures/en/f12abe87974153c17366.webp)](/assets/localized/figures/en/f12abe87974153c17366.webp)

PDF 135 データシート

## ArmSoM製品とドキュメント {#armsom-products-and-documentation}

- [ArmSoM CM1](https://www.armsom.org/product-page/cm1)・[CM1 Docs](https://docs.armsom.org/armsom-cm1)
- [ArmSoM Forge1](https://www.armsom.org/armsom-forge1)・[Forge1 Docs](https://docs.armsom.org/armsom-forge1)

## 続きを読みます {#continue-reading}

- [シリーズ内容](/ja/articles/rk3506-hardware-design-series/)
- [RK3506 最小システム:クロック、リセット、回復](/ja/articles/rk3506-clock-boot-reset-design/)
- [RK3506 パワードメイン: G2, B/J およびキャリア境界](/ja/articles/rk3506-power-domains-design/)
- [RK3506 DDR、eMMCおよびFSPI:回路とルーティング](/ja/articles/rk3506-ddr-storage-hardware-design/)
- [RK3506 ディスプレイ, USB, RM_IO 割賦](/ja/articles/rk3506-display-usb-io-design/)
- [RK3506 音声設計:SAI、PDM、ASRC、DSM](/ja/articles/rk3506-audio-hardware-design/)
- [RK3506 熱、ESDおよび生産レビュー](/ja/articles/rk3506-thermal-esd-production-design/)
