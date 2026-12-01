---
title: RockchipUSB 2.0準拠:機能的、電気的、相互運用性試験
description: 'RockchipUSB 2.0 準拠: 機能的、電気的、相互運用性テスト — V1.0.0'
excerpt: RockchipUSB 2.0準拠:機能的、電気的、相互運用性試験
translation_key: 161-rockchip-usb2-compliance-test
slug: 161-rockchip-usb2-compliance-test
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: peripherals
products: []
tags:
- ArmSoM
- Rockchip
- USB
- コンプライアンス
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipUSB 2.0準拠:機能的、電気的、相互運用性試験

中国のソースRK-CS-YF-129 V1.0.0に基づくArmSoMプラットフォームリファレンス(2020年技術文)。 ソースは、Rockchip(29/30/31/32/33/PX/RV ファミリーとMCU)とカーネルを全てカバーしますが、特定のArmSoMボード、USBトポロジー、BSPおよびラボの要件は、別々の検証が必要です。 ハードウェアテストや認証は行いません。 英語版PDFや独立した技術図は提供されていません。ページ分割表は編集可能です。 認定手順、ツール要件、ベンダーリストは、現在のポリシーを検証しない、歴史上のソースステートメントです。

ソースの曖昧性:ホストFSは、フルスピードで低速およびホストLSとペアリングされます。 名前と要件は競合します。 デバイス間接型ギャップエントリは、EL_22 と言います。 書面で保存される; テストの前に適当な指定に対して確認して下さい。

