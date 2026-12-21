---
title: 'Rockchip RT-Thread Ymodem: プロトコル、ファイル転送、互換性'
description: 'Rockchip RT スレッド Ymodem: プロトコル、ファイル転送と互換性 — V1.0.0'
excerpt: 'Rockchip RT-Thread Ymodem: プロトコル、ファイル転送、互換性'
translation_key: 139-rockchip-rtthread-ymodem
slug: 139-rockchip-rtthread-ymodem
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- RTスレッド
- ヤモデム
- UART
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip RT-Thread Ymodem: プロトコル、ファイル転送、互換性

中国RK-KF-YF-076 V1.0.0、ページ6〜9の完全な技術的なテキスト。 ソースは、一般的に製品/バージョンをマークし、特定のArmSoMボード、SoCまたはBSPを検証しません。 これは、LinuxカーネルガイドではなくRT-Threadプラットフォームリファレンスです。 実際のRTスレッドソース、UART、電圧レベル、DFSおよびファームウェア構成を確認します。 ラベルが英語であっても、英語PDFが4言語すべてで中国語PDF4文字を使用しました。 パフォーマンスと互換性は、ArmSoMハードウェアテストではなく、歴史あるソースレポートです。

> 編集資格: File_sizeの半径についてのソースクレーム、CRCのエラーと無害な追跡0x1Aが保持され、すべてのYmodemの実装に一般化されていません。 バイナリファームウェアは特に、実装を確認し、転送前後のファイル長/sumcheckを比較します。 パッドを入れることは自動的に無害ではありません。 互換性と上流状態は、ソース期間のみを参照してください。

