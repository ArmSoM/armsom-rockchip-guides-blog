---
title: Rockchip Rockit Runtime Library 開発者ガイド
description: 'Rockchipロケットランタイムライブラリ開発者ガイド - V2.28.0: RRT、VALLOC、VLOG、VSYS、VENC、IVS、VRGN、VRGA'
excerpt: Rockchip Rockit Runtime Library 開発者ガイド
translation_key: 194-rockchip-rockit-runtime
slug: 194-rockchip-rockit-runtime
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: media
products: []
tags:
- ArmSoM
- Rockchip
- Linux
- ロキット
- VENC
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Rockit Runtime Library 開発者ガイド

供給されたRockchip中国と英語のV2.28.0文書(2025-04-27)に基づいて、技術的な章3-13を保持します。 中国の技術的なコンテンツは、識別された矛盾で、英語から欠落している追加を供給します。 これはArmSoMプラットフォームのリファレンスです。実際のボード、SoC、SDK/BSP、カーネル、周辺機器を個別にチェックします。 ArmSoMボードの全てのサポートは確立しません。 コマンドやハードウェアテストは実行されません。

| チップセット | カーネルのバージョン |
| --- | --- |
| RV1106/RV1103 | Linux 5.10 |
| RV1103B/RV1106B | Linux 5.10 |
| RK3308 | Linux 6.1 |
| RK3506 | Linux 6.1 / rt-thread 4.1 / リリース |
| RV1126B | Linux 6.1 |

## 3. . フレームワーク {#3-framework}

Rockit ポーティングを容易にするために、カーネルで新しいランタイムライブラリが開発されました。 以下はRRTと呼ばれます。 カーネルの RRT のブロック図は、次のようにします。

![Rockchipロケットランタイムライブラリ開発者ガイド - RRT](/docs/rockchip-rockit-runtime/assets/en-p004-figure-01.webp)



```text
.
├── isp.ko   ---- isp module, corresponding to the /dev/mpi/rkisp-vir0 node
├── valloc.ko  --- buffer manager, corresponding to the /dev/mpi/valloc node
├── venc.ko    --- Encoder module, corresponding to the /dev/mpi/venc
├── vmpi.ko    --- media framework, corresponding to the /dev/mpi/vmpi
├── vpss.ko    --- vpss module, corresponding to the /dev/mpi/vpss
├── vrga.ko    --- rga module, corresponding to the /dev/mpi/vrga
├── vrgn.ko    --- rgn module, corresponding to the /dev/mpi/vrgn
├── vsys.ko    --- system module, corresponding to the /dev/mpi/vsys
└── vvi.ko     --- vi module, corresponding to the /dev/mpi/vvi
```



ロケットインターフェイスを使用する前に、上記KOはロードする必要があります。ロード方法は次のようにします(注記:上記のKOはすべて1つのKOに統合されています):



```text
insmod rockit.ko
```



ロードが成功したかどうかを確認するには、次のコマンドを使用します



```text
# lsmod
Module                  Size  Used by    Tainted: G
rknpu                  21535  1
rockit                 90530 14
mpp_vcodec            350020  4 rockit
rga3                   76968  3 rockit
sc4336                  8940  2
phy_rockchip_csi2_dphy     7657  0
phy_rockchip_csi2_dphy_hw     7644  0
video_rkisp           138585  3 rockit,[permanent]
video_rkcif           107889  4
rk_dvbm                 5813  2 mpp_vcodec,video_rkisp
```



正常にロードした後、rockit.soに依存する関連プログラムを実行できます。

### 3.1 KOがサポートするパラメーター {#31-parameters-supported-by-ko}

#### 3.1.1 mcu_fw_path {#311-mcu_fw_path}

ファームウェアをラップするMCUのパスは、デフォルトでは空です。MCUファームウェアは読みません。



```text
insmod rockit.ko mcu_fw_path=/oem/usr/ko/hpmcu_wrap.bin
```



#### 3.1.2 mcu_fw_addr {#312-mcu_fw_addr}

ファームウェアを包むMCUのアドレス、デフォルトでは0xff6ff000(rv1106)/0x210f6000(rv1103b)です。



```text
insmod rockit.ko mcu_fw_addr=0xff6ff000
```



#### 3.1.3 isp_max_h {#313-isp_max_h}

ISPフロントエンド入力の高さです。 VICAPがCrawing機能を設定している場合は、Crawing後の幅を設定する必要があります。 二次パラメータが正しく設定されていない場合は、正しい値に対して cat /dev/mpi/vlog がプロンプトが表示されます。

```text
mpi_log_err("isp input height config err, config h= %d, real h = %d", isp_max_h, isp_h);
```





```text
insmod rockit.ko isp_max_h=1920
```



#### 3.1.4 isp_max_w {#314-isp_max_w}

予約済み

#### 3.1.5 en_mcu {#315-en_mcu}

MCU ドライバーの有効化を可能とするかどうか。 デフォルトでは有効(rv1106)/disabled(rv1103b)です。 無効化後、MCU ドライバーは読み込まれません。



```text
insmod rockit.ko en_mcu=0
```



#### 3.1.6 rk_dma_heap_base {#316-rk_dma_heap_base}

RK_MPI_SYS_RelasePhyMemoryがリリースしたMMZの最初のアドレスは、MMZの開始アドレスよりも4K整列と大きくする必要があります。 MMZ の開始アドレスの計算方法は: 総物理メモリ - MMZ サイズです。



```text
insmod rockit.ko rk_dma_heap_base=0x40000
```



#### 3.1.7 rk_dma_heap_size {#317-rk_dma_heap_size}

RK_MPI_SYS_RelasePhyMemoryがリリースしたMMZのサイズは、MMZのサイズに比べたり等しくなったりする必要がございます。



```text
insmod rockit.ko rk_dma_heap_size=0x40000
```



## 4. . クロスプラットフォームポーティング {#4-cross-platform-porting}

RRT は、OSAL (オペレーティングシステムの動作層) と OSAL に基づいて書き換える OSAL の追加により強化され、Linux カーネルモードだけでなく、Linux のユーザーモードや RTOS (リアルタイムオペレーティングシステム) で実行できるようにしました。 現在、RV1103B/RV1126B では RRT の 2 つのインスタンスが 1 つ実行されると、カーネルモードの他のインスタンスが実行されます。 LINUX ユーザモードと RTOS の /dev/mpi/xxx 関連のノードを表示するには、コマンドダンプsys は元のコマンドにプレフィックスする必要があります。

```text
dumpsys cat /dev/mpi/valloc
dumpsys cat /dev/mpi/vsys
dumpsys cat /dev/mpi/vlog
dumpsys cat /dev/mpi/vrgn
```



## 5. .. クロスプラットフォームコミュニケーション {#5-cross---platform-communication}