[ArmSoM Docs](https://docs.armsom.org/)

## 1. . USB 2.0 機能テスト {#1-usb-20-functional-testing}

機能テストでは、製品が必要な機能を実装しているかどうかを確認します。 USB-IF は、USB20CV (USB 2.0 コマンド 検証) を、デバイスフレームワーク(Chapter 9)、ハブデバイスクラス(Chapter 11)、HID クラス、OTG 仕様に対する高速デバイスを評価するためのものです。 量産・映像クラス試験の仕様もカバー。 ソースは、すべてのUSB周辺機器とハブを要求し、認証用のデバイスフレームワークテストを渡す必要があります。

USB20CVはWindowsだけを支えます。 ソースは、Windows 7以降とEHCIをサポートするホストが必要です。 ダウンロード:

- [USB20CV 32ビットWindows](https://usb.org/document-library/usb20cv-x32-bit)
- [USB20CV 64ビットWindows](https://usb.org/document-library/usb20cv-x64-bit)

## 2. . USB 2.0電気テスト {#2-usb-20-electrical-testing}

主に電気テストは信号を点検します。 USB 2.0 の電気テスト仕様は製品テスト基準 [2][3] を定義します。 ソースは、USB-IF 認証のための電気テストを渡すためにすべての USB 製品が必要です。 高周波・フルスピード・低速信号をカバーする必要があります。

- 低速/フル速度: USB-IF のフル・低速電気および相互運用性の承諾テストプロシージャ。
- 高速: USB 2.0 電気承諾テスト指定。

ソースは、Keysight、Rohde、Schwarz、Tektronix、Teledyne LeCroyをUSB-IF認識オシロスコープベンダーとしてリストします。 仕様に応じて表1のテストをお勧めします。

表1:主要なUSB 2.0電気テスト。

| 試験項目 | 条件 |
| --- | --- |
| 装置HS信号の品質試験 | 参照[2] EL_2 EL_4 EL_5のデータ目およびマスクテストEL_6装置は時間EL_6装置落下時間EL_7装置非Monotonicエッジ テストを上げます |
| 装置HSのパケット変数 | 参照[2] EL_21の同期分野の長さテストEL_25 EOPの長さテストEL_22は秒間インターパックのギャップを測定し、第2のパケットEL_22の測定のインターパックのギャップを第一次および第2のパケットの間で測定します |
| 装置HS装置CHIRのタイミング | 参照[2] EL_28測定装置CHIRP-Kの潜在能力EL_29の測定装置CHIRP-Kの持続期間EL_31の高速終了は有効およびD+の切断の時間を満たします |
| 装置HSの中断/再開/調整のタイミング | 参照[2] EL_38 EL_39の中断のタイミング応答EL_40の再開のタイミング応答EL_27装置CHIRPはハイスピードEL_28装置からのリセットに応答します |
| 装置HSテストJ/K、SE0_NAK | 参照[2] EL_8 JテストEL_8 KテストEL_9 SE0_NAKテスト |
| 装置HSの受信機の感受性 | 参照[2] EL_18の受信機の感受性テスト-最低 SYNC 分野 EL_17 の受信機の感受性テスト EL_16 の受信機の感受性テスト@ Squelch |
| ホストHS信号の品質 | 参照[2] EL_6の上昇の時間EL_6の落下時間EL_3データ目のマスク テストEL_7非Monotonicエッジ テスト |
| ホストHSのパケット変数 | 参照[2] EL_21の同期分野の長さテストEL_25 EOPの長さテストEL_23の第1のパケット間の相互パックのギャップをテストして下さいテストEL_22の第2および第3のパケット間の相互パックのギャップをテストして下さいテストEL_55 SOF EOPの幅テストZ |
| ホストHSの切断は検出します | 参照[2] EL_37の接続解除は525mVの境界線でテストを検出します EL_36の接続解除は625mVの境界でテストを検出します |
| ホストHS CHIRPタイミング | 参照[2] EL_33 CHIRPタイミング応答EL_34 CHIRP Kの幅EL_34 CHIRP Jの幅EL_35 SOFタイミング応答 |
| ホストHSの中断/再開のタイミング | 参照[2] EL_39はタイミングの応答EL_41 Resumeのタイミングの応答を中断します |
| ホストHSテストJ/K、SE0_NAK | 参照[2] EL_8 JテストEL_8 KテストEL_9 SE0_NAKテスト |
| ホストLS/FSの侵入の流れテスト | 参考[3] B.4 侵入電流試験 |
| ホストFS信号品質テスト | 参考[3] B.3.3.1 低速下流信号品質試験 |
| ホストLS信号品質テスト | 参考[3] B.3.3.2 フルスピード下流信号品質試験 |

表1は主に高速信号の品質をテストします。 ソースは、WindowsベースのHSETT(高速電気テストツール)と次のダウンロードリンクを提供します。そのマニュアルは、EHCIおよびxHCI用のHSETドキュメンテーションバージョン0.41です。

- [EHSETT 32ビット](https://usb.org/document-library/usbhset-ehci-32-bit)
- [EHSETT 64ビット](https://usb.org/document-library/usbhset-ehci-64-bit)
- [XHSETT 32ビット](https://usb.org/document-library/xhsett-x32)
- [XHSETT 64ビット](https://usb.org/document-library/xhsett-x64)
- [HCI および xHCI の HSET ドキュメンテーション バージョン 0.41](https://usb.org/document-library/hset-documentation-version-041-ehci-and-xhci)

デバイス/ホストHS信号品質テストでは、テスト中のデバイスがテストパケットモードに入り、正しい信号を生成する必要があります。 Rockchipコントローラーは、これらの制限の対象として、テストコマンドやHSETTを使用します。

- USB 2.0 装置:テスト コマンドか用具はテスト パケット モードを書き入れることができます。
- USB 2.0 ホスト: テストコマンドのみのテストパケットモードを入力することができます。

コマンドは、Rockchip_Developer_Guide_USB_SQ_Test_CN で「USB 2.0 のテストコマンドとテストツール」を参照してください。

## 3. . USB 2.0の相互運用性のテスト {#3-usb-20-interoperability-testing}

相互運用性テストでは、さまざまなオペレーティングシステムとハードウェアコントローラーとの互換性が確認されます。 「Gold Tree」デバイスは、EHCIホストの実行例として異なるホストとの相互作用をテストできます。 ソースは、USB-IFがその時にUSB 2.0の相互運用性テストを行なっていないと言いますので、それを詳しくしません。 方法のためのPeripherals、ハブおよびホスト版のためのxHCI相互運用性テストプロシージャを見て下さい。

- [xHCI 相互運用性試験手順](https://usb.org/document-library/xhci-interoperability-test-procedures-peripherals-hubs-and-hosts-version)

## 4. . USB 2.0認証 {#4-usb-20-certification}

USB 2.0認証はUSB-IFテストを通過し、USBロゴを使用する許可を得ることを意味します。 ソースは、USB-IF 主催のコンプライアンスワークショップまたは USB-IF 認定独立したラボ(https://www.usb.org/labs). TESTING ID (TID) を継承し、デバイス情報を USB-IF ウェブサイトに見つけ、ロゴの使用のために修飾できるようにするという2つのテストルートをリストします。

ソースはこの一般的なプロセスを記述します。

1. USB-IF会員に申し込むと、ベンダーID(VID)を取得できます。
2. USB のコンプライアンス テストチェックリストを用意します。
3. 製品を認定された独立した研究所に提出してください。
4. 渡る報告書および証明書を得て下さい。
5. 対応するUSBロゴを使用してください。

ソースは、VID 0x2207 で USB-IF 会員として Rockchip を識別します。また、SDK のデフォルトも取得します。 このVIDは開発/デバッグのためだけであり、製品認証の開発者にライセンス供与できません。 開発者は、会員が独自のベンダーIDを取得するために独立して申請する必要があります。 これは、現在のUSB-IFライセンス条件の代替ではありません2020ソース手順です。

## 5. .. リファレンス {#5-references}

1. [USB 2.0 試験情報](https://usb.org/usb2)

2. [USB 2.0電気コンプライアンステスト仕様](https://usb.org/document-library/usb-20-electrical-compliance-test-specification-version-107)

3. [USB-IF 完全低速電気・相互運用性コンプライアンス試験手順](https://usb.org/document-library/usb-if-full-and-low-speed-electrical-and-interoperability-compliance-test)

4. [HCI および xHCI の HSET ドキュメンテーション バージョン 0.41](https://usb.org/document-library/hset-documentation-version-041-ehci-and-xhci)

5. `Rockchip_Developer_Guide_USB_SQ_Test_CN`

{% endraw %}
