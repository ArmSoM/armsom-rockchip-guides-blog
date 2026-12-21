---
title: 'RK3588 HDCP 開発者ガイド: キー、ファームウェア、HDMI/DP 構成およびトラブルシューティング'
description: RK3588 HDCP 1.4/2.3 参照カバーツール、libhdcp API、キーおよびファームウェアパッケージ、HDMIRX/HDMITX/DPTX、ステータスおよびトラブルシューティング。
translation_key: 046-rockchip-rk3588-hdcp
slug: 046-rockchip-rk3588-hdcp
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- Rockchip
- HDCP
keywords: ArmSoM Rockchip HDCP
excerpt: RK3588 HDCP 1.4/2.3 参照カバーツール、libhdcp API、キーおよびファームウェアパッケージ、HDMIRX/HDMITX/DPTX、ステータスおよびトラブルシューティング。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RK3588 HDCP 開発者ガイド: キー、ファームウェア、HDMI/DP 構成およびトラブルシューティング

この完全な技術リファレンスは、Rockchip V1.0.0 に従います。 ソーススコープは、RK3588、Linux 5.10、Android12/Android13 です。 これは、ArmSoM プラットフォームの参照です。実際のボード、SoC、SDK/BSP ブランチ、カーネルおよび周辺構成を確認します。 ボードレベルのハードウェア検証が行われていないため、すべてのArmSoM ボードのサポートは不可欠ではありません。

中国語は 19 ページの中国語 PDF に続きます。英語は 21 ページの英語 PDF に続き、ロシア語はその技術テキストを完全に翻訳しています。中国語では中国の出典の数字を使用します。英語とロシア語では、オリジナルに存在する中国語の UI ラベルを含む、英語の PDF 図が使用されます。ソースの矛盾と抽出の修復は、[編集メモ](/docs/rockchip-rk3588-hdcp/EDITORIAL-NOTES.md) に記録されています。コードのコメントと出力はソース言語を保持します。

**運用上のリスク:** キー/ファームウェアのプログラミングにより、デバイスのストレージと認証状態が変更されます。 16 進キーはソースの例であり、本番キーではありません。該当するライセンス条項に基づいて正規の HDCP キーを取得します。プログラミング、OTP、認証、または再生テストは実行されておらず、秘密キーも含まれていません。ソース暗号化の説明は、SDK 固有の要件やライセンス要件に代わるものではありません。

