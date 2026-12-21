---
title: 'Rockchip Crypto と HWRNG: ドライバー、librkcrypto API、およびパフォーマンス'
description: 'Rockchip Crypto V1/V2/V3/V4/CE および HWRNG の完全なリファレンス: カーネル構成、DTS、librkcrypto 構造と API、ソース パフォーマンス テストと制限事項。'
translation_key: 036-rockchip-crypto-hwrng
slug: 036-rockchip-crypto-hwrng
lang: ja
date: '2026-10-16'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- 暗号
- HWRNG
- librkcrypto
- RK3588
- RK3576
keywords: ArmSoM Rockchip 暗号 HWRNG librkcrypto RK3588 RK3576
excerpt: 'Rockchip Crypto V1/V2/V3/V4/CE および HWRNG の完全なリファレンス: カーネル構成、DTS、librkcrypto 構造と API、ソース パフォーマンス テストと制限事項。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Crypto と HWRNG: ドライバー、librkcrypto API、およびパフォーマンス

これは、Rockchip V1.4.2ドキュメントから派生するプラットフォームリファレンスで、ArmSoMハードウェア検証レポートではなく、すべてのボード上のサポートの約束です。 ソースは、RK3588とRK3576を含むSoCをカバーしています。 実際のArmSoMボード、SDK/BSPブランチ、カーネル構成、TEE/OTP可用性とアルゴリズム選択を確認します。 ソースリストカーネル4.19/5.10/6.1コミットに依存します。 これらの組み合わせは変更できません。 ボードの適応は、元々に変わりません。

中国語の記事は、49 ページの中国語の PDF に続きます。この英語の記事は 52 ページの英語の PDF に続き、ロシア語が英語のテキストを翻訳しています。どちらのソースも V1.4.2 ですが、ローカルな違いはインラインおよび [編集ノート](/docs/rockchip-crypto-hwrng/EDITORIAL-NOTES.md) で特定されています。すべての技術的な章、例、パラメータ、および図は保持されます。表紙の日付、分類、法的/連絡事項、対象読者、および改訂履歴は省略されています。元のコードのコメントは保持されます。