[ArmSoM Docs](https://docs.armsom.org/)・[RT-Thread](https://github.com/RT-Thread/rt-thread)

## 1. . 運営原則 {#1-operating-principles}

Ymodem はシリアルポートを上回るファイルを転送し、Xmodem から進化しました。 通常のデータブロックには128または1024バイトが含まれており、133または1029バイトのパケットを生成します。 ソースは、失敗したチェックでCRC16チェックと終了を記述します。 チャック・フォルスベルクは、Ymodem を設計する際に、オプションのパケットサイズ、チェックサムメソッド、エラーリトランスレーションを検討しました。ソースは、これらの非制限オプションに多くのバリアントを属性します。 ソフトウェアの実装は互換性がない可能性があります。 RT-Thread は、主に SecureCRT との互換性をターゲットとしています。 送金者/受取人交換には、ハンドシェイク、転送、終了の3つのフェーズがあります。

![Ymodemの送信者/受信機の交換](/docs/rockchip-rtthread-ymodem/assets/cn-p006-figure-01.webp)

Ymodemの送信者/受信機の交換

### 1.1 ハンドシェイク {#11-handshake}

受信機は、定期的にC(0x43)を1秒ごとに送信します。送信者は`SOH|0x00|0xFF|File_name 00 File_size NULL|CRC16|`に応答します。SOH(0x01)は128バイトのブロックを識別します。STX(0x02)を1024バイトのブロックに使用してください。0x00はパケットシーケンス番号であり、その補完値が0xFFです。 File_nameは受信したファイルになります。File_sizeは、受信者によって割り当てられたストレージエリアを決定します。 ソースは、File_size は通常、六角形の ASCII のバイト数であるが、SecureCRT は非相続 ASCII を使用する。最後の 2 バイトには CRC16 が含まれています。受信機は ACK (0x06) を返し、C (0x43) でファイル転送を開始します。送信パケットが繰り返された C リクエストの後に到着しない場合、受信機は 10 回試行できます。

### 1.2 転送 {#12-transfer}

送信者は、`SOH|0x01|0xFE| Data[0~127] |CRC16|`を送信します。受信機はACK(0x06)で認識し、送信者は次のパケットに進みます。 SecureCRTが誤ったデータパケットの後、NAK(0x15)と再送信を要求しないソース状態は、代わりに、NAK(0x15)で転送しません。 その元のテストは、アプリケーション手順を使用して、エラーなしで115200バードで5Mよりも大きいファイルを報告しました。 最後のパケットは `SOH|0x??|0x??| Data[0~??] 0x1A |CRC16|` です。ショートブロックは、Ctrl+Z/end-of-file を表す 0x1A で 128 バイトにパッドを入れられます。 ソースコールは 0x1A バイトを通常の追跡し、ファイルや使用に影響を与えないと述べています。 上記の資格を参照してください。 送信者を転送する際には、CAN (0x18) を送信できます。 または、ターミナルユーザーは Ctrl + C を押してキャンセルすることができます。

### 1.3 終了 {#13-termination}

送信者は EOT (0x04) を送信します。受信機は NAK (0x15) で確認を要求します; 送信機は EOT (0x04) を繰り返し、受信機は ACK (0x06) を返し、このファイルを終わらせます。受信機は C (0x43) を別のファイル要求します。もしも残らないと、送信機は `SOH|0x00|0xFF| NULL |CRC16|` を送ります;受信機は ACK (0x06) を答えます。 Ymode は完了します。

## 2. . 応用ガイド {#2-application-guide}

### 2.1 Ymodemの設定 {#21-ymodem-configuration}

プロトコルとアプリケーション例は、`/components/utilities/ymodem`:ymodem.c および ymodem.h では、プロトコルを実行します。 ry_sy.c は、ファイル受信/転送を実装しています。 `scons --menuconfig` を実行し、ユーティリティの下で Ymodem を有効にします。 他のベンダーは、RT-Thread OTA のアップグレードに Ymodem を使用することが多いため、DFS に依存しない必要があります。 Rockchipは主にファイルのためにそれを使用しています。そのため、ry_sy.cはDFSを読み込み/書き込みしなければなりません。 ファイル転送を有効にすると、ry_syコマンドが有効になります。 CRCテーブルは、直接計算の代わりに、検索テーブルを使用します。 これは理論的に高速ですが、ソースは、115200バードで128バイトブロックのための重要な利益はありません。 ストレージを節約する無効化。 構成されたファームウェアをコンパイルしてダウンロードし、シリアルポートの上にYmmodeを使用します。

```text
RT-Thread Components --->
            Utilities --->
                [*] Enable Ymodem
                    [ ] Enable CRC Table in Ymodem
                    [*] Enable file transfer feature
```

### 2.2 ファイルを受け取る {#22-receiving-files}

受信は、デフォルトでコンソールを使用します。コマンド引数は別のUARTを選択します。ホストを待っている間に`ry`を入力します。 SecureCRTでは転送→Ymodemを送信し、ファイルを選択します。 進捗は受信中に表示されます。 別のデバイスの場合、たとえば、`ry uart2`を入力します。 ファイル転送中に、すべてのシリアル印刷が一時的に無効になります。

![元の受信ファイル例](/docs/rockchip-rtthread-ymodem/assets/cn-p008-figure-01.webp)

元の受信ファイル例

```text
msh />ry
CCCC
Starting ymodem transfer.  Press Ctrl+C to cancel.
Transferring test.mp3...
  100%    2476 KB       3 KB/sec    00:10:51       0 Errors
```

受信したファイルはデフォルトでルートディレクトリに保存されます。 ry_sy.c の fpath を `_rym_recv_begin` に変更して、別の宛先を選択します。

### 2.3 ファイルを送信する {#23-sending-files}

また、デフォルトをコンソールに送信する。引数は別のUARTを選択します。 `sy file_path`を入力して、ホストを待ちます。 SecureCRTでは転送→Ymodemを受け取る。 転送中に進捗が表示される。 `sy file_path uart2` for uart2。 ファイル転送中にすべてのシリアル印刷が一時的に無効になります。

![元の send-file の例](/docs/rockchip-rtthread-ymodem/assets/cn-p008-figure-02.webp)

元の send-file の例

```text
msh />sy /test.mp3

Starting ymodem transfer.  Press Ctrl+C to cancel.
Transferring test.mp3...
  100%    2476 KB       3 KB/sec    00:10:52       0 Errors
```

絶対ファイルパスを使用する; 相対パスは、このソースバージョンではサポートされていません。 受信機は、パス全体を含むファイル名を作成します。 ry_sy.c の`_rym_send_begin` を修正し、必要に応じてディレクトリ部分を解析および除去します。

## 3. . 既知の問題と計画された改善 {#3-known-issues-and-planned-improvements}

ソースの時点で、プロトコルとアプリケーションコードの両方が、表示されているように、RT-Thread マスターに上流され、マージされた。 ソースは、これらのさらなる開発目標をリストします。

1. 1024バイトのデータブロックでパケットを送信するサポート

2. 115200 ボードでは、4kB/s 付近のスループットが安定していました。バウドレートを 1.5M 以上引き渡された転送エラーに引き上げました。

3. 115200 ボードでは、理論限界は 11kB/s で、実用的な限界 8kB/s; プロトコルのオーバーヘッドは相当でした。

4. 端末アプリケーションをもっとサポート

![元の RT-Thread のマージ・レコードのスクリーンショット](/docs/rockchip-rtthread-ymodem/assets/cn-p008-figure-03.webp)

元の RT-Thread のマージ・レコードのスクリーンショット

## 4. . ソースから報告されたソフトウェアの互換性 {#4-software-compatibility-reported-by-the-source}

| オペレーティング システム | ターミナル | インフォメーション | 送信する |
| --- | --- | --- | --- |
| ウィンドウズ | セキュアCRT | サポートされています | サポートされています |
| マックオース | セキュアCRT | サポートされていません | サポートされています |
| マックオース | ミニコム | サポートされていません | サポートされていません |
| Linux | ミニコム | サポートされています | サポートされていません |

{% endraw %}