複数のRTは、単一のSOCで実行できます。 モジュール開発者の通信コストを削減するために、RTRはクロスプラットフォームの相互運用性を実現しました。 具体的には、VALLOCモジュールは、クロスプラットフォームのBUFFERsの参照数を管理するために使用されます。VSYSモジュールは、クロス - プラットフォーム結合とBUFFERの転送を実装するために使用されています。 そのため、クロスプラットフォーム通信には前提条件があります。各プラットフォームのRRTは、物理メモリを介してBUFFERを共有することができます。 各SOCと各RRTに含まれているモジュールでサポートされているRRTは以下の通りです。

| SOC | RRT (Linuxカーネルモード) | RRT (Linuxユーザーモード) | RRT (rt - スレッド) |
| --- | --- | --- | --- |
| RV1106/RV1103 | VI / VPSS / VENC / AVS / VRGN / VALLOC / VSYS | サポートされていません | サポートされていません |
| RV1103B/RV1106B | VI / VPSS / VENC / AVS / VRGN / VALLOC / VSYS | VDEC / VO / VRGN / AI / AO / AENC / ADEC / AMIX / AF / TDE / VALLOC / VSYS / TDE | サポートされていません |
| RK3308 | サポートされていません | VALLOC / VSYS / VRGN / VDEC / AI / AO / ADEC / AENC / AMIX / AF / VO | サポートされていません |
| RK3506 | サポートされていません | VALLOC / VSYS / VRGN / VDEC / AI / AO / ADEC / AENC / AMIX / AF / VO / TDE | VALLOC / VSYS / VRGN / VDEC / AI / AO / ADEC / AENC / AMIX / AF / VO / TDE |
| RV1126B | VI / VPSS / VENC / AVS / VRGN / VALLC / VSYS / GDC / IVS | VI / VALLOC / VSYS / VRGN / VDEC / AI / AO / ADEC / AENC / AMIX / AF / VO / TDE | サポートされていません |

## 6. .. ヴァルーオ {#6-valloc}

メディアフレームワークのメモリアソテータは、メディアフレームワークが必要とするメモリを割り当て、管理する責任があります。 メモリのステータスを確認できます。



```text
cat /dev/mpi/valloc
```



詳細情報:

| アイテム | 説明 | 備考 |
| --- | --- | --- |
| モジュール | モジュール情報 | モジュール名 |
| バージョン | バージョン情報 | リポジトリ名: commit: バージョン番号 |
| ビルド | 情報の構築 | コンパイルと編集日 |
| mpi buf リスト | バッファリストの分離器 | BUFには以下の情報を掲載しています。 |
| buf_id | このプラットフォームのユニークなID | ハンドルに相当するMPI BUFを識別するために使用される。 同一のIDを、括弧内のIDでクロスプラットフォーム固有のIDとして表示します。 |
| プール | バッファプールID | mpi buf が属する buf プール -1 はプールを意味しません |
| リファレンス | MPI buf 利用回数 | 使用前に+1、-1使用後; カウントが0でプールがない場合、mpi bufは解放されます(中国語の単語; 英語は0はプールを意味しません) |
| ドマ | DMA buf の使用量 | 使用前に+1、使用後-1、0はdma_bufがリリースされることを意味します |
| 利用条件 | 参照数が非追加 - このRRT | ref を使うと == 0 で、この RRT がこの BUF を使用しないということを示します。 |
| ベースフッド | dma bufの基本的なfd | Linuxカーネルモードの RRT の場合、 basefd = -1 |
| ステータス | bufの現在の状態 | bit0: 1 - オブジェクトが登録されていることを示します。 0 - リソースがbit1: 1 - オブジェクトがアクセス可能であることを示しています。 0 - バリアフリービット2: 1 - オブジェクトが削除されたことを示します、 0 - 削除されていないビット3: 1 - オブジェクトが削除されることを許可されていないことを示します。 0 - 削除されるビット4: 1 - は、プライベートオブジェクト、 0 - パブリックオブジェクトビット5を示します。 1 - オブジェクトが削除されると、IDが保持されることを示します。 0 - 保持されていないbit6:1 - オブジェクトを監視できることを示します。 0 - bit7-9を監視できません: 保存ビット10:1 - BUFFERが削除されたbit11-31であることを示しています。予約 |
| サイズ | バッファサイズ | 単位:BYTE、0はそれが包装モードにあることを意味します |
| ハンドル | バッファハンドル | RV1106 では、それは物理的なアドレスです |
| ワダッバー | バーチャル・アドレス | RTOS バーチャルアドレス(物理アドレスと同じ) |
| パッドダー | 物理的な服 | ICバスの周辺アドレス |
| ミームタイプ | 記憶プールのタイプ | cma: 連続メモリ; システム: 非連続メモリ; memfd: Linux のユーザープロセス間の共有メモリ |
| 作成する | バッファ作成者 | BUFFERの配布を録音し、「削除」すると、このBUFFERのクリエイターが削除されたことを意味します。 |
| ユーザー | バッファーユーザ | 回転バッファは、現在のユーザが記録されます。また、回転バッファにPOOLが表示されるようになります。 |
| ツイート | メモリ総数 | 単位: BYTE |
| mpi プール リスト | バッファプールリストの分離器 | POOL に関する以下の情報 |
| パイド | グローバル固有のID | pool_id = ピイドは、このバグがこのポロに属していることを意味し |
| ノキド | 注文ID | ユーザモードからこのPOOLをインポートした場合、このIDはユーザーモードのPOOL IDです。 |
| ツイート | BUFFERSの総数 |  |

| アイテム | 説明 | 備考 |
| --- | --- | --- |
| 無料で無料 | バッファの残り数 | 現在、BUFFERs の取扱店がオープンしています。 |
| 分 | 最小残量 | -1 はフレームの損失を示します |
| サイズ | プールのビュッフェサイズ | BUFFERサイズは、この値よりも大きくなります。 |
| リファレンス | パワーアイドル BUF 液状透かし | MPI BUFは、そのREFCNTがこの値に下回り、等しい場合、アイドルと見なされます。 |
| ステータス | 現在のプールの状態 | bit0: 1-Indicates オブジェクトが登録され、 0-Resource が公開されます。1: 1-Indicates オブジェクトはアクセス可能で 0-Inaccessible bit2: 1-Indicates オブジェクトは削除され、 0-Not 削除された bit3: 1-Indicates オブジェクトは削除できません。 0-Deletion はビット4 を許可します: 1-Indicates a プライベートオブジェクト、 0-Public オブジェクト bit5: 1-Indicates は削除時に ID を保持します。 0-保持されていないbit6:監視のための1-Indicatesサポート、0-Not監視可能bit7-31:予約 |
| 作成する | プールクリエイター |  |
| ユーザー | プールユーザ |  |

## 7. . プロフィール {#7-vlog}

メディアフレームワークのLOGマネージャー。

### 7.1カーネルのログ {#71-kernel-log}



```text
cat /dev/mpi/vlog
```



### 7.2 モジュールのLOG出力レベルを設定する方法 {#72-how-to-set-the-log-output-level-of-the-module}

コマンド `echo module=level > /tmp/rt_log_level` は、モジュールの LOG 出力レベルを変更するために使われます。このコマンドは、同時にロックイトと ko に影響します。モジュール = すべての cmpi mb sys vdec venc rgn vpss vgs tde avs wbc vo vii aenc adec level=0,1,2,3,4,5,6; 2 は ERR (赤)、3 WRN (黄色) です。 4 インチ(緑)。

