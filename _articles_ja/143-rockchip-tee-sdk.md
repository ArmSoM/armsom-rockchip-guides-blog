---
title: 'RockchipTEE SDK: TrustZone、CA/TA、安全なストレージ'
description: 'Rockchip TEE SDK: TrustZone、CA/TA、セキュアストレージ — V1.16.1'
translation_key: 143-rockchip-tee-sdk
slug: 143-rockchip-tee-sdk
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: production
products: []
tags:
- ArmSoM
- Rockchip
- TEE
- トラストゾーン
- OTP
excerpt: 'Rockchip TEE SDK: TrustZone、CA/TA、セキュアストレージ — V1.16.1'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

中国語/英語V1.16.1オリジナル(64/69ページ)から、完全な技術コンテンツ。 このArmSoMプラットフォームのリファレンスでは、SoC、SDK/BSP、OP-TEE V1/V2、U-Boot、カーネル、ライブラリを正確にマッチングする必要があります。すべてのボードに対してはサポートされません。 ソース Android、ドライバー、ファームウェアの要件が保持されます。 ArmSoM ハードウェアのテストは行いません。パフォーマンスデータ、コマンド、出力はベンダーの例です。

> OTPプログラミング、キー変更、ライフサイクルおよびセキュリティレベルの設定は、起動/データアクセスを不可逆にするか、または防止する可能性があります。 チップとマッチングソフトウェアを確認し、専用のテストデバイスで検証します。 プログラミング、ロック、キー、セキュリティ設定の操作は実行されません。 Androidと脅威のソースの概要は、すべてのAndroidデバイスに関する現在の要求ではなく、歴史上のコンテキストを反映しています。

> 認証が必要なソースの違い:(1)rk_rsa_sign salt_len、中国p50は「不在の場合」と言います。英語p55は「0である場合」と言います。 両方とも消化長さを指定します。 これらの条件は異なります。両方が保持され、実際のSDK実装は動作を判断しなければなりません。 (2)中国語での署名例名RK3588/Android12、一般的なアーム64 / OP-TEE V2 / Android12、英語。 中国の特定のプラットフォームは、アプリケータを拡張することなく保持されます。 (3) 中国REE FSロールバックセクションはREE FS TAストレージプレーンテキストのみ呼び出します。 英語は、安全なストレージをプレーンテキストとして記述しています。 この記事では、中国語をフォローし、平文として安全なストレージを特徴付けません。 (4) 信頼できるキーの賛辞はkey_ctl、インストールパッケージは基調講演者であり、例は基調講演者と呼ばれています。 ソース名は区別されます。 (5) crypto_aesテーブルは元でAEDと言います。 このソースのスペルはマークされています。 APIの名前の変更ではありません。

