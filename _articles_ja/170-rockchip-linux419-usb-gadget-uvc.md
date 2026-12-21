---
title: RockchipLinux 4.19 USBガジェットUVCトラブルシューティング
description: RockchipLinux 4.19 USBガジェットUVCトラブルシューティング — V1.0.0
excerpt: RockchipLinux 4.19 USBガジェットUVCトラブルシューティング
translation_key: 170-rockchip-linux419-usb-gadget-uvc
slug: 170-rockchip-linux419-usb-gadget-uvc
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- UVC
- Linux
- ガジェット
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipLinux 4.19 USBガジェットUVCトラブルシューティング

中国のRK-PC-YF-165 V1.0.0に基づくArmSoMプラットフォームリファレンスは、RK1808、RK3399、RV1109、RV1126、およびLinux 4.19でRK356Xをリストします。 実際のArmSoMボード、BSP、USBデバイスポート、UVC SDKを確認します。 カーネルは全てのカーネルに適用したり、各ボードのサポートを確立したりしません。 中国語PDF3文字で英語、ロシア語、ドイツ語が翻訳された方 ソースコードケースの測定はArmSoMテスト結果ではありません。 コマンドの実行やハードウェアのテストは行いません。

前提条件: ConfigFS の取り外し/リリンクおよび結合/結合された中断の活動的なガジェット サービス。 数値回復手順は、ソースの指示テキストであり、直接実行可能なシェルスクリプトではありません。デバイス名と構成を最初に確認します。 ソースパッチ識別子を保持します。使用前に実際のSDKで確認します。 これらは、新しいカーネルでは保証されません。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

## 1. . Linux 4.19 UVC通信フロー {#1-linux-419-uvc-communication-flow}

図1は、Linux 4.19 で UVC のデータフローを示します。 左側はUSBデバイスUVCモジュールとカーネルコードパスを識別します。右側はUSBホストの同等物を示しています。 USBデバイス側のトラブルシューティングに問題が起きている。 その方法は、Rockchip Linux 4.19に基づいており、すべてのカーネルバージョンに適用されず、UVCアプリケーショントラブルシューティングをカバーしていません。

![中国産の原料からの技術図](/docs/rockchip-linux419-usb-gadget-uvc/assets/cn-p004-figure-01.webp)

図1. Linux 4.19 UVC通信フロー

## 2. . 一般的なUVCデバッグ方法 {#2-common-uvc-debugging-methods}

### 2.1 USBプロトコルアナライザ {#21-usb-protocol-analyzer}

USBプロトコルアナライザは、パケットとプロトコル解析のリアルタイムでバストラフィックをキャプチャします。 図2は、一般的なUSB 2.0接続を示しています。USBデバイスとホスト間でのアナライザーを差し込み、コンピュータ上で解析ソフトウェアをインストールします。 障害がデバイスやホスト側で発生しているかどうかを判断するための最も直接かつ効果的な方法です。

![中国産の原料からの技術図](/docs/rockchip-linux419-usb-gadget-uvc/assets/cn-p005-figure-01.webp)

図2. USBの検光子の関係。 アナライザは、これらの一般的なUVCの問題を調査するのに役立ちます。

1. プレビューを開くことができません。

2. レイテンシをプレビューします。

3. 冷凍プレビュー。

4. フレームレート統計と画像データデコード。

5. UVCドライバーのロード失敗。

USBプロトコルアナライザは、これらの問題の調査には適していません。

1. USB信号の質。

2. UVCの切断を期待していない。

3. UVC通信時のUSB制御装置EMIエラー

USB の目の質、高速手掛り信号および VBUS の電圧低下を測定するのに帯域幅のオシロスコープを使用して信号、切断および EMI 問題。

### 2.2 USBキャプチャと解析ツール {#22-usb-capture-and-analysis-tools}

このセクションのツールは、コンピュータ上で実行し、USBバスデータを監視します。 あらゆるUSBトランザクションを観察するためのアナライザーは交換できませんが、多くのアプリケーションに十分注意してください。

#### 2.2.1 Windowsツール {#221-windows-tools}