```text
echo module=level > /tmp/rt_log_level
```



### 7.3 SO LOGの出力パスとサイズを設定します {#73-set-the-output-path-and-size-of-so-log}



```text
echo rt_log_path=/tmp/rockit.log > /tmp/rt_log_level

echo rt_log_size=1024000 > /tmp/rt_log_level
```



### 7.4 クリアログ {#74-clear-log}



```text
echo 0 > /dev/mpi/vlog
```



## 8. . ヴィザース {#8-vsys}

メディア関係の結合のためのマネージャー、次のコマンドで現在の結合関係とフレームレート情報をチェックすることができます。

```text
cat /dev/mpi/vsys
```



| 作品紹介 | 説明 | 備考 |
| --- | --- | --- |
| モジュール | モジュール情報 | モジュール名 |
| バージョン | バージョン情報 | 倉庫名: commit: version Number |
| ビルド | 編集情報 | コンパイル日 |
| mpi ノードリスト | ノードリストの分割ライン | ノード関連情報は次のとおりです。 |
| id の | 独自のID | MPI ノードを識別するために使用される、HANDLE に相当する |
| 名前 | NODEを作成するために使用される装置の名前 | 複数のNODEは同じ名前を持つかもしれません |
| ハンドル | NODEのハンドル | ノード構造へのメモリポインタ |
| ニッド | Rockit カスタムID | ROCKIT管理NODEを容易にする注文のID |
| ユダヤ | データフローツリーノードID | このIDは、MPI BUFユーザ配列をクエリするために使われ、BUFの現在の所有者の決定を有効にします。 |
| リファレンス | 使用法の計算 | 使用前の+1、使用後の-1、0、リリース |
| infa_cnt | 受取フレームのカウント | 受信したフレームのノード数 |
| カルト | 受信フレームロスのカウント | 加工不能によるフレームロスや故障処理、フレームレートコントロールは、この範囲内では発生しません。 |
| フリル | 受領フレームレート | S の統計情報、設定はサポートされていません |
| ふるい | フレーム損失率の獲得 | 受動のfbaseフレームは、最初のフレームをとり、残りを失います |
| ウィックン | 受信ユーザキュー内のフレームの実際の数 | ユーザは、ユーザのキューサイズを深さでセットし、ユーザーが取得した後にリリースされていないフレームもカウントされます。 |
| 深さ: | 受信終了時のユーザキューの深さ | フロントエンドのBUFキューの合計サイズを超過することはできません。そうしないとフロントエンドがスタックされることがあります |
| タイムアウト | 受信終了時にユーザキューデータを取得するタイムアウト期間 | 単位: ms |
| onfa_cnt | 送信されたフレームのカウント | ノードの送信フレームの総数 |
| カルト | 送信されたフレームの損失の計算 | 加工不能によるフレームロスや故障処理、フレームレートコントロールは、この範囲内では発生しません。 |
| フリル | 送信フレーム率 | s の統計, 設定はサポートされていません |
| ふるい | 送信フレームの損失の比率 | fbaseフレームを送って、最初のフレームを送って、残りを失います |
| ウィックン | 送信ユーザキュー内のフレームの実際の数 | ユーザは、ユーザのキューサイズを深さでセットし、ユーザーが取得した後にリリースされていないフレームも含まれます。 |
| 深さ: | 送信終了時のユーザキューの深さ | フロントエンドのBUFキューの合計サイズを超過することはできません。そうしないとフロントエンドがスタックされることがあります |
| タイムアウト | 送信終了のタイムアウト期間で、ユーザキューデータを取得 | 単位: ms |
| アニメーション | 1フレームを受け取る時間 | ユニット:私たち |

| 作品紹介 | 説明 | 備考 |
| --- | --- | --- |
| otime の | 1フレームを送るために取られた時間 | ユニット:私たち |
| ステート | 現在のノードの状態 | bit0: 1-Indicates オブジェクトが登録され、 0-Resource が公開されます。1: 1-Indicates オブジェクトはアクセス可能で 0-Inaccessible bit2: 1-Indicates オブジェクトは削除され、 0-Not 削除された bit3: 1-Indicates オブジェクトは削除できません。 0- Deletion はビット4 を許可します: 1-Indicates a プライベートオブジェクト、 0-Public オブジェクト bit5: 1-Indicates は ID は削除時に保持されます。 0-保持されていないbit6:監視のための1-Indicatesサポート、0-Not監視ビット7-9:予約ビット10:1-削除プロセス... bit11: 1-修正BUF... bit12: 1-操作中... bit13: 1-前段階と結合する... bit14: 1-前段階と結合して自動操作... bit15-31:予約 |
| 次のノード | 新規ID | 1 NODE 結合の多数の NODEs を支えて下さい |
| mpi ノードフレーム制御 | ノードのフレームレート制御テーブル | NODEフレームレート制御に関する以下の情報です。 |
| id の | 独自のID | MPI ノードを識別するために使用される、HANDLE に相当する |
| 名前 | NODEを作成するために使用される装置の名前 | 複数のNODEは同じ名前を持つかもしれません |
| カレンダー | 損益テーブル | サイズはフレーム率を等しくします;nはnフレーム、0の低下フレーム(中国の源)を保持します。 英語では、0 が保持され、1 滴が保存されていると言います。SDK の検証は、 |
| mpi dev リスト | ROCKITデバイスリスト | 以下はデバイス情報です。 |
| id の | デバイスID | グローバル独自の識別子 |
| 名前 | デバイス名 | 装置の容易な差別のために使用される |
| ハンドル | デバイスハンドル | デバイスの構成のメモリアドレス |
| リファレンス | 参照のカウント | 各オープンハンドル参照ごとに1件ずつ増やしました。 |
| ノード | デバイス上のNODE | デバイス上のNODEをIDでリストする |

## 9. . VENC(ベック) {#9-venc}

パラメータのエンコーディングは、次のコマンドで取得できます。

```text
cat /proc/vcodec/enc/venc_info
```


### `venc thread status` {#venc-thread-status}

| パラメータ | 説明 |
| --- | --- |
| last_runing (EN:last_running) | 最近のスレッドが最も最近起きるときの時刻 |
| run_cnt | スレッドが実行した回数 |
| que_cnt | スレッドがトリガーされた回数 |