[ArmSoM Docs](https://docs.armsom.org/)・[OP-TEE](https://optee.readthedocs.io/)・[GlobalPlatform](https://globalplatform.org/)

## 1 読書ガイド {#1-reading-guide}

以下の手順では、文書構造とTEEをRockchip SoCsで使用する方法について説明します。 開発者向けガイドとして利用することができます。

1. TEEの基本を理解し、TrustZone セクションの紹介を参照してください。

2. 要件と設定機能の確認 OP-TEEバージョンの確認、 OP-TEEバージョンの説明セクションを参照してください。 強力で弱いセキュリティレベル設定、オプションの強力なセキュリティレベルセクションまたは弱弱弱なセキュリティレベルセクションのソリューションを参照してください。 TA 署名キー、TA 署名セクションを参照してください。 TAの付加的な保護メカニズムは、固定されたTAを安全な貯蔵、暗号化TA、REE FS TAの反ロールバック セクションに見ます。 安全なストレージとパフォーマンステスト、安全なストレージセクションを参照してください。 OTP 説明、OTP 説明セクションを参照してください。

3. TEE環境の設定 セキュアストレージとParameter.txtで説明されているセキュアなファイルシステムの設定。 TEEファームウェアをTEEファームウェアに記述する機能を有効にします。 U-Boot で TEE ドライバーに U-Boot で記述されているように、TEE カーネルで TEE を使用可能にし、TEE Linux カーネルのドライバーで説明するようにします。

4. 実験 CA/TA 環境とプロジェクトディレクトリを確認し、TEEライブラリ、環境、Android、Linuxセクションを参照してください。 RK が提供するデモを理解し、それをコンパイルし、CA/TA デモ、Android、Linux セクションを参照してください。 ライブラリとCA TAのデモをインストールします。, Androidを参照してください。, Linuxセクション. デモをテストします。, Android を参照してください。, Linux セクション.

5. CA/TA のデバッグ方法を理解し、TA のデバッグ方法セクションを参照してください。 CA/TAを開発するために、デモとTA API を参照し、CA/TA デモ、TA API 説明セクションを参照してください。

## 2 TrustZoneの紹介 {#2-introduction-to-trustzone}

### 2.1 TrustZoneとは {#21-what-is-trustzone}

ARM TrustZone テクノロジーは、セキュリティ保護、デジタル権利管理(DRM)、エンタープライズサービス、Web ベースのサービスなど、高性能コンピューティングプラットフォーム上で多数のアプリケーションのためのシステムワイドなセキュリティ方法です。 TrustZone テクノロジーとCortex TM- A プロセッサは、AMBA-AXI バスおよび特定の TrustZone システム IP ブロックを介してシステムに統合および拡張されます。 このシステムアプローチは、安全なメモリ、暗号化ブロック、キーボード、およびスクリーンなどの周辺機器がソフトウェア攻撃から保護できることを意味します。 TrustZone Ready Programの推奨事項やTrustZoneテクノロジーを利用することで開発されたデバイスは、信頼できる実行環境(TEE)とセキュリティ上の注意を払ってアプリケーションやセキュリティサービスをサポートするプラットフォームを提供します。 スマートフォンやタブレットなどの最新のデバイスは、拡張サービスセットに基づいて、消費者に価値の高い経験を提供します。 モバイルデバイスは、インターネットから様々な大規模アプリケーションをダウンロードできるオープンソフトウェアプラットフォームに開発されました。 これらのアプリケーションは通常、品質を保証するために、デバイスOEMによって検証されますが、すべての機能をテストすることはできません。また、攻撃者は、そのようなデバイスを標的としたより悪意のあるコードを常に作成しています。 同時に、モバイルデバイスが重要なサービスを扱いやすくなるという要求が増えています。 支払い、ダウンロード、および最新のハリウッドブロックブスターを特定の期間に視聴できるため、請求書を支払い、携帯電話を介してリモートでバンク口座を管理することができるため、これらはすべて新しいビジネスモデルが出現し始めていることを示しています。 これらの開発トレンドは、マルウェア、トロイの木馬、ルートキット、およびその他のウイルスの次のソフトウェア攻撃ターゲットになる可能性が高い携帯電話を作った. しかし、ARM TrustZone技術に基づく高度なセキュリティ技術を適用し、SecurCoreTMアンチタンパー要素を統合することにより、豊富な機能と強力なセキュリティソリューションを備えたオープンな運用環境を提供することができるデバイスを開発することができます。 信頼できるアプリケーションは、ソフトウェア/マルウェア攻撃を防ぐため、メインOSから分離されているTrustZone技術に基づいてSoC(信頼できる実行環境)を採用しています。 TrustZone は、ハードウェアがサポートする分離を提供する安全なモードに切り替えることができます。 信頼されるアプリケーションは通常、異なる決済会社から1つのデバイス上で共存する信頼できるアプリケーションを可能にするなど、含まれています。 プロセッサは、すべてのCortex - Aプロセッサの基本機能であるARM TrustZoneの技術をサポートし、ARMアーキテクチャのセキュリティ拡張を通じて導入されています。 これらの拡張機能は、ベンダー、プラットフォーム、アプリケーション全体で一貫したプログラマーモデルを提供し、ハードウェアのサポートされているセキュリティ環境を提供します。

### 2.2 建築 {#22-architecture}

#### 2.2.1 ハードウェアアーキテクチャ {#221-hardware-architecture}

TrustZone ハードウェアアーキテクチャは、デバイスが遭遇する多くの特定の脅威に耐えられるセキュリティフレームワークを提供することを目的として設計されています。 TrustZone テクノロジーは、SoC デザイナーがセキュリティソリューションを固定および変更することなく、安全な環境で特定の機能を実装できる多数のコンポーネントから選択できるインフラストラクチャを提供します。 アーキテクチャの主なセキュリティ目標は、プログラム可能な環境の構築をサポートし、資産の機密性と完全性に関する特定の攻撃を防止することです。 これらの機能を備えたプラットフォームは、従来の方法を使用して構築するために時間と労力のある広範なセキュリティソリューションを構築するために使用することができます。

![図1:英語のソースページ11](/docs/rockchip-tee-sdk/assets/en-p011-figure-01.webp)

*図1:英語のソースページ11*

システムセキュリティは、SoCハードウェアとソフトウェアリソースを分離することで、2つの領域(セキュリティサブシステム用のセキュアなエリアと他のすべてのコンテンツを保存するための通常のエリア)に配置されているように保証することができます。 AMBA3 AXIはTrustZone TMを支えます、バス構造のハードウェア論理は正常な区域の部品が保安区域の資源にアクセスできないことを保障します、従って2つの区域間の強い境界を造る。 機密リソースを安全な領域に配置する設計, 同様に、安全なプロセッサコアで確実にソフトウェアを実行, 資産は、保護することがしばしば困難であるものを含む、多くの潜在的な攻撃に耐えることができることを保証します (例えば, キーボードまたはタッチスクリーンを使用してパスワードを入力する). ハードウェアのセキュリティ機密周辺機器を分離することで、設計者はセキュリティ評価を通過する必要があるサブシステムの数を制限することができます。したがって、セキュリティ認証機器を提出する際にコストを節約できます。 TrustZone ハードウェアアーキテクチャの第二の側面は、いくつかの ARM プロセッサコアで実装された拡張です。 これらの追加拡張機能により、単一物理プロセッサコアは、通常のエリアとセキュリティエリアの両方からコードを時間切れに安全にかつ効果的に実行できます。 このように、チップ領域とエネルギーを節約し、高機能なセキュリティソフトウェアを一般的な地域の運用環境と共に実行できるように、専用のセキュリティプロセッサコアは必要ありません。 現行の仮想プロセッサーを変更した後、新しいプロセッサーモード(モニターモード)を介して2つの仮想プロセッサーがコンテキスト切り替えを実行します。 物理プロセッサが正常な領域からモニターモードに入るためのメカニズムは密接に制御され、これらの機構は常にモニターモードソフトウェアの例外として見なされます。 監視される項目は、ソフトウェア実行の特別な指示(セキュリティモニターコール(SMC)命令)、またはハードウェア例外メカニズムのサブセットによってトリガーできます。 IRQ、FIQ、外部データ ボルト、および外部のプレフェッチ ボールト例外は、プロセッサをモニターモードに切り替えるように構成することができます。 モニターモードで実行されるソフトウェアは実装定義されていますが、通常は現在の領域の状態を保存し、そのエリアの場所の状態を切り替えるのを復元します。 処理を復元領域で再起動するために、例外から返された動作を実行します。 TrustZoneハードウェアアーキテクチャの最後の側面は、セキュリティの認識のデバッグインフラストラクチャです。これは、一般的なゾーンのデバッグを弱めることなく、セキュリティゾーンのデバッグへのアクセスを制御することができます。

#### 2.2.2 ソフトウェアアーキテクチャ {#222-software-architecture}

![図2:英語のソースページ12](/docs/rockchip-tee-sdk/assets/en-p012-figure-01.webp)

*図2:英語のソースページ12*

SoCハードウェアのセキュリティゾーンを実装するには、特定のセキュリティソフトウェアが実行され、それらに格納されている機密資産が利用される必要があります。 TrustZone をサポートするプロセッサコアにあるセキュリティゾーンソフトウェアスタックで実装できるソフトウェアアーキテクチャは、多くの存在かもしれません。 最も先進的なソフトウェアアーキテクチャは、専用のセキュリティゾーンオペレーティングシステムです。最もシンプルで、セキュリティゾーンに配置された同期コードベースです。 これらの2つの極端なアーキテクチャの間に多くの中間オプションがあります。 専用のセキュリティカーネルは、複雑で強力な設計が可能です。 複数の独立したセキュリティゾーンアプリケーション、新しいセキュリティアプリケーションのランタイムのダウンロード、および一般的なゾーン環境を完全に独立しているセキュリティゾーンタスクの同時実行をシミュレートできます。 これらの設計は、SOC で表示するソフトウェアスタックと非常に似ています。これは、非対称マルチプロセッシング(AMP)構成で 2 つの別々の物理プロセッサを使用します。 各仮想プロセッサ上で実行されるソフトウェアは独立したオペレーティング システムであり、各領域は現在の実行領域を優先し、プロセッサ時間を得るハードウェア割込みを使用します。 通信プロトコルを使用して、セキュアなエリアタスクを通常の領域の脅威と関連付ける統合設計で、対称マルチプロセッシング(SMP)設計の多くの利点を提供できる。 例えば、これらの設計では、セキュリティゾーンアプリケーションは、サポートする共通ゾーンタスクの優先度を継承することができます。 これにより、メディアアプリケーションへのソフトリアルタイム応答が一部発生します。 セキュリティ拡張はARMアーキテクチャのオープンコンポーネントです。そのため、任意の開発者は、要件を満たすようにカスタマイズされたセキュリティゾーンソフトウェア環境を作成することができます。

#### 2.2.3 TrustZoneとTEE {#223-trustzone-and-tee}

TrustZone テクノロジーによって提供される 3 つの主要な要素を活用して、決済、オンライン バンキング、コンテンツ保護、およびエンタープライズ認証などのアプリケーションは、その完全性、機能性、およびユーザーエクスペリエンスを向上させることができます。

1. マルウェア攻撃を豊富なオペレーティングシステムから防ぐソフトウェアは、実行環境を保護します

2. ハードウェアの信頼ルートは、セキュリティ環境が損傷していないことを確実にするために、豊富な操作領域内のデータとアプリケーションの完全性をチェックすることができます

3. メモリ、キーボード/タッチ画面、さらには監視などの要求に応じてセキュリティ周辺機器にアクセスします。ARM TrustZoneテクノロジーに基づくデバイスは、信頼できる実行環境(TEE)を提供するためにオープンAPIと組み合わせています。 開発者は、その機能と一貫性を達成するために、新しいタイプのソフトウェアが必要です。このソフトウェアは信頼できるアプリケーションです。 典型的な信頼できるアプリケーションは、重要なストレージと操作を処理するなど、通常の領域とセキュリティ領域の両方でコードの一部を含むことができます。 TEEは、他の信頼できるアプリケーションから分離を提供し、複数の信頼されるサービスを共存者に提供します。

TEE API(GlobalPlatform)の標準化により、サービスプロバイダ、オペレーター、OEMが相互運用可能な信頼できるアプリケーションやサービスを販売できるようにします。 ARM TrustZone テクノロジーは、デバイスやユーザーの完全性を検証するために、独立したセキュリティハードウェアを必要としません。 主ハンドセットチップセットに真のハードウェア信頼ルートを提供することでこれを行います。 アプリケーションの完全性を確保するために、TrustZoneは、信頼できるアプリケーションのみが実行できる安全な実行環境(すなわち、実行環境(TEE)を信頼する)も提供し、ハッカー/ウイルス/マルウェアの形で攻撃を防ぐことができます。 TrustZone ハードウェアは、TEE とソフトウェアの攻撃メディア間の分離を提供します。 ハードウェアの分離は、物理的な周辺機器(キーボード/タッチ画面など)からのデータ入力や出力を保護するために拡張できます。 これらの重要な機能により、TrustZone テクノロジーを使用したチップセットは、ユーザーがアクセスできるサービス(より優れたサービスとより良いサービス)、サービスへのアクセス方法(高速かつ簡単に)、およびサービスへのアクセス方法(いつでもどこでも)を一元化するための多くの機会を提供します。 ほとんどのAndroidデバイスでは、Androidブートローダーは、デバイスのカーネルの認証性を検証しません。 デバイスをさらに制御したいユーザーは、ひびの入ったAndroidカーネルをインストールしてデバイスをルート化することができます。 ひびの入ったカーネルは、スーパーユーザーがすべてのデータファイル、アプリケーション、リソースにアクセスすることができます。 カーネルが壊れると、サービスが拒否されます。 カーネルがマルウェアを含んでいると、企業データのセキュリティが侵害されます。 安全なブートは、上記の問題を防ぐことができます。 Secure Boot は、起動時に不正なブートローダーやカーネルがロードされるのを防ぐことができるセキュリティメカニズムです。 信頼できる、知られた権限によって暗号化され、署名されるファームウェアが承認されたファームウェアと見なすファームウェアのイメージ(オペレーティングシステムやシステムコンポーネントなど)をファームウェアにファームウェア化します。 セキュリティブートコンポーネントは、デバイスを攻撃する悪意のあるソフトウェアを防ぐための防衛の最初の行を形成することができます。

## 3 TEE環境 {#3-tee-environment}

### 3.1 OP-TEE バージョンの説明 {#31-op-tee-version-description}

デフォルトでは、TEE環境をサポートするRockchipプラットフォームでAndroid 7.1以降では、TEE環境がデフォルトではサポートされていません。TEE環境は、Android 7.1 Linux SDKよりも以前のバージョンではデフォルトではサポートされません。ただし、TEE環境をデフォルトで設定するには、以下の章を参照できます。 RockchipプラットフォームのTEEソリューションはOP-TEEであり、TEE APIはGlobalPlatform規格に準拠しています。 現時点では、Rockchipプラットフォーム、OP-TEE V1、OP-TEE V2で動作するOP-TEEの2バージョンがあります。

1. OP-TEE V1:RK312x、RK322x、RK3288、RK3328、RK322xh、RK3368、RK3399、RK3399Pro

2. OP-TEE V2: RK3326/PX30, RK3358, RK3308, RK1808, RV1109/RV1126, RK3566/RK3568, RK3588, RK3528, RK3562, RV1106 そして、その後の新しいプラットフォームTEEライブラリファイル、TAファイル、およびTEEファームウェアは、2つのバージョン間で異なるため、特定のプラットフォームに応じてTEEコンポーネントを選択します。 OP-TEE V1リストにリストされていないプラットフォームは、OP-TEE V2を採用するプラットフォームを検討することができます。

### 3.2 Parameter.txt {#32-parametertxt}

OP-TEEは、複数のセキュアストレージファイルシステムをサポートしています。 セキュリティパーティションは、それらの一つです。 セキュリティパーティションを使用するには、各画像の場所とサイズ情報を記録するparameter.txtファイルでパーティションが定義されていることを確認する必要があります。 セキュリティーの仕切りは、parameter.txtの0x00002000@0x000xxx(security)を加えることによって置くことができます、0x00002000は4Mのサイズ、0x000xxxxxを示します開始アドレス、実際のparameter.txtに従って変更します。 パーティションは、デフォルトで定義されます。実際のparameter.txtレイアウトに調整します。

### 3.3 TEEファームウェア {#33-tee-firmware}

TEEファームウェアは、TEEバイナリまたはセキュアOSファームウェアとも呼ばれています。 64ビットプラットフォームでは、BL32とも呼ばれます。 このソース版によると、TEE Secure OS のソースはデフォルトでは開いていません。 TEEバイナリは`u-boot/tools/rk_tools/bin`または`rkbin/bin`の下にあります。

1. ARMv7プラットフォームのTEEバイナリは、ツールu-boot/tools/loaderimageでtrust.imgにパッケージ化され、TEEバイナリの名前は次のとおりです。

```text
<platform>_tee_[ta]_<version>.bin
such as: rkbin/bin/rk35/rk3506_tee_v1.26.bin
such as: rkbin/bin/rk35/rk3506_tee_ta_v1.00.bin
```

[ta] でサポートしているユーザ TA アプリケーションの名前、 [ta] のない名前は、実行中のユーザ TA アプリケーションをサポートしていません。 U-Bootコンパイル中、TOS.iniはファームウェアパッケージのデフォルトで使用されます。 configがCONFIG_TRUST_INIを定義している場合は、iniファイルを使用してファームウェアをパッケージングします。 RK3506を例にとらえ、RK3506TOS.Iniはコンパイル時にファームウェアパッケージのデフォルトで使用されます。 RK3506TOS.Iniはtaなしでファームウェアにポイントしますので、RK3506はデフォルトでユーザーTAを実行しているサポートしません。 開発者がUser TAを実行する必要がある場合は、configでCONFIG_TRUST_INI="RK3506TOS_TA.ini"を定義する必要があります。これにより、taでファームウェアを指すことができます。 RK3506クイックスタートソリューションは、TEE のセキュアなメモリを自動保存できません。そのため、ファームウェアを ta で使用する場合は、カーネル dts ファイル内の reserved_memory ノードで以下の設定を追加する必要があります。

```text
trust@1 {
    reg = <0x3c00000 0x140000>;
};
```

ほかのプラットフォームでは、U-Bootは、カーネルのdtsの追加構成を必要としない、TEEのセキュアなメモリを自動的に保持します。

2. ARMv8プラットフォームでは、`u-boot/tools/trust_merger`パッケージBL31/BL32などのバイナリを`trust.img`にパッケージ化しました。 TEE バイナリは、次の名前を使用します。

```text
<platform>_bl32_<version>.bin
such as: rkbin/bin/rk35/rk3588_bl32_v1.18.bin
```

3. rkbin/RKTRUST/.iniの[BL32_OPTION] SEC=0の場合、SEC=1に変更する必要があります。そうしないと、trust.imgはセキュアOSを含んでおらず、TEEサービスを実行できません。

4. RK3566/RK3568、RK3588、RK3528、RK3562、RV1106および続く新しいプラットホームはtrust.imgのファームウェアを発生させないuboot.imgにTEEのバイナリを包囲します。 以下のプリントは、OPEE V1プラットフォームTEEファームウェアが稼働していることを示しています。

```text
INF [0x0] TEE-CORE:init_primary_helper:337: Initializing (1.1.0-278-gef70f120a #9 Fri Sep 17
09:39:24 UTC 2021 aarch64)
INF [0x0] TEE-CORE:init_primary_helper:338: Release version: 1.2
INF [0x0] TEE-CORE:init_teecore:83: teecore inits done
INFO:    BL31: Preparing for EL3 exit to normal world
INFO:    Entry point address = 0x200000
INFO:    SPSR = 0x3c9
```

以下のプリントは、OPEE V2プラットフォームTEEファームウェアが稼働していることを示しています。

```text
I/TC: OP-TEE version: 3.13.0-897-g5813e173a
I/TC: OP-TEE memory: TEEOS 0x200000 TA 0xc00000 SHM 0x200000
I/TC: Primary CPU initializing
I/TC: Primary CPU switching to normal world boot
INFO:    BL31: Preparing for EL3 exit to normal world
INFO:    Entry point address = 0x200000
INFO:    SPSR = 0x3c9
```

### 3.4 UボットのTEEドライバ {#34-tee-driver-in-u-boot}

現時点では、U-Bootレベルでの安全な操作が実行される必要があります。例えば、OP-TEEは安全なデータを読むために使用しなければなりません。 U-BootではOP-TEEクライアントコードが実装され、U-Bootはこのインターフェイスを通してOP-TEEと通信することができます。 OP-TEEクライアントドライバーは、lib/optee_client の API で GP 仕様に準拠しています。

#### 3.4.1 マクロ定義 {#341-macro-definition}

CONFIG_OPTEE_CLIENT、OP-TEE機能メインコンフィグ。 CONFIG_OPTEE_V1、OP-TEE V1プラットフォームで設定します。 CONFIG_OPTEE_V2、OP-TEE V2プラットフォームで設定します。 CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION、このマクロが有効になっていないと、デバイスがEMMCを使用している場合は、デバイスがNANDを使用する場合、セキュアなストレージ領域は、ハードウェアに応じて選択されます。 マクロが有効化した後、データはセキュリティパーティションの固定ストアで、rpmbに保存されません。 このマクロのスコープは U ボット ステージで、カーネルと UserSpace には影響しません。 RPMBは、セキュリティパーティションよりも高いセキュリティと安定性を持っていますが、セキュリティパーティションよりも利便性が低いです。 デバイスが別のデバイスのEMMCにこのデバイスに置き換えられている場合、またはCPUが交換されると、あなたがする必要があるのは、フラッシュを消去し、セキュリティパーティションを使用するときにファームウェアを再燃するために燃えるツールです。 焼却ツールは、rpmbデータが消去されず、特別なファームウェアは、rpmbデータを使用するときにrpmbデータをクリアする必要があります。 マクロを有効にできるかどうかの利便性とセキュリティを重視してください。 一部のプラットフォームでは、このマクロを有効にするためにデフォルトで、高いセキュリティ要件がある場合、このマクロを自分で削除することができます。

#### 3.4.2 共有メモリ {#342-shared-memory}

U-Boot が OP-TEE と通信する場合、共有メモリにデータが保存されなければならない、共有メモリを要求するために TEEC_AllocateSharedMemory() を使うと、各プラットフォームの共有メモリサイズが異なるため、1M を超えるべきではないことを推奨します。それを超えると、データを分割し、何度も転送することをお勧めします。また、共有メモリを TEEC_ReleaseSharedMemory() で呼びます。

#### 3.4.3 安全な貯蔵テスト {#343-secure-storage-test}

##### 3.4.3.1 試験方法 {#3431-test-method}

安全なストレージテストを実行するには、以下の手順に従ってください。 このテストケースは、セキュアストレージの読み取り/書き込み機能をテストします。テストケースは、ハードウェアがemmcを使用しているときに自動的にハードウェアをチェックし、ハードウェアがnandを使用するときにのみセキュリティパーティションがテストされます。 ハードウェアがemmcを使用するときにU-BootがCONFIG_SUPPORT_EMMC_RPMBでオンになっていることを確認する必要があります。

1. U-Bootコマンドラインを入力してください:PCに接続するデバイスシリアルポート、PCでctrl + cを押し、デバイスを起動し、ubootで停止します。

2. Run: コマンドはテストを開始します。

```text
=> mmc testsecurestorage
```

##### 3.4.3.2 トラブルシューティング {#3432-troubleshooting}

```text
"TEEC: Could not find device"
```

emmc や nand デバイスが見つかりません。 U-Boot やハードウェアのドライバをご確認ください。

```text
"TEEC: Could not find security partition"
```

安全なストレージにセキュリティパーティションが使用されると、暗号化されたデータはこのパーティションに保存されます。 parameter.txt で定義されているセキュリティパーティションがないかご確認ください。

```text
"TEEC: verify [%d] fail, cleanning ...."
```

セキュリティパーティションが初めて安全なストレージに使用され、またはセキュリティパーティションデータは不正に改ざんされてしまった場合、セキュリティパーティションは完全に消去されます。

```text
"TEEC: Not enough space available in secure storage !"
```

十分な耐震性のある空間があります。 保存したデータが大きすぎるか、ファイルが多いか、保存した大量のデータを削除していないかを確認してください。

```text
INF [0x0] TEE-CORE:storage_read_obj:201: Warning! head data not find!
ERR [0x0] TEE-CORE:storage_read_obj:210: cpu or emmc was replaced!
```

U-Boot 起動時には TEE を呼び出して鍵データを保存します。TEE が暗号化した鍵データは security パーティションまたは rpmb に格納され、暗号鍵は CPU に結び付けられます。CPU を交換すると鍵データを正常に復号できず、U-Boot の起動が失敗します。また、使用済みの emmc に交換し、security パーティションまたは rpmb に古いデータが残っている場合も同様の起動障害が発生します。原資料の対処方法は古いデータを消去することで、security パーティションを使用する場合は emmc をフォーマットします。rpmb を使用する場合は、古いデータを消去する専用ファームウェアについて技術サポートに問い合わせてください。

```text
“optee check api revision fail”
```

U-BootバージョンはTEEバージョンに一致しないため、U-BootバージョンはTEEバージョンよりも高いため、このソリューションは以下のとおりです。

1. U-Bootをcf13b78438(タグ: android-10.0-mid-rkr9)ロックチップに変換: spl: otpでロールバックインデックスチェックを追加します。

2. 次のコミットを反転: 396e3049bd rochchip: board: dcache が有効になった 7a349fdcbd lib として op-tee 共有メモリのみ: optee_client: オプトア初期化フラグ 74eb602743 lib: optee_client: 新規 optee msg へのアップデート V1 プラットフォーム 102dfafc4a rochchip: ボード: 地図 メモリーとして op-tee をマップする dcache は、通常、リリースされた SDK の Uboot と OP-TEE のバージョンが一致しています。

```text
"optee api revision mismatch with u-boot/kernel, panic"
```

U-Boot 起動時にメッセージが表示された場合、U-Boot と TEE のバージョンが一致せず、U-Boot は TEE よりも古い。 U-Bootを`396e3049bd (tag: android-10.0-mid-rkr11, tag: android-10.0-mid-rkr10) rochchip: board: only map op-tee share memory as dcache enabled`以降にアップグレードします。

Android 起動時に印刷した場合、アンドロイド/ベンダー/ロックチップ/common を 8bc7bf97 にアップグレードします(タグ: android-10.0-mid-rkr10) vpu: librockit: Rockit MetadataRetriever またはそれ以降を追加します。

Linux 起動時に印刷した場合、linux/external/security/bin を f59085c optee_v1 にアップグレードしてください。lib: arm&amp;arm64: バイナリとライブラリを更新するか、またはそれ以降に更新します。 SDK コンポーネントを正常にマッチするようになりました。

#### 3.4.4 Uボット実行ユーザTA {#344-u-boot-run-user-ta}

一部の開発者は、この章で参照できるU-BootでTAを実行する必要があります。

1. 機能が含まれているかどうか確認します。 未確認の場合は、U-Bootコードをアップデートしてください。

```text
436fc6d8486 lib: optee_clientApi: support load user ta for optee v1
4d4c5043204 lib: optee_clientApi: add user ta test demo
b122ee17db0 lib: optee_clientApi: support load user ta
deb4d4879d5 lib: optee_clientApi: support pack TA to image
```

2. 開発者はTAファイルをu-boot/lib/optee_clientApi/usertaにコピーします。このディレクトリは複数のTAファイルを保存し、デフォルトでは、rktest TAファイルは既にテスト用に保存されます。

3. TAファイルのパッケージに次のコマンドを実行し、userta.imgファームウェアを生成します。

```text
cd lib/optee_clientApi
./tabinary_to_img.py --tadir ./userta --out ./userta/userta.img
```

4. parameter.txt を修正して、userta.img ファームウェアサイズよりも大きいパーティションサイズで新しい userta パーティションを追加します。

5. 焼くツールを使用して、parameter.txtとuserta.imgを焼く。

6. U-Bootは、trusty_oem_user_ta_transferとtrusty_oem_user_ta_storageを呼び出して、rktest taをテストすることができます。 開発者は、これらの2つの関数を参照し、独自のTAを呼び出すことができます。

### カーネルの3.5 TEEドライバ {#35-tee-driver-in-kernel}

セキュリティ/optee_linuxdriver/ またはドライバ/ ティー/ の下の TEE カーネル ドライバー

#### 3.5.1 OP-TEE V1の特長 {#351-op-tee-v1}

OP-TEE V1を使用したチップのドライバーは、セキュリティ/ optee_linuxdriver / , デフォルトですべての有効化されます。 有効化方法は、次のようにします。設定で次の設定を追加します。

```text
CONFIG_TEE_SUPPORT=y
```

現時点では、OP-TEE V1のTEEカーネルドライバを徐々に放棄し、OP-TEE V1プラットフォームはOP-TEE V2のTEEカーネルドライバを使用します。 rkbin/binディレクトリのTEEバイナリファイル名でversion&gt;=v2.00の場合、OP-TEE V2のTEEカーネルドライバを有効にする必要があります。 アンドロイド10以上、8月以降リリースされたLinuxは、デフォルトでOP-TEE V2のTEEカーネルドライバを使用します。

#### 3.5.2 OP-TEE V2の特長 {#352-op-tee-v2}

OP-TEE V2 を使用したチップのドライバーは、ドライバ/ティー/ にあります。有効化方法は、次のノードがプラットフォームdtsiファイルに追加されていることを確認します。

```text
firmware {
    optee: optee {
        compatible = "linaro,optee-tz";
        method = "smc";
        #status = "disabled";
    };
};
```

デフォルトですべてのプラットフォームにこのノードが追加されますが、一部のプラットフォームは「無効」状態を設定し、オプトイドライバを有効にしたい場合はステータス=「無効」を削除します。 設定で次の2つの設定を追加します。

```text
CONFIG_TEE=y
CONFIG_OPTEE=y
```

#### 3.5.3 TEEドライブが有効になっていることを確認します {#353-confirm-tee-drive-is-enabled}

/dev/opteearmtz00 ノードが現れた場合、opee v1 の TEE カーネル ドライバーが有効になっていることを示します。 /dev/tee0 と /dev/teepriv0 ノードが現れた場合、opee v2 の TEE カーネルドライバーが有効になっていることを示します。

### 3.6 信頼された主特徴の達成 {#36-enabling-the-trusted-key-feature}

信頼できるキーは、Linuxカーネルが提供する安全なキー管理機構です。 信頼される実行環境(TPMまたはTEE)を活用し、キーを保護し、コンテンツを通常のメモリやユーザースペースで露出させないことを確認します。

#### 3.6.1 カーネルの信頼されたキーサポートを有効にする {#361-enabling-kernel-trusted-key-support}

カーネルの設定で次の設定を追加します。

```text
CONFIG_TRUSTED_KEYS=y
CONFIG_TRUSTED_KEYS_TEE=y
```

#### 3.6.2 OP-TEE OSで信頼されるキーの有効化 {#362-enabling-trusted-key-in-op-tee-os}

1. この機能は、BL32のサポートを有効にする必要があります。 現在サポートしているチッププラットフォームとBL32バージョンは以下の通りです。

| チッププラットフォーム | バージョン |
| --- | --- |
| RK3588 | >= rk3588_bl32_v1.21.bin |

2. 機能が有効になっていることを確認します。 TEE の trusted_key バックエンドがアクティブの場合、次のメッセージが表示されます。

```text
root@linaro-alip:/# dmesg | grep trusted
[    1.814593] Initialise system trusted keyrings
[    2.456306] Key type trusted registered
```

#### 3.6.3 機能を使用して {#363-using-the-feature}

Ubuntu プラットフォームでは、まずキーユーティリティツールをインストールする必要があります。

```text
sudo apt-get install keyutils
```

以下のコマンドでキーを追加テストします。

```text
root@linaro-alip:/# keyctl add trusted test_key "new 32" @u
1028348999
root@linaro-alip:/#
root@linaro-alip:/# keyctl list @u
1 key in keyring:
1028348999: --alswrv     0     0 trusted: test_key
root@linaro-alip:/#
root@linaro-alip:/# keyctl unlink 1028348999 @u
root@linaro-alip:/#
```

### 3.7 TEEライブラリー {#37-tee-library}

Android TEE環境コンポーネントは、Androidプロジェクトディレクトリベンダー/ロックチップ/共通/セキュリティまたはハードウェア/ロックチップ/オプトティー(OP-TEE V1とOP-TEE V2を含む)にあります。プラットフォームに適したOP-TEE V1またはV2ファイルを選択します。

1. lib: tシャツ、libteec.so、鍵マスター/ゲートキーパーライブラリを32bitおよび64bitプラットフォームからコンパイルします。

2. ta:コンパイルされたキーマスター/gatekeeper TAファイルを保存します。 Linux TEE 環境コンポーネントは、Linux プロジェクトディレクトリーの外部/セキュリティー/bin (OP-TEE V1 と OP-TEE V2 を含む) にあります。プラットフォームに適した OP-TEE V1 または V2 ファイルを選択します。

1. lib: tシャツ、libteec.so、32ビットおよび64ビットプラットフォーム用に構築されたその他のCA関連のライブラリが含まれています。

2. ta: コンパイルした TA ファイルを保存します。

## 4 CA/TAの開発およびテスト {#4-cata-development-and-test}

### 4.1 環境 {#41-environment}

1. コンパイルがエラーを報告する場合: Crypto.Signature というモジュールがない場合、Python アルゴリズムライブラリは開発コンピューターにインストールされていないため、次のコマンドを実行します。

```text
pip uninstall Crypto
pip uninstall pycrypto
pip install pycrypto
```

2. ビルドレポートが `ModuleNotFoundError: No module named 'Cryptodome'` の場合、開発ホストに Python パッケージをインストールします。: `pip3 install [--user] pycryptodomex`.

### 4.2 CA/TAのデモ {#42-cata-demo}

RKはCA/TAのデモのシリーズを提供します、目的は:開発者のための参照を直接テストするために使用しました TEEの環境にCA/TAのデモのソースコードは人間の特徴をもつプロジェクト外面/rk_tee_user、またはLinuxのプロジェクト外面/保証/rk_tee_userにあります。 CA/TA デモには、Android プロジェクト外面/rk_tee_user/v2 でのみ「rktest」と「xtest」が含まれている「xtest」は、より完全なテスト項目を含む、OPEE のオープンソースのテストコードです。 一般的に、TEE環境やリファレンス開発のテストに用いられる場合は基本的に「rktest」と判断できます。 以下は、rktestの機能について説明しています。

rktestのデモのCA名は「rktest」、TAは「1db57234-dacd-462d-9bb1ae79de44e2a5.ta」または「1db57234-dacd-462d-9bb1-ae79de44e2a5.ta」と名付けました。 CAプログラムを実行するときは、対応する機能を選択するパラメータを入力する必要があります。 CAプログラム名+space+any文字を入力し、利用可能なパラメータがプロンプトに表示されます。 rktestで実装したテスト関数は、次の表に示します。 注意: テストプログラムは、一般的に使用される関数のみを伴って、OPEEがサポートするすべての機能をカバーしていません。

| パラメータ | 機能 | 注記 |
| --- | --- | --- |
| transfer_data | CAとTAのパラメータを転送する |  |
| ストレージ | 安全なストレージをテストする | 試験の前に、カーネルノードが存在していることを確認してください。 `/dev/block/by-name/security` は、セキュリティパーティションの; rpmb は、`/dev/block/mmcblk%u`、`/dev/block/mmcblk%urpmb`、および `/sys/class/mmc_host/mmc%u/mmc%u:0001/cid` が必要です。 ノードを該当するノードにリンクします。 |
| storage_speed | 安全な保管性能をテスト |  |
| 財産 | プロパティの取得 |  |
| crypto_sha | SHAをテストして下さい |  |
| crypto_aes | AED(中国製本)のテスト |  |
| crypto_rsa | RSAの暗号化/復号化および署名/検証 |  |
| secstor_ta | 安全なストレージにTAを埋め込む | セキュアなストレージでTAを埋め込むセクションを読み、テストの前に機構を理解します。 |
| otp_read | OEM_S_OTP を読んで下さい | OTPテストはデフォルトで隠されます。 /host/rk_test/main.c の定義で有効にします。 OTP プロパティの OTP セクションを参照してください。 |
| otp_write | OEM_S_OTP を書く |  |
| otp_size | OEM_S_OTPの合計サイズ |  |
| otp_ns_read | OEM_NS_OTP を読んで下さい |  |
| otp_ns_write | OEM_NS_OTP を書く |  |
| トランジ | tngデータの取得 |  |
| ソケット | CAとTAのソケット通信 |  |

テストプログラムを実行します。 コマンドは以下のようにします。

```text
# rktest transfer_data
# rktest [command]
```

CAプログラムの成功の実行は、PASSをプロンプトし、失敗は失敗を促します。

### 4.3 Androidの {#43-android}

#### 4.3.1 ディレクトリ紹介 {#431-directory-introduction}

TEE CA/TA開発環境は、Androidプロジェクトディレクトリーの外部/rk_tee_user にあります。

1. Android.mk:コンパイルツールとCAファイルをコンパイルするのを決定します。

2. ホスト: CA ソースファイル。

3. ta: TA ソースファイル。

4. export*: TAコンパイルが依存する環境。

#### 4.3.2 コンパイル {#432-compile}

外部/rk_tee_user の下の v1/v2/ ディレクトリだけがある場合、マスターブランチが開発先のブランチにマージされていることを示します。マスターブランチは破棄されます。マージポイントは master ブランチ 492f1cbf testapp です: 新しい OP-TEE MSG をサポートし、コンパイルを開始するには次のコマンドを実行します。

```text
#OP-TEE V1平台进⼊v1⽬录
cd external/rk_tee_user/v1
#OP-TEE V2平台进⼊v2⽬录
cd external/rk_tee_user/v2
rm -rf out/
./build.sh ta
mm
```

外部/rk_tee_user の v1/v2/ ディレクトリがない場合、2 つのブランチがまだ使用されていないことを示します。OP-TEE V1 プラットフォームの master ブランチに切り替えてください。開発先のブランチに OP-TEE V2 プラットフォームを切り替えて、コンパイルを開始するには、次のコマンドを実行してください。

```text
cd external/rk_tee_user/
rm -rf out/
./build.sh ta (git log包含“Android.mk: remove build ta from android”则执⾏，否则不执⾏)
mm
```

実行プログラムは、コンパイルが成功した後に取得されます。実行プログラムは、CA(クライアントアプリケーション、通常の世界で実行)とTA(Trust Application、安全な世界上で実行)が含まれています。 CA は Android の実行ファイルで、コンパイル後に Android プロジェクトディレクトリに生成されます。 TAは、ディレクトリの1つで生成されたファイル名uuid.taとファイルです。 rk_tee_user/ta、rk_tee_user/out/ta、rk_tee_user/v1/out/ta、rk_tee_user/v2/out/ta。

#### 4.3.3 実行 {#433-run}

1. adbシェルを使用してデバイスを入力

2. TEEライブラリファイル、CA、TAをデバイスにインストールします。 Android 7の場合:libteec.soを/system/libまたは/system/lib64にプッシュします。 tシャツのスプリケートとCAを/system/binに押します。 /system/lib/optee_armtzディレクトリを作成し、TAを/system/lib/optee_armtzにプッシュします。 アンドロイド8以降の場合:libteec.soを/vendor/libまたは/vendor/lib64に押します。 tシャツのプッシュとCAを/vendor/binに押します。 /vendor/lib/optee_armtzディレクトリを作成し、TAを/vendor/lib/optee_armtzに押します。 (tシャツが起動後に自動的に起動する場合、起動後には、tシャツが起動します。 ティースップ剤とlibteec.soは、これ以上のプッシュを必要としません。 これらの2つのファイルは既にシステムに存在しています。 libteec.so と ティー・スプリケートは、OP-TEE V2 から OP-TEE V1 を区別し、32ビットと 64ビット間で区別します。 プッシュ後、 t-supplicant と CA プログラムが実行権限を持っているかどうかを確認してください。 )

3. マシンがオンになったときに、ティースップリカントが自動的に実行されていない場合は、root権限でバックグラウンドでティースップリカントを手動で実行する必要があります。

```text
# tee-supplicant &
```

tee_supp_rk_fs_init: 未サポートの 、つまり、セキュリティーパーティションは parameter.txt で定義されていないため、詳細は「parameter.txt」セクションを参照してください。開発者が rpmb または REE ファイルシステムを使用して安全なストレージを使用する場合、エラープリントは無視できます。

4. CA/TA を実行し、TEE 関数をテストします。 rktest は TEE の基本的な関数を直接テストするために使用できます。 実行します。

```text
# rktest [command]
```

5. rktestが正常に実行されている場合は、TEE環境が正常である場合は、TEE開発が利用可能です。エラーが発生した場合は、ドライブとコンポーネントを確認してください。 また、rk_tee_userバージョンとTEE OSバージョンの不一致によって引き起こされる可能性があります。以下は、一般的なマッチング関係です: OP-TEE V1: RMbin/binディレクトリのTEEバイナリ名のバージョン&gt;= v2.00、マッチ492f1cbf testapp:サポート新しいOP-TEE MSGバージョン&lt; v2.00 rkbin/binディレクトリの下TEEバイナリ名、TEEバイナリ名 e8d7215d Android.mk にマッチします。アンドロイド R でサポートビルドをサポートしたり、 466515ec にマッチすると、TA OP-TEE V2 をユーザが再署名するためのツールが追加されます。

TEE 起動出力「OP-TEE バージョン:3.13.0」は、a566557 - v2 に対応します。optee_test の v3.13.0 で更新します。

TEE スタートアップ出力「OP-TEE バージョン: 3.6.0」は 1aaa969e2 Android.mk に対応: Android R でのビルドをサポート

TEE 起動出力 "OP-TEE version: 3.3.0" は、a0a0a0c00 Android.mk に対応します。Android からビルドタを削除します。

TEE 起動シリアル出力「OP-TEE バージョン: 2.5.0」は `1ec9913a add tools for user to resign TA` に対応します。

#### 4.3.4 ステップバイステップ {#434-step-by-step}

ここでは、Android 12でOP-TEE V2を使用してarm64プラットフォームの例です

```text
//编译CA TA
cd /home1/xxxx/rk_android_12
source build/envsetup.sh
lunch rk3568_s-userdebug
cd /home1/xxxx/rk_android_12/external/rk_tee_user/v2
./build.sh ta
mm

//推送TEE库⽂件和CA TA到设备
adb root && adb remount
adb push Y:\rk_android_12\hardware\rockchip\optee\v2\arm64\libteec.so /vendor/lib64
adb push Y:\rk_android_12\hardware\rockchip\optee\v2\arm64\tee-supplicant /vendor/bin
adb push Y:\rk_android_12\out\target\product\rk3568_s\vendor\bin\rktest /vendor/bin
adb push Y:\rk_android_12\external\rk_tee_user\v2\out\ta\rk_test\1db57234-dacd-462d-9bb1-ae79de44e2a5.ta /vendor/lib/optee_armtz

//运⾏CA TA
# tee-supplicant &  //若tee-supplicant已经运⾏，可以忽略本步骤，安卓平台⼀般默认已经有运⾏
# rktest transfer_data
```

#### 4.3.5 CA/TAの開発 {#435-develop-cata}

CA と TA の Makefiles を参照。 新しく生成されたUUIDでヘッダーファイルにUUIDを置換します。 `uuidgen` 生成できます。 ヘッダー `user_ta_header_defines.h` 各TA のディレクトリにヒープとスタックサイズを定義します。 32KB ヒープのため ( `TA_DATA_SIZE` ) と 2KB スタック用( `TA_STACK_SIZE` ).. 通常は変更しないでください。 要件を満たしていない場合、必要に応じてそれらを増加させますが、それを超えることはありません 1MB ヒープまたは 64KB スタック用

```text
#define TA_STACK_SIZE               (2 * 1024)
#define TA_DATA_SIZE                (32 * 1024)
```

### 4.4 Linuxの {#44-linux}

#### 4.4.1 ディレクトリ紹介 {#441-directory-introduction}

TEE CA/TA開発環境は、Linuxプロジェクトディレクトリーの外部/security/rk_tee_user にあります。

1. build.sh:コンパイルスクリプトは、コンパイル手順のスクリプト内のメモを参照してください。

2. Makefile: コンパイルツールとコンパイルする CA ファイルを定義します。

3. host: CA ソースファイルと対応する Makefile が含まれています。

4. ta: TA ソースファイル。

5. export*: TAコンパイルが依存する環境。

#### 4.4.2 コンパイル {#442-compile}

外部/security/rk_tee_user のディレクトリに v1/v2/ だけある場合、 master ブランチが開発先のブランチに統合されていることを示します。 master ブランチは破棄され、Merge ポイントは master ブランチ 492f1cbf testapp です: 新しい OP-TEE MSG をサポートし、コンパイルを開始するには次のコマンドを実行します。

```text
#OP-TEE V1平台进⼊v1⽬录
cd external/security/rk_tee_user/v1
#OP-TEE V2平台进⼊v2⽬录
cd external/security/rk_tee_user/v2
rm -rf out/
./build.sh 3232 （32位平台执⾏，CA 32bits，TA 32bits）
./build.sh 6432 （64位平台执⾏，CA 64bits，TA 32bits）
```

外部/security/rk_tee_user の v1/v2/ ディレクトリがない場合、2 つのブランチがまだ使用されていないことを示します。OP-TEE V1 プラットフォームの master ブランチに切り替えてください。OP-TEE V2 プラットフォームの展開先のブランチに切り替えてください。コンパイルを開始するには、次のコマンドを実行します。

```text
cd external/security/rk_tee_user/
rm -rf out/
./build.sh 3232 （32位平台执⾏，CA 32bits，TA 32bits）
./build.sh 6432 （64位平台执⾏，CA 64bits，TA 32bits）
```

実行プログラムは、コンパイルが成功した後に取得されます。実行プログラムは、CA(クライアントアプリケーション、通常の世界で実行)とTA(Trust Application、安全な世界上で実行)が含まれています。 CA は、rk_tee_user/out ディレクトリの 1 つで生成される Linux 実行ファイルです。, rk_tee_user/v1/out, rk_tee_user/v2/out. TAは、ディレクトリの1つで生成されたファイル名uuid.taとファイルです。 rk_tee_user/ta、rk_tee_user/out/ta、rk_tee_user/v1/out/ta、rk_tee_user/v2/out/ta。

#### 4.4.3 実行 {#443-run}

1. adb シェルを使用してデバイスを入力します。

2. TEEライブラリファイル、CA、TAをデバイスにインストールします。 libteec.so*を/libまたは/lib64にプッシュします。 tee-supplicantとCAを/usr/binに押します。 /lib/optee_armtzディレクトリを作成し、TAを/lib/optee_armtzにプッシュします。 (tシャツが起動した後に自動的に起動する場合、t-supplicantが起動し、起動後に自動的に起動すると、t-supplicantが起動します。 ティースップリガントとlibteec.soは、再び押し込む必要はありません。 これらの2つのファイルは既にシステムに存在しています。 libteec.so と ティー・スプリケートは、OP-TEE V2 から OP-TEE V1 を区別し、32ビットと 64ビット間で区別します。 プッシュ後、 t-supplicant と CA プログラムが実行権限を持っているかどうかを確認してください。)

3. 他の手順は、Androidプラットフォームと同じです。 上記「Android」の章を参照してください。

#### 4.4.4 ステップバイステップ {#444-step-by-step}

Linux 上で OP-TEE V2 を使用した arm64 プラットフォームの例はこちら

```text
//编译CA TA
cd /home1/xxxx/rk_px30_linux/external/security/rk_tee_user/v2
rm -rf out/
./build.sh 6432

//设备上创建optee_armtz⽬录，⽤于存放TA⽂件
# mkdir -p /lib/optee_armtz

//推送TEE库⽂件和CA TA到设备
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\libteec.so /lib64
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\libteec.so.1 /lib64
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\tee-supplicant /usr/bin
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\rk_test\rktest /usr/bin
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\rk_test\1db57234-dacd-462d-9bb1-ae79de44e2a5.ta /lib/optee_armtz

//添加可执⾏权限
# chmod +x /usr/bin/tee-supplicant
# chmod +x /usr/bin/rktest

//运⾏CA TA
# tee-supplicant &  //若tee-supplicant已经运⾏，可以忽略本步骤
# rktest transfer_data
```

#### 4.4.5 CA/TAの開発 {#445-develop-cata}

CA と TA の Makefiles を参照。 新しく生成されたUUIDでヘッダーファイルにUUIDを置換します。 `uuidgen` 生成できます。 ヘッダー `user_ta_header_defines.h` 各TA のディレクトリにヒープとスタックサイズを定義します。 32KB ヒープのため ( `TA_DATA_SIZE` ) と 2KB スタック用( `TA_STACK_SIZE` ).. 通常は変更しないでください。 要件を満たしていない場合、必要に応じてそれらを増加させますが、それを超えることはありません 1MB ヒープまたは 64KB スタック用

```text
#define TA_STACK_SIZE               (2 * 1024)
#define TA_DATA_SIZE                (32 * 1024)
```

### 4.5 rk_tee_service {#45-rk_tee_service}

#### 4.5.1 導入 {#451-introduction}

rk_tee_serviceは、TEEに基づいて開発されたセキュリティサービスです。これにより、開発者にとって共通のセキュリティ機能を提供します。 シンプルでクリアな外部インターフェースにより、開発者の使いやすさが大幅に向上します。 rk_tee_serviceは、基本的にはCA TAアプリケーションです。そのため、rk_tee_serviceを使用する前にTEE環境をテストします。 rk_tee_serviceを使用する前に、TEE環境の実行とテストに従ってください。

開発者は、rk_tee_service を直接呼び出して、機密データを暗号化し、復号化することができます。 暗号化と復号化はTA側で行われます。 暗号化/復号化キーは、デバイスハードウェア内のユニークなキーHUKを使用してTEEによって派生しています。そのため、各デバイスの暗号化と復号化キーが異なり、デバイスAの機密データをコピーすることは、機密データを盗まれないようにするために、通常は暗号化できません。 共有メモリのサイズのため、暗号化されたデータの容量と1Mを超えるべきではないことを推奨します。 複数の回で大きなデータを暗号化して復号化することをお勧めします。 現時点では、OP-TEE V2プラットフォームは、この機能をサポートしていますが、OP-TEE V1プラットフォームは使用していません。

#### 4.5.2 コンポーネント {#452-component}

現在、LinuxプラットフォームとAndroidプラットフォーム(Android 12以降)に対応しています。

| コンポーネント | Android ディレクトリ | Linuxディレクトリ |
| --- | --- | --- |
| librk_tee_service.so | ハードウェア/ロックチップ/optee/v2/armのハードウェア/ロックチップ/optee/v2/arm64 | 外部/セキュリティー/ビン/optee_v2/lib/arm 外部/security/bin/optee_v2/lib/arm64 |
| rk_tee_service.h | ハードウェア/ロックチップ/オプトティー/v2/付属 | 外部/セキュリティー/ビン/optee_v2/include |
| 神奈川県横浜市中区南中区南中町2丁目3番1号 | ハードウェア/ロックチップ/オプトティー/v2/ta | 外部/セキュリティー/ビン/optee_v2/ta |

Userspace アプリケーションは、直接 librk_tee_service.so を呼び出すことができます。, 関数のパラメーターは、rk_tee_service.h を参照してください。, 4367fd45-4469-42a6-925d-3857b952704a.ta を Linux プラットフォームの /lib/optee_armtz にプッシュします。 押します 4367fd45-4469-42a6-925d-3857b952704a.ta に /vendor/lib/optee_armtz アンドロイドプラットフォーム用。

#### 4.5.3 デモ {#453-demo}

```text
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "rk_tee_service.h"

int main(int argc, char *argv[])
{
    unsigned char plain[256];
    unsigned int plain_len;
    unsigned char cipher[256];
    unsigned int cipher_len;
    int res;

    memset((void *)plain, 0xab, sizeof(plain));
    cipher_len = 256;
    res = rk_encrypt_data(plain, sizeof(plain), cipher, &cipher_len);
    printf("res=0x%x cipher_len=%d\n", res, cipher_len);

    memset((void *)plain, 0, sizeof(plain));
    plain_len = 256;
    res = rk_decrypt_data(cipher, cipher_len, plain, &plain_len);
    printf("res=0x%x plain_len=%d\n", res, plain_len);

    return 0;
}
```

### 4.6 テスト xtest {#46-test-xtest}

Xtestは、比較的完全なテスト項目を含むOPEEのオープンソースのテストコードです。 お客様がこの章を参照して、xtest をテストすることができます。 ここでは、Android 13でOP-TEE V2を使用してarm64プラットフォームの例を示します。

```text
//编译CA TA
cd /home1/xxxx/rk_android_13
source build/envsetup.sh
lunch rk3568_t-userdebug
cd /home1/xxxx/rk_android_13/external/rk_tee_user/v2
./build.sh ta
mm

//设备上创建plugins⽬录
# mkdir -p /vendor/lib64/tee-supplicant/plugins/

//推送TEE库⽂件和CA TA到设备
adb root && adb remount
adb push Y:\rk_android_13\hardware\rockchip\optee\v2\arm64\libteec.so /vendor/lib64
adb push Y:\rk_android_13\hardware\rockchip\optee\v2\arm64\tee-supplicant /vendor/bin
adb push Y:\rk_android_13\out\target\product\rk3568_t\vendor\bin\xtest /vendor/bin
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\crypt\cb3e5ba0-adf1-11e0-998b-0002a5d5c51b.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\concurrent\e13010e0-2ae1-11e5-896a-0002a5d5c51b.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\create_fail_test\c3f6e2c0-3548-11e1-b86c-0800200c9a66.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\rpc_test\d17f73a0-36ef-11e1-984a-0002a5d5c51b.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\sims\e6a33ed4-562b-463a-bb7e-ff5e15a493c8.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\concurrent_large\5ce0c432-0ab0-40e5-a056-782ca0e6aba2.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\miss\528938ce-fc59-11e8-8eb2-f2801f1b9fd1.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\socket\873bcd08-c2c3-11e6-a937-d0bf9c45c61c.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\sims_keepalive\a4c04d50-f180-11e8-8eb2-f2801f1b9fd1.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\os_test\5b9e0e40-2636-11e1-ad9e-0002a5d5c51b.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\os_test_lib\ffd2bded-ab7d-4988-95ee-e4962fff7154.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\os_test_lib_dl\b3091a65-9751-4784-abf7-0298a7cc35ba.ta /vendor/lib/optee_armtz
//测试安全存储，security空间有限会导致测试失败，删除parameter.txt中security分区，
//uboot不要定义CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION，默认使⽤安卓⽂件系统可以测试通过
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\storage\b689f2a7-8adf-477a-9f99-32e90c0ad0a2.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\storage2\731e279e-aafb-4575-a771-38caa6f0cca6.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\storage_benchmark\f157cda0-550c-11e5-a6fa-0002a5d5c51b.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\external\rk_tee_user\v2\out\ta\supp_plugin\380231ac-fb99-47ad-a689-9e017eb6e78a.ta /vendor/lib/optee_armtz
adb push Y:\rk_android_13\out\target\product\rk3568_t\vendor\lib64\tee-supplicant\plugins\f07bfc66-958c-4a15-99c0-260e4e7375dd.plugin.so /vendor/lib64/tee-supplicant/plugins/
adb push Y:\rk_android_13\hardware\rockchip\optee\v2\arm64\libckteec.so /vendor/lib64
adb push Y:\rk_android_13\external\rk_tee_user\v2\export-ta_arm32\ta\fd02c9da-306c-48c7-a49c-bbd827ae86ee.ta /vendor/lib/optee_armtz

//运⾏xtest
# tee-supplicant &  //若tee-supplicant已经运⾏，可以忽略本步骤，安卓平台⼀般默认已经有运⾏
# xtest
```

Linux 上で OP-TEE V2 を使用した arm64 プラットフォームの例は次のとおりです。

```text
//编译CA TA
cd /home1/xxxx/rk_px30_linux/external/security/rk_tee_user/v2
rm -rf out/
./build.sh 6432

//设备上创建optee_armtz⽬录，⽤于存放TA⽂件
# mkdir -p /lib/optee_armtz
//设备上创建plugins⽬录
# mkdir -p /usr/lib/tee-supplicant/plugins/

//推送TEE库⽂件和CA TA到设备
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\libteec.so /lib64
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\libteec.so.1 /lib64
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\tee-supplicant /usr/bin
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\xtest\xtest /usr/bin
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\crypt\cb3e5ba0-adf1-11e0-998b-0002a5d5c51b.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\concurrent\e13010e0-2ae1-11e5-896a-0002a5d5c51b.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\create_fail_test\c3f6e2c0-3548-11e1-b86c-0800200c9a66.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\rpc_test\d17f73a0-36ef-11e1-984a-0002a5d5c51b.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\sims\e6a33ed4-562b-463a-bb7e-ff5e15a493c8.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\concurrent_large\5ce0c432-0ab0-40e5-a056-782ca0e6aba2.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\miss\528938ce-fc59-11e8-8eb2-f2801f1b9fd1.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\socket\873bcd08-c2c3-11e6-a937-d0bf9c45c61c.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\sims_keepalive\a4c04d50-f180-11e8-8eb2-f2801f1b9fd1.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\os_test\5b9e0e40-2636-11e1-ad9e-0002a5d5c51b.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\os_test_lib\ffd2bded-ab7d-4988-95ee-e4962fff7154.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\os_test_lib_dl\b3091a65-9751-4784-abf7-0298a7cc35ba.ta /lib/optee_armtz
//测试安全存储，security空间有限会导致测试失败，删除parameter.txt中security分区，
//uboot不要定义CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITION，默认使⽤安卓⽂件系统可以测试通过
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\storage\b689f2a7-8adf-477a-9f99-32e90c0ad0a2.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\storage2\731e279e-aafb-4575-a771-38caa6f0cca6.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\storage_benchmark\f157cda0-550c-11e5-a6fa-0002a5d5c51b.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\ta\supp_plugin\380231ac-fb99-47ad-a689-9e017eb6e78a.ta /lib/optee_armtz
adb push Y:\rk_px30_linux\external\security\rk_tee_user\v2\out\supp_plugin\f07bfc66-958c-4a15-99c0-260e4e7375dd.plugin /usr/lib/tee-supplicant/plugins/
adb push Y:\rk_px30_linux\external\security\bin\optee_v2\lib\arm64\libckteec.so.0 /lib64
adb push  Y:\rk_px30_linux\external\security\rk_tee_user\v2\export-ta_arm32\ta\fd02c9da-306c-48c7-a49c-bbd827ae86ee.ta /lib/optee_armtz

//添加可执⾏权限
# chmod +x /usr/bin/tee-supplicant
# chmod +x /usr/bin/xtest

//运⾏CA TA
# tee-supplicant &  //若tee-supplicant已经运⾏，可以忽略本步骤
# xtest
```

## 5 TA 署名 {#5-ta-signature}

### 5.1 原則 {#51-principle}

TA をコンパイルするとき、コンパイルスクリプトは、自動的にエクスポート user_ta/keys ディレクトリのキーを使用して、または、ta_arm32/keys ディレクトリの rk_tee_user プロジェクトが TA アプリケーションに署名する。 キーは2048ビットのRSAのキーですpemのフォーマットで。 最後に、.ta形式のTAファイルが生成されます。 TEEバイナリにRSA公開鍵が保存されています。 TAが読み込まれて実行されると、TEE OSはパブリックキーを使用してTAの有効性を確認します。 認証を通過した直後には、TAアプリケーションが正常に実行できます。

### 5.2 公開鍵を置換する {#52-replace-the-public-key}

開発者AのTAアプリケーションが開発者Bのボード上で実行されるのを防ぐため、公開鍵を交換することをお勧めします。 開発者は、rk_tee_userプロジェクトツール/ディレクトリ内のツールでTEEバイナリに公開鍵を交換できます。 リリース:

```text
./change_puk  --teebin  <TEE binary>
```

このコマンドは、現在のディレクトリに2048ビットRSAキーoemkey.pemを自動的に生成し、このキーの公開鍵でTEEバイナリ内の元の公開鍵を置き換えます。

```text
./change_puk  --teebin  <TEE binary> --key oemkey.pem
```

開発者が指定した公開鍵を TEE バイナリに置き換えます。 鍵の長さは2048ビットでなければなりません。 Windows: 開く Windows_change_puk .exe をクリックし、"oemkey.pem" を生成し、キーを保存します。 生成したキーとTEEのバイナリを選択し、「パブリックキーの修正」をクリックします。(したがって Windows_change_puk .exeは、BouncyCastle.Crypto.dllのサードパーティライブラリを呼び出し、BouncyCastle.Crypto.dllが同じディレクトリにあることを確認してください。 Windows_change_puk .exe) 公開鍵が置換された後、開発者は新しいTEEバイナリを使用して、元のTEEバイナリをrkbin/ディレクトリに置き換え、U-Bootを再コンパイルし、新しいものを焼く必要があります。 trust.img ファームウェア。 プラットフォームの一部が存在しない trust.img からこそ trust.img にパッケージ化 uboot.img ・・・ uboot.img 代わりに焼く。

生成されたキーまたは指定されたキーを oem_privkey.pem に名前を変更し、rk_tee_user/export-user_ta/keys のキーを置換し、ta_arm32/keys をエクスポートし、 CA/TA を再ビルドします。 その結果 TA は、新しいpublic-key TEE バイナリで読み込まれます。正しい秘密鍵に署名されていない TA は拒否されます。

### 5.3 TA 署名ステップバイステップ {#53-ta-signature-step-by-step}

この例では、Android 12 で RK3588 プラットフォームを使用します。

```text
cd /home1/xxxx/rk_android_12/external/rk_tee_user/v2/tools/change_puk_tool-release/change_puk_linux

chmod +x change_puk

./change_puk --teebin /home1/xxxx/rk_android_12/rkbin/bin/rk35/rk3588_bl32_v1.17.bin

cp oem_privkey.pem /home1/xxxx/rk_android_12/external/rk_tee_user/v2/export-ta_arm32/keys/

cp oem_privkey.pem /home1/xxxx/rk_android_12/external/rk_tee_user/v2/export-ta_arm64/keys/

//重新编译烧写uboot固件，重新编译CA TA应⽤
```

## 6 安全な貯蔵に作り付けTA {#6-built-in-ta-into-secure-storage}

通常のケースでは、TA ファイルが TA 開発後の非安全なファイルシステムでプレーンテキストに保存されます。 一部のOEMは、高いセキュリティ要件を持つことは、TAファイルがプレーンテキストで露出されたくない。 OEM の要件を満たすためには、OP-TEE V2 は、組み込みの TA ファイルをサポートし、ストレージを安全に保護します(OP-TEE V1 はこれをサポートしていません)。

### 6.1 原則 {#61-principle}

CA 側は、非安全なファイルシステムで TA ファイルを読み込み、TA データを OP-TEE OS に送信します。 TAデータを受信した後、OP-TEE OSはTAの有効性を検証します。 TAが合法であれば、TA暗号化キーをランダムに生成し、TAデータをTA暗号化キーで暗号化します。 それから、暗号テキストTAデータとTA暗号化キーは安全に保存されます(セキュリティパーティションを定義している場合は、セキュリティパーティションに保存されます。定義されていない場合は、AndroidまたはLinuxファイルシステムに保存されます)。 安全なストレージに使用されるキーは、各デバイスごとに異なるハードウェアのユニークなキーから派生しています。 最後に、開発者は、無担保ファイルシステムでTAファイルを削除し、プレーンテキストTAが露出されるのを防ぐ必要があります。 上記のステップが完了すると、CAはTAアプリケーションを通常呼び出すことができます。 CA が安全なストレージで TA を呼び出すと、 OP-TEE OS は、付属の uuid に従って、安全なストレージで TA を検索します。 TAが見つからない場合、OP-TEE OS はTA を復号化し、ロードします。TA が安全なストレージに見つからない場合は、TA は非安全なファイルシステムで検索されます。

### 6.2 参考実装 {#62-reference-implementation}

ここでは、TA ファイルを読み、install_ta 機能を使用して OP-TEE OS に TA データを送信できる CA 側コードです。

```text
static void install_ta(void *buf, size_t blen)
{
    TEEC_Result res = TEEC_ERROR_GENERIC;
    uint32_t err_origin = 0;
    TEEC_UUID uuid = PTA_SECSTOR_TA_MGMT_UUID;
    TEEC_Operation op;
    TEEC_Context ctx = { };
    TEEC_Session sess = { };
    int i = 0;

    res = TEEC_InitializeContext(NULL, &ctx);
    if (res != TEEC_SUCCESS) {
        printf("TEEC_InitializeContext failed with code 0x%x\n", res);
        goto exit;
    }

    res = TEEC_OpenSession(&ctx, &sess, &uuid,
                   TEEC_LOGIN_PUBLIC, NULL, NULL, &err_origin);
    if (res != TEEC_SUCCESS) {
        printf("TEEC_Opensession failed with code 0x%x origin 0x%x\n",
               res, err_origin);
        goto exit;
    }

    memset(&op, 0, sizeof(op));
    op.paramTypes = TEEC_PARAM_TYPES(TEEC_MEMREF_TEMP_INPUT, TEEC_NONE,
                     TEEC_NONE, TEEC_NONE);
    op.params[0].tmpref.buffer = buf;
    op.params[0].tmpref.size = blen;

    res = TEEC_InvokeCommand(&sess, PTA_SECSTOR_TA_MGMT_BOOTSTRAP, &op,
                 &err_origin);
    if (res != TEEC_SUCCESS) {
        printf("TEEC_InvokeCommand failed with code 0x%x origin 0x%x\n",
               res, err_origin);
        goto exit;
    }
    printf("Installing TAs done\n");

exit:
    TEEC_CloseSession(&sess);
    TEEC_FinalizeContext(&ctx);

    return;
}
```

## 7 暗号化 TATA {#7-encrypt-ta}

以前の章の組み込みTAでセキュアなストレージが、明確なTAファイルを公開することを避けるための1つの方法を紹介しますが、組み込みTAは安全なストレージスペースを占有します。安全なストレージデータが異常な場合、組み込みTAは使用できません。そしてTAの秘密鍵はランダムに生成され、開発者独自の暗号化キーではなく、この章ではTA(OP-TEE V2サポート、OP-TEE V1が現在サポートされていない)の別の種類の暗号化方法を紹介します。

### 7.1 TATAの暗号化方法 {#71-method-of-encrypting-ta}

TAソースコードが利用可能であれば、`export-ta_arm32/mk/link.mk` で `CFG_ENCRYPT_TA` を有効にし、`TA_ENC_KEY` を独自の暗号化キーに設定します。 このマクロを有効にすると、ビルドスクリプトは自動的にサインし、TAを暗号化します。 TAバイナリのみが使用可能の場合、rk_tee_userプロジェクトで`tools/`の下にツールを使用して暗号化します。 プレーンテキストTAを暗号化するコマンド:

```text
python3 ta_encrypt_tool.py --key oem_privkey.pem --in 1db57234-dacd-462d-9bb1-ae79de44e2a5.ta --enc_key 'b64d239b1f3c7d3b06506229cd8ff7c8af2bb4db2168621ac62c84948468c4f4'
```

暗号文TAを再暗号化するコマンド:

```text
python3 ta_encrypt_tool.py --key oem_privkey.pem --in 1db57234-dacd-462d-9bb1-ae79de44e2a5.ta --ori_enc_key 'b64d239b1f3c7d3b06506229cd8ff7c8af2bb4db2168621ac62c84948468c4f4' --enc_key 'c74d239b1f3c7d3b06506229cd8ff7c8af2bb4db2168621ac62c84948468c4f4'
```

ツールパラメータの説明:--key Point をユーザの非対称キーファイルへ、TA に署名するために使用されます。--in Point から TA ファイルへの。-enc_key TA を暗号化するために使用されるユーザーのプライベート対称キー。-ori_enc_key TA を暗号化するのに使われるオリジナルの対称キー。

### 7.2 TA暗号化キーを焼く {#72-burn-ta-encryption-key}

開発者は、SDKプロジェクトのRKToolsディレクトリでRKDevInfoWriteToolツール(バージョン1.2.8未満)を使用してTA暗号化キーを書きます。 以前は、開発者は新しいキーファイルを作成する必要があり、16進数形式のファイルを開き、開発者の32バイト暗号化キーをファイル内で編集し、RKDevInfoWriteToolツールを開き、「TA暗号化キー」を選択し、ボタンをクリックして開発者が作成したキーファイルを選択します。 デバイスが LOADER モードに入りた後、キーを記述するために「Write」(写入)ボタンを押して下さい。 鍵はデバイスOTP(OTP領域は、一度に記述できないため、デバイス上で1回だけキーを書くことができます)に書き込まれます。 TA暗号化キーの開示を防ぐため、TA暗号化キーの読み込みをサポートしていません。

![図3:英語のソースページ37](/assets/localized/figures/en/52cfc6aaca203e9b3b39.webp)

※図3:英語ページ 37*

### 7.3 TAを解読し、実行する {#73-decrypt-and-run-the-ta}

暗号化されたTAとプレーンテキストTAの使用は、まさに同じです。 OP-TEE OSは、TAをロードする際に暗号化されたTAが自動的に認識され、OP-TEE OSはOTPでTAの暗号化キーを自動的に読み出し、TAを復号化して実行します。 OP-TEE OSで自動処理を行います。

### 7.4 ソフトTA暗号化キー {#74-soft-ta-encryption-key}

開発者がTA暗号化キーをデバイスOTPに書き込むための追加のステップを追加したくない場合は、TEEバイナリに組み込まれた対称キーであるSoft TA暗号化キーを使うことができます。 開発者がTA暗号化キーをデバイスOTPに焼いた場合、OP-TEE OSは、TAの暗号化キーを使用してTAを復号化し、高セキュリティを確保します。

開発者がTA暗号化キーをデバイスOTPに書き込むことができない場合、OP-TEE OSは、TAの暗号化と実行にSoft TA暗号化キーを使用し、より低いセキュリティを実現します。 開発者は、TEEバイナリでSoft TA暗号化キーを置き換えるツールを使用する必要があります。 rk_tee_userプロジェクトツール/ディレクトリに必須ツールが見つかった。 TEEバイナリでデフォルトのSoft TA暗号化キーを置き換えるコマンド:

```text
./change_ta_enc_key --teebin <TEE binary> --takey 'b64d239b1f3c7d3b06506229cd8ff7c8af2bb4db2168621ac62c84948468c4f4'
```

ツールパラメータの説明: --teebin TEEバイナリファームウェアパスを提供します。--takey 32 は、開発者の秘密鍵をバイトします。これは、TA を暗号化するために使用されるキーと一致する必要があります。

## 8 REE FS TA 反ロールバック {#8-ree-fs-ta-anti-rollback}

組み込みTAをセキュアストレージに記述したように、OP-TEE V2は、安全なREE FSとTAの無担保な文脈TAをサポートしています。 REE FS のプレーンテキスト TA では、OP-TEE V2 は、非安全なREE 環境からバージョンが低下しないようにアンチロールバックをサポートしています。

### 8.1 TA反ロールバックの使用 {#81-ta-anti-rollback-usage}

REE FSのTA反ロールバック機能が常に有効になっています。 開発者は、 Makefile の TA バージョン番号を定義することで、反ロールバック関数を使用できます。 CFG_TA_VERSIONがTAのMakefileで定義されていない場合、システムはTAのバージョン番号を0として認識し、同じバージョンのTAを同じバージョンの数値で実行できるようにします。 TAの Makefile が、次の例のように、現在の CFG_TA_VERSION が 0 以上あると定義した場合、TA バージョンのロールバックは防止されます。

```text
# unsigned integer format
CFG_TA_VERSION=1
```

## 9 任意強いか弱いセキュリティ レベルの解決 {#9-solution-of-optional-strong-or-weak-security-levels}

### 9.1 スコープ {#91-scope}

ソリューションは、RK3588、RK3528、RK3562、およびその後の新しいプラットフォームに適用されます。

### 9.2 注意 {#92-notes}

こちらのソリューションをご利用いただく前に、以下の点に注意を払っていただきます。 ファームウェアを初めてダウンロードする前に、必要に応じてuboot CONFIG_OPTEE_SECURITY_LEVELの設定項目が設定されていることを確認してください。 設定を一度だけサポートし、後で変更することはできません。 SDKはデフォルトでセキュリティレベル0です。 開発ボードが既にleve0ファームウェアを燃やしている場合、leve1またはレベル2ファームウェアを燃焼しても正常に起動しない場合があります。 そのため、CONFIG_OPTEE_SECURITY_LEVELを変更した後に新しいデバイスでテストすることをお勧めします。 RKDevInfoWriteTool V1.3.5以降を使用して、強力なセキュリティソリューション1、最初のプログラムOEM HUKを使用する場合。

### 9.3 ソリューションの説明 {#93-solution-description}

ソリューションは、開発者がOP-TEEのセキュリティレベルの設定をサポートし、eMMC /セキュアストレージの保護強度は各セキュリティレベルごとに異なります。

| セキュリティスキーム | 説明 | CONFIG_OPTEE_SECURITY_LEVEL (Uブート) |
| --- | --- | --- |
| 強力なセキュリティ2 | コントローラは、eMMC/セキュアストレージデータに強く拘束されます。 コントローラーの交換には、eMMCを交換し、他のセキュアなストレージデータを消去する必要があります。 | 2 |
| 強力なセキュリティ 1 | コントローラは、eMMC/セキュアストレージデータに弱く結合されます。 開発者定義 OEM HUK から派生する保護キー。 コントローラーを交換した後、同じOEM HUKがプログラムされていると、既存のeMMCおよびデータが使用可能です。 | 1 |
| 弱いセキュリティ | コントローラは、eMMC/セキュアストレージデータにバインドされていません。 交換後、既存のeMMCや、その他の安全保管データが使用可能です。 | 0 または構成されていない |

上記のセキュリティレベルの違いは、eMMCとセキュアストレージ関連のキーの違いによるものです。 本ソリューションに関連するキーは、以下に記載されています。 HUK: RPMBキー、安全なストレージキーおよび他のキーを導き出すため。 異なるセキュリティレベルのための別のHUK。 詳細は、下記の図をご覧ください。 ハードHUKは、デバイスルートキーから派生しています。 チップのユニークなキー。 チップ製造時に、デバイスルートキーをセキュアなOTPに焼却しました。 OEM HUKは開発者によって定義され、開発者によって安全なOTPに焼かれます。 ソフトHUKはRockchipとすべてのチップが同じソフトHUKを持っていることで定義されています。 ファームウェアに格納されます。 RPMBのキー:eMMCの破片の貯蔵の保護キー。 セキュアストレージキー:安全なストレージの鍵。 他のキー:OP-TEEで使用される他のキー。

```text
强安全⽅案2

                                  /------> RPMB Key
Device Root Key ---> Hard HUK ------> Secure Storage Key
                                  \------> Other Key
强安全⽅案1

Device Root Key ---> Hard HUK ------> Other Key

                      /------> RPMB Key
OEM HUK --------------
                      \------> Secure Storage Key

弱安全⽅案

Device Root Key ---> Hard HUK ------> Other Key

                      /------> RPMB Key
Soft HUK --------------
                      \------> Secure Storage Key
```

## 10 TA デバッグ方法 {#10-ta-debugging-methods}

### 10.1 OP-TEE v1プラットフォーム {#101-op-tee-v1-platforms}

TAが深刻な誤差条件に遭遇すると、以下のような診断情報をプリントします。

```text
user TA data-abort at address 0x2a

 esr 0x92000021  ttbr0 0x400000852fc00   ttbr1 0x00000000   cidr 0x0

 cpu #4          cpsr 0x20000130

#32位平台打印r0-r12, sp, lr, pc(402000a0)
#64位平台打印x0-x30, sp_el0, elr(00000000402000a0)

Status of TA 8cccf200-2450-11e4-abe20002a5d5c52c (0x85109b0) (active)
- load addr : 0x40200000    ctx-idr: 4
- code area : 0x9200000 2097152
- stack: 0x9400000 stack:2048
TEEC_InvokeCommand failed with code 0xffff3024 origin 0x3
```

エラー条件のpcまたはelrは、例外を引き起こした仮想アドレスです。 ロードア addr は、メモリ内で実行される TA の仮想アドレスです。 TA の例外コードのオフセットは、elr - load addr = 0x402000a0 - 0x40200000 = 0xa0 です。 コンパイルディレクトリには、TAと同じディレクトリに uuid.dmp というファイルがあります。 uuid.dmp は TA の分解ファイルで、TA の各関数のオフセットアドレスを識別します。 uuid.dmp で a0 を検索します。, 次のように, testapp_ta.c:97 は例外コードが testapp_ta.c の行 97 にあることを示します。 例外オフセットの指示は`a0: 681b ldr r3, [r3, #0]`です。

```text
/home/xxx/android/vendor/optee_test/ta/testapp/testapp_ta.c:97
      98:   6823        ldr r3, [r4, #0]
      9a:   2202        movs    r2, #2
      9c:   2161        movs    r1, #97 ; 0x61
9e:   4820        ldr r0, [pc, #128]  ; (120 <TA_InvokeCommandEntryPoint+0xa0>)
a0:   681b        ldr r3, [r3, #0]
a2:   4478        add r0, pc
a4:   3033        adds    r0, #51 ; 0x33
a6:   9301        str r3, [sp, #4]
a8:   4b1e        ldr r3, [pc, #120]  ; (124 <TA_InvokeCommandEntryPoint+0xa4>)
aa:   447b        add r3, pc
ac:   9300        str r3, [sp, #0]
ae:   2301        movs    r3, #1
b0:   f002 fbc0   bl  2834 <trace_printf>
```

### 10.2 OP-TEE v2プラットフォーム {#102-op-tee-v2-platforms}

TAが深刻な誤差条件に遭遇すると、以下のような診断情報をプリントします。

```text
E/TC:? 0 User mode data-abort at address 0x2a (translation fault)
E/TC:? 0  esr 0x92000005  ttbr0 0x20000084a7020   ttbr1 0x00000000   cidr 0x0
E/TC:? 0  cpu #1          cpsr 0x20000130

#32位平台打印r0-r12, sp, lr, pc(c00870a4)
#64位平台打印x0-x30, sp_el0, elr(00000000c00870a4)

E/LD:  region  0: va 0xc0004000 pa 0x08600000 size 0x002000 flags rw-s (ldelf)
E/LD:  region  1: va 0xc0006000 pa 0x08602000 size 0x008000 flags r-xs (ldelf)
E/LD:  region  2: va 0xc000e000 pa 0x0860a000 size 0x001000 flags rw-s (ldelf)
E/LD:  region  3: va 0xc000f000 pa 0x0860b000 size 0x004000 flags rw-s (ldelf)
E/LD:  region  4: va 0xc0013000 pa 0x0860f000 size 0x001000 flags r--s
E/LD:  region  5: va 0xc0014000 pa 0x08625000 size 0x001000 flags rw-s (stack)
E/LD:  region  6: va 0xc0015000 pa 0x09201000 size 0x002000 flags rw-- (param)
E/LD:  region  7: va 0xc0087000 pa 0x00001000 size 0x009000 flags r-xs [0]
E/LD:  region  8: va 0xc0090000 pa 0x0000a000 size 0x00c000 flags rw-s [0]
E/LD:   [0] 8cccf200-2450-11e4-abe2-0002a5d5c52c @ 0xc0087000
E/LD:  Call stack:
E/LD:   0xc00870a4
E/LD:   0xc0088b21
E/LD:   0xc008d507
E/LD:   0xc008716c
```

例外出力では、例外が発生したアドレスはpcまたはelrです。 地域 0 から地域 8 は、メモリ内の TA セグメントを特定します。 例外アドレス 0xc00870a4 は領域 7 なので、`elr - region 7 : va = 0xc00870a4 - 0xc0087000 = 0xa4` は TA 内の失敗命令のオフセットです。 TAの横にあるuuid.dmpファイルは、その分解、録画機能オフセットです。 a4を検索: `a4: 681b ldr r3, [r3, #0]`は例外オフセットの指示であり、`testapp_ta.c:101`はtestapp_ta.cのライン101を識別します。

```text
/home/xxx/rk_px30_linux/external/optee_test/ta/testapp/testapp_ta.c:101
      9c:   6823        ldr r3, [r4, #0]
      9e:   2202        movs    r2, #2
      a0:   4d28        ldr r5, [pc, #160]  ; (144 <TA_InvokeCommandEntryPoint+0xc4>)
a2:   4e29        ldr r6, [pc, #164]  ; (148 <TA_InvokeCommandEntryPoint+0xc8>)
a4:   681b        ldr r3, [r3, #0]
a6:   447d        add r5, pc
a8:   447e        add r6, pc
aa:   3533        adds    r5, #51 ; 0x33
ac:   4628        mov r0, r5
ae:   9600        str r6, [sp, #0]
b0:   9301        str r3, [sp, #4]
b2:   2301        movs    r3, #1
b4:   f000 f912   bl  2dc <trace_printf>
```

### 10.3 コールスタック {#103-call-stack}

関数呼び出しスタック全体と例外アドレスを表示するには、OP-TEE V2 は `export-ta_arm32/scripts/symbolize.py` を提供します。 OP-TEE V1は本スクリプトをサポートしていません。 ステップ1:スクリプトで必要なコンパイラパスを構成して、ローカルコンパイラのインストールと一致させます。

```text
#32位TA执⾏
export PATH=/home1/hisping/rk_px30_linux/prebuilts/gcc/linux-x86/arm/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf/bin:$PATH
export CROSS_COMPILE=arm-linux-gnueabihf-

#64位TA执⾏
export PATH=/home1/hisping/rk_px30_linux/prebuilts/gcc/linux-x86/aarch64/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/bin:$PATH
export CROSS_COMPILE=aarch64-linux-gnu-
```

ステップ2、スクリプトと-dパラメータポイントをTAコンパイルディレクトリに実行します。

```text
./export-ta_arm32/scripts/symbolize.py -d out/ta/testapp/
```

ステップ3:スクリプトは例外出力を待ちます。 例外ログをコピーして次の結果を得るために貼り付けます。コールスタックは関数呼び出しスタックです。

```text
I/TA: Hello Test App!
E/TC:? 0
E/TC:? 0 User mode data-abort at address 0x2a (translation fault)
E/TC:? 0  esr 0x92000005  ttbr0 0x20000084a7020   ttbr1 0x00000000   cidr 0x0
E/TC:? 0  cpu #1          cpsr 0x20000130
E/TC:? 0  x0  00000000000069ee x1  0000000000000062
E/TC:? 0  x2  0000000000000002 x3  000000000000002a
E/TC:? 0  x4  00000000c0014f30 x5  00000000c0014f40
E/TC:? 0  x6  00000000c0074080 x7  00000000c0074308
E/TC:? 0  x8  00000000c00742e8 x9  00000000c0014f30
E/TC:? 0  x10 0000000000000065 x11 00000000c007f2d8
E/TC:? 0  x12 0000000000000773 x13 00000000c0014f00
E/TC:? 0  x14 00000000c006cb0d x15 0000000000000000
E/TC:? 0  x16 0000000000000000 x17 0000000000000000
E/TC:? 0  x18 0000000000000000 x19 0000000000000000
E/TC:? 0  x20 0000000000000000 x21 0000000000000000
E/TC:? 0  x22 0000000000000000 x23 0000000000000000
E/TC:? 0  x24 0000000000000000 x25 0000000000000000
E/TC:? 0  x26 0000000000000000 x27 0000000000000000
E/TC:? 0  x28 0000000000000000 x29 0000000000000000
E/TC:? 0  x30 0000000000000000 elr 00000000c006b0a4
E/TC:? 0  sp_el0 00000000c0014f80
E/LD:  Status of TA 8cccf200-2450-11e4-abe2-0002a5d5c52c
E/LD:   arch: arm
E/LD:  region  0: va 0xc0004000 pa 0x08600000 size 0x002000 flags rw-s (ldelf)
E/LD:  region  1: va 0xc0006000 pa 0x08602000 size 0x008000 flags r-xs (ldelf)
E/LD:  region  2: va 0xc000e000 pa 0x0860a000 size 0x001000 flags rw-s (ldelf)
E/LD:  region  3: va 0xc000f000 pa 0x0860b000 size 0x004000 flags rw-s (ldelf)
E/LD:  region  4: va 0xc0013000 pa 0x0860f000 size 0x001000 flags r--s
E/LD:  region  5: va 0xc0014000 pa 0x08625000 size 0x001000 flags rw-s (stack)
E/LD:  region  6: va 0xc0015000 pa 0x09201000 size 0x002000 flags rw-- (param)
E/LD:  region  7: va 0xc006b000 pa 0x00001000 size 0x009000 flags r-xs [0] .ta_head .text
.rodata .ARM.extab .ARM.exidx .dynsym .dynstr .hash
E/LD:  region  8: va 0xc0074000 pa 0x0000a000 size 0x00c000 flags rw-s [0] .dynamic .got
.rel.got .data .bss .rel.dyn
E/LD:   [0] 8cccf200-2450-11e4-abe2-0002a5d5c52c @ 0xc006b000 (out/ta/testapp/8cccf200-2450-
11e4-abe2-0002a5d5c52c.elf)
E/LD:  Call stack:
E/LD:   0xc006b0a4 TA_InvokeCommandEntryPoint at ta/testapp/testapp_ta.c:98
E/LD:   0xc006cb0d entry_invoke_command at
/home/zhangzj/secure/optee_3.6.0/optee_os/lib/libutee/arch/arm/user_ta_entry.c:357
E/LD:   0xc00714f3 __ta_entry_c at export-ta_arm32/src/user_ta_header.c:48
E/LD:   0xc006b158 __ta_entry at export-ta_arm32/src/ta_entry_a32.S:20
```

## 11 記憶記述 {#11-memory-description}

### 11.1 OP-TEE V1(OP-TEE V1)の特長 {#111-op-tee-v1}

| プラットフォーム | TEE_RAM | TA_RAM | SHMEM |
| --- | --- | --- | --- |
| RK312x | 1M | 12M | 1M |
| RK322x | 1M | 12M | 2M |
| RK3288 | 1M | 12M | 2M |
| RK3368 | 2M | 24M | 4M |
| RK3328/RK322xH | 2M | 24M | 4M |
| RK3399/RK3399Pro | 2M | 24M | 4M |

注意:セキュアなOSはTEE_RAMで動作します。 TA_RAMでTAが走る。 SHMEMは共有メモリです。

### 11.2 OP-TEE V2の特長 {#112-op-tee-v2}

| プラットフォーム | TEE_RAM | TA_RAM | SHMEM |
| --- | --- | --- | --- |
| RK3326/PX30 | 2M | 4M | 2M |
| RK3358 | 2M | 4M | 2M |
| RK3308 | 2M | 1M | 1M |
| RK1808 | 2M | 1M | 1M |
| RV1109/RV1126 | 760K | 1M | 512K |
| RK3566/RK3568 | 2M | 12M | 2M |
| RK3588 | 2M | 12M | 2M |
| RK3528 | 2M | 4M | 2M |
| RK3562 | 2M | 4M | 2M |
| RV1106 | 1M | 1M | 512K |

注意:セキュアなOSはTEE_RAMで動作します。 TA_RAMでTAが走る。 SHMEMは共有メモリです。 OP-TEE OSは、セキュアなメモリ情報の印刷をサポートし、開発者は起動ログに次の情報を表示することができます。

```text
I/TC: OP-TEE memory: TEEOS 0x200000 TA 0xc00000 SHM 0x200000
I/TC: Primary CPU initializing
I/TC: Primary CPU switching to normal world boot
```

起動ログ印刷のサイズが上記リストに一致しない場合は、印刷は優先します。

## 12セキュアストレージ {#12-secure-storage}

### 12.1 仕切り {#121-partition}

1. セキュアなストレージは、OP-TEE OS の重要な機能の一つです。 一般的には、プライベートユーザーデータを保存するために使われます。 データは、OP-TEE OSによって暗号化され、セキュリティパーティションまたはrpmbパーティションまたはAndroid / Linuxファイルシステムに保存されます。 TEE のセキュアなストレージには、まず、TA コードに storageID=TEE_STORAGE_PRIVATE_RPMB を設定してから、emmc の rpmb が安全なストレージに使用されます。 rpmbは、各emmcモデルごとに異なります。通常4Mです。 2 番目は、parameter.txt のセキュリティパーティションを定義し、TA コードで storageID=TEE_STORAGE_PRIVATE_REE を設定し、安全なストレージを 512k で現在利用可能なセキュリティパーティションに保存されます。

3つ目は、parameter.txt で定義されたセキュリティパーティションがなく、TA コードの storageID=TEE_STORAGE_PRIVATE_REE を設定し、安全なストレージは Android/Linux ファイルシステム /metadata/tee または /data/vendor/tee ディレクトリに格納されます(t-supplicant がこのディレクトリにアクセスする権限を持っていることを確認してください)。そして、スペースは制限されていません。 欠点は、デバイスがemmcとubootを使用する必要があることです。CONFIG_OPTEE_ALWAYS_USE_SECURITY_PARTITIONを定義できません。ubootステージのセキュリティデータはデフォルトでEMMC rpmbに保存する必要があります。

2. Uboot側にあるセキュアなストレージは、U-BootのTEEドライバを参照してください。

3. 安全なストレージデータを書き込みながら、デバイスが電源を失うことを確実にします。 ソースは、電源損失保護テストを報告しますが、ファイルシステム完全性を保証するものではありません。 開発者は重要なデータの書き込みを減らし、安全なデータ操作中に安定した条件を維持する必要があります。 理論的には、RPMBは、セキュリティとAndroid / Linuxファイルシステムよりも優れたパワー損失保護を提供します。

### 12.2 性能試験 {#122-performance-testing}

元のソース テスト環境: OP-TEE V1、Linux プラットフォームの RK3399、CPU 固定頻度 1200000、DDR 固定周波数 200000000 に。

| 貯蔵区域 | データ サイズ | ファイルを作成する | 書く | 読む | 削除ファイル |
| --- | --- | --- | --- | --- | --- |
| Linuxファイルシステム | 30K | 16ms | 67ms | 61ms | 19ms |
| Linuxファイルシステム | 4K | 17ms | 23ms | 13ms | 7ms |
| Linuxファイルシステム | 1K | 18ms | 16ms | 7ms | 6ms |
| Linuxファイルシステム | 32 | 23ms | 16ms | 7ms | 7ms |
| セキュリティパーティション | 30K | 97ms | 181ms | 54ms | 277ms |
| セキュリティパーティション | 4K | 101ms | 74ms | 14ms | 101ms |
| セキュリティパーティション | 1K | 104ms | 56ms | 7ms | 64ms |
| セキュリティパーティション | 32 | 103ms | 55ms | 7ms | 73ms |
| rpmb パーティション | 30K | 20ms | 233ms | 10ms | 7ms |
| rpmb パーティション | 4K | 20ms | 36ms | 3ms | 6ms |
| rpmb パーティション | 1K | 22ms | 14ms | 2ms | 6ms |
| rpmb パーティション | 32 | 27ms | 8ms | 2ms | 6ms |

元のソース テスト環境: OP-TEE V2、Linux プラットフォームの RK356x、CPU 固定周波数 1416000、DDR 固定周波数 324000000。

| 貯蔵区域 | データ サイズ | ファイルを作成する | 書く | 読む | 削除ファイル |
| --- | --- | --- | --- | --- | --- |
| Linuxファイルシステム | 30K | 17ms | 28ms | 3ms | 8ms |
| Linuxファイルシステム | 4K | 17ms | 11ms | 1ms | 8ms |
| Linuxファイルシステム | 1K | 18ms | 9ms | 1ms | 8ms |
| Linuxファイルシステム | 32 | 19ms | 8ms | 1ms | 7ms |
| セキュリティパーティション | 30K | 12ms | 12ms | 4ms | 12ms |
| セキュリティパーティション | 4K | 12ms | 3ms | 1ms | 11ms |
| セキュリティパーティション | 1K | 13ms | 2ms | 1ms | 11ms |
| セキュリティパーティション | 32 | 15ms | 3ms | 1ms | 14ms |
| rpmb パーティション | 30K | 23ms | 287ms | 16ms | 5ms |
| rpmb パーティション | 4K | 24ms | 50ms | 7ms | 6ms |
| rpmb パーティション | 1K | 23ms | 22ms | 5ms | 6ms |
| rpmb パーティション | 32 | 30ms | 12ms | 5ms | 5ms |

## 13 OTP 説明 {#13-otp-description}

OTPはプログラム可能な記憶の1つの時間のです。 OTP領域は複数の読み取りをサポートしていますが、一度だけ記述されます。 複数の異なるOEMゾーンエリアは、ユーザーのさまざまな使用ニーズを満たすためにセキュアOTPで予約されています。

| OTPタイプ | 説明 | サポートされているプラットフォーム |
| --- | --- | --- |
| OEMの暗号キー | プログラミング後に変更できないユーザキーを格納するOEMゾーンです。 暗号化/復号化にプログラムされたキーが使用できます。 | rv1126、rv1109、rk3566、rk3568、rk3588、rk3576、rk3528、rk3562、rv1106、rv1103、rv1106b、rv1103b、rk3506、rv1126b |
| 保護されたOEMの地帯 | OP-TEE OSで動作する有効なTrusted Application(TA)のみ、このOEMゾーンにアクセスすることができます。 安全でない世界は直接読み書きできません。 例:rk_test. | RM3308、px30、rk3326、rk3358、rk3566、rk3568、rk3588、rv1126、rv1109、rk3528、rk3562、rv1106、rv1103、rk3576、rv1106b、rv1103b、rv1103b、rk3506、rv1126b |
| 非保護されたOEMの地帯 | U-BootとUserSpaceからアクセス可能。非安全なメモリにデータが公開されます。 | RM3308、px30、rk3326、rk3358、rk3566、rk3568、rk3588、rv1106、rv1103、rk3528、rk3576、rv1106b、rv1103b、rk3506 |

詳細は「Rockchip_Developer_Guide_OTP_EN.pdf」をご覧ください。

## 14 TA API 説明 {#14-ta-api-description}

### 14.1 概要 {#141-overview}

RK は、以下の API を 2 つの目的で提供しています。開発者は、TEE 内部 API を開発者が API を直接使用する方法について言及しています。

### 14.2 API の戻り値 {#142-api-return-value}

APIの戻り値は次のとおりです。 TEE_SUCCESS: 関数が正常に実行されている場合 TEE_ERROR_BAD_PARAMETERS: パラメータが間違っている場合 その他: tee_api_defines.hを参照してください

### 14.3 API 説明 {#143-api-description}

#### 14.3.1 暗号化API {#1431-crypto-api}

##### 14.3.1.1 rk_crypto_malloc_ctx {#14311-rk_crypto_malloc_ctx}

```text
crypto_ctx_t *rk_crypto_malloc_ctx(void);
```

説明 暗号化操作ハンドルリソースを要求します。 変数 どれも。

##### 14.3.1.2 rk_crypto_free_ctx {#14312-rk_crypto_free_ctx}

```text
void rk_crypto_free_ctx(crypto_ctx_t **ctx);
```

説明 暗号化操作ハンドルを解放します。 アルゴリズムが終わったらリソースを解放するために実行する必要があります。 パラメーター ctx: 暗号化コンテキスト

##### 14.3.1.3 rk_hash_crypto {#14313-rk_hash_crypto}

```text
TEE_Result rk_hash_crypto(uint8_t *in, uint8_t *out, uint32_t in_len,
                          uint32_t out_len, uint32_t algo);
```

説明ハッシュ消化アルゴリズム。 複数のメッセージを入力する必要がある場合は、rk_hash_begin /アップデート/仕上げインターフェイスを使用できます。 変数:入力データ in_len: 入力の長さ:出力データ out_len: 出力の長さ

アルゴリズムのタイプ; TEE_ALG_MD5、TEE_ALG_SHA1、TEE_ALG_SHA224、TEE_ALG_SHA256を支えて下さい、

TEE_ALG_SHA384, TEE_ALG_SHA512

##### 14.3.1.4 rk_hash_begin {#14314-rk_hash_begin}

```text
TEE_Result rk_hash_begin(crypto_ctx_t *ctx, uint32_t algo);
```

説明 複数の、初期化操作のためのハッシュ消化アルゴリズム。 パラメーター ctx: 暗号化コンテキスト

アルゴリズムのタイプ; TEE_ALG_MD5、TEE_ALG_SHA1、TEE_ALG_SHA224、TEE_ALG_SHA256を支えて下さい、

TEE_ALG_SHA384, TEE_ALG_SHA512

##### 14.3.1.5 rk_hash_update {#14315-rk_hash_update}

```text
TEE_Result rk_hash_update(crypto_ctx_t *ctx, uint8_t *in, uint32_t in_len);
```

説明 複数のハッシュ消化アルゴリズムは、データの入力の消化を計算します。 パラメーター ctx: 暗号化コンテキスト in: 入力データ in_len: 入力の長さ

##### 14.3.1.6 rk_hash_finish {#14316-rk_hash_finish}

```text
TEE_Result rk_hash_finish(crypto_ctx_t *ctx, uint8_t *in, uint8_t *out,
                          uint32_t in_len, uint32_t *out_len);
```

説明 複数のハッシュ消化アルゴリズムは、最後の部分の消化を計算し、消化を出力します。 パラメーター ctx: 暗号化コンテキスト in: 入力データ in_len: 入力出力データの長さ out_len: 出力の長さ

##### 14.3.1.7 rk_cipher_crypto {#14317-rk_cipher_crypto}

```text
TEE_Result rk_cipher_crypto(uint8_t *in, uint8_t *out, uint32_t len,
                            uint8_t *key, uint32_t key_len, uint8_t *iv,
                            uint32_t algo, TEE_OperationMode mode);
```

記述 Symmetricの暗号化/復号化アルゴリズム インターフェイス。 複数のデータを複数回入力する必要がある場合は、rk_cipher_begin/update/finish インターフェイスを使用できます。 パラメーター: 入力データレン: 入力アウトの長さ: 出力データキー: 暗号 key_len に使用されるキー: キーの長さ、異なるアルゴリズムは、異なるキーの長さ iv: 初期化ベクトル algo: アルゴリズムタイプ、サポート次の (OP-TEE V1 は SM アルゴリズムをサポートしません)

```text
TEE_ALG_AES_ECB_NOPAD
TEE_ALG_AES_CBC_NOPAD
TEE_ALG_AES_CTR
TEE_ALG_AES_CTS
TEE_ALG_AES_XTS
TEE_ALG_SM4_ECB_NOPAD
TEE_ALG_SM4_CBC_NOPAD
TEE_ALG_SM4_CTR
TEE_ALG_DES_ECB_NOPAD
TEE_ALG_DES_CBC_NOPAD
TEE_ALG_DES3_ECB_NOPAD
TEE_ALG_DES3_CBC_NOPAD
```

モード: 暗号化か復号化モード。

##### 14.3.1.8 rk_set_padding {#14318-rk_set_padding}

```text
TEE_Result rk_set_padding(crypto_ctx_t *ctx, int padding);
```

説明 暗号化/暗号化されたデータにパディングモードを設定します。 パラメーター ctx: 暗号化コンテキストパディング: サポートされているモードの rk_padding_t を参照してください。

##### 14.3.1.9 rk_cipher_begin {#14319-rk_cipher_begin}

```text
TEE_Result rk_cipher_begin(crypto_ctx_t *ctx, uint8_t *key, uint32_t key_len,
                           uint8_t *iv, uint32_t algo, TEE_OperationMode mode);
```

説明 複数の対称暗号化/復号アルゴリズムの初期化操作。 パラメーター ctx: 暗号コンテキスト キー: 暗号 key_len に使用されるキー: キーの長さ、異なるアルゴリズムは、異なるキーの長さをサポートすることがあります。 iv: 初期化ベクトル algo: アルゴリズムタイプ、サポートします。(OP-TEE V1 は SM アルゴリズムをサポートしません)

```text
TEE_ALG_AES_ECB_NOPAD
TEE_ALG_AES_CBC_NOPAD
TEE_ALG_AES_CTR
TEE_ALG_AES_CTS
TEE_ALG_AES_XTS
TEE_ALG_SM4_ECB_NOPAD
TEE_ALG_SM4_CBC_NOPAD
TEE_ALG_SM4_CTR
TEE_ALG_DES_ECB_NOPAD
TEE_ALG_DES_CBC_NOPAD
TEE_ALG_DES3_ECB_NOPAD
TEE_ALG_DES3_CBC_NOPAD
```

モード: 暗号化か復号化モード。

##### 14.3.1.10 rk_cipher_update {#143110-rk_cipher_update}

```text
TEE_Result rk_cipher_update(crypto_ctx_t *ctx, uint8_t *in, uint8_t *out,
                            uint32_t in_len, uint32_t *out_len);
```

説明 複数の暗号化/復号アルゴリズムの入力データを暗号化/復号化します。 パラメーター ctx: 暗号化コンテキスト in: 入力データ in_len: 入力出力データの長さ out_len: 出力の長さ

##### 14.3.1.11 rk_cipher_finish {#143111-rk_cipher_finish}

```text
TEE_Result rk_cipher_finish(crypto_ctx_t *ctx, uint8_t *out, uint32_t *out_len);
```

説明 複数の対称暗号化/復号アルゴリズムの暗号化/復号化操作を完了します。 パラメーター ctx: 暗号化コンテキストアウト: 出力データ out_len: 出力の長さ

##### 14.3.1.12 rk_ae_begin {#143112-rk_ae_begin}

```text
TEE_Result rk_ae_begin(crypto_ctx_t *ctx, uint8_t *key, uint32_t key_len,
                       uint8_t *iv, uint32_t iv_len,
                       uint32_t add_len, uint32_t tag_len,
                       uint32_t payload_len, uint32_t algo, TEE_OperationMode mode);
```

説明 AES-CCM または AES-GCM アルゴリズムの初期化操作。 パラメーター ctx: 暗号コンテキスト キー: 計算の鍵 key_len: キーの長さ, サポート 16, 24, 32 iv: 初期化ベクトル iv_len: iv add_len の長さ: AES-CCM tag_len のADD の長さ: タグの長さ(ビット), AES-GCM は 128, 120, 112, 104, 96, 96, 96, AES-CCM は、128, 112, 96, 80, 64, 48, 32 payload_len をサポートしています。 AES-CCM のペイロード長さ: アルゴリズムタイプ、TEE_ALG_AES_GCM、TEE_ALG_AES_CCM モードをサポート: 暗号化または復号モード

##### 14.3.1.13 rk_ae_update {#143113-rk_ae_update}

```text
TEE_Result rk_ae_update(crypto_ctx_t *ctx, uint8_t *in, uint8_t *out,
                        uint32_t in_len, uint32_t *out_len,
                        rk_ae_update_type_t is_aad);
```

説明 AES-CCM または AES-GCM アルゴリズムの入力データを暗号化/復号化します。 パラメーター ctx: 暗号化コンテキスト in: 入力データ in_len: 入力出力データの長さ out_len: 出力長さ is_add: AAD(追加認証データ)があるかどうかを識別します。

##### 14.3.1.14 rk_ae_finish {#143114-rk_ae_finish}

```text
TEE_Result rk_ae_finish(crypto_ctx_t *ctx, uint8_t *in, uint8_t *out,
                        uint8_t *tag, uint32_t in_len,
                        uint32_t *out_len, uint32_t *tag_len);
```

説明 AES-CCM または AES-GCM アルゴリズムの暗号化/復号化操作を完了します。 パラメーター ctx: 暗号化コンテキスト in: 最後の入力データ in_len: 最後の入力データの長さ: 出力データ out_len: 出力タグの長さ: 出力タグ tag_len: タグのタグの長さ

##### 14.3.1.15 rk_gen_rsa_key {#143115-rk_gen_rsa_key}

```text
TEE_Result rk_gen_rsa_key(rsa_key_t *rsa_key, uint32_t key_len,
                          uint64_t public_exponent);
```

説明 ランダムにRSAキーペアを生成します。 変数 rsa_key:出力RSAのキーはkey_lenを組んでいます:RSAのキー(バイト)の長さは、32、64、96、128、192、256、384、512 public_exponentを支えます:公共のexponentは、3、65537を支えます

##### 14.3.1.16 rk_rsa_crypto {#143116-rk_rsa_crypto}

```text
TEE_Result rk_rsa_crypto(uint8_t *in, uint8_t *out, uint32_t len,
                         rsa_key_t *key, uint32_t algo, TEE_OperationMode mode);
```

説明 RSAの暗号化/復号化アルゴリズム。 rk_rsa_begin/finish インターフェイスも使えます。 変数: 入力データ

len: 入力の長さ:出力データ キー:RSA のキー algo: RSA のパッドモードは、支えます:

```text
TEE_ALG_RSAES_PKCS1_V1_5
TEE_ALG_RSAES_PKCS1_OAEP_MGF1_SHA1
TEE_ALG_RSAES_PKCS1_OAEP_MGF1_SHA224
TEE_ALG_RSAES_PKCS1_OAEP_MGF1_SHA256
TEE_ALG_RSAES_PKCS1_OAEP_MGF1_SHA384
TEE_ALG_RSAES_PKCS1_OAEP_MGF1_SHA512
TEE_ALG_RSA_NOPAD
```

モード:RSAのモードは、TEE_MODE_ENCRYPTおよびTEE_MODE_DECRYPTを支えます

##### 14.3.1.17 rk_rsa_sign {#143117-rk_rsa_sign}

```text
TEE_Result rk_rsa_sign(uint8_t *digest, uint8_t *signature, uint32_t digest_len,
                       uint32_t *signature_len, rsa_key_t *key,
                       uint32_t salt_len, uint32_t algo, TEE_OperationMode mode);
```

記述 RSAの印/検証のアルゴリズム。 rk_rsa_begin/finish インターフェイスも使えます。 パラメーター: 消化値署名: 徴候の出力値、または検証する入力値 digest_len: 消化の長さ signature_len: 署名鍵の長さ: RSA キー salt_len: 塩の長さ、それは 0 なら、塩長は消化長さ algo に等しい: アルゴリズム、参照 GPD_TEE_Internal_Core_API_Specification、 表 6-4 詳細についてはモード: RSA のモード、RSA TEE_MODE_SIGNおよびTEE_MODE_VERIFYを支えて下さい

##### 14.3.1.18 rk_set_sign_mode {#143118-rk_set_sign_mode}

```text
TEE_Result rk_set_sign_mode(crypto_ctx_t *ctx, unsigned int mode);
```

説明 RSA の印モード、印データまたは印の消化器を置きます。 パラメーター

ctx: 暗号化コンテキストモード: 消化器署名のためのデータおよび SIGN_DIGEST のための SIGN_DATA

##### 14.3.1.19 rk_rsa_begin {#143119-rk_rsa_begin}

```text
TEE_Result rk_rsa_begin(crypto_ctx_t *ctx, rsa_key_t *key,
                        uint32_t algo, TEE_OperationMode mode);
```

説明: RSAの暗号化、復号化、署名または検証を初期化します。 パラメーター: ctx: 操作コンテキスト; キー: RSA キー; algo: アルゴリズムのパディングモード、モードに応じて許可されたアルゴリズム (GPD_TEE_Internal_Core_API_Specification、テーブル6-4を参照してください) モード: TEE_MODE_ENCRYPT、TEE_MODE_DECRYPT、TEE_MODE_SIGN および TEE_MODE_VERIFY をサポートしています。

##### 14.3.1.20 rk_rsa_finish {#143120-rk_rsa_finish}

```text
TEE_Result rk_rsa_finish(crypto_ctx_t *ctx, uint8_t *in, uint8_t *out,
                         uint32_t in_len, uint32_t *out_len, uint32_t salt_len);
```

記述 rk_rsa_beginの後で実行されるRSAのアルゴリズム。 パラメーター ctx: 暗号化コンテキスト in: 入力データ in_len: 入力出力データの長さ out_len: 出力長さ salt_len: 塩の長さ、それは任意です

##### 14.3.1.21 rk_gen_ec_key {#143121-rk_gen_ec_key}

```text
TEE_Result rk_gen_ec_key(ec_key_t *ec_key, uint32_t key_len, uint32_t curve);
```

説明: ランダムに ECC のパブリック/プライベート キーペアを生成します。

パラメーター: ec_key: 生成された ECC パブリック/プライベート キーペア; key_len: ビットのキーの長さ, 192をサポート, 224, 256, 384 と 521; 曲線: ECC 曲線, 参照 tee_api_defines.h サポートされている曲線.

##### 14.3.1.22 rk_ecdh_genkey {#143122-rk_ecdh_genkey}

```text
TEE_Result rk_ecdh_genkey(uint8_t *private, uint8_t *publicx, uint32_t *publicy,
                          uint32_t algo,  uint32_t curve,
                          uint32_t keysize, uint8_t *out);
```

説明 ECDH を実行して、対称キーを交渉します。 パラメータープライベート: ECC 秘密鍵のpublicx: ECC 公開鍵のX座標: ECC 公開鍵のY座標

algo: TEE_ALG_ECDH_P192、TEE_ALG_ECDH_P224、TEE_ALG_ECDH_P256、TEE_ALG_ECDH_P384、

TEE_ALG_ECDH_P521

カーブ: ECC のカーブ; TEE_ECC_CURVE_NIST_P192、TEE_ECC_CURVE_NIST_P224 を支えて下さい、

TEE_ECC_CURVE_NIST_P256、TEE_ECC_CURVE_NIST_P384、TEE_ECC_CURVE_NIST_P521。 キーサイズ:192、224、256、384、および521をサポートするビットのキーの長さ。 アウト: 得られた対称キー。

##### 14.3.1.23 rk_ecdsa_sign {#143123-rk_ecdsa_sign}

```text
TEE_Result rk_ecdsa_sign(uint8_t *digest, uint8_t *signature,
                         uint32_t digest_len, uint32_t *signature_len,
                         ec_key_t *key, uint32_t algo, TEE_OperationMode mode);
```

記述 ECDSAの印/検証のアルゴリズム。 インターフェイスはrk_ecdsa_begin/finishも使用できます。 変数 消化: 入る 消化 署名: 出力 署名、または 確認された digest_len のための入力署名: 消化器の長さ signature_len: 署名鍵の長さ: ECC キー

algo: TEE_ALG_ECDSA_P224、TEE_ALG_ECDSA_P256、TEE_ALG_ECDSA_P384、TEE_ALG_ECDSA_P521 をサポートしています。 モード: TEE_MODE_SIGN と TEE_MODE_VERIFY をサポートします。

##### 14.3.1.24 rk_ecdsa_begin {#143124-rk_ecdsa_begin}

```text
TEE_Result rk_ecdsa_begin(crypto_ctx_t *ctx, ec_key_t *key,
                          uint32_t algo,TEE_OperationMode mode);
```

説明: ECDSA署名または検証を初期化します。 パラメーター: ctx: 操作コンテキスト; キー: ECC キー; algo: TEE_ALG_ECDSA_P224、TEE_ALG_ECDSA_P256、TEE_ALG_ECDSA_P384、TEE_ALG_ECDSA_P521 をサポート: TEE_MODE_SIGN と TEE_MODE_VERIFY をサポートしています。

##### 14.3.1.25 rk_ecdsa_finish {#143125-rk_ecdsa_finish}

```text
TEE_Result rk_ecdsa_finish(crypto_ctx_t *ctx, uint8_t *in, uint8_t *out,
                           uint32_t in_len, uint32_t *out_len);
```

説明 ECDSA は入力消化器を署名したり、入力消化器やシグネチャを検証したりします。 パラメーター ctx: 暗号化コンテキスト in: 入力 消化: 出力シグネチャ、または検証済みの in_len の入力シグネチャ: 入力の長さ out_len: 出力の長さ

##### 14.3.1.26 rk_sm2_pke {#143126-rk_sm2_pke}

```text
TEE_Result rk_sm2_pke(uint8_t *in, uint32_t in_len, uint8_t *out,
                      uint32_t *out_len, ec_key_t *key,
                      uint32_t algo, TEE_OperationMode mode);
```

説明 SM2の暗号化/復号化。 OP-TEE V1は、このインターフェイスをサポートしていません。

変数:入力データ in_len: 入力の長さ:出力データ out_len: 出力キーの長さ: SM2 主 algo: アルゴリズムは、TEE_ALG_SM2_PKE モードを支えます: モードは、TEE_MODE_ENCRYPT および TEE_MODE_DECRYPT を支えます

##### 14.3.1.27 rk_sm2_dsa_sm3 {#143127-rk_sm2_dsa_sm3}

```text
TEE_Result rk_sm2_dsa_sm3(uint8_t *digest, uint32_t digest_len,
                          uint8_t *signature, uint32_t *signature_len,
                          ec_key_t *key, uint32_t algo, TEE_OperationMode mode);
```

コンテンツ SM2 サインイン/検証 OP-TEE V1は、このインターフェイスをサポートしていません。 変数 消化器: SM3 消化器 digest_len : の長さ SM3 消化器、32 署名に固定: 署名を出力するか、または検証のための署名を入力 signature_len : 署名鍵の長さ: SM2 キー algo: アルゴリズム、サポート TEE_ALG_SM2_DSA_SM3 モード: モード、サポート TEE_MODE_SIGN とりあえず TEE_MODE_VERIFY

##### 14.3.1.28 rk_sm2_kep_genkey {#143128-rk_sm2_kep_genkey}

```text
TEE_Result rk_sm2_kep_genkey(rk_sm2_kep_parms *kep_parms, uint8_t *share_key,
                             uint32_t share_key_len, uint8_t *conf_out);
```

説明 SM2に基づくECDHアルゴリズム。 OP-TEE V1は、このインターフェイスをサポートしていません。 変数 kep_parms: SM2 のキー情報は、A の秘密鍵と B share_key の公開鍵を含みます: 出力対称キー share_key_len: share_key conf_out の長さ: 検証のための情報

##### 14.3.1.29 rk_mac_crypto {#143129-rk_mac_crypto}

```text
TEE_Result rk_mac_crypto(uint8_t *in, uint8_t *out, uint32_t in_len,
                         uint32_t *out_len, uint8_t *key, uint32_t key_len,
                         uint8_t *iv, uint32_t algo);
```

説明 MAC計算。 rk_mac_begin/update/finish インターフェイスを複数の計算に使用できます。 パラメーター: 入力データ in_len: 入力の長さ: 出力データ out_len: 出力キーの長さ: MAC キー key_len: キーの iv の長さ: 初期化ベクトル

algo: MACアルゴリズム(OP-TEE V1はSMをサポートしていません)、TEE_ALG_HMAC_MD5、TEE_ALG_HMAC_SHA1、

TEE_ALG_HMAC_SHA256, TEE_ALG_AES_CMAC, TEE_ALG_HMAC_SM3

##### 14.3.1.30 rk_mac_begin {#143130-rk_mac_begin}

```text
TEE_Result rk_mac_begin(crypto_ctx_t *ctx, uint8_t *key, uint32_t key_len,
                        uint8_t *iv, uint32_t algo);
```

説明 MACの複数の計算のための初期化操作。 パラメーター ctx: 暗号コンテキスト キー: MAC キー key_len: キーの長さ iv: 初期化ベクトル

algo: MACアルゴリズム(OP-TEE V1はSMをサポートしていません)、TEE_ALG_HMAC_MD5、TEE_ALG_HMAC_SHA1、

TEE_ALG_HMAC_SHA256, TEE_ALG_AES_CMAC, TEE_ALG_HMAC_SM3

##### 14.3.1.31 rk_mac_update {#143131-rk_mac_update}

```text
TEE_Result rk_mac_update(crypto_ctx_t *ctx, uint8_t *in, uint32_t in_len);
```

説明

増分MAC計算では、入力データを蓄積してMACを計算します。 パラメーター: ctx: 操作コンテキスト; で: 入力データ; in_len: 入力データの長さ.

##### 14.3.1.32 rk_mac_finish {#143132-rk_mac_finish}

```text
TEE_Result rk_mac_finish(crypto_ctx_t *ctx, uint8_t *in, uint8_t *mac,
                         uint32_t in_len, uint32_t *mac_len, rk_mac_mode_t mode);
```

説明 データの最後の部分を入力し、MACを計算するか、MACを検証します。 パラメーター ctx: 暗号化コンテキスト in: 入力データの最後の部分 in_len: mac の長さ: mode=RK_MAC_SIGN - 出力は MAC 値を計算します。 mode=RK_MAC_VERIFY - 検証される MAC 値を入力してください mac_len: mac モードの長さ: mac モードの参照

##### 14.3.1.33 rk_hkdf_genkey {#143133-rk_hkdf_genkey}

```text
TEE_Result rk_hkdf_genkey(uint8_t *ikm, uint32_t ikm_len,
                          uint8_t *salt, uint32_t salt_len,
                          uint32_t *info, uint32_t info_len,
                          uint32_t algo, uint32_t okm_len, uint8_t *okm);
```

説明HKDFキーの派生。 パラメーター ikm: 入力パスワード ikm_len: ikm 塩の長さ: 入力塩 salt_len: 塩情報の長さ: 入力情報 info_len: 情報の長さ

algo: TEE_ALG_HKDF_MD5_DERIVE_KEY、TEE_ALG_HKDF_SHA1_DERIVE_KEY、

TEE_ALG_HKDF_SHA224_DERIVE_KEY、TEE_ALG_HKDF_SHA256_DERIVE_KEY、TEE_ALG_HKDF_SHA384_DERIVE_KEY、TEE_ALG_HKDF_SHA512_DERIVE_KEY。 okm_len: 要求された派生したキーの長さ;okm: 得られたキー。

##### 14.3.1.34 rk_pkcs5_pbkdf2_hmac {#143134-rk_pkcs5_pbkdf2_hmac}

```text
TEE_Result rk_pkcs5_pbkdf2_hmac(uint8_t *password, uint32_t password_len,
                                uint8_t *salt, uint32_t salt_len,
                                uint32_t iterations, uint32_t algo,
                                uint32_t key_len, uint8_t *out_key);
```

説明 塩、反復数、パスワードを指定することで主の派生。 パラメーター パスワード: 入力パスワード password_len: パスワード塩の長さ: 入力塩 salt_len: 塩の反復の長さ: 入力繰り返しカウント algo: アルゴリズム、サポート TEE_ALG_PBKDF2_HMAC_SHA1_DERIVE_KEY key_len: キーの長さ out_key: 出力キー

#### 14.3.2 HW 暗号化 API {#1432-hw-crypto-api}

##### 14.3.2.1 rk_user_ta_cipher {#14321-rk_user_ta_cipher}

```text
TEE_Result rk_user_ta_cipher(rk_cipher_config *config, uint8_t *src, uint32_t len)
```

説明 ユーザー TA は、暗号化と復号化のためにハードウェア暗号を使用します。 パラメーターの設定:アルゴリズムタイプ、アルゴリズムモード、キーなどsrcを設定するのに用いられるアルゴリズムパラメータ:入力と出力データlen:データ長ソースコードはrk_tee_userプロジェクトにあります。

##### 14.3.2.2 rk_keylad_hmac {#14322-rk_keylad_hmac}

```text
TEE_Result rk_keylad_hmac(uint32_t algo, enum RK_OEM_OTP_KEYID otp_keyid,
                          uint32_t key_len, uint8_t *msg, uint32_t msg_len,
                          uint8_t *mac, uint32_t *mac_len)
```

説明 ユーザー TA は OTP で指定されたキーを使用して、HMAC 計算用のハードウェア暗号を呼び出します。 このインターフェイスを呼び出す前にキーを焼くためにOTP APIを参照して下さい。 インターフェイスがサポートされていない場合、一部のプラットフォームでのみサポートされます。TEE_ERROR_NOT_SUPPORTEDは返されます。 パラメーター algo: Algorithm 型 otp_keyid: OTP key_len のキーインデックス: キーの長さmsg: 入力メッセージ msg_len: 入力メッセージの長さ mac: 出力データ mac_len: 出力データの長さ ソース コード リファレンス コードは rk_tee_user プロジェクトにあります。

##### 14.3.2.3 rk_keylad_cipher {#14323-rk_keylad_cipher}

```text
TEE_Result rk_keylad_cipher(enum RK_OEM_OTP_KEYID otp_keyid,
                            rk_cipher_config *config,
                            uint8_t *src, uint32_t len);
```

説明 ユーザー TA は OTP で指定されたキーを使用して、暗号化と復号化のためのハードウェア暗号を呼び出します。 このインターフェイスを呼び出す前にキーを焼くためにOTP APIを参照して下さい。 インターフェイスがサポートされていない場合、一部のプラットフォームでのみサポートされます。TEE_ERROR_NOT_SUPPORTEDは返されます。 パラメーター otp_keyid: OTP 設定のキーインデックス:アルゴリズムの種類、アルゴリズムモード、キーの長さなどsrcを構成するために使用されるアルゴリズムパラメータ: 入力と出力データ len: データ長ソースコード:

参照コードはrk_tee_userプロジェクトにあります。

#### 14.3.3 TRNG APIの仕様 {#1433-trng-api}

##### 14.3.3.1 rk_get_trng {#14331-rk_get_trng}

```text
TEE_Result rk_get_trng(uint8_t *buffer, uint32_t size);
```

説明: ユーザ TA は、ハードウェア生成されたランダムな数値を取得します。 このインターフェイスをサポートするプラットフォームは、サポートされていないプラットフォームがTEE_ERROR_NOT_SUPPORTEDを返すだけです。 パラメーター: バッファ: 出力ハードウェアのランダムなデータ; 割り当てられたメモリは、少なくともサイズのバイトでなければなりません。 サイズ: 要求されたランダムデータの長さ。 ソースコード: 参照コードはrk_tee_userプロジェクトにあります。

#### 14.3.4 ダーive キー API {#1434-derive-key-api}

##### 14.3.4.1 rk_derive_ta_unique_key {#14341-rk_derive_ta_unique_key}

```text
TEE_Result rk_derive_ta_unique_key(uint8_t *extra, uint16_t extra_size, uint8_t *key,
uint16_t key_size)
```

説明: ユーザ TA は、ハードウェア固有のキーから派生するキーを取得します。 各チップは、生産中にハードウェア固有のキーを受信するので、その由来のキーはユニークです。 OP-TEE V1は、このインターフェイスをサポートしていません。 OP-TEE V1は、代わりにTEE_DerivekeyFromHardを使うことができます。 パラメーター: 異なるキーを導き出すための入力データ; extra_size: 入力データの長さ; キー: 派生したキー; key_size: キーの長さ。 ソースコード: 参照コードは rk_tee_user プロジェクトにあります。

#### 14.3.5 OTP APIの {#1435-otp-api}

##### 14.3.5.1 rk_otp_size {#14351-rk_otp_size}

```text
TEE_Result rk_otp_size(uint32_t *otp_size);
```

記述 ユーザ TA は安全な OTP の保護された OEM の地帯の合計のサイズを得ます。 パラメーター otp_size: OTP サイズ ソースコードを返します。参照コードは、rk_tee_user プロジェクトにあります。 詳しくは「Rockchip_Developer_Guide_OTP_EN.pdf」の「プロテクテッドOEMゾーン」をご覧ください。

##### 14.3.5.2 rk_otp_read {#14352-rk_otp_read}

```text
TEE_Result rk_otp_read(uint32_t offset, uint8_t *data, uint32_t len);
```

説明: ユーザ TA は、保護された OEM ゾーンからデータを安全な OTP で読み込みます。 パラメーター: オフセット: OTP 領域内の位置オフセットを読み込む; データ: 割り当てられたスペースで OTP データを返し、 len: 要求された読み込み長さ。 ソースコード: 参照コードはrk_tee_userプロジェクトにあります。 詳細は、Rockchip_Developer_Guide_OTP_EN.pdfの保護されたOEMゾーンセクションを参照してください。

##### 14.3.5.3 rk_otp_write {#14353-rk_otp_write}

```text
TEE_Result rk_otp_write(uint32_t offset, uint8_t *data, uint32_t len);
```

説明: ユーザー TA は、保護された OEM ゾーンにデータを安全な OTP で書き込みます。 変数: オフセット: OTP 区域内の位置のオフセットは書きます。

data: OTP に書き込むデータ; len: データの長さ。 ソースコード: 参照コードはrk_tee_userプロジェクトにあります。 詳細は、Rockchip_Developer_Guide_OTP_EN.pdfの保護されたOEMゾーンセクションを参照してください。

##### 14.3.5.4 rk_write_oem_otp_key {#14354-rk_write_oem_otp_key}

```text
TEE_Result rk_write_oem_otp_key(enum RK_OEM_OTP_KEYID key_id,
                                uint8_t *key, uint32_t key_len)
```

説明 ユーザー TA は OTP にキーを焼く。 パラメーター key_id: キーインデックスキー: OTP key_len に書き込むキー: キーソースコードの長さ rk_tee_user プロジェクトにあります。 詳しくは「OEM Cipher Key」のセクション「Rockchip_Developer_Guide_OTP_EN.pdf」をご覧ください。

##### 14.3.5.5 rk_is_oem_otp_key_written {#14355-rk_is_oem_otp_key_written}

```text
TEE_Result rk_is_oem_otp_key_written(enum RK_OEM_OTP_KEYID key_id, bool *is_written)
```

説明 キーが焼くとユーザ TA はチェックします。 キーがロックされたら、このインターフェイスはTEE_ERROR_ACCESS_DENIEDのエラーコードを返します。 変数 key_id: 主索引 is_written: 0 は燃えない、焼却されたソースコード 参照コードは rk_tee_user プロジェクトにあります。 詳しくは「OEM Cipher Key」のセクション「Rockchip_Developer_Guide_OTP_EN.pdf」をご覧ください。

##### 14.3.5.6 rk_oem_otp_key_set_read_lock {#14356-rk_oem_otp_key_set_read_lock}

```text
TEE_Result rk_oem_otp_key_set_read_lock(enum RK_OEM_OTP_KEYID key_id)
```

記述 ユーザ TA はキーを締めます。 キーがロックされると、CPUはアクセスできません。つまり、ソフトウェアはキーを読み書きする権利がないため、ハードウェア暗号化を介してのみ読み、使用することができます。 プラットフォームによってはロックキーのみがサポートされます。 パラメーター key_id: キーインデックスソースコード リファレンスコードは、rk_tee_user プロジェクトにあります。 詳しくは「OEM Cipher Key」のセクション「Rockchip_Developer_Guide_OTP_EN.pdf」をご覧ください。

## 15 PTA 説明 {#15-pta-description}

### 15.1 概要 {#151-overview}

PTAは、内部TAとしても知られるTEE OS内で埋め込まれたアプリケーションです。 PTA は、開発者に 2 つの目的で API を提供しています。TEE 内部 API では利用できない機能を実装します。開発者がメソッドを呼び出したり、API を使用して直接利用したりする機能

### 15.2 PTA機能 {#152-pta-function}

#### 15.2.1 セキュアストレージ {#1521-secure-storage}

この機能は、TEE OS によって暗号化され、セキュリティパーティション、rpmb パーティション、Android/Linux ファイルシステムに保存される重要なデータを保存するために使われます。 デフォルトでは、ユーザー TA は TEE 内部 API をセキュアなストレージに呼びますが、U-Boot は重要なデータを格納する必要があります。 そのため、PTAはセキュアなストレージインターフェースをオープンし、インターフェース内のパラメータでストレージ領域を選択することができます。

#### 15.2.2 OTP R&Wの特長 {#1522-otp-rw}

OTPは、データが書かれていると変更できないワンタイムストレージデバイスです。 TEE 内部 API は OTP インターフェイスを持たないため、PTA は OTP 読み取り関数を実装し、外部の世界へインターフェイスを提供します。 PTA OTP インターフェイスは、以下のデータをプログラムするために使用できます。

| OTPデータ | 目的 |
| --- | --- |
| セキュアブート公共ハッシュ | Secure Boot のときに公開鍵を検証 |
| AVB属性ハッシュ | AVB プロセスの属性証明書を検証する |
| OEMの暗号キー | ハードウェア暗号化/暗号化キー |
| 非保護されたOEMの地帯 | 非安全な世界にアクセスできる非敏感なOEMデータ |
| 保護されたOEMの地帯 | 安全な世界にのみアクセス可能な敏感なOEMデータ |
| TA 暗号化キー | TEE OSがロードしたときに暗号化されたTAを復号化 |
| OEM 暗号化データ | 板橋保護 |
| OEM HUK(ヒューク) | OEMのハードウェア ユニーク キー; 選択のセクションを見て下さい 強い/弱い保証 |

#### 15.2.3 ハードウェア暗号化 {#1523-hardware-crypto}

TEE 内部 API は、デフォルトでソフトウェアの暗号化と復号化機能を提供し、ハードウェア暗号化暗号化と復号化機能が PTA を介して実装され、外部の世界にインターフェイスを提供します。 PTA 暗号化インターフェースは、DES、TDES、AES、SM4 の対称暗号化と復号アルゴリズムをサポートし、OTP で指定されたキーの使用をサポートしています。 PTA 暗号インターフェースは、HMAC アルゴリズムをサポートし、OTP で指定されたキーの使用を可能にします。

#### 15.2.4 ハードウェアの乱数 {#1524-hardware-random-number}

TEE 内部 API は、真のランダムな数値インタフェースを持たないため、PTA は真のランダムな数値を取得する機能を実行し、外部の世界へのインターフェイスを提供します。 PTA TRNG インターフェイスは、ハードウェアによって生成され、真のランダムな数字の要件を満たす、任意の長さの真のランダムな数字を取得するのに役立ちます。

#### 15.2.5 ハードウェア固有のキーの派生 {#1525-hardware-unique-key-derivation}

TEE 内部 API はハードウェア固有のキーの派生インターフェイスを持たないため、PTA でこの機能は実装され、外部の世界にインターフェイスが提供されます。 HUKは各チップの生産中に注入され、HUKは真のランダムな数デバイスによって生成されたランダムな数で、各チップのHUKが異なることを確実にし、HUKから派生するキーは一意性を持っています。

### 15.3 PTA メソッドを呼び出す {#153-call-pta-method}

U-Boot 呼び出しインターフェースのソースコードは、u-boot/lib/optee_clientApi を参照し、インターフェイスの説明は Rockchip_Developer_Guide_UBoot_Nextdev_EN の Optee クライアントの章を参照します。 UserSpace のソースコードは、インターフェイスが librkcrypto を参照している。インターフェースの説明は Rockchip_Developer_Guide_Crypto_HWRNG_EN.pdf を参照する。 ユーザーTAでは、インターフェイスソースコードと、インターフェースのドキュメントのTA API説明セクションのrk_tee_userを参照してください。

## 16 参照 {#16-reference}

ARM TrustZone: https://developer.arm.com/ip-products/security-ip/trustzone GlobalPlatform: https://globalplatform.org/ このウェブサイトは、CA開発 APIリファレンス文書をダウンロードすることができます: TEEクライアントAPI仕様TA開発APIリファレンスドキュメント:TEE内部コアAPI仕様およびその他のアーキテクチャリファレンス文書。

{% endraw %}
