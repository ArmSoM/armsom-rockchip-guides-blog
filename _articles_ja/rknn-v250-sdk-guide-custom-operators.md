---
title: RKNN2 SDK V2.5.0・カスタム演算子:PythonとC API
description: RKNN2 SDK V2.5.0・カスタム演算子:PythonとC API・完全開発ガイドシリーズ
excerpt: 'カスタム演算子: Python と C API'
translation_key: rknn-v250-sdk-guide-custom-operators
slug: rknn-v250-sdk-guide-custom-operators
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

RKNN2 SDK V2.5.0・17/22**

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

**カスタム演算子:PythonとC API**

[18. 暗号化モデルのデプロイ](/ja/articles/rknn-v250-sdk-guide-encryption/)

[19. 精度の問題の切り分け](/ja/articles/rknn-v250-sdk-guide-accuracy/)

[20. 性能分析とネットワーク最適化](/ja/articles/rknn-v250-sdk-guide-performance/)

[21. メモリ分析、共有、再利用](/ja/articles/rknn-v250-sdk-guide-memory/)

[22. FAQ、エラー処理、参考資料](/ja/articles/rknn-v250-sdk-guide-faq/)

{% raw %}

## 4.2 延長および保証 {#42-extensions-and-security}

### 4.2.1 カスタム オペレータ {#421-custom-operators}

#### 4.2.1.1 導入 {#4211-introduction}

RKNN SDK は、開発者が RKNN モデルの推論段階でカスタム演算子を定義し実行することを可能にする、カスタム演算子のためのメカニズムを提供します。 カスタム演算子を実装することで、開発者はモデルの機能性を拡張し、特定のハードウェア(CPUまたはGPU)を最適化して、ハードウェアリソースを最大限に活用し、推論速度を増加させることができます。 同時に、カスタム演算子の開発には、ディープラーニングのコンピューティング原則と、ターゲットハードウェアプラットフォームの特徴が深く理解し、正しい性とパフォーマンスを確保する必要があります。 現在、ONNXモデルのカスタム演算子のみがサポートされています。

RKNN カスタム オペレーターには主に 2 つの主要な手順が含まれます。

RKNN-Toolkit2 を使用して、カスタム演算子を登録し、RKNN モデルをエクスポートします。

カスタム演算子のCコード実装を記述し、RKNN APIを介してロード、登録、実行します。

全体的なプロセスは、次の図で示されます。

![図4-12 カスタム演算子を登録するプロセスの完成](/assets/images/rknn-v250/sdk-guide/en/p134-figure-01.webp)

図4-12 カスタム演算子を登録するプロセスの完成

#### 4.2.1.2 オーバーオール・プロセス {#4212-overall-process}

##### 4.2.1.2.1 RKNN-Toolkit2 を使用して、カスタム演算子を登録し、RKNNモデルをエクスポートします {#42121-use-rknn-toolkit2-to-register-custom-operators-and-export-rknn-models}

1. オンックスモデルを用意します。ONNX仕様によると、ユーザはカスタム演算子のopタイプ、名前、属性、入力/出力番号を設計し、オペレーターをonnxのトポロジーグラフ位置に差し込みます。 ユーザは、onnxパッケージが提供するAPIを使用してonnxモデルを設計し、エクスポートします。

2. 主に2つの機能インタフェースを含むカスタム演算子Pythonクラスを実装します。shape_infer()とcomput()、および rknn.reg_custom_op() を呼び出して、オペレータを登録します。

3. rknn.build()が正常に実行されている場合、推論は実行できます。そうしないと、ステップ2でshape_infer()コードの実装をチェックする必要があります。 シミュレーションを実行します。 シミュレーション結果が正しい場合は、RKNNモデルをエクスポートするためにrknn.export_rknn()インターフェイスを呼び出すことができます。 それ以外の場合は、ステップ2でcomput()コードをチェックする必要があります。

##### 4.2.1.2.2 カスタム演算子のCコード実装、ロード、登録、実行をRKNN APIで行います。 {#42122-c-code-implementation-of-the-custom-operator-load-register-and-execute-through-rknn-api}

1. rknn_custom_op.hのrknn_custom_opクラスに基づいて、カスタム演算子のCコード実装を書きます。 書面が完成したら、rknn_custom_opクラスに関する情報を記入してください。

2. rknn_register_custom_ops() に rknn_custom_op クラス情報を登録します。

3. 一般的な API またはゼロコピー API のプロセスを参照して、モデルをビルドおよびインフェールします。 カスタマイズしたオペレータの実装の正しいさを確認するには、モデル詳細ログとダンプ関数をオンにすることができます。