### `venc chn running status` {#venc-chn-running-status}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| 実行(EN:実行) | チャネルがアクティブかどうか |
| combo_run | JPEG とチャネル内のエンコーディングが有効であるかどうか |
| cfg_gap | チャンネル構成の登録時間消費(ms) |
| strm_cnt | チャネル内のキャッシュストリーム数 |
| strm_out | チャンネルでアプリケーションに送信されるストリームの数 |
| gap_time | チャンネルの最後の2つのエンコーディング開始時刻間のインターバル(ms) |
| cb_gap_time | JPEGと組み合わせたエンコーディング操作の2つの時間間隔 |
| last_cb_start | JPEG のコンビネーションが組み込まれた最新の開始時刻です。 |
| last_cb_end | JPEG のエンコーディングの最終最終時刻です。 |
| queue_size | チャネルのバッファのキューサイズ |
| pkt_total_cnt | チャンネル内のパケットの総数 |
| pkt_user_get | チャンネル内のアプリケーションで取得したパケット数 |
| pkt_user_put | チャンネル内のアプリケーションでリリースされたパケット数 |
| seq_user_get | 応用で取得した電流流のSeq |
| seq_user_put | 応用でリリースされた現在のストリームのSeq |
| seq_encoded | チャンネル内の現在のエンコードされたコンテンツのSeq |
| seq_encoding | 現在チャンネルでエンコードされているコンテンツのSeq |

### `venc chn attr 1` {#venc-chn-attr-1}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| 幅 | エンコーディングチャネルの幅 |
| 高さ | エンコーディングチャネルの高さ |
| タイプ | エンコーディングチャンネルタイプ |
| によってフレーム | フレームnでストリームIDを取得する: パッケージ(現在のサポートされていない)yで取得:フレームで取得 |
| 配列 | シーケンスID フレームで取得するフレームシーケンスIDで、パッケージで取得したときにパッケージシーケンスIDです。 |
| ゴプモデ | GOPモード |
| プリオ | チャンネル優先の値は |
| マックスワイド | エンコーディングチャネルの最大幅 |
| マックスハイト | 符号化チャネルの最大高さ |
| オンラインでの | ラップ スイッチを有効にします |
| 求人情報 | 再構築・環境が共有されているかどうか |

### `venc chn attr 2` {#venc-chn-attr-2}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| ヴェスト | エンコーディングを有効にするかどうか |
| エスケープFr | VENCフレームレート制御のソースコードフレームレート、つまり入力フレームレート |
| ターフラー | VENCフレームレート制御のターゲットフレーム率 |
| タイムレフ | VENC の開始の時間 |
| ピクセルFmt | 現行フレームのエンコーディングの形式 |
| リアルフップス | VENC の実質フレーム率 |
| 回転数 | VENC が回転可能かどうか |
| ミラー | VENC がミラーリング可能かどうか |

### `ring buf status` {#ring-buf-status}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| w_pos | コードストリームbufの書き込み位置 |
| r_pos | コードストリームbufの読み取り位置 |
| used_len | ストリームbufで使われるスペース |
| total_len | コードストリームの合計スペースサイズ buf |
| min_size | 1フレーム(中国語ソース、英語は最新)を割り当てるために必要な最小空きスペース |
| l_w_pos | 最終更新履歴書 |
| l_r_pos | 更新履歴 |
| max_use_len | コードストリームbufで使われる最大スペース |

### `hw status` {#hw-status}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| hw_run | 現在のチャンネルが実行中 |
| enc_status | 囲みの状態: 0: ENC_STATUS_CFG_IN、 1: ENC_STATUS_CFG_DONE、2: ENC_STATUS_START_IN、3: ENC_STATUS_START_DONE、4: ENC_STATUS_RUN_TASK_IN、5: ENC_STATUS_RUN_TASK_DONE、6: ENC_STATUS_INT_IN、7: ENC_STATUS_INT_DONE、8: ENC_STATUS_SLICE_INFO_IN、9: ENC_STATUS_SLICE_INFO_DONE |
| pkt_fail_cnt | 囲いリクエストパケットプールの失敗の時 |
| ring_fail_cnt | ストリームbufの割り当て障害のタイムズ |
| cfg_fail_cnt | ハードウェア構成情報障害の発生時間 |
| start_fail_cnt | ハードウェアエンコーディングの失敗を可能にする時間 |
| pkt_full_cnt | PACKETが100を超えるフレームドロップ数。 |

### `hw param` {#hw-param}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| qp_dlt_row_i | Iフレームの行レベルのQP調整の最大広さ値 |
| qp_dlt_row | P-frame の行レベルの QP 調整の最大広さ値 |
| qbias_en | バイアス調整スイッチ |
| qbias_i | Iブロックのバイアス値 |
| qbias_p | Pブロックのバイアス値 |
| flt_str_i | Iフレームのフィルタ強度 |
| flt_str_p | Pフレームのフィルタ強度 |
| thrd_i | Iフレーム用のブロックレベルのマディのしきいテーブル |
| thrd_p | Pフレーム用のブロックレベルのマディのしきいテーブル |
| step_i | Iフレーム用thrd_iに基づいたAQルックアップ用テーブル |
| step_p | Pフレーム用thrd_pに基づいたAQルックアップに使用されるテーブル |
| qbias_arr | バイアス構成 |
| aq_rnge_arr | AQ制約範囲の構成 |

### `fine tunning param` {#fine-tunning-param}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| scene_mode | シーンモード |
| md_swth_en | モーション静的なスイッチ |
| deblur_str | 破壊力強さ |
| atr_str | 反リングの強さ |
| atl_str | 反ラインの強さ |
| lambda_idx | Pフレームのランバダインデックス |
| lambda_i_idx | Iフレームのランバダインデックス |
| atf_str | 反明滅の強さ |
| static_frm_num | フレームの境界値がブロックの静止度を決定する |
| madp16_th | ブロックの静止のためのマッド16の境界 |
| skip16_wgt | Skip16 バイアスの増強効果 |
| skip32_wgt | Skip32 バイアスの増強効果 |
| lgt_chg_lvl | 照明変化によるシーンの最適化パラメータレベル |

### `venc roi attr` {#venc-roi-attr}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| ルーイ | ROIの指標 |
| x | 水平方向の座標を始動させる |
| y | 垂直方向の座標を始動 |
| w | ROIの幅 |
| h | ROIの高さ |
| クオリティ | ROIマクロブロックのQP値 |
| サインイン | ROI マクロブロックがイントラコーディングを強制的に行なっているかどうか |
| abs_qp | 絶対QPはスイッチを可能にします |

### `hw session infos` {#hw-session-infos}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| デバイス | デバイス名 |
| hw_running | ハードウェアの実行状態 |
| オンラインでの | ラップ スイッチを有効にします |
| wrap_ovfl | オーバーフローカウントをラップ |
| bs_ovfl | ストリームバッファのオーバーフローカウント |
| wrap_src_mis | ソースの不一致カウントをラップ |
| enc_err_cnt | エンコーダエラーカウント |
| enc_err_irq | エンコーダエラー時に、Interruptレジスタ値 |
| enc_err_st | エンコーダエラー時にステータスレジスタ値 |

### `bitstream buffer addr` {#bitstream-buffer-addr}

| パラメータ | 説明 |
| --- | --- |
| トップ | ストリームバッファスタックのトップ |
| ボット | ストリームバッファスタックの底 |
| ウィット | ストリームバッファのアドレスを書く |
| ドローム | ストリームバッファのアドレスを読みます |

