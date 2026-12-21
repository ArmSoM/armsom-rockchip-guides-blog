---
title: RockchipRKADKアプリケーション開発ガイド
description: RockchipRKADKアプリケーション開発ガイド — V2.3.2
excerpt: RockchipRKADKアプリケーション開発ガイド
translation_key: 193-rockchip-rkadk
slug: 193-rockchip-rkadk
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- ArmSoM
- Rockchip
- RKADK
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipRKADKアプリケーション開発ガイド

中国語と英語のRockchipRKADK V2.3.2ソースに基づいて、14の技術的な章、API、タイプ定義、例を保持します。 このArmSoMプラットフォームのリファレンスでは、特定のボード、SoC、SDK/BSP、カーネル、周辺機器をチェックする必要があります。ArmSoMボードは、すべてのArmSoMボードのサポートを確立していません。 ソース文書から受ける例 コマンドやハードウェアテストは実行されません。

第三章 数値化は異なる:中国語は3.1概要、3.2 APIリファレンス、3.3データタイプがあります。英語は、章と数字API/types 3.1/3.2の直後に概要を置きます。 各言語は、そのソース番号を保持します。 中国語 3.3.6 は `RKADK_MUXER_MANUAL_SPLIT_ATTR_S` を題材にしています。英語 3.2.6 は `RKADK_REC_MANUAL_SPLIT_ATTR_S` を言います。 実際のSDKヘッダーをタイプを選ぶ前にチェックします。 `RKADK_RECORD_Single_Stop`の英語宣言は、`RKADK_STREAM_TYPE_EenStrmType`に加わり、ソースのスペルが保持され、タイプ/引数の分離はSDKに対して検証する必要があります。

ソースリリースは2025-08-04の日付です。 手動構造型タイプデフは、`MUXER_MANUAL_SPLIT_ATTR_S`で終了します。このタイプ列の見出しにもかかわらず、以下の手動式列挙式が`RKADK_MUXER_MANUAL_SPLIT_ATTR_S`で終了します。 これらのソース定義は保持され、検証可能なSDKヘッダーとして扱われるべきではありません。 `RKADK_MUXER_Disbale`、`librokadk.so`、`RGBA9888`、`RV1103/RV1103` は、プレーヤープラットフォームリストのソースコードもソースのスペルです。SDK から確認します。 スペースは、パラメータ、ポインタ、識別子を変更することなく、ラップされた宣言行で復元されています。

| SoC | Linux |
| --- | --- |
| RV1126/RV1109 | 4.19 |
| RV1106/RV1103 | 5.10 |
| RV1103B | 5.10 |
| RK3576 | 6.10 |
| RV1126B | 6.10 |

## 1. . システム概要 {#1-system-overview}

Rkadkは、ビデオ録画、写真キャプチャ、再生、プレビューなどの基本的かつ汎用的なコンポーネントを提供し、アプリケーション開発の難しさを簡素化し、オーディオおよびビデオ録画関連のソフトウェアの急速な発展をサポートしました。 このコンポーネントは、単一プロセス機能の実装のみをサポートしています。 特に注意を払っていなければ、同時に複数のプロセスをサポートしていません。

### 1.1 バージョンの紹介 {#11-version-introduction}

バージョン1.x.x: マスターリポジトリに対応する、rkmediaとrockitに基づいてさらなるカプセル化。 バージョン 2.x.x: 開発リポジトリに対応する、ロックに基づいてさらなるカプセル化。

## 2. . レコード {#2-record}

### 2.1 概要 {#21-overview}

基本的なビデオ録画機能を提供し、製品に次の機能を提供します。 録画タスクの作成と破壊 開始と停止 録画ファイルの手動スライス 時間経過録画 録画ファイル タイムラプス録画 録画前録画 映像・イン・ピクチャー(PiP) 録音タスクは、パラメータモジュールを介してビデオとオーディオ情報を取得し、VENC(ビデオエンコーディング)を開始および停止し、AENC(オーディオエンコーディング)を起動し、muxerモジュールを呼び出して、録画ファイルを作成し、ファイルを書き込み、ファイルをファイルにフレームを作成して、MPXMLを書き込みます。 各録画タスクは、複数の録音ファイルに対応しています。 各ファイルはビデオエンコーディングチャンネルに対応し、音声録音が必要な場合は、オーディオエンコーディングチャンネルを追加する必要があります。 同じ録音タスクの下の複数の録画ファイルには、同じ録画タイプ、同じスライシング条件、およびタイムラプス録画モードの同じ時間ラプス間隔があります。 録画時間が異なる場合も設定できます。

投稿AI ISP:RV1106/RV1126/RV1109チップは、薄暗い環境での騒音低減とAI ISPを介してVI出力画像のインテリジェントな強化処理をサポートし、影をドラッグすることなく、より鮮明な画像を表示することができ、低雑音、そして薄暗い環境でも。

### 2.2 API リファレンス {#22-api-reference}

#### 2.2.1 RKADK_RECORD_Create {#221-rkadk_record_create}

**記述**

ビデオ録画タスクを作成します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_Create(RKADK_RECORD_ATTR_S *pstRecAttr, RKADK_MW_PTR *ppRecorder);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstRecAttr | タスク属性の記録 | 入力 |
| ppRecorder | 記録タスクポインタを作成 | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

**通知**

各録画タスクは、同時に2つの録画ファイルの最大をサポートしています。 各録画ファイルは、少なくとも1つのビデオストリームを1つ以上使用し、1つのビデオストリームと1つのオーディオストリームを同時にカプセル化してサポートする必要があります。 同じタスクの生成を繰り返しサポートしません。 録音タスクを作成した後、RKADK_RECORD_Startは録画を開始するように呼び出される必要があります。 映像の内Picture機能を有効にするには、stPipAttrがRKADK_RECORD_Createで有効化し、ピクチャーイン・ピクチャーパスウェイを作成します。

**例**

rkadk_record_test.

**その他**

RKADK_RECORD_Destroy.

#### 2.2.2 RKADK_RECORD_Destroy {#222-rkadk_record_destroy}

**記述**

破壊的なビデオタスク。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_Destroy(RKADK_MW_PTR pRecorder);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pRecorder | タスクを録音するためのポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

**通知**

RKADK_RECORD_Destroyインターフェイスは録画タスクを作成した後にのみ使用できます。 録画タスクのみが破棄でき、同じ録画タスクの繰り返し破壊はサポートされません。

**例**

rkadk_record_test.

**その他**

RKADK_RECORD_Create

#### 2.2.3 RKADK_RECORD_Start {#223-rkadk_record_start}

**記述**

録音タスクの開始

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_Start(RKADK_MW_PTR pRecorder);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pRecorder | タスクを録音するためのポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

**通知**

RKADK_RECORD_Startインターフェイスは録画タスクを作成した後にのみ使用できます。 停止後に録画タスクを再起動できます。

**例**

rkadk_record_test.

**その他**

RKADK_RECORD_Stop

#### 2.2.4 RKADK_RECORD_Stop {#224-rkadk_record_stop}

**記述**

録画タスクをストップします。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_Stop(RKADK_MW_PTR pRecorder);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pRecorder | タスクを録音するためのポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

**通知**

RKADK_RECORD_Stopインターフェイスは録画タスクを作成した後にのみ使用できます。 同じ録画タスクを繰り返し停止してもサポートされません。

**例**

rkadk_record_test.

**その他**

RKADK_RECORD_Start

#### 2.2.5 RKADK_RECORD_Single_Start {#225-rkadk_record_single_start}

**記述**

指定されたストリームの記録タスクを開始します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_Single_Start(RKADK_MW_PTR pRecorder, RKADK_STREAM_TYPE_E enStrmType);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pRecorder | タスクを録音するためのポインタ | 入力 |
| enStrmType | ストリームタイプ | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

**注意**

RKADK_RECORD_Single_Startインターフェイスは録画タスクを作成した後にのみ使用できます。 RKADK_RECORD_Single_Stopと組み合わせて使用。 停止後に録画タスクを再起動するサポート。

**例**

rkadk_record_test.

**関連トピック**

RKADK_RECORD_Single_Stop.

#### 2.2.6 RKADK_RECORD_Single_Stop {#226-rkadk_record_single_stop}

**記述**

指定されたストリームの記録タスクを停止します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_Single_Stop(RKADK_MW_PTR pRecorder, RKADK_STREAM_TYPE_EenStrmType);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pRecorder | タスクを録音するためのポインタ | 入力 |
| enStrmType | ストリームタイプ | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

**注意**

RKADK_RECORD_Stopインターフェイスは録画タスクを作成した後にのみ使用できます。 RKADK_RECORD_Single_Start と組み合わせて使用してください。 同じ録画タスクを繰り返し停止するサポートはありません。

**例**

rkadk_record_test.

**関連トピック**

RKADK_RECORD_Single_Start

#### 2.2.7 RKADK_RECORD_Reset {#227-rkadk_record_reset}

**記述**

録画タスクを再構成します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_Reset(RKADK_MW_PTR *ppRecorder);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ppRecorder | タスクを録音するためのポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

**通知**

RKADK_RECORD_Resetインターフェイスは録画タスクを作成した後にのみ使用できます。 解像度、フレームレート、ビットレート、エンコーディングタイプ、または録音タイプを切り替えるときは、RKADK_PARAM_SetCamParam API を使用して、ini ファイルのレコードモジュールのパラメータをリセットします。 RV1126/RV1109 および RK3576 は決断および符号化のタイプの動的転換を支えません。 あなたへ

RKADK_RECORD_Destroy を最初に必要とし、新しい解像度やエンコーディングタイプを設定し、最後に RKADK_RECORD_Create を再び設定します。 レコードや他のモジュールがVIチャンネルを共有している場合、レコードとマルチプレックスモジュールの解像度はVICとVENCの解像度の不一致を避けるために同時に切り替える必要があります。

**例**

rkadk_record_test.

**その他**

なし

#### 2.2.8 RKADK_RECORD_ManualSplit {#228-rkadk_record_manualsplit}

**記述**

手動でビデオファイルを分割します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_ManualSplit(RKADK_MW_PTR pRecorder, RKADK_REC_MANUAL_SPLIT_ATTR_S *pstSplitAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pRecorder | タスクを録音するためのポインタ | 入力 |
| pstSplitAttr | 手動分割属性パラメータ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

**通知**

RKADK_RECORD_ManualSplitインターフェイスは録画タスクを作成した後にのみ使用できます。 ビデオファイルの手動分割が終了していないときにビデオファイルの繰り返しマニュアル分割をサポート。

**例**

rkadk_record_test.

**その他**

いいえ

#### 2.2.9 RKADK_RECORD_GetAencChn {#229-rkadk_record_getaencchn}

**記述**

AENCチャンネルIDを動画で取得します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_GetAencChn();
```

**返り値**

録画に使用する AENC チャンネル ID。

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

#### 2.2.10 RKADK_GetThmInMp4 {#2210-rkadk_getthminmp4}

**記述**

MP4ファイルからサムネイルデータを取得します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_GetThmInMp4(RKADK_U32 u32CamId, RKADK_CHAR *pszFileName, RKADK_U8 *pu8Buf, RKADK_U32 *pu32Size);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| pszFileName | MP4ファイルパス | 入力 |
| pu8バス | 入力:サムネイルデータストレージポインター、出力:実際のサムネイルデータ | 入力/出力 |
| pu32サイズ | 入力: pu8Bufの長さ、出力: 実際のサムネイルのデータ長さ | 入力/出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_thumb.h ライブラリファイル: librkadk.so

**例**

rkadk_thumb_test

**その他**

なし

#### 2.2.11 RKADK_GetThmInMp4Ex {#2211-rkadk_getthminmp4ex}

**記述**

MP4はサムネイル拡張インターフェースを取得し、MP4ファイルからサムネイルデータを取得し、出力サムネイルの型と解像度を指定するサポートを行います。 RKADK_ThmBufFree と併用して使用する必要があります。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_GetThmInMp4Ex(RKADK_U32 u32CamId, RKADK_CHAR *pszFileName, RKADK_THUMB_ATTR_S *pstThumbAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| pszFileName | MP4ファイルパス | 入力 |
| pstThumbAttr | サムネイル属性構造ポインタ | 入力/出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_thumb.h ライブラリファイル: librkadk.so

**例**

rkadk_thumb_test

**その他**

RKADK_ThmBufFree

#### 2.2.12 RKADK_ThmBufFree {#2212-rkadk_thmbuffree}

**記述**

RKADK_GetThmInMp4Ex でリクエストされたメモリを解放します。 RKADK_GetThmInMp4Ex と併用して使用しなければなりません。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_ThmBufFree(RKADK_THUMB_ATTR_S *pstThumbAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstThumbAttr | サムネイル属性構造ポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_thumb.h ライブラリファイル: librkadk.so

**例**

rkadk_thumb_test

**その他**

RKADK_GetThmInMp4Ex

#### 2.2.13 RKADK_RECORD_SetRotation {#2213-rkadk_record_setrotation}

**記述**

レコード回転を設定します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_SetRotation(RKADK_MW_PTR pRecorder, ROTATION_E enRotation, RKADK_STREAM_TYPE_E enStreamType);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pRecorder | タスクを録音するためのポインタ | 入力 |
| enRotation | 回転角度 | 入力 |
| enStreamType | ストリームタイプ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

**例**

rkadk_record_test

#### 2.2.14 RKADK_RECORD_ToggleMirror {#2214-rkadk_record_togglemirror}

**記述**

レコードミラーをセットして下さい。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_ToggleMirror(RKADK_MW_PTR pRecorder, RKADK_STREAM_TYPE_E enStrmType, bool mirror);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pRecorder | タスクを録音するためのポインタ | 入力 |
| enStreamType | ストリームタイプ | 入力 |
| ミラー | 鏡を有効にするかどうか | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

#### 2.2.15 RKADK_RECORD_ToggleFlip {#2215-rkadk_record_toggleflip}

**記述**

レコードフリップを設定します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_ToggleFlip(RKADK_MW_PTR pRecorder, RKADK_STREAM_TYPE_E enStrmType, bool flip);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pRecorder | タスクを録音するためのポインタ | 入力 |
| enStreamType | ストリームタイプ | 入力 |
| フリップ | フリップを有効にするかどうか | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

#### 2.2.16 RKADK_RECORD_FileCacheInit {#2216-rkadk_record_filecacheinit}

**記述**

ファイルキャッシュの初期化は、ファイルの作成を円滑にすることを目的としています。 ファイルキャッシュを有効にすると、ファイルがDirectIOを介してストレージデバイスに書かれていることを意味します。カーネルのキャッシュメカニズムは有効ではありません。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_FileCacheInit(FILE_CACHE_ARG *pstFileCacheAttr)
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstFileCacheAttr | ファイルキャッシュ属性ポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

**通知**

File Cache は既定では無効です。有効にするには file_cache_env 環境変数を設定する必要があります。

```text
export file_cache_env=1
```

ファイルキャッシュが有効になっている場合、このインターフェイスはRKADK_RECORD_Createの前に呼び出されなければなりません。一度だけ呼び出しる必要はなく、呼び出しする必要はありません。 ファイルキャッシュを有効にすると、追加のメモリが必要になります。メモリサイズは u32 TotalCache で決定されます。 このインターフェイスはRKADK_RECORD_FileCacheDeInitと組み合わせて使用しなければなりません

**例**

rkadk_record_test

#### 2.2.17 RKADK_RECORD_FileCacheDeInit {#2217-rkadk_record_filecachedeinit}

**記述**

脱硝ファイルキャッシュ

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_FileCacheDeInit();
```

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

**通知**

一緒に使う必要があります。 RKADK_RECORD_FileCacheInit . . . ファイルキャッシュが有効になっている場合、このインターフェイスは後に呼び出される必要があります。 RKADK_RECORD_Destroy それ以外の場合は、呼び出しする必要はありません。 rkadk_record_test

#### 2.2.18 RKADK_RECORD_FileCacheSetMode {#2218-rkadk_record_filecachesetmode}

**記述**

ファイルキャッシュの録画タイプを設定します。

**Syntax**(シンタックス)**

```c
void RKADK_RECORD_FileCacheSetMode(RKADK_REC_TYPE_E enRecType);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| enRecType | 記録のタイプ | 入力 |

**お問い合わせ**

ヘッダーファイル: rkadk_record.h ライブラリファイル: librkadk.so

**注意**

ファイルキャッシュを有効にした後、録画タイプを切り替えると、この API は、File Cache の新しい録画タイプを設定するように呼び出される必要があります。 rkadk_aov_record_test

#### 2.2.19 RKADK_MEDIA_EnablePostIsp {#2219-rkadk_media_enablepostisp}

**記述**

インターフェイスに加えて、AI ISP投稿を有効にします。また、センサーのiniでpost_aiispを設定することで、AI ISP投稿を有効にすることもできます。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MEDIA_EnablePostIsp(RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType, RKADK_POST_ISP_ATTR_S *pstPostIspAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| enStrmType | ストリームタイプ | 入力 |
| pstPostIspAttr | 投稿 AI ISP属性ポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_media_comm.h ライブラリファイル: librkadk.so

#### 2.2.20 RKADK_MEDIA_SetPostIspAttr {#2220-rkadk_media_setpostispattr}

**記述**

動的に投稿AI ISP属性を設定します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MEDIA_SetPostIspAttr(RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType, bool bEnable, RKADK_POST_ISP_ATTR_S *pstPostIspAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| enStrmType | ストリームタイプ | 入力 |
| bEnable | 投稿 AI ISP 機能スイッチ、動的属性 | 入力 |
| pstPostIspAttr | 投稿 AI ISP属性ポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_media_comm.h ライブラリファイル: librkadk.so

#### 2.2.21 RKADK_RECORD_SetPipAttr {#2221-rkadk_record_setpipattr}

**記述**

動的に画像内ピクチャー(PiP)属性を設定します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RECORD_SetPipAttr(RKADK_MW_PTR pRecorder, RKADK_PIP_ATTR_S *pstPipAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pRecorder | タスクを録音するためのポインタ | 入力 |
| pstPipAttr | 映像内画像属性 | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダファイル: rkadk_record.h

ライブラリファイル: librkadk.so 注意 絵の内Picture機能を有効にするには、それを有効にする必要があります stPipAttr いつか RKADK_RECORD_Create それから映像の内Pictureの経路を作成します。

### 2.3 データの種類 {#23-type-of-data}

ビデオ録画モジュールは、主に次のデータタイプを提供します。 RKADK_MW_PTR: タスクを録音するポインター RECORD_FILE_NUM_MAX: 単一の記録タスク RKADK_REC_EVENT_CALLBACK_FN によって同時に記録されたファイルの最大数: イベントコールバック関数ポインター RKADK_REC_TYPE_E: レコードの種類列挙 RKADK_REC_REQUEST_FILE_NAMES_FN: リクエストビデオファイル名機能ポインター RKADK_REC_PTS_CALLBACK_FN: ビデオフレームタイムスタンプコールバック関数ポインター RKADK_RECORD_ATTR_S: 記録タスク属性構造 RKADK_REC_MANUAL_SPLIT_ATTR_S: 手動で分割された属性構造 FILE_CACHE_ARG: ファイルキャッシュ属性構造 RKADK_POST_ISP_ATTR_S: 投稿 AI ISP属性構造 RKADK_MOUNT_SDCARD_FN: SDカード実装機能ポインター RKADK_AOV_ATTR_S: AOV属性構造 RKADK_PIP_ATTR_S: 絵付け属性構造

#### 2.3.1 パブリックデータタイプ {#231-public-data-types}

**記述**

基本的なデータ型を定義します。

**定義**

```text
typedef unsigned char RKADK_U8;
typedef unsigned short RKADK_U16;
typedef unsigned int RKADK_U32;

typedef signed char RKADK_S8;
typedef short RKADK_S16;
typedef int RKADK_S32;

typedef unsigned long RKADK_UL;
typedef signed long RKADK_SL;
typedef float RKADK_FLOAT;
typedef double RKADK_DOUBLE;

#ifndef _M_IX86
typedef unsigned long long RKADK_U64;
typedef long long RKADK_S64;
#else
typedef unsigned __int64 RKADK_U64;
typedef __int64 RKADK_S64;
#endif

typedef char RKADK_CHAR;
#define RKADK_VOID void

typedef unsigned int RKADK_HANDLE;

typedef RKADK_VOID *RKADK_MW_PTR;

typedef char (*ARRAY_FILE_NAME)[RKADK_MAX_FILE_PATH_LEN];

typedef enum {
  RKADK_FALSE = 0,
  RKADK_TRUE = 1,
} RKADK_BOOL;

#ifndef NULL
#define NULL 0L
#endif

#define RKADK_NULL 0L
#define RKADK_SUCCESS 0
#define RKADK_FAILURE (-1)
```

#### 2.3.2 RKADK_MW_PTR {#232-rkadk_mw_ptr}

**記述**

タスクポインタを定義する

**定義**

```text
typedef RKADK_VOID *RKADK_MW_PTR;
```

#### 2.3.3 RKADK_MAX_SENSOR_CNT {#233-rkadk_max_sensor_cnt}

**記述**

対応するセンサー数を最大で定義し、実際の状況に応じて調整できます。

**定義**

```text
#define RKADK_MAX_SENSOR_CNT 8
```

#### 2.3.4 RECORD_FILE_NUM_MAX {#234-record_file_num_max}

**記述**

単一の記録タスクで同時に記録されたファイルの最大数を定義します。

**定義**

```text
#define RECORD_FILE_NUM_MAX 2
```

#### 2.3.5 RKADK_REC_EVENT_CALLBACK_FN {#235-rkadk_rec_event_callback_fn}

**記述**

ビデオイベントコールバック関数ポインターを定義します。

**定義**

```text
typedef RKADK_MUXER_EVENT_CALLBACK_FN RKADK_REC_EVENT_CALLBACK_FN;
```

**関連データの種類とインターフェイス**

RKADK_MUXER_EVENT_CALLBACK_FN

#### 2.3.6 RKADK_REC_TYPE_E {#236-rkadk_rec_type_e}

**記述**

録画タイプの列挙を定義します。

**定義**

```text
typedef RKADK_MUXER_REC_TYPE_E RKADK_REC_TYPE_E;
```

**関連データの種類とインターフェイス**

RKADK_MUXER_REC_TYPE_E

#### 2.3.7 RKADK_REC_REQUEST_FILE_NAMES_FN {#237-rkadk_rec_request_file_names_fn}

**記述**

コールバック関数ポインタを定義して、ビデオファイル名をリクエストします。

**定義**

```text
typedef RKADK_S32 (*RKADK_REC_REQUEST_FILE_NAMES_FN)(RKADK_MW_PTR pRecorder, RKADK_U32
u32FileCnt, RKADK_CHAR(*paszFilename)[RKADK_MAX_FILE_PATH_LEN]);
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| pRecorder | タスクを録音するためのポインタ |
| u32FileCntの | 要求されたファイル名の数 |
| paszFilename | ファイル名バッファを格納する |

**関連データの種類とインターフェイス**

RKADK_MW_PTR RKADK_RECORD_ATTR_S

#### 2.3.8 RKADK_REC_PTS_CALLBACK_FN {#238-rkadk_rec_pts_callback_fn}

**記述**

ビデオフレームタイムスタンプコールバック関数ポインターを定義します。

**定義**

```text
typedef RKADK_MUXER_PTS_CALLBACK_FN RKADK_REC_PTS_CALLBACK_FN;
```

**関連データの種類とインターフェイス**

RKADK_MUXER_PTS_CALLBACK_FN RKADK_RECORD_ATTR_S

#### 2.3.9 RKADK_MOUNT_SDCARD_FN {#239-rkadk_mount_sdcard_fn}

**記述**

SDカードの取り付け機能ポインターを定義します。

**定義**

```text
typedef int (*RKADK_MOUNT_SDCARD_FN)(void);
```

**関連データの種類とインターフェイス**

RKADK_RECORD_ATTR_S

#### 2.3.10 RKADK_RECORD_ATTR_S {#2310-rkadk_record_attr_s}

**記述**

レコードタスク属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_S32 s32CamID;                                  /* Camera ID */
  RKADK_U32 u32FragKeyFrame;
  RKADK_REC_REQUEST_FILE_NAMES_FN pfnRequestFileNames; /* rec callbak */
  RKADK_REC_EVENT_CALLBACK_FN pfnEventCallback;        /* event callbak */
  RKADK_AOV_ATTR_S stAovAttr;
  RKADK_POST_ISP_ATTR_S *pstPostIspAttr;
  RKADK_MOUMNT_SDCARD_FN pfnMountSdcard;
  RKADK_PIP_ATTR_S stPipAttr[RECORD_FILE_NUM_MAX];
  RKADK_U32 u32GetThumbTime[RECORD_FILE_NUM_MAX];      /* get thumbnail delay time(ms) when
enbale file cache, default: 3000(ms) */
  RKADK_THIRD_MUXER_ATTR_S *pstThirdMuxerAttr;         /* third party muxer attr */
} RKADK_RECORD_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| s32カメラID | カメラID |
| u32FragKeyFrameの特長 | 映像ファイルがIフレームにスライスされているかどうか |
| pfnRequestFileNames | リクエストファイル名関数ポインタ |
| pfnEventCallback | 記録イベントコールバック機能ポインター |
| stAovAttr | AOV (ビデオの横) 属性 |
| pstPostIspAttr | AI ISP属性を投稿する |
| pfnMountSdcard | Sdcardの台紙機能ポインター |
| stPipAttr | 映像内画像属性 |
| u32GetThumbTimeの使い方 | ファイルのキャッシュをアンバリングするときにサムネイル遅延時間(ms)を取得します |
| pstThirdMuxerAttr | サードパーティのMuxer属性ポインタ |

**関連データの種類とインターフェイス**

RKADK_REC_EVENT_CALLBACK_FN RKADK_REC_REQUEST_FILE_NAMES_FN RKADK_MOUMNT_SDCARD_FN RKADK_AOV_ATTR_S RKADK_POST_ISP_ATTR_S RKADK_PIP_ATTR_S RKADK_THIRD_MUXER_ATTR_S RKADK_RECORD_Create

#### 2.3.11 RKADK_REC_MANUAL_SPLIT_ATTR_S {#2311-rkadk_rec_manual_split_attr_s}

**記述**

手動で分割属性構造を定義します。

**定義**

```text
typedef MUXER_MANUAL_SPLIT_ATTR_S RKADK_REC_MANUAL_SPLIT_ATTR_S;
```

**関連データの種類とインターフェイス**

MUXER_MANUAL_SPLIT_ATTR_S RKADK_RECORD_ManualSplit

#### 2.3.12 FILE_CACHE_ARG {#2312-file_cache_arg}

**記述**

ファイルキャッシュ属性構造を定義します。

**定義**

```text
typedef struct _FILE_CACHE_ARG {
  const char *sdcard_path;
  int write_cache;  /* write cache size(byte), default 1M */
  int total_cache;  /* total cache size(byte), default 10M */
  FILE_WRITE_THREAD_ARG write_thread_arg;
  FILE_SDCARD_ARG sdcard_arg;
} FILE_CACHE_ARG;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| sdcard_path | SDカード取り付けパス |
| write_cache | 各書き込みファイルごとにキャッシュサイズ |
| total_cache | キャッシュサイズ |
| write_thread_arg | スレッド属性を書く |
| sdcard_arg | sdcard属性 |

**関連データの種類とインターフェイス**

RKADK_RECORD_FileCacheInit FILE_WRITE_THREAD_ARG FILE_SDCARD_ARG

#### 2.3.13 FILE_WRITE_THREAD_ARG {#2313-file_write_thread_arg}

**記述**

書き込みスレッド属性構造を定義します。

**定義**

```text
typedef enum _FILE_SCHED_POLICY {
  FILE_SCHED_OTHER = 0,
  FILE_SCHED_BATCH,
  FILE_SCHED_IDLE,
  FILE_SCHED_FIFO,      /* sched_priority[1, 99] */
  FILE_SCHED_RR,        /* sched_priority[1, 99] */
} FILE_SCHED_POLICY;

typedef struct _FILE_WRITE_THREAD_ARG {
  FILE_SCHED_POLICY sched_policy;
  int priority; /* SCHED_OTHER/SCHED_IDLE/SCHED_BATCH inoperative */
} FILE_WRITE_THREAD_ARG;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| sched_policy | スレッドスケジュールポリシー |
| 優先順位 | スレッド優先 |

**関連データの種類とインターフェイス**

RKADK_RECORD_FileCacheInit

FILE_CACHE_ARG

#### 2.3.14 FILE_SDCARD_ARG {#2314-file_sdcard_arg}

**記述**

sdcard属性構造を定義します。

**定義**