##### 4.2.1.2.3 RKNN-Toolkit2デバイスは、推論または精度分析を接続 {#42123-use-rknn-toolkit2-device-connected-inference-or-accuracy-analysis}

ユーザがカスタム演算子を含むモデルでデバイス接続された精度解析を実行する必要がある場合は、カスタム演算子のコールバック関数の実装コードを .so にコンパイルし、指定されたパスに置き、rknn_server を再起動する必要があります。 詳細は、第4章2.1.4.4.4.4項を参照してください。

#### 4.2.1.3 ピソン・プロセス {#4213-python-process}

現在、カスタム演算子をサポートしているのは onnx モデルのみであり、ユーザーは RKNN でサポートされている非 ONNX 標準演算子を追加できます。

非 ONNX 標準カスタム オペレータの追加は、ONNX オペレータ リストに存在しない新しいオペレータを追加するために使用されます。 ONNX 仕様を満たすことに加えて、オペレータは次の規則も満たす必要があります。

オペレータのop_typeは、ONNX標準演算子と同じではありません。 キャラクター「cst」で始めるのがおすすめです。

演算子は、各入出力の形状、データ型などを含め、他の演算子との接続関係を持たなければなりません。

演算子の入力属性は、単一の値または bool、int32、float32、および int64 型の配列をサポートします。

演算子定数入力は、bool、int32、float32、および int64 型をサポートします。この型は、量子化されていない ONNX モデルのデータ型を指します。

非 ONNX 標準演算子は ONNX SPEC の標準演算子ではないためです。したがって、ユーザーは、ONNX API または他のフレームワークの API を介して、非 ONNX 標準オペレーターを含む ONNX モデルを構築し、エクスポートする必要があります。

利便性のために、Softmaxの定義の簡単な変更は、ノンONNX標準演算子cstSoftmaxを含むONNXモデルを作成する例として使用されます。 変更方法は以下です。

```text
import onnx

path="test_softmax.onnx"
model=onnx.load(path)

for node in model.graph.node:
  if node.op_type =="Softmax":
    node.op_type = "cstSoftmax"
    ... # Modify the attribute definition of cstSoftmax, etc
onnx.save(model, "./test_softmax_custom.onnx")
```

カスタム オペレーターを含む onnx モデルを構築した後、Netron を使用して ONNX モデルを開いて、カスタム オペレーターが仕様を満たしているかどうかを確認できます。次に、次のようにカスタム オペレーター クラスを実装できます (カスタム Softmax を例にします)。

```text
import numpy as np
from rknn.api.custom_op import get_node_attr
class cstSoftmax:
  op_type = 'cstSoftmax'
  def shape_infer(self, node, in_shapes, in_dtypes):
    out_shapes = in_shapes.copy()
    out_dtypes = in_dtypes.copy()
    return out_shapes, out_dtypes
  def compute(self, node, inputs):
    x = inputs[0]
    axis = get_node_attr(node, 'axis')
    x_max = np.max(x, axis=axis, keepdims=True)
    tmp = np.exp(x - x_max)
    s = np.sum(tmp, axis=axis, keepdims=True)
    outputs = [tmp / s]
    return outputs
```

カスタム演算子は Python クラスである必要があります。

カスタム演算子クラスには、ONNX のカスタム演算子タイプの名前と一致している op_type という文字列変数が含まれている必要があります。

カスタム演算子クラスには、メンバー関数 shape_infer(自身、ノード、in_shapes、in_dtypes) が含まれている必要があります。 関数名とパラメータ名は一貫性がなければ、エラーが報告されます。 カスタム演算子の形状推論にこの関数が使われます。 ノードは、カスタム演算子の属性と入力および出力情報を含むONNXの演算子ノードオブジェクトです。 in_shapesは、オペレータのすべての入力の形状情報であり、フォーマットは[shape_0、shape_1、...]であり、リスト内の形状の型はリストです。 in_dtypesは、オペレータにすべての入力のdtype情報です。 フォーマットは[dtype_0, dtype_1, ...]で、リスト内のdtypeの型はnumpyのdtypeです。 また、この機能は、出力形状情報やオペレータのdtype情報をすべて返し、フォーマットはin_shapesとin_dtypesと一致しています。

カスタム演算子クラスには、メンバ関数 compute(self, node, inputs) が含まれている必要があります。また、関数名とパラメータ名は一貫してなければならず、エラーが報告されます。 カスタム演算子の推論にこの関数が使われます。 ノードは、カスタム演算子の属性と入力および出力情報を含むONNXの演算子ノードオブジェクトです。入力は、演算子の入力データであり、フォーマットは[array_0、array_1、...]で、リスト内のdtypeの型はnumpyのndarrayです。 また、この機能は入力と同じフォーマットで、オペレータのすべての出力データを戻す必要があります。