### `h264e chn attr` {#h264e-chn-attr}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| 幅 | ピクセルの幅 |
| 高さ | ピクセルの高さ |
| プロフィール | 符号化チャネルのプロファイルベース:ベースラインMp:メインプロファイルHp:ハイプロファイル |

### `Syntax INFO1` {#syntax-info1}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| エスプレックスプレン | スライス分割を使用するかどうか |
| 分割モード | スライス分割モード1:バイト2で分割:マクロブロックで分割 |
| 液晶 | split_modeが異なる場合、スライスのサイズは、slice_sizeの意味は異なる |
| 逆レッシュ | Pフレームを有効にして、I マクロブロックをリフレッシュするかどうか |
| リフレッシュモード | 爽やかなIマクロブロックの行モード:列でリフレッシュ:列でリフレッシュ |
| リフレッシュナム | 各フレームにマクロブロックの行数や列数をリフレッシュ |

### `Syntax INFO2` {#syntax-info2}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| プロフィール | プロファイルタイプエンコーディングチャンネルベース:ベースラインMP:メインプロファイルHP:ハイプロファイル |
| カラダ | エントロピーエンコードモード、cavlcまたはcabac |
| トランス8 | トランス4x4モードのみの変換モードはデフォルトで有効です:trans8x8モードを有効にします |
| スケールモード | リストモードのスケーリング |
| プック | 構文要素の値は pic_order_cnt_type |
| アルファ | 構文要素の値は slice_alpha_c0_offset_div2 |
| ベータ | 構文要素の値は slice_beta_offset_div2 |

### `h265e chn attr` {#h265e-chn-attr}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| 幅 | ピクセルの幅 |
| 高さ | ピクセルの高さ |
| プロフィール | 主流のエンコーディングチャンネルのプロファイル:メインプロファイル |

### `Syntax INFO1` {#syntax-info1-1}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| エスプレックスプレン | スライス分割を使用するかどうか |
| 分割モード | スライス分割モード1:バイト2で分割:マクロブロックで分割 |
| 液晶 | split_modeが異なる場合、スライスのサイズは、slice_sizeの意味は異なる |
| 逆レッシュ | Pフレームを有効にして、I マクロブロックをリフレッシュするかどうか |
| リフレッシュモード | 爽やかなIマクロブロックの行モード:列でリフレッシュ:列でリフレッシュ |
| リフレッシュナム | 各フレームにマクロブロックの行数や列数をリフレッシュ |

### `Syntax INFO2` {#syntax-info2-1}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| ドブルケン | 構文要素の無視値 slice_deblocking_filter_disabled_flag |
| ツイート | 構文要素の値は slice_tc_offset_div2 |
| ベータ | 構文要素の値は slice_beta_offset_div2 |
| ソルマ | 構文要素の値は slice_sao_luma_flag |
| サオクロマ | 構文要素の値は slice_sao_chroma_flag |
| 吸湿器 | 構文要素の値は strong_intra_smoothing_enabled_flag |
| スケールモード | リストモードのスケーリング |
| テムフプエン | TMVP はスイッチを有効にします |

### `Trans Info` {#trans-info}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| CbQpoffset(シブキュープオフセット) | 構文要素の値は pps_cb_qp_offset |
| クリプフセット | 構文要素の値は pps_cr_qp_offset |

### `jpege chn attr` {#jpege-chn-attr}

| パラメータ | 説明 |
| --- | --- |
| ID | チャネルIDのエンコーディング |
| 幅 | ピクセルの画像幅 |
| 高さ | ピクセルのイメージの高さ |
| 定量化 | チャネルの量子化qp |
| qfactorの | チャネルで使用されるqfactor |
| qfmaxの特長 | チャネルで使われるqfactorの最大値 |
| qfminの | チャネルで使われるqfactorの最小値 |

### `RC base param1` {#rc-base-param1}

| パラメータ | 説明 |
| --- | --- |
| チャイド | チャネルIDのエンコーディング |
| ゴップ | 映像のグループをエンコーディング(GOP) |
| 統計情報 | 秒単位の率制御統計時間 |
| ヴィフラー | VI(動画入力)フレームレート |
| TrgFr(トゥルグファー) | ターゲットフレームレートのエンコーディング |
| ロードバンド | 速度制御モード(cbr/fixqp/vbr/avbr/smart) |
| Br(kbps) | ビットレート kbps |
| IQpの特長 | I-frame の QP、FixQp モードで有効 |
| プチ | P-frame の QP、FixQp モードで有効 |

### `RC base param2` {#rc-base-param2}

| パラメータ | 説明 |
| --- | --- |
| チャイド | チャネルIDのエンコーディング |
| ミンクップ | Pフレームの最小QP |
| マックスクプ | Pフレームの最大QP |
| ミンイクップ | Iフレームの最小QP |
| マックスIQp | Iフレームの最大QP |
| 有効化IDr | IDR はスイッチ Y を有効にします: 有効 N: 無効 |

### `RC run comm param1` {#rc-run-comm-param1}

| パラメータ | 説明 |
| --- | --- |
| チャイド | チャネルIDのエンコーディング |
| bLost | 瞬時のビットレートがセットの境界を超えたときにフレームをドロップするかどうか |
| 失われたThr | フレームの低下のしきい値 |
| 失われたFrmstr | フレームのドロップ回数の統計 |
| エントリー | エンコーディングフレーム間のギャップ |

### `RC run comm param2` {#rc-run-comm-param2}

| パラメータ | 説明 |
| --- | --- |
| チャイド | チャネルIDのエンコーディング |
| スペーサーフムモッド | 超大型フレーム処理モード |
| スペリフム | 超大型Iフレームの境界 |
| スペーサーファーム | 超大型Pフレームの境界 |
| RCPriority(リピオリティ) | 率制御優先ビットレート:ターゲットビットレート優先フレームビット:超サイズのフレーム境界優先 |

### `RC gop mode attr` {#rc-gop-mode-attr}

| パラメータ | 説明 |
| --- | --- |
| チャイド | チャネルIDのエンコーディング |
| ゴップモード | gop_modeのタイプ |
| イルミネーション | IPフレームのQpデルタ値。 SmartPモードでは、BgフレームとP-フレームのQp Delta値を表示します。 範囲: [-10, 30] |
| ビッグ・インターバル | 特別なPフレームの範囲の間隔:Gopとより少しまたは等しい |
| ヴィクプデルタ | 仮想IフレームとPフレームのQpデルタ値範囲: [-10, 30] |

### `RC run vbr common param` {#rc-run-vbr-common-param}

