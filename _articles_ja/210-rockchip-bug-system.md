---
title: Rockchipバグシステム ユーザーガイド
description: Rockchipバグシステム ユーザーガイド — V1.1.3
excerpt: Rockchipバグシステム ユーザーガイド
translation_key: 210-rockchip-bug-system
slug: 210-rockchip-bug-system
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: linux
products: []
tags:
- ArmSoM
- Rockchip
- SDK
- レッドミン
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchipバグシステム ユーザーガイド

中国の/英語のRockchipバグシステムV1.1.3ソース(24/27ページ)に基づくArmSoM開発ワークフローリファレンス。 これは、ボード・ドライバーの機能ステートメントではなく、SDK サポートとレポート作成ワークフローです。特に SoC、SDK やカーネルの互換性は要求されません。 本サービスは、既存の公認アカウント、ビジネス承認、SDKアクセスが必要です。 本記事では、アクセスを許可していません。 ログイン、アカウント変更、問題の送信、ハードウェア検証は行いません。

セキュリティノート: ソース共有FTPパスワードが公開されていない、連絡先を介して権限のあるアクセスを取得する。 パスワードリセットメール画像は、対象となる完全なトークン・ベアリングURLで再確認されたコピーです。テキスト・ステップは残ります。 他のスクリーンショットは、ソース言語を保持します。 非技術章5の連絡先/苦情チャネルを削除し、6の番号付けは残っています。 ソースとカメラのリンクは、それぞれ異なるため、一緒に記録されます。 ソースパスdata/arn/trace.txtとAndroidマニフェストリストでバックティックを追跡することは、未解決のソースの問題であり、サイレントに修正されていません。 履歴サービスURLは、作業エンドポイントが検証されていないソースリファレンスです。

## 1. . 操作マニュアル {#1-operating-manual}

### 1.1 応用プロセス {#11-application-process}

Rockchip の redmine システムアクセス ウェブサイトは: https://redmine.rock-chips.com/. Redmine アカウントが自動的に作成され、アプリケーション・プロセスは次のようになります。

![SDKアプリケーションプロセス](/docs/rockchip-bug-system/assets/en-p005-flowchart.webp)

原則として、ユーザーは1つのRedmineアカウントのみを申請でき、特別な状況に応じて複数のRedmineアカウントが開設できます。 詳しくは、対応する事業やRockchipの連絡先にご連絡ください。申請をお手伝いし、承認後も受付けます。 例えば、複数のRockchipプラットフォームプロジェクトや、あなたの部門は大きくて比較的独立しています。これは、私たちとの間の不便なコミュニケーションに影響を及ぼします。

### 1.2 ログイン方法 {#12-login-method}

上記の業務プロセスが完了すると、Rockchipシステムは次のようにEメール通知「Rockchip Redmineアカウント作成の成功」を送信します。

![ソースインターフェイススクリーンショット — 6](/docs/rockchip-bug-system/assets/en-p006-figure-01.webp)

Rockchipは、作成したレッドマインアカウント、初期パスワード、および関連するメールアドレスを電子メールで送信し、Redmineアドレスに直接ログインすることができます。

### 1.3 口座を有効化 {#13-activate-account}

再峰リンクを開くと、Rockchipが指定したログイン名と初期パスワードを使用してアカウントをアクティブにします。

![ソースインターフェイススクリーンショット — 6](/docs/rockchip-bug-system/assets/en-p006-figure-02.webp)

これらの手順でRedmineにアクティブ化してログインし、Redmineのやりとりを開始できます。

### 1.4 課題の提出 {#14-submit-issue}

アカウントが有効化した後、RockchipのRedmineシステムにログインし、問題の送信ができます。 新規課題を作成する手順は次のとおりです。

#### 1.4.1 FAEプロジェクトを選択 {#141-select-the-fae-project}

下記のページ上部にあるドロップダウンリストから「FAEプロジェクト」を選択します。

![ソースインターフェイススクリーンショット — 7](/docs/rockchip-bug-system/assets/en-p007-figure-01.webp)

#### 1.4.2 新規課題の創出 {#142-create-new-issue}

. . 次のインターフェイスで、赤い箱の「新しい質問」の「+」をクリックします。