カスタム演算子にカスタム属性が含まれている場合は、 rknn.api.custom_op のインポート get_node_attr からカスタム演算子の属性値を得ることができます。

カスタム演算子クラスをコンパイルした後、 rknn.reg_custom_op() でオペレータクラスを登録できます。 登録後、 rknn.build() を呼び出して RKNN モデルを変換して生成できます。 カスタム演算子クラスは、モデル変換や推論などの通常の関数を確認できます。 特定の実装は、次の通りです(例としてカスタムSoftmaxを実行してください)。

```text
from rknn.api import RKNN
# Create RKNN object
rknn = RKNN(verbose=True)

# Pre-process config
print('--> Config model')
rknn.config(mean_values=[103.94, 116.78, 123.68], std_values=[58.82, 58.82, 58.82], quant_img_RGB2BGR=True,
target_platform='rk3566')
print('done')

print('--> Register cstSoftmax op')
ret = rknn.reg_custom_op(cstSoftmax())
if ret != 0:
  print('Register cstSoftmax op failed!')
  exit(ret)
print('done')

print('--> Loading model')
ret = rknn.load_onnx(model='mobilenet_v2.onnx')
if ret != 0:
  print('Load model failed!')
  exit(ret)
print('done')

# Build model
print('--> Building model')
ret = rknn.build(do_quantization=True, dataset='./dataset.txt')
if ret != 0:
  print('Build model failed!')
  exit(ret)
print('done')
```

rknn.reg_custom_op() は rknn.config() と rknn.load_xxx() の間に呼び出される必要があります。

#### 4.2.1.4 C API 開発 {#4214-c-api-deployment}

カスタム演算子でRKNNモデルを取得した後、デプロイメント用のC APIを呼び出します。 まず、カスタム演算子の構造とインターフェイスはrknn_custom_op.hヘッダーファイルにあり、開発者プログラムはこのヘッダファイルを含める必要があります。 カスタム演算子の登録と使用のプロセスは、以下の図に示されます。

![図4-13 カスタム演算子を登録するためのC API呼び出しプロセス](/assets/images/rknn-v250/sdk-guide/en/p138-figure-01.webp)

図4-13 カスタム演算子を登録するためのC API呼び出しプロセス

##### 4.2.1.4.1 カスタムオペレータ構造を初期化 {#42141-initialize-custom-operator-structure}

rknn文脈を作成した後、開発者はrknn_custom_op構造を作成し、カスタム演算子情報を設定する必要があります。 オペレータ情報には、以下が含まれます。

version: オペレーターのバージョン。

target: オペレーターの実行バックエンド。現在、CPU と GPU をサポートしています。

op_type: ONNXモデルの型と同じ演算子の型。

cl_kernel_name:OpenCLコードのcl_kernel関数名。 GPU 演算子を登録するときは、構成する必要があります。

cl_kernel_source:カスタム演算子またはOpenCLカーネル文字列の.clファイルのフルパス。 cl_source_size=0 では、.cl ファイルのフルパスを表しています。cl_source_size&gt;0 の場合、OpenCL カーネルコード文字列を表します。 GPU 演算子を登録するときは、構成する必要があります。

cl_source_size:cl_kernel_sourceのサイズ。 サイズは0と等しい特別な場合、それはcl_kernel_sourceがパスであることを意味します。

cl_build_options: OpenCLカーネルコンパイルオプション, 文字列として渡されます. GPU 演算子を登録するときは、構成する必要があります。

init: 任意、rknn_register_custom_opsで一度呼ばれます。

prepare: オプションで、コールバック関数をプリプロセッシングする。 毎回 rknn_run 準備と計算を実行します。 compute_native コールバック関数、実行の順番は最初に準備されます、計算/ compute_native 最後まで。

compute: 実装する必要があります。演算子計算コールバック関数。その入出力は NCHW float32 形式のデータです (nx モデルでは、入出力が int64 データ型の場合、int64 形式のデータになります)

compute_native: NULL に、予約済みです。

破壊して下さい:任意、rknn_destoryで一度実行されて。

init/prepare/compute コールバック関数のパラメータ定義仕様は次のとおりです。

rknn_custom_op_context* op_ctx: 不読コールバック機能のコンテキスト情報

rknn_custom_op_tensor*入力: 出力入力のテンサーのデータおよび情報

uint32_t n_inputs: 出力入力数

rknn_custom_op_tensor*出力:出力の10sorデータおよび情報

uint32_t n_outputs: 出力の出力数

