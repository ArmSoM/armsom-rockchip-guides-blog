---
title: ユーザー事例：Sige7 で構築するモジュール式ポータブル NAS「ArmSoMNAS」
description: UberNAS コミュニティのプロジェクトが、ArmSoM Sige7、デュアル NVMe 拡張、UPS、OLED、Armbian／OpenMediaVault を組み合わせ、コンパクトな構成とフル装備のポータブル NAS を試作しました。
excerpt: 小型 SBC から持ち運べるネットワークストレージへ。ArmSoMNAS ユーザープロジェクトのストレージ、バッテリー、表示モジュールを紹介します。
translation_key: armsomnas-sige7-portable-nas
slug: armsomnas-sige7-portable-nas
lang: ja
date: '2026-11-11'
author: ArmSoM 編集部
category: projects
products:
- Sige7
tags:
- ArmSoMナ
- Sige7
- RK3588
- NAS
- NVMe
- 腕の動画
- オープンソース
- ユーザーストーリー
image: /assets/armsomnas-case/compact-desktop.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

ポータブルストレージは、ノート PC に接続するドライブだけではありません。UberNAS コミュニティの開発者は、持ち運べて、ネットワーク経由でファイルを共有でき、必要に応じてバッテリーやディスプレイを追加できる小型 NAS を目指しました。演算基盤に ArmSoM Sige7 を選び、デュアル NVMe 拡張、UPS、OLED を組み合わせたモジュール式の試作機を製作しました。

本事例は提供されたプロジェクト資料に基づき、プロジェクト名を **ArmSoMNAS** としています。Sige7 を使った設計を中心に紹介します。掲載するモジュールや写真はユーザープロジェクトのものであり、Sige7 に標準付属するアクセサリーではありません。

[![デスクトップ設定のコンパクトプロトタイプで、プロジェクトチームによって撮影。](/assets/armsomnas-case/compact-desktop.webp)](/assets/armsomnas-case/compact-desktop.webp)

※プロジェクトチームで撮影したデスクトップ設定のコンパクトプロトタイプ※

## 5台から小型NVMe設計へ {#from-five-sata-drives-to-a-smaller-nvme-design}

以前はRK3568の周りのモバイルNASを5つのM.2 SATAストレージポジションで開発しました。 次の設計では、より小さなエンクロージャ、NVMeストレージ、2.5GbE接続が欲しかった。 Sige7の2つの2.5GbEポートとリアM.2 PCIe 3.0 x4コネクタは、その選択に集中しました。

コンパクトなSBCから、プロセッサボードをゼロから開発せずに、チームにストレージ、パワー、エンクロージャの設計を整理することができます。 デュアルドライブモジュール、ポータビリティ、アセンブリに取り組むことができる。

## コンピューティングと接続基盤 {#a-computing-and-connectivity-foundation}