![ソースインターフェイススクリーンショット — 7](/docs/rockchip-bug-system/assets/en-p007-figure-02.webp)

. . すると、テキストボックス「Redmine通知」がポップアップ表示されます。 作業効率を向上させることができる、慎重に注意してお読みください。 読書の後、通知テキストボックスを終了するには、「确认」ボタンをクリックしてください。

![ソースインターフェイススクリーンショット — 8](/docs/rockchip-bug-system/assets/en-p008-figure-01.webp)

#### 1.4.3 課題の内容に記入 {#143-fill-in-the-content-of-the-issue}

作成した問題のページを入力すると、問題の詳細は、技術的な担当者が問題を解決するために、この説明を通じて問題の特定の要件を理解することができるので、両方の側面の作業効率を向上させることができます。

![ソースインターフェイスのスクリーンショット — 9](/docs/rockchip-bug-system/assets/en-p009-figure-01.webp)

### 1.5 属性の紹介 {#15-attributes-introduction}

追跡:欠陥、特徴、サポートおよびテストが含まれています。 実際の問題カテゴリに従って、フィールドに記入してください。 トピック: 問題について簡単に記述します。 ネーミング方法:チップモデル+SDKバージョン+問題のサマリー説明。 例えば、RK3588_Rockchip_Android13.0_SDK xx は動作しません。 説明: 問題の発生をできるだけ詳しく記述してください。異常な問題の再現、比較、対象データ、ステータス、予備分析結果などの詳細なデータについて詳しく説明してください。 10Mを超えることができない添付ファイルとして、ログ、スクリーンショット、オンサイトの写真や動画などをご用意ください。 10Mを超える場合、分析のためにRockchipに他の方法(クラウドストレージリンクなど)によって提供してください。状態: 新規、確認、フィードバック、再解決、クローズド、ハングアップ、リオープンを含む7つの状態がそれぞれあります。新しい:作成する問題; 確認済み: 問題は、エンジニアにフォローアップして、エンジニアは問題に対処するために割り当てられています。 フィードバック: エンジニアは、あなたが受け入れるか否かを確かめない問題に可能な提案を提供します。 解決する: エンジニアは、問題が解決され、あなたの検証を待っていることを信じています。 閉鎖:問題は確認され、解決されます。 問題は終了いたしました。 飢餓:問題に対する非常に効果的な解決策はありません。

再オープン:問題は解決され、後で再出現し、再開する必要があります。 優先度:低、ノーマル、緊急、即時に分割。対象バージョン:このプロジェクトに使用するSDKバージョン番号を選択してください。RKチップディーラー:特定のエージェント/ディストリビューターは、クリアされていない場合は、関連する担当者にご相談ください。製品の種類:特定の製品タイプ; Component_fae : モジュールを選択します。 確認しない場合は、他の人を選択します。 深刻な: 問題の重症度, 致命的なを含みます, 深刻な, 悪いです, 警告. 問題型:一般的な問題、特殊な問題、一般的な問題、簡単な問題;連絡先情報名 &amp; tel。 :この問題を提出したエンジニアの連絡先情報に記入してください。これにより、問題の情報とステータスをさらに伝え、確認することができます。 発生の可能性:発生確率; 問題を提出した後、Rockchipエンジニアはそれを処理します。 問題が修正された後、問題の問題を時間内に閉じて「終了」に問題のステータスを変更してください。 問題が多すぎる場合(例えば、Rockchipが提供するソリューションの後に発行状況を更新しなかった)、Redmineシステムに送信する全ての問題の処理速度に影響を及ぼします。

### 1.6 サーチ機能 {#16-search-function}

Rockchipは、バグシステムで一般的な問題を抽出し、Rockchipプラットフォームが既に処理してきた問題をいつでも自律的に検索し、学習しやすいようにしました。 リンクは: https://redmin e.rock-chips.com/projects/redmine-issues/issues

### 1.7 ハードウェアレビュー {#17-hardware-review}