破壊コールバック関数は1つのパラメーターしかありません: rknn_custom_op_context* op_ctx.

rknn_custom_op_context

ターゲット(実行バックエンドデバイス)、GPUコンテキスト、カスタム演算子プライベートコンテクスト、priv_dataが開発者(割り当て、読み込み、書き込み、破壊)によって管理されるpriv_dataが含まれています。 GPU コンテキストには、cl_context、cl_command_queue、および cl_kernel ポインタが含まれており、強制的なタイプ変換を通過して、対応するOpenCL オブジェクトを得ることができます。

priv_dataは、ユーザーが設定するか否かを選択できるポインタです。 通常の使用は、ユーザーが init() コールバック関数でリソースを作成することです。priv_data をメモリアドレスに置き、 prepare()/compute() コールバック関数で適用します。最後に、destro() コールバック関数内のリソースを破壊します。

rknn_custom_op_tensor

テンソル名、形状、サイズ、量子化パラメータ、仮想ベースアドレス、fd、データオフセット、その他の情報を含む入出力テンソル情報を表します。

コールバック関数の演算子の入力と出力のテンソルメモリを作成する必要はありません。 仮想アドレスに対応するデータは、comput() コールバック関数を入力すると準備が整います。 バーチャルアドレスの計算式は、Tensorの有効なアドレス=仮想ベースアドレス+データオフセットです。 メモメンバーのvirt_addrは仮想ベースアドレスを表し、メモメンバーのオフセットはデータオフセット(バイト)を表します。 ユーザーは、コールバック関数内の入力テンソルの有効アドレスを読み取り、以前のレイヤー演算子で計算された出力データにポイントし、出力テンソルの有効なアドレスを次のレイヤー演算子に送信する入力に対して読み込むことができます。

rknn_custom_op_attr

開発者は、rknn_custom_op_get_op_attr() インターフェイスを呼び出して属性フィールドに渡して属性情報を取得します。 属性情報は、rknn_custom_op_attr で表されます。 rknn_custom_op_attr の void 型バッファ、dtype および要素数はメモリセグメントを表します。 開発者は、dtype に基づく C/C++ のバッファポインター型を強制的にキャスティングすることで、対応する数値型の配列を得ることができます。

###### 4.2.1.4.1.1 Initコールバック関数 {#421411-init-callback-function}

これは、オペレーター情報の解析や、一時バッファーの割り当てなど、一時バッファーまたは入出力バッファーの初期化に使用されます。 init コールバック関数のサンプルコードは次のとおりです。

CPUオペレーター:

```text
/**
* cpu kernel init callback for custom op
*/
int custom_op_init_callback(rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* inputs, uint32_t n_inputs,
              rknn_custom_op_tensor* outputs, uint32_t n_outputs)
{
  printf("custom_op_init_callback\n");
  // create tmp buffer
  float* tmp_buffer = (float*)malloc(inputs[0].attr.n_elems * sizeof(float));
  op_ctx->priv_data = tmp_buffer;
  return 0;
}
```

GPU オペレーター:

```text
/**
* opencl kernel init callback for custom op
* */
int relu_init_callback_gpu(rknn_custom_op_context* op_ctx, rknn_custom_op_tensor* inputs, uint32_t n_inputs,
             rknn_custom_op_tensor* outputs, uint32_t n_outputs)
{
  printf("relu_init_callback_gpu\n");
  // 获取opencl context
  cl_context cl_ctx = (cl_context)op_ctx->gpu_ctx.cl_context;

  // create tmp cl buffer
  cl_mem* memObject = (cl_mem*)malloc(sizeof(cl_mem) * 2);
  memObject[0] = clCreateBuffer(cl_ctx, CL_MEM_READ_WRITE, inputs[0].attr.size, NULL, NULL);
  memObject[1] = clCreateBuffer(cl_ctx, CL_MEM_READ_WRITE, outputs[0].attr.size, NULL, NULL);
  op_ctx->priv_data = memObject;
  return 0;
}
```

###### 4.2.1.4.1.2 コールバック機能を用意する {#421412-prepare-callback-function}

このコールバック関数はフレーム推論ごとに呼び出され、現在は将来のために予約されています。

###### 4.2.1.4.1.3 コールバック関数の計算 {#421413-compute-callback-function}

カスタム演算子の計算関数です。 開発者は、入力と出力がNCHWまたはUNDEFINED形式のfloat32データであるカーネル関数を完成しなければなりません。

1. 計算コールバック(CPU)。 開発者が、Softmax 関数を実行するカスタムレイヤーを実装したいと仮定すると、CPU 演算子コンピュート関数の例は次のようになります。