公式リソース: [ArmSoM](https://docs.armsom.org/)、[Rockchip Linux](https://github.com/rockchip-linux)。

| SoC | カーネル | アンドロイド |
|---|---|---|
| RK3588 | Linux 5.10 | Android12 / Android13 |

<!-- Source EN PDF p.4, block 0 -->

## 1. . HDCP の概要 {#1-hdcp-overview}

<!-- Source EN PDF p.4, block 1 -->

RK3588プラットフォームは、それぞれHDMITX、HDMIRX、DPTXのHDCP1.4およびHDCP2.3をサポートしています。

<!-- Source EN PDF p.4, block 2 -->

RK3588プラットフォームには、HDCP2.3コントローラー(hdcp0とhdcp1)が2つあり、3つのポートがあります。

<!-- Source EN PDF p.4, block 3 -->

hdcp0: DPTX0およびDPTX1

<!-- Source EN PDF p.4, block 4 -->

hdcp1:HDMIRX、HDMITX0、およびHDMITX1

<!-- Source EN PDF p.4, block 5 -->

![ソース技術図 — PDF 4](/docs/rockchip-rk3588-hdcp/assets/en-p04-figure1.webp)

図の編集可能な転記:

| コントローラー | 港 | インターフェース |
|---|---|---|
| HDCP0 | ポート0 | DPTX0 |
| HDCP0 | ポート1 | DPTX1 |
| HDCP1 | ポート0 | HDMIRX |
| HDCP1 | ポート1 | HDMITX0 |
| HDCP1 | ポート2 | HDMITX1 |

<!-- Source EN PDF p.4, block 6 -->

HDCP1.4 または HDCP2.3 キーは、HDCP 公式サイトから直接購入されなければならないし、RK3588 は HDCP キーを内蔵していません。

<!-- Source EN PDF p.4, block 7 -->

## 2. . HDCPツールの指示 {#2-hdcp-tool-instruction}

<!-- Source EN PDF p.4, block 8 -->

### 2.1 さまざまな書き込みモードの HDCP サポート {#21-hdcp-support-for-different-flashing-modes}

<!-- Source EN PDF p.4, block 9 -->

1\。 RK は、対応する KEY 変換ツールとフラッシュ ツールを提供しており、SDK から入手できます。

<!-- Source EN PDF p.4, block 10 -->

キーの分割および変換ツール:

<!-- Source EN PDF p.4, block 11 -->

RKTools/windows/Rockchip_HdcpKey_Writer_V1.0.1.7zツールキットには、分割と変換が含まれています
KeyConvertorキー用のツール。 KeyConvertor-V2.0.5 へのアップデートにより、一枚に分割できます。
bin ファイルを 1 つのキーで作成します。

<!-- Source EN PDF p.5, block 12 -->

キー書き込みツール:

<!-- Source EN PDF p.5, block 13 -->

```text
RKTools/windows/Rockchip_HdcpKey_Writer_V1.0.1.7z
```

<!-- Source EN PDF p.5, block 14 -->

2\。 RK は暗号化されたフラッシュ ライブラリ libhdcp.so を提供します。お客様は、特定の要件に基づいて、対応するフラッシュ ツールを開発できます。 libhdcp.so ライブラリは Redmine 経由で入手できます。

<!-- Source EN PDF p.5, block 15 -->

### 2.2 2 つの HDCP フラッシュ モードの違い {#22-differences-between-the-two-hdcp-flashing-modes}

<!-- Source EN PDF p.5, block 16 -->

1\。 RK が提供するフラッシュ ツールは、KEY の SEED 暗号化に加えて追加の AES 暗号化を適用し、それをベンダー ストレージに書き込みます。

<!-- Source EN PDF p.5, block 17 -->

2\。暗号化されたフラッシュ ライブラリ libhdcp.so は SEED 暗号化のみをサポートします。

<!-- Source EN PDF p.5, block 18 -->

### 2.3 暗号化フラッシュライブラリ libhdcp.so インターフェース {#23-encrypted-flashing-library-libhdcpso-interface}

<!-- Source EN PDF p.5, block 19 -->

```text
enum HDCP_KEY_ID {
    HDCP1X_KEY_HDMITX_RK33 = 0,
    HDCP1X_KEY_HDMITX_RK3588,
    HDCP1X_KEY_HDMIRX_RK3588,
    HDCP1X_KEY_HDMIRX_RK628,
    HDCP1X_KEY_DP_RK3588,
    HDCP2X_KEY_HDMIRX_RK3588,
    HDCP2X_KEY_RKIV_RK3588,
};
/*
 * Encrypt the key, but is not written to vendor
 *
 * id: HDCP KEY type
 * keyin: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key
 * keyin_size: HDCP1.x 308, HDCP2.x 1000
 * keyout: The encrypted key
 * keyout_size: HDCP1.x 314, HDCP2.x 1000
 */
int hdcp_key_process(enum HDCP_KEY_ID id, uint8_t *keyin, int keyin_size, uint8_t *keyout,
int keyout_size);
/*
 * Encrypt key and write it to vendor
 *
 * id: HDCP KEY type
 * keyin: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key
 * keyin_size: HDCP1.x 308, HDCP2.x 1000
 */
int hdcp_key_process_and_write(enum HDCP_KEY_ID id, uint8_t *keyin, int keyin_size);
/*
 * Write key to vendor
 *
 * id: HDCP KEY type
 * key: HDCP1.x 308 Byte raw Key, HDCP2.x 1000 Byte Key
 * size: key size
 */
int hdcp_key_write(enum HDCP_KEY_ID id, uint8_t *key, int size);
/*
 * Read key from vendor
 *
 * id: HDCP KEY type
 * key: HDCP1.x 314 Byte Key, HDCP2.x 1000 Byte Key
 * len: key length
 */
int hdcp_key_read(enum HDCP_KEY_ID id, uint8_t *key, int *len);
/*
 * Write rkiv to vendor
 *
 * rkiv: rkiv
 * len: must be 16
 */
int hdcp_rkiv_write(uint8_t *rkiv, int len);
```

<!-- Source EN PDF p.6, block 21 -->

### 2.4 HDCP 1.4 キー暗号化 {#24-hdcp-14-key-encryption}

<!-- Source EN PDF p.6, block 22 -->

HDCP 1.4 KEY は、次のように 308 バイトで構成されます。
8 バイト KSV: 5 バイト KSV + 3 バイト 0x0;
280 バイト DPK;
20バイトのSHA。

<!-- Source EN PDF p.6, block 23 -->

SEED 暗号化では、280 バイトの DPK のみが暗号化されます。

<!-- Source EN PDF p.6, block 24 -->

### 2.5 HDCP 2.3 ファームウェアのパッケージング手順 {#25-hdcp-23-firmware-packaging-instruction}

<!-- Source EN PDF p.6, block 25 -->

DWC_HDCP2_BASE_ESM_Firmware 包装ツールはSDKに含まれていませんので、RKからRedmineまたはEメールでリクエストする必要があります。

<!-- Source EN PDF p.6, block 26 -->

1 円 別のHDMIRXのファームウェアおよびキー

<!-- Source EN PDF p.6, block 27 -->

RX KEY をパッケージ化ツールのルート ディレクトリと tools ディレクトリに配置します。

<!-- Source EN PDF p.6, block 28 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_receivers.bin .
cp ../hdcp_receivers.bin tools/
```

<!-- Source EN PDF p.7, block 29 -->

build_rockchip_fw.shスクリプトを実行し、オプション1 - HDMIRXとHDMITXの両方のファームウェアを構築し、./firmware/hdpc2_hdmi.fwファームウェアを生成します。

<!-- Source EN PDF p.7, block 30 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 1
```

<!-- Source EN PDF p.7, block 31 -->

. . HDMIRX + HDMITXファームウェアとキー

<!-- Source EN PDF p.7, block 32 -->

RX + TX KEY をパッケージ化ツールのルート ディレクトリと tools ディレクトリに配置します。

<!-- Source EN PDF p.7, block 33 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_receivers.bin .
cp ../hdcp_receivers.bin tools/
cp ../hdcp_transmitter.bin .
cp ../hdcp_transmitter.bin tools/
```

<!-- Source EN PDF p.7, block 34 -->

build_rockchip_fw.shスクリプトを実行し、HDMIRXとHDMITXの両方のファームウェアを1 - ./firmware/hdpc2_dp.fwファームウェアを生成するために選択します。

<!-- Source EN PDF p.7, block 35 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 1
```

<!-- Source EN PDF p.7, block 36 -->

3\. . HDMITX ファームウェア

<!-- Source EN PDF p.7, block 37 -->

TX KEY をパッケージ化ツールのルート ディレクトリと tools ディレクトリに配置します。

<!-- Source EN PDF p.7, block 38 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_transmitter.bin .
cp ../hdcp_transmitter.bin tools/
```

<!-- Source EN PDF p.7, block 39 -->

build_rockchip_fw.shスクリプトを実行し、2 - HDMITX用のファームウェアのみをビルドして、./firmware/hdpc2_hdmi.fwファームウェアを生成します。

<!-- Source EN PDF p.7, block 40 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 2
```

<!-- Source EN PDF p.7, block 41 -->

4 円 DPTX ファームウェア

<!-- Source EN PDF p.7, block 42 -->

TX KEY をパッケージ化ツールのルート ディレクトリと tools ディレクトリに配置します。

<!-- Source EN PDF p.7, block 43 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_transmitter.bin .
cp ../hdcp_transmitter.bin tools/
```

<!-- Source EN PDF p.8, block 44 -->

build_rockchip_fw.shスクリプトを実行し、 DP 用のファームウェアをビルドして ./firmware/hdpc2_hdmi.fw ファームウェアを生成します。

<!-- Source EN PDF p.8, block 45 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 3
```

<!-- Source EN PDF p.8, block 46 -->

### 2.6 ファームウェアと RX KEY 暗号化 (オプション、必須ではありません) {#26-firmware-and-rx-key-encryption-optional-not-mandatory}

<!-- Source EN PDF p.8, block 47 -->

ファームウェアと RX KEY は、デフォルトで PKf/DUK を使用して暗号化されます。その後、HDCP コントローラーがファームウェアと RX KEY をロードした後、PKf/DUK を使用して復号化されます。 PKf/DUK は、チップの製造時に OTP にフラッシュされます。

<!-- Source EN PDF p.8, block 48 -->

顧客のファームウェアとRXキーの独自性を確保するために、ファームウェアとRXキーは、パッケージ中にキーRKIVを使用して、AES暗号化の追加のレイヤーで暗号化することができます。 HDCP2サービスはファームウェアとRXキーをロードした後、それは最初にAESの復号化を実行し、Kf / DUKの復号化のためのHDCPコントローラにデータを転送します。 特定の構成は次のとおりです。

<!-- Source EN PDF p.8, block 49 -->

1\。 16 バイト RKIV のファームウェア.aic.nouart 設定: RKIV は暗号化キーとして機能し、ユーザー定義可能ですが、正確に 16 バイトの長さを維持する必要があります。

<!-- Source EN PDF p.8, block 50 -->

```text
--- a/DWC_HDCP2_BASE_ESM_Firmware/firmware/firmware.aic.nouart
+++ b/DWC_HDCP2_BASE_ESM_Firmware/firmware/firmware.aic.nouart
@@ -2,6 +2,7 @@ PKf = 0x00112233445566778899aabbccddeeff
 DUK = 0xffeeddccbbaa99887766554433221100
 IK = 0xffeeddccbbaa99887766554433221100
 IVc = 0xdeadbeeffedcba9876543210
+RKIV = 0x00112233445566778899aabbccddeeff
 BBRcode = 6144
 BBRdwb = 3072
 CLL = 64
```

<!-- Source EN PDF p.8, block 51 -->

2\。 libhdcp.so ライブラリ インターフェイスを呼び出して、RKIV をベンダー ストレージにフラッシュします。

<!-- Source EN PDF p.8, block 52 -->

```text
int main(void)
{
    uint8_t rkiv[] = {0x00, 0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77,
                      0x88, 0x99, 0xaa, 0xbb, 0xcc, 0xdd, 0xee, 0xff};
    hdcp_rkiv_write(rkiv, 16);
    return 0;
}
```

<!-- Source EN PDF p.8, block 53 -->

3\. HDCP2x RXキーを書き込みさせる場合は、RKIVを再確認する必要があります。

<!-- Source EN PDF p.8, block 54 -->

4\. hdcp2_tx_rxはバージョン3.4以降に更新する必要があります。

<!-- Source EN PDF p.9, block 55 -->

```text
rk3588_t:/ # logcat | grep HDCP2
03-16 07:36:03.988 347 347 D HDCP2 : hdcp2 version v3.4
03-16 07:36:03.988 347 347 D HDCP2 : HDCP Port: 1
03-16 07:36:03.991 347 347 D HDCP2 : Firmware: [1]
```

<!-- Source EN PDF p.9, block 56 -->

## 3. HDCP1.4 構成および記述 {#3-hdcp14-configuration-and-description}

<!-- Source EN PDF p.9, block 57 -->

### 3.1 HDMIRX {#31-hdmirx}

<!-- Source EN PDF p.9, block 58 -->

#### 3.1.1 dts の設定 {#311-dts-configuration}

<!-- Source EN PDF p.9, block 59 -->

HDCP 1.4 のみをサポートします:

<!-- Source EN PDF p.9, block 60 -->

```text
&hdmirx_ctrler {
    status = "okay";
    hdcp1x-enable;
};
```

<!-- Source EN PDF p.9, block 61 -->

HDCP2.3 を有効化することで、デフォルトで HDCP1.4 を有効にします。

<!-- Source EN PDF p.9, block 62 -->

```text
&hdmirx_ctrler {
    status = "okay";
    hdcp2x-enable;
};
```

<!-- Source EN PDF p.9, block 63 -->

#### 3.1.2 キーの書き込み {#312-key-flashing}

<!-- Source EN PDF p.9, block 64 -->

##### 3.1.2.1 RK ツールのフラッシュ {#3121-rk-tool-flashing}

<!-- Source EN PDF p.9, block 65 -->

SDK から取得したキー分割および変換ツール:

<!-- Source EN PDF p.9, block 66 -->

RKTools/windows/Rockchip_HdcpKey_Writer_V1.0.1.7zツールキットには、分割と変換が含まれています
KeyConvertorキー用のツール。 KeyConvertor-V2.0.5 へのアップデートにより、一枚に分割できます。
bin ファイルを 1 つのキーで作成します。

<!-- Source EN PDF p.9, block 67 -->

SDKから入手したキーフラッシュツール:

<!-- Source EN PDF p.9, block 68 -->

```text
RKTools/windows/Rockchip_HdcpKey_Writer_V1.0.1.7z
```

<!-- Source EN PDF p.9, block 69 -->

まず、キー分割および変換ツールを使用して、元のキー ファイルから特定のキーを抽出し、そのキーを .skf という接尾辞が付いた書き込みキーに変換します。

<!-- Source EN PDF p.10, block 70 -->

RK が提供するフラッシュ/書き込みツールを使用しない場合は、キーを 1 つのキーを含む個別のファイルに分割する必要があります。これを行うには、抽出中に「ファイルごとのキー数」フィールドに 1 を入力し、「抽出」をクリックして個別のキー ファイルを生成します。 .skf 形式への変換は必要ありません。

<!-- Source EN PDF p.10, block 71 -->

![ソース技術図 — PDF 10](/assets/localized/figures/en/8df7dc1554493cc4c6fe.webp)

<!-- Source EN PDF p.10, block 72 -->

デバイスは、Loaderモードに入り、書き込みツールは「hdcp1.4Hdmirx」と「RK3588」オプションを選択します。 RK3588 HDCP1.4キーはAES暗号化を追加しているので、「Do AES」はオプション機能です。 選択されていない場合はSEED暗号化のみが適用されます。 選択すると、SEED暗号化が強化されたセキュリティのためにSEEDの暗号化の上部にAES暗号化が実行されます。 その後、上記のSKFファイルをインポートし、フラッシュプロセスを完了します。

<!-- Source EN PDF p.10, block 73 -->

注: ツールは、1 つのキーを完了すると、自動的に次のキーにジャンプします。

<!-- Source EN PDF p.11, block 74 -->

![ソース技術図 — PDF 11](/assets/localized/figures/en/428d270705a34aa20939.webp)

<!-- Source EN PDF p.11, block 75 -->

##### 3.1.2.2 お客様独自開発ツールのフラッシュ {#3122-customer-self-developed-tool-flashing}

<!-- Source EN PDF p.11, block 76 -->

独自のアプリケーションを開発して、libhdcp.so インターフェイスを呼び出し、KEY を暗号化し、ベンダー ストレージにフラッシュ書き込みすることができます。

<!-- Source EN PDF p.11, block 77 -->

### 3.2 HDMITX {#32-hdmitx}

<!-- Source EN PDF p.11, block 78 -->

HDMI TX HDCP 1.4 では、dts 用の特別な設定は必要なく、ドライバーはデフォルトで登録されています。

<!-- Source EN PDF p.11, block 79 -->

通常使用するには、まず KEY を分割して変換する必要があります。使用されるツールと方法は、セクション 3.1.2.1 を参照して、HDMIRX の場合と同じです。

<!-- Source EN PDF p.12, block 80 -->

![ソース技術図 — PDF 12](/assets/localized/figures/en/8562a086d7825d64208e.webp)

<!-- Source EN PDF p.12, block 81 -->

KEY をフラッシュすると、同じツールを RX として使用します。 デバイスは、ローダーモードに入り、書き込みツールの「設定」をクリックし、オプションをチェックします。 「hdcp1.4 Hdmitx」、「RK3588」、「フォース書き込み」、 「シングル書き込み」。 その後、変換した .skf ファイルをインポートし、「Write」をクリックしてキーの書き込みプロセスを完了します。

<!-- Source EN PDF p.12, block 82 -->

注: キーを完了すると、ツールは自動的に次のキーにジャンプします。

<!-- Source EN PDF p.12, block 83 -->

### 3.3 DPTX {#33-dptx}

<!-- Source EN PDF p.12, block 84 -->

#### 3.3.1 dts の設定 {#331-dts-configuration}

<!-- Source EN PDF p.12, block 85 -->

DPTXドライバは、ネイティブでHDCP1.4をサポートしており、追加のdts設定は必要ありません。

<!-- Source EN PDF p.12, block 86 -->

#### 3.3.2 キーの書き込み {#332-key-flashing}

<!-- Source EN PDF p.12, block 87 -->

セクション 3.1.2.1 を参照して、キー分割および変換ツールは HDMI RX と一致しています。

<!-- Source EN PDF p.12, block 88 -->

KEYをフラッシュするために使用されるツールは、HDMI RXのものと同じです。 デバイスは、ローダーモードに入ります。 書き込みツールは、設定をクリックしてオプション「hdcp1.4 dp」、RK3588、「強制書き込み」、および「シングル書き込み」を選択します。 その後、キーの変換された.skfファイルをインポートし、書き込みをクリックして書き込みプロセスを完了します。 また、RK3588 HDCP1.4 キーと同様に、AES 暗号化が加えられているので、「AES を」オプションとして追加します。 未選択の場合、SEED暗号化のみが適用されます。 選択した場合には、SEED 暗号化の先頭に AES 暗号化が実行されます。

<!-- Source EN PDF p.13, block 89 -->

![ソース技術図 — PDF 13](/assets/localized/figures/en/74bed926fbb6a86b7ef5.webp)

<!-- Source EN PDF p.13, block 90 -->

## 4. HDCP2.3 構成および記述 {#4-hdcp23-configuration-and-description}

<!-- Source EN PDF p.13, block 91 -->

### 4.1 HDMIRX {#41-hdmirx}

<!-- Source EN PDF p.13, block 92 -->

#### 4.1.1 dts の設定 {#411-dts-configuration}

<!-- Source EN PDF p.13, block 93 -->

HDCP2.3 を有効にすると、デフォルトで HDCP1.4 を有効にします。

<!-- Source EN PDF p.13, block 94 -->

```text
&hdcp1 {
    status = "okay";
};
&hdmirx_ctrler {
    status = "okay";
    hdcp2x-enable;
};
```

<!-- Source EN PDF p.14, block 95 -->

#### 4.1.2 ファームウェアとブートサービスのパッケージ化 {#412-packaging-firmware-and-boot-services}

<!-- Source EN PDF p.14, block 96 -->

DWC_HDCP2_BASE_ESM_FirmwareをLinux環境に解凍し、hdcp_receivers.binをrootディレクトリとツール/ディレクトリにコピーします。HDMI TXのサポートが必要な場合は、hdcp_transmitter.binも同じディレクトリにコピーすることができます。

<!-- Source EN PDF p.14, block 97 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_receivers.bin .
cp ../hdcp_receivers.bin tools/
```

<!-- Source EN PDF p.14, block 98 -->

ファームウェアと RX KEY をパッケージ化し、build_rockchip_fw.sh スクリプトを実行します

<!-- Source EN PDF p.14, block 99 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$ ./build_rockchip_fw.sh
```

<!-- Source EN PDF p.14, block 100 -->

パッケージ化プロセスには、入力を求めるいくつかのステップがあります。

<!-- Source EN PDF p.14, block 101 -->

1\. 包装用のファームウェアタイプを選択し、選択します:HDMIRXとHDMITXの両方のファームウェア1 -ビルド、./ファームウェア/hdpc2_hdmi.fwファームウェアを生成します。

<!-- Source EN PDF p.14, block 102 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 1
```

<!-- Source EN PDF p.14, block 103 -->

2\. 作成するRXのキーの数は、10や100などの要件に基づいて決定されるべきです。個々のキーを生成し、fw_hdcp_receivers_\*.binファイルで保存します。./rxkeys/hdcpkeys?-?/ディレクトリ。顧客がフラッシュのために独自のツールを使用する場合、fw_hdcp_receivers_\*.binファイルは直接書き込みすることができます。

<!-- Source EN PDF p.14, block 104 -->

```text
Create Rx Key Number:
10
......
Create 10 keys to tools/rxkeys/hdcpkeys1-10/
```

<!-- Source EN PDF p.14, block 105 -->

3\。 RK のツールを使用して KEY をフラッシュする場合、ファイルは .skf 形式にパッケージ化され、./rxkeys/hdcpkeys?-?/ ディレクトリに保存される必要があります。フラッシュに RK のツールが必要ない場合は、ここで「n」を選択できます。

<!-- Source EN PDF p.14, block 106 -->

```text
Do want to pack these keys to .skf file? [y/n]:
y
10 file packed to ./rxkeys/hdcpkeys1-10/hdcprxkeys1-10.skf
```

<!-- Source EN PDF p.14, block 107 -->

HDCP2.3受信機のキーの書き込み

<!-- Source EN PDF p.14, block 108 -->

1\. hdcp2_hdmi.fwをデバイス/ロックチップ/ rk3588/プロジェクトディレクトリに置き、コンパイル中にvendor/firmware/hdcp2_hdmi.fwにコピーされます。

<!-- Source EN PDF p.15, block 109 -->

2\。 RKDevInfoTool.exe ツールを使用し、HDCP2X_HDMIRX を選択して生成された hdcprxkeys1-10.skf をインポートし、フラッシュ用のローダー モードに入ります。 1 つのキーを書き込みさせた後、ツールは自動的に書き込みを待つ次のキーに進みます。

<!-- Source EN PDF p.15, block 110 -->

3\. HDCP2.3キーはAES暗号化を必要としませんので、「RK3588」と「hdcp2x hdmirx」のみがここで選択する必要があります。

<!-- Source EN PDF p.15, block 111 -->

![ソース技術図 - PDF 15](/assets/localized/figures/en/08d6daa794734ae41ae1.webp)

<!-- Source EN PDF p.15, block 112 -->

hdcp2_rx_txサービス

<!-- Source EN PDF p.15, block 113 -->

起動時に自動的にサービスを読み込む。認証例外が発生した場合は、対応するログを表示するには、logcat \| grep HDCP2を使うことができます。

<!-- Source EN PDF p.15, block 114 -->

### 4.2 HDMITX {#42-hdmitx}

<!-- Source EN PDF p.15, block 115 -->

#### 4.2.1 dts の設定 {#421-dts-configuration}

<!-- Source EN PDF p.15, block 116 -->

HDMITX と HDMIRX は共通の HDCP モジュールを共有します。 HDCP 2.3 を有効にすると、デフォルトで HDCP 1.4 も有効になります。

<!-- Source EN PDF p.15, block 117 -->

```text
&hdcp1 {
    status = "okay";
};
```

<!-- Source EN PDF p.15, block 118 -->

エンコーダHDMIは、《Rockchip_Developer_Guide_HDMI_CN》を参照します。

<!-- Source EN PDF p.16, block 119 -->

#### 4.2.2 ファームウェアとブートサービスのパッケージ化 {#422-packaging-firmware-and-boot-services}

<!-- Source EN PDF p.16, block 120 -->

DWC_HDCP2_BASE_ESM_FirmwareをLinux環境に解凍し、hdcp_transmitter.binをrootディレクトリとツール/ディレクトリにコピーします。HDMI RXのサポートが必要な場合は、hdcp_receivers.binも同じディレクトリにコピーする必要があります。

<!-- Source EN PDF p.16, block 121 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_receivers.bin .
cp ../hdcp_receivers.bin tools/
```

<!-- Source EN PDF p.16, block 122 -->

ファームウェアとTX KEYをパッケージ化し、build_rockchip_fw.shスクリプトを実行します。

<!-- Source EN PDF p.16, block 123 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$ ./build_rockchip_fw.sh
```

<!-- Source EN PDF p.16, block 124 -->

パッケージ化プロセスには、入力を求めるいくつかのステップがあります。

<!-- Source EN PDF p.16, block 125 -->

ファームウェアの種類を選択します。HDMI TX/RX の両方をサポートする場合は、HDMIRX と HDMITX の両方で 1 ビルドファームウェアを選択します。HDMITX のみをサポートする場合は、2 ビルドのファームウェアを HDMITX だけを選択します。最終生成ファームウェアは ./firmware/hdpc2_hdmi.fw になります。

<!-- Source EN PDF p.16, block 126 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 2
```

<!-- Source EN PDF p.16, block 127 -->

hdcp2_rx_txサービス

<!-- Source EN PDF p.16, block 128 -->

起動時に自動的にサービスを読み込む。認証例外が発生した場合は、対応するログを表示するには、logcat \| grep HDCP2を使うことができます。

<!-- Source EN PDF p.16, block 129 -->

### 4.3 DPTX {#43-dptx}

<!-- Source EN PDF p.16, block 130 -->

#### 4.3.1 dts の設定 {#431-dts-configuration}

<!-- Source EN PDF p.16, block 131 -->

DPTXはHDCP0モジュールを使用して、HDCP2.3機能を有効にします。

<!-- Source EN PDF p.16, block 132 -->

```text
&hdcp0 {
    status = "okay";
};
```

<!-- Source EN PDF p.16, block 133 -->

HDCP2.3 を有効化することで、デフォルトで HDCP1.4 を有効にします。

<!-- Source EN PDF p.17, block 134 -->

#### 4.3.2 ファームウェアとブートサービスのパッケージ化 {#432-packaging-firmware-and-boot-services}

<!-- Source EN PDF p.17, block 135 -->

DWC_HDCP2_BASE_ESM_FirmwareをLinux環境に解凍し、hdcp_transmitter.binをrootディレクトリとツール/ディレクトリにコピーします。

<!-- Source EN PDF p.17, block 136 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$
cp ../hdcp_receivers.bin .
cp ../hdcp_receivers.bin tools/
```

<!-- Source EN PDF p.17, block 137 -->

ファームウェアとTX KEYをパッケージ化し、build_rockchip_fw.shスクリプトを実行します。

<!-- Source EN PDF p.17, block 138 -->

```text
DWC_HDCP2_BASE_ESM_Firmware$ ./build_rockchip_fw.sh
```

<!-- Source EN PDF p.17, block 139 -->

パッケージ化プロセスでは、次の入力を求められます。

<!-- Source EN PDF p.17, block 140 -->

ファームウェアのパッケージングタイプを選択します。3 - DP用のファームウェアをビルドし、./firmware/hdpc2_dp.fwファームウェアを生成します。

<!-- Source EN PDF p.17, block 141 -->

```text
1 -build firmware for both HDMIRX and HDMITX
2 -build firmware for HDMITX only
3 -build firmware for DP
Choose the fw type: 3
```

<!-- Source EN PDF p.17, block 142 -->

Androidシステムでは、hdcp2_dp.fwを/vendor/firmware/hdcp2_dp.fwにコピーするには、ハードウェア/ロックチップ/hdcp2の下に次のパッチを追加できます。

<!-- Source EN PDF p.17, block 143 -->

```text
diff --git a/device.mk b/device.mk
index 6d6c328..d7ba0a2 100644
--- a/device.mk
+++ b/device.mk
@@ -82,6 +82,12 @@ ifeq ($(strip $(USE_PRODUCT_HDCP2_HDMI_FW)), true)
         $(LOCAL_PATH)/hdcp2_hdmi.fw:vendor/firmware/hdcp2_hdmi.fw
 endif
+USE_PRODUCT_HDCP2_DP_FW := $(shell test -f $(LOCAL_PATH)/hdcp2_dp.fw && echo true)
+ifeq ($(strip $(USE_PRODUCT_HDCP2_DP_FW)), true)
+ PRODUCT_COPY_FILES += \
+ $(LOCAL_PATH)/hdcp2_dp.fw:vendor/firmware/hdcp2_dp.fw
+endif
+
 #
 # add Rockchip properties here
 #
```

<!-- Source EN PDF p.17, block 144 -->

hdcp2_dp.fwをデバイス/ロックチップ/ rk3588/プロジェクトディレクトリに置きます。コンパイル時に /vendor/firmware/hdcp2_dp.fw にコピーされます。

<!-- Source EN PDF p.17, block 145 -->

Linux システムの場合、hdcp2_dp.fw を /system/etc/firmware/hdcp2_dp.fw にコピーします。

<!-- Source EN PDF p.17, block 146 -->

hdcp2_rx_txサービス

<!-- Source EN PDF p.18, block 147 -->

Android システムの場合、次のパッチを hardware/rockchip/hdcp2 に追加する必要があります。

<!-- Source EN PDF p.18, block 148 -->

```text
diff --git a/init.hdcp2-host.rc b/init.hdcp2-host.rc
index 5a9bee8..57eef7e 100644
--- a/init.hdcp2-host.rc
+++ b/init.hdcp2-host.rc
@@ -1,7 +1,14 @@
 #on early-boot
 on post-fs
+ start hdcp2_dp
     start hdcp2_hdmi
+service hdcp2_dp /vendor/bin/hdcp2_tx_rx 0
+ class core
+ oneshot
+ disabled
+ group root system net_admin net_bt
+ capabilities DAC_OVERRIDE
 service hdcp2_hdmi /vendor/bin/hdcp2_tx_rx 1
     class core
```

<!-- Source EN PDF p.18, block 149 -->

システム起動時に自動的にサービスがロードされます。認証異常が発生した場合は、対応するログを表示するために、logcat \| grep HDCP2を使うことができます。

<!-- Source EN PDF p.18, block 150 -->

## 5. .. HDCPステータスチェック {#5-hdcp-status-check}

<!-- Source EN PDF p.18, block 151 -->

### 5.1 HDMIRX {#51-hdmirx}

<!-- Source EN PDF p.18, block 152 -->

```text
cat /sys/class/misc/hdmirx_hdcp/status
```

<!-- Source EN PDF p.18, block 153 -->

```text
HDCP Disable: HDCP is not enabled
HDCP1.4: Authenticated start: during authentication process
HDCP1.4: Authentication success: Authentication successful
HDCP1.4: Authentication failed: Authentication failed
HDCP1.4: Unknown status: Unknown status
```

<!-- Source EN PDF p.18, block 154 -->

```text
HDCP Disable: HDCP is not enabled
HDCP2.3: Authentication success: Authentication successful
HDCP2.3: Authenticated failed: Authentication failed
HDCP2.3: No dectypted: Source end did not enable HDCP2.x
```

<!-- Source EN PDF p.18, block 155 -->

ソースが HDCP 暗号化を有効にしていない、または信号ソースに接続していません:

<!-- Source EN PDF p.19, block 156 -->

```text
HDCP2.3: No dectypted
HDCP1.4: Unknown status
```

<!-- Source EN PDF p.19, block 157 -->

### 5.2 HDMITX {#52-hdmitx}

<!-- Source EN PDF p.19, block 158 -->

HDMITX ステータスは、DRM プロパティから確認する必要があります。 プロパティを表示している例

<!-- Source EN PDF p.19, block 159 -->

modetest -c コマンド:

<!-- Source EN PDF p.19, block 160 -->

```text
---------------------------------------------------------------------
Content Protection:
                flags: enum
                enums: Undesired=0 Desired=1 Enabled=2
                value: 2
Undesired: Disable HDCP.
Desired: Enable HDCP.
Enabled: HDCP has been enabled and authenticated successfully.
---------------------------------------------------------------------
HDCP Content Type:
                flags: enum
                enums: HDCP Type0=0 HDCP Type1=1
                value: 0
HDCP Type0: If either HDCP 1.4 or HDCP 2.3 authentication succeeds at any level, normal
video output is permitted.
HDCP Type1: Must be successfully authenticated with HDCP2.3 to output a normal display.
Note: The current version of the driver does not actually support this feature. By default,
any level of successful authentication can output normally, so no configuration is required.
---------------------------------------------------------------------
hdcp_encrypted:
                flags: range
                values: 0 2
                value: 2
HDCP Authentication Level:
    0: HDCP unauthorized.
    1: hdcp1.4.
    2: hdcp2.3.
---------------------------------------------------------------------
```

<!-- Source EN PDF p.19, block 161 -->

### 5.3 DPTX {#53-dptx}

<!-- Source EN PDF p.19, block 162 -->

視聴方法はHDMITXと同じです。

<!-- Source EN PDF p.20, block 163 -->

## 6. .. 共通課題分析 {#6-common-issues-analysis}

<!-- Source EN PDF p.20, block 164 -->

### 6.1 hdcp2_tx_rxの初期化の失敗 {#61-hdcp2_tx_rx-initialization-failure}

<!-- Source EN PDF p.20, block 165 -->

ログを表示:

<!-- Source EN PDF p.20, block 166 -->

```text
logcat | grep HDCP
```

<!-- Source EN PDF p.20, block 167 -->

```text
Failed to open firmware file [vendor/firmware/hdcp2_hdmi.fw] // indicating the firmware was
not imported
```

<!-- Source EN PDF p.20, block 168 -->

```text
Failed to open firmware driver /dev/hl_dev1 // indicating the hdcp driver is not loaded. The
DTS needs to enable the corresponding hdcp1 node.
```

<!-- Source EN PDF p.20, block 169 -->

```text
07-14 10:53:17.033 2042 2042 D HDCP2 : hdcp2 version v3.0
07-14 10:53:17.033 2042 2042 D HDCP2 : HDCP Port: 1
07-14 10:53:17.034 2042 2042 D HDCP2 : Firmware: [1]
07-14 10:53:17.034 2042 2042 D HDCP2 : 223664 bytes
07-14 10:53:17.034 2042 2042 D HDCP2 : check rx key ok
07-14 10:53:17.034 2042 2042 D HDCP2 : rxkey read from vendor success, rxkey_len = 1000
07-14 10:53:17.034 2042 2042 D HDCP2 : Host Library version V0201
07-14 10:53:17.035 2042 2042 D HDCP2 : Exiting with err=1
```

<!-- Source EN PDF p.20, block 170 -->

プログラムがエラー メッセージなしで直接終了した場合は、プログラムを手動で実行して、対応するエラーを確認できます。

<!-- Source EN PDF p.20, block 171 -->

```text
console:/ # ./vendor/bin/hdcp2_tx_rx 1 &
[1] 2799
console:/ # device name = /dev/hl_dev1
<INFO> [external/hdcp/host_library/core_lib/host_lib_core.c:1199] [PID:2799] hlInst->driver->instance [0xee2401d0]
<INFO> [external/hdcp/host_library/core_lib/host_lib_core.c:1200] [PID:2799] hlInst->driver
[0xff8088f0:223664]
<WARN> [external/hdcp/host_library/core_lib/host_lib_core.c:1206] [PID:2799] Error in
file:external/hdcp/host_library/core_lib/host_lib_core.c, functio]
<ERROR> [external/hdcp/host_library/core_lib/host_lib_core.c:137] [PID:2799]
hostlib_init_mem failed
Failed HLC_Initialize, error -6
The logs of this type are caused by firmware packaging issues, which may be due to incorrect
KEY, improper DUK/PKf configuration, or incorrect packaging method. Refer to [HDCP 2.3
Firmware Packaging Instruction].
```

<!-- Source EN PDF p.20, block 172 -->

```text
HLC_HDCPRX_LoadRxDwb failed // Indicates RX KEY is incorrect
```

<!-- Source EN PDF p.21, block 173 -->

### 6.2 HDMIRX の抜き差し後に黒い画面または緑色の画面が回復できない {#62-hdmirx-black-screen-or-green-screen-unrecoverable-after-unplug-and-plug}

<!-- Source EN PDF p.21, block 175 -->

dts で hdcp2x-enable が有効になっているかどうかを最初に確認します。 実行中の cat /sys/class/misc/hdmirx_hdcp/enable で値を確認してください。

<!-- Source EN PDF p.21, block 176 -->

hdcp2x-enableが有効になっている場合、hdcp2_tx_rxサービスはロードされなければなりません。そうしないと、黒い画面や緑色の画面が生じることがあります。これを確認することができます logcat \| grep HDCP2 を実行することによって。

<!-- Source EN PDF p.21, block 177 -->

hdcp2_tx_rxが既にロードされている場合は、異常終了かどうか確認する必要があります。また、logcat \| grep HDCP2 を使用して検証します。

<!-- Source EN PDF p.21, block 178 -->

echo 0 > /sys/class/misc/hdmirx_hdcp/enableは、上記の問題を確認する後、通常の動作を再開します。

<!-- Source EN PDF p.21, block 179 -->

### 6.3 同時に、HDCP2.3をHDMITX + HDMIRXの解凍時、TXは歪んだスクリーンを点滅させる {#63-simultaneously-enabling-hdcp23-on-hdmitx--hdmirx-when-unplugging-rx-tx-flashes-a-distorted-screen}

<!-- Source EN PDF p.21, block 180 -->

HDMIRXとHDMITXは、HDCP2.3コントローラーを共有しているため、プレビュー中にRXをunpluggingがコントローラーをリセットし、HDCP2.3コントローラの異常を引き起こします。 コントローラの異常を検出すると、hdcp2_tx_rxは、再初期化を行い、ショートスクリーンアーティファクトを引き起こします。 TXとRXの両方でHDCP2.3を有効にしないことをお勧めします。

{% endraw %}