| パラメータ | 説明 |
| --- | --- |
| チャイド | チャネルIDのエンコーディング |
| チャグプ | VBR QP調整の開始時のビットレートの比率は、最大ビットレートです。 ビットレート/max_bitrate * 100 で計算される値 |
| ミネアプロップ | IPフレームビットレートの最小比率。 範囲: [1,100]. デフォルト値: 1 |
| MaxIpropの特長 | IPフレームビットレートの最大比率。 範囲: [MinIprop, 100]. デフォルト値: 100 |
| マックスクプ | Pフレームの最大QP値。 範囲: [0, 51]. デフォルト値: 51 |
| ミンクップ | Pフレームの最小QP値。 範囲: [0, MaxQp]. デフォルト値: 24 |
| マックスIQp | Iフレームの最大QP値。 範囲: [0, 51]. デフォルト値: 51 |
| ミンイクップ | Iフレームの最小QP値。 範囲: [0, MaxIQp]. デフォルト値: 24 |
| フラムマックスQp | フレームレベルのPフレームの最大QP |
| フラムミンクップ | フレームレベルでのP-フレームの最小QP |
| フラムマックスIQp | フレームレベルでIフレームの最大QP |
| フラムミンIQp | フレームレベルでIフレームの最小QP |
| MaxReEncTimesの特長 | フレームごとの再エンコーディングの時間の数。 0 は再符号化を行わないことを意味します。 範囲: [0, 3] デフォルト値: 1 |

### `RC run cbr param` {#rc-run-cbr-param}

| パラメータ | 説明 |
| --- | --- |
| チャイド | チャネルIDのエンコーディング |
| ミネアプロップ | IPフレームの最小比率。 範囲: [1, 100] |
| MaxIpropの特長 | IPフレームの最大比率。 範囲: [MinIprop, 100] |
| マックスクプ | 質を締め金で止めるのに使用されるPフレームの最高QP。 範囲: [0, 51] |
| ミンクップ | ビットレートの変動を締め金で止めるために使用されるPフレームの最低QP。 範囲: [0, MaxQp] |
| マックスIQp | Iフレームの最小数を制御するために使用されるIフレームの最大QP。 範囲: [0, 51] |
| ミンイクップ | Iフレームの最小QPは、Iフレームの最大ビット数を制御するために使用されます。 範囲: [0, MaxIQp] |
| フラムマックスQp | フレームレベルのPフレームの最大QP |
| フラムミンクップ | フレームレベルでのP-フレームの最小QP |
| フラムマックスIQp | フレームレベルでIフレームの最大QP |
| フラムミンIQp | フレームレベルでIフレームの最小QP |
| MaxReEncTimesの特長 | フレームごとの再エンコーディングの時間の数。 0 は再符号化を行わないことを意味します。 範囲: [0, 3] |

### `RC run avbr param` {#rc-run-avbr-param}

| パラメータ | 説明 |
| --- | --- |
| チャイド | チャネルIDのエンコーディング |
| マックススティルQP | 最高の静止したQP |
| モーションセンシー | モーション感度 |
| ミンパーセント | 最小限の静的割合 |

### `RC HierarchicalQp INFO` {#rc-hierarchicalqp-info}

| パラメータ | 説明 |
| --- | --- |
| チャイド | チャネルIDのエンコーディング |
| bEnable | レイヤーされたQPが有効になっているかどうか |
| フレームNum[0] | 層1のQPのフレームの数 |
| フレームNum[1] | 層2のQPのフレームの数 |
| フレームNum[2] | 層3のQPのフレームの数 |
| フレームNum[3] | 層4のQPのフレームの数 |
| デルタ[0] | レイヤー1のフレームのQpDelta |
| デルタ[1] | レイヤー2のフレームのQpDelta |
| デルタ[2] | レイヤー3のフレームのQpDelta |
| QpDelta[3] | レイヤー4のフレームのQpDelta |

RC debreath_effect インフォメーション

| パラメータ | 説明 |
| --- | --- |
| チャイド | チャネルIDのエンコーディング |
| bEnable | 呼吸除去を有効にするかどうか |
| 強み0 | 息の取り外しの強さ 0 |
| ドブレースEfctCnt | 映像に適用される呼吸除去の時 |

RCランCBR/VBR情報1

| パラメータ | 説明 |
| --- | --- |
| チャイド | チャネルIDのエンコーディング |
| InsBr(kbps) の特長 | kbps の即時ビットレート |
| サインイン | 瞬間フレーム率 |
| ワットL | ビットレートのしきい値 |
| CfgBt(kb) の仕様 | kb の前のフレームのターゲット サイズ |
| RealBt(kb) の仕様 | kbの前のフレームの実際のサイズ |
| プレパティオ | IフレームとPフレームの平均サイズ間の比率 |
| スタートQp | QP の開始 |
| ミンクップ | 最小QP |
| マックスクプ | 最高QP |

### `mpp_packet pool` {#mpp_packet-pool}

| パラメータ | 説明 |
| --- | --- |
| unused_cnt | 未使用パケット数 |
| used_cnt | 使用中のパケット数 |
| total_cnt | パケットの総数 |
| max_cnt | パケットの最大数 |

### `mpp_buffer pool` {#mpp_buffer-pool}

| パラメータ | 説明 |
| --- | --- |
| unused_cnt | 未使用バッファの数 |
| used_cnt | 使用中のバッファの数 |
| total_cnt | バッファの総数 |
| max_cnt | バッファの最大数 |

### `mpp_frame pool` {#mpp_frame-pool}

| パラメータ | 説明 |
| --- | --- |
| unused_cnt | 未使用フレーム数 |
| used_cnt | ご使用中のフレーム数 |
| total_cnt | フレームの総数 |
| max_cnt | フレームの最大数 |

## 日 時 venc_infoとrockit API間のマッピングの関係 {#10-mapping-relationship-between-venc_info-and-rockit-api}

venc_infoは、カーネルが印刷するエンコーダ構成パラメータです。現在、RV1103B/RV1106BとRV1103/RV1106のみがサポートされています。この章は主に主要な構成に焦点を当て、主観的な効果と客観的な圧縮関連の設定を強調しています。