RockchipプラットフォームまたはRockchipビジネスで確認されたキープロジェクトでインポートした最初のプロジェクトは、Rockchipハードウェアエンジニアによるレビューのための回路図とPCBレイアウト図を提供することを強くお勧めします(これらの2つのファイルは元の図面を提供する必要があります。そのため、レビューエンジニアは作業効率を改善し、漏れを防ぐことができます)プロジェクトに特別な要件がない場合、Rockchipは原則に一度だけチェックします(テーマとPCBレイアウトは一緒に検討する必要があります)。 特別なご要望があれば、対応するRockchipの担当者や業務にメールをお送りし、対応するスタッフに協力してお申し付けください。 Rockchip(変更なしの直接コピー)が提供するDDRテンプレートを使用することをお勧めします。DDRテンプレートはシミュレートされ、大量の顧客によって製造され、システムの安定性と信頼性を保証します。 変更は、Rockchipに確認のために提出され、プロジェクトの進捗状況に影響を及ぼさないため、Rockchipの事業調整リソースシミュレーションに連絡する必要があります。

機密性などの特別な理由で回路図とPCBレイアウトの元の文書を提供できない場合は、エンジニアが現場のレビューのためにRockchipオフィスに図面を持参することができます(これは事前の予約が必要です:図面のレビューに協力する技術者が深セン、福州または上海に割り当てられる可能性があるため)。

## 2. . 複数ユーザー {#2-multi-user}

### 2.1 簡単な紹介 {#21-brief-introduction}

個人情報アカウントの基本的な情報、言語、複数のメール同時利用、メール通知のステータスなどを設定し、Redmineシステムの個人アカウント設定を導入しています。 Redmineインターフェイスの右上隅にある「マイアカウント」をクリックします。

![ソースインターフェイススクリーンショット — 11](/docs/rockchip-bug-system/assets/en-p011-figure-01.webp)

続いて、次の「マイアカウント」設定ページに入ります。

![ソースインターフェイススクリーンショット — 11](/docs/rockchip-bug-system/assets/en-p011-figure-02.webp)

### 2.2 利用方法 {#22-usage-method}

#### 2.2.1 基本情報の設定 {#221-setting-basic-information}

「マイアカウント」画面の下部では、最初の名前、姓、メールアドレスを設定できます。

![ソースインターフェイススクリーンショット — 12](/docs/rockchip-bug-system/assets/en-p012-figure-01.webp)

注意:お客様の特定の会社名と作業メールアドレスを使用して、Rockchipの識別とメンテナンスを容易にしてください。

#### 2.2.2 システム言語の設定 {#222-setting-system-language}

. . 「マイアカウント」画面の下部にある「言語」をクリックし、ご希望の「言語」を選択します。

![ソースインターフェイススクリーンショット — 12](/docs/rockchip-bug-system/assets/en-p012-figure-02.webp)

. . 「言語」ドロップダウンリストから特定の言語を選択し、「保存」をクリックします。

![ソースインターフェイススクリーンショット — 13](/docs/rockchip-bug-system/assets/en-p013-figure-01.webp)

#### 2.2.3 メール通知の設定 {#223-setting-email-notification}

プロジェクト要件に応じてRedmineシステムプッシュメール通知の内容をセットできます。 a. 「マイアカウント」インターフェイスの右側にある「メール通知」をクリックしてドロップダウンリストからクリックします。

![ソースインターフェイススクリーンショット — 14](/docs/rockchip-bug-system/assets/en-p014-figure-01.webp)

. . 要件に応じて、対応するメール通知を選択します。 次のオプションは、選択したプロジェクトのすべてのプロジェクトでのイベントのために、私が見るものだけのために、または私が見ているものだけのために、私が見るものやlだけに割り当てられているものだけのために、私が見るものや私はイベントの所有者であるために、任意のイベントのために利用可能です

![ソースインターフェイススクリーンショット — 15](/docs/rockchip-bug-system/assets/en-p015-figure-01.webp)

. . 提出された変更の通知が不要な場合は、「提出された変更の通知を送信しない」を選択してください。

![ソースインターフェイススクリーンショット — 15](/docs/rockchip-bug-system/assets/en-p015-figure-02.webp)

#### 2.2.4 複数のユーザーの設定 {#224-setting-multiple-users}

複数のメールボックスが同時に「課題」の更新情報を同時に受け取れるので、時間内に進捗状況を把握し、問題の解決の効率性を加速できるように、Redmineアカウントを複数人で利用することができます。 「マイアカウント」インターフェイスの右上隅にある「メール」をクリックします。