```text
/**
 * float32 kernel implemetation sample for custom op
 * */
int compute_custom_softmax_float32(rknn_custom_op_context* op_ctx,
rknn_custom_op_tensor* inputs, uint32_t n_inputs,
                                 rknn_custom_op_tensor* outputs, uint32_t
n_outputs)
{
  unsigned char* in_ptr = (unsigned char*)inputs[0].mem.virt_addr +
inputs[0].mem.offset;
  unsigned char* out_ptr = (unsigned char*)outputs[0].mem.virt_addr +
outputs[0].mem.offset;
  int axis = 0;
  const float* in_data = (const float*)in_ptr;
  float* out_data = (float*)out_ptr;
  std::string name = "";
  rknn_custom_op_attr op_name;
  rknn_custom_op_get_op_attr(op_ctx, "name", &op_name);
  if (op_name.n_elems > 0 && op_name.dtype == RKNN_TENSOR_UINT8) {
    name = (char*)op_name.data;
  }

  rknn_custom_op_attr op_attr;
  rknn_custom_op_get_op_attr(op_ctx, "axis", &op_attr);
  if (op_attr.n_elems == 1 && op_attr.dtype == RKNN_TENSOR_INT64) {
    axis = ((int64_t*)op_attr.data)[0];
  }

  printf("op name = %s, axis = %d\n", name.c_str(), axis);
  float* tmp_buffer = (float*)op_ctx->priv_data;
  // kernel implemetation for custom op
  {
    int inside = 1;
    int outside = 1;
    int channel = 1;

    while (axis < 0) {
      axis += inputs[0].attr.n_dims;
    }

    for (int i = 0; i < axis; i++) {
      outside *= inputs[0].attr.dims[i];
    }
    channel = inputs[0].attr.dims[axis];
    for (int i = axis; i < inputs[0].attr.n_dims; i++) {
      inside *= inputs[0].attr.dims[i];
    }

    for (int y = 0; y < outside; y++) {
      const float* src_y = in_data + y * inside;
      float* dst_y = out_data + y * inside;
      float max_data = -FLT_MAX;
      float sum_data = 0.0f;

      for (int i = 0; i < inside; ++i) {
        max_data = fmaxf(max_data, src_y[i]);
      }
      for (int i = 0; i < inside; ++i) {
        tmp_buffer[i] = expf(src_y[i] - max_data);
        sum_data += tmp_buffer[i];
      }
      for (int i = 0; i < inside; ++i) {
        dst_y[i] = tmp_buffer[i] / sum_data;
      }
    }
  }
  return 0;
}
```

1. 計算コールバック関数(GPU)

GPU オペレーターの場合、開発者はコールバック関数で次の手順を実行できます。

開発者がOpenCLを買収 cl_context , cl_command_queue とりあえず cl_kernel オブジェクトから gpu_ctx でん rknn_custom_op_context . . . 開発者がデータ型変換を実行するために必要です。

必要に応じて、ユーザーは、op 入力または出力用のcl_memオブジェクトバッファを作成します。

cl_kernel の関数引数を設定します。

現在、OpenCLカーネル関数の引数の入力バッファデータがフロートのみをサポートしている。他のタイプはまだサポートされていない。

ゼロコピーが使用される場合、clImportMemoryARM は、入力テンソルのメモリを OpenCL cl_mem 構造にマップすることができます。 入力テンソルには既に入力データが含まれているため、再度コピーする必要はありません。 このプロセスは、priv_dataメンバーでcl_mem構造が記録され、最終的にpriv_dataは計算されたコールバックで読み、使用することができる。

ブロック方式でcl_kernelを実行します。

CLカーネル内の入力データをNCHWレイアウトで提供。

開発者がGPUの計算が完了した後にデータにアクセスするためにCPUが必要である場合、出力テンソルのキャッシュは、データを読み込む前にrknn_mem_sync関数を呼び出すことでフラッシュする必要があります。

開発者が、relu関数を実行するカスタムレイヤーを実装したいと仮定すると、GPU演算子コンピュート関数の例は次のようになります。