```text
typedef struct _FILE_SDCARD_ARG {
    FILE_CACHE_SDCARD_LOCK lock;
    FILE_CACHE_SDCARD_UNLOCK unlock;
    FILE_CACHE_MOUMNT_SDCARD mount_sdcard;
    FILE_CACHE_UMOUMNT_SDCARD umount_sdcard;
} FILE_SDCARD_ARG;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| コインロッカー | sdcard操作ロック機能 |
| リリース | sdcard操作の鍵を開けて下さい機能 |
| mount_sdcard | sdcardの台紙機能 |
| umount_sdcard | sdcardのアンマウント機能 |

**関連データの種類とインターフェイス**

FILE_CACHE_ARG

#### 2.3.15 RKADK_POST_ISP_ATTR_S {#2315-rkadk_post_isp_attr_s}

**記述**

投稿AI ISP属性構造を定義します。

**定義**

```text
typedef struct {
  AIISP_CALLBACK_FUNC_S stAiIspCallback;      /* post isp callback function */
  const RK_CHAR        *pModelFilePath;       /* post isp model file path   */
  RK_U32                u32FrameBufCnt;       /* RW; frame buffer cnt    */
} RKADK_POST_ISP_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| stAiIspCallback | AI NRパラメーター更新コールバック機能 |
| pModelFilePath | 投稿 AI ISPモデルファイルパス |
| u32FrameBufCntの特長 | フレームバッファ cnt, デフォルト 1 |

**関連データの種類とインターフェイス**

RKADK_MEDIA_EnablePostIsp RKADK_MEDIA_SetPostIspAttr

#### 2.3.16 RKADK_AOV_ATTR_S {#2316-rkadk_aov_attr_s}

**記述**

AOV属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_ISP_WAKE_UP_PAUSE_FN pfnSingleFrame;
  RKADK_ISP_WAKE_UP_RESUME_FN pfnMultiFrame;
} RKADK_AOV_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| pfnSingleFrame | 単一フレームモード機能へのポインター |
| pfnMultiFrame | マルチフレームモード機能へのポインター |

**関連データの種類とインターフェイス**

RKADK_RECORD_Create

#### 2.3.17 RKADK_PIP_ATTR_S {#2317-rkadk_pip_attr_s}

**記述**

picture-in-picture 属性の構造を定義します。

**定義**

```text
typedef struct {
  RKADK_BOOL bEnablePip;                      /* enable picture-in-picture */
  RKADK_U32 u32AvsGrpId;                      /* AVS group id [0, AVS_MAX_GRP_NUM)] */
  RKADK_U32 u32AvsBufCnt;                     /* default 2, min value 2 */
  RKADK_U32 u32SubCamId;                      /* subwindow camera id */
  RKADK_STREAM_TYPE_E enSubStreamType;        /* subwindow stream type */
  RKADK_RECT_S stSubRect;                     /* The subwindow is based on the display area
of the main window */
} RKADK_PIP_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| bEnablePip | 映像を画像で有効活用 |
| u32AvsGrpIdの特長 | 映像の映像に使われるAVSグループId |
| u32AvsBufCntの特長 | AVS のターゲット画像バッファの最大数 |
| u32サブカメラ | サブウィンドウカメラID |
| enSubStreamType | サブウィンドウストリームタイプ |
| stSubRect | メインウィンドウ内のサブウィンドウの表示領域 |

**関連データの種類とインターフェイス**

RKADK_RECORD_Create RKADK_RECORD_SetPipAttr

## 3. . ムクサー {#3-muxer}

このセクションでは、製品レイヤーに次の機能を提供する基本的なマウサ機能を提供します。マウサの作成と破壊。 ミキサーの起動と停止。 各muxerを分割する手動ファイルでは、最大2つのファイルの同時パッケージをサポートしています。 各muxerファイルには、複数のビデオストリームが1つずつ保存され、1つのビデオストリームと1つのオーディオストリームを同時にパッケージ化できる最大サポートが1つあります。 複数のマウサを同時に作成できます。 サードパーティのストリームパッケージをサポート。

### 3.1 API リファレンス {#31-api-reference}

#### 3.1.1 RKADK_MUXER_Create {#311-rkadk_muxer_create}

**記述**

プラグインを作成します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MUXER_Create(RKADK_MUXER_ATTR_S *pstMuxerAttr, RKADK_MW_PTR *ppHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstMuxerAttr | Muxer属性 | 入力 |
| ppHandle | ポインターが作れるマウサー | 出力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**注意**

同じmuxerを繰り返し作成してもサポートされていません。 ユーザが作成した後、RKADK_MUXER_Enable を呼び出して、マウサーを有効にし、その後、RKADK_MUXER_Start を呼び出して、マウサーを起動します。

**例**

rkadk_muxer_test.

**関連トピック**

RKADK_MUXER_Destroy.

#### 3.1.2 RKADK_MUXER_Destroy {#312-rkadk_muxer_destroy}

**記述**

ミューザを破壊する。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MUXER_Destroy(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pHandle | Muxerのポインター | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**注意**

作製したマウサのみが破壊される。同じマウサの繰り返し破壊はサポートされていない。 ミューザを破壊する前に、まず RKADK_MUXER_Stop を呼び出すと、ミューザを停止し、その後、RKADK_MUXER_Disable を呼び出すと、ミューザを無効にします。

**例**

rkadk_muxer_test.

**関連トピック**

RKADK_MUXER_Create

#### 3.1.3 RKADK_MUXER_Enable {#313-rkadk_muxer_enable}

**記述**

ミキサーを有効にします。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MUXER_Enable(RKADK_MUXER_ATTR_S *pstMuxerAttr, RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstMuxerAttr | Muxer属性 | 入力 |
| pHandle | Muxerのポインター | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**注意**

RKADK_MUXER_Disable と組み合わせて使用してください。

**例**

rkadk_muxer_test.

**関連トピック**

RKADK_MUXER_Disable.

#### 3.1.4 RKADK_MUXER_Disable {#314-rkadk_muxer_disable}

**記述**

ミューザを無効にします。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MUXER_Disable(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pHandle | Muxerのポインター | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**注意**

RKADK_MUXER_Enableと組み合わせて使用。

**例**

rkadk_muxer_test.

**関連トピック**

RKADK_MUXER_Enable

#### 3.1.5 RKADK_MUXER_Start {#315-rkadk_muxer_start}

**記述**

ミューザを初期化します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MUXER_Start(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pHandle | Muxerのポインター | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**注意**

停止後には、ムクサーを再起動できます。

**例**

rkadk_muxer_test.

**関連トピック**

RKADK_MUXER_Stop

#### 3.1.6 RKADK_MUXER_Stop {#316-rkadk_muxer_stop}

**記述**

ミューザを止めて下さい。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MUXER_Stop(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pHandle | Muxerのポインター | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**注意**

同じmuxerの繰り返し停止はサポートされていません。

**例**

rkadk_muxer_test.

**関連トピック**

RKADK_MUXER_Start

#### 3.1.7 RKADK_MUXER_Single_Start {#317-rkadk_muxer_single_start}

**記述**

指定したストリームのミュージャーを開始します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MUXER_Single_Start(RKADK_MW_PTR pHandle, int s32MuxerId, int s32VencChn);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pHandle | カプセル化器ポインター | 入力 |
| s32MuxerIdの特長 | ムクサーID | 入力 |
| s32VencChnの特長 | Venc チャネル; サードパーティのストリーム muxer なら、s32VencChn は -1 に設定する必要があります。 | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**注意**

RKADK_MUXER_Single_Stopと組み合わせて使用。 停止した後、マウサーを再起動するサポート。

**例**

rkadk_muxer_test.

**関連トピック**

RKADK_MUXER_Single_Stop

#### 3.1.8 RKADK_MUXER_Single_Stop {#318-rkadk_muxer_single_stop}

**記述**

指定したストリームのミュージャーをストップします。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MUXER_Single_Stop(RKADK_MW_PTR pHandle, int s32MuxerId, int s32VencChn);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pHandle | プログラマー ポインター | 入力 |
| s32MuxerIdの特長 | ムクサーID | 入力 |
| s32VencChnの特長 | Venc チャネルは、サードパーティのストリームパッケージである場合、s32VencChn は -1 に設定する必要があります。 | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**注意**

RKADK_MUXER_Single_Start と組み合わせて使用してください。 同じmuxerを繰り返し停止するサポートはしません。

**例**

rkadk_muxer_test.

**関連トピック**

RKADK_MUXER_Single_Start

#### 3.1.9 RKADK_MUXER_ManualSplit {#319-rkadk_muxer_manualsplit}

**記述**

手動でファイルを分割します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MUXER_ManualSplit(RKADK_MW_PTR pHandle, RKADK_MUXER_MANUAL_SPLIT_ATTR_S *pstSplitAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pRecorder | Muxerのポインター | 入力 |
| pstSplitAttr | 手動分割属性パラメータ | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**注意**

手動分割が完了する前に、繰り返し手動でファイルを分割するサポート。

**例**

rkadk_muxer_test

#### 3.1.10 RKADK_MUXER_Reset {#3110-rkadk_muxer_reset}

**記述**

ミキサーをリセットします。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MUXER_Reset(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pHandle | Muxerのポインター | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librokadk.so

**注意**

RKADK_MUXER_Resetを呼び出す前に、まずRKADK_MUXER_SetResetStateを呼び出して、muxerをリセット状態に設定します。 RKADK_MUXER_Resetの後、Muxerパラメータを再構成するためにRKADK_MUXER_ResetParamを呼び出す必要があります。 RKADK_MUXER_ResetParamの後、RKADK_MUXER_SetResetStateを再び呼び出して、muxerを非リセット状態に設定します。

**例**

rkadk_muxer_test.

**関連トピック**

RKADK_MUXER_ResetParam RKADK_MUXER_SetResetState

#### 3.1.11 RKADK_MUXER_ResetParam {#3111-rkadk_muxer_resetparam}

**記述**

ユーザパラメータを再構成します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MUXER_ResetParam(RKADK_MUXER_ATTR_S *pstMuxerAttr, RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstMuxerAttr | Muxer属性 | 入力 |
| pHandle | Muxerのポインター | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**例**

rkadk_muxer_test.

**関連トピック**

RKADK_MUXER_Reset RKADK_MUXER_SetResetState

#### 3.1.12 RKADK_MUXER_SetResetState {#3112-rkadk_muxer_setresetstate}

**記述**

ミキサーのリセット状態を設定します。

**Syntax**(シンタックス)**

```c
void RKADK_MUXER_SetResetState(RKADK_MW_PTR pHandle, bool state);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pHandle | Muxerのポインター | 入力 |
| ステート | リセットするかどうか、リセットする前に真に設定し、リセット後に偽りを | 入力 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**例**

rkadk_muxer_test.

**関連トピック**

RKADK_MUXER_Reset RKADK_MUXER_ResetParam

#### 3.1.13 RKADK_MUXER_BuildInThumb {#3113-rkadk_muxer_buildinthumb}

**記述**

サムネイルをファイルへ作成します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MUXER_BuildInThumb(RKADK_MW_PTR pHandle, RKADK_MUXER_THUMB_INFO_S stThumbInfo);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pHandle | エンコーダーポインター | 入力 |
| stThumbInfo | サムネイル情報 | 入力 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**注意**

サムネイルをファイルへビルドする必要がある場合は、RKADK_MUXER_Createはサムネイルの解像度で適切に設定してサムネイルストレージのスペースを予約する必要があります。 MP4ファイルのみ、ビルドインサムネイルをサポートしています。

**例**

rkadk_muxer_test.

#### 3.1.14 RKADK_MUXER_WriteVideoFrame {#3114-rkadk_muxer_writevideoframe}

**記述**

ビデオストリームデータを書き込みます。

**Syntax**(シンタックス)**

```c
int RKADK_MUXER_WriteVideoFrame(RKADK_MUXER_DATA_S stData, void *handle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | Muxerのポインター | 入力 |
| stData | ビデオストリームデータ | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**例**

rkadk_muxer_test.

#### 3.1.15 RKADK_MUXER_WriteAudioFrame {#3115-rkadk_muxer_writeaudioframe}

**記述**

オーディオストリームデータを書き込みます。

**Syntax**(シンタックス)**

```c
int RKADK_MUXER_WriteAudioFrame(RKADK_MUXER_DATA_S stData, void *handle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | Muxerのポインター | 入力 |
| stData | オーディオストリームデータ | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_muxer.h ライブラリファイル: librkadk.so

**例**

rkadk_muxer_test.

### 3.2 データタイプ {#32-data-types}

Muxer モジュールは、主に以下のデータタイプを提供します。 RKADK_MUXER_FILE_TYPE_E : Muxer ファイルの種類 RKADK_MUXER_EVENT_E : Muxerイベントタイプ RKADK_MUXER_FILE_EVENT_INFO_S : ファイル関連イベント情報の構造 RKADK_MUXER_EVENT_INFO_S : 補助イベント情報の構造 RKADK_MUXER_EVENT_CALLBACK_FN : コールバック関数へのポインタ RKADK_MUXER_MANUAL_SPLIT_ATTR_S : 手動分割属性の構造 RKADK_MUXER_MANUAL_SPLIT_TYPE_E : 手動分割式列挙型 RKADK_MUXER_ATTR_S : muxer属性の構造 RKADK_MUXER_REC_TYPE_E : ムクサー録画タイプ RKADK_MUXER_TYPE_E : ムクサー型 RKADK_MUXER_REQUEST_FILE_NAME_CB : ファイル名のリクエストを指すポインタ RKADK_MUXER_STREAM_ATTR_S : muxer Stream属性の構造 RKADK_MUXER_PRE_RECORD_ATTR_S : プレレコード属性の構成 RKADK_MUXER_PRE_RECORD_MODE_E : 事前記録モードの列挙 RKADK_MUXER_PTS_CALLBACK_FN : 映像フレームのタイムスタンプコールバック機能へのポインタ RKADK_MUXER_PTS_INFO_S : タイムスタンプ情報の構造 RKADK_MUXER_DATA_S : 包装データの構造 RKADK_MUXER_THUMB_INFO_S :サムネイル情報の構造 RKADK_THIRD_MUXER_ATTR_S : 第三者の Muxer 属性

#### 3.2.1 RKADK_MUXER_FILE_TYPE_E {#321-rkadk_muxer_file_type_e}

**記述**

muxer ファイルの型列挙を定義します。

**定義**

```text
typedef enum rkMUXER_TYPE_E {
  RKADK_MUXER_TYPE_MP4 = 0,
  RKADK_MUXER_TYPE_MPEGTS,
  RKADK_MUXER_TYPE_FLV,
  RKADK_MUXER_TYPE_BUTT
} RKADK_MUXER_FILE_TYPE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_MUXER_TYPE_MP4 | MP4 |
| RKADK_MUXER_TYPE_MPEGTS | TS |
| RKADK_MUXER_TYPE_FLV | FLV |

**注意**

MP4ファイルだけがビルドインサムネイルをサポートしています。

#### 3.2.2 RKADK_MUXER_EVENT_E {#322-rkadk_muxer_event_e}

**記述**

Muxer イベントの列挙型を定義します。

**定義**

```text
typedef enum rkMUXER_EVENT_E {
  RKADK_MUXER_EVENT_STREAM_START = 0,
  RKADK_MUXER_EVENT_STREAM_STOP,
  RKADK_MUXER_EVENT_FILE_BEGIN,
  RKADK_MUXER_EVENT_FILE_END,
  RKADK_MUXER_EVENT_MANUAL_SPLIT_END,
  RKADK_MUXER_EVENT_ERR_CREATE_FILE_FAIL,
  RKADK_MUXER_EVENT_ERR_WRITE_FILE_FAIL,
  RKADK_MUXER_EVENT_FILE_WRITING_SLOW,
  RKADK_MUXER_EVENT_ERR_CARD_NONEXIST,
  RKADK_MUXER_EVENT_BUTT
} RKADK_MUXER_EVENT_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_MUXER_EVENT_STREAM_START | 録音開始 |
| RKADK_MUXER_EVENT_STREAM_STOP | 録画を停止する |
| RKADK_MUXER_EVENT_FILE_BEGIN | 新規ファイルを記録する |
| RKADK_MUXER_EVENT_FILE_END | ファイルの録画終了 |
| RKADK_MUXER_EVENT_MANUAL_SPLIT_END | 手動分割ファイルの録画終了 |
| RKADK_MUXER_EVENT_ERR_GET_FILENAME | ファイル名を取得する失敗 |
| RKADK_MUXER_EVENT_ERR_CREATE_FILE_FAIL | 予約済み |
| RKADK_MUXER_EVENT_ERR_WRITE_FILE_FAIL | ファイルに書き込む失敗 |
| RKADK_MUXER_EVENT_FILE_WRITING_SLOW | 書き込みファイルが遅い |
| RKADK_MUXER_EVENT_ERR_CARD_NONEXIST | SDカードは存在しません |

**関連データの種類とインターフェイス**

RKADK_MUXER_EVENT_INFO_S

#### 3.2.3 RKADK_MUXER_FILE_EVENT_INFO_S {#323-rkadk_muxer_file_event_info_s}

**記述**

ファイル関連イベント情報構造を定義します。

**定義**

```text
typedef struct {
  RK_CHAR asFileName[RKADK_MUXER_FILE_NAME_LEN];
  RK_U32 u32Duration; // ms
} RKADK_MUXER_FILE_EVENT_INFO_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| asFileName | ファイル名 |
| u32Duration(デュレーション) | 実際の記録されたファイルの長さ |

**関連データの種類とインターフェイス**

RKADK_MUXER_EVENT_INFO_S

#### 3.2.4 RKADK_MUXER_EVENT_INFO_S {#324-rkadk_muxer_event_info_s}

**記述**

ミューザイベント情報構造を定義します。

**定義**

```text
typedef struct {
  RKADK_MUXER_EVENT_E enEvent;
  union {
    RKADK_MUXER_FILE_EVENT_INFO_S stFileInfo;
    RKADK_MUXER_ERROR_EVENT_INFO_S stErrorInfo;
  } unEventInfo;
} RKADK_MUXER_EVENT_INFO_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enEvent | 記録イベントタイプ |
| stFileInfo | ファイルイベント情報 |
| stErrorInfo | エラーイベント情報(保存) |

**関連データの種類とインターフェイス**

RKADK_MUXER_EVENT_E RKADK_MUXER_FILE_EVENT_INFO_S

#### 3.2.5 RKADK_MUXER_EVENT_CALLBACK_FN {#325-rkadk_muxer_event_callback_fn}

**記述**

muxer イベントコールバック関数ポインタを定義します。

**定義**

```text
typedef RKADK_VOID (*RKADK_MUXER_EVENT_CALLBACK_FN)(RKADK_MW_PTR pRecorder, const
RKADK_MUXER_EVENT_INFO_S *pstEventInfo);
```

**関連データの種類とインターフェイス**

RKADK_MUXER_EVENT_INFO_S

#### 3.2.6 RKADK_REC_MANUAL_SPLIT_ATTR_S {#326-rkadk_rec_manual_split_attr_s}

**記述**

手動で分割属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_MUXER_MANUAL_SPLIT_TYPE_E enManualType;               /* maual split type */
  RKADK_U32 u32DurationSec; /* file duration of manual split file */
} MUXER_MANUAL_SPLIT_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enManualType | 手動分割式 |
| u32DurationSecの特長 | 手動でビデオファイルの持続期間を分割 |

**関連データの種類とインターフェイス**

RKADK_MUXER_MANUAL_SPLIT_TYPE_E RKADK_MUXER_ManualSplit

#### 3.2.7 RKADK_MUXER_MANUAL_SPLIT_TYPE_E {#327-rkadk_muxer_manual_split_type_e}

**記述**

手動分割タイプを定義します。

**定義**

```text
typedef enum {
  MUXER_PRE_MANUAL_SPLIT,      /* pre manual split type */
  MUXER_NORMAL_MANUAL_SPLIT,   /* normal manual split type */
} RKADK_MUXER_MANUAL_SPLIT_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| MUXER_PRE_MANUAL_SPLIT | 手動でビデオファイルを分割し、事前録画 |
| MUXER_NORMAL_MANUAL_SPLIT | 手動でビデオファイルを分割する |

**関連データの種類とインターフェイス**

RKADK_REC_MANUAL_SPLIT_ATTR_S

#### 3.2.8 RKADK_THIRD_MUXER_ATTR_S {#328-rkadk_third_muxer_attr_s}

**記述**

サードパーティの muxer 属性の構造を定義します。

**定義**

```text
typedef struct {
  RKADK_THIRD_MUXER_INIT_FN pfnMuxerInit;
  RKADK_THIRD_MUXER_DEINIT_FN pfnMuxerDeinit;
  RKADK_THIRD_MUXER_WRITE_VIDEO_FN pfnWriteVideo;
  RKADK_THIRD_MUXER_WRITE_AUDIO_FN pfnWriteAudio;
  RKADK_THIRD_MUXER_GET_THUMB_POS_FN pfnGetThumbPos;
} RKADK_THIRD_MUXER_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| pfnMuxerInit | サードパーティのMuxer初期化機能ポインタ |
| pfnMuxerDeinit | 第三者の Muxer の反初期化機能 ポインター |
| pfnWriteVideo | サードパーティのMuxerはビデオフレーム機能ポインターを書いています |
| pfnWriteAudio | サードパーティのMuxerは、オーディオフレーム機能ポインタを書き込みます |
| pfnGetThumbPos | サードパーティのMuxerはサムネイルの書き込み位置ポインタを取得します |

**注意**

サードパーティの Muxer を有効にすると、RKADK_GetthmInMp4 と RKADK_GetthmInMp4Ex を使用してビデオサムネイルを取得できません。

**関連データの種類とインターフェイス**

RKADK_MUXER_ATTR_S

#### 3.2.9 RKADK_MUXER_ATTR_S {#329-rkadk_muxer_attr_s}

**記述**

muxer 属性の構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32CamId;
  RKADK_MUXER_REC_TYPE_E enRecType;
  RKADK_MUXER_TYPE_E enMuxerType;
  RKADK_U32 u32StreamCnt; /* stream cnt */
  RKADK_U32 u32FragKeyFrame;
  RKADK_MUXER_STREAM_ATTR_S
  astStreamAttr[RKADK_MUXER_STREAM_MAX_CNT]; /* array of stream attr */
  RKADK_MUXER_PRE_RECORD_ATTR_S stPreRecordAttr;
  RKADK_MUXER_REQUEST_FILE_NAME_CB pcbRequestFileNames;
  RKADK_MUXER_EVENT_CALLBACK_FN pfnEventCallback;
  RKADK_MUXER_PTS_CALLBACK_FN pfnPtsCallback;
  RKADK_AOV_ATTR_S stAovAttr;
  RKADK_MOUMNT_SDCARD_FN pfnMountSdcard;
  bool bEnableAiisp;
  RKADK_THIRD_MUXER_ATTR_S *pstThirdMuxerAttr;         /* third party muxer attr */
} RKADK_MUXER_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32CamIdの特長 | カメラ識別子 |
| enRecType | 記録型、サードパーティのストリームマウサーはAOVのタイムラプスをサポートしていません |
| enMuxerType | ムクサー型 |
| u32StreamCntの特長 | 補助者のストリームの数 |
| u32FragKeyFrameの特長 | ファイルがI-frameのスライスされているかどうか |
| astStreamAttr | Muxer ストリーム属性 |
| stPreRecordAttr | 事前レコード化属性 |
| pcbRequestFileNames | ファイル名を要求するための関数ポインタ |
| pfnEventCallback | イベントコールバック機能ポインター |
| pfnPtsCallback | 現在のビデオフレームタイムスタンプコールバックポインター |
| stAovAttr | AOV(Always On Video)属性、サードパーティのストリーム・マウサーはサポートしません |
| pfnMountSdcard | Sdcardの土台機能ポインターはAOVの時間閉鎖モードで、置かれなければなりません |
| bEnableAiisp | Aiisp を有効にするかどうか |
| pstThirdMuxerAttr | サードパーティのMuxer属性ポインタ |

**関連データの種類とインターフェイス**

RKADK_MUXER_REC_TYPE_E RKADK_MUXER_TYPE_E RKADK_MUXER_STREAM_ATTR_S RKADK_MUXER_PRE_RECORD_ATTR_S RKADK_MUXER_REQUEST_FILE_NAME_CB

RKADK_MUXER_EVENT_CALLBACK_FN RKADK_MUXER_PTS_CALLBACK_FN RKADK_AOV_ATTR_S RKADK_MOUMNT_SDCARD_FN RKADK_THIRD_MUXER_ATTR_S RKADK_MUXER_Create RKADK_MUXER_ResetParam

#### 3.2.10 RKADK_MUXER_REC_TYPE_E {#3210-rkadk_muxer_rec_type_e}

**記述**

マウスの録音タイプの列挙を定義します。

**定義**

```text
typedef enum {
  RKADK_REC_TYPE_NORMAL = 0, /* normal record */
  RKADK_REC_TYPE_LAPSE,      /* time lapse record */
  RKADK_REC_TYPE_AOV_LAPSE,  /* low power time lapse record */
  RKADK_REC_TYPE_BUTT
} RKADK_MUXER_REC_TYPE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_REC_TYPE_NORMAL | ノーマル録画 |
| RKADK_REC_TYPE_LAPSE | タイムラプス動画 |
| RKADK_REC_TYPE_AOV_LAPSE | 低電力タイムラプス記録 |

**関連データの種類とインターフェイス**

なし 注意 RV1126 と RV1106 と RV1126B プラットフォームのみ AOV タイムラプスレコードをサポート

#### 3.2.11 RKADK_MUXER_TYPE_E {#3211-rkadk_muxer_type_e}

**記述**

ミュージャータイプの列挙を定義します。

**定義**

```text
typedef enum {
  RKADK_MUXER_TYPE_RECORD = 0,
  RKADK_MUXER_TYPE_THIRD_STREAM,
} RKADK_MUXER_TYPE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_MUXER_TYPE_RECORD | ローカル録画のmuxer |
| RKADK_MUXER_TYPE_THIRD_STREAM | サードパーティのストリームのmuxer |

**関連データの種類とインターフェイス**

RKADK_MUXER_ATTR_S

#### 3.2.12 RKADK_MUXER_REQUEST_FILE_NAME_CB {#3212-rkadk_muxer_request_file_name_cb}

**記述**

ファイル名を要求するためのコールバック関数ポインタを定義します。

**定義**

```text
typedef int (*RKADK_MUXER_REQUEST_FILE_NAME_CB)(void *pHandle, char *pcFileName, unsigned
int u32MuxerId);
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| pHandle | エンコーダーポインター |
| pcFileName | ファイル名ポインタ |
| u32MuxerIdの | ムクサーID |

**関連データの種類とインターフェイス**

RKADK_MUXER_ATTR_S

#### 3.2.13 RKADK_MUXER_PTS_CALLBACK_FN {#3213-rkadk_muxer_pts_callback_fn}

**記述**

ビデオフレームタイムスタンプのコールバック関数ポインタを定義します。

**定義**

```text
typedef RKADK_VOID (*RKADK_MUXER_PTS_CALLBACK_FN)(const RKADK_MUXER_PTS_INFO_S *pstPtsInfo);
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| pstPtsInfo | 映像フレームタイムスタンプ情報へのポインタ |

**関連データの種類とインターフェイス**

RKADK_MUXER_PTS_INFO_S RKADK_MUXER_ATTR_S

#### 3.2.14 RKADK_MUXER_PTS_INFO_S {#3214-rkadk_muxer_pts_info_s}

**記述**

タイムスタンプ情報の構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32CamId;
  RKADK_S32 s32MuxerId;
  RKADK_U32 u32ChnId;
  RKADK_U64 u64PTS;
  RKADK_U32 u32Seq;
  const char *pFileName;
} RKADK_MUXER_PTS_INFO_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32CamIdの特長 | カメラID |
| s32MuxerIdの特長 | ムクサーID |
| u32ChnIdの特長 | Vencチャネル |
| u64PTSの特長 | フレームのタイムスタンプ |
| u32Seqの特長 | フレームシーケンス番号 |
| pFileName | ファイル名 |

**関連データの種類とインターフェイス**

RKADK_MUXER_PTS_CALLBACK_FN

#### 3.2.15 RKADK_MUXER_STREAM_ATTR_S {#3215-rkadk_muxer_stream_attr_s}

**記述**

muxer ストリーム属性の構造を定義します。

**定義**