![ソースインターフェイススクリーンショット — 16](/docs/rockchip-bug-system/assets/en-p016-figure-01.webp)

. . それから次のインターフェイスは、電子メールを加えます、保存するために「加えて下さい」を現れます。

![ソースインターフェイススクリーンショット — 16](/docs/rockchip-bug-system/assets/en-p016-figure-02.webp)

. . メールアドレスが正常に追加された後、"Emailアドレス"のメインメールアドレスに"Issues"の動的な情報を受信することができ、次の「Email」リストのメールアドレスはこの情報を得ることができます。

![ソースインターフェイススクリーンショット — 17](/docs/rockchip-bug-system/assets/en-p017-figure-01.webp)

d 追加が成功すると、2.2.1 設定基本情報にメールアドレスがメール通知されます。

![ソースインターフェイススクリーンショット — 17](/docs/rockchip-bug-system/assets/en-p017-figure-02.webp)

. . 電子メールユーザーの辞任などのスタッフの変更の場合、メーリングリストの職業やプロジェクトの機密性を避けるために、リストから削除してください。

![ソースインターフェイスのスクリーンショット — 18](/docs/rockchip-bug-system/assets/en-p018-figure-01.webp)

. . 削除が成功すると、2.1.1に設定されたメールアドレスがEメール通知を受け取ります。

![ソースインターフェイスのスクリーンショット — 18](/docs/rockchip-bug-system/assets/en-p018-figure-02.webp)

#### 2.2.5 パスワード変更 {#225-change-password}

. . 「マイアカウント」インターフェイスの右側にある「パスワードの変更」ボタンをクリックし、UIがポップアップ表示されます。

![ソースインターフェイスのスクリーンショット — 18](/docs/rockchip-bug-system/assets/en-p018-figure-03.webp)

. . 現在のパスワードと新しいパスワードを入力した後、"適用"ボタンをクリックし、次のインターフェイスがポップアップ表示されます。つまり、変更は成功します。

![ソースインターフェイスのスクリーンショット — 19](/docs/rockchip-bug-system/assets/en-p019-figure-01.webp)

. . 同時に、メールによる通知が届きます。

![ソースインターフェイスのスクリーンショット — 19](/docs/rockchip-bug-system/assets/en-p019-figure-02.webp)

#### 2.2.6 パスワードの取得 {#226-retrieve-password}

ご利用中のパスワードを忘れた場合は、基本情報の設定2.2.1にメール登録パスワードを設定することができます。 正式なRockchipアドレス: https://redmine.rock-chips.com/login を開き、「パスワードの紛失」ボタンをクリックします。

![ソースインターフェイススクリーンショット — 20](/docs/rockchip-bug-system/assets/en-p020-figure-01.webp)

. . 次のインターフェースでは、基本情報の設定とボタン「送信」のメールを2.2.1に入力します。

![ソースインターフェイススクリーンショット — 20](/docs/rockchip-bug-system/assets/en-p020-figure-02.webp)

. . 投稿が成功すると、次のメッセージが表示されます。

![ソースインターフェイススクリーンショット — 20](/docs/rockchip-bug-system/assets/en-p020-figure-03.webp)

d. . 2.2.1 基本情報の設定メールアドレスを表示した場合は、ログイン名と次のリンクが表示されます。

![パスワードリセットメール(英語のソースコピーを赤字で処理し、URLを完全にリセット)](/docs/rockchip-bug-system/assets/en-p021-figure-01-redacted.webp)

. . 上記リンクを開いたら、アカウントに新しいパスワードを入力してください。

![ソースインターフェイスのスクリーンショット — 21](/docs/rockchip-bug-system/assets/en-p021-figure-02.webp)

. . 上記のパスワードが設定された後、ログインページに移動して、再度ログインし、2.2.1設定基本情報は次のメッセージが表示されます。

![ソースインターフェイスのスクリーンショット — 21](/docs/rockchip-bug-system/assets/en-p021-figure-03.webp)

## 3. . システム上の材料の紹介 {#3-introduction-to-materials-on-the-system}

本サービスでは、一部のRockchipプラットフォームのマテリアルが分離され、Redmineおよび対応するFTP上に設置され、お客様が確認できるように便利です。詳細は、https://redmine.rockchip.com.cn/projects/f ae/documentsを参照してください。 主に下記のものを含みます:プラットフォームの技術的な変更通知、プラットフォームキー材料(フラッシュ、DDR、eMMC、Wi-Fi、カメラ)のサポートリストなど。