バスハウンドはUSBトラフィックをキャプチャし、インストール/使用が簡単ですが、詳細で直感的なプロトコルのデコードが欠如します。 Wireshark は USB トラフィックをキャプチャし、UVC PROBE_CONTROL(SET_CUR)や COMMIT_CONTROL(SET_CUR)などの詳細なデコードを提供します。 Usbviewは、詳細なデバイス記述子を表示します。 ソースのダウンロードアドレス: www.uwe-sieber.de.

#### 2.2.2 Linux ツール {#222-linux-tools}

usbmon は USB トラフィックをキャプチャします。 vusb-analyzer は usbmon キャプチャを解析します。 lsusb は、詳細な USB デバイス記述子を表示します。

#### 2.2.3 macOSツール {#223-macos-tools}

Wireshark は USB バスのトラフィックをキャプチャします。

### 2.3 カーネルUVCデバッグインターフェイス {#23-kernel-uvc-debugging-interfaces}

#### 2.3.1 USB DWC2 OTGのコントローラー インターフェイス {#231-usb-dwc2-otg-controller-interface}

`/sys/kernel/debug/[dwc2_controller_base_addr].usb`

例:Linux 4.19 RK3328 DWC2 OTG [1].

```text
rk3328_box:/sys/kernel/debug/ff580000.usb # ls
ep0   ep2out ep4out ep6out ep8in  ep9in  fifo    state
ep1in ep3in  ep5in  ep7in  ep8out ep9out regdump testmode
```

`ep*in/out`: デバイスモードのエンドポイントステータス。 `fifo`:各エンドポイントのRXFIFOサイズ、NPTXFIFOサイズ、TXFIFOサイズを含むハードウェアFIFO構成。 `state`: MASKとデバイスモードの制御/構成レジスタを中断します。 `regdump`:すべてのコントローラーは状態を登録します。 `testmode`:主に眼科のテストのためのUSBテスト モード。

#### 2.3.2 USB DWC3 OTGのコントローラー インターフェイス {#232-usb-dwc3-otg-controller-interface}

`/sys/kernel/debug/[dwc3_controller_base_addr].dwc3`

例:Linux 4.19 RV1109/RV1126 DWC3 OTG [1–4].

```text
[root@RV1126_RV1109:/sys/kernel/debug/ffd00000.dwc3]# ls
ep0in   ep1in   ep2in   ep3in   ep4in   ep5in   ep6in       lsp_dump  regdump
ep0out  ep1out  ep2out  ep3out  ep4out  ep5out  link_state  mode      testmode
```

共通ノード: `regdump` は、各エンドポイント TXFIFOSIZ を含むコントローラーレジスタを印刷します。 `link_state` は USB3 リンクの状態をプリントします。 `mode` は、コントローラモードをプリントします。 `testmode` は、眼テスト用の高速テストモードに入ります。

DWC3ドライバーは、カーネルのトレースフレームワークトレースポイント[5]も実装し、キードライバ情報の動的有効化と記録を可能にします。 これらのカーネルトレーシングオプションを有効にします。

```text
Kernel hacking  --->
    [*] Tracers  --->
        [*]   Trace process context switches and events
        [*]   Enable uprobes-based dynamic events
        [*]   Trace gpio events
```

DWC3は、これらのトレースイベントを提供します。

```text
/sys/kernel/debug/tracing/events/dwc3# ls
dwc3_alloc_request  dwc3_event              dwc3_gadget_generic_cmd  enable
dwc3_complete_trb   dwc3_free_request       dwc3_gadget_giveback     filter
dwc3_ctrl_req       dwc3_gadget_ep_cmd      dwc3_prepare_trb
dwc3_ep_dequeue     dwc3_gadget_ep_disable  dwc3_readl
dwc3_ep_queue       dwc3_gadget_ep_enable   dwc3_writel
```

用途は、`/sys/kernel/debug/tracing/README`をご覧ください。

#### 2.3.3 USB UDC の中心インターフェイス {#233-usb-udc-core-interface}