[公式 Sige7 ドキュメント](https://docs.armsom.org/armsom-sige7)は、RK3588、デュアル 2.5GbE と M.2 PCIe 3.0 x4 を確認します。 このプロジェクトでは、コンピューティング、ネットワーク、ストレージのコネクティビティを1つのコンパクトなプラットフォームに持ち込むことが大切です。

| パート | プロジェクトの役割 |
| --- | --- |
| Sige7 ボード | Linux およびネットワークストレージサービスを実行 |
| 二重2.5GbE | 有線共有とネットワーク接続の設計をサポート |
| パソコン2台 本体3.0 x4 | プロジェクトのカスタムツインNVMeモジュールを接続 |
| モジュラーエンクロージャ | UPS の有無にかかわらず、組み合わせを交換し、表示 |

インターフェイス仕様はファイル転送のベンチマークではありません。 マテリアルには、持続的な読み書き、デュアルドライブのコンポレーション、リンクアググレーションの結果が含まれていないため、スループットはシステム全体で測定する必要があります。

## Twin NVMe はストレージを別々のモジュールにします {#twin-nvme-makes-storage-a-separate-module}

ツインNVMeは、Sige7の背面にあるM.2インターフェイスに接続された2つのM.2 NVMeスロットを備えた拡張PCBです。 モジュールとして貯蔵を扱うことはSSDの選択、アセンブリ高さおよび冷却を精製する部屋を作成します。

[![ツインNVMeプロトタイプを1台搭載し、2台目表示。](/assets/armsomnas-case/twin-nvme-module.webp)](/assets/armsomnas-case/twin-nvme-module.webp)

※SSD搭載のNVMeプロトタイプと2番目のスロットを1つ搭載。*

ソースは、ストレージオプションとして RAID 0 と RAID 1 を記述しますが、拡張ボードの PCIe トポロジー、 per-drive リンク幅、または完全な互換性リストを公開しません。 2つのスロットは2つの独立したx4リンクとして読み込まれません。 モジュールのリビジョン、ドライバー、SSD、システムイメージの要件から再生成されます。

RAID 0 はストライピングによって容量を利用しますが、ドライブ 1 台の故障に耐える冗長性はありません。RAID 1 はデータをミラーリングし、ドライブ 1 台が故障した場合の可用性を高めます。どちらも、重要なファイルを独立して保存し復元できるバックアップの代わりにはなりません。

## 固定電源から離れた使用のためのUPS {#a-ups-for-use-away-from-a-fixed-power-supply}

無線LANは、18650の形状の要素とUSB HID通信でRP2040に基づくスマートバッテリーコントローラーの2つのLiFePO4セルを使用します。 ソースは「RPi 2040」と書いています。この記事では、モジュールのドキュメントに対する確認の対象となる、従来のチップ名を使用します。

[![供給されたプロジェクト材料からのUPSモジュールそして電池のホールダー。](/assets/armsomnas-case/ups-module.webp)](/assets/armsomnas-case/ups-module.webp)

※UPSモジュール、付属のプロジェクト素材から電池ホルダーを取り付けます。*

保存やネットワーク活動を制限することなく、約1.5時間稼働する作業者レポートです。 バッテリー容量、SSDモデル、ワークロード、カットオフ条件は指定されません。 これは、標準のArmSoMランタイム保証ではなく、プロトタイプの作者の説明です。

パワーハンドオーバー、バッテリーレポーティング、低バッテリシャットダウンを一緒に検証する必要があります。 USB HID のサポートは、完全なシャットダウンパスが実装されていないだけではありません。

## OLEDとボタンはデバイスにステータスを持たせます {#oled-and-buttons-bring-status-to-the-device}

ディスプレイモジュールは、OLEDを2つのソフトウェア定義ボタンと組み合わせます。 恒久的に取り付けられたモニターがなくても、ローカルの状態と簡単なやり取りの場所を提供します。

[![ネットワークおよびUSBのコネクター上のOLEDおよび2ボタン モジュール。](/assets/armsomnas-case/oled-buttons.webp)](/assets/armsomnas-case/oled-buttons.webp)

*ネットワークとUSBコネクタの2つのボタンモジュール。*

ネットワークアドレス、バッテリーの状態、ストレージ状態は便利なインターフェイスの指示です。 それらは開発の提案です:供給された材料はすべての実装された表示ページかボタンの行為リストしません。

## 2つの構成、1つのモジュラー アプローチ {#two-configurations-one-modular-approach}

Sige7 と Twin NVMe は、デスクトップストレージの小型プロトタイプを生成します。 UPS、OLED、ボタンを追加することで、より充実したモバイルシステムが生まれます。 ユーザーは、常にすべてのコンポーネントを運ぶのではなく、タスクに合ったモジュールを選択できます。

[![完全装備のプロトタイプのネットワーク、USBおよび表示パネル。](/assets/armsomnas-case/assembled-front.webp)](/assets/armsomnas-case/assembled-front.webp)

※設備の整った試作のネットワーク、USB、ディスプレイパネル※
[![コネクターパネルと、装備の完全試作のエンクロージャー。](/assets/armsomnas-case/assembled-rear.webp)](/assets/armsomnas-case/assembled-rear.webp)

※その他コネクタパネルと、装備の完全試作のエンクロージャー*

試作は、フィン付きアルミニウムエンクロージャを使用します。 ケースはパッシブ冷却を記述し、設定オプションとしてアクティブな冷却についても言及します。 ファンの要件は、SSD、持続負荷、周囲温度およびエンクロージャの設計に依存します。 これらの条件をカバーする熱テストは供給されません。

[![持ち運びケースに試作・ケーブルを施し、ポータブルフォーマットをイラスト化。](/assets/armsomnas-case/travel-kit.webp)](/assets/armsomnas-case/travel-kit.webp)

※持ち運びケースに試作・ケーブルを施すことで、携帯形式を照らします。*

フォーマットは、旅行ファイル共有、メディアアーカイブ、フィールドデモンストレーション、小さなホームラボでさらに作業を促します。 これらは、アプリケーションアイデアであり、完成した展開の証拠ではありません。

## ArmbianとOpenMediaVaultはソフトウェアベースを提供します {#armbian-and-openmediavault-provide-the-software-base}

このプロジェクトでは、Armbian が Linux ベースとして使用し、NAS 管理用の OpenMediaVault を使用します。 現在の[Armbian Sige7](https://armbian.com/boards/armsom-sige7)は、コミュニティのサポートをイメージして識別します。 プロトタイプの配布、カーネルおよびOpenMediaVaultバージョンは未指定です。 セットアップを再現する際に一致する文書を録音し、フォローしてください。

[OpenMediaVault](https://www.openmediavault.org/)は、Webベースのストレージと共有管理を提供します。 ディスク、サービス、ステータスを 1 つのインターフェイスに持ち込むと、Linux ボードを管理可能な NAS に変換できます。 RAID、UPSの統合および余分特徴は版および構成に依然として依存します。

[![OpenMediaVault リファレンススクリーンショットは、ケースに付属しています。 複数のドライブ、容量、温度、稼働時間は、このデュアルドライブのプロトタイプの測定ではありません。](/assets/armsomnas-case/omv-reference-dashboard.webp)](/assets/armsomnas-case/omv-reference-dashboard.webp)

※OpenMediaVault 参照スクリーンショットは、ケースに付属しています。 複数のドライブ、容量、温度、稼働時間は、このデュアルドライブのプロトタイプの測定ではありません。*

## コミュニティの発展 {#developing-with-the-community}

著者は、ポータブルNASの仕事をいかに共有するかを説明します。 UberNASニュースとUberNASコミュニティにより多くの熱意をもたらしました。 ハードウェア、ソフトウェア、ホームラボの使用に関するディスカッションでは、デザインを使用できる人から開発者のフィードバックを提供します。

ArmSoMNAS は、実践的なパスを説明します。Sige7 は、コンピューティングとコネクティビティ基盤を供給し、ユーザーはストレージ、パワー、インタラクションモジュール、Linux ソフトウェアおよびコミュニティエクスペリエンスを開発し、それらを一緒に提供するのに役立ちます。

## 独自のArmSoMNASプロジェクトを開始 {#start-your-own-armsomnas-project}

主要な電源の問題から離れた操作、バックアップの動作など、必要なドライブの数を決定します。 ボード、ストレージモジュール、パワーシステム、エンクロージャを選択します。 有効なドライブ列挙、持続させたコピー、温度、力の手持ちおよび回復。 これは、拡張ハードウェアの完全スキーマ、BOM、または再現可能なインストールスクリプトではなく、ユーザーストーリーです。

- [Arm SoM Sige7](https://www.armsom.org/sige7)
- [Sige7 ハードウェアと開発文書の読み込み](https://docs.armsom.org/armsom-sige7)
- [Sige7用Arbian画像の修正](https://armbian.com/boards/armsom-sige7)
- [OpenMediaVaultの探索](https://www.openmediavault.org/)
- [UberNASコミュニティを訪問し、ソース素材にリンク](https://t.me/UberNasCommunity)

ユーザが作成したUberNASコミュニティ素材から、ケースや写真が届きます。 オリジナルエンクロージャマークやダッシュボードコンテンツを保持しています。 新規のArmSoMハードウェアテストは行っておりません。現在販売している標準キットには試作は提示されません。