| venc_info | ロケット api | Rockit api メンバー | 注意: |
| --- | --- | --- | --- |
| qbias_en qbias_i qbias_p | RK_MPI_VENC_SetH264Qbias RK_MPI_VENC_SetH265Qbias | bEnable u32QbiasI u32QbiasP | RV1103/RV1106は、RV1103B/RV1106Bはサポートされていません |
| qbias_en qbias_arr[18] | RK_MPI_VENC_SetH264Qbias2 RK_MPI_VENC_SetH265Qbias2 | bEnable u32Qbias2[18] | RV1103/RV1106はサポートしませんでした、RV1103B/RV1106Bのアップグレード版 |
| StartQp MaxQp MinQp MaxIQp MinIQp IpQpDelta MaxReEncTimes FrmMaxQp FrmMinQp FrmMaxIQp FrmMinIQp FrmMinIQp md_switch_qp | RK_MPI_VENC_SetRcParam | s32FirstFrameStartQp u32MaxQp u32MinQp u32MaxIQp u32MinIQp s32DeltIpQp s32MaxReEncodeTimes u32FrmMaxQp u32FrmMinQp u32FrmMaxIQp u32FrmMinIQp u32モーションスタティックスイッチFrmQp | 初期 QP、ブロック レベル QP、ライン レベルの QP 構成、フレーム レベル QP、再エンコードの数 |
| thrd_i[16] thrd_p[16] step_i[16] step_p[16] qp_dlt_row_i qp_dlt_row | RK_MPI_VENC_SetRcParam2 | u32ThrdI[16] u32ThrdP[16] s32AqStepI[16] s32AqStepP[16] u32RowQpDelta u32RowIQpDelta | AQパラメーター、ラインレベルQP調整 |
| aq_rnge_arr[10] | RK_MPI_VENC_SetRcParam3 | u32AqRange[10] の | RV1103/RV1106はサポートしませんでした、RV1103B/RV1106Bのアップグレード版 |
| scene_mode | RK_MPI_VENC_SetSceneMode | enSceneMode | シーンモード |
| flt_str_i flt_str_p | RK_MPI_VENC_SetFilter | u32StrengthI u32StrengthP | フィルター強度 |
| md_swth_en | RK_MPI_VENC_EnableMotionStaticSwitch | bEnable | 静的スケーン動作を極端にビットレート可能(モーション/静的スイッチ) |
| deblur_str | RK_MPI_VENC_SetMotionDeblurStrength | u32Strengthの特長 | トレイル/モーションブールを取除いて下さい |
| atr_str | RK_MPI_VENC_SetAntiRing | u32AntiRingの特長 | 反リングの強さ |
| atl_str | RK_MPI_VENC_SetAntiLine | u32AntiLineの特長 | 反ラインの強さ |
| atf_str | RK_MPI_VENC_SetAntiFlick | u32AntiFlickの特長 | ノイズジッタ/クローリング(アンチフリッカー)を除去 |
| lambda_i_idx lambda_idx | RK_MPI_VENC_SetLambda | u32LambdaI u32LambdaI u32Lambda の | ラムダ構成 |
| static_frm_num madp16_th skip16_wgt skip32_wgt | RK_MPI_VENC_SetStaticWeight | u32FrmNum u32Madp16Th u32Skip16Weight u32Skip32Weight | 静的シーンは傾向をスキップします |

| venc_info | ロケット api | Rockit api メンバー | 注意: |
| --- | --- | --- | --- |
| lgt_chg_lvl | RK_MPI_VENC_SetLightChange | u32Level(u32Level)の特長 | RV1103/RV1106はサポートしませんでした、RV1103B/RV1106Bは支えられました |
| DblkEnアルファベータ | RK_MPI_VENC_SetH264Dblk | disable_deblocking_filter_idc slice_alpha_c0_offset_div2 slice_beta_offset_div2 | H.264 のデブロック フィルター |
| DblkEn Tc ベータ | RK_MPI_VENC_SetH265Dblk | slice_deblocking_filter_disabled_flag slice_tc_offset_div2 slice_beta_offset_div2 | H.265 のデブロック フィルター |
| ソルマサオクロマ | RK_MPI_VENC_SetH265Sao | slice_sao_luma_flag slice_sao_chroma_flag | H.265 SAOパラメータ |
| 吸湿器 | RK_MPI_VENC_SetH265PredUnit | strong_intra_smoothing_enabled_flag | H.265 のフレームの強いろ過 |
| テムフプエン | RK_MPI_VENC_EnableTmvp | bEnable | H.265 TMVPスイッチ |
| StatTm GopModeのGop | RK_MPI_VENC_SetChnAttr | u32StatTime enGopMode u32Gopの | 速度制御統計時間、GOPモード、GOPの長さ |
| スケールオフモード CbQpオフセット CrQpOffset | RK_MPI_VENC_SetH265Trans | bScalingListEnabled cb_qp_offset cr_qp_offset | H.265定量化パラメータ |
| trans8 スケールリングモード CbQpオフセット CrQpOffset | RK_MPI_VENC_SetH264Trans | u32TransMode bScalingListValid chroma_qp_index_offset | H.264のCbQpOffsetおよびCrQpOffsetはchroma_qp_index_offsetを再使用します |
| RcMode MinBr (kbps) MaxBr (kbps) | RK_MPI_VENC_SetChnAttr RK_MPI_VENC_EnableSvc | enRcMode u32MinBitRate u32MaxBitRate | enRcModeをVBRに設定し、u32MinBitRateとu32MaxBitRateを設定し、SVCがスマートモードをトリガーすることを可能にします。 |
| bEnableの強さ0 | RK_MPI_VENC_SetDeBreathEffect | bEnable s32Strength0の特長 | 分解パラメータ |
| cu_dqp | RK_MPI_VENC_SetH265CuDqp | u32CuDqpの | H.265 diff_cu_qp_delta_depth |

## 11.11.11 IVSの特長 {#11-ivs}

インテリジェントなビデオ監視パラメータは、次のコマンドでアクセスすることができます。

```text
cat /proc/vcodec/ivs/ivs_info
```


### `ivs channel attr` {#ivs-channel-attr}

| パラメータ | 説明 |
| --- | --- |
| ID | 理性的なビデオ監視チャネルID |
| 幅 | チャネルの幅 |
| 高さ | チャネルの高さ |
| smear_en | smear はスイッチを有効にします |
| weightp_en | 重量pの enbale スイッチ |
| max_width | 最高のチャネルの幅 |
| max_height | 最高のチャネルの高さ |
| md_en | モーション検出機能によりスイッチが有効 |
| od_en | 閉塞検知機能によりスイッチがOFF |

### `ivs common cfg` {#ivs-common-cfg}

| パラメータ | 説明 |
| --- | --- |
| ID | 理性的なビデオ監視チャネルID |
| フィードバック | 映像形式タイプ |
| frm_acc_intval | フレーム蓄積間隔 |
| frm_acc_gop | フレーム蓄積GOP |

### `ivs md cfg` {#ivs-md-cfg}

| パラメータ | 説明 |
| --- | --- |
| ID | 理性的なビデオ監視チャネルID |
| switch_sad | モーション検出SADモード:0 - 平均補償の前にSAD。 1 - 平均補正SAD;2 - 最小2; 3 - 2の最大 |
| thres_sad | 4x4ブロックレベルのモーションSADのしきい値 |
| thres_move | 8x8ブロックモーションジャッジしきい値 |
| night_mode | ナイトモードはスイッチを可能にします |
| filter_sw | フライングカニフィルターにより、スイッチが有効 |
| thres_dust_mv | 8x8ブロック周囲の8x8ブロックの現在の8x8ブロックの周りに飛んでいるカニの境界の数 |
| thres_dust_blk | 飛んでいるカニの境界は、4x4ブロックで構成される現在の8x8ブロック内のブロックをブロックします |
| thres_dust_chng | 発光の閾値は、現在の8x8ブロックと前のフレーム位置で対応するブロックの違いを意味します。 |

### `ivs od cfg` {#ivs-od-cfg}

| パラメータ | 説明 |
| --- | --- |
| ID | 理性的なビデオ監視チャネルID |
| thres_complex | 閉塞検出における複雑な閾値 |
| thres_complex_cnt | occlusion 検出における複雑なしきい値カウント |
| thres_sad | SADのしきい値 |

## 日 時 プラモデル {#12-vrgn}

メディアフレームワークのRGNマネージャー。 現在の RGN 情報を参照するには、次のコマンドを使用します。