UDCコアトレースポイントは、UVC 機能ドライバーと USB コントローラードライバー間で USB リクエストのデータフローに従います。 DWC3 サブセクションで説明されているようにカーネルのトレースを有効にします。 UDCコアは、これらのイベントをサポートしています。

```text
/sys/kernel/debug/tracing/events/gadget# ls
enable                usb_ep_free_request           usb_gadget_disconnect
filter                usb_ep_queue                  usb_gadget_frame_number
usb_ep_alloc_request  usb_ep_set_halt               usb_gadget_giveback_request
usb_ep_clear_halt     usb_ep_set_maxpacket_limit    usb_gadget_set_selfpowered
usb_ep_dequeue        usb_ep_set_wedge              usb_gadget_vbus_connect
usb_ep_disable        usb_gadget_activate           usb_gadget_vbus_disconnect
usb_ep_enable         usb_gadget_clear_selfpowered  usb_gadget_vbus_draw
usb_ep_fifo_flush     usb_gadget_connect            usb_gadget_wakeup
usb_ep_fifo_status    usb_gadget_deactivate
```

`/sys/kernel/debug/tracing/README` を参照してください。 リクエスト関連イベント`usb_ep_alloc_request`、`usb_ep_free_request`、`usb_ep_queue`、`usb_ep_dequeue`への特別注意を払ってください。

#### 2.3.4 UVC ドライバー インターフェイス {#234-uvc-driver-interface}

UVCファンクションドライバーは、動的にトレース制御リクエストのシステムモジュールインターフェイスを持っています。 `/sys/module/usb_f_uvc/parameters/trace`. デフォルトではトレースが無効になっています。 `echo 4 > /sys/module/usb_f_uvc/parameters/trace` で有効化 メッセージを KERN_DEBUG で使用し、`dmesg` で読みます。 次のソース例では、RV1109プレビュー起動をキャプチャします。

```text
[root@RV1126_RV1109:/]# dmesg
[  426.441316] uvcvideo: setup request a1 81 value 0100 index 0003 001a
[  426.450280] uvcvideo: uvc_send_response: req len 26
[  426.450444] uvcvideo: event_setup_out 0, data len 26
[  426.451545] uvcvideo: setup request 21 01 value 0100 index 0003 001a
[  426.460862] uvcvideo: uvc_send_response: req len 26
[  426.461014] uvcvideo: event_setup_out 1, data len 26
[  426.461173] uvcvideo: setup request a1 81 value 0100 index 0003 001a
[  426.485791] uvcvideo: uvc_send_response: req len 26
[  426.486672] uvcvideo: event_setup_out 0, data len 26
[  426.487145] uvcvideo: setup request a1 83 value 0100 index 0003 001a
[  426.496529] uvcvideo: uvc_send_response: req len 26
[  426.496655] uvcvideo: event_setup_out 0, data len 26
[  426.497485] uvcvideo: setup request a1 82 value 0100 index 0003 001a
[  426.506737] uvcvideo: uvc_send_response: req len 26
[  426.507195] uvcvideo: event_setup_out 0, data len 26
```

#### 2.3.5 V4L2インターフェイス {#235-v4l2-interface}

Linux 4.19 UVC は、アプリケーションでキュー buf/dequeue buf 操作の V4L2 を使用します。 V4L2 のトレースポイントは、キューのバグ、デュークのバグ、バグの実行をフォローします。 DWC3のサブセクションでトレースを有効にします。 利用可能なイベント:

```text
/sys/kernel/debug/tracing/events/vb2# ls
enable  filter  vb2_buf_done  vb2_buf_queue  vb2_dqbuf  vb2_qbuf

/sys/kernel/debug/tracing/events/v4l2]# ls
enable  v4l2_dqbuf  vb2_v4l2_buf_done   vb2_v4l2_dqbuf
filter  v4l2_qbuf   vb2_v4l2_buf_queue  vb2_v4l2_qbuf
```

用途は`/sys/kernel/debug/tracing/README`をご覧ください。

#### 2.3.6 デバイス接続状況 {#236-device-connection-status}