```text
/**
 * opencl kernel init callback for custom op
 * */
int compute_custom_relu_float32(rknn_custom_op_context* op_ctx,
rknn_custom_op_tensor* inputs, uint32_t num_inputs,
                              rknn_custom_op_tensor* outputs, uint32_t
num_outputs)
{
  std::string name = "";
  rknn_custom_op_attr op_name;
  rknn_custom_op_get_op_attr(op_ctx, "name", &op_name);
  if (op_name.n_elems > 0 && op_name.dtype == RKNN_TENSOR_UINT8) {
    name = (char*)op_name.data;
  }

  // get context
  cl_context cl_ctx = (cl_context)op_ctx->gpu_ctx.cl_context;

  // get command queue
  cl_command_queue queue = (cl_command_queue)op_ctx->gpu_ctx.cl_command_queue;

  // get kernel
  cl_kernel kernel = (cl_kernel)op_ctx->gpu_ctx.cl_kernel;

  // import input/output buffer
  const cl_import_properties_arm props[3] = {
    CL_IMPORT_TYPE_ARM,
    CL_IMPORT_TYPE_DMA_BUF_ARM,
    0,
  };

  cl_int status;
  cl_mem inObject = clImportMemoryARM(cl_ctx, CL_MEM_READ_WRITE, props,
&inputs[0].mem.fd,
                                    inputs[0].mem.offset + inputs[0].mem.size,
&status);
  if (status != CL_SUCCESS) {
    printf("Tensor: %s clImportMemoryARM failed\n", inputs[0].attr.name);
  }
  cl_mem outObject = clImportMemoryARM(cl_ctx, CL_MEM_READ_WRITE, props,
&outputs[0].mem.fd,
                                     outputs[0].mem.offset + outputs[0].mem.size,
&status);
  if (status != CL_SUCCESS) {
    printf("Tensor: %s clImportMemoryARM failed\n", outputs[0].attr.name);
  }

  int in_type_bytes = get_type_bytes(inputs[0].attr.type);
  int out_type_bytes = get_type_bytes(outputs[0].attr.type);
  int in_offset = inputs[0].mem.offset / in_type_bytes;
  int out_offset = outputs[0].mem.offset / out_type_bytes;
  unsigned int elems = inputs[0].attr.n_elems;

  // set kernel args
  int argIndex = 0;
  clSetKernelArg(kernel, argIndex++, sizeof(cl_mem), &inObject);
  clSetKernelArg(kernel, argIndex++, sizeof(cl_mem), &outObject);
  clSetKernelArg(kernel, argIndex++, sizeof(int), &in_offset);
  clSetKernelArg(kernel, argIndex++, sizeof(int), &out_offset);
  clSetKernelArg(kernel, argIndex++, sizeof(unsigned int), &elems);
  // set global worksize
  const size_t global_work_size[3] = {elems, 1, 1};

  // enqueueNDRangeKernel
  clEnqueueNDRangeKernel(queue, kernel, 1, NULL, global_work_size, NULL, 0, NULL,
NULL);

  // finish command queue
  clFinish(queue);

  // //cpu access data after sync to device
  // rknn_mem_sync(&outputs[0].mem, RKNN_MEMORY_SYNC_FROM_DEVICE);
  // // save output npy
  // char output_path[PATH_MAX];
  // sprintf(output_path, "%s/cpu_output%d.npy", ".", 0);
  // unsigned char* out_data = (unsigned char*)outputs[0].mem.virt_addr+outputs[0].mem.offset;
  // save_npy(output_path, (float*)out_data, &inputs[0].attr);
  return 0;
}
```

###### 4.2.1.4.1.4 破壊的なコールバック関数 {#421414-destroy-callback-function}

これは、カスタム オペレーターの一時バッファーまたは入出力バッファーを破棄するために使用されます。一時バッファを破棄するサンプルコードは次のとおりです。

CPUオペレーター

```text
/**
* cpu kernel destroy callback for custom op
*/
int custom_op_destroy_callback(rknn_custom_op_context* op_ctx)
{
  printf("custom_op_destroy_callback\n");
  // clear tmp buffer
  free(op_ctx->priv_data);
  return 0;
}
```

GPUオペレーター

```text
/**
* opencl kernel destroy callback for custom op
*/
int relu_destroy_callback_gpu(rknn_custom_op_context* op_ctx)
{
  // clear tmp buffer
  printf("relu_destroy_callback_gpu\n");
  cl_mem* memObject = (cl_mem*)op_ctx->priv_data;
  clReleaseMemObject(memObject[0]);
  clReleaseMemObject(memObject[1]);
  free(memObject);
  return 0;
}
```

##### 4.2.1.4.2 注文のオペレータを登録して下さい {#42142-register-custom-operator}

rknn_custom_op構造を設定した後、rknn_register_custom_ops() を呼び出して rknn_context に登録する必要があります。 このインターフェイスは、複数のカスタム演算子を同時に登録するのをサポートしています。

CPU のコンピュートコールバック関数をコンパイルした後、"cstSoftmax" と "ArgMax" という CPU カスタム演算子を登録するためのコード例は次のとおりです。

CPUオペレーター