```text
cat /dev/mpi/vrgn
```



| アイテム | 説明 | 備考 |
| --- | --- | --- |
| モジュール | モジュール情報 | モジュール名 |
| バージョン | バージョン情報 | リポジトリ名: commit: バージョン番号 |
| ビルド | 情報の構築 | コンパイル - コンパイル日 |
| rgn リスト | RGNリストセパレータ | 以下は、RGN関連情報です。 |
| ハンドル | RGNハンドル | RGNを識別するのに使用される |
| 型 号 | RGNタイプ | RGNタイプを識別するために使用される: OVERLAY、カバー、MOSAIC |
| 幅 | RGNエリア幅 |  |
| ヒーグス(EN:高さ) | RGNエリア高さ |  |
| フォーマット | RGNエリアフォーマット | OVERLAY と COVER の型は有効で、"-1" は入力タイプがサポートされていないことを示します。 |
| buf_id | 現在、RGN 用のバッファ ID を使用 | オーバーレイタイプ、他のタイプのための "-1" に有効 |
| リファレンス | MPI バッファ使用量 |  |
| channel_num | RGN の添付数 | RGN ATTACHチャンネル(モジュール) |
| node_rgn リスト | node_rgn リストの区切り文字 | 以下はNODE_RGN関連情報です。 |
| id の | ノードのユニークなID | MPI ノードを識別するために使用される |
| 名前 | ノードを作成するデバイス名 | 複数のノードは同じ名前で指定できます |
| h | RGNハンドル | ハンドルに似ているRGNを識別するのに使用される |
| x | RGNエリア×座標 | RGNの開始位置のXオフセット |
| y | RGNエリアY座標 | RGNの開始位置のYオフセット |
| h x y | RGNエリア位置情報 | RGNの位置を識別するh、x、y値のグループ。 団体合計8グループです。 |

## 日 時 プラダ {#13-vrga}

ロックイトのRGAドライバーマネージャー。 RGA NODEの現在のステータスを確認するには、次のコマンドを使用します。

```text
cat /dev/mpi/vrga
```



| アイテム | 説明 | 備考 |
| --- | --- | --- |
| id の | 独自のID | MPI ノードを識別するために使用される、HANDLE と同等の |
| 名前 | NODE の作成のためのデバイス名 | 複数のNODEは同じ名前を持つかもしれません |
| ctx | rgaノードの制御ハンドル | バーチャルアドレス 問題が発生したか確認するためにLOGと比較することができます |
| ニッド | Rockit のカスタム ID | ロックイトがNODEを管理するのを容易にする注文のID、 |
| リファレンス | 使用法の計算 | 使用する前に1つを追加し、使用後に1つを割り込みます。 0 の場合、それを解放して下さい |
| バイパス | バイパスフラグ | 1 は、RGA ノードが処理を実行せず、直接データを通過しないことを示します。 |
| キャスト | CROPパラメータ設定のカウント | CROP パラメータキューのキューを入力する位置 |
| ノルト | CROPパラメータの取得回数 | CROP パラメータキューのキューを終了する位置 |
| ssntの | SCALLパラメータ設定のカウント | SCALLパラメーターキューのキューを入力する位置 |
| サインイン | SCALLパラメータの取得回数 | SCALLパラメーターキューのキューを終了する位置 |
| 型 号 | RGAタスクの種類 | 0: 全般、1: OSD |
| 郵便番号 | 出力幅 | 出力イメージの実際の幅 |
| ヒュア | 出力高さ | 出力イメージの実際の高さ |
| 郵便番号 | 出力メモリ幅 | メモリアライメントに用いられる出力画像で占めるメモリ幅。 |
| svheight(スバルト) | 出力記憶高さ | メモリアライメントに使用される出力画像で占めるメモリ高。 |
| sfmt の | 出力イメージのフォーマット | 詳細情報を参照してください。: rk_comm_video.h |
| センカルブ | クロッピング機能 フラグ | 1: 入力ソースでクロッピングが行われることを指示します |
| ソリューション | パラメータをパーセンテージとしてクロップ | 1: パーセンテージを指す。 0: 絶対座標。 |
| プレックス | クロッピングエリアのX座標 | 座標 = 1: パーセンテージを示すとき。 座標 = 0: 絶対座標。 |
| サイポス | Y クロッピングエリアの座標 | 座標 = 1: パーセンテージを示すとき。 座標 = 0: 絶対座標。 |
| 所在地:東京都 | 作物の区域の幅 | 座標 = 1: パーセンテージを示すとき。 座標 = 0: 絶対幅。 |
| チャウト | 作物の区域の高さ | 座標 = 1: パーセンテージを示すとき。 座標 = 0: 絶対高さ。 |
| 求人情報 | 現職のNODE下での求人 | ID のフォームに現行の NODE で処理されていないジョブをリストします。 |

## ソースの矛盾と検証ノート {#source-discrepancies-and-verification-notes}

- ソースの状態 V2.28.0 と 2025-04-27 の両方。 中国語は`memtype`と`nkid`を追加します。両方のフィールドはすべての言語に含まれています。 ページのカウントだけでは鮮度が確立されない。
- VSYS `table`:中国はサイズがフレーム率である、nはnフレームおよび0の低下フレームを保持していると言います。 英語は0が保持され、1滴を占めると言う。 体は中国ベースラインを使用しています。この矛盾はSDKに対してチェックする必要があります。
- `isp_max_h`は入力高さとして定義されますが、両方のソースは「クロップ後の幅」と言う。 寸法をサイレントに変えるのではなくSDKの実装と元の診断を確認してください。
- RV1126Bカーネルモジュールは、`VALLC` のスペルをリストします。 `cenalbe`、`SCALL` と `RK_MPI_SYS_RelasePhyMemory` は、ソースのスペルを保持しています。 中国語 `last_runing`、`runing` および `heigth` は英語 `last_running`、`running` および `height` に対応します。 両方の綴りは関連分野で示されます。
- どちらのAPIテーブルも`qp_dlt_row_i`を`u32RowQpDelta`と`qp_dlt_row`から`u32RowIQpDelta`にマップします。 彼らの明白なI/Pは矛盾するかもしれません;マッピングはスワップされていない。
- 中国語は`mpp_packet pool`および`mpp_buffer pool`のテーブルを分けました;英語は`mpp_buffer pool`両方を呼び出します。 中国のキャプションは、ここに使われています。パケット、バッファ、フレームテーブルはすべて保持されます。
- 英語では、VRGN `h x y`の「8グループ合計」を追加し、すべての言語で保持されます。 中国語がフレーム数を指定すると、`wcnt`をフレームレートで呼び出します。中国語は使われています。 `min_size`では、中国語は、英語が最新と述べながら1フレームを割り当てる最小空きスペースを指定します。中国の意味は使われています。
- 英語のWarpは中国語に従って包むように解釈されます;識別子は変更されません。 ROIマクロブロック、平均コンペンスSAD、非常に低ビットレート静的シーン操作、除去とノイズジッタ/クロールの追跡に関する中国情報も保持されます。

{% endraw %}