現在の列挙速度: `/sys/class/udc/[usb_controller_name]/current_speed`. 現在の列挙状態(例えば、添付/構成されていない): `/sys/class/udc/[usb_controller_name]/state`。 `[usb_controller_name]`を実際のチップUSBデバイス制御装置名に置き換えます。

#### 2.3.7 動的コントローラーの緩和 {#237-dynamic-controller-reinitialization}

インターフェイス: `/sys/bus/platform/drivers/[usb_controller_name]/bind`および`unbind`;実際のコントローラーの名前を取り替えて下さい。 異常な転送が自動的に回復できない場合、手動でコントローラーを再初期化すると、その責任が決定できます。 以下は、RV1109/RV1126 UVC SDKの回復手順です。

```text
1. kill uvc_app /* 杀掉 uvc 应⽤*/
2. rm -rf /sys/kernel/config/usb_gadget/rockchip/configs/b.1/f* /* 移除已绑定的 usb function */
3. echo ffd00000.dwc3  > /sys/bus/platform/drivers/dwc3/unbind /* unbind usb 控制器 */
4. echo ffd00000.dwc3  > /sys/bus/platform/drivers/dwc3/bind /* bind usb 控制器 */
5. cd /sys/kernel/config/usb_gadget/rockchip/configs/b.1 /* 绑定 usb function */
   ln -s ../../functions/rndis.gs0 f1
   ln -s ../../functions/uvc.gs6/ f2
6. echo ffd00000.dwc3 > /sys/kernel/config/usb_gadget/rockchip/UDC /* 使能 usb 控制器连接 */
7. restart uvc_app /* 重新启动 uvc 应⽤ */
```

#7つのソースステップは、UVCアプリケーションを停止し、境界関数リンクを削除し、コントローラーをアンバインドし、再び結合します。 RNDIS/UVCリンクを再作成します。 UDCを有効にして、アプリケーションを再起動します。 上記コードに原文のコメントが残されます。

### 2.3.8 USBガジェットConfigFS {#238-usb-gadget-configfs}

Linux 4.19 は、ConfigFS で UVC 関数を実装し、設定します。 ConfigFS Gadgets の場合、次のようになります。

```text
Documentation/ABI/testing/configfs-usb-gadget-xxxx.txt
Documentation/filesystems/configfs/configfs.txt
Documentation/usb/gadget_configfs.txt
Documentation/usb/gadget-testing.txt
```

カーネル USB ガジェット Configfs インターフェースも参照してください。 RV1109/RV1126 UVC SDK の構成インターフェイス例:

```text
[root@RV1126_RV1109:/sys/kernel/config/usb_gadget/rockchip]# ls
UDC              bDeviceSubClass  bcdUSB     idProduct  strings
bDeviceClass     bMaxPacketSize0  configs    idVendor
bDeviceProtocol  bcdDevice        functions  os_desc

[root@RV1126_RV1109:/sys/kernel/config/usb_gadget/rockchip/functions/uvc.gs6]#
control    streaming_bulk      streaming_maxburst   uvc_num_request
streaming  streaming_interval  streaming_maxpacket
```

重要なパラメーター: `uvc_num_request` は、UVC と USB 制御回路ドライバー間で交換されたリクエスト/バッファの数を設定します。 `streaming_maxpacket` は、USB 2.0 マイクロフレームあたり 3072 バイトをセットします。 `streaming_bulk` は、デフォルト isoc の代わりに一括転送を選択します。

### 2.4 一般的なUVCトラブルシューティング {#24-common-uvc-troubleshooting}

#### 2.4.1 ドライバーはロードできません {#241-driver-fails-to-load}

読み込みの失敗は通常、Windows上で2つの一般的なフォームで発生します。

1. Windows が認識されていない USB 装置を報告すれば、信号の質は責任あるかもしれません。 まずは別のUSBケーブルを試し、さらに解析のために、oscilloscopeでUSBの目図を測定します。

2. 認識されていないデバイスメッセージがない場合、デバイスマネージャはUVCの黄色の除外マークを示しています。コンポジット記述子は通常、Windows要件を満たしていません。 UVCはRNDIS、ADB、UACと一般的に組み合わせることができますが、 ConfigFSリンクオーダー(`ln -s`)は、UVC/RNDIS/ADBでは、RNDIS、UVC、ADBを使用して、RNDIS記述子を最初に配置します。UVC/UACは、UAC、UVC、UACを最初に使用してください。 さもなければWindows USBのドライバーのローディングは失敗できます。