```text
typedef struct {
  RKADK_S32 s32MuxerId;
  /* If it is a third-party stream that is not Rockit(such as a network stream),
    * s32ViChn/s32VencChn must set to -1.
  */
  RKADK_S32 s32ViChn;
  RKADK_S32 s32VencChn;
  RKADK_S32 s32ThumbVencChn;
  bool bUseVpss;
  RKADK_U32 u32TimeLenSec; /* record time */
  RKADK_PIP_ATTR_S stPipAttr;
  RKADK_U32 u32GetThumbTime;
  RKADK_U32 u32TrackCnt;   /* track cnt*/
  RKADK_MUXER_TRACK_SOURCE_S
  aHTrackSrcHandle[RKADK_MUXER_TRACK_MAX_CNT]; /* array of track source cnt */
  RKADK_MUXER_FILE_TYPE_E enType;
} RKADK_MUXER_STREAM_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| s32MuxerIdの特長 | ムクサーID |
| s32ViChnの特長 | Vi チャンネルは、サードパーティのストリームの -1 に設定する必要があります。 |
| s32VencChnの特長 | Venc チャネルは、サードパーティのストリームの -1 に設定する必要があります。 |
| s32ThumbVencChn(スワンフレンス) | Thumbnail Venc チャンネルは、サードパーティのストリームの -1 に設定する必要があります。 |
| bUseVpss | Vps を使うかどうか、サードパーティのストリームに False に設定 |
| u32TimeLenSec(レンセック) | ファイル名 |
| stPipAttr | サードパーティのストリームに有効でない画像内picture属性 |
| u32GetThumbTimeの使い方 | 組み込みのサムネイルタイミング、デフォルト3000ms |
| u32TrackCntの特長 | ストリーム数 |
| aHTrackSrcHandle | Stream属性 |
| enType | ファイルの種類 |

**関連データの種類とインターフェイス**

RKADK_MUXER_TRACK_SOURCE_S RKADK_MUXER_FILE_TYPE_E

#### 3.2.16 RKADK_MUXER_TRACK_SOURCE_S {#3216-rkadk_muxer_track_source_s}

**記述**

muxer ストリーム属性の構造を定義します。

**定義**

```text
typedef struct {
  RKADK_TRACK_SOURCE_TYPE_E enTrackType;
  union {
    RKADK_TRACK_VIDEO_SOURCE_INFO_S stVideoInfo; /* <video track info */
    RKADK_TRACK_AUDIO_SOURCE_INFO_S stAudioInfo; /* <audio track info */
  } unTrackSourceAttr;
} RKADK_MUXER_TRACK_SOURCE_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enTrackType | ストリームタイプ |
| stVideoInfo | ビデオストリーム属性 |
| stAudioInfo | オーディオストリーム属性 |

**関連データの種類とインターフェイス**

RKADK_TRACK_SOURCE_TYPE_E RKADK_TRACK_VIDEO_SOURCE_INFO_S RKADK_TRACK_AUDIO_SOURCE_INFO_S

#### 3.2.17 RKADK_TRACK_SOURCE_TYPE_E {#3217-rkadk_track_source_type_e}

**記述**

muxer ストリームのトラックの列挙型を定義します。

**定義**

```text
typedef enum {
  RKADK_TRACK_SOURCE_TYPE_VIDEO = 0,
  RKADK_TRACK_SOURCE_TYPE_AUDIO,
  RKADK_TRACK_SOURCE_TYPE_BUTT
} RKADK_TRACK_SOURCE_TYPE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_TRACK_SOURCE_TYPE_VIDEO | ビデオストリーム |
| RKADK_TRACK_SOURCE_TYPE_AUDIO | オーディオストリーム |

#### 3.2.18 RKADK_TRACK_VIDEO_SOURCE_INFO_S {#3218-rkadk_track_video_source_info_s}

**記述**

構造の muxer ビデオストリーム属性を定義します。

**定義**

```text
typedef struct {
  RKADK_CODEC_TYPE_E enCodecType;
  RKADK_CHAR cPixFmt[RKADK_PIX_FMT_LEN];
  RKADK_U32 u32Width;
  RKADK_U32 u32Height;
  RKADK_U32 u32BitRate;
  RKADK_U32 u32FrameRate;
  RKADK_U32 u32Gop;
  RKADK_U16 u16Profile;
  RKADK_U16 u16Level;
  RKADK_U32 u32ThumbWidth;
  RKADK_U32 u32ThumbHeight;
} RKADK_TRACK_VIDEO_SOURCE_INFO_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enCodecType | 符号化のタイプ |
| cPixFmt | ピクセル形式 |
| u32Widthの特長 | 決断の幅 |
| u32Heightの特長 | 決断の高さ |
| u32BitRateの特長 | ビット率 |
| u32FrameRateの特長 | フレームレート |
| u32Gopの特長 | GOP |
| u16プロファイル | プロフィールのエンコーディング |
| u16レベル | 符号化のレベル |
| u32ThumbWidthの特長 | サムネイル幅 |
| u32ThumbHeightの特長 | サムネイルの高さ |

#### 3.2.19 RKADK_TRACK_AUDIO_SOURCE_INFO_S {#3219-rkadk_track_audio_source_info_s}

**記述**

muxer オーディオストリーム属性の構造を定義します。

**定義**

```text
typedef struct {
  RKADK_CODEC_TYPE_E enCodecType;
  RKADK_U16 u32BitWidth;
  RKADK_U32 u32ChnCnt;
  RKADK_U32 u32SampleRate;
  RKADK_U32 u32SamplesPerFrame;
  RKADK_U32 u32Bitrate;
} RKADK_TRACK_AUDIO_SOURCE_INFO_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enCodecType | コルデックタイプ |
| u32BitWidthの特長 | ビット幅 |
| u32ChnCntの | チャネルの計算 |
| u32SampleRate(サンプル) | サンプルレート |
| u32SamplesPerFrameの仕様 | フレームごとのサンプル |
| u32Bitrate(ビットレート) | ビットレート |

#### 3.2.20 RKADK_MUXER_PRE_RECORD_ATTR_S {#3220-rkadk_muxer_pre_record_attr_s}

**記述**

プレレコード属性の構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32PreRecTimeSec; /* pre record time, unit in second(s) */
  RKADK_U32 u32PreRecCacheTime;
  RKADK_MUXER_PRE_RECORD_MODE_E enPreRecordMode;
} RKADK_MUXER_PRE_RECORD_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32PreRecTimeSec(リクタイム秒) | 事前記録の持続期間 |
| u32PreRecCacheTimeの使い方 | 事前記録キャッシュの持続期間 |
| enPreRecordMode | 事前記録モード |

**関連データの種類とインターフェイス**

RKADK_MUXER_PRE_RECORD_MODE_E RKADK_MUXER_ATTR_S

**注意**

u32PreRecCacheTimeは、u32PreRecTimeSec と等しくなり、I-frame を正しく取得するために完全なGoPを含める必要があります。

#### 3.2.21 RKADK_MUXER_PRE_RECORD_MODE_E {#3221-rkadk_muxer_pre_record_mode_e}

**記述**

プリセットモードの列挙型を定義します。

**定義**

```text
typedef enum {
  RKADK_MUXER_PRE_RECORD_NONE = 0,
  RKADK_MUXER_PRE_RECORD_MANUAL_SPLIT, /* manual split file prerecord */
  RKADK_MUXER_PRE_RECORD_SINGLE        /* first file prerecord */
} RKADK_MUXER_PRE_RECORD_MODE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_MUXER_PRE_RECORD_NONE | 事前録画なし |
| RKADK_MUXER_PRE_RECORD_MANUAL_SPLIT | 手動でファイル事前録画を分割 |
| RKADK_MUXER_PRE_RECORD_SINGLE | 最初に記録されるファイル |

#### 3.2.22 RKADK_MUXER_DATA_S {#3222-rkadk_muxer_data_s}

**記述**

ユーザのデータ構造を定義します。

**定義**

```text
typedef struct {
  RKADK_S32 s32MuxerId;
  RKADK_S32 s32VencChn;
  int isKeyFrame;
  RKADK_U64 u64Pts;
  RKADK_U32 u32Seq;
  RKADK_U32 u32Len;
  MB_BLK pMbBlk;
} RKADK_MUXER_DATA_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| s32MuxerIdの特長 | ムクサーID |
| s32VencChnの特長 | Venc チャネル、サードパーティのストリーム ムーバーは -1 に設定する必要があります。 |
| isKeyFrame | 鍵フレームかどうか |
| u64Ptsの特長 | フレームのタイムスタンプ |
| u32Seqの特長 | フレームシーケンス番号 |
| u32Lenの | フレームのデータ長さ |
| pMbBlk | フレームの緩衝ブロック ポインター |

**関連データの種類とインターフェイス**

RKADK_MUXER_WriteVideoFrame RKADK_MUXER_WriteAudioFrame

#### 3.2.23 RKADK_MUXER_THUMB_INFO_S {#3223-rkadk_muxer_thumb_info_s}

**記述**

サムネイル情報構造を定義します。

**定義**

```text
typedef struct {
  RKADK_S32 s32MuxerId;
  unsigned char* pBuf;
  RKADK_U32 u32Len;
} RKADK_MUXER_THUMB_INFO_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| s32MuxerIdの特長 | ムクサーID |
| pBuf | サムネイルデータポインター |
| u32Lenの | サムネイルデータの長さ |

**関連データの種類とインターフェイス**

RKADK_MUXER_BuildInThumb

## 4. . AOV(ビデオの横) {#4-aovalways-on-video}

### 4.1 概要 {#41-overview}

AOV(ビデオの横)は、スリープ&amp;wake-upに基づいて低フレームレート連続録画です。 AI 検出、PIR トリガー、WIFI のウェイクアップ、等のようなでき事があるとき正常なフレーム率モードに転換できます。 AOV を使用する場合は、ファイルキャッシュ機能を有効にすることをお勧めします。 ファイルのキャッシュ使用については、このドキュメントの記録章のRKADK_RECORD_FileCacheInitとRKADK_RECORD_FileCacheDeInit APIを参照してください。 AOVのタイムラプス録画モードで消費電力を削減するために、スダカードは睡眠後に電源オフする必要があります。また、アプリケーションが眠る前にスダカードはアンマウントされなければなりません。 ファイルがキャッシュが有効になっている場合、ファイルを作成するときには、sdcard をマウントし、ファイル書き込み保護を実行して、ファイル書き込み処理中にsdcardがアンマウントされないことを保証します。 AOVプロセスは、以下の図に示されます。

![AOV](/docs/rockchip-rkadk/assets/en-p068-figure-01.webp)

### 4.2 API リファレンス {#42-api-reference}

#### 4.2.1 RKADK_AOV_Init {#421-rkadk_aov_init}

**記述**

AOVの初期化。

**Grammar**, クロアチア **

```c
int RKADK_AOV_Init(RKADK_AOV_ARG_S *pstAovAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstAovAttr | AOV属性ポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_aov.h ライブラリファイル: librkadk.so

**通知**

RKADK_AOV_DeInitと組み合わせて使用する必要があります。 繰り返し初期化はサポートされていません。

**例**

rkadk_aov_record_test

**関連トピック**

RKADK_AOV_DeInit

#### 4.2.2 RKADK_AOV_DeInit {#422-rkadk_aov_deinit}

**記述**

AOVの脱硝。

**Grammar**, クロアチア **

```c
int RKADK_AOV_DeInit();
```

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_aov.h ライブラリファイル: librkadk.so

**通知**

RKADK_AOV_Initと組み合わせて使用する必要があります。 繰り返しの決定はサポートされていません。

**例**

rkadk_aov_record_test

**関連トピック**

RKADK_AOV_Init

#### 4.2.3 RKADK_AOV_SetSuspendTime {#423-rkadk_aov_setsuspendtime}

**記述**

AOV の ms でスケジュールされたスリープ時間を設定します。

**Grammar**, クロアチア **

```c
int RKADK_AOV_SetSuspendTime(int u32WakeupSuspendTime);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32WakeupSuspendTimeの使い方 | 睡眠時間 | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_aov.h ライブラリファイル: librkadk.so

**例**

rkadk_aov_record_test

#### 4.2.4 RKADK_AOV_EnterSleep {#424-rkadk_aov_entersleep}

**記述**

AOV を入力してください。

**Grammar**, クロアチア **

```c
int RKADK_AOV_EnterSleep();
```

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_aov.h ライブラリファイル: librkadk.so

**例**

rkadk_aov_record_test

#### 4.2.5 RKADK_AOV_WakeupLock {#425-rkadk_aov_wakeuplock}

**記述**

AOV関連の操作を締めて下さい。

**Grammar**, クロアチア **

```c
void RKADK_AOV_WakeupLock();
```

**お問い合わせ**

ヘッダーファイル: rkadk_aov.h ライブラリファイル: librkadk.so

**通知**

RKADK_AOV_WakeupUnlock と組み合わせて使用する必要があります。

**例**

rkadk_aov_record_test

**関連トピック**

RKADK_AOV_WakeupUnlock

#### 4.2.6 RKADK_AOV_WakeupUnlock {#426-rkadk_aov_wakeupunlock}

**記述**

AOV関連業務のロック解除

**Grammar**, クロアチア **

```c
void RKADK_AOV_WakeupUnlock();
```

**お問い合わせ**

ヘッダーファイル: rkadk_aov.h ライブラリファイル: librkadk.so

**通知**

RKADK_AOV_WakeupLock と組み合わせて使用する必要があります。

**例**

rkadk_aov_record_test

**関連トピック**

RKADK_AOV_WakeupLock

### 4.3 データの種類 {#43-type-of-data}

AOV モジュールは主に次のデータタイプを提供します: RKADK_AOV_ARG_S: AOV 属性構造 RKADK_AOV_NOTIFY_CALLBACK: AOV 通知コールバック関数ポインタ

#### 4.3.1 RKADK_AOV_ARG_S {#431-rkadk_aov_arg_s}

**定義**

AOV属性構造を定義します。

**定義**

```text
typedef struct {
   RKADK_AOV_NOTIFY_CALLBACK pfnNotifyCallback;
} RKADK_AOV_ARG_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| pfnNotifyCallback | AOV通知コールバック機能ポインター |

[関連データ型とインタフェース] RKADK_AOV_Init RKADK_AOV_NOTIFY_CALLBACK

#### 4.3.2 RKADK_AOV_NOTIFY_CALLBACK {#432-rkadk_aov_notify_callback}

**定義**

AOV通知コールバック関数ポインタを定義します。

**定義**

```text
typedef void (*RKADK_AOV_NOTIFY_CALLBACK)(RKADK_AOV_EVENT_E enEvent, void *msg);
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enEvent | AOV通知イベントの列挙 |
| メッセージ | 参加条件 |

[関連データ型とインタフェース] RKADK_AOV_ARG_S RKADK_AOV_EVENT_E

#### 4.3.3 RKADK_AOV_EVENT_E {#433-rkadk_aov_event_e}

**定義**

AOV通知イベントの列挙を定義します。

**定義**

```text
typedef enum {
   RKADK_AOV_ENTER_SLEEP = 0,
   RKADK_AOV_EVENT_BUTT
} RKADK_AOV_EVENT_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_AOV_ENTER_SLEEP | AOVの睡眠を入力してください |

[関連データの種類とインターフェイス]

RKADK_AOV_NOTIFY_CALLBACK

## 5. .. プロフィール {#5-photo}

### 5.1 概要 {#51-overview}

JPEGのカプセル化を行なうため、基本的なスナップショット機能を提供します。 機能は次のとおりです。シングルスナップショット 複数のスナップショット JPEG Slice: VIデータをセグメント内のJPEGにエンコードし、メモリ使用量を節約できます。 JPEGをエンラージするときは、インターポレーションアルゴリズムを使用して、VIデータをセグメントに拡大し、セグメント内のJPEGにエンコードします。 JPEG Slice: セグメントの高さは16ピクセルのアライメントが必要です。 最終画像のステッチ効果を考えると、元の画像と同じように、セグメント化された画像のアスペクト比をできるだけ一貫して維持することをお勧めします。 より多くのセグメント、必要なメモリが少ないが、画像生成時間が増加します。 逆に、セグメントの数が減少すると、必要なメモリが増えますが、画像生成速度が加速します。セグメントの実際の数は実際の状況によって異なります。

### 5.2 API リファレンス {#52-api-reference}

#### 5.2.1 RKADK_PHOTO_Init {#521-rkadk_photo_init}

**記述**

撮影作業の初期化が図れます。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PHOTO_Init(RKADK_PHOTO_ATTR_S *pstPhotoAttr, RKADK_MW_PTR *ppHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstPhotoAttr | タスク属性ポインタ | 入力 |
| ppHandle | 作成された写真タスクポインタ | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_photo.h ライブラリファイル: librkadk.so

**通知**

繰り返し初期化はサポートされていません。

**例**

rkadk_photo_test

**その他**

RKADK_PHOTO_DeInit

#### 5.2.2 RKADK_PHOTO_DeInit {#522-rkadk_photo_deinit}

**記述**

撮影作業を行なう写真の決定

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PHOTO_DeInit(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | タスクを撮影する写真へのポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_photo.h ライブラリファイル: librkadk.so

**通知**

繰り返しの決定はサポートされていません。

**例**

rkadk_photo_test

**その他**

RKADK_PHOTO_DeInit

#### 5.2.3 RKADK_PHOTO_TakePhoto {#523-rkadk_photo_takephoto}

**記述**

写真を撮る。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PHOTO_TakePhoto(RKADK_MW_PTR pHandle, RKADK_TAKE_PHOTO_ATTR_S *pstAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | タスクを撮影する写真へのポインタ | 入力 |
| pstAttr | フォト属性 | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_photo.h ライブラリファイル: librkadk.so

**通知**

RKADK_PHOTO_TakePhoto インターフェイスは、録画タスクが初期化した後にのみ使用できます。

**例**

rkadk_photo_test

**その他**

いいえ

#### 5.2.4 RKADK_PHOTO_Reset {#524-rkadk_photo_reset}

**記述**

タスクを撮る写真を再構成します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PHOTO_Reset(RKADK_MW_PTR *ppHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ppHandle | タスクを撮影する写真へのポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_photo.h ライブラリファイル: librkadk.so

**通知**

RKADK_PHOTO_Resetインターフェイスは、録画タスクを初期化した後にのみ使用できます。 解像度を切り替える際、RKADK_PARAM_SetCamParam API を使用して、ini ファイルの Photo モジュールの解像度をリセットします。 RV1126/RV1109およびRK3576は動的決断の転換を支えません。 RKADK_PHOTO_DeInit を最初に必要とし、新しい解像度を設定し、最後に RKADK_PHOTO_Init を再び設定します。 撮影と他のモジュールがVIチャンネルを共有している場合、両方の解像度のPhotoとmultiplexモジュールは、VVIとVENCの解像度の誤差を回避するために同時に切り替える必要があります。

**例**

rkadk_photo_test

**その他**

#### 5.2.5 RKADK_PHOTO_GetThmInJpg {#525-rkadk_photo_getthminjpg}

**記述**

JPGファイルからサムネイルデータを取得します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PHOTO_GetThmInJpg(RKADK_U32 u32CamId, RKADK_CHAR *pszFileName, RKADK_JPG_THUMB_TYPE_E eThmType, RKADK_U8 *pu8Buf, RKADK_U32 *pu32Size);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| pszFileName | JPGファイルパス | 入力 |
| eThmType | サムネイルタイプ | 入力 |
| pu8バス | 入力:サムネイルデータストレージポインター、出力:実際のサムネイルデータ | 入力/出力 |
| pu32サイズ | 入力: pu8Bufの長さ、出力: 実際のサムネイルデータの長さ | 入力/出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_photo.h ライブラリファイル: librkadk.so

**例**

rkadk_thumb_test

**その他**

いいえ。

#### 5.2.6 RKADK_PHOTO_GetThmInJpgEx {#526-rkadk_photo_getthminjpgex}

**記述**

JPGサムネイルは、出力サムネイルタイプと解像度の仕様をサポートするJPGファイルからサムネイルデータを取得します。 RKADK_PHOTO_ThumbBufFree と併用して使用しなければなりません。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PHOTO_GetThmInJpgEx(RKADK_U32 u32CamId, RKADK_CHAR *pszFileName, RKADK_JPG_THUMB_TYPE_E eThmType, RKADK_THUMB_ATTR_S *pstThumbAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| pszFileName | JPGファイルパス | 入力 |
| eThmType | サムネイルタイプ | 入力 |
| pstThumbAttr | サムネイル属性構造ポインタ | 入力/出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_photo.h ライブラリファイル: librkadk.so

**例**

rkadk_thumb_test

**その他**

RKADK_PHOTO_ThumbBufFree

#### 5.2.7 RKADK_PHOTO_ThumbBufFree {#527-rkadk_photo_thumbbuffree}

**記述**

RKADK_PHOTO_GetThmInJpgEx でリクエストされたメモリを解放します。 RKADK_PHOTO_GetThmInJpgEx と併用して使用しなければなりません。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PHOTO_ThumbBufFree(RKADK_THUMB_ATTR_S *pstThumbAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstThumbAttr | サムネイル属性構造ポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_photo.h ライブラリファイル: librkadk.so

**例**

rkadk_thumb_test

**その他**

RKADK_PHOTO_GetThmInJpgEx

#### 5.2.8 RKADK_MEDIA_SetVencRotation {#528-rkadk_media_setvencrotation}

**記述**

VENC チャンネルの回転を設定します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MEDIA_SetVencRotation(RKADK_U32 u32CamId, ROTATION_E enRotation, RKADK_STREAM_TYPE_E enStreamType);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| enRotation | 回転角度 | 入力 |
| enStreamType | ストリームタイプ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_media_comm.h ライブラリファイル: librkadk.so

#### 5.2.9 RKADK_MEDIA_ToggleVencMirror {#529-rkadk_media_togglevencmirror}

**記述**

VENC チャンネルミラーを設定します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MEDIA_ToggleVencMirror(RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType, bool mirror);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| enStreamType | ストリームタイプ | 入力 |
| ミラー | 鏡を有効にするかどうか | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_media_comm.h ライブラリファイル: librkadk.so

#### 5.2.10 RKADK_MEDIA_ToggleVencFlip {#5210-rkadk_media_togglevencflip}

**記述**

VENC チャンネル フリップを設定します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_MEDIA_ToggleVencFlip(RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType, bool flip);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| enStreamType | ストリームタイプ | 入力 |
| フリップ | フリップを有効にするかどうか | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_media_comm.h ライブラリファイル: librkadk.so

### 5.3 データの種類 {#53-type-of-data}

カメラモジュールは、主に以下のデータタイプを提供します。 RKADK_PHOTO_TYPE_E : 写真型列挙 RKADK_PHOTO_SINGLE_ATTR_S : シングルスナップショット属性構造 RKADK_PHOTO_MULTIPLE_ATTR_S : 複数のスナップショット属性構造 RKADK_PHOTO_RECV_DATA_S : 写真データ構造 RKADK_PHOTO_DATA_RECV_FN_PTR : 機能ポインターを受信する写真データ RKADK_TAKE_PHOTO_ATTR_S : 写真属性構造 RKADK_PHOTO_ATTR_S : タスク属性構造 RKADK_JPG_THUMB_TYPE_E : JPGサムネイル型列挙 RKADK_THUMB_TYPE_E : 出力サムネイル式列挙 RKADK_THUMB_ATTR_S : サムネイル属性構造 ROTATION_E : 回転式列挙 RKADK_PHOTO_FMT_CHANGE_S : フォーマット変換パラメータ構造, のために使用される FBC0/NV16 フォーマット変換

#### 5.3.1 RKADK_PHOTO_TYPE_E {#531-rkadk_photo_type_e}

**記述**

写真型列挙を定義します。

**定義**

```text
typedef enum {
  RKADK_PHOTO_TYPE_SINGLE = 0,
  RKADK_PHOTO_TYPE_MULTIPLE,
  RKADK_PHOTO_TYPE_LAPSE, // TODO
  RKADK_PHOTO_TYPE_BUTT
} RKADK_PHOTO_TYPE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_PHOTO_TYPE_SINGLE | シングルスナップショットモード |
| RKADK_PHOTO_TYPE_MULTIPLE | 複数のスナップショットモード |
| RKADK_PHOTO_TYPE_LAPSE | タイムラプス撮影(保存) |

**関連データの種類とインターフェイス**

RKADK_TAKE_PHOTO_ATTR_S

#### 5.3.2 RKADK_PHOTO_SINGLE_ATTR_S {#532-rkadk_photo_single_attr_s}

**記述**

単一のフォト属性構造を定義します。

**定義**

```text
typedef struct {
  // TODO
  RKADK_S32 s32Time_sec;
} RKADK_PHOTO_SINGLE_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| s32Time_sec | 予約済み |

**関連データの種類とインターフェイス**

RKADK_TAKE_PHOTO_ATTR_S

#### 5.3.3 RKADK_PHOTO_MULTIPLE_ATTR_S {#533-rkadk_photo_multiple_attr_s}

**記述**

複数のフォト属性構造を定義します。

**定義**

```text
typedef struct {
  /* s32Count is -1 that means continuous photo, larger than 0 that meas photo
   * number */
  RKADK_S32 s32Count;
} RKADK_PHOTO_MULTIPLE_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| s32Countの | 連続撮影回数-1は、RKADK_PHOTO_DeInitが呼ばれるまで連続撮影を意味します |

**関連データの種類とインターフェイス**

RKADK_TAKE_PHOTO_ATTR_SS

#### 5.3.4 RKADK_PHOTO_THUMB_ATTR_S {#534-rkadk_photo_thumb_attr_s}

**記述**

サムネイルパラメータ属性構造を定義します。

**定義**

```text
#define RKADK_MPF_LARGE_THUMB_NUM_MAX 2  /* Supports the maximum number of MPF thumbnails to
be generated simultaneously */

typedef struct rkSIZE_S {
  RK_U32 u32Width;               /* Thumbnail width*/
  RK_U32 u32Height;              /* Thumbnail height */
} SIZE_S;

typedef enum {
  RKADK_PHOTO_MPF_SINGLE = 0,    /* Single MPF thumbnail */
  RKADK_PHOTO_MPF_MULTI,         /* Multiple MPF thumbnails */
  RKADK_PHOTO_MPF_BUTT
} RKADK_PHOTO_MPF_MODE_E;

typedef struct {
  RKADK_U8 u8LargeThumbNum;      /* Number of generated MPF thumbnails*/
  SIZE_S astLargeThumbSize[RKADK_MPF_LARGE_THUMB_NUM_MAX];  /* Each thumbnail resolution */
} RKADK_PHOTO_MPF_CFG_S;
typedef struct {
  RKADK_PHOTO_MPF_MODE_E eMode;  /* MPF thumbnail mode */
  RKADK_PHOTO_MPF_CFG_S sCfg;    /* MPF thumbnail configuration */
} RKADK_PHOTO_MPF_ATTR_S;

typedef struct {
  RKADK_BOOL bSupportDCF; /* Fixed resolution: 160 * 120 jpg */
  RKADK_PHOTO_MPF_ATTR_S stMPFAttr;
} RKADK_PHOTO_THUMB_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| bSupportDCF | DCFのサムネイルを生成するかどうか(修正解像度160*120) |
| stMPFAttr | MPFサムネイル属性パラメータ |

**関連データの種類とインターフェイス**

RKADK_PHOTO_ATTR_S

#### 5.3.5 RKADK_PHOTO_RECV_DATA_S {#535-rkadk_photo_recv_data_s}

**記述**

写真のデータ構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U8 *pu8DataBuf;
  RKADK_U32 u32DataLen;
  RKADK_U32 u32CamId;
  bool bStreamEnd;
  void *userdata;
} RKADK_PHOTO_RECV_DATA_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| pu8DataBufの使い方 | データポインター |
| u32DataLen(データレン) | データ長 |
| u32CamIdの特長 | カメラID |
| bStreamEnd | JPEG Slice の主に使用されるデータストリームが終了しているかどうか |
| ユーザデータ | ユーザーデータポインタ |

**関連データの種類とインターフェイス**

RKADK_PHOTO_DATA_RECV_FN_PTR

#### 5.3.6 RKADK_PHOTO_DATA_RECV_FN_PTR {#536-rkadk_photo_data_recv_fn_ptr}

**記述**

関数ポインターを受信するカメラのデータを定義します。

**定義**

```text
typedef void (*RKADK_PHOTO_DATA_RECV_FN_PTR)(RKADK_PHOTO_RECV_DATA_S *pstData);
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| pstData | データポインター |

**関連データの種類とインターフェイス**

RKADK_PHOTO_RECV_DATA_S RKADK_PHOTO_ATTR_S

#### 5.3.7 RKADK_TAKE_PHOTO_ATTR_S {#537-rkadk_take_photo_attr_s}

**記述**

写真属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_PHOTO_TYPE_E enPhotoType;
  union tagPhotoTypeAttr {
    RKADK_PHOTO_SINGLE_ATTR_S stSingleAttr;
    RKADK_PHOTO_LAPSE_ATTR_S stLapseAttr; // TODO
    RKADK_PHOTO_MULTIPLE_ATTR_S stMultipleAttr;
  } unPhotoTypeAttr;
} RKADK_TAKE_PHOTO_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enPhotoType | 撮影の種類 |
| stSingleAttr | 単一のフォトパラメータ属性 |
| stMultipleAttr | 多写真パラメータ属性 |
| stLapseAttr | タイムラプスフォトパラメータ属性(保存) |

**関連データの種類とインターフェイス**

RKADK_PHOTO_TYPE_E RKADK_PHOTO_SINGLE_ATTR_S RKADK_PHOTO_MULTIPLE_ATTR_S RKADK_PHOTO_TakePhoto

#### 5.3.8 RKADK_PHOTO_FMT_CHANGE_S {#538-rkadk_photo_fmt_change_s}

**記述**

FBC0/NV16のフォーマット変換に使用するフォーマット変換パラメータ構造を定義します

**定義**