### 3.1 FTPサーバー {#31-ftp-server}

FTPでは、(FTPアドレス :ftp://www.rockchip.com.cn ;アカウント名:rkwifi; パスワード: [承認された連絡先を介して保存])プラットフォームの一般的な材料を格納します。 次のようにします。 Wi-Fiサポートリスト、ドライバ、認証ツールはこのFTPを通じて取得できます。 Wi-Fi/BT のデバッグするときは、添付ファイル、解析、トラブルシューティング関連の問題を参照することができます。 (01-Wifi、02-BT、11-Linux プラットフォーム) 機能パッチをカスタマイズしました。 (05 パッチ: マルチウィンドウ、色温度調整、マルチ U ディスクのマルチパーティションマウント、エコーキャンセルとノイズリダクションパッチ、HDMI_IN、a2dpsink Bluetooth スピーカーパッチなど) アプリケーションソースコード; (06- あらゆる種類のソースコード:プレーヤー、pcbaテスト、ストレステスト、Wifidisplay、OtaUpdateなど) メインストリームチッププラットフォーム用のデータシート;(08-Datasheet) Linuxプラットフォームに関する材料;(11-Linuxプラットフォーム:DPDKを含む、Wi FiやBTなどのさまざまなアプリケーションのためのソースコードは、Androidプラットフォームでサポートされている) Googleセキュリティパッチ;(10-Security_Patch) RKIVEハードウェアアクセラレーションモジュールのドキュメントとパッチ。 (12-Rockchip_RKIVE_Simulator_release) SDKバージョンとメインストリームプラットフォームの対応するSDKリリースドキュメント; (13- Rockchip_SDK_Release_Note)

### 3.2 Redmineドキュメントバー {#32-redmine-document-bar}

Redmineのドキュメントバー:キー素材リスト、SDKプラットフォームサポートリスト、リリースされたプラットフォームパッチ、技術的な変更通知をリストするhttps://redmine.rock-chips.com/projects/fae/documents,、次の詳細をご紹介します。

#### 3.2.1 パッチリリース {#321-patch-release}

RedmineアクセスURLは:https://redmine.rock-chips.com/projects/rockchip_patch/issues

#### 3.2.2 EVB板材 {#322-evb-board-materials}

RedmineアクセスURLは:https://redmine.rock-chips.com/projects/fae/urllist

#### 3.2.3 テクニカルサマリーレポート {#323-technical-summary-report}

RedmineアクセスURLは:https://redmine.rock-chips.com/projects/fae/boards/6

#### 3.2.4 ハードウェア参照の設計版およびDDRのテンプレートのリスト {#324-hardware-reference-design-versions-and-ddr-template-list}

RedmineアクセスURLは、さまざまなチッププラットフォームでサポートされているハードウェア設計バージョンとDDRテンプレートとバージョンを含むhttps://redmine.rock-chips.com/documents/116,です。 本バージョンより下段のリソースを取得する場合は、RK素材から取得するウィンドウの最新バージョンをご使用ください。

#### 3.2.5 主要コンポーネントのフラッシュ サポート リスト {#325-key-component-flash-support-list}

RedmineアクセスURLは、https://redmine.rock-chips.com/documents/46です。

#### 3.2.6 主要コンポーネント DDR サポート リスト {#326-key-component-ddr-support-list}

RedmineアクセスURLは、https://redmine.rock-chips.com/documents/49です。

#### 3.2.7 主要コンポーネント eMMC サポート リスト {#327-key-component-emmc-support-list}

RedmineアクセスURLは、https://redmine.rock-chips.com/documents/50です。

#### 3.2.8 主要コンポーネント Wi-Fi サポートリスト {#328-key-component-wi-fi-support-list}

RedmineアクセスURLは、Wi-Fiサポートリスト、運転、認証ツールなどと関連しているhttps://redmine.rockchip.com.cn/documents/52,で、FTP経由で取得できるアドレスです。これは、メールアドレスです: ftp://www.roc kchip.com.cn; 口座名: rkwifi; パスワード: [承認された連絡先を介して保存]

#### 3.2.9 主要コンポーネントカメラサポートリスト {#329-key-component-camera-support-list}

RedmineアクセスURL:https://redmine.rock-chips.com/documents/50中国ソース:https://redmine.rockchip.com.cn/documents/53 . ソースが競合する; 意図したリソースを検証します。

#### 3.2.10 SDK 対応バージョンとリリースドキュメント {#3210-sdk-supported-versions-and-release-documents}

RedmineアクセスURLは:https://redmine.rock-chips.com/documents/117 ハードウェアの最初のバージョンのキー素材(Flash、eMMC、DDR、Wi-Fi)は RK AVL のリストにある必要があります。そうしないと、PCB が返した後にシステムを実行できない場合、問題を修正するために非常に困難です。 今後、Rockchipを共同作業し、互換性のある材料(フラッシュ、DDR、eMMC、Wi-Fi、カメラなど)を確認したい場合は、アプリケーション用のRockchipの対応するビジネスやインターフェイスの担当者に電子メールを送信してください。 中国ソース追加:カメラはAVLの第一板コンポーネントに含まれています。追加の互換性のあるコンポーネントを要求する前に、基本的なWiFiとカメラ操作を確立します。

## 4. . 現場のテクニカルサポート {#4-on-site-technical-support}

お客様のプロジェクトスケジュールや特定の問題の状況に応じて、Rockchipは適切なエンジニアが現場でテクニカルサポートサービスを提供するように手配します。 オンサイトテクニカルサポートには、現場のサポートやRockchipエンジニアがお客様の現場でサポートする2つの方法があります。

### 4.1 Rockchipのオンサイトサポート {#41-on-site-support-in-rockchip}

次のケースでは、オンサイトレビュー図(回路図とPCBレイアウト図)のRockchipに現場のサポートを適用することができます。 Rockchipハードウェアや試験のためのラボが必要です。 問題を解決するためにRockchipの特別なソフトウェアおよびハードウェアプラットフォームが必要です。 バグシステム通信を通じて解決できない問題は、再生産環境の構築など、現場での協力を必要としています。 協力する特別なハードウェアプラットフォームが必要です。 バグシステム処理速度は、現在のプロジェクト進捗状況に満たすことはできません。キープロジェクトでは、緊急作業が必要です。 これらの問題はすべて、Rockchipのオンサイト処理に少なくとも1日(作業日)前に行われる必要があります。任命方法は、対応するRockchipビジネスや技術的なインターフェース担当者と通信することです。同意した後、Rockchipは、顧客の特定の問題に応じて現場でサポートするために上海、深セン、または福州の適切なエンジニアを手配します。

### 4.2 顧客企業におけるオンサイトサポート {#42-on-site-support-in-customers-company}

以下では、現場サポートの為に、Rockchipエンジニアが貴社に進出することも可能です。 デッサンを見直して下さい、主に一緒にデッサンを(回路図およびPCBのレイアウト)見直すためにRockchipを要求します;Rockchipのエンジニアはテストおよび確認のためのあなたの実験室に行きます要求します;

問題解決のために特別なソフトウェアとハードウェアプラットフォームが必要です。バグシステム通信を解決できない問題、および生産ラインの問題や再生産環境の構築など、現場の協力を必要としています。 協力する特別なハードウェアプラットフォームが必要です。 バグシステムの処理速度は、プロジェクトの現在の進捗状況にもはや満たすことはできません。 主なプロジェクトは、緊急タックを必要とします。 これらの問題は、Rockchipがサイト上のこれらの問題に対処するために、少なくとも2日前に予約をする必要があります(営業日)。 任命方法は、まず、Rockchipの対応するビジネスや技術的なインターフェイスの担当者と通信することです。同意した後、Rockchipは、顧客の特定の問題に応じて現場でサポートするために上海、深セン、または福州の適切なエンジニアを手配します。 一般的に、現場のサポートのためにRockchipに行くことをお勧めします。 お客さま会社に限らず、現場で解決できる限られた問題が限られているため。

## 6. .. 型式:Q&amp;A {#6-qa}

### 6.1 ソフトウェアケースの事例を提出する {#61-submit-an-example-of-a-software-case}

問題の解決をできるだけ早く解決し、通信コストを削減するために、ここに例を示します。

#### 6.1.1 質問を提出するために必要な情報 {#611-information-required-to-submit-a-question}

a. logcat とカーネルログ; logcat 情報: シリアルポートまたは adb シェルがコマンド logcat -v 時間を入力します(多くの干渉情報がある場合、有効なログをキャプチャする前に logcat -c を実行するのが最善です。例えば、apk を起動するときに例外が発生します。 それから、良いログは、apk を起動する前に logcat -c を実行し、logcat -v 時間を実行し、取得された情報はキー情報を見つけるのが容易であるように、apk を起動することです。カーネル情報: シリアルポートまたは dmesg コマンドを実行する adb シェルから直接出力します。 アプリケーションが応答しなくなったり強制的に閉じられたりすると、トレースファイル(data/arn/trace.txt)が提供されます。 b. Rockchipエンジニアが指示に従って再複製し、問題の再現ができる基本的な動作プロセス。 c. sdkバージョン情報の確認、RK3588 Linux SDK の取得など

```text
~/linux_rk3588/.repo/manifests$ ls  rk3588_*
rk3588_linux_release.xml  rk3588_nvr_linux.xml

rk3588_linux:
RK3588_Linux5.10_SDK_Note.md            rk3588_linux_beta_v0.1.1_20220421.xml
rk3588_linux_release_v1.0.2_20220820.xml  rk3588_linux_release_v1.0.5_20221120.xml
rk3588_linux_release_v1.1.1_20230520.xml
rk3588_linux_alpha_v0.0.1_20220115.xml  rk3588_linux_release_v1.0.0_20220520.xml
rk3588_linux_release_v1.0.3_20220920.xml  rk3588_linux_release_v1.0.6_20221220.xml
rk3588_linux_release_v1.2.0_20230620.xml
rk3588_linux_beta_v0.1.0_20220414.xml   rk3588_linux_release_v1.0.1_20220620.xml
rk3588_linux_release_v1.0.4_20221020.xml  rk3588_linux_release_v1.1.0_20230420.xml
rk3588_linux_release_v1.2.1_20230720.xml

rk3588_nvr_linux:
rk3588_linux_nvr_release_v1.0.0_20220304.xml  rk3588_linux_nvr_release_v1.3.0_20220805.xml
rk3588_linux_nvr_release_v1.5.0_20230105.xml
rk3588_linux_nvr_release_v1.1.0_20220418.xml  rk3588_linux_nvr_release_v1.4.0_20221015.xml
rk3588_linux_nvr_release_v1.6.0_20230510.xml
rk3588_linux_nvr_release_v1.2.0_20220610.xml  rk3588_linux_nvr_release_v1.4.1_20221114.xml
RK3588_Linux_NVR_SDK_Note.md
```

問題の提出時、SDKの正しいバージョンを選択することに加えて、SDKのアップデートされたマイナーバージョンもお伝えください。rk3588_linux_release_v1.2.1_20230720.xmlまたはrk3588_linux_nvr_release_v1.6.0_20230510.xml。 たとえば、RK3588 Android13 を取る:

```text
~/rockchip_android13.0_sdk_release/.repo/manifests/include$ ls
partner_gms_express.xml      rk3326_repository.xml  rk3528_repository.xml
rk356x_repository.xml  rk_checkout_repository.xml
partner_modules_express.xml  rk3399_repository.xml  rk3562_repository.xml
rk3588_repository.xml  rk_modules_repository.xml`
```

上記では、SDKの正しいバージョンを選択することに加えて、問題の提出時にSDKの更新マイナーバージョン(rk3588_repository.xmlやrk3399_repository.xmlなど)もお伝えください。 RKメンテナンスのAndroidバージョンを以下にチェックしてください。

```text
~/rockchip_android13.0_sdk_release/.repo/manifests/include$ cat rk3588_repository.xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <project path="device/rockchip/rk3588" name="rk/device/rockchip/rk3588" remote="rk"
revision="refs/tags/android-13.0-mid-rkr5" />
</manifest>
```

ここで "android-13.0-mid-rkr5" は、RK3588 android13 R5バージョンです。

[ArmSoM Docs](https://docs.armsom.org/)

[Rockchipレッドマイン](https://redmine.rock-chips.com/)

{% endraw %}