#### 2.4.2 解散の未然 {#242-unexpected-disconnection}

一般的な原因は3つあります。

1. USB VBUS または破片の電圧低下 OTG_VBUS ピン。 PHY の境界の下、PHY は接続を断ちます。 振動センサーでリアルタイムにVBUSを監視します。 オンリー DWC3 デバイスなど RV1109/RV1126/RK1808/RK3399/RK356X 、含まれているシリアル・ログ `dwc3 ffd00000.dwc3: dwc3 device disconnect` 問題のこのクラスはイベント中に示します。

電圧低下を除去するハードウェア回路を修正しました。 ソフトウエアは負荷の下のパワー消費量を減らしたり、USB PHYの残留物を調整したりすることができます。 RV1109/RV1126は、残留物の調整をサポートしていません。

2. デバイスアプリケーションは、ConfigFS を介して USB を再構成/有効化します。 `/sys/kernel/config/usb_gadget/rockchip/UDC`は直接、`udc_start()`/`udc_stop()`によってコントローラーを作動させ、PHYの切断信号なしでUVCの切断を引き起こします。 アプリケーションのロジックを確認し、UVC通信中にUSBを再設定/エナブルしないでください。

3. ホストは積極的にUVCを切断します。 ホストのログとともに、アナライザやホストキャプチャツールを使用して、ホストの動作を分析します。

#### 2.4.3 プレビューが開きに失敗 {#243-preview-fails-to-open}

一般的な5つの原因は、次のものになります。

1. 高速ハンドシェイク故障。 UVCは高速または超高速を必要とする; フォールバックをフルスピードに引き起こす信号の問題は、通常のプレビューを防ぐことができます。 シリアル列挙ログを `configfs-gadget gadget: full-speed config #1: b` で確認するか、接続スタタスインターフェイスを介してクエリ速度を確認します。 振動センサーでハンシャケ信号を分析し、原因を決定し、ハードウェアを修正します。

2. プローブ制御/コミット制御による帯域幅の交渉が適切でない。 プレビュー、ホスト、デバイスの前に、図3に示すように帯域幅[6]を交渉します。

![中国産の原料からの技術図](/docs/rockchip-linux419-usb-gadget-uvc/assets/cn-p012-figure-01.webp)

図3. UVCパラメータ交渉。 (1) ホストは、目的の設定(PROBE)を送信します。 (2) デバイスは、その機能と返信(PROBE)に調整します。 (3) ホストはCOMMITでそれらを受け入れます。 (4) デバイスセットの形式、解像度、および、および、約束された値から帯域幅を設定します。

ソースケース:macOS 10.14 以前は、正しくRV1109 3KB/microframe の設定を使わない。 アナライザやWireshark との交渉をキャプチャします。 エンドポイント記述子はwMaxPacketSize = 3 * 1024バイトを持っていますが、デバイスはdwMaxPayloadTransferSize = 1024 PROBE_CONTROL(GET_CUR)の間に応答します。 macOS は、1KB/microframe およびプレビューの失敗を要求する結果的に要求します。 プローブの応答は、ディスクリプターのマイクロフレーム構成に一致しなければなりません。 RV1109 UVC APPは、dwMaxPayloadTransferSizeを1024にデフォルトで設定します。 アプリケーションロジックを修正して、実際のエンドポイントの最大パケットサイズを読み込み、PROBE_CONTROL(GET_CUR)中にdwMaxPayloadTransferSizeで3072を返すようにします。

3. USB 制御回路の故障。 デバイスコントローラー交換は、ホストとリクエストとビデオを制御します。失敗するとプレビューがなくなります。 アナライザで異常なバストラフィックをキャプチャし、ドライバーコードを検査します。 アナライザが非現実的である場合、カーネルUVCインターフェイスを介してコントローラートレースを有効にし、障害時にコントローラレジスタの状態を検査します。