```text
typedef struct {
  RKADK_U32 u32VencChn;
  RKADK_U32 u32VdecChn;

  //format change venc parameter
  RKADK_U32 u32BitRate;   //default 4M
  RKADK_U32 u32Profile;   //default 77
} RKADK_PHOTO_FMT_CHANGE_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32VencChn(スレンダー) | フォーマット変換に使用されるVENCチャンネルID |
| u32VdecChnの特長 | フォーマット変換に使用されるVDECチャンネルID |
| u32BitRateの特長 | ビットレート、デフォルト4Mのエンコード |
| u32Profileの仕様 | 符号化レベル、デフォルト 77 |

**関連データの種類とインターフェイス**

RKADK_PHOTO_ATTR_S RKADK_PHOTO_Init

#### 5.3.9 RKADK_PHOTO_ATTR_S {#539-rkadk_photo_attr_s}

**記述**

写真タスク属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32CamId;
  RKADK_PHOTO_THUMB_ATTR_S stThumbAttr;
  RKADK_PHOTO_DATA_RECV_FN_PTR pfnPhotoDataProc;
  void *userdata;
  RKADK_POST_ISP_ATTR_S *pstPostIspAttr;
  RKADK_PHOTO_FMT_CHANGE_S stFmtChange;
} RKADK_PHOTO_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32CamIdの特長 | カメラID |
| stThumbAttr | Thumbnail パラメータ属性 |
| pfnPhotoDataProc | コールバック機能ポインターを受信する写真データ |
| ユーザデータ | ユーザーデータポインタ |
| pstPostIspAttr | AI ISP属性を投稿する |
| stFmtChange | FBC0/NV16のフォーマット変換のためのフォーマット変換パラメータ |

**関連データの種類とインターフェイス**

RKADK_PHOTO_THUMB_ATTR_S RKADK_PHOTO_DATA_RECV_FN_PTR RKADK_POST_ISP_ATTR_S RKADK_PHOTO_FMT_CHANGE_S RKADK_PHOTO_Init

#### 5.3.10 RKADK_JPG_THUMB_TYPE_E {#5310-rkadk_jpg_thumb_type_e}

**記述**

JPGサムネイル型列挙を定義します。

**定義**

```text
typedef enum {
  RKADK_JPG_THUMB_TYPE_DCF,
  RKADK_JPG_THUMB_TYPE_MFP1,
  RKADK_JPG_THUMB_TYPE_MFP2,
  RKADK_JPG_THUMB_TYPE_BUTT
} RKADK_JPG_THUMB_TYPE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_JPG_THUMB_TYPE_DCF | DCFサムネイル |
| RKADK_JPG_THUMB_TYPE_MFP1 | MPF1サムネイル |
| RKADK_JPG_THUMB_TYPE_MFP2 | MPF2サムネイル |

**関連データの種類とインターフェイス**

RKADK_PHOTO_GetThmInJpg RKADK_PHOTO_GetThmInJpgEx

#### 5.3.11 RKADK_THUMB_TYPE_E {#5311-rkadk_thumb_type_e}

**記述**

出力サムネイル型列挙を定義します。

**定義**

```text
typedef enum {
  RKADK_THUMB_TYPE_NV12 = 0,
  RKADK_THUMB_TYPE_JPEG,
  RKADK_THUMB_TYPE_RGB565,
  RKADK_THUMB_TYPE_RGBA8888,
  RKADK_THUMB_TYPE_BGRA8888
} RKADK_THUMB_TYPE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_THUMB_TYPE_NV12 | NV12の出力サムネイル |
| RKADK_THUMB_TYPE_JPEG | JPG形式のサムネイル出力 |
| RKADK_THUMB_TYPE_RGB565 | RGB565の出力サムネイル |
| RKADK_THUMB_TYPE_RGBA8888 | RGBA9888の出力サムネイル |
| RKADK_THUMB_TYPE_BGRA8888 | BGRA8888の出力フォーマットのサムネイル |

**関連データの種類とインターフェイス**

RKADK_THUMB_ATTR_S RKADK_GetThmInMp4Ex RKADK_PHOTO_GetThmInJpgEx

#### 5.3.12 RKADK_THUMB_ATTR_S {#5312-rkadk_thumb_attr_s}

**記述**

サムネイル属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_THUMB_TYPE_E enType;
  // 4 alignment
  RKADK_U32 u32Width;
  // 2 alignment
  RKADK_U32 u32Height;
  // 4 alignment
  RKADK_U32 u32VirWidth;
  // 2 alignment
  RKADK_U32 u32VirHeight;
  RKADK_U8 *pu8Buf;
  RKADK_U32 u32BufSize;
} RKADK_THUMB_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enType | 目的のサムネイルタイプ |
| u32Widthの特長 | 目的のサムネイル幅を入力して、実際のサムネイル幅を出力します |
| u32Heightの特長 | 目的のサムネイルの高さを入力して、実際のサムネイルの高さを出力します |
| u32VirWidthの特長 | サムネイルの目的の仮想幅を入力して、サムネイルの実際の仮想幅を出力します |
| u32VirHeight(アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・アット・ア・ア・ザ・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ア・ | サムネイルの目的の仮想高さを入力し、サムネイルの実際の仮想高さを出力します |
| pu8バス | サムネイルデータポインター |
| u32バス サイズ | サムネイルデータの長さ |

**関連データの種類とインターフェイス**

RKADK_THUMB_TYPE_E

RKADK_GetThmInMp4Ex RKADK_PHOTO_GetThmInJpgEx

#### 5.3.13 ROTATION_E {#5313-rotation_e}

**記述**

回転タイプの列挙を定義します。

**定義**

```text
typedef enum rkROTATION_E {
    ROTATION_0        = 0,
    ROTATION_90       = 1,
    ROTATION_180      = 2,
    ROTATION_270      = 3,
    ROTATION_BUTT
} ROTATION_E;
```

**関連データの種類とインターフェイス**

RKADK_MEDIA_SetVencRotation

## 6. .. リモートプレビュー {#6-remote-preview}

### 6.1 概要 {#61-overview}

ビデオをプレビューするためのコールバックインターフェイスを提供し、ビデオおよびオーディオ情報を入手し、VENCを起動し、AENCを起動し、AENCを停止し、オーディオとビデオフレームデータを処理するための機能を登録します。

### 6.2 API リファレンス {#62-api-reference}

#### 6.2.1 RKADK_STREAM_VideoInit {#621-rkadk_stream_videoinit}

**記述**

ビデオ モジュールを初期化: VI、VENC。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STREAM_VideoInit(RKADK_STREAM_VIDEO_ATTR_S *pstVideoAttr, RKADK_MW_PTR *ppHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstVideoAttr | ビデオ属性ポインタ | 入力 |
| ppHandle | 作成されたビデオタスクポインタ | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_stream.h ライブラリファイル: librkadk.so

**通知**

Video モジュールの初期化はサポートされていません。

**例**

rkadk_stream_test

**その他**

RKADK_STREAM_VideoDeInit

#### 6.2.2 RKADK_STREAM_VideoDeInit {#622-rkadk_stream_videodeinit}

**記述**

ビデオ モジュールの決定: VI、VENC。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STREAM_VideoDeInit(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | ビデオタスクポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_stream.h ライブラリファイル: librkadk.so

**通知**

繰り返しの決定はサポートされていません。

**例**

rkadk_stream_test

**その他**

RKADK_STREAM_VideoInit

#### 6.2.3 RKADK_STREAM_VencStart {#623-rkadk_stream_vencstart}

**記述**

VENC を有効にします。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STREAM_VencStart(RKADK_MW_PTR pHandle, RKADK_S32 s32FrameCnt);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | ビデオタスクポインタ | 入力 |
| s32FrameCntの特長 | 受信する画像フレームの数を指定すると、-1 は VencStop が呼び出されるまで無限の受信を意味します。 | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_stream.h ライブラリファイル: librkadk.so

**通知**

RKADK_STREAM_VencStart インターフェイスは、ビデオ モジュールが初期化された直後にのみ呼び出されます。 RKADK_STREAM_VencStart を呼び出すと、VENC データコールバック関数をトリガーしてデータを受信します。

**例**

rkadk_stream_test

**その他**

RKADK_STREAM_VencStop

#### 6.2.4 RKADK_STREAM_VencStop {#624-rkadk_stream_vencstop}

**記述**

無効なVENC。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STREAM_VencStop(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | ビデオタスクポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_stream.h ライブラリファイル: librkadk.so

**通知**

なし

**例**

rkadk_stream_test

**その他**

RKADK_STREAM_VencStart

#### 6.2.5 RKADK_STREAM_VideoReset {#625-rkadk_stream_videoreset}

**記述**

ストリームビデオを再構成します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STREAM_VideoReset(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | ビデオタスクポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_stream.h ライブラリファイル: librkadk.so

**通知**

RKADK_STREAM_VideoResetインターフェイスはRKADK_STREAM_VideoInitの後でだけ使用することができます。 解像度、フレームレート、ビットレート、エンコーディングタイプ、または録音タイプを切り替えるときは、RKADK_PARAM_SetCamParam API を使用して、ini ファイルのプレビューモジュールのパラメータをリセットします。 RV1126/RV1109およびRK3576は決断および符号化のタイプの動的転換を支えません。 RKADK_STREAM_VideoDeInit を最初に必要とし、新しい解像度やエンコーディングタイプを設定し、最終的には RKADK_STREAM_VideoInit を再び設定します。 プレビューや他のモジュールがVIチャンネルを共有している場合、プレビューとマルチプレックスモジュールの解像度は、VIとVENCの解像度の不一致を避けるために同時に切り替える必要があります。

**例**

rkadk_stream_test

#### 6.2.6 RKADK_STREAM_GetVideoInfo {#626-rkadk_stream_getvideoinfo}

**記述**

ビデオ情報を入手する。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STREAM_GetVideoInfo(RKADK_U32 u32CamId, RKADK_VIDEO_INFO_S *pstVideoInfo);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| pstVideoInfo | ビデオ情報構造ポインター | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_stream.h ライブラリファイル: librkadk.so

**通知**

なし

**例**

rkadk_stream_test

**その他**

なし

#### 6.2.7 RKADK_STREAM_AudioInit {#627-rkadk_stream_audioinit}

**記述**

オーディオモジュールの初期化:AI、AENC

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STREAM_AudioInit(RKADK_STREAM_AUDIO_ATTR_S *pstAudioAttr, RKADK_MW_PTR *ppHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstAudioAttr | オーディオ属性ポインタ | 入力 |
| ppHandle | 作成したオーディオタスクポインタ | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_stream.h ライブラリファイル: librkadk.so

**通知**

オーディオモジュールの初期化はサポートされていません。

**例**

rkadk_stream_test

**その他**

RKADK_STREAM_AudioDeInit

#### 6.2.8 RKADK_STREAM_AudioDeInit {#628-rkadk_stream_audiodeinit}

**記述**

オーディオモジュールの脱硝:AI、AENC

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STREAM_AudioDeInit(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | オーディオタスクポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_stream.h ライブラリファイル: librkadk.so

**通知**

なし

**例**

rkadk_stream_test

**その他**

RKADK_STREAM_AudioInit

#### 6.2.9 RKADK_STREAM_AencStart {#629-rkadk_stream_aencstart}

**記述**

AENCを有効にします。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STREAM_AencStart(RKADK_MW_PTR *pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | オーディオタスクポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_stream.h ライブラリファイル: librkadk.so

**通知**

RKADK_STREAM_AencStart インターフェイスは、オーディオモジュールが初期化された直後にのみ呼び出されます。 RKADK_STREAM_AencStart を呼び出すと、AENC データコールバック関数をトリガーしてデータを受信します。

**例**

rkadk_stream_test

**その他**

RKADK_STREAM_AencStop

#### 6.2.10 RKADK_STREAM_AencStop {#6210-rkadk_stream_aencstop}

**記述**

無効な AENC.

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STREAM_AencStop(RKADK_MW_PTR *pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | オーディオタスクポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_stream.h ライブラリファイル: librkadk.so

**通知**

なし

**例**

rkadk_stream_test

**その他**

RKADK_STREAM_AencStart

#### 6.2.11 RKADK_STREAM_GetAudioInfo {#6211-rkadk_stream_getaudioinfo}

**記述**

音声情報を入手してください。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STREAM_GetAudioInfo(RKADK_MW_PTR *pHandle, RKADK_AUDIO_INFO_S *pstAudioInfo);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | オーディオタスクポインタ | 入力 |
| pstAudioInfo | 音声情報構造ポインター | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_stream.h ライブラリファイル: librkadk.so

**通知**

なし

**例**

rkadk_stream_test

**その他**

なし

### 6.3 データの種類 {#63-type-of-data}

再生モジュールは主に次のデータタイプを提供します: RKADK_CODEC_TYPE_E:エンコードフォーマット列挙 RKADK_VENC_DATA_PROC_FUNC: VENCデータコールバック関数ポインター RKADK_VIDEO_STREAM_S: ビデオデータストリーム構造 RKADK_VENC_DATA_PACK_S: VENCデータパケット構造 RKADK_VENC_DATA_TYPE_S: VENCパケットタイプ RKADK_VIDEO_INFO_S: ビデオ情報構造 RKADK_STREAM_VIDEO_ATTR_S: ビデオタスク属性構造 RKADK_AUDIO_DATA_PROC_FUNC: 音声データコールバック機能ポインターRKADK_AUDIO_STREAM_S: オーディオデータ構造RKADK_AUDIO_INFO_S: オーディオ情報構造RKADK_STREAM_AUDIO_ATTR_S: オーディオタスク属性構造

#### 6.3.1 RKADK_CODEC_TYPE_E {#631-rkadk_codec_type_e}

**記述**

エンメレーション形式エンメレーションタイプを定義します。 オーディオエンコーディングはデフォルトではAACをサポートしていません。

**定義**

```text
typedef enum {
  //Video
  RKADK_CODEC_TYPE_H264 = 0,
  RKADK_CODEC_TYPE_H265,
  RKADK_CODEC_TYPE_MJPEG,
  RKADK_CODEC_TYPE_JPEG,

  //Audio
  RKADK_CODEC_TYPE_G711A,
  RKADK_CODEC_TYPE_G711U,
  RKADK_CODEC_TYPE_G726,
  RKADK_CODEC_TYPE_MP2,
  RKADK_CODEC_TYPE_MP3,
  RKADK_CODEC_TYPE_ACC,
  RKADK_CODEC_TYPE_PCM,
  RKADK_CODEC_TYPE_BUTT
} RKADK_CODEC_TYPE_E;
```

#### 6.3.2 RKADK_VENC_DATA_PROC_FUNC {#632-rkadk_venc_data_proc_func}

**記述**

VENC データコールバック関数ポインタを定義します。

**定義**

```text
typedef RKADK_S32 (*RKADK_VENC_DATA_PROC_FUNC)(RKADK_VIDEO_STREAM_S *pVStreamData);
```

**関連データの種類とインターフェイス**

RKADK_VIDEO_STREAM_S

#### 6.3.3 RKADK_VIDEO_STREAM_S {#633-rkadk_video_stream_s}

**記述**

ビデオストリーム構造を定義します。

**定義**

```text
typedef struct {
  RKADK_VENC_DATA_PACK_S astPack; /* stream pack attribute */
  RKADK_U32 u32Seq;               /* the list number of stream */
  RKADK_BOOL bEndOfStream;        /* frame end flag */
  RKADK_U32 u32CamId;
} RKADK_VIDEO_STREAM_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| astPack | パケット構造 |
| u32Seqの特長 | パケットシーケンスID |
| bEndOfStream | 予約済み |
| u32CamIdの特長 | カメラID |

**関連データの種類とインターフェイス**

RKADK_VENC_DATA_PACK_S RKADK_VENC_DATA_PROC_FUNC

#### 6.3.4 RKADK_VENC_DATA_PACK_S {#634-rkadk_venc_data_pack_s}

**記述**

VENC パケット構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U8 *apu8Addr;                /* the virtual address of stream */
  RKADK_U32 au32Len;                 /* the length of stream */
  RKADK_U64 u64PTS;                  /* time stamp */
  RKADK_VENC_DATA_TYPE_S stDataType; /* the type of stream */
} RKADK_VENC_DATA_PACK_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| apu8加算器 | データポインター |
| au32Len(アオシネ) | データ長 |
| u64PTSの特長 | タイムスタンプ |
| stDataType | データ型 |

**関連データの種類とインターフェイス**

RKADK_VENC_DATA_TYPE_S RKADK_VIDEO_STREAM_S

#### 6.3.5 RKADK_VENC_DATA_TYPE_S {#635-rkadk_venc_data_type_s}

**記述**

VENC パケットタイプを定義します。

**定義**

```text
/* the nalu type of H264 */
typedef enum {
  RKADK_H264E_NALU_BSLICE = 0,   /* B SLICE types */
  RKADK_H264E_NALU_PSLICE = 1,   /* P SLICE types */
  RKADK_H264E_NALU_ISLICE = 2,   /* I SLICE types */
  RKADK_H264E_NALU_IDRSLICE = 5, /* IDR SLICE types */
  RKADK_H264E_NALU_SEI = 6,      /* SEI types */
  RKADK_H264E_NALU_SPS = 7,      /* SPS types */
  RKADK_H264E_NALU_PPS = 8,      /* PPS types */
  RKADK_H264E_NALU_BUTT
} RKADK_H264E_NALU_TYPE_E;
/* the nalu type of H265 */
typedef enum {
  RKADK_H265E_NALU_BSLICE = 0,    /* B SLICE types */
  RKADK_H265E_NALU_PSLICE = 1,    /* P SLICE types */
  RKADK_H265E_NALU_ISLICE = 2,    /* I SLICE types */
  RKADK_H265E_NALU_IDRSLICE = 19, /* IDR SLICE types */
  RKADK_H265E_NALU_VPS = 32,      /* VPS types */
  RKADK_H265E_NALU_SPS = 33,      /* SPS types */
  RKADK_H265E_NALU_PPS = 34,      /* PPS types */
  RKADK_H265E_NALU_SEI = 39,      /* SEI types */
  RKADK_H265E_NALU_BUTT
} RKADK_H265E_NALU_TYPE_E;

typedef struct {
  RKADK_CODEC_TYPE_E enPayloadType;      /* H.264/H.265/JPEG/MJPEG */
  union {
    RKADK_H264E_NALU_TYPE_E enH264EType; /* H264E NALU types */
    RKADK_H265E_NALU_TYPE_E enH265EType; /* H265E NALU types */
    RKADK_JPEGE_PACK_TYPE_E enJPEGEType; /* TODO: JPEGE PACK types*/
  };
} RKADK_VENC_DATA_TYPE_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enPayloadType | 符号化のタイプ |
| enH264EType | H264エンコードされたパケットタイプ |
| enH265EType | H265 は、パケット型をエンコードしました |
| enJPEGEType | 予約済み |

**関連データの種類とインターフェイス**

RKADK_CODEC_TYPE_E RKADK_VENC_DATA_PACK_S

#### 6.3.6 RKADK_VIDEO_INFO_S {#636-rkadk_video_info_s}

**記述**

ビデオ情報構造を定義します。

**定義**

```text
typedef struct {
  RKADK_CODEC_TYPE_E enCodecType;
  RKADK_U32 u32Width;
  RKADK_U32 u32Height;
  RKADK_U32 u32BitRate;
  RKADK_U32 u32FrameRate;
  RKADK_U32 u32Gop;
} RKADK_VIDEO_INFO_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enPayloadType | 符号化のタイプ |
| u32Widthの特長 | 決断の幅 |
| u32Heightの特長 | 決断の高さ |
| u32BitRateの特長 | ビットレート |
| u32FrameRateの特長 | フレーム率 |
| u32Gopの特長 | Iフレーム間隔 |

**関連データの種類とインターフェイス**

RKADK_CODEC_TYPE_E RKADK_STREAM_GetVideoInfo

#### 6.3.7 RKADK_STREAM_VIDEO_ATTR_S {#637-rkadk_stream_video_attr_s}

**記述**

ビデオタスク属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32CamId;
  RKADK_VENC_DATA_PROC_FUNC pfnDataCB;
} RKADK_STREAM_VIDEO_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32CamIdの特長 | カメラID |
| pfnDataCB | ビデオデータ出力コールバック機能 |

**関連データの種類とインターフェイス**

RKADK_VENC_DATA_PROC_FUNC RKADK_STREAM_VideoInit

#### 6.3.8 RKADK_AUDIO_DATA_PROC_FUNC {#638-rkadk_audio_data_proc_func}

**記述**

AENC データのコールバック関数ポインタを定義します。

**定義**

```text
typedef RKADK_S32 (*RKADK_AUDIO_DATA_PROC_FUNC)(RKADK_AUDIO_STREAM_S *pAStreamData);
```

**関連データの種類とインターフェイス**

RKADK_AUDIO_STREAM_S

#### 6.3.9 RKADK_AUDIO_STREAM_S {#639-rkadk_audio_stream_s}

**記述**

オーディオデータフロー構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U8 *pStream;      /* the virtual address of stream */
  RKADK_U32 u32Len;       /* stream lenth, by bytes */
  RKADK_U64 u64TimeStamp; /* frame time stamp */
  RKADK_U32 u32Seq;       /* frame seq, if stream is not a valid frame,u32Seq is 0 */
  RKADK_CODEC_TYPE_E enType;
} RKADK_AUDIO_STREAM_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| pStream | データポインター |
| u32Lenの | データ長 |
| u64Timeスタンプ | タイムスタンプ |
| u32Seqの特長 | シリアル番号 |
| enType | オーディオデータエンコーディングタイプ |

**関連データの種類とインターフェイス**

RKADK_AUDIO_DATA_PROC_FUNC

#### 6.3.10 RKADK_AUDIO_INFO_S {#6310-rkadk_audio_info_s}

**記述**

音声情報構造を定義します。

**定義**

```text
typedef struct {
  RKADK_CODEC_TYPE_E enCodecType;
  RKADK_U32 u32ChnCnt;
  RKADK_U32 u32SampleRate;
  RKADK_U32 u32AvgBytesPerSec;
  RKADK_U32 u32SamplesPerFrame;
  RKADK_U16 u16SampleBitWidth;
} RKADK_AUDIO_INFO_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enPayloadType | 符号化のタイプ |
| u32ChnCnttの | チャンネル数 |
| u32SampleRate(サンプル) | 見本抽出率 |
| u32AvgBytesPerSec の使い方 | レートをバイト |
| u32SamplesPerFrameの仕様 | フレームごとのサンプルの数 |
| u16SampleBitWidthの特長 | サンプルごとのビット数 |

**関連データの種類とインターフェイス**

RKADK_CODEC_TYPE_E RKADK_STREAM_GetAudioInfo

#### 6.3.11 RKADK_STREAM_AUDIO_ATTR_S {#6311-rkadk_stream_audio_attr_s}

**記述**

オーディオタスク属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32CamId;
  RKADK_CODEC_TYPE_E enCodecType;
  RKADK_AUDIO_DATA_PROC_FUNC pfnPcmDataCB;
  RKADK_AUDIO_DATA_PROC_FUNC pfnAencDataCB;
} RKADK_STREAM_AUDIO_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32CamIdの特長 | カメラID |
| enCodecType | 符号化のタイプ |
| pfnPcmDataCB | PCMのデータ出力コールバック機能 |
| pfnAencDataCB | 音声エンコードされたデータ出力コールバック機能 |

**関連データの種類とインターフェイス**

RKADK_AUDIO_DATA_PROC_FUNC RKADK_STREAM_AudioInit

## 7. . プレイヤー {#7-player}

### 7.1 概要 {#71-overview}

ローカルオーディオとビデオファイル、RTSPネットワークストリーム再生機能を提供し、基本的な再生制御操作をサポートしています:再生、一時停止、検索、および画面スナップショット。 プレイヤー機能は、RV1109/RV1126、RV1103/RV1103、RK3308、RK3506プラットフォームと互換性があります。 RV1109/RV1126はハードウェア解読、他のプラットホームの使用ソフトウェア解読。

### 7.2 API リファレンス {#72-api-reference}

#### 7.2.1 RKADK_PLAYER_Create {#721-rkadk_player_create}

**記述**

プレーヤーを作成します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_Create(RKADK_MW_PTR *ppPlayer, RKADK_PLAYER_CFG_S *pstPlayCfg);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ppPlayer | プレイヤーポインタを作成 | 出力 |
| pstPlayCfg | プレイヤーのプロパティ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**通知**

同じプレーヤーの繰り返し作成はサポートされていません。

**例**

rkadk_player_test

**その他**

RKADK_PLAYER_Destroy

#### 7.2.2 RKADK_PLAYER_Destroy {#722-rkadk_player_destroy}

**記述**

プレイヤーを破壊する。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_Destroy(RKADK_MW_PTR pPlayer);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**通知**

同じプレーヤーの繰り返し破壊はサポートされていません。

**例**

rkadk_player_test

**その他**

RKADK_PLAYER_Create

#### 7.2.3 RKADK_PLAYER_SetDataSource {#723-rkadk_player_setdatasource}

**記述**

再生するファイルのパスを設定します。 プレイヤーがサードパーティのデクサライブラリを有効にすると、RKADK_PLAYER_SetDataParam を使用する必要があります。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_SetDataSource(RKADK_MW_PTR pPlayer, const RKADK_CHAR *pszfilePath);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |
| pszfilePath | 再生するファイルのパス | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**通知**

RKADK_PLAYER_SetDataSource インターフェイスは、プレイヤーが作成した後にのみ呼び出されます。

**例**

rkadk_player_test

**その他**

なし

#### 7.2.4 RKADK_PLAYER_SetDataParam {#724-rkadk_player_setdataparam}

**記述**

再生するファイルのオーディオとビデオパラメータを設定します。 プレイヤーがサードパーティのデクサライブラリを有効にしたときに、このインターフェイスを使用, そうでなければ、RKADK_PLAYER_SetDataSourceを使用します.

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_SetDataParam(RKADK_MW_PTR pPlayer, RKADK_PLAYER_DATA_PARAM_S *pstDataParam);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |
| pstDataParam | 再生するファイルのオーディオとビデオパラメータ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**通知**

RKADK_PLAYER_SetDataParam インターフェイスは、プレイヤーが作成した後にのみ呼び出されます。

**例**

rkadk_player_test

**その他**

RKADK_PLAYER_SendAudioPacket RKADK_PLAYER_SendVideoPacket

#### 7.2.5 RKADK_PLAYER_Prepare {#725-rkadk_player_prepare}

**記述**

遊ぶ準備ができました。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_Prepare(RKADK_MW_PTR pPlayer);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**通知**

RKADK_PLAYER_Prepareインターフェイスは、プレイヤーの作成と再生パスの設定後にのみ呼び出されます。

**例**

rkadk_player_test

**その他**

なし

#### 7.2.6 RKADK_PLAYER_GetCurrentPosition {#726-rkadk_player_getcurrentposition}

**記述**

現在の再生の進行状況を取得します。

**Syntax**(シンタックス)**

```c
RKADK_S64 RKADK_PLAYER_GetCurrentPosition(RKADK_MW_PTR pPlayer);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 再生の進行、単位ms | 成功 |
| -1 | 失敗 |

**お問い合わせ**

ヘッダファイル: rkadk_player.h

ライブラリファイル: librkadk.so

**通知**

なし

**例**

rkadk_player_test

**その他**

なし

#### 7.2.7 RKADK_PLAYER_Play {#727-rkadk_player_play}

**記述**

プレイを開始。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_Play(RKADK_MW_PTR pPlayer);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**通知**

RKADK_PLAYER_Play インターフェイスは、RKADK_PLAYER_Prepare を呼び出すとのみ呼び出されます。

**例**

rkadk_player_test

**その他**

RKADK_PLAYER_Stop

#### 7.2.8 RKADK_PLAYER_Stop {#728-rkadk_player_stop}

**記述**

再生を停止し、リソースを解放します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_Stop(RKADK_MW_PTR pPlayer);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**通知**

なし

**例**

rkadk_player_test

**その他**

RKADK_PLAYER_Play

#### 7.2.9 RKADK_PLAYER_Pause {#729-rkadk_player_pause}

**記述**

再生をパユースします。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_Pause(RKADK_MW_PTR pPlayer);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**通知**

なし

**例**

rkadk_player_test

**その他**

RKADK_PLAYER_Play

#### 7.2.10 RKADK_PLAYER_Seek {#7210-rkadk_player_seek}

**記述**

参照してください。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_Seek(RKADK_MW_PTR pPlayer, RKADK_S64 s64TimeInMs);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |
| s64TimeInMsの特長 | 参照時間 | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**通知**

RKADK_PLAYER_Seek インターフェイスは、RKADK_PLAYER_Play を呼び出すとのみ呼び出されます。

**例**

rkadk_player_test

**その他**

RKADK_PLAYER_Play

#### 7.2.11 RKADK_PLAYER_GetPlayStatus {#7211-rkadk_player_getplaystatus}

**記述**

現在の再生状態を取得します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_GetPlayStatus(RKADK_MW_PTR pPlayer, RKADK_PLAYER_STATE_E *penState);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |
| penState | 現在の再生状態 | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**通知**

なし

**例**

rkadk_player_test

**その他**

なし

