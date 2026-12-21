---
title: Rockchipアンチコピーボード:低・中・高レベルのソリューション
description: Rockchipアンチコピーボード:低・中・高レベルのソリューション — V1.2.0
translation_key: 141-rockchip-anti-copy-board
slug: 141-rockchip-anti-copy-board
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: production
products: []
tags:
- ArmSoM
- Rockchip
- OTP
- TEE
- セキュリティー
excerpt: Rockchipアンチコピーボード:低・中・高レベルのソリューション — V1.2.0
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

中国と英語のV1.2.0オリジナル(それぞれ17ページ)から完全な技術コンテンツ。このArmSoMプラットフォームリファレンスでは、SoC OTP / TEEの機能をチェックし、U-Boot、rk_tee_user、SDK / BSPにマッチングする必要があります。ユニバーサルカーネルバージョンが指定されず、すべてのArmSoMボードにはサポートされません。プラットフォームはソリューションごとにリストされています。ArmSoMハードウェアの検証は行われていません。コマンドと出力はベンダーの例です。

> OTPプログラミングとキーロックは不可逆的である可能性があります。エラーはブートを防ぐか、データが回復できないようにすることができます。 出版物は実行する権限ではありません。 専用のテストボードで検証し、鍵管理、回復および生産手順を準備します。 プログラミング、ロックまたはセキュリティ設定コマンドが実行されていない。 ソース§4.4導入は、ハイレベルな章にあるが中級レベルと言う; このソースの問題は保持されます。 英語PDFのツールスクリーンショットには中国語UIラベルも含まれています。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipU-Boot](https://github.com/rockchip-linux/u-boot)

## 1 概要 {#1-overview}

Rockchipチップは、顧客ファームウェア、プライベートデータ、コアコードを保護するために、コピーボードの防止技術を提供します。これにより、ファームウェア/プライベートデータおよび関連する商業損失の不正なコピーと使用を防止します。 3つのソリューションは、低レベル、中級、高レベルの3つのソリューションが記述されています。 顧客は、いずれかを選択することができます。

## 2 低レベルのソリューション {#2-low-level-solution}

### 2.1 原則 {#21-principle}

Rockchip は、製造中に各チップ OTP に独自の CPUID をプログラムします。 CPUID を読み、ベンダーのストレージに保存できる ENC-CPUID を取得するための対称キーで暗号化します。 起動後、ベンダーのストレージから ENC-CPUID を読み込み、それを DEC-CPUID に復号化し、CPUID と比較します。 不当なデバイスが、コピーを防ぐために再起動されます。

![図1: テクニカル・ダイアグラム/ツールのスクリーンショット、英語ソースページ4](/docs/rockchip-anti-copy-board/assets/en-p004-figure-01.webp)

*図1:技術的な図/ツールスクリーンショット、英語ソースページ4 *

セキュリティはキーを保護することに依存します。 直接コードでプレーンテキストキーを埋め込むことを避けてください。 ソースは、分解ベースの回復を困難にするために埋め込む前にそれを難読することを勧めます。 ENC-CPUIDはベンダーストレージに横たわっています。 フラッシュの消去は、パーティションをクリアし、ENC-CPUIDを失うので、消去後に再びプログラムする必要があります。

### 2.2 サポートされているプラットフォーム {#22-supported-platforms}

ソースは、オンチップのOTP対応プラットフォームがこのソリューションをサポートすることを述べています。 /sys/bus/nvmem/devices/rockchip-otp0/nvmem: ノードの存在は、サポートのためのソースの基準です。

### 2.3 使用手順 {#23-usage-steps}

低レベルのソリューションのためのステップ:

1. 秘密の対称キーを生成し、OTP から CPUID を読み、キーと AES を使用して CPUID を暗号化して ENC-CPUID を取得。

2. ベンダーのストレージにENC-CPUIDを書きます。キーを難読化して、アプリケーションコードの難読化キーを埋め込む。

3. 実行時に、アプリケーションはベンダーストレージからENC-CPUIDを読み、キーをDEC-CPUIDに復号化し、CPUIDを読み込む。

4. DEC-CPUIDとCPUIDを比較します。結果によっては、通常の実行を続けたり、すぐに再起動したりします。

### 2.4 完全なフローチャート {#24-complete-flowchart}

低レベルのソリューションの完全なフローチャート:

![図2: テクニカル・ダイアグラム/ツールのスクリーンショット、英語のソース・ページ6](/docs/rockchip-anti-copy-board/assets/en-p006-figure-01.webp)

*図2:テクニカル・ダイアグラム/ツールスクリーンショット、英語ソースページ6*

### 2.5 参考例 {#25-reference-example}

1. BoardProofToolを使用してENC-CPUIDをプログラムします。 パワーオンの回復を保ち、ローダーモードに入ります。 low.bin を作成し、16バイトのキーを16バイトのキーで編集します。 BoardProofTool.exeを開き、キーセレクター(密钥)をクリックし、low.binを選択し、実行(执行)をクリックします。

![図3: テクニカル図/ツールスクリーンショット、英語ソースページ7](/docs/rockchip-anti-copy-board/assets/en-p007-figure-01.webp)

*図3:技術的な図/ツールスクリーンショット、英語ソースページ7*

BoardProofToolはU-Bootを呼び出す rkusb_do_read_otp CPUID を読み込み、自動的に暗号化して ENC-CPUID に、U-Boot を呼び出す vendor_storage_write ENC-CPUID を貯えるため。

2. ユーザスペースからrk_anti_copy_boardでENC-CPUIDをプログラムします。 ソースは、rk_tee_user/v2/host/rk_anti_copy_board にあります。 Android ビルドコマンド:

```text
cd /home1/xxxx/rk_android_13
source build/envsetup.sh
lunch rk3568_t-userdebug
cd /home1/xxxx/rk_android_13/external/rk_tee_user/v2
./build.sh ta
mm

//copy to device
adb push Y:\rk_android_13\out\target\product\rk3568_t\vendor\bin\rk_anti_copy_board /vendor/bin
```

Linux ビルドコマンド:

```text
cd /home1/xxxx/rk_px30_linux/external/security/rk_tee_user/v2
rm -rf out/
./build.sh 6432

//copy to device
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\rk_anti_copy_board\rk_anti_copy_board /usr/bin
```

コマンドをテスト:

```text
root@RK3588:/# rk_anti_copy_board low_gen
generate enc_cpuid success!
```

3. rk_anti_copy_board でユーザスペースからデバイス認証を検証します。 コマンドをテスト:

```text
root@RK3588:/# rk_anti_copy_board low_verify
verify success!
```

## 3 ミッドレベルソリューション {#3-mid-level-solution}

### 3.1 原則 {#31-principle}

OTPは、顧客コピーデータのスペースを保有しています。個人データとMACを生成し、MAC = func(DATA) のような機能ファンクを選択します。プログラムデータからOTPに組み込まれ、信頼できるアプリケーション(TA) コードでMACを埋め込む。起動後、TAをONPからデータを読み、選択した関係を観察するかどうかを確認します。不正なデバイスを示し、再起動をトリガーします。

![図4: テクニカル図/ツールスクリーンショット、英語ソースページ8](/docs/rockchip-anti-copy-board/assets/en-p008-figure-01.webp)

*図4:技術的な図/ツールのスクリーンショット、英語のソースページ8*

セキュリティーは、データの保護に依存します。カーネルは読み込めません。信頼できるアプリケーションのみが使用できます。Rockchip_Developer_Guide_TEE_SDK_CN.mdのTA署名の章に従って、TAを独自のキーで署名して、無許可のTAがデータを漏洩しないようにします。

### 3.2 サポートされているプラットフォーム {#32-supported-platforms}

RV1109, RV1126, RK3566, RK3568, RK3588, RK3528, RK3562, RV1106, RK3576, RV1103B, RK3506, RV1126B

### 3.3 使用手順 {#33-usage-steps}

中レベルのソリューションのステップ:

1. 個人データの生成、ファンクを選択してMAC = func(DATA)を計算します。

2. データをOTPにプログラムし、TAを開発し、MACを組み込む。

3. 実行中のアプリはTAを呼び出します。TAはOTPからデータを読み込み、MACに対するデータをチェックし、マッチ結果を返します。

4. マッチ結果に応じて、アプリが正常に動作するか、またはすぐに再起動します。

### 3.4 フローチャートの完全化 {#34-complete-flowchart}

中レベルのソリューションの完全なフローチャート:

![図5: テクニカル図/ツールスクリーンショット、英語ソースページ10](/docs/rockchip-anti-copy-board/assets/en-p010-figure-01.webp)

*図5:技術的な図/ツールのスクリーンショット、英語のソースページ10*

### 3.5 参考例 {#35-reference-example}

1. ボードプロファイツールでデータをOTPにプログラムする。 パワーオンの回復を積込み機に入るために握って下さい。 16バイトのプライベートコピーデータを含んだ六角エディタでmid.binを作成します。 BoardProofTool.exe でデータファイル(数据)を選択し、実行します(执行)。 OTPは1回プログラム可能で、各デバイスに一度だけ書かれたこのプライベートデータが保存できます。

![図6: テクニカル図/ツールスクリーンショット、英語のソースページ11](/docs/rockchip-anti-copy-board/assets/en-p011-figure-01.webp)

*図6:技術的な図/ツールのスクリーンショット、英語のソースページ11*

2. rk_anti_copy_board でユーザースペースから OTP にデータデータをプログラムします。 ソースは、rk_tee_user/v2/host/rk_anti_copy_board にあります。 Android ビルドコマンド:

```text
cd /home1/xxxx/rk_android_13
source build/envsetup.sh
lunch rk3568_t-userdebug
cd /home1/xxxx/rk_android_13/external/rk_tee_user/v2
./build.sh ta
mm

//copy to device
adb push Y:\rk_android_13\hardware\rockchip\optee\v2\arm64\libteec.so /vendor/lib64
adb push Y:\rk_android_13\hardware\rockchip\optee\v2\arm64\tee-supplicant /vendor/bin
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\rk_anti_copy_board\3d4fc699-2065-7bb9-33c7-b6529b43c91a.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\out\target\product\rk3568_t\vendor\bin\rk_anti_copy_board /vendor/bin
```

Linux ビルドコマンド:

```text
cd /home1/xxxx/rk_px30_linux/external/security/rk_tee_user/v2
rm -rf out/
./build.sh 6432

//copy to device
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\libteec.so.1 /lib64
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\tee-supplicant /usr/bin
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\rk_anti_copy_board\3d4fc699-2065-7bb9-33c7-b6529b43c91a.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\rk_anti_copy_board\rk_anti_copy_board /usr/bin
```

コマンドをテスト:

```text
root@RK3588:/# rk_anti_copy_board mid_gen
save data into OTP success!
```

3. rk_anti_copy_board でユーザスペースからデバイス認証を検証します。 コマンドをテスト:

```text
root@RK3588:/# tee-supplicant &
root@RK3588:/# rk_anti_copy_board mid_verify
I/TA: Hello!
I/TA: verify success!
I/TA: Goodbye!
```

## 4 レベルの高い解決 {#4-high-level-solution}

### 4.1 原則 {#41-principle}

OTPは、顧客専用の鍵のスペースを保有しています。 Rockchip_Developer_Guide_OTP_CN.md の OEM 暗号キーを参照してください。このソリューションは、工場生産中にプログラムされた OEM 暗号鍵に依存します。 開示を防ぐため、システムがプログラミングインターフェイスを公開するだけでなく、読み取りインターフェースはありません。 一部のプラットフォームでは、ハードウェア読み取りロックをサポートしています: ロック後、CPU はキーを読み込むことができません。 平文データを選択し、AES を使用してプライベート OEM 暗号キーを使用して、囲いデータを取得してください。 指定されたフラッシュ位置で囲データを保存するか、コードに埋め込むか、アプリ内のプレーンテキストデータを設定します。起動後、OEM Cipher Keyで囲データを復号化し、データをデカデータと比較します。データ/囲データまたは不正なチップにフラッシュファームウェアをコピーすると、誤った結果が生じるため、デバイスは無許可で再始動します。

![図7: テクニカル図/ツールスクリーンショット、英語のソースページ13](/docs/rockchip-anti-copy-board/assets/en-p013-figure-01.webp)

*図7:技術的な図/ツールのスクリーンショット、英語のソースページ13*

利点: OEMの暗号キーを締めた後、CPUはそれを読むことができません、機密性を改善し、完全性およびタンパーの抵抗を弄ります。

### 4.2 サポートされているプラットフォーム {#42-supported-platforms}

RV1109, RV1126, RK3566, RK3568, RK3588, RK3528, RK3562, RV1106, RK3576, RV1103B, RK3506, RV1126B . . . キーロックはサポートされます RK3588, RK3528, RK3562, RK3576, RK3506 とりあえず RV1126B.

### 4.3 使用手順 {#43-usage-steps}

高レベルのソリューションのためのステップ:

1. 専用OEMの暗号キーを生成し、OTPにプログラムし、ロックします。

2. アプリコード内のプレーンテキストデータを構成します。

3. アプリでは、OEM Cipher Key でデータを暗号化して、指定されたフラッシュロケーションに保存するか、コードに埋め込むことができます。

![図8: テクニカル図/ツールスクリーンショット、英語のソースページ14](/docs/rockchip-anti-copy-board/assets/en-p014-figure-01.webp)

*図8:技術的な図/ツールのスクリーンショット、英語のソースページ14*

4. 起動後、アプリは、OEM Cipher Key と dec-data のフラッシュ エンクロージャデータを復号化し、そのコード内の plaintext のデータと比較します。 結果に応じて、通常またはすぐに再起動してください。

![図9: テクニカル・ダイアグラム/ツールのスクリーンショット、英語のソース・ページ14](/docs/rockchip-anti-copy-board/assets/en-p014-figure-02.webp)

*図9:技術的な図/ツールのスクリーンショット、英語のソースページ14*

### 4.4 完全なフローチャート {#44-complete-flowchart}

中級レベルの完全フローチャート(高レベルチャプターのソースワーキング)ソリューション:

![図10: テクニカル図/ツールスクリーンショット、英語のソースページ15](/docs/rockchip-anti-copy-board/assets/en-p015-figure-01.webp)

*図10:技術的な図/ツールのスクリーンショット、英語のソースページ15*

### 4.5 参考例 {#45-reference-example}

1. BoardProofToolでOEM Cipher Keyをプログラムします。 パワーオンの回復を積込み機に入るために握って下さい。 16バイトのプライベートOEMシーファーキー(24バイトまたは32バイトもサポート)で六角エディタでhigh.binを作成します。 BoardProofTool.exeでは、キーインデックスを選択し、キーコントロール(密钥)でhigh.binを選択し、実行(执行)を選択します。 OTPは1回プログラム可能なプログラムです。各デバイスは、同じKey Indexの1回だけプライベートOEMシーファーキーをプログラムできます。

![図11: テクニカル図/ツールスクリーンショット、英語のソースページ16](/docs/rockchip-anti-copy-board/assets/en-p016-figure-01.webp)

*図11:技術的な図/ツールスクリーンショット、英語ソースページ16*

2. ユーザー空間から rk_anti_copy_board を使用して OEM Cipher Key を書き込みます。ソースは rk_tee_user/v2/host/rk_anti_copy_board にあります。ビルドは低レベルの方式と同じであるため、ここでは手順を繰り返しません。テストコマンドは次のとおりです。

```text
root@RK3588:/# rk_anti_copy_board high_gen
```

3. rk_anti_copy_board でユーザスペースからデバイス認証を検証します。 コマンドをテスト:

```text
root@RK3588:/# rk_anti_copy_board high_verify
```

### 4.6 ソリューション拡張 {#46-solution-extensions}

OEM Cipher Key の使用を必要に応じて拡張します。例えば、必要なときに、残りの部分で重要なデータを暗号化し、必要に応じてブート後に復号化します。コアコードは、OEM Cipher Key で暗号化され、起動後の実行前に暗号化することもできます。

## 5 延長保証 {#5-extended-security}

下記のセキュリティ技術で保護を組み合わせ、リスクのコピーをさらに削減し、システムセキュリティを向上させることができます。

- Secure Boot: ファームウェアをスタートアップで検証し、ファームウェアの実行が変更されていないことを確認し、不正なプログラムの実行を防止します。フローとアプリケーション手順の安全なブートドキュメントを参照してください。
- ファームウェアの暗号化: ファームウェアを暗号化して、起動時にのみ暗号化し、無許可のプレーンテキストフラッシュファームウェアや分解解析に不正なアクセスを防ぐことができます。

{% endraw %}