```text
// CPU operators
rknn_custom_op user_op[2];
memset(user_op, 0, 2 * sizeof(rknn_custom_op));
strncpy(user_op[0].op_type, "cstSoftmax", RKNN_MAX_NAME_LEN - 1);
user_op[0].version = 1;
user_op[0].target = RKNN_TARGET_TYPE_CPU;
user_op[0].init = custom_op_init_callback;
user_op[0].compute = compute_custom_softmax_float32;
user_op[0].destroy = custom_op_destroy_callback;

strncpy(user_op[1].op_type, "ArgMax", RKNN_MAX_NAME_LEN - 1);
user_op[1].version = 1;
user_op[1].target = RKNN_TARGET_TYPE_CPU;
user_op[1].init = custom_op_init_callback;
user_op[1].compute = compute_custom_argmax_float32;
user_op[1].destroy = custom_op_destroy_callback;

ret = rknn_register_custom_ops(ctx, user_op, 2);
if (ret < 0) {
  printf("rknn_register_custom_ops fail! ret = %d\n", ret);
  return -1;
}
```

GPUオペレーター

GPU 演算子では、OpenCL カーネルの登録は 2 つの方法でサポートされます。定数文字列またはファイルパス。 rknn_custom_op構造のcl_source_sizeが0と等しい場合、cl_kernel_sourceはOpenCLカーネルのファイルパスを表しています。 cl_source_size が 0 を超えると、cl_kernel_source は OpenCL カーネル関数の文字列を表します。 文字列として保存されたrelu関数でOpenCLカーネルのサンプルコードは以下の通りです。

```text
char* cl_kernel_source = "#pragma OPENCL EXTENSION cl_arm_printf : enable"
    "#pragma OPENCL EXTENSION cl_khr_fp16 : enable "
    " __kernel void relu_float(__global const float* input, __global float* output, int "
    "in_offset, int out_offset, const unsigned int elems) "
    "{"
    " int gid = get_global_id(0);"
    " if (gid < elems) {"
    " float in_value = input[in_offset + gid];"
    " output[out_offset + gid] = in_value >= 0.f ? in_value : 0.f;"
    " }"
    "}"
    "__kernel void relu_half(__global const half* input, __global half* output, int in_offset, "
    "int out_offset, const unsigned int elems)"
    "{"
    " int gid = get_global_id(0);"
    " if (gid < elems) {"
    " half in_value = input[in_offset + gid];"
    " output[out_offset + gid] = in_value >= 0.f ? in_value : 0.f;"
    " }"
    "}";
```

OpenCLカーネル機能とGPUコンピュートコールバック機能が完成したら、rknn_custom_op構造配列を設定し、GPU演算子を登録できます。 GPU 演算子を登録するためのサンプルコードは以下の通りです。

```text
// GPU operators
rknn_custom_op user_op[1];
memset(user_op, 0, sizeof(rknn_custom_op));
strncpy(user_op->op_type, "cstSoftmax", RKNN_MAX_NAME_LEN - 1);
user_op->version = 1;
user_op->target = RKNN_TARGET_TYPE_GPU;
user_op->init = relu_init_callback_gpu;
user_op->compute = compute_custom_relu_float32;
user_op->destroy = relu_destroy_callback_gpu;
#ifdef LOAD_FROM_PATH
user_op->cl_kernel_source = "./custom_op.cl";
user_op->cl_source_size = 0;
#else
user_op->cl_kernel_source = cl_kernel_source;
user_op->cl_source_size = strlen(cl_kernel_source);
#endif
strcpy(user_op->cl_kernel_name, "relu_float");

ret = rknn_register_custom_ops(ctx, user_op, 1);
if (ret < 0) {
  printf("rknn_register_custom_ops fail! ret = %d\n", ret);
  return -1;
}
```

このインターフェイスを登録し、呼び出しする前に、カスタム演算子のop_typeを明確に定義し、オペレータ情報を用意して、rknn_custom_op配列を設定する必要があります。 各タイプのカスタム演算子は、登録インターフェイスを一度呼び出さなければならず、ネットワーク上の同じタイプの演算子は一度だけ呼び出される必要があります。

##### 4.2.1.4.3 モデル推論 {#42143-model-inference}

すべての演算子を登録した後、一般 API またはゼロコピー API プロセスを使用して推論を完了できます。

##### 4.2.1.4.4 接続されたデバイス精度分析 {#42144-connected-device-accuracy-analysis}

カスタム演算子のボード接続されたデバッグ機能には、rknn_serverバージョン&gt; = 1.6.0が必要です。

