---
title: RKNN2 SDK V2.5.0・暗号化されたモデル展開
description: RKNN2 SDK V2.5.0・暗号化モデル展開・完全開発ガイドシリーズ
excerpt: 暗号化されたモデルの展開
translation_key: rknn-v250-sdk-guide-encryption
slug: rknn-v250-sdk-guide-encryption
lang: ja
date: '2026-10-29'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: ai
products: []
reference_products: []
tags:
- RKNN
- ツールキット2
- V2.5.0
- NPU
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

プラットフォーム参照:この記事は、ソースが示す SoCs、Linux/Android Runtime と Toolkit の組み合わせだけを含む、Rockchip RKNN2 SDK V2.5.0 開発ガイドに従います。 特長は、各セクションのチップ、SDK、ドライバー、カーネルの条件下で適用されます。すべてのArmSoMボードに自動的に適用されません。 実際のArmSoM BSP、NPUドライバ、ランタイム、モデルバージョンの展開前にご確認ください。 いいえArmSoMハードウェア検証が行われました。ログ、パフォーマンス図、サンプルはソースに属しています。

ソースと校正:中国語のV2.5.0(182ページ)に従う。英語、ロシア語、ドイツ語は英語V2.5.0(208ページ)に従います。 ソース固有の技術情報を保持します。 古いバージョンのコンテンツは、新しいバージョンの事実として提示されません。 中国語の図は中国語PDFから来ています。EN/RU/DE図は別々の抽出されたベクトルフローチャートを含む英語PDFから来ています。 元のセクションと式番号は残ります。 ソースのクロスリファレンスは、まだ古いチャプター番号を使用します。動的形状のキャパシティ例には、「1224+140=264」、TP_NORMサポートステートメントの競合、init()/rknn.val_perf()などの名前は、後のAPIの説明と異なる。 これらのソースの問題は、実行前に実際のV2.5.0 SDKヘッダー/API参照に対してチェックを要求します。 コードとパラメータは残ります。PDFのラッピングとテーブルの継続が修復されます。

[Rockchip RKNN2 SDK V2.5.0](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)

RKNN2 SDK V2.5.0・18/22**

[1. ソフトウェアスタックと基本概念](/ja/articles/rknn-v250-sdk-guide-overview/)

[2. 環境、バージョン、ボード接続](/ja/articles/rknn-v250-sdk-guide-environment/)

[3. 開発フローとインターフェースの選択](/ja/articles/rknn-v250-sdk-guide-workflow/)

[4. モデル変換と ONNX の編集](/ja/articles/rknn-v250-sdk-guide-conversion/)

[5. 量子化、混合量子化、QAT](/ja/articles/rknn-v250-sdk-guide-quantization/)

[6. 推論、精度、性能、メモリの評価](/ja/articles/rknn-v250-sdk-guide-evaluation/)

[7. Runtime のライフサイクル、レイアウト、メモリ](/ja/articles/rknn-v250-sdk-guide-runtime-basics/)

[8. ゼロコピー API と入出力の制約](/ja/articles/rknn-v250-sdk-guide-zero-copy/)

[9. C API によるデプロイとコード生成](/ja/articles/rknn-v250-sdk-guide-c-deployment/)

[10. Toolkit Lite2 による Python デプロイ](/ja/articles/rknn-v250-sdk-guide-lite-deployment/)

[11. Matmul API と行列レイアウト](/ja/articles/rknn-v250-sdk-guide-matmul/)

[12. NPU のマルチコア設定と性能](/ja/articles/rknn-v250-sdk-guide-multicore/)

[13. 動的形状モデルとデプロイ](/ja/articles/rknn-v250-sdk-guide-dynamic-shape/)

[14. マルチバッチ推論](/ja/articles/rknn-v250-sdk-guide-multi-batch/)

[15. RK3588/RK3576 の NPU SRAM](/ja/articles/rknn-v250-sdk-guide-sram/)

[16. キャッシュコヒーレンシとスパース推論](/ja/articles/rknn-v250-sdk-guide-cache-sparsity/)

[17. カスタム演算子：Python と C API](/ja/articles/rknn-v250-sdk-guide-custom-operators/)

**暗号化されたモデルの展開**

[19. 精度の問題の切り分け](/ja/articles/rknn-v250-sdk-guide-accuracy/)

[20. 性能分析とネットワーク最適化](/ja/articles/rknn-v250-sdk-guide-performance/)