**運用上のリスク:** OTP 書き込みおよび読み取りロックは元に戻せない可能性があり、他の OTP 領域に影響を与える可能性があります。 API の例はソース資料のみです。プログラミング、ロック、暗号化テストは実行されませんでした。まず、正確な SoC TRM、OTP/TEE ガイド、および SDK 実装を確認してください。すべてのパフォーマンス数値は Rockchip ソースの例であり、ArmSoM の測定値ではありません。公式プラットフォームのリソース: [ArmSoM ドキュメント](https://docs.armsom.org/)、[Rockchip Linux](https://github.com/rockchip-linux)。

ソースの序文から保持される技術範囲: Rockchip Crypto および HWRNG(TRNG) ドライバーおよび上位層アプリケーション開発。以下はソース製品とバージョンの表であり、ArmSoM ボードの互換性を保証するものではありません。

| チップセット名 | カーネルのバージョン |
|---|---|
| 暗号化 IP を備えたすべての Rockchip チップ | Linux 4.19 |
| 暗号化 IP を備えたすべての Rockchip チップ | Linux 5.10 |
| 暗号化 IP を備えたすべての Rockchip チップ | Linux 6.1 |

<!-- Source EN PDF p.7, block 0 -->

## 1. . プロフィール {#1-overview}

<!-- Source EN PDF p.7, block 1 -->

CRYPTO: 現在、RK プラットフォームには、CRYPTO V1/V2/V3/V4/CE を含む 5 つのバージョンの CRYPTO IP があります。 V1 は以前の IP であり、サポートされるアルゴリズムと機能が少なくなります。そのため、CRYPTO V2 の IP コアは再設計され、V2 をベースにして一連の機能強化とアップデートが行われました。V2/V3/V4 は基本生成機能との完全な互換性があり、V3 は V2 をベースにしてマルチスレッド スイッチングのサポートを追加し、V4 は V3 をベースにして CRYPTO IP コアの再利用と IP チップ面積の削減を実現しました。

<!-- Source EN PDF p.7, block 2 -->

RKCE はオリジナルのコンピューティング コア上にあり、レジスタと呼び出しモードを再設計しています。ドライバーは V2/V3/V4 と完全に互換性がないため、新しいドライバーを書き直します。

<!-- Source EN PDF p.7, block 3 -->

TRNG: チッププラットフォームのハードウェアのランダムな数モジュールのほとんどは、CRYPTO IP (CRYPTO V1 と CRYPTO V2 を含む) に存在しました。 RK356x、HWRNG (TRNG) から始まる別のハードウェアモジュールです。

<!-- Source EN PDF p.7, block 4 -->

### 1.1 暗号化 v1 {#11-crypto-v1}

<!-- Source EN PDF p.7, block 5 -->

| アルゴリズム | 説明 |
|---|---|
| DES/TDES | DES/3DES (ECB および CBC チェーン モード) をサポート |
| AES | AES 128/192/256 ビットキーモード、ECB/CBC/CTR/XTS チェーンモードをサポート |
| HASH | SHA1/SHA256/MD5 (ハードウェア パディングと) HASH機能をサポート |
| RSA | PKA 512/1024/2048ビット Expの変調器(RK3126、RK3128、RK3288、およびRK3368は支えられません) |
| TRNG | 256 ビット真の乱数ジェネレーター (TRNG) をサポート |


> ソースの違い: 中国語の§1.1 では TDES EEE/EDE が追加でリストされており、§1.2 では TDES を EDE に制限しています。これらの制限は英語の表には完全に記載されていません。正確な IP と SDK を確認します。



<!-- Source EN PDF p.8, block 9 -->

### 1.2 暗号化 v2 {#12-crypto-v2}

<!-- Source EN PDF p.8, block 11 -->

| アルゴリズム | 説明 |
|---|---|
| DES/TDES | ECB/CBC/OFB/CFB モードをサポートします。 |
| AES | ECB/CBC/OFB/CFB/CTR/CTS/XTS/CCM/GCM/CBC-MAC/CMAC モードをサポートします。 |
| SM4 | ECB/CBC/OFB/CFB/CTR/CTS/XTS/CCM/GCM/CBC-MAC/CMACモードを支えて下さい。(SM4は任意です) |
| HASH | サポート MD5/SHA1/SHA224/SHA256/SHA384/SHA512/SM3/SHA512-224/SHA512-256 ハードウェア パディングと。 (SM3は任意です) |
| HMAC | SHA-1、SHA-256、SHA-512、MD5、SM3のハードウェアパディングのサポート。 (SM3は任意です) |
| RSA/ECC | RSA/ECC/SM2 の 4096 ビット PKA の数学操作までサポートして下さい。 |
| TRNG | 256 ビット真の乱数ジェネレーター (TRNG) をサポート |


> ソースの違い: 中国語の§1.1 では TDES EEE/EDE が追加でリストされており、§1.2 では TDES を EDE に制限しています。これらの制限は英語の表には完全に記載されていません。正確な IP と SDK を確認します。



<!-- Source EN PDF p.8, block 15 -->

### 1.3 暗号化 v3 {#13-crypto-v3}

<!-- Source EN PDF p.8, block 16 -->

暗号V2アルゴリズムに基づいて、暗号化V3はマルチスレッドサポートを追加します。Cirpto V3プラットフォームは、RV1106以来、サポートされているアルゴリズムを自動的に識別できるようにしました。そのため、識別子として「ロックチップ、暗号化v3」を使用します。

<!-- Source EN PDF p.8, block 17 -->

### 1.4 暗号化 v4 {#14-crypto-v4}

<!-- Source EN PDF p.8, block 18 -->

crypto v3 アルゴリズムに基づいて、いくつかの最適化が行われます。 IP ドライバーと crypto v3 を使用すると、通常の再利用コードと互換性を持たせることができます。この互換性では、識別子として「rockchip,crypto-v4」を一律に使用します。

<!-- Source EN PDF p.8, block 19 -->

### 1.5 暗号通貨 {#15-crypto-ce}

<!-- Source EN PDF p.8, block 20 -->

RKCE はオリジナルのコンピューティング コア上にあり、レジスタと呼び出しモードを再設計しています。ドライバーは V2/V3/V4 と完全に互換性がないため、新しいドライバーを書き直します。この互換性では、識別子として「rockchip,crypto-ce」を一律に使用します。

<!-- Source EN PDF p.8, block 21 -->

### 1.6 チップの暗号化 IP バージョン {#16-the-crypto-ip-version-of-chips}

<!-- Source EN PDF p.8, block 22 -->

チップの暗号化 IP バージョンを以下に示します。

<!-- Source EN PDF p.8, block 23 -->

crypto V1 を使用するプラットフォームは次のとおりです。

<!-- Source EN PDF p.8, block 24 -->

RK3399, RK3288, RK3368, RK3328/RK3228H, RK322x, RK3128, RK1108, RK3126

<!-- Source EN PDF p.9, block 25 -->

crypto V2 を使用するプラットフォームは次のとおりです。

<!-- Source EN PDF p.9, block 26 -->

RK3326/PX30, RK3308, RK1808, RV1126/RV1109, RK2206, RK356x, RK3588

<!-- Source EN PDF p.9, block 27 -->

crypto V3 を使用するプラットフォームは次のとおりです。

<!-- Source EN PDF p.9, block 28 -->

RV1106, RV1103

<!-- Source EN PDF p.9, block 29 -->

crypto V4 を使用するプラットフォームは次のとおりです。

<!-- Source EN PDF p.9, block 30 -->

RK3528, RK3562, RK3503, RK3506, RK3576, RV1103B, RV1106B

<!-- Source EN PDF p.9, block 31 -->

暗号 CE を使用するプラットフォームは次のとおりです。

<!-- Source EN PDF p.9, block 32 -->

RV1126B

<!-- Source EN PDF p.9, block 33 -->

## 2. . ドライバー開発 {#2-driver-development}

<!-- Source EN PDF p.9, block 34 -->

### 2.1 ドライバーコードの説明 {#21-driver-code-description}

<!-- Source EN PDF p.9, block 35 -->

#### 2.1.1 ハードウェア {#211-hwrng}

<!-- Source EN PDF p.9, block 36 -->

暗号化V1 / V2、TRNGV1、RKRNG 4プラットフォームは、HWRNGドライバが比較的単純であるため、同じcファイルで一元化されます。

<!-- Source EN PDF p.9, block 37 -->

ドライバーは特定のチップ モデルを区別せず、「rockchip,cryptov1-rng」および「rockchip,cryptov2-rng」、「rockchip,trngv1」、「rockchip,rkrng」の 4 つの互換性のあるパーティションに応じてのみ区別します。現在、「rockchip,trngv1」と「rockchip,rkrng」は別個の HWRNG モジュールであり、他の 2 つの HWRNG は Crypto モジュールに組み込まれています。

<!-- Source EN PDF p.9, block 38 -->

ドライバーのソースコード: drivers/char/hw_random/rockchip-rng.c

<!-- Source EN PDF p.9, block 39 -->

#### 2.1.2 暗号 {#212-crypto}

<!-- Source EN PDF p.9, block 40 -->

現在のドライバー実装アルゴリズムは次のとおりです。

<!-- Source EN PDF p.9, block 41 -->

暗号化 v1:

<!-- Source EN PDF p.9, block 42 -->

AES: ECB/CBC

<!-- Source EN PDF p.9, block 43 -->

DES/TDES: ECB/CBC

<!-- Source EN PDF p.9, block 44 -->

ハッシュ: SHA1/SHA256/MD5

<!-- Source EN PDF p.9, block 45 -->

crypto v2/v3/v4: (一部のチップセットはすべてのアルゴリズムをサポートしていない場合があります)

<!-- Source EN PDF p.9, block 46 -->

AES: ECB/CBC/OFB/CFB/CTR/GCM

<!-- Source EN PDF p.9, block 47 -->

DES/TDES: ECB/CBC/CFB/OFB

<!-- Source EN PDF p.9, block 48 -->

SM4: ECB/CBC/OFB/OFB/CTR/GCM

<!-- Source EN PDF p.9, block 49 -->

ハッシュタグ: SHA1/SHA256/SHA384/SHA512/MD5/SM3

<!-- Source EN PDF p.10, block 50 -->

HMAC: HMAC_SHA1/HMAC_SHA256/HMAC_SHA512/HMAC_MD5/HMAC_SM3

<!-- Source EN PDF p.10, block 51 -->

RSA: 最大 4096 ビットのキー長をサポートします。

<!-- Source EN PDF p.10, block 52 -->

crypto v2/v3/v4 ハードウェア フル バージョン (次の削除された行のモード ドライバーはまだ実装されていません):

<!-- Source EN PDF p.10, block 53 -->

AES(128/192/256): ECB/CBC/OFB/CFB/CTR/~~XTS/CTS/CCM~~/GCM/~~CBC-MAC/CMAC~~

<!-- Source EN PDF p.10, block 54 -->

SM4: ECB/CBC/OFB/CFB/CTR/~XTS/CCM~~/GCM/~CBC-MAC/CMAC~~

<!-- Source EN PDF p.10, block 55 -->

DES/TDES: ECB/CBC/OFB/CFB

<!-- Source EN PDF p.10, block 56 -->

ハッシュ: MD5/SHA-1/SHA256/SHA512/SM3/SHA224/SHA384/~~SHA512_224/SHA512_384~

<!-- Source EN PDF p.10, block 57 -->

HMAC: SHA-1/SHA-256/SHA-512/MD5/SM3

<!-- Source EN PDF p.10, block 58 -->

RSA: 最大 4096 ビットのキー長をサポートします。

<!-- Source EN PDF p.10, block 59 -->

crypto v2/v3/v4 ハードウェア差異表

<!-- Source EN PDF p.10, block 60 -->

| チップ | AES | DES/TDES | SM3/SM4 | HASH | HMAC | RSA/ECC | 多 - スレッド |
|---|---|---|---|---|---|---|---|
| RK3326/PX30/RK3308 | ✓ | ✓ | × | ✓ | ✓ | RSA | × |
| RK1808 | AES-128 | × | × | SHA-1SHA-224/SHA-256/MD5 | ✓ | RSA | × |
| RV1126/RV1109 | AES-128/AES-256 | ✓ | ✓ | ✓ | ✓ | RSA | × |
| RK2206 | ✓ | ✓ | × | ✓ | ✓ | RSA | × |
| RK3568/RK3588 | ✓ | ✓ | ✓ | ✓ | ✓ | RSA | × |
| RV1106/RV1103 | ✓ | ✓ | × | SHA-1/SHA-224/SHA-256/MD5 | ✓ | RSA | ✓ |
| RK3562 | ✓ | ✓ | × | SHA-1/SHA-224/SHA-256/MD5 | ✓ | RSA | ✓ |
| RK3528 | ✓ | ✓ | ✓ | ✓ | ✓ | RSA | ✓ |
| RK3503/RK3506 | ✓ | × | × | SHA-1/SHA-224/SHA-256/MD5 | ✓ | RSA | ✓ |
| RK3576 | ✓ | ✓ | ✓ | ✓ | ✓ | RSA/ECC/SM2 | ✓ |
| RV1103B/RV1106B | ✓ | ✓ | × | SHA-1/SHA-224/SHA-256/MD5 | ✓ | RSA | ✓ |
| RV1126B | ✓ | × | ✓ | SHA-1/SHA-224/SHA-256/MD5 | ✓ | RSA/ECC/SM2 | ✓ |

<!-- Source EN PDF p.10, block 61 -->

注:

<!-- Source EN PDF p.10, block 62 -->

1\. RK1808 : AESは128bitのみ対応しています。カーネルドライバでは、AESはサポートされていません。

<!-- Source EN PDF p.10, block 63 -->

2\. RV1126/RV1109: AES-192はサポートされていませんので、 AES-192の部分はソフトアルゴリズムでのみ実装できますが、ソフトアルゴリズムはハードアルゴリズムのすべてのモードをサポートすることはできません。 そのため、コード内の構成されたアルゴリズムのリストを変更しないことをお勧めします。

<!-- Source EN PDF p.10, block 64 -->

ドライバーファイルは以下のとおりです。

<!-- Source EN PDF p.10, block 65 -->

```text
drivers/crypto/rockchip/rkcrypto // crypto v1/v2/v3/v4 driver
|-- procfs.c // proc statistics info (clock rate, algo list, etc.)
|-- procfs.h // proc head file
|-- rk_crypto_bignum.c // crypto PKA bignum api
|-- rk_crypto_bignum.h // crypto PKA bignum file
|-- rk_crypto_core.c // linux crypto Driver framework and public interface
|-- rk_crypto_core.h // linux crypto common head file
|-- rk_crypto_ecc.c // crypto v4 ecc/sm2 operation implement
|-- rk_crypto_ecc.h // crypto v4 ecc/sm2 register definition
|-- rk_crypto_ahash_utils.c // ahash common api
|-- rk_crypto_ahash_utils.h // ahash common head file
|-- rk_crypto_skcipher_utils.c // skcipher common api
|-- rk_crypto_skcipher_utils.h // skcipher common head file
|-- rk_crypto_utils.c // crypto common api
|-- rk_crypto_utils.h // crypto common head file
|-- rk_crypto_v1.c // crypto v1 hardware related interface implementation
|-- rk_crypto_v1.h // crypto v1 structure and interface declaration
|-- rk_crypto_v1_skcipher.c // crypto v1 block cipher algorithm implement
|-- rk_crypto_v1_ahash.c // crypto v1 hash algorithm implement
|-- rk_crypto_v1_reg.h // crypto v1 hardware register definition
|-- rk_crypto_v2.c // crypto v2 hardware related interface implementation
|-- rk_crypto_v2.h // crypto v2 structure and interface declaration
|-- rk_crypto_v2_skcipher.c // crypto v2 block cipher algorithm implement
|-- rk_crypto_v2_ahash.c // crypto v2 hash algorithm implement
|-- rk_crypto_v2_akcipher.c // crypto v2 RSA/EC algorithm implement
|-- rk_crypto_v2_pka.c // crypto v2 pka operation implement
|-- rk_crypto_v2_reg.h // crypto v2 hardware register definition
|-- rk_crypto_v3.c // crypto v3/v4 Hardware related interface implementation
|-- rk_crypto_v3.h // crypto v3/v4 Structure and interface declaration
|-- rk_crypto_v3_skcipher.c // crypto v3/v4 block cipher algorithm implement
|-- rk_crypto_v3_ahash.c // crypto v3/v4 hash algorithm implement
|-- rk_crypto_v3_reg.h // crypto v3/v4 hardware register definition
|-- rk_ecdsasignature.asn1 // ecdsa signature asn1 struct definition
`-- rk_sm2signature.asn1 // sm2 signature ans1 struct definition
```

<!-- Source EN PDF p.11, block 67 -->

```text
drivers/crypto/rockchip/rkce // crypto ce driver
|-- rkce_akcipher.c // rkce RSA/EC algorithm implement
|-- rkce_akcipher.h // rkce RSA/EC algorithm define
|-- rkce_bignum.c // rkce PKA bignum api
|-- rkce_bignum.h // rkce PKA bignum file
|-- rkce_buf.c // rkce CMA buffer api
|-- rkce_buf.h // rkce CMA buffer file
|-- rkce_core.c // linux crypto Driver framework and public interface
|-- rkce_core.h // linux crypto common head file
|-- rkce_debug.c // rkce debug api
|-- rkce_debug.h // rkce debug file
|-- rkce_dev.c // rkce crypto algorithm registration
|-- rkce_dev.h // rkce crypto head file
|-- rkce_ecc.c // rkce ecc/sm2 operation
|-- rkce_ecc.h // rkce v4 ecc/sm2 register definition
|-- rkce_ecdsasignature.asn1 // ecdsa signature asn1 struct
|-- rkce_error.h // rkce error code define
|-- rkce_hash.c // rkce hash algorithm implement
|-- rkce_hash.h // rkce hash algorithm define
|-- rkce_monitor.c // monitor thread to prevent computation from stalling
|-- rkce_monitor.h // monitor thread head file
|-- rkce_pka.c // rkce pka operation implement
|-- rkce_pka.h // rkce pka operation define
|-- rkce_reg.h // rkce hardware register
|-- rkce_skcipher.c // rkce block cipher algorithm
|-- rkce_skcipher.h // rkce block cipher define
`-- rkce_sm2signature.asn1 // sm2 signature ans1 struct
```

<!-- Source EN PDF p.12, block 69 -->

### 2.2 ハードウェアを有効にする {#22-enable-hwrng}

<!-- Source EN PDF p.12, block 70 -->

#### 2.2.1 メニュー構成 {#221-menuconfig}

<!-- Source EN PDF p.12, block 71 -->

HWRNG ドライバーはデフォルトでカーネルにコンパイルされ、dts ファイルによってそれを有効にするかどうかが決定されます。

<!-- Source EN PDF p.12, block 72 -->

構成を次の図に示します (赤いマークは、構成パスと構成する必要があるオプションを示します)。

<!-- Source EN PDF p.12, block 73 -->

![ソース技術図 — PDF 12](/docs/rockchip-crypto-hwrng/assets/en-p12-figure1.webp)

<!-- Source EN PDF p.12, block 74 -->

または、configファイルに次のステートメントを追加します。(rockchip_defconfigのデフォルトで設定されています) :

<!-- Source EN PDF p.12, block 75 -->

```text
CONFIG_HW_RANDOM=y
CONFIG_HW_RANDOM_ROCKCHIP=y
```

<!-- Source EN PDF p.12, block 76 -->

#### 2.2.2 dts で rng ノードを有効にする {#222-enable-rng-node-in-dts}

<!-- Source EN PDF p.12, block 77 -->

現時点では、ほとんどのチップの dtsi ファイルは HWRNG ノードで構成されており、以下に示すように、ボードレベルの dts で rng モジュールを有効にするだけで済みます。

<!-- Source EN PDF p.12, block 78 -->

```text
&rng {
    status = "okay";
}
```

<!-- Source EN PDF p.12, block 79 -->

#### 2.2.3 新しいチップ用に rng ノードを追加 {#223-added-rng-node-for-new-chip}

<!-- Source EN PDF p.12, block 80 -->

ほとんどのチップ プラットフォームは rng ノードで構成されています。チップの dtsi が rng ノードで構成されていない場合は、次の操作を実行して構成できます。

<!-- Source EN PDF p.12, block 81 -->

注意:

<!-- Source EN PDF p.13, block 82 -->

1\。 RNG ベース アドレスはチップ TRM に応じて変更する必要があります。 RNG ベース アドレスは CRYPTO ベース アドレスです。

<!-- Source EN PDF p.13, block 83 -->

2\。クロック マクロはプラットフォームごとに異なる場合があります。 dts にエラーがある場合は、以下に示すように、include/dt-bindings/ Clock ディレクトリに移動し、 grep -rn CRYPTO を実行して、対応するクロック マクロ名を見つけることができます。

<!-- Source EN PDF p.13, block 84 -->

```text
troy@inno:~/kernel/include/dt-bindings/clock$ grep -rn CRYPTO
rk3328-cru.h:57:#define SCLK_CRYPTO 59
rk3328-cru.h:206:#define HCLK_CRYPTO_MST 336
rk3328-cru.h:207:#define HCLK_CRYPTO_SLV 337
rk3328-cru.h:284:#define SRST_CRYPTO 68
```

<!-- Source EN PDF p.13, block 85 -->

暗号化 v1:

<!-- Source EN PDF p.13, block 86 -->

```text
rng: rng@ff060000 {
    compatible = "rockchip,cryptov1-rng";
    reg = <0x0 0xff060000 0x0 0x4000>;
    clocks = <&cru SCLK_CRYPTO>, <&cru HCLK_CRYPTO_SLV>;
    clock-names = "clk_crypto", "hclk_crypto";
    assigned-clocks = <&cru SCLK_CRYPTO>, <&cru HCLK_CRYPTO_SLV>;
    assigned-clock-rates = <150000000>, <100000000>;
    status = "disabled";
};
```

<!-- Source EN PDF p.13, block 87 -->

暗号化 v2:

<!-- Source EN PDF p.13, block 88 -->

実際のTRNGは、すべてのクロックに依存する必要はありませんが、hclk_cryptoのみ

<!-- Source EN PDF p.13, block 89 -->

```text
rng: rng@ff500400 {
    compatible = "rockchip,cryptov2-rng";
    reg = <0xff500400 0x80>; # Need to add 0x400 if rng is inside crypto
    clocks = <&cru HCLK_CRYPTO>;
    clock-names = "hclk_crypto";
    power-domains = <&power RV1126_PD_CRYPTO>;
    resets = <&cru SRST_CRYPTO_CORE>;
    reset-names = "reset";
    status = "disabled";
};
```

<!-- Source EN PDF p.13, block 90 -->

trng v1:

<!-- Source EN PDF p.13, block 91 -->

現時点では、RK3588 と RV1106 は、設計中の TRNG モジュールの分割と完全に異なる TRNG V1 のランダムな数モジュールを使用し、ランダムネスを改善します。

<!-- Source EN PDF p.14, block 92 -->

```text
rng: rng@fe378000 {
    compatible = "rockchip,trngv1";
    reg = <0x0 0xfe378000 0x0 0x200>;
    interrupts = <GIC_SPI 400 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&scmi_clk SCMI_HCLK_SECURE_NS>;
    clock-names = "hclk_trng";
    resets = <&scmi_reset SRST_H_TRNG_NS>;
    reset-names = "reset";
    status = "disabled";
};
```

<!-- Source EN PDF p.14, block 93 -->

#### 2.2.4 HWRNG が有効になっていることを確認する {#224-verify-that-hwrng-is-enabled}

<!-- Source EN PDF p.14, block 94 -->

1\。 `cat /sys/devices/virtual/misc/hw_random/rng_current`を実行します。値 `rockchip` は、選択したハードウェア ドライバーを識別します。

<!-- Source EN PDF p.14, block 95 -->

2\。 linux: `cat /dev/hwrng | od -x | head -n 1` を実行すると乱数の行が取得され、実行するたびに乱数の内容が異なります。

<!-- Source EN PDF p.14, block 96 -->

3\。 Android: `cat /dev/hw_random | od -x | head -n 1` を実行すると乱数の行が取得され、実行するたびに乱数の内容が異なります。

<!-- Source EN PDF p.14, block 97 -->

### 2.3 ハードウェア暗号化を有効にする {#23-enable-hardware-crypto}

<!-- Source EN PDF p.14, block 98 -->

現在のドライバー コードは、crypto v1 サポート rk3328、crypto v2 サポート px30 / rv1126 / rk3568 / rk3588、crypto v3 サポート rv1106 です。上記のプラットフォームの場合、config と dts ノードを有効にしてハードウェア暗号化を有効にするだけです。

<!-- Source EN PDF p.14, block 99 -->

RV1106 以降、サポートされている機能はレジスタ情報に反映され、 Crypto V3 は新しいチップに自動的に適応できます。

<!-- Source EN PDF p.14, block 100 -->

#### 2.3.1 メニュー構成 {#231-menuconfig}

<!-- Source EN PDF p.14, block 101 -->

menuconfig の構成後、Rockchip 暗号化ドライバーがカーネルにコンパイルされます。チッププラットフォームの互換性のある ID に応じて、暗号化 IP バージョンが自動的に適応されます。

<!-- Source EN PDF p.14, block 102 -->

CONFIG_CRYPTO_HWが有効になっていることを保証するのちに、ハードウェア暗号化の関連設定項目が表示される。

<!-- Source EN PDF p.15, block 103 -->

![ソース技術図 - PDF 15](/docs/rockchip-crypto-hwrng/assets/en-p15-figure1.webp)

<!-- Source EN PDF p.15, block 104 -->

もしくは、設定ファイルへ次のステートメントを追加します。CONFIG_CRYPTO_DEV_ROCKCHIP_V3は単なる例です。実際のチップの設定に従って変更する必要があります。自動的にプラットフォームを選択されるメニュー設定を使用することをお勧めします。

<!-- Source EN PDF p.15, block 105 -->

```text
CONFIG_CRYPTO_HW=y
CONFIG_CRYPTO_DEV_ROCKCHIP=y
CONFIG_CRYPTO_DEV_ROCKCHIP_V3=y
CONFIG_CRYPTO_DEV_ROCKCHIP_DEV=y
```

<!-- Source EN PDF p.15, block 106 -->

#### 2.3.2 暗号ノード dts を有効にする {#232-enable-crypto-node-dts}

<!-- Source EN PDF p.15, block 107 -->

crypto dts ノードが正しく構成されていることを確認したら、次のようにボードレベルの dts ファイルで暗号モジュールを有効にするだけです。

<!-- Source EN PDF p.15, block 108 -->

```text
&crypto {
    status = "okay";
};
```

<!-- Source EN PDF p.15, block 109 -->

#### 2.3.3 新しいチップ用の暗号ノードを追加 {#233-added-crypto-node-for-new-chip}

<!-- Source EN PDF p.15, block 110 -->

チップ dtsi ファイルに暗号ノードがない場合は、次の手順に従ってサポートを追加します。

<!-- Source EN PDF p.15, block 111 -->

1\. チップ暗号IP V1 / V2 / V3のバージョンを決定します。 RV1106のV3バージョンは、互換性は「ロックチップ、暗号化v3」と決定されています。アルゴリズム調整と機能は、ソフトウェアによって適応されます。

<!-- Source EN PDF p.15, block 112 -->

2\. drivers/crypto/rockchip/rk_crypto_core.cは、algs_name、soc_data、互換性のある情報を追加します。

<!-- Source EN PDF p.15, block 113 -->

```text
/* Add the algorithm information supported by the chip. Px30 belongs to crypto V2. For
the supported algorithms, see crypto_V2_algs */
/* Attention: Crypto_v2_algs is full algorithms supported by crypto V2. */
/* Some chips are trimmed on Crypto V2. For example, RK1808 does not support SHA512
algorithm, so it is necessary to compare TRM to confirm the algorithm supported */
static char *px30_algs_name[] = {
    "ecb(aes)", "cbc(aes)", "xts(aes)",
    "ecb(des)", "cbc(des)",
    "ecb(des3_ede)", "cbc(des3_ede)",
    "sha1", "sha256", "sha512", "md5",
};
/* bind px30_algs_name to px30_soc_data */
static const struct rk_crypto_soc_data px30_soc_data =
    RK_CRYPTO_V2_SOC_DATA_INIT(px30_algs_name, false);
/* bind px30_soc_data to id_table */
static const struct of_device_id crypto_of_id_table[] = {
    /* crypto v2 in belows */
    {
        .compatible = "rockchip,px30-crypto",
        .data = (void *)&px30_soc_data,
    },
    {
        .compatible = "rockchip,rv1126-crypto",
        .data = (void *)&rv1126_soc_data,
    },
    /* crypto v1 in belows */
    {
        .compatible = "rockchip,rk3288-crypto",
        .data = (void *)&rk3288_soc_data,
    },
    { /* sentinel */ }
};
```

<!-- Source EN PDF p.16, block 115 -->

3\. . 新規チップ用の暗号ノードを追加

<!-- Source EN PDF p.16, block 116 -->

注意:

<!-- Source EN PDF p.16, block 117 -->

1 円 チップ TRM に従って CRYPTO の基底アドレスを決定して下さい

<!-- Source EN PDF p.16, block 118 -->

2\。クロック マクロはプラットフォームごとに異なる場合があります。 dts にエラーがある場合は、以下に示すように、include/dt-bindings/ Clock および grep -rn CRYPTO に移動して、対応するクロック マクロ名を見つけることができます。

<!-- Source EN PDF p.16, block 119 -->

```text
troy@inno:~/kernel/include/dt-bindings/clock$ grep -rn CRYPTO
rk3328-cru.h:57:#define SCLK_CRYPTO 59
rk3328-cru.h:206:#define HCLK_CRYPTO_MST 336
rk3328-cru.h:207:#define HCLK_CRYPTO_SLV 337
rk3328-cru.h:284:#define SRST_CRYPTO 68
```

<!-- Source EN PDF p.16, block 120 -->

暗号化 v1:

<!-- Source EN PDF p.17, block 121 -->

```text
crypto: cypto-controller@ff8a0000 { /* crypto base address */
    compatible = "rockchip,rk3288-crypto"; /* platform "rk3399-crypto" */
    reg = <0x0 0xff8a0000 0x0 0x4000>; /* crypto base address */
    interrupts = <GIC_SPI 48 IRQ_TYPE_LEVEL_HIGH>; /* crypto interrupts number */
    clocks = <&cru ACLK_CRYPTO>, <&cru HCLK_CRYPTO>,
             <&cru SCLK_CRYPTO>, <&cru ACLK_DMAC1>;
    clock-names = "aclk", "hclk", "sclk", "apb_pclk";
    resets = <&cru SRST_CRYPTO>;
    reset-names = "crypto-rst";
    status = "disabled";
};
```

<!-- Source EN PDF p.17, block 122 -->

暗号化 v2:

<!-- Source EN PDF p.17, block 123 -->

ほとんどの暗号 V2 チップでは、HWRNG のレジスタ アドレスは暗号の中央にあります。したがって、reg アドレスを設定するときは、暗号化アドレス空間を 2 つの部分に分割する必要があります。最初の部分は CIPHER によって使用されるレジスタであり、2 番目の部分は RSA によって使用されるレジスタです。

<!-- Source EN PDF p.17, block 124 -->

```text
---------------------- reg map ----------------------
| cipher/hash | rng | pka |
-----------------------------------------------------
```

<!-- Source EN PDF p.17, block 125 -->

```text
crypto: crypto@ff500000 { /* crypto base address */
    compatible = "rockchip,rv1126-crypto"; /* modify platform */
    reg = <0xff500000 0x400>, <0xff500480 0x3B80>; /* crypto base address */
    interrupts = <GIC_SPI 3 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cru CLK_CRYPTO_CORE>, <&cru CLK_CRYPTO_PKA>,
    <&cru ACLK_CRYPTO>, <&cru HCLK_CRYPTO>;
    clock-names = "aclk", "hclk", "sclk", "apb_pclk";
    power-domains = <&power RV1126_PD_CRYPTO>;
    resets = <&cru SRST_CRYPTO_CORE>;
    reset-names = "crypto-rst";
    status = "disabled";
};
```

<!-- Source EN PDF p.17, block 126 -->

4\。暗号ノードを有効にする

<!-- Source EN PDF p.17, block 127 -->

```text
&crypto {
    status = "okay";
};
```

<!-- Source EN PDF p.17, block 128 -->

#### 2.3.4 ハードウェア暗号化が有効になっていることを確認する {#234-verify-that-hardware-crypto-is-enabled}

<!-- Source EN PDF p.17, block 130 -->

`cat /proc/crypto | grep rk`を実行して、登録済みのRockchipハードウェアの暗号アルゴリズムを確認します。次の例では、RV1126を使用します。

<!-- Source EN PDF p.17, block 133 -->

```text
driver : pkcs1pad(rsa-rk,sha256)
driver : rsa-rk
driver : hmac-sm3-rk
driver : hmac-md5-rk
driver : hmac-sha512-rk
driver : hmac-sha256-rk
driver : hmac-sha1-rk
driver : sm3-rk
driver : md5-rk
driver : sha512-rk
driver : sha256-rk
driver : sha1-rk
driver : ofb-des3_ede-rk
driver : cfb-des3_ede-rk
driver : cbc-des3_ede-rk
driver : ecb-des3_ede-rk
driver : ofb-des-rk
driver : cfb-des-rk
driver : cbc-des-rk
driver : ecb-des-rk
driver : xts-aes-rk
driver : ctr-aes-rk
driver : cfb-aes-rk
driver : cbc-aes-rk
driver : ecb-aes-rk
driver : xts-sm4-rk
driver : ctr-sm4-rk
driver : ofb-sm4-rk
driver : cfb-sm4-rk
driver : cbc-sm4-rk
driver : ecb-sm4-rk
```

<!-- Source EN PDF p.18, block 135 -->

cat /proc/rkcrypto コマンドを実行すると、Rockchip 暗号化ドライバーに関する情報を表示できます。 (必ず最新のコードに更新してください。古いコードはこの機能をサポートしていません。) 暗号バージョン、クロック周波数、現在利用可能なアルゴリズム、および現在のドライバー動作の統計情報などは、今後も改善および補足され続けます。 (「CRYPTO V3.0.0.0 multi」は、現在のプラットフォームが CRYPTO サポート マルチスレッドをサポートしていることを示します)。

<!-- Source EN PDF p.18, block 136 -->

注: RKCE のプラットフォームは /proc/rkcrypto を生成しません。

<!-- Source EN PDF p.18, block 137 -->

```text
Rockchip Crypto Version: CRYPTO V2.0.0.0
use_soft_aes192 : false
clock info:
        aclk 350000000
        hclk 150000000
        sclk 350000000
        pka 350000000
Valid algorithms:
        CIPHER:
                ecb(sm4)
                cbc(sm4)
                cfb(sm4)
                ofb(sm4)
                ctr(sm4)
                ecb(aes)
                cbc(aes)
                cfb(aes)
                ofb(aes)
                ctr(aes)
                ecb(des)
                cbc(des)
                cfb(des)
                ofb(des)
                ecb(des3_ede)
                cbc(des3_ede)
                cfb(des3_ede)
                ofb(des3_ede)
        AEAD:
                gcm(sm4)
                gcm(aes)
        HASH:
                sha1
                sha224
                sha256
                sha384
                sha512
                md5
                sm3
        HMAC:
                hmac(sha1)
                hmac(sha256)
                hmac(sha512)
                hmac(md5)
                hmac(sm3)
        ASYM:
                rsa
Statistic info:
        busy_cnt : 1
        equeue_cnt : 28764
        dequeue_cnt : 28765
        done_cnt : 310710
        complete_cnt : 28765
        fake_cnt : 0
        irq_cnt : 310710
        timeout_cnt : 0
        error_cnt : 0
        last_error : 0
Crypto queue usage [0/50], ever_max = 1, status: idle
```

<!-- Source EN PDF p.20, block 139 -->

## 3. . ユーザースペース開発 {#3-user-space-development}

<!-- Source EN PDF p.20, block 140 -->

### 3.1 ユーザー空間の hwrng 呼び出し {#31-user-space-invoke-hwrng}

<!-- Source EN PDF p.20, block 141 -->

ユーザー空間が hwrng によって出力された乱数を取得するには 2 つの方法があります。

<!-- Source EN PDF p.20, block 142 -->

カーネルドライバーノードの読み取り

<!-- Source EN PDF p.20, block 143 -->

librkcrypto APIを呼び出す

<!-- Source EN PDF p.20, block 144 -->

注意:

<!-- Source EN PDF p.20, block 145 -->

1\。 hwrng ハードウェア ドライバーが正常に登録された後、エントロピーをカーネル ランダム ドライバーに追加できます。 hwrng によって生成された乱数は、ランダム ドライバーのエントロピー プールに入力されます。カーネルのランダム ドライバーは、暗号化のセキュリティ標準を満たす CSPRNG (Cryptography Secure Pseudo Random Number Generator) です。高品質の乱数を得るには、乱数の /dev/random または /dev/urandom ノードを読み取ることができます。

<!-- Source EN PDF p.20, block 146 -->

#### 3.1.1 カーネルドライバーノードの読み取り {#311-read-kernel-driver-node}

<!-- Source EN PDF p.20, block 147 -->

カーネルが rng モジュールを有効にしている場合、ユーザスペースのノードを読み込み、ランダムな数値を取得できます。Linux は、node /dev/hwrng を読み込み、Android は、node /dev/hw_random を読みます。参照コードは以下の通りです。

<!-- Source EN PDF p.20, block 148 -->

```text
#ifdef ANDROID
#define HWRNG_NODE "/dev/hw_random"
#else
#define HWRNG_NODE "/dev/hwrng"
#endif
RK_RES rk_get_random(uint8_t *data, uint32_t len)
{
        RK_RES res = RK_CRYPTO_SUCCESS;
        int hwrng_fd = -1;
        int read_len = 0;
        hwrng_fd = open(HWRNG_NODE, O_RDONLY, 0);
        if (hwrng_fd < 0) {
                E_TRACE("open %s error!", HWRNG_NODE);
                return RK_CRYPTO_ERR_GENERIC;
        }
        read_len = read(hwrng_fd, data, len);
        if (read_len != len) {
                E_TRACE("read %s error!", HWRNG_NODE);
                res = RK_CRYPTO_ERR_GENERIC;
        }
        close(hwrng_fd);
        return res;
}
```

<!-- Source EN PDF p.21, block 150 -->

#### 3.1.2 librkcrypto API の呼び出し {#312-invoke-librkcrypto-api}

<!-- Source EN PDF p.21, block 151 -->

API の説明: rk_get_random を参照して下さい。

<!-- Source EN PDF p.21, block 152 -->

### 3.2 ユーザー空間によるハードウェア暗号化の呼び出し {#32-user-space-invoke-hardware-crypto}

<!-- Source EN PDF p.21, block 153 -->

ユーザー空間は、librkcrypto インターフェースを呼び出してハードウェア暗号モジュールを操作します。このセクションでは、librkcrypto の手順について説明します。

<!-- Source EN PDF p.21, block 154 -->

使用する前に、カーネルでハードウェア暗号化が有効になっていることを確認してください。構成と検証については、§2.3 および §2.3.4 を参照してください。

<!-- Source EN PDF p.21, block 155 -->

#### 3.2.1 適用範囲 {#321-scope-of-application}

<!-- Source EN PDF p.21, block 156 -->

| API | RK3588 | RK356x | RV1109/1126 | その他 |
|---|---|---|---|---|
| rk_crypto_mem_alloc/freeの | ✓ | ✓ | ✓ |  |
| rk_crypto_init/deinitの特長 | ✓ | ✓ | ✓ |  |
| rk_get_random | ✓ | ✓ | ✓ |  |
| rk_hash_init/update/update_virt/final/rk_hash_virt | ✓ | ✓ | ✓ |  |
| rk_cipher_init/crypt/crypt_virt/final | ✓ | ✓ | ✓ |  |
| rk_ae_init/set_aad/set_aad_virt/crypt/crypt_virt/final | ✓ | ✓ | ✓ |  |
| rk_rsa_pub_encrypt/priv_decrypt/priv_encrypt/pub_decrypt | ✓ | ✓ | ✓ |  |
| rk_rsa_sign/verify の特長 | ✓ | ✓ | ✓ |  |
| rk_ec_verify | × | × | × | RK3576 |
| rk_write_oem_otp_key | ✓ | ✓ | ✓ |  |
| rk_oem_otp_key_is_written | ✓ | ✓ | ✓ |  |
| rk_set_oem_hr_otp_read_lock | ✓ | × | × |  |
| rk_oem_otp_key_cipher | ✓ | ✓ | ✓ |  |
| rk_oem_otp_key_cipher_virt | ✓ | ✓ | ✓ |  |

<!-- Source EN PDF p.22, block 157 -->

#### 3.2.2 バージョンの依存関係 {#322-version-dependencies}

<!-- Source EN PDF p.22, block 158 -->

##### 3.2.2.1 V1.3.0 {#3221-v130}

<!-- Source EN PDF p.22, block 159 -->

Librkcrypto V1.3.0 ライブラリは、次のカーネルのコミットポイントに依存します。 現在、新しいチップは、主にカーネル6.1コアに ECC/SM2 機能 (RK3576 など) をサポートするのみです。

<!-- Source EN PDF p.22, block 160 -->

1\。カーネル6.1

<!-- Source EN PDF p.22, block 161 -->

```text
commit 3b667c194bcbb60c1087afc54094d585d965f493
Author: Lin Jinhan <troy.lin@rock-chips.com>
Date: Thu Oct 10 17:32:29 2024 +0800
    crypto: rockchip: cryptodev: add ec verify support
    Signed-off-by: Lin Jinhan <troy.lin@rock-chips.com>
    Change-Id: If5372d28643b16c16c86448292887a011c3d9900
```

<!-- Source EN PDF p.22, block 162 -->

##### 3.2.2.2 V1.2.0 {#3222-v120}

<!-- Source EN PDF p.22, block 163 -->

Librkcrypto V1.2.0 ライブラリ関数は、次のカーネル コミット ポイントに依存します。カーネル暗号化ドライバーが次のコミット ポイントに更新されていない場合、一部の機能が使用できなくなる可能性があります。

<!-- Source EN PDF p.22, block 164 -->

1\。カーネル4.19

<!-- Source EN PDF p.22, block 165 -->

```text
commit c255a0aa097afbf7f28e3c0770c5ab778e5616b2
Author: Lin Jinhan <troy.lin@rock-chips.com>
Date: Tue Sep 13 17:20:46 2022 +0800
    crypto: rockchip: rk3326/px30 add aes gcm support
    Signed-off-by: Lin Jinhan <troy.lin@rock-chips.com>
    Change-Id: I75949554d4f573c63092841eef76765a69cc6b24
```

<!-- Source EN PDF p.22, block 166 -->

2\。カーネル5.10

<!-- Source EN PDF p.22, block 167 -->

```text
commit 47e85085826daf6401265b803ac9ac7116ae6bb4
Author: Lin Jinhan <troy.lin@rock-chips.com>
Date: Tue Sep 13 17:20:46 2022 +0800
    crypto: rockchip: rk3326/px30 add aes gcm support
    Signed-off-by: Lin Jinhan <troy.lin@rock-chips.com>
    Change-Id: I75949554d4f573c63092841eef76765a69cc6b24
```

<!-- Source EN PDF p.23, block 168 -->

#### 3.2.3 注意 {#323-attention}

<!-- Source EN PDF p.23, block 169 -->

対称アルゴリズムの入力データ長は、選択したアルゴリズムおよびモードのデータ長と一致する必要があります。たとえば、ECB と CBC はブロック アライメントを必要としますが、CTS と CTR はデータ長アライメントを必要としません。 API にはパディングはありません。

<!-- Source EN PDF p.23, block 170 -->

計算されたデータの量がかなり大きい場合、dma_fd を介してデータを送信するアルゴリズムインターフェイスは効率を改善するために推奨されます。 暗号化は 4G までの連続した物理的なアドレスのみをサポートしているため、dma の fd によって割り当てられたバッファは、物理的に 4G (CMA) までのアドレスを連結する必要があります。 これは、librkcrypto が提供する rk_crypto_mem インターフェイスを使用して割り当てられるか、または RMdma のようなメモリアロケーションを使用して自分自身で割り当てられます。

<!-- Source EN PDF p.23, block 171 -->

CMA 構成: 暗号化は、最大 4G までの CMA アドレスへのアクセスのみをサポートします。デバイスが 4G を超えるメモリを使用する場合は、dts で CMA 設定を変更する必要があります。それ以外の場合、rk_crypto_mem は正常に割り当てられますが、割り当てられたメモリは使用できません。以下では、rk3588-android.dtsi プラットフォームを例に挙げます。前述のコマンドで、0x10000000 は CMA の開始アドレス (256MB、値を変更しないでください) を示し、0x00800000 は CMA のサイズを示します。必要に応じて値を変更できます。 CMA の詳細については、ドキュメント `Rockchip_Developer_Guide_Linux_CMA_CN` を参照してください。

<!-- Source EN PDF p.23, block 172 -->

```text
--- a/arch/arm64/boot/dts/rockchip/rk3588-android.dtsi
+++ b/arch/arm64/boot/dts/rockchip/rk3588-android.dtsi
@@ -70,7 +70,8 @@
                cma {
                          compatible = "shared-dma-pool";
                          reusable;
  - size = <0x0 (8 * 0x100000)>;
  + //size = <0x0 (8 * 0x100000)>;
  + reg = <0x0 0x10000000 0x0 0x00800000>;
                          linux,cma-default;
                  };
```

<!-- Source EN PDF p.23, block 173 -->

以下のインターフェースを使用する前に、TEE 機能が利用可能であることを確認してください。詳細は`Rockchip_Developer_Guide_TEE_SDK_CN`をご覧ください。

<!-- Source EN PDF p.23, block 174 -->

rk_write_oem_otp_key

<!-- Source EN PDF p.23, block 175 -->

rk_oem_otp_key_is_written

<!-- Source EN PDF p.23, block 176 -->

rk_set_oem_hr_otp_read_lock

<!-- Source EN PDF p.23, block 177 -->

rk_oem_otp_key_cipher

<!-- Source EN PDF p.23, block 178 -->

rk_oem_otp_key_cipher_virt

<!-- Source EN PDF p.23, block 179 -->

rk_set_oem_hr_otp_read_lock: key_id が RK_OEM_OTP_KEY0/1/2 に設定されている場合、設定が成功した後に他の OTP 領域の属性が影響されます。例えば、一部の OTP 地域は不利になる、`Rockchip_Developer_Guide_OTP_CN` ドキュメントを参照してください。したがって、RK_OEM_OTP_KEY3 をお勧めします。

<!-- Source EN PDF p.23, block 180 -->

rk_oem_otp_key_cipher_virt: サポートされている最大レン値は、TEEの共有メモリによって影響を受けており、このインターフェイスが使用される前にTEE共有メモリが占有される場合よりも小さくなる可能性があります。

<!-- Source EN PDF p.24, block 181 -->

#### 3.2.4 データ構造 {#324-data-structure}

<!-- Source EN PDF p.24, block 182 -->

##### 3.2.4.1 rk_crypto_mem {#3241-rk_crypto_mem}

<!-- Source EN PDF p.24, block 183 -->

```text
typedef struct {
    void *vaddr;
    int dma_fd;
    size_t size;
} rk_crypto_mem;
```

<!-- Source EN PDF p.24, block 184 -->

- vaddr - メモリの仮想アドレス

<!-- Source EN PDF p.24, block 185 -->

- dma_fd - dma_fd メモリの

<!-- Source EN PDF p.24, block 186 -->

- size - メモリのサイズ

<!-- Source EN PDF p.24, block 187 -->

##### 3.2.4.2 rk_cipher_config {#3242-rk_cipher_config}

<!-- Source EN PDF p.24, block 188 -->

```text
typedef struct {
        uint32_t algo;
        uint32_t mode;
        uint32_t operation;
        uint8_t key[64];
        uint32_t key_len;
        uint8_t iv[16];
        void *reserved;
} rk_cipher_config;
```

<!-- Source EN PDF p.24, block 189 -->

- algo - アルゴリズムタイプ、RK_CRYPTO_ALGOを参照してください。実際の値範囲は API の説明の対象となります。以下と同じです。

<!-- Source EN PDF p.24, block 190 -->

- モード - アルゴリズムモード、RK_CIPIHER_MODEを参照してください。サポートECB/CBC/CTR/CFB/OFB/モード。

<!-- Source EN PDF p.24, block 191 -->

- 操作 - 暗号化または復号化、RK_CRYPTO_OPERATIONを参照してください。

<!-- Source EN PDF p.24, block 192 -->

- キー - 平文キー。 OTPキー使用時は無効です。

<!-- Source EN PDF p.24, block 193 -->

- key_len - キー長 (単位:バイト)

<!-- Source EN PDF p.24, block 194 -->

- iv - 初期ベクトルはECBモードで有効ではありません。 他のモードでは、rk_cipher_crypt/crypt_virt を実行すれば複数の分節計算のための自動的に iv を更新します

<!-- Source EN PDF p.24, block 195 -->

- 将来の使用のために予約済み

<!-- Source EN PDF p.25, block 196 -->

##### 3.2.4.3 rk_ae_config {#3243-rk_ae_config}

<!-- Source EN PDF p.25, block 197 -->

```text
typedef struct {
        uint32_t algo;
        uint32_t mode;
        uint32_t operation;
        uint8_t key[32];
        uint32_t key_len;
        uint8_t iv[16];
        uint32_t iv_len;
        uint32_t tag_len;
        uint32_t aad_len;
        uint32_t payload_len;
        void *reserved;
} rk_ae_config;
```

<!-- Source EN PDF p.25, block 198 -->

- algo - アルゴリズムタイプ、RK_CRYPTO_ALGOを参照してください。 AES / SM4をサポートしています。

<!-- Source EN PDF p.25, block 199 -->

- モード - アルゴリズムモード、RK_CIPIHER_MODEを参照してください。 GCM / CCMをサポートしています。

<!-- Source EN PDF p.25, block 200 -->

- 操作 - 暗号化または復号化、RK_CRYPTO_OPERATIONを参照してください。

<!-- Source EN PDF p.25, block 201 -->

- キー - 平文キー。 OTPキー使用時は無効です。

<!-- Source EN PDF p.25, block 202 -->

- key_len - キー長 (単位:バイト)

<!-- Source EN PDF p.25, block 203 -->

- iv - 初期ベクトル

<!-- Source EN PDF p.25, block 204 -->

- iv_len - 初期ベクトル長 (単位:バイト)

<!-- Source EN PDF p.25, block 205 -->

- tag_len - タグの長さ(単位:バイト)

<!-- Source EN PDF p.25, block 206 -->

- aad_len - 軸線の長さ(単位:バイト)

<!-- Source EN PDF p.25, block 207 -->

- payload_len - ペイロード長さ(単位:バイト)

<!-- Source EN PDF p.25, block 208 -->

- 将来の使用のために予約済み

<!-- Source EN PDF p.25, block 209 -->

##### 3.2.4.4 rk_hash_config {#3244-rk_hash_config}

<!-- Source EN PDF p.25, block 210 -->

```text
typedef struct {
        uint32_t algo;
        uint8_t *key;
        uint32_t key_len;
} rk_hash_config;
```

<!-- Source EN PDF p.25, block 211 -->

- algo - アルゴリズムタイプ、RK_CRYPTO_ALGOを参照してください。サポートHASH / HMAC。

<!-- Source EN PDF p.25, block 212 -->

- key - ハッシュ MAC のキー、アルゴリズムが HMAC の場合にのみ有効

<!-- Source EN PDF p.25, block 213 -->

- key_len - キー長 (単位:バイト)

<!-- Source EN PDF p.26, block 214 -->

##### 3.2.4.5 rk_rsa_pub_key {#3245-rk_rsa_pub_key}

<!-- Source EN PDF p.26, block 215 -->

```text
typedef struct {
    const uint8_t *n;
    const uint8_t *e;
    uint16_t n_len;
    uint16_t e_len;
} rk_rsa_pub_key;
```

<!-- Source EN PDF p.26, block 216 -->

- n - モジュール、OpenSSL と同じ、ビッグエンディアン モード

<!-- Source EN PDF p.26, block 217 -->

- e - 指数、OpenSSL と同じ、ビッグエンディアン モード

<!-- Source EN PDF p.26, block 218 -->

- n_len - モジュールの長さ

<!-- Source EN PDF p.26, block 219 -->

- e_len - 延長長さ

<!-- Source EN PDF p.26, block 220 -->

##### 3.2.4.6 rk_rsa_pub_key_pack {#3246-rk_rsa_pub_key_pack}

<!-- Source EN PDF p.26, block 221 -->

```text
typedef struct {
    enum RK_RSA_KEY_TYPE key_type;
    rk_rsa_pub_key key;
} rk_rsa_pub_key_pack;
```

<!-- Source EN PDF p.26, block 222 -->

- key_type - キータイプ、RK_RSA_KEY_TYPEを参照してください。サポートプレーンテキストキーとOTP_KEY暗号化暗号キー、librkcryptoは、暗号化されたドライバにキーを渡すと、使用前に、対応するotpキーでそれを復号化します。

<!-- Source EN PDF p.26, block 223 -->

- キー - 公開キー、rk_rsa_pub_key を参照してください。

<!-- Source EN PDF p.26, block 224 -->

##### 3.2.4.7 rk_rsa_priv_key {#3247-rk_rsa_priv_key}

<!-- Source EN PDF p.26, block 225 -->

```text
typedef struct {
    const uint8_t *n;
    const uint8_t *e;
    const uint8_t *d;
    const uint8_t *p;
    const uint8_t *q;
    const uint8_t *dp;
    const uint8_t *dq;
    const uint8_t *qp;
    uint16_t n_len;
    uint16_t e_len;
    uint16_t d_len;
    uint16_t p_len;
    uint16_t q_len;
    uint16_t dp_len;
    uint16_t dq_len;
    uint16_t qp_len;
} rk_rsa_priv_key;
```

<!-- Source EN PDF p.27, block 227 -->

- n - モジュール、OpenSSL と同じ、ビッグエンディアン モード

<!-- Source EN PDF p.27, block 228 -->

- e - 指数、OpenSSL と同じ、ビッグエンディアン モード

<!-- Source EN PDF p.27, block 229 -->

- d - 秘密キー、OpenSSL と同じ、ビッグエンディアン モード

<!-- Source EN PDF p.27, block 230 -->

- p - オプション

<!-- Source EN PDF p.27, block 231 -->

- q - オプション

<!-- Source EN PDF p.27, block 232 -->

- dp - オプション

<!-- Source EN PDF p.27, block 233 -->

- dq - オプション

<!-- Source EN PDF p.27, block 234 -->

- qp - オプション

<!-- Source EN PDF p.27, block 235 -->

- len - 各要素の長さ情報はここでは説明しません

<!-- Source EN PDF p.27, block 236 -->

##### 3.2.4.8 rk_rsa_priv_key_pack {#3248-rk_rsa_priv_key_pack}

<!-- Source EN PDF p.27, block 237 -->

```text
typedef struct {
    enum RK_RSA_KEY_TYPE key_type;
    rk_rsa_priv_key key;
} rk_rsa_priv_key_pack;
```

<!-- Source EN PDF p.27, block 238 -->

- key_type - キータイプ、RK_RSA_KEY_TYPE を参照してください。サポート プレーンテキストキーおよび OTP_KEY は暗号通信キーを暗号化しましたり、librkcrypto は使用の前に復号化される対応するotpのキーとキーを渡します。

<!-- Source EN PDF p.27, block 239 -->

- キー - プライベートキー、rk_rsa_priv_key を参照してください。

<!-- Source EN PDF p.27, block 240 -->

##### 3.2.4.9 rk_ec_pub_key {#3249-rk_ec_pub_key}

<!-- Source EN PDF p.27, block 241 -->

```text
typedef struct {
    uint32_t curve;
    const uint8_t *x;
    const uint8_t *y;
    uint16_t x_len;
    uint16_t y_len;
} rk_ec_pub_key;
```

<!-- Source EN PDF p.27, block 242 -->

- 曲線 - カーブ選択、RK_EC_CURVEを参照してください。、RK_EC_CURVE_SM2 / P192 / P224 / P256など...

<!-- Source EN PDF p.27, block 243 -->

- x - 公開キーの x 座標。OpenSSL、ビッグエンディアン モードと同じ

<!-- Source EN PDF p.27, block 244 -->

- y - 公開キーの y 座標。OpenSSL、ビッグエンディアン モードと同じ

<!-- Source EN PDF p.27, block 245 -->

- x_len - Xデータの長さ

<!-- Source EN PDF p.27, block 246 -->

- y_len - yデータの長さ

<!-- Source EN PDF p.28, block 247 -->

##### 3.2.4.10 rk_ec_pub_key_pack {#32410-rk_ec_pub_key_pack}

<!-- Source EN PDF p.28, block 248 -->

```text
typedef struct {
    enum RK_EC_KEY_TYPE key_type;
    rk_ec_pub_key key;
} rk_ec_pub_key_pack;
```

<!-- Source EN PDF p.28, block 249 -->

- key_type - キータイプ、RK_EC_KEY_TYPE を参照してください。サポート プレーンテキストキーおよび OTP_KEY は暗号通信キーを暗号化しましたり、librkcrypto は使用の前に復号化される対応するotpのキーとキーを渡します。

<!-- Source EN PDF p.28, block 250 -->

- キー - 公開キー、rk_ec_pub_key を参照してください。

<!-- Source EN PDF p.28, block 251 -->

##### 3.2.4.11 rk_ec_priv_key {#32411-rk_ec_priv_key}

<!-- Source EN PDF p.28, block 252 -->

```text
typedef struct {
    uint32_t curve;
    const uint8_t *x;
    const uint8_t *y;
    const uint8_t *d;
    uint16_t x_len;
    uint16_t y_len;
    uint16_t d_len;
} rk_ec_priv_key;
```

<!-- Source EN PDF p.28, block 253 -->

- 曲線 - カーブ選択、RK_EC_CURVEを参照してください。、RK_EC_CURVE_SM2 / P192 / P224 / P256など...

<!-- Source EN PDF p.28, block 254 -->

- x - 公開キーの x 座標。OpenSSL、ビッグエンディアン モードと同じ

<!-- Source EN PDF p.28, block 255 -->

- y - 公開キーの y 座標。OpenSSL、ビッグエンディアン モードと同じ

<!-- Source EN PDF p.28, block 256 -->

- d - 秘密キーの d 値。OpenSSL、ビッグエンディアン モードと同じ

<!-- Source EN PDF p.28, block 257 -->

- x_len - Xデータの長さ

<!-- Source EN PDF p.28, block 258 -->

- y_len - yデータの長さ

<!-- Source EN PDF p.28, block 259 -->

- d_len - dデータの長さ

<!-- Source EN PDF p.28, block 260 -->

##### 3.2.4.12 rk_ec_priv_key_pack {#32412-rk_ec_priv_key_pack}

<!-- Source EN PDF p.28, block 261 -->

```text
typedef struct {
    enum RK_EC_KEY_TYPE key_type;
    rk_ec_priv_key key;
} rk_ec_priv_key_pack;
```

<!-- Source EN PDF p.28, block 262 -->

- key_type - キータイプ、RK_EC_KEY_TYPE を参照してください。サポート プレーンテキストキーおよび OTP_KEY は暗号通信キーを暗号化しましたり、librkcrypto は使用の前に復号化される対応するotpのキーとキーを渡します。

<!-- Source EN PDF p.28, block 263 -->

- キー - プライベートキー、rk_ec_priv_key を参照してください。

<!-- Source EN PDF p.29, block 264 -->

#### 3.2.5 定数 {#325-constant}

<!-- Source EN PDF p.29, block 265 -->

##### 3.2.5.1 RK_CRYPTO_ALGO {#3251-rk_crypto_algo}

<!-- Source EN PDF p.29, block 266 -->

```text
/* crypto algorithm */
enum RK_CRYPTO_ALGO {
        RK_ALGO_CIPHER_TOP = 0x00,
        RK_ALGO_AES,
        RK_ALGO_DES,
        RK_ALGO_TDES,
        RK_ALGO_SM4,
        RK_ALGO_CIPHER_BUTT,
        RK_ALGO_HASH_TOP = 0x10,
        RK_ALGO_MD5,
        RK_ALGO_SHA1,
        RK_ALGO_SHA256,
        RK_ALGO_SHA224,
        RK_ALGO_SHA512,
        RK_ALGO_SHA384,
        RK_ALGO_SHA512_224,
        RK_ALGO_SHA512_256,
        RK_ALGO_SM3,
        RK_ALGO_HASH_BUTT,
        RK_ALGO_HMAC_TOP = 0x20,
        RK_ALGO_HMAC_MD5,
        RK_ALGO_HMAC_SHA1,
        RK_ALGO_HMAC_SHA256,
        RK_ALGO_HMAC_SHA512,
        RK_ALGO_HMAC_SM3,
        RK_ALGO_CMAC_AES,
        RK_ALGO_CBCMAC_AES,
        RK_ALGO_CMAC_SM4,
        RK_ALGO_CBCMAC_SM4,
        RK_ALGO_HMAC_BUTT,
};
```

<!-- Source EN PDF p.30, block 267 -->

##### 3.2.5.2 RK_CIPIHER_MODE {#3252-rk_cipiher_mode}

<!-- Source EN PDF p.30, block 268 -->

```text
/* crypto mode */
enum RK_CIPIHER_MODE {
        RK_CIPHER_MODE_ECB = 0x00,
        RK_CIPHER_MODE_CBC,
        RK_CIPHER_MODE_CTS,
        RK_CIPHER_MODE_CTR,
        RK_CIPHER_MODE_CFB,
        RK_CIPHER_MODE_OFB,
        RK_CIPHER_MODE_XTS,
        RK_CIPHER_MODE_CCM,
        RK_CIPHER_MODE_GCM,
        RK_CIPHER_MODE_BUTT
};
```

<!-- Source EN PDF p.30, block 269 -->

##### 3.2.5.3 RK_OEM_HR_OTP_KEYID {#3253-rk_oem_hr_otp_keyid}

<!-- Source EN PDF p.30, block 270 -->

```text
enum RK_OEM_OTP_KEYID {
        RK_OEM_OTP_KEY0 = 0,
        RK_OEM_OTP_KEY1,
        RK_OEM_OTP_KEY2,
        RK_OEM_OTP_KEY3,
        RK_OEM_OTP_KEY_FW = 10, //key id of fw_encryption_key
        RK_OEM_OTP_KEYMAX
};
```

<!-- Source EN PDF p.30, block 271 -->

##### 3.2.5.4 RK_CRYPTO_OPERATION {#3254-rk_crypto_operation}

<!-- Source EN PDF p.30, block 272 -->

```text
/* Algorithm operation */
#define RK_OP_CIPHER_ENC 1
#define RK_OP_CIPHER_DEC 0
```

<!-- Source EN PDF p.30, block 273 -->

##### 3.2.5.5 RK_RSA_KEY_TYPE {#3255-rk_rsa_key_type}

<!-- Source EN PDF p.30, block 274 -->

```text
enum RK_RSA_KEY_TYPE {
    RK_RSA_KEY_TYPE_PLAIN = 0,
    RK_RSA_KEY_TYPE_KEY0_ENC = RK_OEM_OTP_KEY0 +1,
    RK_RSA_KEY_TYPE_KEY1_ENC,
    RK_RSA_KEY_TYPE_KEY2_ENC,
    RK_RSA_KEY_TYPE_KEY3_ENC,
    RK_RSA_KEY_TYPE_MAX,
};
```

<!-- Source EN PDF p.31, block 275 -->

##### 3.2.5.6 RK_RSA_CRYPT_PADDING {#3256-rk_rsa_crypt_padding}

<!-- Source EN PDF p.31, block 276 -->

```text
enum RK_RSA_CRYPT_PADDING {
    RK_RSA_CRYPT_PADDING_NONE = 0x00, /* without padding */
    RK_RSA_CRYPT_PADDING_BLOCK_TYPE_0, /* PKCS#1 block type 0 padding*/
    RK_RSA_CRYPT_PADDING_BLOCK_TYPE_1, /* PKCS#1 block type 1padding*/
    RK_RSA_CRYPT_PADDING_BLOCK_TYPE_2, /* PKCS#1 block type 2 padding*/
    RK_RSA_CRYPT_PADDING_OAEP_SHA1, /* PKCS#1 RSAES-OAEP-SHA1 padding*/
    RK_RSA_CRYPT_PADDING_OAEP_SHA224, /* PKCS#1 RSAES-OAEP-SHA224 padding*/
    RK_RSA_CRYPT_PADDING_OAEP_SHA256, /* PKCS#1 RSAES-OAEP-SHA256 padding*/
    RK_RSA_CRYPT_PADDING_OAEP_SHA384, /* PKCS#1 RSAES-OAEP-SHA384 padding*/
    RK_RSA_CRYPT_PADDING_OAEP_SHA512, /* PKCS#1 RSAES-OAEP-SHA512 padding*/
    RK_RSA_CRYPT_PADDING_PKCS1_V1_5, /* PKCS#1 RSAES-PKCS1_V1_5 padding*/
};
```

<!-- Source EN PDF p.31, block 277 -->

##### 3.2.5.7 RK_RSA_SIGN_PADDING {#3257-rk_rsa_sign_padding}

<!-- Source EN PDF p.31, block 278 -->

```text
enum RK_RSA_SIGN_PADDING {
    RK_RSA_SIGN_PADDING_PKCS1_V15_SHA1 = 0x100,/* PKCS#1 RSASSA_PKCS1_V15_SHA1 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_V15_SHA224, /* PKCS#1 RSASSA_PKCS1_V15_SHA224 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_V15_SHA256, /* PKCS#1 RSASSA_PKCS1_V15_SHA256 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_V15_SHA384, /* PKCS#1 RSASSA_PKCS1_V15_SHA384 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_V15_SHA512, /* PKCS#1 RSASSA_PKCS1_V15_SHA512 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_PSS_SHA1, /* PKCS#1 RSASSA_PKCS1_PSS_SHA1 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_PSS_SHA224, /* PKCS#1 RSASSA_PKCS1_PSS_SHA224 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_PSS_SHA256, /* PKCS#1 RSASSA_PKCS1_PSS_SHA256 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_PSS_SHA384, /* PKCS#1 RSASSA_PKCS1_PSS_SHA1 signature*/
    RK_RSA_SIGN_PADDING_PKCS1_PSS_SHA512, /* PKCS#1 RSASSA_PKCS1_PSS_SHA256 signature*/
};
```

<!-- Source EN PDF p.31, block 279 -->

##### 3.2.5.8 RK_EC_KEY_TYPE {#3258-rk_ec_key_type}

<!-- Source EN PDF p.31, block 280 -->

```text
enum RK_EC_KEY_TYPE {
    RK_EC_KEY_TYPE_PLAIN = 0,
    RK_EC_KEY_TYPE_KEY0_ENC = RK_OEM_OTP_KEY0 +1,
    RK_EC_KEY_TYPE_KEY1_ENC,
    RK_EC_KEY_TYPE_KEY2_ENC,
    RK_EC_KEY_TYPE_KEY3_ENC,
    RK_EC_KEY_TYPE_MAX,
};
```

<!-- Source EN PDF p.32, block 281 -->

##### 3.2.5.9 RK_EC_CURVE {#3259-rk_ec_curve}

<!-- Source EN PDF p.32, block 282 -->

```text
enum RK_EC_CURVE {
    RK_EC_CURVE_SM2 = 0,
    RK_EC_CURVE_P192,
    RK_EC_CURVE_P224,
    RK_EC_CURVE_P256,
    RK_EC_CURVE_P384,
    RK_EC_CURVE_P521,
};
```

<!-- Source EN PDF p.32, block 283 -->

##### 3.2.5.10 その他の定数 {#32510-other-constants}

<!-- Source EN PDF p.32, block 284 -->

```text
/* Algorithm block length */
#define DES_BLOCK_SIZE 8
#define AES_BLOCK_SIZE 16
#define SM4_BLOCK_SIZE 16
#define SHA1_HASH_SIZE 20
#define SHA224_HASH_SIZE 28
#define SHA256_HASH_SIZE 32
#define SHA384_HASH_SIZE 48
#define SHA512_HASH_SIZE 64
#define MD5_HASH_SIZE 16
#define SM3_HASH_SIZE 32
#define AES_AE_DATA_BLOCK 128
#define MAX_HASH_BLOCK_SIZE 128
#define MAX_TDES_KEY_SIZE 24
#define MAX_AES_KEY_SIZE 32
#define MAX_AE_TAG_SIZE 16
#define RSA_BITS_1024 1024
#define RSA_BITS_2048 2048
#define RSA_BITS_3072 3072
#define RSA_BITS_4096 4096
#define MAX_RSA_KEY_BITS RSA_BITS_4096
#define RK_CRYPTO_MAX_DATA_LEN (1 * 1024 * 1024)
```

<!-- Source EN PDF p.32, block 285 -->

#### 3.2.6 API {#326-api}

<!-- Source EN PDF p.32, block 286 -->

##### 3.2.6.1 データ型 {#3261-data-type}

<!-- Source EN PDF p.32, block 287 -->

```text
typedef uint32_t RK_RES;
typedef uint32_t rk_handle;
```

<!-- Source EN PDF p.33, block 288 -->

##### 3.2.6.2 リターンコード {#3262-return-codes}

<!-- Source EN PDF p.33, block 289 -->

```text
/* API return codes */
#define RK_CRYPTO_SUCCESS 0x00000000
#define RK_CRYPTO_ERR_GENERIC 0xF0000000
#define RK_CRYPTO_ERR_PARAMETER 0xF0000001
#define RK_CRYPTO_ERR_STATE 0xF0000002
#define RK_CRYPTO_ERR_NOT_SUPPORTED 0xF0000003
#define RK_CRYPTO_ERR_OUT_OF_MEMORY 0xF0000004
#define RK_CRYPTO_ERR_ACCESS_DENIED 0xF0000005
#define RK_CRYPTO_ERR_BUSY 0xF0000006
#define RK_CRYPTO_ERR_TIMEOUT 0xF0000007
#define RK_CRYPTO_ERR_UNINITED 0xF0000008
#define RK_CRYPTO_ERR_KEY 0xF0000009
#define RK_CRYPTO_ERR_VERIFY 0xF000000A
#define RK_CRYPTO_ERR_PADDING 0xF000000B
#define RK_CRYPTO_ERR_PADDING_OVERFLOW 0xF000000C
#define RK_CRYPTO_ERR_MAC_INVALID 0xF000000D
```

<!-- Source EN PDF p.33, block 290 -->

##### 3.2.6.3 rk_crypto_mem_alloc {#3263-rk_crypto_mem_alloc}

<!-- Source EN PDF p.33, block 291 -->

```text
rk_crypto_mem *rk_crypto_mem_alloc(size_t size);
```

<!-- Source EN PDF p.33, block 292 -->

機能

<!-- Source EN PDF p.33, block 293 -->

メモリのブロックリクエストに対して、rk_crypto_mem はメモリと dma_fd の仮想アドレスを含む、返されます。

<!-- Source EN PDF p.33, block 294 -->

パラメータ

<!-- Source EN PDF p.33, block 295 -->

- [in] size - 割り当てられるメモリのサイズ

<!-- Source EN PDF p.33, block 296 -->

- [out] メモリ - メモリアドレス情報、rk_crypto_mem を参照してください。

<!-- Source EN PDF p.33, block 297 -->

注意

<!-- Source EN PDF p.33, block 298 -->

1\。最大メモリ サイズは、カーネル CMA バッファ サイズと使用量によって異なります。

<!-- Source EN PDF p.33, block 299 -->

##### 3.2.6.4 rk_crypto_mem_free {#3264-rk_crypto_mem_free}

<!-- Source EN PDF p.33, block 300 -->

```text
void rk_crypto_mem_free(rk_crypto_mem *memory);
```

<!-- Source EN PDF p.33, block 301 -->

機能

<!-- Source EN PDF p.33, block 302 -->

rk_crypto_mem_alloc が割り当てられたメモリを解放して下さい。

<!-- Source EN PDF p.33, block 303 -->

パラメータ

<!-- Source EN PDF p.33, block 304 -->

- [in] メモリ - メモリアドレス情報、rk_crypto_mem を参照してください。

<!-- Source EN PDF p.34, block 305 -->

##### 3.2.6.5 rk_crypto_init {#3265-rk_crypto_init}

<!-- Source EN PDF p.34, block 306 -->

```text
RK_RES rk_crypto_init(void);
```

<!-- Source EN PDF p.34, block 307 -->

機能

<!-- Source EN PDF p.34, block 308 -->

オープンデバイスノードなどの暗号化の初期化。

<!-- Source EN PDF p.34, block 309 -->

パラメータ

<!-- Source EN PDF p.34, block 310 -->

なし

<!-- Source EN PDF p.34, block 311 -->

##### 3.2.6.6 rk_crypto_deinit {#3266-rk_crypto_deinit}

<!-- Source EN PDF p.34, block 312 -->

```text
void rk_crypto_deinit(void);
```

<!-- Source EN PDF p.34, block 313 -->

機能

<!-- Source EN PDF p.34, block 314 -->

デバイスノードを閉じるなど、暗号リソースを解放します。

<!-- Source EN PDF p.34, block 315 -->

パラメータ

<!-- Source EN PDF p.34, block 316 -->

なし

<!-- Source EN PDF p.34, block 317 -->

##### 3.2.6.7 rk_hash_init {#3267-rk_hash_init}

<!-- Source EN PDF p.34, block 318 -->

```text
RK_RES rk_hash_init(rk_hash_config *config, rk_handle *handle);
```

<!-- Source EN PDF p.34, block 319 -->

機能

<!-- Source EN PDF p.34, block 320 -->

ハッシュアルゴリズムを初期化し、MD5/SHA1/SHA224/SHA256/SHA384/SHA512/SM3.をサポートします。

<!-- Source EN PDF p.34, block 321 -->

パラメータ

<!-- Source EN PDF p.34, block 322 -->

- [in] config - ハッシュ/hmac 設定

<!-- Source EN PDF p.34, block 323 -->

- [out] ハンドル - ハッシュ/hmac ハンドル

<!-- Source EN PDF p.34, block 324 -->

注意

<!-- Source EN PDF p.34, block 325 -->

1\. rk_hash_initが成功した後、rk_hash_finalは、rk_hash_update()やrk_hash_update_virtが正常に実行されたか否かにかかわらず、リソースを破壊するために呼び出さなければならない。

<!-- Source EN PDF p.34, block 326 -->

2\. rk_hash_initがRK_CRYPTO_ERR_BUSYを返す場合、プラットフォームはマルチスレッドをサポートせず、1つのハンドルは一度に動作させることができます。 新しいハンドルを適用する前に、以前のハンドルを解放するために待つ必要があります。

<!-- Source EN PDF p.35, block 327 -->

##### 3.2.6.8 rk_hash_update {#3268-rk_hash_update}

<!-- Source EN PDF p.35, block 328 -->

```text
RK_RES rk_hash_update(rk_handle handle, int data_fd, uint32_t data_len);
```

<!-- Source EN PDF p.35, block 329 -->

機能

<!-- Source EN PDF p.35, block 330 -->

入力したデータのdma_fdを受信し、ハッシュ/hmac値を計算し、複数のパケット計算をサポートしています。

<!-- Source EN PDF p.35, block 331 -->

パラメータ

<!-- Source EN PDF p.35, block 332 -->

- [in] ハンドル - ハッシュ/hmac ハンドル

<!-- Source EN PDF p.35, block 333 -->

- [in] data_fd - 計算するデータの処理

<!-- Source EN PDF p.35, block 334 -->

- [in] data_len - データ長 (単位:バイト)

<!-- Source EN PDF p.35, block 335 -->

注意

<!-- Source EN PDF p.35, block 336 -->

1\. ハンドルは rk_hash_init() で初期化する必要があります。

<!-- Source EN PDF p.35, block 337 -->

2\。計算する必要があるデータを供給するために複数回呼び出すことができます。

<!-- Source EN PDF p.35, block 338 -->

3\. データが最後のグループでないと整列するデータ長のdata_lenは64バイトである必要があります。

<!-- Source EN PDF p.35, block 339 -->

##### 3.2.6.9 rk_hash_update_virt {#3269-rk_hash_update_virt}

<!-- Source EN PDF p.35, block 340 -->

```text
RK_RES rk_hash_update_virt(rk_handle handle, uint8_t *data, uint32_t data_len);
```

<!-- Source EN PDF p.35, block 341 -->

機能

<!-- Source EN PDF p.35, block 342 -->

仮想アドレス データを入力として受け取り、ハッシュ値を計算します。複数のパケット計算をサポートします。

<!-- Source EN PDF p.35, block 343 -->

パラメータ

<!-- Source EN PDF p.35, block 344 -->

- [in] ハンドル - ハッシュ/hmac ハンドル

<!-- Source EN PDF p.35, block 345 -->

- [in] data - 計算されるデータ

<!-- Source EN PDF p.35, block 346 -->

- [in] data_len - データ長 (単位:バイト)

<!-- Source EN PDF p.35, block 347 -->

注意

<!-- Source EN PDF p.35, block 348 -->

1\. ハンドルは rk_hash_init() で初期化する必要があります。

<!-- Source EN PDF p.35, block 349 -->

2\。計算する必要があるデータを供給するために複数回呼び出すことができます。

<!-- Source EN PDF p.35, block 350 -->

3\. データが最後のグループでないと整列するデータ長のdata_lenは64バイトである必要があります。

<!-- Source EN PDF p.35, block 351 -->

##### 3.2.6.10 rk_hash_final {#32610-rk_hash_final}

<!-- Source EN PDF p.35, block 352 -->

```text
RK_RES rk_hash_final(rk_handle handle, uint8_t *hash);
```

<!-- Source EN PDF p.35, block 353 -->

機能

<!-- Source EN PDF p.35, block 354 -->

すべてのデータが計算された後、インターフェイスが呼び出されて、最終的なハッシュ/hmac 値を取得し、ハンドルを解放します。計算を中断する必要がある場合は、このインターフェイスを呼び出してハッシュ計算を終了する必要もあります。

<!-- Source EN PDF p.36, block 355 -->

パラメータ

<!-- Source EN PDF p.36, block 356 -->

- [in] ハンドル - ハッシュ/hmac ハンドル

<!-- Source EN PDF p.36, block 357 -->

- [out] hash - ハッシュ/hmac の出力

<!-- Source EN PDF p.36, block 358 -->

注意

<!-- Source EN PDF p.36, block 359 -->

1\. ハンドルは rk_hash_init() で初期化する必要があります。

<!-- Source EN PDF p.36, block 360 -->

2\。ハッシュ/hmac 出力バッファ サイズは、ハッシュ長以上である必要があります。

<!-- Source EN PDF p.36, block 361 -->

##### 3.2.6.11 rk_hash_virt {#32611-rk_hash_virt}

<!-- Source EN PDF p.36, block 362 -->

```text
RK_RES rk_hash_virt(uint32_t algo, const uint8_t *input, uint32_t in_len,
             uint8_t *hash, uint32_t *hash_len);
```

<!-- Source EN PDF p.36, block 363 -->

機能

<!-- Source EN PDF p.36, block 364 -->

仮想アドレスデータを入力として受け取り、ハッシュ値を一括計算

<!-- Source EN PDF p.36, block 365 -->

パラメータ

<!-- Source EN PDF p.36, block 366 -->

- [in] algo- ハッシュ algo、RK_ALGO_MD5/SHA1/SHA256 などの...

<!-- Source EN PDF p.36, block 367 -->

- [in] input- 計算されるハッシュの仮想アドレス

<!-- Source EN PDF p.36, block 368 -->

- [in] in_len-入力の長さ(単位:バイト)

<!-- Source EN PDF p.36, block 369 -->

- [out] hash - ハッシュの出力

<!-- Source EN PDF p.36, block 370 -->

- [in/out] hash_len - 入力はハッシュバッファサイズを表し、出力は実際のハッシュ長さを示します

<!-- Source EN PDF p.36, block 371 -->

##### 3.2.6.12 rk_cipher_init {#32612-rk_cipher_init}

<!-- Source EN PDF p.36, block 372 -->

```text
RK_RES rk_cipher_init(rk_cipher_config *config, rk_handle *handle);
```

<!-- Source EN PDF p.36, block 373 -->

機能

<!-- Source EN PDF p.36, block 374 -->

対称暗号アルゴリズムを初期化。 TDES/AES/SM4 アルゴリズムタイプをサポート。 ECB/CBC/CTR/CFB/OFB モードをサポートします。

<!-- Source EN PDF p.36, block 375 -->

パラメータ

<!-- Source EN PDF p.36, block 376 -->

- [in] config - アルゴリズム、パターン、キー、iv など。 rk_cipher_config を参照してください。

<!-- Source EN PDF p.36, block 377 -->

- [out] ハンドル - 暗号のハンドル

<!-- Source EN PDF p.36, block 378 -->

注意

<!-- Source EN PDF p.36, block 379 -->

1\. 継承後、rk_cipher_final()は、rk_cipher_crypt/crypt_virt()が正常に実行されたかどうかに関係なく、関連するリソースを破壊するために呼び出される必要があります。

<!-- Source EN PDF p.37, block 380 -->

##### 3.2.6.13 rk_cipher_crypt {#32613-rk_cipher_crypt}

<!-- Source EN PDF p.37, block 381 -->

```text
RK_RES rk_cipher_crypt(rk_handle handle, int in_fd, int out_fd, uint32_t len);
```

<!-- Source EN PDF p.37, block 382 -->

機能

<!-- Source EN PDF p.37, block 383 -->

対称暗号アルゴリズムを使用して暗号化と復号化を実行するために、データのdma_fdを受け取ります。

<!-- Source EN PDF p.37, block 384 -->

パラメータ

<!-- Source EN PDF p.37, block 385 -->

- [in] handle - 暗号のハンドル

<!-- Source EN PDF p.37, block 386 -->

- [in] in_fd - 入力データのdma_fd

<!-- Source EN PDF p.37, block 387 -->

- [out] out_fd - 出力データのdma_fd

<!-- Source EN PDF p.37, block 388 -->

- [in] len - 入力データ長(単位:バイト)

<!-- Source EN PDF p.37, block 389 -->

注意

<!-- Source EN PDF p.37, block 390 -->

1\. ハンドルは rk_cipher_init() で初期化する必要があります。

<!-- Source EN PDF p.37, block 391 -->

2\. in_fdとout_fdは同じdma_fdであることができます。

<!-- Source EN PDF p.37, block 392 -->

3\. 計算後、rk_cipher_configのivが更新されます。何度も繰り返してセグメント化された呼び出しを実現できます。

<!-- Source EN PDF p.37, block 393 -->

##### 3.2.6.14 rk_cipher_crypt_virt {#32614-rk_cipher_crypt_virt}

<!-- Source EN PDF p.37, block 394 -->

```text
RK_RES rk_cipher_crypt_virt(rk_handle handle, const uint8_t *in, uint8_t *out, uint32_t
len);
```

<!-- Source EN PDF p.37, block 395 -->

機能

<!-- Source EN PDF p.37, block 396 -->

データの仮想アドレスを受け取り、対称暗号アルゴリズムを使用して暗号化および復号化を実行します。

<!-- Source EN PDF p.37, block 397 -->

パラメータ

<!-- Source EN PDF p.37, block 398 -->

- [in] handle - 暗号のハンドル

<!-- Source EN PDF p.37, block 399 -->

- [in] in - 入力データバッファ

<!-- Source EN PDF p.37, block 400 -->

- [out] out - 出力データバッファ

<!-- Source EN PDF p.37, block 401 -->

- [in] len - 入力データ長（単位：バイト）

<!-- Source EN PDF p.37, block 402 -->

注意

<!-- Source EN PDF p.37, block 403 -->

1\. ハンドルは rk_cipher_init() で初期化する必要があります。

<!-- Source EN PDF p.37, block 404 -->

2\。入力と出力を同じバッファにすることもできます。

<!-- Source EN PDF p.37, block 405 -->

3\. 計算後、rk_cipher_configのivが更新されます。何度も繰り返してセグメント化された呼び出しを実現できます。

<!-- Source EN PDF p.38, block 406 -->

##### 3.2.6.15 rk_cipher_final {#32615-rk_cipher_final}

<!-- Source EN PDF p.38, block 407 -->

```text
RK_RES rk_cipher_final(rk_handle handle);
```

<!-- Source EN PDF p.38, block 408 -->

機能

<!-- Source EN PDF p.38, block 409 -->

計算プロセスを終了し、ハンドルを放します。

<!-- Source EN PDF p.38, block 410 -->

パラメータ

<!-- Source EN PDF p.38, block 411 -->

- [in] ハンドル - rk_cipher_init() で初期化しなければならない暗号のハンドル。

<!-- Source EN PDF p.38, block 412 -->

##### 3.2.6.16 rk_get_random {#32616-rk_get_random}

<!-- Source EN PDF p.38, block 413 -->

```text
RK_RES rk_get_random(uint8_t *data, uint32_t len)
```

<!-- Source EN PDF p.38, block 414 -->

機能

<!-- Source EN PDF p.38, block 415 -->

HWRNG から指定された長さの乱数を取得します。

<!-- Source EN PDF p.38, block 416 -->

パラメータ

<!-- Source EN PDF p.38, block 417 -->

- [out] データ - ランダム データ

<!-- Source EN PDF p.38, block 418 -->

- [in] len - 取得する乱数の長さ（単位：バイト）

<!-- Source EN PDF p.38, block 419 -->

##### 3.2.6.17 rk_write_oem_otp_key {#32617-rk_write_oem_otp_key}

<!-- Source EN PDF p.38, block 420 -->

```text
RK_RES rk_write_oem_otp_key(enum RK_OEM_OTP_KEYID key_id, uint8_t *key,
                            uint32_t key_len);
```

<!-- Source EN PDF p.38, block 421 -->

機能

<!-- Source EN PDF p.38, block 422 -->

指定された OEM OTP 領域にキーを平文で書き込みます。

<!-- Source EN PDF p.38, block 423 -->

OEM OTP 機能の詳細については、`Rockchip_Developer_Guide_OTP_CN` を参照してください。

<!-- Source EN PDF p.38, block 424 -->

パラメータ

<!-- Source EN PDF p.38, block 425 -->

- [in] key_id - 書かれたキー領域のインデックス

<!-- Source EN PDF p.38, block 426 -->

- [in] key - キーの平文

<!-- Source EN PDF p.38, block 427 -->

- [in] key_len - プレーンテキストキーの長さ(単位:バイト)

<!-- Source EN PDF p.38, block 428 -->

注意

<!-- Source EN PDF p.38, block 429 -->

1\。 Key_id は、デフォルトで RK_OEM_OTP_KEY0 ～ 3 の 4 つのキーをサポートします。 RV1126 / RV1109 の場合、key_id RK_OEM_OTP_KEY_FW がサポートされます。 RK_OEM_OTP_KEY_FW は、loader を復号化するために BootROM によって使用されるキーです。rk_oem_otp_key_cipher_virt は、このキーを使用したサービス データの暗号化と復号化をサポートします。

<!-- Source EN PDF p.38, block 430 -->

2\. RK_OEM_OTP_KEY_FWでは、key_lenは16バイトをサポートしています。 他のキーの場合、key_lenは16、24、32バイトをサポートしています。

<!-- Source EN PDF p.39, block 431 -->

##### 3.2.6.18 rk_oem_otp_key_is_written {#32618-rk_oem_otp_key_is_written}

<!-- Source EN PDF p.39, block 432 -->

```text
RK_RES rk_oem_otp_key_is_written(enum RK_OEM_OTP_KEYID key_id, uint8_t *is_written);
```

<!-- Source EN PDF p.39, block 433 -->

機能

<!-- Source EN PDF p.39, block 434 -->

キーが指定された OEM OTP 領域に書き込まれているかどうかを確認します。 OEM OTP 機能の詳細については、`Rockchip_Developer_Guide_OTP_CN` を参照してください。

<!-- Source EN PDF p.39, block 435 -->

パラメータ

<!-- Source EN PDF p.39, block 436 -->

- [in] key_id - 書かれたキー領域のインデックス

<!-- Source EN PDF p.39, block 437 -->

- [out] is_written - 秘密鍵が書かれているかどうかを確認します。 1は、秘密鍵が書かれていることを示します。 0は、秘密鍵が書かれていないことを示しています。

<!-- Source EN PDF p.39, block 438 -->

戻り値

<!-- Source EN PDF p.39, block 439 -->

is_written は、返り値が #define RK_CRYPTO_SUCCESS 0x00000000 の場合のみ意味があります。

<!-- Source EN PDF p.39, block 441 -->

RK3588では、ドライバーはkey_idがロックされているかどうかもチェックします。ロックされたkey_idは`#define RK_CRYPTO_ERR_ACCESS_DENIED 0xF0000005`を返します。

<!-- Source EN PDF p.39, block 444 -->

注意

<!-- Source EN PDF p.39, block 445 -->

1\. key_idは、デフォルトで4つのキーRK_OEM_OTP_KEY0 - 3をサポートしています。 RV1126 / RV1109では、key_idがRK_OEM_OTP_KEY_FWであるキーがサポートされています。

<!-- Source EN PDF p.39, block 446 -->

##### 3.2.6.19 rk_set_oem_hr_otp_read_lock {#32619-rk_set_oem_hr_otp_read_lock}

<!-- Source EN PDF p.39, block 447 -->

```text
RK_RES rk_set_oem_hr_otp_read_lock(enum RK_OEM_OTP_KEYID key_id);
```

<!-- Source EN PDF p.39, block 448 -->

機能

<!-- Source EN PDF p.39, block 449 -->

指定されたOEM OTPエリアの読み取りロックフラグを設定します。読み取りロックフラグが正常に設定された後、OTPエリアはデータを書き込み禁止され、OTPエリア内の既存のデータはCPUソフトウェアで読み取らないものです。 rk_oem_otp_key_cipher_virtインターフェイスを介してキーを使うことができます。 OEM OTP機能の詳細については、`Rockchip_Developer_Guide_OTP_CN`を参照してください。

<!-- Source EN PDF p.39, block 450 -->

パラメータ

<!-- Source EN PDF p.39, block 451 -->

- [in] key_id - key_id をセットする RK_OEM_OTP_KEY0 - 3

<!-- Source EN PDF p.39, block 452 -->

##### 3.2.6.20 rk_oem_otp_key_cipher {#32620-rk_oem_otp_key_cipher}

<!-- Source EN PDF p.39, block 453 -->

```text
RK_RES rk_oem_otp_key_cipher(enum RK_OEM_OTP_KEYID key_id, rk_cipher_config *config,
                             int32_t in_fd, int32_t out_fd, uint32_t len);
```

<!-- Source EN PDF p.39, block 454 -->

機能

<!-- Source EN PDF p.39, block 455 -->

OEM OTPエリアのキーを選択し、dma_fdモードで単相計算を実行します。

<!-- Source EN PDF p.40, block 456 -->

パラメータ

<!-- Source EN PDF p.40, block 457 -->

- [in] key_id - 使用するotpキーインデックス

<!-- Source EN PDF p.40, block 458 -->

- [in] config - アルゴリズム、パターン、キー、iv など

<!-- Source EN PDF p.40, block 459 -->

- [in] in_fd - 出力と同じであることができる入力のdma_fd

<!-- Source EN PDF p.40, block 460 -->

- [out] out_fd - 出力のdma_fd

<!-- Source EN PDF p.40, block 461 -->

- [in] len - 入力データ長（単位：バイト）

<!-- Source EN PDF p.40, block 462 -->

注意

<!-- Source EN PDF p.40, block 463 -->

1\. Key_idはデフォルトでRK_OEM_OTP_KEY0 - 3をサポートしています。 RV1126 / RV1109、RK_OEM_OTP_KEY_FWは、サポートされています。

<!-- Source EN PDF p.40, block 464 -->

2\. AES/SM4アルゴリズムとECB/CBC/CTS/CTR/CFB/OFBモードをサポート。

<!-- Source EN PDF p.40, block 465 -->

3\。 キーの長さは16、24、32バイトです。 RV1109 / RV1126プラットフォームでは、キーの長さは16または32バイトです。 key_idがRK_OEM_OTP_KEY_FWの場合、キーの長さは16バイトです。

<!-- Source EN PDF p.40, block 466 -->

4\. in_fdとout_fdは同じです。

<!-- Source EN PDF p.40, block 467 -->

##### 3.2.6.21 rk_oem_otp_key_cipher_virt {#32621-rk_oem_otp_key_cipher_virt}

<!-- Source EN PDF p.40, block 468 -->

```text
RK_RES rk_oem_otp_key_cipher_virt(enum RK_OEM_OTP_KEYID key_id, rk_cipher_config *config,
                                  uint8_t *src, uint8_t *dst, uint32_t len);
```

<!-- Source EN PDF p.40, block 469 -->

機能

<!-- Source EN PDF p.40, block 470 -->

OEM OTP エリアでキーを選択し、仮想アドレス モードで単一暗号計算を実行します。

<!-- Source EN PDF p.40, block 471 -->

パラメータ

<!-- Source EN PDF p.40, block 472 -->

- [in] key_id -otpキーインデックスを使用して使用する

<!-- Source EN PDF p.40, block 473 -->

- [in] config - アルゴリズム、パターン、キー、iv など

<!-- Source EN PDF p.40, block 474 -->

- [in] src - 入力データバッファ

<!-- Source EN PDF p.40, block 475 -->

- [out] dst - 出力データバッファ

<!-- Source EN PDF p.40, block 476 -->

- [in] len - 入力データ長（単位：バイト）

<!-- Source EN PDF p.40, block 477 -->

注意

<!-- Source EN PDF p.40, block 478 -->

1\. Key_idはデフォルトでRK_OEM_OTP_KEY0 - 3をサポートしています。 RV1126 / RV1109、RK_OEM_OTP_KEY_FWは、サポートされています。

<!-- Source EN PDF p.40, block 479 -->

2\. AES/SM4アルゴリズムとECB/CBC/CTS/CTR/CFB/OFBモードをサポート。

<!-- Source EN PDF p.40, block 480 -->

3\。 キーの長さは16、24、32バイトです。 RV1109 / RV1126プラットフォームでは、キーの長さは16または32バイトです。 key_idがRK_OEM_OTP_KEY_FWの場合、キーの長さは16バイトです。

<!-- Source EN PDF p.40, block 481 -->

4\. in_fdとout_fdは同じです。

<!-- Source EN PDF p.40, block 482 -->

5\。 入力と出力バッファのデフォルト最大長は、lenは1MBです。 RV1126 / RV1109、lenは500KBです。

<!-- Source EN PDF p.41, block 483 -->

##### 3.2.6.22 rk_ae_init {#32622-rk_ae_init}

<!-- Source EN PDF p.41, block 484 -->

機能


> ソースは、rk_ae_initのプロトタイプを提供していません。宣言は発明されていません。



<!-- Source EN PDF p.41, block 485 -->

AEADアルゴリズムの初期化。AES/SM4 がサポートされています。現在、GCM のみがサポートされています。

<!-- Source EN PDF p.41, block 486 -->

パラメータ

<!-- Source EN PDF p.41, block 487 -->

- [in] config - アルゴリズム、モード、キー、iv、ad の長さ、タグの長さなど。 rk_ae_config を参照してください。

<!-- Source EN PDF p.41, block 488 -->

- [out]ハンドル - AEADのハンドル

<!-- Source EN PDF p.41, block 489 -->

注意

<!-- Source EN PDF p.41, block 490 -->

初期の実行が成功すると、rk_ae_final() を呼び出すと、その後の実行が成功するかどうかにかかわらずリソースを破壊する必要があります。

<!-- Source EN PDF p.41, block 491 -->

##### 3.2.6.23 rk_ae_set_aad {#32623-rk_ae_set_aad}

<!-- Source EN PDF p.41, block 492 -->

```text
RK_RES rk_ae_set_aad(rk_handle handle, int aad_fd);
```

<!-- Source EN PDF p.41, block 493 -->

機能

<!-- Source EN PDF p.41, block 494 -->

データの dma_fd を受信し、アダッドパラメータを設定します。

<!-- Source EN PDF p.41, block 495 -->

パラメータ

<!-- Source EN PDF p.41, block 496 -->

- [in] handle - 暗号のハンドル

<!-- Source EN PDF p.41, block 497 -->

- [in] aad_fd - アマドデータのdma_fd

<!-- Source EN PDF p.41, block 498 -->

注意

<!-- Source EN PDF p.41, block 499 -->

1\. ハンドルは rk_ae_init() で初期化する必要があります。

<!-- Source EN PDF p.41, block 500 -->

2\. 現在、rk_ae_set_aadはrk_ae_initの1回だけ呼ばれることができません。 複数のADデータ更新はサポートされていません。 複数のアップデートでは、AADの内容を上書きさせる可能性があります。

<!-- Source EN PDF p.41, block 501 -->

##### 3.2.6.24 rk_ae_set_aad_virt {#32624-rk_ae_set_aad_virt}

<!-- Source EN PDF p.41, block 502 -->

```text
RK_RES rk_ae_set_aad_virt(rk_handle handle, uint8_t *aad_virt);
```

<!-- Source EN PDF p.41, block 503 -->

機能

<!-- Source EN PDF p.41, block 504 -->

仮想アドレスを受信してAADデータを設定します。

<!-- Source EN PDF p.41, block 505 -->

パラメータ

<!-- Source EN PDF p.41, block 506 -->

- [in] handle - 暗号のハンドル

<!-- Source EN PDF p.41, block 507 -->

- [in] in - aad データのバッファー

<!-- Source EN PDF p.41, block 508 -->

注意

<!-- Source EN PDF p.41, block 509 -->

1\. ハンドルは rk_ae_init() で初期化する必要があります。

<!-- Source EN PDF p.42, block 510 -->

2\. 現在、rk_ae_set_aad_virtはrk_ae_initの1回だけ呼ばれることができません。 複数のADデータ更新はサポートされていません。 複数のアップデートでは、AADの内容を上書きさせる可能性があります。

<!-- Source EN PDF p.42, block 511 -->

##### 3.2.6.25 rk_ae_crypt {#32625-rk_ae_crypt}

<!-- Source EN PDF p.42, block 512 -->

```text
RK_RES rk_ae_crypt(rk_handle handle, int in_fd, int out_fd, uint32_t len, uint8_t *tag);
```

<!-- Source EN PDF p.42, block 513 -->

機能

<!-- Source EN PDF p.42, block 514 -->

AEADアルゴリズムは、dma_fdのデータを受信するための暗号化と復号化およびタグの計算/検証を実行するために使用されます。

<!-- Source EN PDF p.42, block 515 -->

パラメータ

<!-- Source EN PDF p.42, block 516 -->

- [in] handle - AE のハンドル

<!-- Source EN PDF p.42, block 517 -->

- [in] in_fd - 入力データのdma_fd

<!-- Source EN PDF p.42, block 518 -->

- [out] out_fd - 出力データのdma_fd

<!-- Source EN PDF p.42, block 519 -->

- [in] len - 入力データ長(単位:バイト)

<!-- Source EN PDF p.42, block 520 -->

- [in/out] タグ - 暗号化の入力、復号化の出力


> ソースの競合: 中国のソースでは、暗号化用のタグ出力と復号化用の入力が指定されています。英語のソースでは上記の逆のことが書かれています。競合は暗黙的に修正されるのではなく、明示的に保存されます。一致する SDK 実装を確認します。



<!-- Source EN PDF p.42, block 521 -->

注意

<!-- Source EN PDF p.42, block 522 -->

1\. ハンドルは rk_ae_init() で初期化する必要があります。

<!-- Source EN PDF p.42, block 523 -->

2\. in_fdとout_fdは同じdma_fdであることができます。

<!-- Source EN PDF p.42, block 524 -->

3\。複数のコール セグメントはサポートされていません。

<!-- Source EN PDF p.42, block 525 -->

##### 3.2.6.26 rk_ae_crypt_virt {#32626-rk_ae_crypt_virt}

<!-- Source EN PDF p.42, block 526 -->

```text
RK_RES rk_ae_crypt_virt(rk_handle handle, const uint8_t *in, uint8_t *out, uint32_t len,
uint8_t *tag);
```

<!-- Source EN PDF p.42, block 527 -->

機能

<!-- Source EN PDF p.42, block 528 -->

AEAD アルゴリズムは、仮想アドレス データの暗号化と復号化に使用されます。

<!-- Source EN PDF p.42, block 529 -->

パラメータ

<!-- Source EN PDF p.42, block 530 -->

- [in] handle - AE のハンドル

<!-- Source EN PDF p.42, block 531 -->

- [in] in - 入力バッファ

<!-- Source EN PDF p.42, block 532 -->

- [out] out - 出力バッファ

<!-- Source EN PDF p.42, block 533 -->

- [in] len - 入力データ長(単位:バイト)

<!-- Source EN PDF p.42, block 534 -->

- [in/out] タグ - 暗号化の入力、復号化の出力


> ソースの競合: 中国のソースでは、暗号化用のタグ出力と復号化用の入力が指定されています。英語のソースでは上記の逆のことが書かれています。競合は暗黙的に修正されるのではなく、明示的に保存されます。一致する SDK 実装を確認します。



<!-- Source EN PDF p.42, block 535 -->

注意

<!-- Source EN PDF p.42, block 536 -->

1\. ハンドルは rk_ae_init() で初期化する必要があります。

<!-- Source EN PDF p.42, block 537 -->

2\。入力と出力は同じバッファにすることができます。

<!-- Source EN PDF p.43, block 538 -->

3\。複数のコール セグメントはサポートされていません。

<!-- Source EN PDF p.43, block 539 -->

##### 3.2.6.27 rk_ae_final {#32627-rk_ae_final}

<!-- Source EN PDF p.43, block 540 -->

```text
RK_RES rk_ae_final(rk_handle handle);
```

<!-- Source EN PDF p.43, block 541 -->

機能

<!-- Source EN PDF p.43, block 542 -->

計算プロセスを終了し、ハンドルを放します。

<!-- Source EN PDF p.43, block 543 -->

パラメータ

<!-- Source EN PDF p.43, block 544 -->

- [in] ハンドル - rk_ae_init() で初期化しなければならない AE のハンドル。

<!-- Source EN PDF p.43, block 545 -->

##### 3.2.6.28 rk_rsa_pub_encrypt {#32628-rk_rsa_pub_encrypt}

<!-- Source EN PDF p.43, block 546 -->

```text
RK_RES rk_rsa_pub_encrypt(const rk_rsa_pub_key_pack *pub, enum RK_RSA_CRYPT_PADDING padding,
const uint8_t *in, uint32_t in_len, uint8_t *out, uint32_t *out_len);
```

<!-- Source EN PDF p.43, block 547 -->

機能

<!-- Source EN PDF p.43, block 548 -->

公開キーはデータの暗号化に使用され、暗号化パディングがサポートされています。

<!-- Source EN PDF p.43, block 549 -->

パラメータ

<!-- Source EN PDF p.43, block 550 -->

- [in] pub - rsa の公開鍵情報。 rk_rsa_pub_key_pack を参照してください。

<!-- Source EN PDF p.43, block 551 -->

- [in] パッド - パッドタイプの暗号化。 RK_RSA_CRYPT_PADDING を参照してください。

<!-- Source EN PDF p.43, block 552 -->

- [in] in - 入力データ

<!-- Source EN PDF p.43, block 553 -->

- [in] in_len - 入力データ長(単位:バイト)。入力データが長い場合は、エラーコードRK_CRYPTO_ERR_PADDING_OVERFLOWが返されます。

<!-- Source EN PDF p.43, block 554 -->

- [out] out - 公開鍵で暗号化された暗号文

<!-- Source EN PDF p.43, block 555 -->

- [out] out_len - 暗号テキストの長さ

<!-- Source EN PDF p.43, block 556 -->

注意

<!-- Source EN PDF p.43, block 557 -->

1\。公開キーが平文であるか、OTP KEY によって暗号化された暗号文であるかを指定するには、公開キーを正しく設定する必要があります。この手順はキーの解析に影響します。

<!-- Source EN PDF p.43, block 558 -->

2\。その場での暗号化と復号化は推奨されません。

<!-- Source EN PDF p.43, block 559 -->

##### 3.2.6.29 rk_rsa_priv_decrypt {#32629-rk_rsa_priv_decrypt}

<!-- Source EN PDF p.43, block 560 -->

```text
RK_RES rk_rsa_priv_decrypt(const rk_rsa_priv_key_pack *priv, enum RK_RSA_CRYPT_PADDING
padding, const uint8_t *in, uint32_t in_len, uint8_t *out, uint32_t *out_len);
```

<!-- Source EN PDF p.43, block 561 -->

機能

<!-- Source EN PDF p.43, block 562 -->

秘密キーはデータの復号化に使用され、パディング解析がサポートされています。

<!-- Source EN PDF p.44, block 563 -->

パラメータ

<!-- Source EN PDF p.44, block 564 -->

- [in] priv - rsa プライベートキー情報。 rk_rsa_priv_key_pack を見る

<!-- Source EN PDF p.44, block 565 -->

- [in] パッド - パッドタイプは、暗号化パディングと同じでなければなりません。 RK_RSA_CRYPT_PADDING を見る

<!-- Source EN PDF p.44, block 566 -->

- [in] in - 入力データ

<!-- Source EN PDF p.44, block 567 -->

- [in] in_len - 入力データ長(単位:バイト)

<!-- Source EN PDF p.44, block 568 -->

- [out] out - 秘密鍵で復号化された平文

<!-- Source EN PDF p.44, block 569 -->

- [out] out_len - プレーンテキストの長さ

<!-- Source EN PDF p.44, block 570 -->

注意

<!-- Source EN PDF p.44, block 571 -->

1\。秘密キーがプレーン テキストであるか、OTP KEY によって暗号化された暗号文であるかを指定するには、秘密キーを正しく設定する必要があります。この手順はキーの解析に影響します。

<!-- Source EN PDF p.44, block 572 -->

2\。その場での暗号化と復号化は推奨されません。

<!-- Source EN PDF p.44, block 573 -->

##### 3.2.6.30 rk_rsa_priv_encrypt {#32630-rk_rsa_priv_encrypt}

<!-- Source EN PDF p.44, block 574 -->

```text
RK_RES rk_rsa_priv_encrypt(const rk_rsa_priv_key_pack *priv, enum RK_RSA_CRYPT_PADDING
padding, const uint8_t *in, uint32_t in_len, uint8_t *out, uint32_t *out_len);
```

<!-- Source EN PDF p.44, block 575 -->

機能

<!-- Source EN PDF p.44, block 576 -->

秘密キーはデータの暗号化に使用され、暗号化パディングがサポートされています。

<!-- Source EN PDF p.44, block 577 -->

パラメータ

<!-- Source EN PDF p.44, block 578 -->

- [in] priv - rsa プライベートキー情報。 rk_rsa_priv_key_pack を見る

<!-- Source EN PDF p.44, block 579 -->

- [in] パッド - パッドタイプの暗号化。 RK_RSA_CRYPT_PADDING を見る

<!-- Source EN PDF p.44, block 580 -->

- [in] in - 入力データ

<!-- Source EN PDF p.44, block 581 -->

- [in] in_len - 入力データ長(単位:バイト)。入力データが長い場合は、エラーコードRK_CRYPTO_ERR_PADDING_OVERFLOWが返されます。

<!-- Source EN PDF p.44, block 582 -->

- [out] out - 秘密鍵で暗号化された暗号文

<!-- Source EN PDF p.44, block 583 -->

- [out] out_len - 暗号テキストの長さ

<!-- Source EN PDF p.44, block 584 -->

注意

<!-- Source EN PDF p.44, block 585 -->

1\。秘密キーがプレーン テキストであるか、OTP KEY によって暗号化された暗号文であるかを指定するには、秘密キーを正しく設定する必要があります。この手順はキーの解析に影響します。

<!-- Source EN PDF p.44, block 586 -->

2\。その場での暗号化と復号化は推奨されません。

<!-- Source EN PDF p.44, block 587 -->

##### 3.2.6.31 rk_rsa_pub_decrypt {#32631-rk_rsa_pub_decrypt}

<!-- Source EN PDF p.44, block 588 -->

```text
RK_RES rk_rsa_pub_decrypt(const rk_rsa_pub_key_pack *pub, enum RK_RSA_CRYPT_PADDING padding,
const uint8_t *in, uint32_t in_len, uint8_t *out, uint32_t *out_len);
```

<!-- Source EN PDF p.45, block 589 -->

機能

<!-- Source EN PDF p.45, block 590 -->

公開キーはデータの復号化に使用され、パディング解析がサポートされています。

<!-- Source EN PDF p.45, block 591 -->

パラメータ

<!-- Source EN PDF p.45, block 592 -->

- [in] pub - rsa の公開鍵情報。 rk_rsa_pub_key_pack を参照してください。

<!-- Source EN PDF p.45, block 593 -->

- [in] パッド - パッドタイプは、暗号化パディングと同じでなければなりません。 RK_RSA_CRYPT_PADDINGを参照してください

<!-- Source EN PDF p.45, block 594 -->

- [in] in - 入力データ

<!-- Source EN PDF p.45, block 595 -->

- [in] in_len - 入力データ長(単位:バイト)

<!-- Source EN PDF p.45, block 596 -->

- [out] out - 公開鍵によって復号化された平文

<!-- Source EN PDF p.45, block 597 -->

- [out] out_len - プレーンテキストの長さ

<!-- Source EN PDF p.45, block 598 -->

注意

<!-- Source EN PDF p.45, block 599 -->

1\。公開キーが平文であるか、OTP KEY によって暗号化された暗号文であるかを指定するには、公開キーを正しく設定する必要があります。この手順はキーの解析に影響します。

<!-- Source EN PDF p.45, block 600 -->

2\。その場での暗号化と復号化は推奨されません。

<!-- Source EN PDF p.45, block 601 -->

##### 3.2.6.32 rk_rsa_sign {#32632-rk_rsa_sign}

<!-- Source EN PDF p.45, block 602 -->

```text
RK_RES rk_rsa_sign(const rk_rsa_priv_key_pack *priv, enum RK_RSA_SIGN_PADDING padding, const
uint8_t *in, uint32_t in_len, const uint8_t *hash, uint8_t *out, uint32_t *out_len);
```

<!-- Source EN PDF p.45, block 603 -->

機能

<!-- Source EN PDF p.45, block 604 -->

秘密キーのペアを使用して入力データのハッシュを計算するか、署名に外部ハッシュ値を使用します。

<!-- Source EN PDF p.45, block 605 -->

パラメータ

<!-- Source EN PDF p.45, block 606 -->

- [in] priv - rsa プライベートキー情報。 rk_rsa_priv_key_pack を見る

<!-- Source EN PDF p.45, block 607 -->

- [in] パッド - 署名パッドタイプ。 RK_RSA_SIGN_PADDING を見る

<!-- Source EN PDF p.45, block 608 -->

- [in] in - 入力データは最初にハッシュを計算し、秘密鍵で署名されます (オプション)

<!-- Source EN PDF p.45, block 609 -->

- [in] in_len - 入力データ長 (単位:バイト)

<!-- Source EN PDF p.45, block 610 -->

- [in] hash - ハッシュ値 (オプション)。ハッシュの長さはパディング アルゴリズムに従って決定され、ハッシュ値は秘密キーを使用して直接署名できます。

<!-- Source EN PDF p.45, block 611 -->

- [out] out - 秘密鍵を使用して署名された署名データ

<!-- Source EN PDF p.45, block 612 -->

- [out] out_len - 署名データの長さ

<!-- Source EN PDF p.45, block 613 -->

注意

<!-- Source EN PDF p.45, block 614 -->

1\。秘密キーがプレーン テキストであるか、OTP KEY によって暗号化された暗号文であるかを指定するには、秘密キーを正しく設定する必要があります。この手順はキーの解析に影響します。

<!-- Source EN PDF p.45, block 615 -->

2\。 != NULL && hash == NULL の場合、インターフェイスは入力データのハッシュ値を計算し (ハッシュ アルゴリズムはパディング形式によって決定されます)、ハッシュ値に対してパディング署名を実行します。

<!-- Source EN PDF p.46, block 616 -->

3\。 hash != NULL の場合、インターフェイスは受信ハッシュ値を直接パディングします。

<!-- Source EN PDF p.46, block 617 -->

##### 3.2.6.33 rk_rsa_verify {#32633-rk_rsa_verify}

<!-- Source EN PDF p.46, block 618 -->

```text
RK_RES rk_rsa_verify(const rk_rsa_pub_key_pack *pub, enum RK_RSA_SIGN_PADDING padding, const
uint8_t *in, uint32_t in_len, const uint8_t *hash, uint8_t *sign, uint32_t sign_len);
```

<!-- Source EN PDF p.46, block 619 -->

機能

<!-- Source EN PDF p.46, block 620 -->

公開鍵を使用して署名を検証します。

<!-- Source EN PDF p.46, block 621 -->

パラメータ

<!-- Source EN PDF p.46, block 622 -->

- [in] pub - rsa の公開鍵情報。 rk_rsa_pub_key_pack を参照してください。

<!-- Source EN PDF p.46, block 623 -->

- [in] パッド - パッドタイプは、署名パッドと同じでなければなりません。 RK_RSA_SIGN_PADDING を見る

<!-- Source EN PDF p.46, block 624 -->

- [in] in - 入力データは最初にハッシュを計算し、秘密鍵で署名されます (オプション)

<!-- Source EN PDF p.46, block 625 -->

- [in] in_len - 入力データ長 (単位:バイト)

<!-- Source EN PDF p.46, block 626 -->

- [in] hash - ハッシュ値(オプション)

<!-- Source EN PDF p.46, block 627 -->

- [in]sign - 署名データ

<!-- Source EN PDF p.46, block 628 -->

- [in] sign_len - 署名データの長さ(単位:バイト)

<!-- Source EN PDF p.46, block 629 -->

注意

<!-- Source EN PDF p.46, block 630 -->

1\。公開キーが平文であるか、OTP KEY によって暗号化された暗号文であるかを指定するには、公開キーを正しく設定する必要があります。この手順はキーの解析に影響します。

<!-- Source EN PDF p.46, block 631 -->

2\。 in != NULL && hash == NULL の場合、インターフェイスは in のハッシュ値を計算し (ハッシュ アルゴリズムはパディング形式によって決定されます)、パディングを実行してハッシュ値を検証します。

<!-- Source EN PDF p.46, block 632 -->

3\。 hash != NULL の場合、インターフェイスは受信ハッシュ値を直接パディングします。

<!-- Source EN PDF p.46, block 633 -->

##### 3.2.6.34 rk_ec_verify {#32634-rk_ec_verify}

<!-- Source EN PDF p.46, block 634 -->

```text
RK_RES rk_ec_verify(const rk_ec_pub_key_pack *pub, int hash_algo,
            const uint8_t *in, uint32_t in_len, const uint8_t *hash,
            uint8_t *sign, uint32_t sign_len);
```

<!-- Source EN PDF p.46, block 635 -->

機能

<!-- Source EN PDF p.46, block 636 -->

公開キーを使用して ecc/sm2 署名を検証します。

<!-- Source EN PDF p.46, block 637 -->

パラメータ

<!-- Source EN PDF p.46, block 638 -->

- [in] pub - ecc/sm2の公開鍵。 rk_ec_pub_key_pack を見る

<!-- Source EN PDF p.46, block 639 -->

- [in] hash_algo - 署名のハッシュアルゴリズム形式は、署名形式と一致する必要があります

<!-- Source EN PDF p.46, block 640 -->

- [in] in - 入力データは最初にハッシュを計算し、秘密鍵で署名されます (オプション)

<!-- Source EN PDF p.46, block 641 -->

- [in] in_len - 入力データ長 (単位:バイト)

<!-- Source EN PDF p.46, block 642 -->

- [in] hash - ハッシュ値(オプション)

<!-- Source EN PDF p.47, block 643 -->

- [in]sign - 署名データ

<!-- Source EN PDF p.47, block 644 -->

- [in] sign_len - 署名データの長さ(単位:バイト)

<!-- Source EN PDF p.47, block 645 -->

注意

<!-- Source EN PDF p.47, block 646 -->

1\。公開キーが平文であるか、OTP KEY によって暗号化された暗号文であるかを指定するには、公開キーを正しく設定する必要があります。この手順はキーの解析に影響します。

<!-- Source EN PDF p.47, block 647 -->

2\. != NULL &&ハッシュ ==NULL の場合、インターフェイスは(ハッシュアルゴリズムは hash_algo で決定されます)ハッシュ値を計算し、ハッシュ値の検証を実行します。

<!-- Source EN PDF p.47, block 648 -->

3\。 hash != NULL の場合、インターフェイスは受信ハッシュ値を直接パディングします。

<!-- Source EN PDF p.47, block 649 -->

#### 3.2.7 デバッグログ {#327-debug-log}

<!-- Source EN PDF p.47, block 650 -->

librkcrypto ログは現在、次のレベルに分類されています。

<!-- Source EN PDF p.47, block 651 -->

```text
enum RKCRYPTO_TRACE_LEVEL {
    TRACE_TOP = 0,
    TRACE_ERROR = 1,
    TRACE_INFO = 2,
    TRACE_DEBUG = 3,
    TRACE_VERBOSE = 4,
    TRACE_BUTT,
};
```

<!-- Source EN PDF p.47, block 652 -->

デフォルトログレベルは TRACE_INFO です。環境変数を設定することでログレベルを変更できます(librkcrypto ライブラリが読み込まれる前に設定する必要があります)。また、rkcrypto_set_trace_level インターフェイスを rk_crypto_init の前に設定することもできます。

<!-- Source EN PDF p.47, block 653 -->

アンドロイド:

<!-- Source EN PDF p.47, block 654 -->

```text
setprop vendor.rkcrypto.trace.level 1/2/3/4
```

<!-- Source EN PDF p.47, block 655 -->

Linux:

<!-- Source EN PDF p.47, block 656 -->

```text
export rkcrypto_trace_level=1/2/3/4
```

<!-- Source EN PDF p.47, block 657 -->

## 4. . ハードウェア暗号化性能 {#4-hardware-crypto-performance}

<!-- Source EN PDF p.47, block 658 -->

以下は、uboot の典型的なチップ性能を参照としてリストで、"perf_reports" ディレクトリにある librkcrypto ソースコードの特定のパフォーマンスです。 "perf_reports" ディレクトリのパフォーマンスは、アプリケーションレイヤーが最も高い CPU/DDR 固定周波数でカーネル暗号ドライバーを呼び出すことで測定されます。 システムコールにより、uboot のテストのそれよりも若干低いパフォーマンスがパフォーマンスになります。

<!-- Source EN PDF p.48, block 659 -->

### 4.1 パフォーマンスに影響を与える要因 {#41-factors-that-affect-performance}

<!-- Source EN PDF p.48, block 660 -->

1\。ユーザーデータに対応する物理アドレスが連続しているか、開始アドレスが64バイトアライメントであるかが計算効率に影響します。CRYPTO IPにはMMUが統合されていないため、連続メモリ内のデータしか処理できず、開始アドレスはアライメントの要件があります。仮想アドレス virt を使用する場合、データがアドレスの整列と連続性を満たしていない場合、アプリケーションの計算要求がドライバー内で複数のハードウェア計算に分割され、ユーザー データがドライバー内の 32KByte の物理連続メモリにコピーされて計算されるため、パフォーマンスに影響を与える可能性があります。

<!-- Source EN PDF p.48, block 661 -->

2\。 1 回の計算のブロック サイズ。ブロック サイズが大きいほど、実際のパフォーマンスは理論上のパフォーマンスに近づきます。実際のハードウェア計算に消費される時間に加えて、CRYPTO ドライバーにはカーネル呼び出し、タスク キュー、キャッシュ フラッシュなどの追加のオーバーヘッドもあり、追加のオーバーヘッド時間は比較的一定です。パーティションが小さい場合、余分なオーバーヘッドの時間の割合が増加し、実際のパフォーマンスが大幅に低下します。

<!-- Source EN PDF p.48, block 662 -->

計算性能のブロックサイズの影響を把握する際、RK3588のlibrkcryptoテストは例として取り上げられます。テストパフォーマンスの結果は以下の通りです。

<!-- Source EN PDF p.48, block 663 -->

![ソース技術図 - PDF 48](/docs/rockchip-crypto-hwrng/assets/en-p48-figure1.webp)

| ブロック(バイト) | ベルト(kB/s) | dma_fd (kB/s) |
|---|---|---|
| 16 | 444 | 654 |
| 64 | 1627 | 2563 |
| 256 | 6606 | 6553 |
| 512 | 14747 | 11737 |
| 1024 | 33792 | 26624 |
| 8192 | 134144 | 181248 |
| 16384 | 204800 | 235520 |
| 65536 | 329728 | 439296 |
| 262144 | 390144 | 536576 |
| 524288 | 399360 | 580608 |
| 1048576 | 384000 | 607232 |

<!-- Source EN PDF p.48, block 664 -->

上の図からわかるように、1MByte のブロック サイズが推奨され、dma fd の連続メモリが計算に使用されるため、パフォーマンスが向上します。 64KByte 以下などの少量のデータの場合、ハードウェア CRYPTO は推奨されず、ソフト アルゴリズムが推奨されます (一部のチップは、暗号化と復号化を高速化する NEON/CE 命令セットをサポートしています)。

<!-- Source EN PDF p.49, block 665 -->

### 4.2 uboot でのハードウェア暗号化パフォーマンス {#42-hardware-crypto-performance-under-uboot}

<!-- Source EN PDF p.49, block 666 -->

#### 4.2.1 暗号化 v1 のパフォーマンス {#421-crypto-v1-performance}

<!-- Source EN PDF p.49, block 667 -->

試験環境(RK3399):

<!-- Source EN PDF p.49, block 668 -->

クロック率: CRYPTO_CORE = 200M、最高頻度は破片から破片にわずかに変わります。

<!-- Source EN PDF p.49, block 669 -->

暗号/ハッシュのパフォーマンス:

<!-- Source EN PDF p.49, block 670 -->

| ALGO | 実際(MBps) | 理論値 (MBps) |
|---|---|---|
| DES | - | <=94 |
| TDES | - | <=31 |
| AES-128 | - | <=290 |
| AES-192 | - | <=246 |
| AES-256 | - | <213 |
| MD5 | 125 | <196 |
| SHA1 | 125 | <158 |
| SHA256 | 125 | - |

<!-- Source EN PDF p.49, block 671 -->

RSA パフォーマンス:

<!-- Source EN PDF p.49, block 672 -->

| RSA キーの長さ (nbits) | pub enc/priv dec (ミリ秒) |
|---|---|
| 2048 | 8 / 632 |

<!-- Source EN PDF p.49, block 673 -->

#### 4.2.2 暗号化 v2 / v3 /v4 のパフォーマンス {#422-crypto-v2--v3-v4-performance}

<!-- Source EN PDF p.49, block 674 -->

これらのバージョンの CRYPTO IP のコンピューティング コアは大きく変更されておらず、パフォーマンスの違いは CRYPTO IP の動作周波数にのみ反映され、CRYPTO V3/V4 の周波数は最大 350M であり、理論上のパフォーマンスは V2 に基づいて単純に変換できます。

<!-- Source EN PDF p.49, block 675 -->

試験環境(RV1126 V2をuboot):

<!-- Source EN PDF p.49, block 676 -->

クロック率: CRYPTO_CORE = 200M、CRYPTO_PKA=300M、DDR=786M

<!-- Source EN PDF p.49, block 677 -->

ハッシュ/HMAC: 合計 128M データがテストされ、毎回 4M データが計算されます。

<!-- Source EN PDF p.49, block 678 -->

DES/3DES/AES/SM4:128Mのデータ合計がテストされ、4Mのプレーンテキストと4Mのアッドデータは毎回計算されます。

<!-- Source EN PDF p.50, block 679 -->

![ソース技術図 — PDF 50](/docs/rockchip-crypto-hwrng/assets/en-p50-figure1.webp)

| アルゴリズム | モード | ソース実際 (MBps) | 理論値 (MBps) |
|---|---|---|---|
| HASH/HMAC | MD5 | 183 | 196 |
| HASH/HMAC | SHA1 | 148 | 158 |
| HASH/HMAC | SHA256/224 | 183 | 196 |
| HASH/HMAC | SHA512/384/512_224/512_256 | 288 | 316 |
| HASH/HMAC | SM3 | 183 | - |
| DES | ECB | 289 | 352 |
| DES | CBC/CFB/OFB | 79 | 88 |
| 3DES | ECB | 107 | 116 |
| 3DES | CBC/CFB/OFB | 27 | 29 |
| AES (128 \| 192 \| 256) | ECB/CTR/XTS | 447 \| 442 \| 436 | 1066 \| 914 \| 800 |
| AES (128 \| 192 \| 256) | CBC/CFB/OFB/CTS | 234 \| 204 \| 180 | 266 \| 228 \| 200 |
| AES (128 \| 192 \| 256) | CMAC/CBC_MAC | 245 \| 212 \| 186 | 266 \| 228 \| 200 |
| AES (128 \| 192 \| 256) | CCM(データ+aad) | 180 \| 162 \| 146 | - |
| AES (128 \| 192 \| 256) | GCM(データ+aad) | 196 \| 184 \| 174 | - |
| SM4 | ECB/CTR/XTS | 320 | - |
| SM4 | CBC/CFB/OFB/CTS | 87 | - |
| SM4 | CMAC/CBC_MAC | 89 | - |
| SM4 | CCM(データ+aad) | 156 | - |
| SM4 | GCM(データ+aad) | 114 | - |

<!-- Source EN PDF p.50, block 680 -->

RSA テスト: n、e、d を含む rsa キーを生成し、公開キー暗号化テストと秘密キー復号化テストを実行します。

<!-- Source EN PDF p.50, block 681 -->

公開キー暗号化: ciphertext = d ^e % n

<!-- Source EN PDF p.50, block 682 -->

秘密キーの復号化: 平文 = d^d % n

<!-- Source EN PDF p.50, block 683 -->

![ソース技術図 — PDF 50](/docs/rockchip-crypto-hwrng/assets/en-p50-figure2.webp)

| RSA | 操作 | ソース時間 (ミリ秒) |
|---|---|---|
| RSA-1024 | ENC | < 1 |
| RSA-1024 | DEC | 12 |
| RSA-2048 | ENC | 1 |
| RSA-2048 | DEC | 93 |
| RSA-3072 | ENC | 1 |
| RSA-3072 | DEC | 304 |
| RSA-4096 | ENC | 2 |
| RSA-4096 | DEC | 710 |

<!-- Source EN PDF p.51, block 684 -->

## 5. .. よくある質問 {#5-faq}

<!-- Source EN PDF p.51, block 685 -->

### 5.1 文書内のアルゴリズムの理論的パフォーマンスにおけるシリアルとパラレルとは何ですか? ユーザーはそれを選択できますか? {#51-what-is-serial-and-parallel-in-the-theoretical-performance-of-the-algorithm-in-the-document-and-can-it-be-selected-by-the-user}

<!-- Source EN PDF p.51, block 686 -->

回答: OFB、CCM、GCM、CBC_MAC、CMAC、BYPASS、およびCCB、CBC、CTSの暗号化と復号化はシリアルモードに設定されます。 ECB、CTR、XTSの暗号化と復号化、およびCCB、CBC、CTSareの並列モードでの復号化。

<!-- Source EN PDF p.51, block 687 -->

ハードウェアCYPTOには4つのコンピューティングコアユニットがあり、アルゴリズムモードに従ってシリアルまたはパラレルの暗号化と復号化を自動的に実行します。ユーザーはこのプロセスに介入することはできず、追加の操作を行う必要はありません。ユーザーが並列モードを選択している限り、当然効率は高くなります。セキュリティと使用の観点からは、暗号化と復号化が並列モードで機能するように、CTR モードが推奨されます。

<!-- Source EN PDF p.51, block 688 -->

### 5.2 なぜ理論値とは大きく異なる「perf_reports」の性能は? {#52-why-is-the-performance-in-perf_reports-much-different-from-the-theoretical-value}

<!-- Source EN PDF p.51, block 689 -->

回答: 理論値は、CRYPTO IP の動作周波数とハードウェア演算ユニットのサイクルから推定され、実際の動作におけるその他のオーバーヘッドは完全に無視されます。実際には、CRYPTO IP コンピューティング自体の時間オーバーヘッドに加えて、次の追加の時間オーバーヘッドが発生します。

<!-- Source EN PDF p.51, block 690 -->

1\。カーネル システム コールは時間がかかり、システム コールからカーネルに行き詰まったり、実行後にカーネルから戻ったりするのに時間がかかります。

<!-- Source EN PDF p.51, block 691 -->

2\。データ転送には時間のオーバーヘッドがかかり、物理的に非連続メモリの場合、ドライバーはデータを整理してコピーする必要もあり、これは CPU 周波数の影響を受けます。

<!-- Source EN PDF p.51, block 692 -->

3\。ハードウェア CRYPTO 自体は DMA を使用して移動および計算されるため、データ ブロックが大きいほどパフォーマンスは理論値に近づきますが、システム自体の制限により、データは無限にはなりません。デモで使用したブロックサイズは1MByteです。

<!-- Source EN PDF p.51, block 693 -->

4\。キャッシュの一貫性を確保するために、カーネル ドライバーでキャッシュを更新するのに費やされる時間。

<!-- Source EN PDF p.51, block 694 -->

5\。カーネル ドライバーの呼び出しオーバーヘッド (ハードウェア計算を実行するために受信したユーザー コンピューティング リクエストをパラレルからシリアルに変換するなど) (ここでのシリアル並列処理はコンピューティング リクエスト用であり、並列およびシリアル アルゴリズムは概念ではありません)、およびタスク スケジューリング オーバーヘッド。

<!-- Source EN PDF p.51, block 695 -->

### 5.3 並列と直列の理論値は 4 倍も異なるのに、実際の値はそれほど変わらないのはなぜですか? {#53-why-are-the-theoretical-values-of-parallel-and-serial-different-by-a-factor-of-4-but-the-actual-values-are-not-so-different}

<!-- Source EN PDF p.51, block 696 -->

回答: 質問 5.2 にリストされている時間コストは、シリアル アルゴリズムでも並列アルゴリズムでも基本的に同じです。シリアル モードでフレーム計算に固定の 10ms が消費され、ハードウェア計算に 90ms が必要だと仮定すると、シリアル モードはパフォーマンスの 90% を発揮できます。並列モードでの計算には 20ms かかり、並列モードは時間の 66% しか実行できません。

<!-- Source EN PDF p.52, block 697 -->

要約すると、フレームワークの余分なオーバーヘッドが極小で 0 に近づく場合にのみ、シリアル モードとパラレル モードの実際のパフォーマンスは理論上のパフォーマンスの 1:4 に達します。

<!-- Source EN PDF p.52, block 698 -->

## 6. .. リファレンス {#6-references}

<!-- Source EN PDF p.52, block 699 -->

## 7. . エクステンション {#7-appendix}

<!-- Source EN PDF p.52, block 700 -->

### 7.1 専門用語 {#71-professional-term}



> ソースの第 6 章と第 7 章および §7.1 には見出しのみが含まれています。 PDF の最終ページにはその後の本文はありません。これにより、空のソース セクションが明示的に記録されます。


{% endraw %}