ボード接続のデバッグ中に、RKNN Server は dlopen を使用して、ユーザコンパイルのカスタム オペレータ プラグインライブラリを特定のディレクトリから オペレータ情報を取得する を開きます。 プラグインライブラリのアプローチでカスタム演算子を登録するには、ユーザーはget_rknn_custom_opという関数を実行しなければなりません。

ユーザーがカスタム オペレーターを含むモデルに対して接続デバイスの精度解析を実行する必要がある場合、具体的な手順は次のとおりです。

1. get_rknn_custom_op() 関数と必要なコールバック関数を実装し、対応するシステム用のライブラリにコンパイルします。 コンパイルされたプラグインライブラリ名は、例えば「librkcst_」でプレフィックスする必要があります。ライブラリ名はlibrkcst_relu.soです。

2. /vendor/lib64/ (Android arm64-v8a) または /usr/lib/rknpu/op_plugins (Linux) にプラグインを配置します。

3. ホストまたは上部のコンピュータでRKNN-Toolkit2のPythonインターフェイスを使用して、接続されたデバイスの精度分析を実行します。

get_rknn_custom_op 関数のサンプルコードは以下の通りです。

```text
std::vector<std::string> get_all_plugin_paths(std::string plugin_dir)
{
  std::vector<std::string> plugin_paths;
  if (access(plugin_dir.c_str(), 0) != 0) {
    fprintf(stderr, "Can not access plugin directory: %s, please check it!\n",
plugin_dir.c_str());
  }

  DIR* dir;
  struct dirent* ent;
  const char* prefix = RKNN_CSTOP_PLUGIN_PREFIX; // All library file names should start with this prefix

  if ((dir = opendir(plugin_dir.c_str())) != NULL) {
    while ((ent = readdir(dir)) != NULL) {
      if (ent->d_type == DT_REG) {
        const char* filename = ent->d_name;
        size_t len = strlen(filename);

        if (len > 10 && strncmp(filename, prefix, strlen(prefix)) == 0) {
         printf("Found plugin: %s file in %s\n", filename, plugin_dir.c_str());
         plugin_paths.push_back(plugin_dir + "/" + filename);
        }
      }
    }
    closedir(dir);
  } else {
    fprintf(stderr, "Unable to open directory");
  }

  return plugin_paths;
}

// the default path of the custom operator plugin libraries
std::string plugin_dir =
#if defined(__ANDROID__)
# if defined(__aarch64__)
    "/vendor/lib64/";
# else
    "/vendor/lib/";
# endif // __aarch64__
#elif defined(__linux__)
    "/usr/lib/rknpu/op_plugins/";
#endif

std::vector<std::string> plugin_paths = get_all_plugin_paths(plugin_dir);
std::vector<void*> so_handles;
for (auto path : plugin_paths) {
printf("load plugin %s\n", path.c_str());
void* plugin_lib = dlopen(path.c_str(), RTLD_NOW);
char* error = dlerror();
if (error != NULL) {
    fprintf(stderr, "dlopen %s fail: %s.\nPlease try to set 'export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:%s'\n",
           path.c_str(), error, plugin_dir.c_str());
    dlclose(plugin_lib);
    return -1;
}
printf("dlopen %s successfully!\n", path.c_str());
get_custom_op_func custom_op_func = (get_custom_op_func)dlsym(plugin_lib,
"get_rknn_custom_op");
error = dlerror();
if (error != NULL) {
    fprintf(stderr, "dlsym fail: %s\n", error);
    dlclose(plugin_lib);
    return -1;
}

rknn_custom_op* user_op = custom_op_func();
ret = rknn_register_custom_ops(ctx, user_op, 1);
if (ret < 0) {
    printf("rknn_register_custom_ops fail! ret = %d\n", ret);
    return -1;
}
so_handles.push_back(plugin_lib);
}
```

プラグインライブラリには、次のメモがあります。

カスタム演算子プラグインライブラリは、カスタム演算子を1つだけ登録できます。 複数のカスタム演算子を登録する必要がある場合は、複数のプラグインライブラリを作成する必要があります。

プラグインライブラリの名前は、librkcst_ で始まり、.so で終わる必要があります。

C++コードでプラグインライブラリが実装されている場合は、Cインタフェースの関数シンボルを正しく開くためには、次のマクロは関数定義の前後に追加されなければなりません。

```text
#ifdef __cplusplus
extern "C" {
#endif

//code

#ifdef __cplusplus
} // extern "C"
#endif
```

dlopen がプラグインライブラリをロードできなかった場合は、LD_LIBRARY_PATH 環境変数が設定されているかを確認し、プラグインライブラリを含むディレクトリが環境変数で指定されたパスにあるかどうかを確認してください。

{% endraw %}