#### 7.2.12 RKADK_PLAYER_GetDuration {#7212-rkadk_player_getduration}

**記述**

現在の再生ファイルの持続時間を取得します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_GetDuration(RKADK_MW_PTR pPlayer, RKADK_U32 *pDuration);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |
| pDuration | 現在の再生ファイルの長さ、単位はmsです | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**通知**

なし

**例**

rkadk_player_test

**その他**

なし

#### 7.2.13 RKADK_PLAYER_Snapshot {#7213-rkadk_player_snapshot}

**記述**

プレイヤーのスクリーンショットは、現在表示されている画像をJPEGデータにエンコードします。 生成したJPEGデータをRKADK_PPLAYER_SNAPSHOT_RECV_FNコールバックに登録することで取得できます。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_Snapshot(RKADK_MW_PTR pPlayer);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**例**

rkadk_player_test

**その他**

なし

#### 7.2.14 RKADK_PLAYER_SendAudioPacket {#7214-rkadk_player_sendaudiopacket}

**記述**

プレイヤーがサードパーティのデクサライブラリを有効にした場合、このインターフェイスは、デコードと再生のために、デカプソス化されたオーディオデータをプレーヤーに送信するために使われます。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_SendAudioPacket(RKADK_MW_PTR pPlayer, RKADK_PLAYER_PACKET *pstPacket);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |
| pstPacket | 送信パケット | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**通知**

このインターフェイスを使用する前に、RKADK_PLAYER_SetDataParam を音声とビデオ関連のパラメーターを設定する必要があります。

**例**

rkadk_player_test

**その他**

RKADK_PLAYER_SendVideoPacket RKADK_PLAYER_SetDataParam

#### 7.2.15 RKADK_PLAYER_SendVideoPacket {#7215-rkadk_player_sendvideopacket}

**記述**

プレイヤーがサードパーティのデクサライブラリを有効にした場合、このインターフェイスは、デコードと再生のために、デカプソス化されたビデオデータをプレーヤーに送信するために使われます。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_SendVideoPacket(RKADK_MW_PTR pPlayer, RKADK_PLAYER_PACKET *pstPacket);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |
| pstPacket | 送信パケット | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**通知**

このインターフェイスを使用する前に、RKADK_PLAYER_SetDataParam を音声とビデオ関連のパラメーターを設定する必要があります。

**例**

rkadk_player_test

**その他**

RKADK_PLAYER_SendAudioPacket RKADK_PLAYER_SetDataParam

#### 7.2.16 RKADK_PLAYER_GetSendFrameNum {#7216-rkadk_player_getsendframenum}

**記述**

正常にデコードされたフレームの数を取得します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_GetSendFrameNum(RKADK_MW_PTR pPlayer);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| フレーム数 | 成功 |
| -1 | 失敗 |

**お問い合わせ**

ヘッダファイル: rkadk_player.h

ライブラリファイル: librkadk.so Note パス/ストップ後にカウントがリセットされます。

**例**

rkadk_player_test

**関連トピック**

なし

#### 7.2.17 RKADK_PLAYER_SetVdecWaterline {#7217-rkadk_player_setvdecwaterline}

**記述**

VDEC のウォーターラインを置きます。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_SetVdecWaterline(RKADK_MW_PTR pPlayer, RKADK_U32 u32VdecWaterline);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 入力 |
| u32VdecWaterlineの特長 | ウォーターライン値 | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.hライブラリファイル: librkadk.so Note VDECのウォーターラインを設定した後、VDECバッファが水線値に達すると再生が開始されます。

**例**

rkadk_player_test

**関連トピック**

なし

#### 7.2.18 RKADK_PLAYER_SetAoVolume {#7218-rkadk_player_setaovolume}

**記述**

再生ボリュームを設定します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PLAYER_SetAoVolume(RKADK_MW_PTR pPlayer, RKADK_S32 s32Volume);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pPlayer | プレイヤーポインタ | 出力 |
| s32ボリューム | ボリューム値 | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_player.h ライブラリファイル: librkadk.so

**注意**

なし

**例**

rkadk_player_test

**関連トピック**

なし

### 7.3 データの種類 {#73-type-of-data}

再生モジュールは、主に次のデータタイプを提供します: RKADK_PLAYER_EVENT_E: 再生イベントの列挙型 RKADK_PLAYER_EVENT_FN: 再生イベントコールバック関数ポインタ

RKADK_PLAYER_CFG_S: プレイヤー属性構造 RKADK_VO_FORMAT_E: 画像ピクセル形式列挙型 RKADK_VO_INTF_TYPE_E: 表示インターフェイス列挙型 RKADK_PLAYER_FRAME_INFO_S: 画像情報構造 RKADK_PLAYER_STATE_E: 再生バックステータス列挙型 RKADK_PLAYER_DATA_PARAM_S: オーディオとビデオパラメータ構造 RKADK_PLAYER_PACKET: プレーヤーデータ構造 RKADK_PLAYER_RTSP_CFG_S: RTSP属性構造 RKADK_PLAYER_VDEC_CFG_S: VDEC属性構造 RKADK_PLAYER_SNAPSHOT_CFG_S:スクリーンショット属性構造 RKADK_PLAYER_SNAPSHOT_S:スクリーンショットデータ構造 RKADK_PPLAYER_SNAPSHOT_RECV_FN:スクリーンショットデータコールバック関数ポインタ

#### 7.3.1 RKADK_PLAYER_EVENT_E {#731-rkadk_player_event_e}

**記述**

再生イベントの列挙型を定義します。

**定義**

```text
typedef enum {
  RKADK_PLAYER_EVENT_STATE_CHANGED = 0x0,
  RKADK_PLAYER_EVENT_PREPARED,
  RKADK_PLAYER_EVENT_PLAY,
  RKADK_PLAYER_EVENT_PAUSED,
  RKADK_PLAYER_EVENT_STOPPED,
  RKADK_PLAYER_EVENT_EOF,
  RKADK_PLAYER_EVENT_SOF,
  RKADK_PLAYER_EVENT_SEEK_END,
  RKADK_PLAYER_EVENT_ERROR,
  RKADK_PLAYER_EVENT_BUTT
} RKADK_PLAYER_EVENT_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_PLAYER_EVENT_STATE_CHANGED | ステータス変更(予約済み) |
| RKADK_PLAYER_EVENT_PREPARED | 準備完了 |
| RKADK_PLAYER_EVENT_PLAY | プレイを開始 |
| RKADK_PLAYER_EVENT_PAUSED | ポーズ再生(保存) |
| RKADK_PLAYER_EVENT_STOPPED | プレイを中止する |
| RKADK_PLAYER_EVENT_EOF | 再生終了 |
| RKADK_PLAYER_EVENT_SOF | 予約済み |
| RKADK_PLAYER_EVENT_SEEK_END | 参照が完了しました(保存) |

**関連データの種類とインターフェイス**

RKADK_PLAYER_EVENT_FN

#### 7.3.2 RKADK_PLAYER_EVENT_FN {#732-rkadk_player_event_fn}

**記述**

再生イベントコールバック関数ポインターを定義します。

**定義**

```text
typedef RKADK_VOID (*RKADK_PLAYER_EVENT_FN)(RKADK_MW_PTR pPlayer, RKADK_PLAYER_EVENT_E
enEvent, RKADK_VOID *pData);
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| pPlayer | プレイヤーポインタ |
| enEvent | イベントタイプ |
| pData | イベント関連のパラメーター |

**関連データの種類とインターフェイス**

RKADK_PLAYER_EVENT_E RKADK_PLAYER_CFG_S

#### 7.3.3 RKADK_PLAYER_CFG_S {#733-rkadk_player_cfg_s}

**記述**

プレーヤー属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_BOOL bEnableVideo;
  RKADK_BOOL bEnableAudio;
  RKADK_BOOL bEnableThirdDemuxer;
  RKADK_PLAYER_FRAME_INFO_S stFrmInfo;
  RKADK_PLAYER_RTSP_CFG_S stRtspCfg;
  RKADK_PLAYER_VDEC_CFG_S stVdecCfg;
  RKADK_PLAYER_SNAPSHOT_CFG_S stSnapshotCfg;
  RKADK_BOOL bEnableBlackBackground;
  RKADK_PLAYER_EVENT_FN pfnPlayerCallback;
} RKADK_PLAYER_CFG_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| bEnableVideo | ビデオ再生を有効にする |
| bEnableAudio | オーディオ再生を有効にする |
| bEnableThirdDemuxer | サードパーティのデクサライブラリを有効にする |
| pfnPlayerCallback | プレーヤーイベントコールバック機能ポインター |
| stFrmInfo | 画像情報を定義する |
| stRtspCfg | RTSP属性 |
| stVdecCfg | VDEC属性 |
| stSnapshotCfg | Screenshot属性 |
| bEnableBlackBackground | 再生後に画面が黒色になるかどうか |

**関連データの種類とインターフェイス**

RKADK_PLAYER_EVENT_FN RKADK_PLAYER_FRAME_INFO_S RKADK_PLAYER_RTSP_CFG_S RKADK_PLAYER_VDEC_CFG_S RKADK_PLAYER_SNAPSHOT_CFG_S RKADK_PLAYER_Create

#### 7.3.4 RKADK_VO_FORMAT_E {#734-rkadk_vo_format_e}

**記述**

画像ピクセル形式の列挙型を定義します。

**定義**

```text
typedef enum {
  VO_FORMAT_ARGB8888 = 0,
  VO_FORMAT_ABGR8888,
  VO_FORMAT_RGB888,
  VO_FORMAT_BGR888,
  VO_FORMAT_ARGB1555,
  VO_FORMAT_ABGR1555,
  VO_FORMAT_RGB565,
  VO_FORMAT_RGB444,
  VO_FORMAT_NV12,
  VO_FORMAT_NV21
} RKADK_VO_FORMAT_E;
```

**関連データの種類とインターフェイス**

RKADK_PLAYER_FRAME_INFO_S

#### 7.3.5 RKADK_VO_INTF_TYPE_E {#735-rkadk_vo_intf_type_e}

**記述**

表示インターフェイス列挙型を定義します。

**定義**

```text
typedef enum {
  DISPLAY_TYPE_HDMI = 0,
  DISPLAY_TYPE_EDP,
  DISPLAY_TYPE_VGA,
  DISPLAY_TYPE_DP,
  DISPLAY_TYPE_HDMI_EDP,
  DISPLAY_TYPE_MIPI,
  DISPLAY_TYPE_DEFAULT,
} RKADK_VO_INTF_TYPE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| DISPLAY_TYPE_HDMI | ディスプレイインターフェイスはHDMIです |
| DISPLAY_TYPE_EDP | ディスプレイインターフェイスは EDP です |
| DISPLAY_TYPE_VGA | ディスプレイインターフェイスはVGAです |
| DISPLAY_TYPE_MIPI | 表示インターフェイスは MIPI です |
| DISPLAY_TYPE_DP | 表示インターフェイスはDPです |
| DISPLAY_TYPE_HDMI_EDP | ディスプレイインターフェースはHDMI\|EDP |
| DISPLAY_TYPE_DEFAULT | 内部検出、表示インターフェイスは実際の接続されたハードウェアです |

**関連データの種類とインターフェイス**

RKADK_PLAYER_FRAME_INFO_S

#### 7.3.6 RKADK_VO_SPLICE_MODE_E {#736-rkadk_vo_splice_mode_e}

**記述**

レイヤースプライシングメソッドの列挙型を定義します。

**定義**

```text
typedef enum {
  SPLICE_MODE_RGA = 0,
  SPLICE_MODE_GPU,
  SPLICE_MODE_BYPASS
} RKADK_VO_INTF_TYPE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| SPLICE_MODE_RGA | RGAスプライシング |
| SPLICE_MODE_GPU | GPUスプライシング |
| SPLICE_MODE_BYPASS | BYPASS、スプライシングなし |

**関連データの種類とインターフェイス**

RKADK_PLAYER_FRAME_INFO_S

#### 7.3.7 RKADK_PLAYER_FRAME_INFO_S {#737-rkadk_player_frame_info_s}

**記述**

画像情報構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32FrmInfoX;
  RKADK_U32 u32FrmInfoY;
  RKADK_U32 u32DispWidth;
  RKADK_U32 u32DispHeight;
  RKADK_U32 u32ImgWidth;
  RKADK_U32 u32ImgHeight;
  RKADK_U32 u32VoLay;
  RKADK_U32 u32VoDev;
  RKADK_U32 u32VoChn;
  RKADK_U32 u32BorderColor;
  RKADK_U32 u32BorderTopWidth;
  RKADK_U32 u32BorderBottomWidth;
  RKADK_U32 u32BorderLeftWidth;
  RKADK_U32 u32BorderRightWidth;
  RKADK_BOOL bMirror;
  RKADK_BOOL bFlip;
  RKADK_U32 u32Rotation; //0: 0, 1: 90, 2: 180, 3: 270
  RKADK_VO_FORMAT_E u32VoFormat;
  RKADK_VO_INTF_TYPE_E u32EnIntfType;
  RKADK_VO_INTF_SYNC_E enIntfSync;
  RKADK_VO_SYNC_INFO_S stSyncInfo;
  RKADK_VO_SPLICE_MODE_E enVoSpliceMode;
} RKADK_PLAYER_FRAMEINFO_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32FrmInfoXの特長 | レイヤー表示エリアのx座標 |
| u32FrmInfoYの特長 | レイヤー表示領域のy座標 |
| u32DispWidthの特長 | 層表示エリアの幅 |
| u32DispHeight(DispHeight)の特長 | 層表示エリアの高さ |
| u32ImgWidthの特長 | 層のイメージの幅 |
| u32ImgHeight(イム) | 層のイメージの高さ |
| u32VoLayの特長 | ビデオ出力ビデオ層数 |
| u32VoDevの特長 | 出力装置数の表示 |
| u32VoChnの | ビデオ出力チャンネル番号、値範囲: [0, VO_MAX_CHN_NUM(128)] |
| u32BorderColorの特長 | ビデオ出力チャンネルの境界属性:色(保存) |
| u32BorderTopWidthの特長 | ビデオ出力チャンネルの境界属性: 一番上の境界幅 (保存) |
| u32BorderBottomWidth(ボーダー・ボトム・ウィドス) | ビデオ出力チャンネルの境界属性: ボトム境界幅 (保存) |
| u32BorderLeftWidth(ボーダー) | ビデオ出力チャンネルの境界属性: 左境界幅 (保存) |
| u32BorderRightWidth(ボーダーライト) | ビデオ出力チャンネルの境界属性: 右側の境界幅 (保存) |
| bMirror | ミラーを有効にする |
| bFlip | フリップを有効にする |
| u32Rotationの特長 | 回転値: [0: 0, 1: 90, 2: 180, 3: 270] |
| u32VoFormat の使い方 | 画像ピクセルのフォーマットを定義する |
| u32EnIntfType の特長 | ディスプレイインターフェイスタイプ |
| enIntfSync | スクリーン・インターフェイスの同期モード |
| stSyncInfo | スクリーン属性構造 |
| enVoSpliceMode | 層のスプライス モード |

**通知**

詳細なビデオ出力関連属性については、RockitドキュメントRockchip_Developer_Guide_MPI.pdfのVO章を参照してください。

**関連データの種類とインターフェイス**

RKADK_VO_FORMAT_E RKADK_VO_INTF_TYPE_E RKADK_VO_SPLICE_MODE_E

RKADK_PLAYER_Create

#### 7.3.8 RKADK_PLAYER_STATE_E {#738-rkadk_player_state_e}

**記述**

再生状態の列挙型を定義します。

**定義**

```text
typedef enum {
  RKADK_PLAYER_STATE_IDLE = 0, /* The player state before init */
  RKADK_PLAYER_STATE_INIT,     /* The player is in the initial state. It changes
                                  to the initial state after being SetDataSource */
  RKADK_PLAYER_STATE_PREPARED, /* The player is in the prepared state */
  RKADK_PLAYER_STATE_PLAY,     /* The player is in the playing state */
  RKADK_PLAYER_STATE_TPLAY,    /* The player is in the trick playing state, Reserved */
  RKADK_PLAYER_STATE_PAUSE,    /* The player is in the pause state */
  RKADK_PLAYER_STATE_ERR,      /* The player is in the err state */
  RKADK_PLAYER_STATE_BUTT
} RKADK_PLAYER_STATE_E;
```

**関連データの種類とインターフェイス**

RKADK_PLAYER_GetPlayStatus

#### 7.3.9 RKADK_PLAYER_SNAPSHOT_S {#739-rkadk_player_snapshot_s}

**記述**

スクリーンショットのデータ構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32Width;
  RKADK_U32 u32Height;
  RKADK_U32 u32DataLen;
  RKADK_U8 *pu8DataBuf;
} RKADK_PLAYER_SNAPSHOT_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32Widthの特長 | スクリーンショットの幅 |
| u32Heightの特長 | スクリーンショットの高さ |
| u32DataLen(データレン) | スクリーンショットのデータの長さ |
| pu8DataBufの使い方 | スクリーンショットのデータポインター |

**関連データの種類とインターフェイス**

RKADK_PPLAYER_SNAPSHOT_RECV_FN

#### 7.3.10 RKADK_PPLAYER_SNAPSHOT_RECV_FN {#7310-rkadk_pplayer_snapshot_recv_fn}

**記述**

スクリーンショットデータのコールバック関数ポインタを定義します。

**定義**

```text
typedef void (*RKADK_PPLAYER_SNAPSHOT_RECV_FN)(RKADK_PLAYER_SNAPSHOT_S *pstData);
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| pstData | スクリーンショットのデータポインター |

**関連データの種類とインターフェイス**

RKADK_PLAYER_SNAPSHOT_S RKADK_PLAYER_SNAPSHOT_CFG_S

#### 7.3.11 RKADK_PLAYER_SNAPSHOT_CFG_S {#7311-rkadk_player_snapshot_cfg_s}

**記述**

スクリーンショット属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32VencChn;
  RKADK_U32 u32MaxWidth;    //Support snapshot max width, default 4096
  RKADK_U32 u32MaxHeight;   //Support snapshot max height, default 4096
  RKADK_PPLAYER_SNAPSHOT_RECV_FN pfnDataCallback;
} RKADK_PLAYER_SNAPSHOT_CFG_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32VencChn(スレンダー) | JPEGエンコーディングチャンネル |
| u32MaxWidthの特長 | スクリーンショットの最大幅、デフォルト4096 |
| u32MaxHeightの特長 | スクリーンショットの最大高さ、デフォルト4096 |
| pfnDataCallback | スクリーンショットデータコールバックポインタ |

**関連データの種類とインターフェイス**

RKADK_PPLAYER_SNAPSHOT_RECV_FN RKADK_PLAYER_CFG_S

#### 7.3.12 RKADK_PLAYER_VDEC_CFG_S {#7312-rkadk_player_vdec_cfg_s}

**記述**

VDEC属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32FrameBufCnt; //frame buffer cnt(output), default: 3
  RKADK_U32 u32StreamBufCnt; //stream buffer cnt(input), default: 3
} RKADK_PLAYER_VDEC_CFG_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32FrameBufCntの特長 | 出力バッファの数、デフォルトでは3です |
| u32StreamBufCntの特長 | 入力バッファの数、デフォルトでは3です |

**関連データの種類とインターフェイス**

RKADK_PLAYER_CFG_S

#### 7.3.13 RKADK_PLAYER_RTSP_CFG_S {#7313-rkadk_player_rtsp_cfg_s}

**記述**

RTSP属性構造を定義します。

**定義**

```text
typedef struct {
  const char *transport; //udp or tcp, default: udp
  RKADK_U32 u32IoTimeout; //timeout (in microseconds) of socket I/O operations
} RKADK_PLAYER_RTSP_CFG_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| 輸送輸送 | トランスポートプロトコルは、デフォルトでUDPです。 |
| u32ITimeout の使い方 | ソケット I/O 操作のタイムアウトの長さ、単位は ms です、それはデフォルトでタイムアウトではないです |

**関連データの種類とインターフェイス**

RKADK_PLAYER_CFG_S

#### 7.3.14 RKADK_PLAYER_PACKET {#7314-rkadk_player_packet}

**記述**

データのパケット構造を定義し、サードパーティのデクサライブラリの使用を有効にします。

**定義**

```text
typedef struct {
  bool bEofFlag;
  RKADK_S8 *s8PacketData;
  RKADK_S32 s32PacketSize;
  RKADK_U32 u32Seq;
  RKADK_S64 s64Pts;

  //if bypass, must set pFreeCB;
  bool bBypass;
  RKADK_MPI_MB_FREE_CB pFreeCB;
} RKADK_PLAYER_PACKET;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| bEofFlag | データの最後のフレームであるかどうか |
| s8PacketDataの特長 | データポインター |
| s32PacketSizeの特長 | データ長 |
| u32Seqの特長 | シリアル番号 |
| s64Ptsの特長 | タイムスタンプ |
| bBypass | データ伝送方式: パススルー、偽:二次コピー |
| pFreeCB | s8PacketData は、関数ポインタを解放します。bBypass が真の場合に設定する必要があります。 |

**関連データの種類とインターフェイス**

RKADK_PLAYER_SendAudioPacket RKADK_PLAYER_SendVideoPacket

#### 7.3.15 RKADK_PLAYER_DATA_PARAM_S {#7315-rkadk_player_data_param_s}

**記述**

オーディオとビデオのパラメーター構造を定義し、サードパーティのデクサライブラリを有効にすると使用できます。

**定義**

```text
typedef struct {
  const RKADK_CHAR *pFilePath;
  RKADK_BOOL bIsRtsp;
  RKADK_BOOL bVideoExist;
  RKADK_BOOL bAudioExist;

  //video param
  RKADK_CODEC_TYPE_E enVCodecType;
  RKADK_U32 u32Width;
  RKADK_U32 u32Height;
  RKADK_FORMAT_E enPixFmt; //output pixel format
  RKADK_U32 u32FrameRate;

  //audio param
  RKADK_CODEC_TYPE_E enACodecType;
  RKADK_S32 u32BitWidth;
  RKADK_S32 u32SampleRate;
  RKADK_S32 u32Channel;
} RKADK_PLAYER_DATA_PARAM_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| pFilePath | 再生するファイルのパス |
| bIsRtsp | RTSPネットワークストリームであるかどうか |
| bVideoExist | 再生するファイルにはビデオストリームがあるかどうか |
| bAudioExist | 再生するファイルにはオーディオストリームがあるかどうか |
| enVCodecType | ビデオストリームデコードフォーマット |
| u32Widthの特長 | ビデオストリーム幅 |
| u32Heightの特長 | ビデオストリーム高 |
| u32FrameRateの特長 | ビデオストリームフレームレート |
| enACodecType | オーディオストリームデコードフォーマット |
| u32BitWidthの特長 | 可聴周波ストリームビット幅 |
| u32SampleRate(サンプル) | 可聴周波ストリームのサンプル率 |
| u32チャンネル | オーディオストリームチャンネル数 |

**関連データの種類とインターフェイス**

RKADK_PLAYER_SetDataParam

## 8. . ライブストリーミング {#8-live-streaming}

### 8.1 概要 {#81-overview}

標準のRTSPライブストリーミングの基本サービスを提供します。RTMPライブストリーミングサービスを提供します。 RTSP と RTMP は同時に起動しません。

### 8.2 API リファレンス {#82-api-reference}

#### 8.2.1 RTSPの特長 {#821-rtsp}

##### 8.2.1.1 RKADK_RTSP_Init {#8211-rkadk_rtsp_init}

**記述**