USB DWC2 OTG と USB DWC3 OTG インターフェイスのサブセクションを参照してください。

4. デバイスアプリケーションはクラスリクエストを誤って処理します。 デバイスカーネルは、V4L2 イベントをユーザスペースに渡してホストリクエストを転送します。 解析処理後、UVCドライバーでioctlを操作して応答を戻します。 誤った処理は、列挙を防ぐことができます。 アナライザだけで、デバイス不足の応答が示せますが、アプリケーションとコントローラーの障害を区別できません。 UVC制御探求トレースを有効にします。 `setup request`が`uvc_send_response`に従わない場合は、アプリケーションは暗黙します。 クラス要求の論理を正しく、迅速に対応できるように修正します。

5. ホストの故障。 USB 2.0 トランザクションは、ホストによって開始されます。デバイスは自発的に送信できません。 ホストがストリーミングオンのSetInterfaceを省略したり、その後のストリーミングエンドポイントにパケットを送らないと、画像ストリームは転送できません。 分析者による完全な取引をキャプチャします。 一つでなければ、ホスト側USBキャプチャツールを使用します。 DWC3デバイス(RV1109 / RV1126 / RK1808 / RK3399 / RK356X)では、デバッギングインターフェースを介してデバイスコントローラドライバ情報も収集します。 ホスト側固定は、このガイドの外にあります。

#### 2.4.4 凍らせているプレビュー {#244-frozen-preview}

凍結は、シナリオに依存しない。それらを再生成し、デバッグ環境を構築することは困難であり、それらを見つけるのは特に困難です。 可視症状は、USBコントローラーが連続した画像ストリームを生成しなくなることですが、コントローラは必ずしも故障していないことです。 実際のケースを分析します。 3つの一般的な原因は:

1. デバイスイメージエンコーディングモジュールの故障。

2. キューティなアプリケーションキューbuf/dequeue buf処理、キューされたバッファなしでUVCドライバーを離れます。

3. UVC制御回路の故障。

原因2と3のために、V4L2トレースを使用してキューbuf、デューブ、およびバグの実行をフォローします。 UDCコアとDWC3トレースを使用して、コントローラードライバーに従う。 万能な固定はありません。 有効な補正がない場合、動的再初期化インターフェイスは回復に使用できます。

#### 2.4.5 プレビューレイテンシ {#245-preview-latency}

UVCイメージパスは長持ちし、全てのモジュールが遅延を加えることができます。 スタートアップ中の完全な画像ストリームをアナライザでキャプチャして、幅広いソースを見つけます。 デバイス側の遅延については、各ステージを別々に測定します。センサー -&gt; ISP -&gt; UVC APP -&gt; V4L2 -&gt; UVCドライバ - &gt; USBデバイスコントローラ。

1. ドライバーは、ゼロファーストフレームを送信します。 起動時に、アプリケーションは最初のイメージが準備される前にバッファをキューに入れる場合があります。バイト数 = 0 で空のデータを示します。 V4L2は、通常、解像度から計算されたフレームサイズでゼロを置き換え、USBコントローラーは、ゼロフレームを送信します。 ミリ秒単位で10～数百ミリ秒のコストです。 Rockchipデバイスコントローラは、ゼロレンダブルなフレームを送信しないように、UVCドライバーにallow_zero_bytesused = 1を設定できます。 Linux 4.19 ソースコミットは次のようになります。

```text
commit 124b7feb0eeff964978842322f0b1e6faab1f742
Author: William Wu <william.wu@rock-chips.com>
Date:   Thu Jun 18 18:26:35 2020 +0800

    usb: gadget: uvc: allow zero bytesused for rockchip uvc

    For rockchip platforms, the userspace uvc application use
    bytesused == 0 as a way to indicate that the data is all
    zero and unused. In that case, the uvc driver should use
    the allow_zero_bytesused flag to keep bytesused 0 rather
    than use the buf actual size instead. This can help to
    preview 1080P@MJPG faster.

    Change-Id: Ic4d561f18e85d759b5a2405db4f6fb48533e1781
    Signed-off-by: William Wu <william.wu@rock-chips.com>
```