[21. メモリ分析、共有、再利用](/ja/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ、エラー処理、参考資料](/ja/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

### 4.2.2 モデル暗号化の展開 {#422-model-encryption-deployment}

RKNN SDK は、RKNN モデルのオフライン暗号化と実行時に復号化をサポートしています。

モデル暗号化はモデル保護の1つの部分だけであり、完全に割れる危険を除去することはできません。ユーザーは、可能な限りモデルへの直接サードパーティのアクセスを回避し、システムレベルで全体的な保護を強化することをお勧めしています。

注意: 旧式な rknn.export_encrypted_rknn_model() / crypt_level スキームは、まだ互換性がないので、推奨しません。 こちらのセクションで説明するハイブリッド暗号化方式をご利用ください。

このスキームは、ハイブリッド暗号化アーキテクチャを採用しています。

AES-256-CTR:モデル本体を暗号化する対称暗号化(高性能、ランダムアクセス復号化をサポート)、256ビットのみ

RSA-OAEP: AESキー(安全な鍵の配分)を保護するために使用される非対称暗号化

主システム:

| 主キー | タイプ | オーナー | 目的 |
| --- | --- | --- | --- |
| ユーザーキー | AES-256対称キー | ユーザが生成する | モデルボディを暗号化/復号化 |
| RKキーペア | RSA-2048 の非対称的なキーの組 | RK によってプリインストール | パブリックキーは、ユーザーキーを暗号化します。チップに組み込まれた秘密鍵は、ユーザキーを復号化します |

暗号化されたファイル形式:

| オフセット | タイトル | コンテンツ |
| --- | --- | --- |
| 0 – 63 | 64バイト | RKNNファイルヘッダ(プレーンテキスト)、RKCEの暗号化インジケーターがオフセット24–47で書かれています |
| 64+ | ボディ | AES-256-CTR暗号化モデルボディ |

キーエンベロープファイル(user_key_iv.enc)は、RKKEヘッダー(16バイト)+ RSA- OAEP(AESキー ♠ AES IV)の形式を持っています。

#### 4.2.2.1 PC/SERVERの環境 {#4221-encryption-on-pcserver}

変換スクリプト、例、RK 公開鍵については、rknpu2 プロジェクトにおける暗号化例を参照してください。 rknpu2/examples/rknn_encrypt_demo 。

変換された .rknn モデルを暗号化するために、rknn_model_encrypt.py を使用します。

```text
python3 rknn_model_encrypt.py --model model.rknn \
                                --rk-pubkey rk_public_key.pem \
                                [--output-dir ./encrypted] \
                                [--aes-bits 256]
```

出力ファイル:

| ファイル | 説明 |
| --- | --- |
| model.rknn | 暗号化されたモデル(プレーンテキストRKNNヘッダー+ RKCEインジケータ+ AES-CTR暗号文) |
| model_key .bi n の | RSA-OAEP 暗号化キーエンベロープ(RKKEヘッダー付き)、モデルとともにデプロイ |

パブリックキー:rk_public_key.pemはRockchipによって提供されます。 ユーザキーがRK公開鍵で暗号化された後、チップに組み込まれたRSAプライベートキーのみを復号化できます。

#### 4.2.2.2 ボード上のエンクリプテッドモデルのロード {#4222-loading-encrypted-models-on-board}

実行時に、キーの封筒はrknn_init_extend.user_key、およびrknn_init()内部で復号化を実行します。 続いての推論フローは、プレーンテキストモデルのそれと同じです。 暗号化されたモデルは、ファイルパス(サイズは0に設定)から、またはメモリ内バッファとして読み込むことができます。

```text
#include "rknn_api.h"

/* 1. Load the key envelope into memory */
size_t key_env_size = 0;
void* key_env = load_file("model_key.bin", &key_env_size);
if (!key_env) {
    printf("load key envelope failed!\n");
    return -1;
}

/* 2. Pass the key envelope via rknn_init_extend.user_key */
rknn_init_extend init_ext;
rknn_decrypt_key_mem key_mem;
memset(&init_ext, 0, sizeof(rknn_init_extend));
key_mem.key_data = key_env;
key_mem.key_size = (uint32_t)key_env_size;
init_ext.user_key = &key_mem;

/* 3. rknn_init decrypts internally; subsequent usage is the same as a plaintext
model */
rknn_context ctx = 0;
int ret = rknn_init(&ctx, (void*)"model.rknn", 0, 0, &init_ext);
if (ret < 0) {
    if (ret == RKNN_ERR_KEY_INVALID)
        printf("key envelope invalid / RSA unwrap failed\n");
    else if (ret == RKNN_ERR_DECRYPT_FAILED)
        printf("AES-CTR model body decryption failed\n");
    else if (ret == RKNN_ERR_SOC_BIND_FAILED)
        printf("current SoC is not in the bound platform list\n");
    memset(key_env, 0, key_env_size);
    free(key_env);
    return -1;
}

/* 4. The user-side key memory can be released after rknn_init returns */
memset(key_env, 0, key_env_size);
free(key_env);

/* 5. Proceed with the normal inference flow: rknn_query / rknn_inputs_set /
rknn_run / ... */
```

メモリ所有権: rknn_decrypt_key_mem構造とkey_dataによって指されるバッファは、呼び出し元が所有しています。 実行時間は、rknn_init() 内のキー封筒をコピーします。そのため、呼び出し側は rknn_init() が返した後にリリースできます。 キーの漏れのリスクを低減するために、解放する前にキーメモリ(0に測定)をゼロにすることをお勧めします。

支えられたプラットホーム: RK3562/RK3566/RK3568/RK3576/RK3588/RV1126B/RV1106/RV1103B

#### 4.2.2.3 絶滅危惧種モデルの適合性/再利用 {#4223-compatibility-of-encrypted-models-with-external-memory-allocationreuse}

コンテキストを初期化する際には、暗号化されたモデルは内部メモリの再利用(内部メモリの外部割り当て)とのみ互換性があります。RKNN_FLAG_INTERNAL_ALLOC_OUTSIDEフラグで初期化し、rknn_set_internal_mem()を介して内部メモリを設定します。 複数のモデルは、内部メモリの同じブロックを再利用することができます。 詳細は、第5章3.3項の内部メモリ再利用セクションを参照してください。

暗号化されたモデルは、次の機能と互換性がありません。

重量共有: RKNN_FLAG_SHARE_WEIGHT_MEM フラグによる初期化はサポートされていません。

外部重み配分:rknn_set_weight_mem() による外部重み記憶の設定はサポートされていません。

コンテキスト再利用: rknn_dup_context() インターフェイスによるコンテキストの再利用はサポートされていません。

{% endraw %}