RTSPモジュールを初期化します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RTSP_Init(RKADK_U32 u32CamId, RKADK_U32 port, const char *path, RKADK_MW_PTR *ppHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| ポート | 港番号 | 入力 |
| パス | RTSPアドレス | 入力 |
| ppHandle | RTSP のハンドルを作成 | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダファイル: rkadk_rtsp.h

ライブラリファイル: librkadk.so

**通知**

RKADK_RTSP_Init の後に RKADK_RTSP_Start を呼び出すと RTSP ライブストリーミングが開始されます。

**例**

rkadk_rtsp_test

**その他**

RKADK_RTSP_DeInit

##### 8.2.1.2 RKADK_RTSP_DeInit {#8212-rkadk_rtsp_deinit}

**記述**

RTSP モジュールをデニシャライズします。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RTSP_DeInit(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | RTSP のハンドルを作成 | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_rtsp.h ライブラリファイル: librkadk.so

**例**

rkadk_rtsp_test

**その他**

RKADK_RTSP_Init

##### 8.2.1.3 RKADK_RTSP_Start {#8213-rkadk_rtsp_start}

**記述**

RTSPライブストリーミングを開始します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RTSP_Start(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | RTSP のハンドルを作成 | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_rtsp.h ライブラリファイル: librkadk.so

**通知**

RKADK_RTSP_Initの後にこのインターフェイスを呼び出します。

**例**

rkadk_rtsp_test

**その他**

RKADK_RTSP_Stop

##### 8.2.1.4 RKADK_RTSP_Stop {#8214-rkadk_rtsp_stop}

**記述**

RTSPライブストリーミングを停止します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RTSP_Stop(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | RTSP のハンドルを作成 | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_rtsp.h ライブラリファイル: librkadk.so

**例**

rkadk_rtsp_test

**その他**

RKADK_RTSP_Start

##### 8.2.1.5 RKADK_RTSP_VideoReset {#8215-rkadk_rtsp_videoreset}

**記述**

RTSP ライブストリーミングを再構成します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RTSP_VideoReset(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | RTSP のハンドルを作成 | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダファイル: rkadk_rtsp.h

ライブラリファイル: librkadk.so

**通知**

RKADK_RTSP_VideoResetインターフェイスはRKADK_RTSP_Initの後でだけ使用することができます。 解像度、フレームレート、ビットレート、エンコーディングタイプ、または録音タイプを切り替えるときは、RKADK_PARAM_SetCamParam API を使用して、ini ファイルのライブモジュールのパラメータをリセットします。 RV1126/RV1109およびRK3576は決断および符号化のタイプの動的転換を支えません。 RKADK_RTSP_DeInit を最初に必要とし、新しい解像度やエンコーディングタイプを設定し、最終的には RKADK_RTSP_Init を再び設定します。 ライブと他のモジュールがVIチャンネルを共有している場合、両方のライブとマルチプレックスモジュールの解像度は、VVIとVENCの解像度の不一致を避けるために同時に切り替える必要があります。

#### 8.2.2 RTMP(RTMP) {#822-rtmp}

##### 8.2.2.1 RKADK_RTMP_Init {#8221-rkadk_rtmp_init}

**記述**

RTMPモジュールの初期化

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RTMP_Init(RKADK_U32 u32CamId, const char *path, RKADK_MW_PTR *ppHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| パス | RTMPアドレス | 入力 |
| ppHandle | RTMP のハンドルを作成しました | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_rtmp.h ライブラリファイル: librkadk.so

**例**

rkadk_rtmp_test

**その他**

RKADK_RTMP_DeInit

##### 8.2.2.2 RKADK_RTMP_DeInit {#8222-rkadk_rtmp_deinit}

**記述**

RTMP モジュールの決定

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RTMP_DeInit(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | RTMP のハンドルを作成しました | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_rtmp.h ライブラリファイル: librkadk.so

**例**

rkadk_rtmp_test

**その他**

RKADK_RTMP_Init

##### 8.2.2.3 RKADK_RTSP_VideoReset {#8223-rkadk_rtsp_videoreset}

**記述**

RTSP ライブストリーミングを再構成します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_RTSP_VideoReset(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | RTSP のハンドルを作成 | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_rtsp.h ライブラリファイル: librkadk.so

**通知**

RKADK_RTMP_VideoResetインターフェイスはRKADK_RTMP_Initの後でだけ使用することができます。 解像度、フレームレート、ビットレート、エンコーディングタイプ、または録音タイプを切り替えるときは、RKADK_PARAM_SetCamParam API を使用して、ini ファイルのライブモジュールのパラメータをリセットします。 RV1126/RV1109およびRK3576は決断および符号化のタイプの動的転換を支えません。 RKADK_RTMP_DeInit を最初に必要とし、新しい解像度やエンコーディングタイプを設定し、最終的には RKADK_RTMP_Init を再び設定します。 ライブと他のモジュールがVIチャンネルを共有している場合、両方のライブとマルチプレックスモジュールの解像度は、VVIとVENCの解像度の不一致を避けるために同時に切り替える必要があります。

## 9. . ストレージ {#9-storage}

### 9.1 概要 {#91-overview}

ファイル検出、ストレージ、取得、管理 デバイス容量とステータスクエリ ファイルの形式を自動的に削除するなど、基本的なストレージ機能を提供します。

### 9.2 API リファレンス {#92-api-reference}

#### 9.2.1 RKADK_STORAGE_Init {#921-rkadk_storage_init}

**記述**

ストレージモジュールの初期化。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STORAGE_Init(RKADK_MW_PTR *ppHandle, RKADK_STR_DEV_ATTR *pstDevAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ppHandle | 作成されたストレージモジュールのハンドル | 出力 |
| pstDevAttr | マウントデバイス属性ポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_storage.h ライブラリファイル: librkadk.so

**通知**

繰り返し初期化はサポートされていません。 NULL で RKADK_STR_DEV_ATTR パスがない場合、デフォルト属性が使用されます。 デフォルト属性は、video_frontとvideo_backという2つのフォルダで、ファイル名、自動削除しきい値500〜1000Mによってソートされ、使用しないファイルの数を50%の割合で制限します。

**例**

rkadk_storage_test

**その他**

RKADK_STORAGE_Deinit

#### 9.2.2 RKADK_STORAGE_Deinit {#922-rkadk_storage_deinit}

**記述**

ストレージモジュールの決定。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STORAGE_Deinit(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | 貯蔵モジュールのハンドルのポインター | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_storage.h ライブラリファイル: librkadk.so

**通知**

繰り返しの決定はサポートされていません。

**例**

rkadk_storage_test

**その他**

RKADK_STORAGE_Init

#### 9.2.3 RKADK_STORAGE_GetDevAttr {#923-rkadk_storage_getdevattr}

**記述**

マウントされたデバイス属性を取得します。

**Syntax**(シンタックス)**

```c
RKADK_STR_DEV_ATTR RKADK_STORAGE_GetDevAttr(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | 貯蔵モジュールのハンドルのポインター | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| RKADK_STR_DEV_ATTR | マウントデバイス属性構造 |

**お問い合わせ**

ヘッダーファイル: rkadk_storage.h ライブラリファイル: librkadk.so

**通知**

RKADK_STORAGE_GetDevAttr インターフェイスは、ストレージモジュールが初期化した後にのみ使用できます。

**例**

なし

**その他**

なし

#### 9.2.4 RKADK_STORAGE_GetMountStatus {#924-rkadk_storage_getmountstatus}

**記述**

デバイスの取り付け状況を取得します。

**Syntax**(シンタックス)**

```c
RKADK_MOUNT_STATUS RKADK_STORAGE_GetMountStatus(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | 貯蔵モジュールのハンドルのポインター | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| RKADK_MOUNT_STATUS | マウント状態列挙型 |

**お問い合わせ**

ヘッダファイル: rkadk_storage.h

ライブラリファイル: librkadk.so

**例**

rkadk_storage_test

**その他**

なし

#### 9.2.5 RKADK_STORAGE_GetCapacity {#925-rkadk_storage_getcapacity}

**記述**

デバイス容量を取得します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STORAGE_GetCapacity(RKADK_MW_PTR *ppHandle, RKADK_S32 *totalSize, RKADK_S32 *freeSize);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ppHandle | 作成されたストレージモジュールのハンドル | 入力/出力 |
| totalSize | 総装置容量のポインター | 出力 |
| freeSize | 装置残容量のポインター | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_storage.h ライブラリファイル: librkadk.so

**例**

rkadk_storage_test

**その他**

なし

#### 9.2.6 RKADK_STORAGE_GetFileList {#926-rkadk_storage_getfilelist}

**記述**

ファイルの一覧を取得します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STORAGE_GetFileList(RKADK_FILE_LIST *list, RKADK_MW_PTR pHandle, RKADK_SORT_TYPE sort);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| リスト | ファイルリスト構造ポインタ | 入力/出力 |
| ハンドル | 貯蔵モジュールのハンドルのポインター | 入力 |
| ソート | ソートタイプ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_storage.h ライブラリファイル: librkadk.so

**通知**

RKADK_STORAGE_FreeFileList と一緒に使用する必要があります。

**例**

rkadk_storage_test

**その他**

RKADK_STORAGE_FreeFileList

#### 9.2.7 RKADK_STORAGE_FreeFileList {#927-rkadk_storage_freefilelist}

**記述**

リリースファイルリスト。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STORAGE_FreeFileList(RKADK_FILE_LIST *list);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| リスト | ファイル名 構造ポインタ | 入力/出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_storage.h ライブラリファイル: librkadk.so

**通知**

RKADK_STORAGE_GetFileList と一緒に使用する必要があります。

**例**

rkadk_storage_test

**その他**

RKADK_STORAGE_GetFileList

#### 9.2.8 RKADK_STORAGE_GetFileNum {#928-rkadk_storage_getfilenum}

**記述**

ファイルの数を取得する

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STORAGE_GetFileNum(RKADK_CHAR *fileListPath, RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| fileListPath | ファイルリストパスポインタ | 入力 |
| ハンドル | 貯蔵モジュールのハンドルのポインター | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 非負傷 | ファイルの数 |
| -1 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_storage.h ライブラリファイル: librkadk.so

**例**

なし

**その他**

なし

#### 9.2.9 RKADK_STORAGE_GetDevPath {#929-rkadk_storage_getdevpath}

**記述**

マウントされたデバイスのパスを取得します。

**Syntax**(シンタックス)**

```c
RKADK_CHAR *RKADK_STORAGE_GetDevPath(RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | 貯蔵モジュールのハンドルのポインター | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| RKADK_CHAR * | マウントデバイスパスポインター |

**お問い合わせ**

ヘッダーファイル: rkadk_storage.h ライブラリファイル: librkadk.so

**通知**

RKADK_STORAGE_GetDevPath インターフェイスは、ストレージモジュールが初期化した後にのみ使用できます。

**例**

rkadk_storage_test

**その他**

なし

#### 9.2.10 RKADK_STORAGE_Format {#9210-rkadk_storage_format}

**記述**

デバイスフォーマット。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_STORAGE_Format(RKADK_MW_PTR pHandle, RKADK_CHAR *cFormat);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| ハンドル | 貯蔵モジュールのハンドルのポインター | 入力 |
| cFormat | ファイルシステムタイプ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_storage.h ライブラリファイル: librkadk.so

**例**

なし

**その他**

なし

### 9.3 データの種類 {#93-type-of-data}

ストレージモジュールは、主に次のデータタイプを提供します: RKADK_MOUNT_STATUS: マウントステータス列挙型 RKADK_SORT_TYPE: ソートタイプ列挙 RKADK_SORT_CONDITION: ソート条件列挙型

RKADK_STR_FOLDER_ATTR: フォルダ属性構造 RKADK_STR_DEV_ATTR: デバイス属性構造 RKADK_FILE_INFO: ファイル情報構造 RKADK_FILE_LIST: ファイルリスト構造 RKADK_FILE_LIST_ARRAY: ファイルリストグループ構造

#### 9.3.1 RKADK_MOUNT_STATUS {#931-rkadk_mount_status}

**記述**

マウントステータス列挙型を定義します。

**定義**

```text
typedef enum {
  DISK_UNMOUNTED = 0,
  DISK_NOT_FORMATTED,
  DISK_FORMAT_ERR,
  DISK_SCANNING,
  DISK_MOUNTED,
  DISK_MOUNT_BUTT,
} RKADK_MOUNT_STATUS;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| DISK_UNMOUNTED | ディスクがマウントされていない |
| DISK_NOT_FORMATTED | ディスクはフォーマットされていない |
| DISK_FORMAT_ERR | ディスクフォーマットエラー |
| DISK_SCANNING | ディスクがスキャンされる |
| DISK_MOUNTED | ディスクがマウントされています |

**関連データの種類とインターフェイス**

RKADK_STORAGE_GetMountStatus

#### 9.3.2 RKADK_SORT_TYPE {#932-rkadk_sort_type}

**記述**

ソート型列を定義します。

**定義**

```text
typedef enum {
  LIST_ASCENDING = 0,
  LIST_DESCENDING,
  LIST_BUTT,
} RKADK_SORT_TYPE;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| LIST_ASCENDING | 昇順順にリストをソートする |
| LIST_DESCENDING | 降順にリストをソートする |

**関連データの種類とインターフェイス**

RKADK_STORAGE_GetFileList

#### 9.3.3 RKADK_SORT_CONDITION {#933-rkadk_sort_condition}

**記述**

ソート条件列挙型を定義します。

**定義**

```text
typedef enum {
  SORT_MODIFY_TIME = 0,
  SORT_FILE_NAME,
  SORT_BUTT,
} RKADK_SORT_CONDITION;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| SORT_MODIFY_TIME | リストはファイル変更時間によってソートされます |
| SORT_FILE_NAME | ファイル名でソートされたリスト |

**関連データの種類とインターフェイス**

RKADK_STR_FOLDER_ATTR

#### 9.3.4 RKADK_STR_FOLDER_ATTR {#934-rkadk_str_folder_attr}

**記述**

フォルダ属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_CHAR cFolderPath[RKADK_MAX_FILE_PATH_LEN];
  RKADK_SORT_CONDITION s32SortCond;
  RKADK_BOOL bNumLimit;
  RKADK_S32 s32Limit;
} RKADK_STR_FOLDER_ATTR;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| cFolderPath | フォルダパス |
| s32SortCondの特長 | ソート条件 |
| bNumLimit | オプション: ファイルの数に基づいて上限を設定しても |
| s32リミット | 最大フォルダ容量(ratio/number) |

**関連データの種類とインターフェイス**

RKADK_SORT_CONDITION RKADK_STR_DEV_ATTR

#### 9.3.5 RKADK_STR_DEV_ATTR {#935-rkadk_str_dev_attr}

**記述**

デバイス属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_CHAR cDevPath[RKADK_MAX_FILE_PATH_LEN];
  RKADK_CHAR cMountPath[RKADK_MAX_FILE_PATH_LEN];
  RKADK_S32 s32FreeSizeDelMin;
  RKADK_S32 s32FreeSizeDelMax;
  RKADK_S32 s32AutoDel;
  RKADK_S32 s32FolderNum;
  RKADK_CHAR cFormatId[RKADK_MAX_FORMAT_ID_LEN];
  RKADK_CHAR cVolume[RKADK_MAX_VOLUME_LEN];
  RKADK_S32 s32CheckFormatId;
  RKADK_STR_FOLDER_ATTR *pstFolderAttr;
} RKADK_STR_DEV_ATTR;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| cDevPath | デバイス名(デバイスパス) |
| cMountPath | デバイスマウントパス |
| s32FreeSizeDelMinの特長 | 自動的に閾値の低い限界を削除 |
| s32FreeSizeDelMaxの特長 | 自動的に閾値の上限を削除します |
| s32AutoDelの特長 | 自動削除オプション |
| s32FolderNum(フラッフル) | フォルダ数 |
| cFormatId | フォーマット ID |
| cVolume | ボリュームラベル |
| s32CheckFormatIdの特長 | フォーマット ID が一致するかどうかをチェックする |
| pstFolderAttr | フォルダ属性構造ポインタ |

**関連データの種類とインターフェイス**

RKADK_STR_FOLDER_ATTR RKADK_STORAGE_Init RKADK_STORAGE_GetDevAttr

#### 9.3.6 RKADK_FILE_INFO {#936-rkadk_file_info}

**記述**

ファイルの情報構造を定義します。

**定義**

```text
typedef struct {
  RKADK_CHAR filename[RKADK_MAX_FILE_PATH_LEN];
  off_t stSize;
  time_t stTime;
  void *thumb;
} RKADK_FILE_INFO;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| ファイル名 | ファイル名 |
| stSize | ファイル サイズ |
| stTime | ファイル修正時間 |
| ツルツ | サムネイルポインター |

**関連データの種類とインターフェイス**

RKADK_FILE_LIST

#### 9.3.7 RKADK_FILE_LIST {#937-rkadk_file_list}

**記述**

ファイルリスト構造を定義します。

**定義**

```text
typedef struct {
  RKADK_CHAR path[RKADK_MAX_FILE_PATH_LEN];
  RKADK_S32 s32FileNum;
  RKADK_FILE_INFO *file;
} RKADK_FILE_LIST;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| パス | ファイルリスト(フォルダ)パス |
| s32FileNum(ファイル) | ファイルの数 |
| コンテンツ | ファイル情報構造ポインター |

**関連データの種類とインターフェイス**

RKADK_FILE_INFO RKADK_FILE_LIST_ARRAY

#### 9.3.8 RKADK_FILE_LIST_ARRAY {#938-rkadk_file_list_array}

**記述**

ファイルの一覧グループ構造を定義します。

**定義**

```text
typedef struct {
  RKADK_S32 s32ListNum;
  RKADK_FILE_LIST *list;
} RKADK_FILE_LIST_ARRAY;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| s32ListNum(スピープル) | ファイルの一覧(フォルダ) |
| リスト | ファイルリスト構造ポインタ |

**関連データの種類とインターフェイス**

RKADK_FILE_LIST

## 日 時 ディスプレイ {#10-display}

### 10.1 概要 {#101-overview}

ローカルプレビュー機能を提供します。 2つのストリームのための水平および縦のスプライシングの表示機能を提供します。 複数のカメラストリーム画像内写真表示機能を提供し、メイン画面と画像内映像領域間の表示コンテンツの切り替えをサポートします。 ローカルプレビューとサードパーティH264 / H265ストリーム画像画像画像表示機能を提供し、メイン画面と画像内映像領域間の表示コンテンツの切り替えをサポートします。 映像内映像(PIP)の2チャンネルまで対応可能。

### 10.2 API リファレンス {#102-api-reference}

#### 10.2.1 RKADK_DISP_Init {#1021-rkadk_disp_init}

**記述**

ローカルプレビューモジュールを初期化します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_DISP_Init(RKADK_U32 u32CamId);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_disp.h ライブラリファイル: librkadk.so

**例**

rkadk_disp_test

**その他**

RKADK_DISP_DeInit

#### 10.2.2 RKADK_DISP_DeInit {#1022-rkadk_disp_deinit}

**記述**

ローカルプレビューモジュールを初期化します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_DISP_DeInit(RKADK_U32 u32CamId);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダファイル: rkadk_disp.h

ライブラリファイル: librkadk.so

**例**

rkadk_disp_test

**その他**

RKADK_DISP_Init

#### 10.2.3 RKADK_DISP_SetAttr {#1023-rkadk_disp_setattr}

**記述**

プレビュープロパティを設定します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_DISP_SetAttr(RKADK_U32 u32CamId, RKADK_DISP_ATTR_S *pstAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| pstAttr | プレビュー属性 | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_disp.h ライブラリファイル: librkadk.so

#### 10.2.4 RKADK_DISP_InitEx {#1024-rkadk_disp_initex}

**記述**

ローカルプレビューとサブストリームを初期化します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_DISP_InitEx(RKADK_DISP_CFG_S *pstAttr, RKADK_MW_PTR *ppHandle) ;
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstAttr | プレビューとサブストリームの構成パラメータへのポインタ | 入力 |
| ppHandle | 作成したプレビュータスクへのポインタ | 出力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**注意**

サブストリーム型がRKADK_STREAM_TYPE_DISPの場合、初期化パラメータはiniから読み込まれます。

**お問い合わせ**

ヘッダーファイル: rkadk_disp.h ライブラリファイル: librkadk.so

**例**

rkadk_disp_test

**関連トピック**

RKADK_DISP_DeInitEx

#### 10.2.5 RKADK_DISP_DeInitEx {#1025-rkadk_disp_deinitex}

**記述**

ローカルプレビューとサブストリームをデニシャル化します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_DISP_DeInitEx(RKADK_MW_PTR pHandle) ;
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pHandle | タスクポインタをプレビュー | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_disp.h ライブラリファイル: librkadk.so

**例**

rkadk_disp_test

**関連トピック**

RKADK_DISP_InitEx

#### 10.2.6 RKADK_DISP_SetAttrEx {#1026-rkadk_disp_setattrex}

**記述**

プレビューとサブストリームの属性を設定します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_DISP_SetAttrEx(RKADK_DISP_ATTR_S *pstAttr, RKADK_MW_PTR pHandle);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstAttr | プレビューとサブストリームの属性 | 入力 |
| pHandle | プレビュータスクへのポインタ | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_disp.h ライブラリファイル: librkadk.so

#### 10.2.7 RKADK_DISP_SendVideoStream {#1027-rkadk_disp_sendvideostream}

**記述**

サブストリーム表示を有効にすると、このインターフェイスはサブストリームデータをVDECに送信するために使われます。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_DISP_SendVideoStream(RKADK_MW_PTR pHandle, RKADK_U32 u32VdecChn, RKADK_DISP_DATA_S *pstData);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pHandle | タスクポインタをプレビュー | 入力 |
| u32VdecChnの特長 | VDEC チャネル | 入力 |
| pstData | サブストリームデータへのポインタ | 入力 |

**戻り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_disp.h ライブラリファイル: librkadk.so

### 10.3 データの種類 {#103-type-of-data}

ディスプレイモジュールは、主に次のデータタイプを提供しています。 RKADK_DISP_SUB_STREAM_NUM : サブストリーム数 RKADK_DISP_CFG_S : プレビューとサブストリームストリームのパラメータの設定構造 RKADK_DISP_STREAM_CFG_S : サブストリームストリームのパラメータの設定構造 RKADK_DISP_VDEC_CFG_S : サブストリームのVDECパラメータの構成構造 RKADK_DISP_VO_CFG_S : サブストリームの VO パラメータの構成構造 RKADK_DISP_ATTR_S : プレビューとサブストリームのための属性構造 RKADK_DISP_STREAM_ATTR_S : サブストリームの属性構造 RKADK_DISP_VDEC_ATTR_S : サブストリームのVDECパラメータの属性構造

RKADK_DISP_DATA_S: サブストリームのデータ構造

#### 10.3.1 RKADK_DISP_SUB_STREAM_NUM {#1031-rkadk_disp_sub_stream_num}

**記述**

サブストリームの回数。

**定義**

```text
#define RKADK_DISP_SUB_STREAM_NUM 2
```

#### 10.3.2 RKADK_DISP_CFG_S {#1032-rkadk_disp_cfg_s}

**記述**

プレビューとサブストリームのパラメータの設定のための構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32CamId;
  RKADK_DISP_STREAM_CFG_S stSubStream[RKADK_DISP_SUB_STREAM_NUM];
} RKADK_DISP_CFG_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32CamIdの特長 | カメラID |
| stSubStream | サブストリームのパラメーター |

#### 10.3.3 RKADK_DISP_STREAM_CFG_S {#1033-rkadk_disp_stream_cfg_s}

**記述**

サブストリームのパラメータの設定のための構造を定義します。

**定義**

```text
typedef struct {
  RKADK_BOOL bEnable;                       /* enable subwindow */
  RKADK_S32 s32CamId;                       /* subwindow camera id, set to -1 when
RKADK_STREAM_TYPE_THIRD_STREAM */
  RKADK_STREAM_TYPE_E enStreamType;         /* subwindow stream type */
  RKADK_DISP_VO_CFG_S stVoCfg;              /* VO configuration read from ini when
RKADK_STREAM_TYPE_DISP */
  RKADK_DISP_VDEC_CFG_S stVdecCfg;          /* stream must set stVdecCfg when
RKADK_STREAM_TYPE_THIRD_STREAM */
} RKADK_DISP_STREAM_CFG_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| bEnable | サブストリームを有効にするかどうか |
| s32CamIdの特長 | サブストリームカメラid、サブストリームがサードパーティのストリームであるとき-1に設定 |
| enStreamType | サブストリームの種類 |
| stVoCfg | サブストリーム VO 設定パラメータは、ストリームタイプが RKADK_STREAM_TYPE_DISP の場合、VO パラメータは ini から読み込まれます |
| stVdecCfg | サブストリームVDEC設定パラメータは、ストリームタイプがRKADK_STREAM_TYPE_THIRD_STREAMであるときにVDECパラメータを設定する必要があります |

#### 10.3.4 RKADK_DISP_VDEC_CFG_S {#1034-rkadk_disp_vdec_cfg_s}

**記述**

サブストリームのVDECパラメータの設定のための構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32VdecChn;
  RKADK_U32 u32SrcWidth;
  RKADK_U32 u32SrcHeight;
  RKADK_CODEC_TYPE_E enCodecType;
  RKADK_U32 u32StreamBufCnt;                /* stream(input) buffer count, default: 8 */
  RKADK_U32 u32FrameBufCnt;                 /* frame(output) buffer count, default: 3 */
  RKADK_U32 u32FrameBufSize;                /* if not set, calculated internally */
  VIDEO_MODE_E u32DecodeMode;               /* decoding mode */
  VIDEO_OUTPUT_ORDER_E enOutputOrder;       /* frames output order */
} RKADK_DISP_VDEC_CFG_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32VdecChnの特長 | VDEC チャネル |
| u32SrcWidthの特長 | サブストリームの幅 |
| u32SrcHeight(スラバ) | サブストリームの高さ |
| enCodecType | サブストリームのエンコーディングタイプ(H264/H265) |
| u32StreamBufCntの特長 | VDEC入力バッファの数、デフォルトは8です |
| u32FrameBufCntの特長 | VDEC 出力バッファの数、デフォルトは 3 です |
| u32FrameBufSize u32FrameBufSize の使い方 | VDECバッファのサイズ、0に設定すると、VDEC で内部的に計算される |
| u32DecodeModeの使い方 | ストリームディスパッチの方法 |
| enOutputOrder | 出力順序を、Bフレームと流れ、順序を表示するために置かれるために、分類するために解読するために置かれるために解読して下さい |

#### 10.3.5 RKADK_DISP_VO_CFG_S {#1035-rkadk_disp_vo_cfg_s}

**記述**

サブストリームの VO パラメータの設定のための構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32VoChn;
  RKADK_RECT_S stVoRect;
  RKADK_U32 rotation;     /* Range:[0,3], 0:0, 1:90, 2:180, 3:270 */
} RKADK_DISP_VO_CFG_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32VoChnの | VOチャネル |
| stVoRect | サブストリーム出力表示エリア |
| 回転速度 | サブストリームを回転させる |

#### 10.3.6 RKADK_DISP_ATTR_S {#1036-rkadk_disp_attr_s}

**記述**

プレビューとサブストリーム属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_RECT_S stVpssCropRect;
  RKADK_RECT_S stVoRect;
  RKADK_S32 s32Priority;  /* Overlay priority, higher value, higher priority, -1 is not
change */
  RKADK_DISP_STREAM_ATTR_S stSubStreamAttr[RKADK_DISP_SUB_STREAM_NUM];
} RKADK_DISP_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| stVpssCropRect | 入力表示区域 |
| stVoRect | 出力表示区域 |
| s32の優先順位 | 優先順位、値が大きいほど、優先度が高い、-1 は設定しない(デフォルト優先度を使用する) |
| stSubStreamAttr | サブストリーム属性 |

#### 10.3.7 RKADK_DISP_STREAM_ATTR_S {#1037-rkadk_disp_stream_attr_s}

**記述**

サブストリーム属性の構造を定義します。

**定義**

```text
typedef struct {
  RKADK_RECT_S stVpssCropRect;
  RKADK_RECT_S stVoRect;
  RKADK_S32 s32Priority;  /* Overlay priority, higher value, higher priority, -1 is not
change */
  RKADK_DISP_VDEC_ATTR_S stVdecAttr;
} RKADK_DISP_STREAM_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| stVpssCropRect | ストリームタイプがRKADK_STREAM_TYPE_DISPの場合、サブストリームの入力表示領域は有効です。 |
| stVoRect | サブストリームの出力表示領域 |
| s32の優先順位 | voチャンネルの優先度、値が大きいほど、優先度が高い場合、-1 は設定しない(デフォルト優先度を使用する) |
| stVdecAttr | ストリームタイプがRKADK_STREAM_TYPE_THIRD_STREAMの場合、サブストリームのVDEC属性は有効です。 |

#### 10.3.8 RKADK_DISP_VDEC_ATTR_S {#1038-rkadk_disp_vdec_attr_s}

**記述**

サブストリームの VDEC 属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32SrcWidth;
  RKADK_U32 u32SrcHeight;
  RKADK_CODEC_TYPE_E enCodecType; // RKADK_CODEC_TYPE_BUTT is not change
} RKADK_DISP_VDEC_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32SrcWidthの特長 | サブストリームの幅 |
| u32SrcHeight(スラバ) | サブストリームの高さ |
| enCodecType | サブストリームのエンコーディングタイプ(H264/H265) |

#### 10.3.9 RKADK_DISP_DATA_S {#1039-rkadk_disp_data_s}

**記述**

サブストリームのデータ構造を定義します。

**定義**

```text
typedef struct {
  bool bEofFlag;
  char *data;
  RKADK_U32 u32Len;
  RKADK_U64 u64Pts;
  RKADK_U32 u32Seq;
  bool bBypass;             /* if bypass, must set pFreeCB; */
  RKADK_DISP_MB_FREE_CB pFreeCB;
} RKADK_DISP_DATA_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| bEofFlag | データの最後のフレームであるかどうかを指示します |
| データ | データをポインター |
| u32Lenの | データの長さ |
| u32Seqの特長 | 配列番号 |
| u64Ptsの特長 | タイムスタンプ |
| bBypass | データの転送方法、true:バイパス、false:コピー |
| pFreeCB | データのリリース機能へのポインタは、bBypassが真の場合に設定する必要があります |

## 11.11.11 ログアウト {#11-osd}

### 11.1 概要 {#111-overview}

OSDモジュールは、基本透かし機能を提供します

### 11.2 API リファレンス {#112-api-reference}

#### 11.2.1 RKADK_OSD_Init {#1121-rkadk_osd_init}

**記述**

透かしタスクを初期化します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_OSD_Init(RKADK_U32 u32OsdId, RKADK_OSD_ATTR_S *pstOsdAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32OsdIdの | 透かしID | 入力 |
| pstOsdAttr | ウォーターマークタスク属性ポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_osd.h ライブラリファイル: librkadk.so

**通知**

繰り返し初期化はサポートされていません。

#### 11.2.2 RKADK_OSD_Deinit {#1122-rkadk_osd_deinit}

**記述**

透かしタスクを脱硝します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_OSD_Deinit(RKADK_U32 u32OsdId);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32OsdIdの | 透かしID | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_osd.h ライブラリファイル: librkadk.so

**通知**

繰り返しの決定はサポートされていません。

#### 11.2.3 RKADK_OSD_UpdateBitMap {#1123-rkadk_osd_updatebitmap}

**記述**

ウォーターマークのコンテンツを更新。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_OSD_UpdateBitMap(RKADK_U32 u32OsdId, RKADK_OSD_ATTR_S *pstOsdAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32OsdIdの | 透かしID | 入力 |
| pstOsdAttr | ウォーターマークタスク属性ポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_osd.h ライブラリファイル: librkadk.so

**通知**

脱硝タスクが完了したら使用する必要があります。

#### 11.2.4 RKADK_OSD_AttachToStream {#1124-rkadk_osd_attachtostream}

**記述**

ターゲットストリームに透かしを添付します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_OSD_AttachToStream(RKADK_U32 u32OsdId, RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType, RKADK_OSD_STREAM_ATTR_S *pstOsdStreamAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32OsdIdの | 透かしID | 入力 |
| u32CamIdの特長 | カメラID | 入力 |
| enStrmType | ターゲットストリームタイプ | 入力 |
| pstOsdStreamAttr | 透かし位置情報ポインター | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_osd.h ライブラリファイル: librkadk.so

**通知**

同じストリームタイプに繰り返し水面を取り付けることはできません。

#### 11.2.5 RKADK_OSD_DettachFromStream {#1125-rkadk_osd_dettachfromstream}

**記述**

ターゲットストリームから透かしを削除します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_OSD_DettachFromStream(RKADK_U32 u32OsdId, RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32OsdIdの | 透かしID | 入力 |
| u32CamIdの特長 | カメラID | 入力 |
| enStrmType | ターゲットストリームタイプ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_osd.h ライブラリファイル: librkadk.so

#### 11.2.6 RKADK_OSD_UpdateOsdSize {#1126-rkadk_osd_updateosdsize}

**記述**

透かしのサイズを更新して下さい。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_OSD_UpdateOsdSize(RKADK_U32 u32OsdId, RKADK_OSD_ATTR_S *pstOsdAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32OsdIdの | 透かしID | 入力 |
| pstOsdAttr | ウォーターマークタスク属性ポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_osd.h ライブラリファイル: librkadk.so

#### 11.2.7 RKADK_OSD_UpdateDisplayAttr {#1127-rkadk_osd_updatedisplayattr}

**記述**

透かし表示エリアを更新します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_OSD_UpdateDisplayAttr(RKADK_U32 u32OsdId, RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType, RKADK_OSD_STREAM_ATTR_S *pstOsdStreamAttr);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32OsdIdの | 透かしID | 入力 |
| u32CamIdの特長 | カメラID | 入力 |
| enStrmType | ストリームタイプ | 入力 |
| pstOsdStreamAttr | 透かしの場所情報 | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_osd.h ライブラリファイル: librkadk.so

### 11.3 データの種類 {#113-type-of-data}

ウォーターマークモジュールは、主に以下のデータタイプを提供します。 RKADK_OSD_ATTR_S: ウォーターマーク属性構造 RKADK_OSD_STREAM_ATTR_S: 透かし位置情報構造 RKADK_OSD_TYPE_E: ウォーターマークオーバーレイタイプ

#### 11.3.1 RKADK_OSD_ATTR_S {#1131-rkadk_osd_attr_s}

**記述**

ウォーターマーク属性を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 Width;
  RKADK_U32 Height;
  RKADK_VOID *pData;
  RKADK_FORMAT_E Format;
  RKADK_OSD_TYPE_E enOsdType;
} RKADK_OSD_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| 幅 | 透かし幅 |
| 高さ | 透かしの高さ |
| pData | ウォーターマークのコンテンツ |
| フォーマット | 透かしのフォーマット |
| enOsdType | 透かしオーバーレイタイプ |

**関連データの種類とインターフェイス**

RKADK_OSD_ATTR_S RKADK_OSD_TYPE_E

#### 11.3.2 RKADK_OSD_STREAM_ATTR_S {#1132-rkadk_osd_stream_attr_s}

**記述**

透かしの場所情報を定義します。

**定義**

```text
typedef struct {
  RKADK_BOOL bEnableShow;
  RKADK_U32 Origin_X;
  RKADK_U32 Origin_Y;
} RKADK_OSD_STREAM_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| Origin_X | 透かしの開始位置Xのオフセット |
| Origin_Y | 透かしの開始位置 Yのオフセット |
| bEnableShow | 透かし表示するかどうか |

**関連データの種類とインターフェイス**

RKADK_OSD_STREAM_ATTR_S

### 11.4 RKADK_OSD_TYPE_E {#114-rkadk_osd_type_e}

**記述**

透かしオーバーレイタイプを定義します。

**定義**

```text
typedef enum {
  RKADK_OSD_TYPE_NORMAL = 0, //use encoder do osd
  RKADK_OSD_TYPE_EXTRA,      //use rga do osd
  RKADK_OSD_TYPE_BUTT
} RKADK_OSD_TYPE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_OSD_TYPE_NORMAL | エンコーダ OSDオーバーレイ |
| RKADK_OSD_TYPE_EXTRA | RGAオーバーレイ |

**通知**

RV1109/RV1126 JPEGエンコードは、エンコーダOSDオーバーレイ透かしをサポートせず、RKADK_OSD_TYPE_EXTRAに構成する必要があります。

## 日 時 UIオーバーレイ {#12-ui-overlay}

### 12.1 概要 {#121-overview}

RV1103/RV1106 などの単層 VOP プラットフォームで UI やビデオ画像をオーバーレイするためのUIオーバーレイ機能を提供します。

### 12.2 API リファレンス {#122-api-reference}

#### 12.2.1 RKADK_UI_Create {#1221-rkadk_ui_create}

**記述**

UI オーバーレイモジュールの初期化

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_UI_Create(RKADK_UI_ATTR_S *pstUiAttr, RKADK_MW_PTR *ppUi);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pstUiAttr | UI属性 | 入力 |
| ppUi | UIタスクポインタを作成 | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_ui.h ライブラリファイル: librkadk.so

**例**

rkadk_ui_test

**その他**

RKADK_UI_Destroy

#### 12.2.2 RKADK_UI_Destroy {#1222-rkadk_ui_destroy}

**記述**

UI オーバーレイモジュールの初期化

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_UI_Destroy(RKADK_MW_PTR pUi);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pUi | UIタスクポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_ui.h ライブラリファイル: librkadk.so

**例**

rkadk_ui_test

**その他**

RKADK_UI_Create

#### 12.2.3 RKADK_UI_Update {#1223-rkadk_ui_update}

**記述**

UIデータをリフレッシュ

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_UI_Update(RKADK_MW_PTR pUi, RKADK_UI_FRAME_INFO *pstUiFrameInfo);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| pUi | UIタスクポインタ | 入力 |
| pstUiFrameInfo | UIデータポインタ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_ui.h ライブラリファイル: librkadk.so

**例**

rkadk_ui_test

### 12.3 データの種類 {#123-type-of-data}

RKADK_UI_ATTR_S: UI属性構造 RKADK_UI_FRAME_INFO:UIデータ構造

#### 12.3.1 RKADK_UI_ATTR_S {#1231-rkadk_ui_attr_s}

**記述**

UI属性構造を定義します。

**定義**

```text
typedef struct {
  RKADK_U32 u32DispX;
  RKADK_U32 u32DispY;
  RKADK_U32 u32DispWidth;
  RKADK_U32 u32DispHeight;
  RKADK_U32 u32DispFrmRt;
  RKADK_U32 u32ImgWidth;
  RKADK_U32 u32ImgHeight;
  RKADK_U32 u32VoLay;
  RKADK_U32 u32VoDev;
  RKADK_U32 u32VoChn;
  RKADK_U32 u32Rotation; //0: 0, 1: 90, 2: 180, 3: 270
  RKADK_BOOL bMirror;
  RKADK_BOOL bFlip;
  RKADK_VO_FORMAT_E enUiVoFormat;
  RKADK_VO_INTF_TYPE_E enUiVoIntfTye;
  RKADK_VO_SPLICE_MODE_E enVoSpliceMode;
} RKADK_UI_ATTR_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32DispXの特長 | 層表示エリア x 座標 |
| u32DispY(スピー) | 層の表示区域 yの座標 |
| u32DispWidthの特長 | 層の表示区域の幅 |
| u32DispHeight(DispHeight)の特長 | 層の表示区域の高さ |
| u32ImgWidthの特長 | 層のイメージの幅 |
| u32ImgHeight(イム) | 層のイメージの高さ |
| u32DispFrmRtの特長 | フレームレートをリフレッシュ |
| u32VoLayの特長 | ビデオ出力ビデオ層数 |
| u32VoDevの特長 | 出力装置数の表示 |
| u32VoChnの | ビデオ出力チャンネル番号、値範囲: [0, VO_MAX_CHN_NUM(128)] |
| u32Rotationの特長 | 回転値: [0: 0, 1: 90, 2: 180, 3: 270] |
| bMirror | ミラーを有効にする |
| bFlip | フリップを有効にする |
| enUiVoFormat | 画像ピクセル形式 |
| enUiVoIntfTye | ディスプレイインターフェイスタイプ |
| enVoSpliceMode | 層の構成モード |

**関連データの種類とインターフェイス**

RKADK_VO_FORMAT_E RKADK_VO_INTF_TYPE_E RKADK_VO_SPLICE_MODE_E RKADK_UI_Create

#### 12.3.2 RKADK_UI_FRAME_INFO {#1232-rkadk_ui_frame_info}

**記述**

UIデータの定義

**定義**

```text
typedef struct {
  RKADK_U32 u32Width;
  RKADK_U32 u32Height;
  RKADK_FORMAT_E Format;
  RKADK_VOID *pMblk;
  RKADK_S32 s32MilliSec; //update timeout in millisecond, default: 1000ms
} RKADK_UI_FRAME_INFO;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| u32Widthの特長 | UIデータ幅 |
| u32Heightの特長 | UIデータ高さ |
| フォーマット | UIデータ形式 |
| pMblk | UIデータポインタ |
| s32ミリアンス | UI の更新のタイムアウト、デフォルト 1000ms、-1 はブロックです |

**関連データの種類とインターフェイス**

RKADK_FORMAT_E RKADK_UI_Update

#### 12.3.3 RKADK_FORMAT_E {#1233-rkadk_format_e}

**記述**

ピクセル形式を定義します。

**定義**

```text
typedef enum {
  RKADK_FMT_ARGB1555,                                   /* 16-bit RGB               */
  RKADK_FMT_ABGR1555,                                   /* 16-bit RGB               */
  RKADK_FMT_RGBA5551,                                   /* 16-bit RGB               */
  RKADK_FMT_BGRA5551,                                   /* 16-bit RGB               */
  RKADK_FMT_ARGB4444,                                   /* 16-bit RGB               */
  RKADK_FMT_ABGR4444,                                   /* 16-bit RGB               */
  RKADK_FMT_RGBA4444,                                   /* 16-bit RGB               */
  RKADK_FMT_BGRA4444,                                   /* 16-bit RGB               */
  RKADK_FMT_ARGB8888,                                   /* 32-bit RGB               */
  RKADK_FMT_ABGR8888,                                   /* 32-bit RGB               */
  RKADK_FMT_RGBA8888,                                   /* 32-bit RGB               */
  RKADK_FMT_BGRA8888,                                   /* 32-bit RGB               */
  RKADK_FMT_2BPP,
  RKADK_FMT_YUV420SP,
  RKADK_FMT_YUV420SP_10BIT,
  RKADK_FMT_YUV422SP,
  RKADK_FMT_BUTT,
} RKADK_FORMAT_E;
```

**関連データの種類とインターフェイス**

RKADK_UI_FRAME_INFO

## 日 時 パラメータ設定 {#13-parameter-settings}

### 13.1 概要 {#131-overview}

パラメータ設定モジュールは製品形態に強く関連しています。 一般的なコンポーネントのデータ構造を組み合わせて利用することで、製品形態に適したデータ構造を定義します。 このモジュールは、指定されたパラメータの取得、指定されたパラメータの保存、およびデフォルトへのパラメーターの復元をサポートしています。 編集を容易にするために、パラメータは、iniファイルの形式に格納されます。 環境変数 rkadk_default_ini_path を設定することで、デフォルト ini パスを指定できます。 デフォルトパスは /oem/usr/etc です。

```text
export rkadk_default_ini_path=/oem/usr/etc
```

### 13.2 API リファレンス {#132-api-reference}

#### 13.2.1 RKADK_PARAM_Init {#1321-rkadk_param_init}

**記述**

初期化パラメータモジュール

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PARAM_Init(char *globalSetting, char **sesnorSettingArrary);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| globalSetting | グローバル・インアイ構成ファイルパス | 入力 |
| sesnorSettingArrary | センサーのini構成ファイルパス | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_param.h ライブラリファイル: librkadk.so

**通知**

モジュールを始める前に、RKADK_PARAM_Init はパラメータモジュールを初期化するために最初に呼び出されるべきです。 globalSettingが設定されていない場合、デフォルトパスRKADK_PARAM_PATHが使用されます。 sesnorSettingArraryが設定されていない場合、デフォルトパスRKADK_PARAM_PATH_SENSOR_PREFIXが使用されます。 センサー設定ファイルプレフィックスデフォルトはrkadk_setting_sensor_n.ini、_nはセンサーカメラIDで、シリアル番号は0から始まります。

**例**

rkadk_record_test

**その他**

なし

#### 13.2.2 RKADK_PARAM_GetCamParam {#1322-rkadk_param_getcamparam}

**記述**

カメラ関連のパラメーターを取得します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PARAM_GetCamParam(RKADK_S32 s32CamID, RKADK_PARAM_TYPE_E enParamType, RKADK_VOID *pvParam);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| s32カメラID | カメラID | 入力 |
| enParamType | パラメータの種類 | 入力 |
| pvParam | パラメータポインタの取得 | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_param.h ライブラリファイル: librkadk.so

**通知**

このインターフェイスは、RKADK_PARAM_Init を呼び出すとパラメータモジュールを初期化した後にのみ呼び出されます。

**例**

rkadk_record_test

**その他**

RKADK_PARAM_SetCamParam

#### 13.2.3 RKADK_PARAM_SetCamParam {#1323-rkadk_param_setcamparam}

**記述**

カメラ関連のパラメーターを設定します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PARAM_SetCamParam(RKADK_S32 s32CamID, RKADK_PARAM_TYPE_E enParamType, const RKADK_VOID *pvParam);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| s32カメラID | カメラID | 入力 |
| enParamType | パラメータの種類 | 入力 |
| pvParam | パラメータポインタを設定する | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_param.h ライブラリファイル: librkadk.so

**通知**

このインターフェイスは、RKADK_PARAM_Init を呼び出すとパラメータモジュールを初期化した後にのみ呼び出されます。

**例**

rkadk_record_test

**その他**

RKADK_PARAM_GetCamParam

#### 13.2.4 RKADK_PARAM_GetCommParam {#1324-rkadk_param_getcommparam}

**記述**

一般的なパラメーターを取得します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PARAM_GetCommParam(RKADK_PARAM_TYPE_E enParamType, RKADK_VOID *pvParam);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| enParamType | パラメータの種類 | 入力 |
| pvParam | パラメータポインタの取得 | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダファイル: rkadk_param.h

ライブラリファイル: librkadk.so

**通知**

このインターフェイスは、RKADK_PARAM_Init を呼び出すとパラメータモジュールを初期化した後にのみ呼び出されます。

**例**

rkadk_record_test

**その他**

RKADK_PARAM_SetCommParam

#### 13.2.5 RKADK_PARAM_SetCommParam {#1325-rkadk_param_setcommparam}

**記述**

共通パラメータを設定します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PARAM_SetCommParam(RKADK_PARAM_TYPE_E enParamType, const RKADK_VOID *pvParam);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| enParamType | パラメータの種類 | 入力 |
| pvParam | パラメータポインタを設定する | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_param.h ライブラリファイル: librkadk.so

**通知**

このインターフェイスは、RKADK_PARAM_Init を呼び出すとパラメータモジュールを初期化した後にのみ呼び出されます。

**例**

rkadk_record_test

**その他**

RKADK_PARAM_GetCommParam

#### 13.2.6 RKADK_PARAM_SetDefault {#1326-rkadk_param_setdefault}

**記述**

デフォルト設定を復元します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PARAM_SetDefault(RKADK_VOID);
```

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_param.h ライブラリファイル: librkadk.so

#### 13.2.7 RKADK_PARAM_GetResolution {#1327-rkadk_param_getresolution}

**記述**

RKADK_PARAM_RES_Eは特定の決断に転換するのに使用されています。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PARAM_GetResolution(RKADK_PARAM_RES_E type, RKADK_U32 *width, RKADK_U32 *height);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| 型 号 | 決断のタイプ | 入力 |
| 幅 | 変換された解像度幅 | 出力 |
| 高さ | 変換された解像度 高 | 出力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 0 | 成功 |
| その他の値 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_param.h ライブラリファイル: librkadk.so

**通知**

このインターフェイスは、RKADK_PARAM_Init を呼び出すとパラメータモジュールを初期化した後にのみ呼び出されます。

**例**

なし

**その他**

RKADK_PARAM_GetResType

#### 13.2.8 RKADK_PARAM_GetResType {#1328-rkadk_param_getrestype}

**記述**

RKADK_PARAM_RES_E への変換の解像度.

**Syntax**(シンタックス)**

```c
RKADK_PARAM_RES_E RKADK_PARAM_GetResType(RKADK_U32 width, RKADK_U32 height);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| 幅 | 決断の幅 | 入力 |
| 高さ | 決断の高さ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 対応するRKADK_PARAM_RES_E | 成功 |
| RKADK_RES_BUTT | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_param.h ライブラリファイル: librkadk.so

**通知**

このインターフェイスは、RKADK_PARAM_Init を呼び出すとパラメータモジュールを初期化した後にのみ呼び出されます。

**例**

なし

**その他**

RKADK_PARAM_GetResolution

#### 13.2.9 RKADK_PARAM_GetVencChnId {#1329-rkadk_param_getvencchnid}

**記述**

レコード、写真、ストリームに対応するVENCチャンネル番号を取得します。

**Syntax**(シンタックス)**

```c
RKADK_S32 RKADK_PARAM_GetVencChnId(RKADK_U32 u32CamId, RKADK_STREAM_TYPE_E enStrmType);
```

**パラメータ**

| パラメータ名 | 説明 | 入力/出力 |
| --- | --- | --- |
| u32CamIdの特長 | カメラID | 入力 |
| enStrmType | ストリームタイプ | 入力 |

**返り値**

| 戻り値 | 説明 |
| --- | --- |
| 対応するVENCチャンネル番号 | 成功 |
| -1 | 失敗 |

**お問い合わせ**

ヘッダーファイル: rkadk_param.h ライブラリファイル: librkadk.so

**通知**

このインターフェイスは、RKADK_PARAM_Init を呼び出すとパラメータモジュールを初期化した後にのみ呼び出されます。

**例**

なし

**その他**

なし

### 13.3 データの種類 {#133-type-of-data}

パラメータモジュールは、主に次のデータタイプを提供します: RKADK_DEFPARAM_PATH: デフォルトグローバル ini 構成ファイルパス RKADK_DEFPARAM_PATH_SENSOR_PREFIX: デフォルトセンサーの ini 構成ファイルパス RKADK_PARAM_PATH: グローバル ini 設定ファイルパス RKADK_PARAM_PATH_SENSOR_PREFIX: センサーの ini 構成ファイルパス RKADK_PARAM_TYPE_E: パラメータ型列挙式 RKADK_PARAM_RES_E: 解像度タイプ列挙 RKADK_STREAM_TYPE_E: データストリームタイプ 列挙式RKADK_PARAM_CODEC_CFG_S: コーディング型構成構造 RKADK_PARAM_BITRATE_S:ビットレート構成構造 RKADK_PARAM_REC_TIME_S: 記録的な持続期間構成構造 RKADK_PARAM_GOP_S: VENC GOP構成構造 RKADK_VQE_MODE_E: 可聴周波入力音質の強化の列挙 RKADK_MIC_TYPE_E: 可聴周波装置チャネルモード タイプ enumeration

#### 13.3.1 RKADK_DEFPARAM_PATH {#1331-rkadk_defparam_path}

**記述**

デフォルトでは、グローバル・インフィグ設定ファイルパスは、各センサーで共有された構成を保存し、デフォルト設定を復元するために使われます。

**定義**

```text
#define RKADK_DEFPARAM_PATH "/oem/usr/etc/rkadk_defsetting.ini"
```

#### 13.3.2 RKADK_DEFPARAM_PATH_SENSOR_PREFIX {#1332-rkadk_defparam_path_sensor_prefix}

**記述**

デフォルトセンサーの ini 設定ファイルパスは、各センサーのユニークな構成を保存し、デフォルト設定を復元するために使われます。

**定義**

```text
#define RKADK_DEFPARAM_PATH_SENSOR_PREFIX "/oem/usr/etc/rkadk_defsetting_sensor"
```

**通知**

センサー設定ファイルプレフィックスデフォルトはrkadk_defsetting_sensor_n.ini、_nはセンサーカメラIDで、シリアル番号は0から始まります。

#### 13.3.3 RKADK_PARAM_PATH {#1333-rkadk_param_path}

**記述**

センサーの共通構成を格納する、グローバル・インフィグ設定ファイルパス。

**定義**

```text
#define RKADK_PARAM_PATH "/data/rkadk/rkadk_setting.ini"
```

#### 13.3.4 RKADK_PARAM_PATH_SENSOR_PREFIX {#1334-rkadk_param_path_sensor_prefix}

**記述**

センサーのini構成ファイルパスは、各センサーのユニークな構成を保存します。 録画解像度、コーデックタイプ、その他の操作を切り替えるときに新しい設定を保存するために使用される。

**定義**

```text
#define RKADK_PARAM_PATH_SENSOR_PREFIX "/data/rkadk/rkadk_setting_sensor"
```

**通知**

センサー構成ファイルプレフィックスデフォルトはrkadk_setting_sensor_n.iniで、_nはセンサーカメラIDであり、シリアル番号は0から始まります。

#### 13.3.5 RKADK_PARAM_TYPE_E {#1335-rkadk_param_type_e}

**記述**

パラメータ型列挙型を定義します。

**定義**

```text
typedef enum {
  /* Cam Dependent Param */
  RKADK_PARAM_TYPE_FPS,             /* framerate */
  RKADK_PARAM_TYPE_GOP,             /* gop */
  RKADK_PARAM_TYPE_RES,             /* specify RKADK_PARAM_RES_E(record) */
  RKADK_PARAM_TYPE_PHOTO_RES,       /* specify RKADK_PARAM_RES_E(photo) */
  RKADK_PARAM_TYPE_STREAM_RES,      /* specify RKADK_PARAM_RES_CFG_S(record_main,
record_sub, photo, stream, live) */
  RKADK_PARAM_TYPE_CODEC_TYPE,      /* specify RKADK_PARAM_CODEC_CFG_S(record) */
  RKADK_PARAM_TYPE_BITRATE,         /* encode bitrate,specify RKADK_PARAM_BITRATE_S */
  RKADK_PARAM_TYPE_FLIP,            /* bool */
  RKADK_PARAM_TYPE_MIRROR,          /* bool */
  RKADK_PARAM_TYPE_LDC,             /* ldc level [0,255] */
  RKADK_PARAM_TYPE_ANTIFOG,         /* antifog value, [0,10] */
  RKADK_PARAM_TYPE_WDR,             /* wdr level, [0,10] */
  RKADK_PARAM_TYPE_HDR,             /* 0: normal, 1: HDR2, 2: HDR3, [0,2] */
  RKADK_PARAM_TYPE_RECORD_TYPE,     /* specify RKADK_REC_TYPE_E */
  RKADK_PARAM_TYPE_RECORD_TIME,     /* specify RKADK_PARAM_REC_TIME_S, record time(s) */
  RKADK_PARAM_TYPE_PRE_RECORD_TIME, /* pre record time, unit in second(s) */
  RKADK_PARAM_TYPE_PRE_RECORD_MODE, /* pre record mode, specify MUXER_PRE_RECORD_MODE_E */
  RKADK_PARAM_TYPE_SPLITTIME,       /* specify RKADK_PARAM_REC_TIME_S, manual splite time(s)
*/
  RKADK_PARAM_TYPE_FILE_CNT,        /* record file count, maximum RECORD_FILE_NUM_MAX */
  RKADK_PARAM_TYPE_LAPSE_INTERVAL,  /* specify RKADK_PARAM_REC_TIME_S, lapse interval(s) */
  RKADK_PARAM_TYPE_LAPSE_MULTIPLE,  /* lapse multiple */
  RKADK_PARAM_TYPE_JPEG_SLICE,      /* enable/disable JPEG slice */
  RKADK_PARAM_TYPE_SLICE_HEIGHT,    /* set JPEG slice height */
  RKADK_PARAM_TYPE_INPUT_FMT,       /* set vi input format */
  RKADK_PARAM_TYPE_INPUT_BUFCNT,    /* set vi input buffer count */
  RKADK_PARAM_TYPE_ENABLE_AUDIO,    /* enable record audio */
  RKADK_PARAM_TYPE_MUTE,            /* mute specifies sensor, bool */

  /* COMM Dependent Param */
  RKADK_PARAM_TYPE_REC_MUTE,        /* record audio mute, bool */
  RKADK_PARAM_TYPE_VOLUME,          /* speaker volume, [0,100] */
  RKADK_PARAM_TYPE_MIC_VOLUME,      /* mic volume, [0,100] */
  RKADK_PARAM_TYPE_BUTT
} RKADK_PARAM_TYPE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_PARAM_TYPE_FPS | フレーム率 |
| RKADK_PARAM_TYPE_GOP | Iフレーム間隔、RKADK_PARAM_GOP_S |
| RKADK_PARAM_TYPE_RES | ビデオ解像度、RKADK_PARAM_RES_E |
| RKADK_PARAM_TYPE_PHOTO_RES | 撮影解像度、RKADK_PARAM_RES_E |
| RKADK_PARAM_TYPE_STREAM_RES | RKADK_STREAM_TYPE_E で指定されたストリーム列の解像度を設定します |
| RKADK_PARAM_TYPE_CODEC_TYPE | ビデオエンコーディングタイプ、RKADK_PARAM_CODEC_CFG_S |
| RKADK_PARAM_TYPE_BITRATE | ビットレート、RKADK_PARAM_BITRATE_S |
| RKADK_PARAM_TYPE_FLIP | 上下にフリップ |
| RKADK_PARAM_TYPE_MIRROR | 左右にミラーを置いて下さい |
| RKADK_PARAM_TYPE_LDC | 歪み補正[0,255] |
| RKADK_PARAM_TYPE_ANTIFOG | 脱haze[0,10] |
| RKADK_PARAM_TYPE_WDR | 広いダイナミックレンジ[0,10] |
| RKADK_PARAM_TYPE_HDR | 高ダイナミックレンジイメージング[0,10] |
| RKADK_PARAM_TYPE_RECORD_TYPE | 記録のタイプ、RKADK_REC_TYPE_E |
| RKADK_PARAM_TYPE_RECORD_TIME | 録音の持続期間、録音の主流およびサブストリーム サポートは異なった持続期間、RKADK_PARAM_REC_TIME_Sを置きます |
| RKADK_PARAM_TYPE_PRE_RECORD_TIME | 事前録画期間 |
| RKADK_PARAM_TYPE_PRE_RECORD_MODE | 事前録画モード、0:事前録画なし、1:手動で事前録画を分割し、2:最初のファイルの事前録画、3:すべてのファイルの事前録画 |
| RKADK_PARAM_TYPE_SPLITTIME | 手動で録音期間を分割します。 ビデオ サポート設定の異なる期間、RKADK_PARAM_REC_TIME_S の主なビデオストリームとサブストリーム |
| RKADK_PARAM_TYPE_FILE_CNT | 同時録画ファイル数、最大2個 |
| RKADK_PARAM_TYPE_LAPSE_INTERVAL | タイムラプス録画期間、メインストリームとサブストリームのサポート設定の異なる期間を記録、RKADK_PARAM_REC_TIME_S |
| RKADK_PARAM_TYPE_LAPSE_MULTIPLE | タイムラプス動画ファイルと実際の画面コンテンツ時間再生時間間の複数の関係 |

| メンバー名 | 説明 |
| --- | --- |
| RKADK_PARAM_TYPE_JPEG_SLICE | JPEGスライスを有効にするかどうか |
| RKADK_PARAM_TYPE_SLICE_HEIGHT | JPEGスプライスハイ |
| RKADK_PARAM_TYPE_INPUT_FMT | VI入力フォーマット |
| RKADK_PARAM_TYPE_INPUT_BUFCNT | VI バッファカウント |
| RKADK_PARAM_TYPE_ENABLE_AUDIO | センサーの録音オーディオチャンネルを仕様するかどうか |
| RKADK_PARAM_TYPE_MUTE | センサーの録音ミュートを仕様するかどうか |
| RKADK_PARAM_TYPE_REC_MUTE | すべての録音ミュートを有効にするかどうか |
| RKADK_PARAM_TYPE_VOLUME | スピーカーの容積[0,100] |
| RKADK_PARAM_TYPE_MIC_VOLUME | マイクロホンの容積[0,100] |

**通知**

Antifog、WDR、HDR およびその他のキャッスルハードウェア関連の設定は、RKADK_PARAM_SetCamParam を呼び出して、インディを設定するために、ISP 対応するインターフェイスを呼び出すことで、実際に効果を発揮する必要があります。 RKADK_PARAM_TYPE_LAPSE_MULTIPLE: 再生時間とビデオファイルのラプスの再生時間と実際の画面コンテンツ時間はフレームレートに関連しています。 例えば、通常の動画のフレームレートは30fpsで、タイムラプス動画は1fpsで、複数は30秒です。 RV1126/RV1109スイッチの解像度と、センサーの最大のサポートされている解像度に設定されていない場合は、レコードメインストリームの解像度と一致する必要があります。 RKADK_PARAM_TYPE_REC_MUTE:RKADK_RECORD_GetAencChnとRK_MPI_AENC_SetMuteと一緒に使用する必要があります。

**関連データの種類とインターフェイス**

RKADK_PARAM_GetCamParam RKADK_PARAM_SetCamParam RKADK_PARAM_GetCommParam RKADK_PARAM_SetCommParam

#### 13.3.6 RKADK_PARAM_RES_E {#1336-rkadk_param_res_e}

**記述**

再生イベントの列挙型を定義します。

**定義**

```text
typedef enum {
  RKADK_RES_480P = 0, /* 848*480 */
  RKADK_RES_720P,     /* 1280*720 */
  RKADK_RES_1080P,    /* 1920*1080 */
  RKADK_RES_1296P,    /* 2304*1296 */
  RKADK_RES_1440P,    /* 2560*1440 */
  RKADK_RES_1520P,    /* 2688*1520 */
  RKADK_RES_1600P,    /* 2560*1600 */
  RKADK_RES_1620P,    /* 2880*1616, height 8 alignment */
  RKADK_RES_1944P,    /* 2592*1944 */
  RKADK_RES_2160P,    /* 3840*2160 */
  RKADK_RES_3456P,    /* 4608*3456 */
  RKADK_RES_4000P,    /* 6000*4000 */
  RKADK_RES_4480P,    /* 6720*4480 */
  RKADK_RES_4275P,    /* 7600*4275 */
  RKADK_RES_4320P,    /* 7680*4320 */
  RKADK_RES_3672P,    /* 6528*3672 */
  RKADK_RES_BUTT,
} RKADK_PARAM_RES_E;
```

**関連データの種類とインターフェイス**

RKADK_PARAM_GetResolution RKADK_PARAM_GetResType

#### 13.3.7 RKADK_STREAM_TYPE_E {#1337-rkadk_stream_type_e}

**記述**

ストリーム列挙型を定義します。

**定義**

```text
typedef enum {
  RKADK_STREAM_TYPE_SENSOR,
  RKADK_STREAM_TYPE_VIDEO_MAIN,
  RKADK_STREAM_TYPE_VIDEO_SUB,
  RKADK_STREAM_TYPE_SNAP,
  RKADK_STREAM_TYPE_PREVIEW,
  RKADK_STREAM_TYPE_LIVE,
  RKADK_STREAM_TYPE_DISP,
  RKADK_STREAM_TYPE_BUTT
} RKADK_STREAM_TYPE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_STREAM_TYPE_VIDEO_MAIN | ビデオメインストリーム |
| RKADK_STREAM_TYPE_VIDEO_SUB | ビデオサブストリーム |
| RKADK_STREAM_TYPE_SNAP | 写真を撮る |
| RKADK_STREAM_TYPE_PREVIEW | リモートプレビュー |
| RKADK_STREAM_TYPE_LIVE | ライブ放送 |
| RKADK_STREAM_TYPE_DISP | ローカルプレビュー |
| RKADK_STREAM_TYPE_SENSOR | センサー |

**関連データの種類とインターフェイス**

RKADK_PARAM_GetVencChnId

#### 13.3.8 RKADK_PARAM_CODEC_CFG_S {#1338-rkadk_param_codec_cfg_s}

**記述**

エンコーディング タイプ構成構造を定義します。

**定義**

```text
typedef struct {
  RKADK_STREAM_TYPE_E enStreamType;
  RKADK_CODEC_TYPE_E enCodecType;
} RKADK_PARAM_CODEC_CFG_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enStreamType | ストリームタイプ |
| enCodecType | エンコーディング タイプ |

**関連データの種類とインターフェイス**

RKADK_CODEC_TYPE_E RKADK_STREAM_TYPE_E

#### 13.3.9 RKADK_PARAM_BITRATE_S {#1339-rkadk_param_bitrate_s}

**記述**

ビットレート構成構造を定義します。

**定義**

```text
typedef struct {
  RKADK_STREAM_TYPE_E enStreamType;
  RKADK_U32 u32Bitrate;
} RKADK_PARAM_BITRATE_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enStreamType | ストリームタイプ |
| u32Bitrate(ビットレート) | ビットレート |

**関連データの種類とインターフェイス**

RKADK_STREAM_TYPE_E

#### 13.3.10 RKADK_PARAM_REC_TIME_S {#13310-rkadk_param_rec_time_s}

**記述**

録画期間構成構造を定義します。

**定義**

```text
typedef struct {
  RKADK_STREAM_TYPE_E enStreamType;
  RKADK_U32 time;
} RKADK_PARAM_REC_TIME_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enStreamType | ストリームタイプ |
| 時間 | 記録的な持続期間 |

**関連データの種類とインターフェイス**

RKADK_STREAM_TYPE_E

#### 13.3.11 RKADK_PARAM_GOP_S {#13311-rkadk_param_gop_s}

**記述**

VENC Iフレーム間隔構成構造を定義します。

**定義**

```text
typedef struct {
  RKADK_STREAM_TYPE_E enStreamType;
  RKADK_U32 u32Gop;
} RKADK_PARAM_GOP_S;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| enStreamType | ストリームタイプ |
| u32Gopの特長 | Iフレーム間隔 |

**関連データの種類とインターフェイス**

RKADK_STREAM_TYPE_E

#### 13.3.12 RKADK_VQE_MODE_E {#13312-rkadk_vqe_mode_e}

**記述**

音声入力音質の強化の列挙型を定義する

**定義**

```text
typedef enum {
  RKADK_VQE_MODE_AI_TALK = 0,
  RKADK_VQE_MODE_AI_RECORD,
  RKADK_VQE_MODE_BUTT
} RKADK_VQE_MODE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_VQE_MODE_AI_TALK | AEC、ANR、AGCを有効にします |
| RKADK_VQE_MODE_AI_RECORD | ANR を有効にする |

#### 13.3.13 RKADK_MIC_TYPE_E {#13313-rkadk_mic_type_e}

**記述**

オーディオデバイスチャンネルモードタイプを定義する

**定義**

```text
typedef enum {
  RKADK_MIC_TYPE_LEFT = 0,
  RKADK_MIC_TYPE_RIGHT,
  RKADK_MIC_TYPE_BOTH,
  RKADK_MIC_TYPE_BUTT
} RKADK_MIC_TYPE_E;
```

**会員**

| メンバー名 | 説明 |
| --- | --- |
| RKADK_MIC_TYPE_LEFT | 左チャンネルの音 |
| RKADK_MIC_TYPE_RIGHT | 右チャンネル音 |
| RKADK_MIC_TYPE_BOTH | デュアルチャネル |

### 13.4 INIファイル紹介 {#134-ini-file-introduction}

#### 13.4.1 グローバルINI構成ファイル {#1341-global-ini-configuration-file}

```text
[version]
version                        = 2.2.0      /* Version */

/* common parameters */
[common]
sensor_count                   = 2          /* Number of Sensors*/
rec_mute                       = FALSE      /* Whether to enable video mute */
speaker_volume                 = 80         /* Speaker volume,[0,100] */
mic_volume                     = 80         /* Microphone volume,[0,100] */
vpss_devcie                    = 1          /* VPSS hardware device type, 0:GPU, 1:RGA */

/* Audio parameters */
[audio]
ai_audio_node                  = hw:0,0     /* AI device node */
ao_audio_node                  = hw:0,0     /* AO device node */
ai_depth                       = 1          /* AI depth */
bit_width                      = 1          /* Sampling accuracy */
channels                       = 1          /* Channels */
mic_type                       = 0          /* Audio device channel mode, specifically
RKADK_MIC_TYPE_E, 0: left channel, 1: right channel, 2: dual channel*/
samplerate                     = 16000      /* Sample rate   */
samples_per_frame              = 576        /* Number of samples per frame*/
bitrate                        = 64000      /* Bitrate */
vqe_mode                       = 1          /* Configure audio input sound quality
enhancement, specifically RKADK_VQE_MODE_E*/
vqe_config_path                = /oem/usr/share/vqefiles/config_aivqe.json /*vqe
configuration file path */
codec_type                     = 8          /* Record and Live Audio encoding types, adapted
to MP3 by default, specifically RKADK_CODEC_TYPE_E */
```

#### 13.4.2 センサーINI構成ファイル {#1342-sensor-ini-configuration-files}

```text
[sensor]
used_isp                       = TRUE       /* Has the Sensor used ISP? */
max_width                      = 2688       /* Max width */
max_height                     = 1520       /* Max height    */
framerate                      = 30         /* Framerate*/
flip                           = FALSE      /* Flip up and down*/
mirror                         = FALSE      /* Mirror left and right */
ldc                            = 0          /* Lens distortion correction, [0,255] */
wdr                            = 0          /* Wide dynamic range, [0,10] */
hdr                            = 0          /* High dynamic range imaging, [0,10] */
antifog                        = 0          /* Remove fog, [0,10] */
enable_wrap                    = FALSE      /* Whether the VI enables wrap */
wrap_buf_line                  = 1620       /* The line height of the wrap buffer */

/* VI channel configuration parameters */
[vi.0]
chn_id                         = 0                  /* Channel ID */
device_name                    = rkispp_m_bypass    /* Video node path*/
buf_cnt                        = 4                  /* The total number of buffer blocks in
the output channel */
depth                          = 0                  /* VI depth depth  */
width                          = 2688               /* Video width   */
height                         = 1520               /* Video height  */
pix_fmt                        = FBC0               /* VI output format*/
module                         = RECORD_MAIN|PHOTO  /* The usage module of this VI,Options:
NONE/RECORD_MAIN/RECORD_SUB/PREVIEW/PHOTO/LIVE/DISP */

[vi.1]
chn_id                         = 1
device_name                    = rkispp_scale0
buf_cnt                        = 4
depth                          = 0
width                          = 0
height                         = 0
pix_fmt                        = NV12
module                         = RECORD_MAIN|PHOTO

[vi.2]
chn_id                         = 2
device_name                    = rkispp_scale1
buf_cnt                        = 2
depth                          = 0
width                          = 0
height                         = 0
pix_fmt                        = NV12
module                         = NONE

[vi.3]
chn_id                         = 3
device_name                    = rkispp_scale2
buf_cnt                        = 4
depth                          = 0
width                          = 848
height                         = 480
pix_fmt                        = NV12
module                         = RECORD_SUB|PREVIEW|LIVE|DISP

/* Record parameters */
[record]
record_type                    = 0          /* Recording type, specifically
RKADK_REC_TYPE_E*/
file_type                      = 0          /* Video file type, specifically
RKADK_MUXER_FILE_TYPE_E */
pre_record_time                = 0          /* Pre-recording duration */
pre_record_mode                = 0          /* Pre-recorded mode */
lapse_multiple                 = 30         /* The multiple relationship between the
playback duration of a time-lapse video file and the actual screen content duration */
file_num                       = 1          /* Number of files recorded simultaneously,
maximum 2 */
switch_res                     = TRUE       /* Whether to switch resolution */
enable_audio                   = TRUE       /* Whether to enable recording */

/* Record 0 VENC parameters of Main stream  */
[record.0]
record_time                    = 60         /* Recording duration*/
splite_time                    = 60         /* Manually divide video duration */
lapse_interval                 = 60         /* Time-lapse recording duration */
width                          = 2688       /* Video width */
height                         = 1520       /* Video height */
bufsize                        = 10379776   /* The buffer size of the code stream */
framerate                      = 30         /* Venc framerate */
bitrate                        = 8294400    /* Bitrate */
gop                            = 30         /* I frame interval */
profile                        = 100        /* Encoder profile */
codec_type                     = 0          /* Encoding type, specificallyRKADK_CODEC_TYPE_E
*/
venc_chn                       = 0          /* VENC channel ID */
vpss_grp                       = 0          /* VPSS GROUP ID*/
vpss_chn                       = 0          /* VPSS channel ID */
post_aiisp                     = FALSE      /* Whether to enbale Post AI ISP */
rc_mode                        = CBR        /* Encoding protocol type, supports CBR, VBR,
AVBR*/
/* The following are advanced encoding parameters. If you need to adjust the encoder effect,
please add them according to your actual needs. For specific instructions, please refer to
the Rockit and MPP documents */
min_qp                         = 10
max_qp                         = 51
min_i_qp                       = 10
max_i_qp                       = 51
frame_min_i_qp                 = 25
frame_min_qp                   = 26
frame_max_i_qp                 = 45
frame_max_qp                   = 48
full_range                     = 1
scalinglist                    = 1
hier_qp_delta                  = -2,0,0,0
hier_frame_num                 = 3,0,0,0
enable_motion_deblur           = 1
motion_deblur_strength         = 0
enable_motion_static_switch    = 0
enable_debreath_effect         = 0
debreath_effect_strength       = 16
thrd_i                         = 0,0,0,0,3,3,5,5,8,8,8,15,15,20,25,25
thrd_p                         = 0,0,0,0,3,3,5,5,8,8,8,15,15,20,25,25
aq_step_i                      = -8,-7,-6,-5,-4,-3,-2,-1,0,1,2,3,4,7,8,9
aq_step_p                      = -8,-7,-6,-5,-4,-3,-2,-1,0,1,2,3,4,7,8,9
qbias_enable                   = 1
qbias_i                        = 171
qbias_p                        = 85
flt_str_i                      = 2
flt_str_p                      = 2
cu_dqp                         = 1
anti_ring                      = 3
anti_line                      = 3
lambda                         = 4
lambda_i                       = 7
atf_str                        = 2
tmvp_en                        = 0
static_frm_num                 = 5
madp16_th                      = 15
skip16_wgt                     = 6
skip32_wgt                     = 6
qbias_arr                     = 3,6,13,144,144,144,144,3,6,13,144,144,171,144,85,85,85,85
aq_rnge_arr                    = 8,8,12,12,12,8,8,12,12,12
lgt_chg_lvl                    = 0
sao_str_i                      = 0
sao_str_p                      = 0
speed                          = 1

/* VENC parameter of the substream Record 1, when file_num = 1, rec.1 does not need to be
configured*/
[record.1]
record_time                    = 60
splite_time                    = 60
lapse_interval                 = 60
width                          = 848
height                         = 480
bufsize                        = 2367488
bitrate                        = 407040
framerate                      = 30
gop                            = 30
profile                        = 100
codec_type                     = 0
venc_chn                       = 1
vpss_grp                       = 0          /* VPSS GROUP ID*/
vpss_chn                       = 0          /* VPSS channel ID */
post_aiisp                     = FALSE      /* Whether to enbale Post AI ISP */
rc_mode                        = VBR

/* Photo VENC parameters */
[photo]
image_width                    = 3840       /* Image width */
image_height                   = 2160       /* Image_height  */
venc_chn                       = 2          /* VENC channel ID */
vpss_grp                       = 0          /* VPSS GROUP ID*/
vpss_chn                       = 0          /* VPSS channel ID */
post_aiisp                     = FALSE      /* Whether to enbale Post AI ISP */
enable_combo                   = FALSE      /* Enable the Combo attribute of the encoding
channel */
combo_venc_chn                 = 0          /* Combo data source channel */
qfactor                        = 50         /* For the detailed meaning, please refer to the
RFC2435 protocol. The system default value is 70 and the value range is [1, 99] */
switch_res                     = TRUE       /* Whether to switch resolution */
jpeg_slice                     = FALSE      /* Whether to enable JPEG Slice */
slice_height                   = 0          /* The height of JPEG Slice must not be greater
than max_slice_height*/
max_slice_width                = 0          /* Maximum width of JPEG Slice */
max_slice_height               = 0          /* Maximum height of JPEG Slice*/

/* Remote preview of VENC parameters */
[preview]
width                          = 848        /* Video width */
height                         = 480        /* Video height */
bufsize                        = 2367488
bitrate                        = 407040     /* Bitrate */
framerate                      = 30         /* Venc framerate  */
gop                            = 30         /* I frame interval */
profile                        = 100        /* Encoder profile */
codec_type                     = 0          /* Coding type, specifically RKADK_CODEC_TYPE_E
*/
venc_chn                       = 1          /* Venc channel ID */
vpss_grp                       = 0          /* VPSS GROUP ID */
vpss_chn                       = 0          /* VPSS  channel ID */
post_aiisp                     = FALSE      /* Whether to enbale Post AI ISP */
rc_mode                        = VBR        /* Encoding protocol type, supports CBR, VBR,
AVBR */

/* Live VENC parameters */
[live]
width                          = 1280
height                         = 720
bufsize                        = 2367488
bitrate                        = 4194304
framerate                      = 30
gop                            = 30
profile                        = 100
codec_type                     = 0
venc_chn                       = 1
vpss_grp                       = 0
vpss_chn                       = 0
post_aiisp                     = FALSE
rc_mode                        = VBR

/* Local preview parameters */
[display]
x                              = 0                /* Display X coordinate */
y                              = 0                /* Display y coordinate */
width                          = 720              /* Display the width  */
height                         = 1280             /* Display the height */
rotaion                        = 90               /* Degrees of rotation, Options: 0:0,
1:90, 2:180, 3:270 */
vpss_grp                       = 0                /* VPSS GROUP ID */
vpss_chn                       = 0                /* VPSS channel ID */
img_type                       = RGB888           /* Video output format */
vo_device                      = 0                /* Display output device number */
vo_layer                       = 0                /* Video output video layer number */
vo_chn                         = 0                /* VO channel ID */
frame_rate                     = 30               /* VO frame rate */
intf_type                      = default          /* Show interface type, Options:  MIPI,
HDMI, EDP, VGA, DP, HDMI_EDP, LCD, default*/
splice_mode                    = RGA              /* Splice mode, Options: RGA, GPU, BYPASS
*/
```

#### 13.4.3 INI構成の予防 {#1343-ini-configuration-precaution}

たとえば、環境変数を介してデフォルトの INI ファイルパスを構成する: rkadk_default_ini_path=/oem/usr/etc をエクスポートします。 RKADK_PARAM_Init API で INI ファイルパスを設定します。 rkadk_defsetting.ini と rkadk_setting.ini のバージョンは一貫性がなければならず、バージョン検出が失敗し、デフォルトでは INI の設定が使用されます。 SDKが更新されると、初期値のパラメータが増加したり、減ったりする可能性があるため、この時点で注意を払う必要があります。 sensor_countは、使用しているセンサーの実際の数を表しています。 実際の使用に合わせて設定し、RKADK_MAX_SENSOR_CNTよりも大きくすることはできません。 現在、センサーの3つが実際にデバッグされています。 センサーがISPを利用している場合、used_ispmustはTRUEに設定され、ISPノードの解像度を構成することで直接スケーリングが実現されます。 VPSS チャンネルの設定は不要です。 vpss_grp と vpss_chn は 0 に構成されています。センサーが ISP を使用しない場合、used_isp は FALSE に構成され、対応する vpss_grp と vpss_chn を設定した場合は、VPSS は内部でスケーリングに使用されます。 録画の解像度、リモートプレビュー、ライブ放送などと同じ場合、帯域幅とメモリ使用率を向上させるためにVENC(VENCパラメーターが同じように構成される)を再使用することをお勧めします。 VENC が再使用されるか、VENC の解像度が同じである場合、VPSS チャネルを再使用して帯域幅利用を改善することをお勧めします。 毎秒1フレームがあることを確実にするために、ゴップはフレームレートと同じ構成されることをお勧めします。

## 日 時 事例紹介 {#14-examples}

関数例は以下に提供され、使用の注意点は以下の通りです。例を実行する前に、他のアプリケーションがメディアサーバやispserverなどの例で使われるノードを占有していないことを確認してください。 一例のデフォルトパラメータは RK EVB に適応します。 EVBとは異なるハードウェアの場合、お客様はコマンドパラメータを自分で指定したり、コードを調整する必要があります。

### 14.1 rkadk_record_test {#141-rkadk_record_test}

**記述**

記録テスト。 コードパス rkadk/examples/rkadk_record_test.c クイック使用

```text
./rkadk_record_test
```

選択オプション

| ソリューション | 説明 | デフォルト |
| --- | --- | --- |
| -a | 組み込みISP機能を有効にします。 組み込みISP機能を有効にするには、このオプションを入力してください。 パラメータがない場合、デフォルト値が使用されます。 パラメータは、aiqファイルが配置されているフォルダへのパスです。 | /etc/iqfiles ディレクティブ |
| -I | カメラID | 0 |
| -m | デュアルセンサーテスト、オプション:0(ispセンサ)、1(all ispセンサ)、2(isp+ahdセンサー) | 0 |
| -p | ini 設定ファイルディレクトリパス | コンテンツ |
| -k | 映像ファイルがIフレームにスライスされているかどうか | スライスしない |
| -P | 映像の内映像記録を有効にして下さい | 免責事項 |
| -c | AVS バッファカウント | 2 |
| -t | ファイルのキャッシュをアンバリングするときにサムネイル遅延時間(ms)を取得します | 3000ms |
| -e | EIS を有効にする | 免責事項 |

### 14.2 rkadk_photo_test {#142-rkadk_photo_test}

**記述**

撮影テスト。 コードパス/rkadk/examples/rkadk_photo_test.c クイックユース

```text
./rkadk_photo_test
```

選択オプション

| ソリューション | 説明 | デフォルト |
| --- | --- | --- |
| -a | 組み込みISP機能を有効にします。 組み込みISP機能を有効にするには、このオプションを入力してください。 パラメータがない場合、デフォルト値が使用されます。 パラメータは、aiqファイルが配置されているフォルダへのパスです。 | /etc/iqfiles ディレクティブ |
| -I | カメラID | 0 |
| -p | ini 設定ファイルディレクトリパス | コンテンツ |
| -t | 得られたJPG画像のデータ型 | NV12 |
| -m | デュアルセンサーテスト、オプション:0(ispセンサ)、1(all ispセンサ)、2(isp+ahdセンサー) | 0 |
| -o | osd ファイルパス | NULL |
| -W | osdの幅 | 0 |
| -H | osd 高 | 0 |

### 14.3 rkadk_stream_test {#143-rkadk_stream_test}

**記述**

オーディオストリームを取得、それをエンコードし、ファイルに出力します。 ビデオストリームを入手し、それをエンコードし、ファイルを出力します。 コードパス/rkadk/examples/rkadk_stream_test.c クイックユース

```text
./rkadk_stream_test
```

選択オプション

| ソリューション | 説明 | デフォルト |
| --- | --- | --- |
| -a | 組み込みISP機能を有効にします。 組み込みISP機能を有効にするには、このオプションを入力してください。 パラメータがない場合、デフォルト値が使用されます。 パラメータは、aiqファイルが配置されているフォルダへのパスです。 | /etc/iqfiles ディレクティブ |
| -I | カメラID | 0 |
| -M | モードをテストして下さい: 可聴周波、ビデオ | オーディオ |
| -e | 符号化のタイプ | 日 時 |
| -o | 出力ファイルパス | /tmp/ai.pcm の |
| -p | ini 設定ファイルディレクトリパス | コンテンツ |
| -m | デュアルセンサーテスト、オプション:0(ispセンサ)、1(all ispセンサ)、2(isp+ahdセンサー) | 0 |

### 14.4 rkadk_player_test {#144-rkadk_player_test}

**記述**

ローカルファイル再生テスト。 コードパス/rkadk/examples/rkadk_player_test.c クイックユース

```text
./rkadk_player_test
```

選択オプション

| ソリューション | 説明 | デフォルト |
| --- | --- | --- |
| -i | 再生ファイルパス | /etc/bsa_file/8k8bpsモノラル |
| -x | ビデオ表示開始xの座標 | 0 |
| -y | ビデオ表示開始 y 座標 | 0 |
| -W | ビデオ表示幅 | 物理的な幅を選別して下さい |
| -H | ビデオ表示高さ | 物理的な高さを選別して下さい |
| -r | ビデオ回転角度、オプション: 0、90、180、270 | 0 |
| -p | ini 設定ファイルディレクトリパス | コンテンツ |
| -m | ビデオ ミラー | 無効 |
| -f | ビデオフリップ | 無効 |
| -a | 音声再生を有効にするかどうか、オプション: 0 (無効)、1 (有効) | 1 |
| -v | ビデオ再生を有効にするかどうか | 無効 |
| -s | レイヤー合成方式の設定、オプション:0(RGA)、1(GPU)、2(ByPass) | 0 |
| -P | スクリーン表示ピクセル フォーマット、選択: 0 (RGB888)、1 (NV12)、2 (RGB565) | 0 |
| -I | 表示インターフェイスのタイプ、選択: 0 (DEFAILT)、1 (MIPI)、2 (LCD) | 1106: 0、他のプラットフォーム:1 |
| -F | フレームレートをリフレッシュ | 30 |
| -t | RTSP 送信プロトコル、オプション: 0(udp)、1(tcp) | 0 |
| -b | 再生後の黒い画面を有効にします | 無効 |
| -T | RTSP のソケット I/O 操作のタイムアウトの出口の時間、単位ms | ブロック、タイムアウトなし |
| -l | VO層ID | 0 |
| -O | Vdec 出力バッファ番号 | 3 [1, 8] |
| -D | サードパーティのデクサライブラリを有効にする | 無効 |

**通知**

再生時に、-v はビデオ再生を有効にする必要があります。 回転と同時にミラー/フリップは置くことができません。

### 14.5 rkadk_thumb_test {#145-rkadk_thumb_test}

サムネイルテストを取得します。 コードパス/rkadk/examples/rkadk_thumb_test.c クイックユース

```text
Get MP4 thumbnail: ./rkadk_thumb_test -i test_file.mp4
Get JPG thumbnail: ./rkadk_thumb_test -i test_file.jpg -f jpg -t MPF1
```

選択オプション

| ソリューション | 説明 | デフォルト |
| --- | --- | --- |
| -i | ファイルのパスをテストする | なし |
| -f | ファイル形式:mp4、jpg | mp4の |
| -t | JPGサムネイルタイプ:DCF、MPF1、MPF2 | DCF |
| -T | 出力サムネイルタイプ:JPG、NV12、RGB565、RGB888 | JPG |
| -W | サムネイル幅 | から取得する ini |
| -H | サムネイルの高さ | から取得する ini |

### 14.6 rkadk_rtsp_test {#146-rkadk_rtsp_test}

RTSP の生きているテスト。 コードパス/rkadk/examples/rkadk_rtsp_test.c クイックユース

```text
1. Start wifi on the board end
2. Run the board end./rkadk_rtsp_test
3. Open VLC on PC -> Media -> Open network streaming -> Enter the network URL: rtsp://board
end ip address/live/main_stream
```

選択オプション

| ソリューション | 説明 | デフォルト |
| --- | --- | --- |
| -a | 組み込みISP機能を有効にします。 組み込みISP機能を有効にするには、このオプションを入力してください。 パラメータがない場合、デフォルト値が使用されます。 パラメータは、aiqファイルが配置されているフォルダへのパスです。 | /etc/iqfiles ディレクティブ |
| -I | カメラID | 0 |
| -p | ini 設定ファイルディレクトリパス | コンテンツ |
| -o | osd ファイルパス | ユーザデータ/rkadk_ARGB8888 |

### 14.7 rkadk_rtmp_test {#147-rkadk_rtmp_test}

RTMP の生きているテスト。 コードパス/rkadk/examples/rkadk_rtmp_test.c クイックユース

```text
1. Start wifi on the board
2. Run ./rkadk_rtmp_test on the board
3. Open VLC on the PC -> Media -> Open network streaming -> Enter the network URL:
rtmp://The ip address of the board::1935/live/substream
```

選択オプション

| ソリューション | 説明 | デフォルト |
| --- | --- | --- |
| -a | 組み込みISP機能を有効にします。 組み込みISP機能を有効にするには、このオプションを入力してください。 パラメータがない場合、デフォルト値が使用されます。 パラメータは、aiqファイルが配置されているフォルダへのパスです。 | /etc/iqfiles ディレクティブ |
| -I | カメラID | 0 |
| -p | ini 設定ファイルディレクトリパス | コンテンツ |

### 14.8 rkadk_storage_test {#148-rkadk_storage_test}

**記述**

ストレージモジュールのテスト。 コードパス/rkadk/examples/rkadk_storage_test.c クイックユース

```text
./rkadk_storage_test
```

オプション なし

**通知**

このテストでは、mp4ファイルを、自動削除やファイルリストの取得などの機能やインターフェイスをテストするために書かれた0秒で生成します。 mp4ファイルが実際のデータがないため、再生できません。

### 14.9 rkadk_disp_test {#149-rkadk_disp_test}

ローカルプレビューテスト。 コードパス/rkadk/examples/rkadk_disp_test.c クイックユース

```text
./rkadk_disp_test
```

選択オプション

| ソリューション | 説明 | デフォルト |
| --- | --- | --- |
| -a | 組み込みISP機能を有効にします。 組み込みISP機能を有効にするには、このオプションを入力してください。 パラメータがない場合、デフォルト値が使用されます。 パラメータは、aiqファイルが配置されているフォルダへのパスです。 | /etc/iqfiles ディレクティブ |
| -I | カメラID | 0 |
| -p | ini 設定ファイルディレクトリパス | コンテンツ |

### 14.10 rkadk_ui_test {#1410-rkadk_ui_test}

UI のオーバーレイのテスト。 コードパス/rkadk/examples/rkadk_ui_test.c クイックユース

```text
./rkadk_ui_test
```

選択オプション

| ソリューション | 説明 | デフォルト |
| --- | --- | --- |
| -a | 組み込みISP機能を有効にします。 組み込みISP機能を有効にするには、このオプションを入力してください。 パラメータがない場合、デフォルト値が使用されます。 パラメータは、aiqファイルが配置されているフォルダへのパスです。 | /etc/iqfiles ディレクティブ |
| -I | カメラID | 0 |
| -p | ini 設定ファイルディレクトリパス | コンテンツ |
| -W | 表示エリアの幅 | 720 |
| -H | 表示エリアの高さ | 1280 |
| -f | スクリーン表示ピクセル フォーマット、選択: 0 (RGB888)、1 (NV12)、2 (RGB565)、3 (RGB444) | 0 |

### 14.11 rkadk_muxer_test {#1411-rkadk_muxer_test}

Muxerのテスト。 コードパス/rkadk/examples/rkadk_muxer_test.c クイックユース

```text
./rkadk_muxer_test
```

ソリューション

| ソリューション | 説明 | デフォルト |
| --- | --- | --- |
| -a | 組み込みISP機能を有効にします。 組み込みISP機能を有効にするには、このオプションを入力してください。 パラメータがない場合、デフォルト値が使用されます。 パラメータは、aiqファイルが配置されているフォルダへのパスです。 | /etc/iqfiles ディレクティブ |
| -W | ビデオ幅 | 1920 |
| -H | ビデオ高さ | 1080 |
| -f | フレームレート | 30 |
| -C | コルデックタイプ、オプション: 0(H264)、1(H265) | H264 |
| -d | オーディオデバイスノード | ハードウェア:0,0 |
| -k | キーフレームの片 | 免責事項 |
| -c | ストリームカウント、オプション:1(メインストリーム)、2(メイン+サブストリーム) | 1 |
| -t | サードパーティのストリームを処理する | 有効にする |
| -A | オーディオを有効にする | 有効にする |
| -p | 事前記録の時間(s) | 0 |
| -I | サードパーティのIフレームファイル | ヌードル |
| -P | サードパーティ製のPフレームファイル | ヌードル |
| -n | ストリーム番号を書く | -1 |

{% endraw %}