2. デバイスやホストに画像バッファが発生します。

ソースケース1:RV1109は、3KB / microframeとHost PotPlayerのプレビューを使用して高レイテンシを有し、1KB /マイクロフレームに変化すると改善されます。 解析は、ホストバッファリングを識別します。 初期のプロジェクトiqは0なので、ISPはドライバーのデフォルト60fpsを出力し、1秒以内にUVC 30fpsの設定を受信した後に30fpsに切り替えます。 3KB/microframeでは、13msとホストは30fps以上で、Pokerは30fpsしか表示せず、遅延を蓄積します。 1KB/microframe ではフレームは、33ms について、バッファリングや明瞭な遅延なしで 30fps に配信を制限します。 Fix: iqのデフォルトをUVCで指定するように正確に30fps出力に変更します。

Source case 2: 構造化されたライト モジュールに連続出力コマンドが遅延を引き起こします。

ソース実験では、単一/三チャネルの動作に対して、そのなしで連続出力コマンドとほぼ180msの余分遅延が発見されました。 モジュールは、コマンドの後に3つのビデオチャンネルを同期させ、180msのフレームを遅延させます。 CIFは4つの完全なフレームをバッファし、レイテンシを引き起こします。 3チャンネル同期が不要な場合は、モジュールの同期を無効にするか、APKでコマンドを省略します。 シンクロナイゼーションが必要な場合は、CIF バッファーされた画像を処理して、そのソースの遅延に対処します。

ソースケース3:構造化されたライトMJPEG 1080Pレイテンシ。 1080Pでコマンドなしで単一チャンネル操作は、480Pよりも180ms減速機です。 ホストAPK libuvc memcpy-copies は、カーネルの 10 回転でカーネルデータを独自のフレームキューに受け取り、非同期化した URB を受け取ります。 1080Pソフトウェアデコード/表示は遅く、最初の表示フレームでは、カーネルとlibuvcのキューが6～7フレームを受信しました。 バッファされたフレームはレイテンシを引き起こします。 ホストソフトウェアのデコード効率を改善し、緩衝を避けて下さい。 これらはArmSoM測定ではなく、ソース実験です。

#### 2.4.6 UVC EMIの問題 {#246-uvc-emi-problems}

EMIの問題は、デバイス回路設計に関連してよくあり、プレビューやフリーズを防ぐことができます。 Linux ホストは、`usb usb1-port1: disabled by hub (EMI?), re-enabling...` を通常報告します。 EHCI の繰り返しポールポートなどのコントローラーが有効で、添付ファイルが残っている間、無効に変更されたことを確認できるため、ドライバは EMI を推論する。 そのため、EMIの証拠ではなく、ログは有用な調査方向です。 救済はフォローします:

1. USB の目図を測定し、ハードウェアおよび USB ドライバー エンジニアにレポートを提供します。 回路およびUSB PHYの登録設定を改善し、信号の質を高め、EMIの問題を削減するためにそれを使用して下さい。

2. 振動センサーで共通モードノイズを測定します。 過剰なノイズはDP/DMを劣化させ、EMIエラーが発生する可能性があります。 DP/DMの共通モードチョークをシリーズし、共通の接地を改善しましたりそれを減らすことができます。

## 3. . リファレンス {#3-references}

1. Rockchip_Developer_Guide_USB_CN

2. kernel/Documentation/devicetree/bindings/usb/generic.txt

3. kernel/Documentation/devicetree/bindings/usb/dwc3.txt

4. カーネル/ドキュメント/デバイスツリー/バインド/usb/rockchip、dwc3.txt

5. カーネル/ドキュメント/トレース/フレース.rst

6. USBビデオクラスv1.1

### ソースの技術的なリンク {#technical-links-in-the-source}

- [1](https://www.uwe-sieber.de/usbtreeview_e.html)
- [2](https://events.static.linuxfound.org/sites/events/files/slides/USB%20Gadget%20Configfs%20API_0.pdf)
- [3](https://usb.org/document-library/video-class-v11-document-set)

{% endraw %}
