---
title: RockchipSDKアプリケーションと同期ガイド
description: RockchipSDKアプリケーションと同期ガイド — V1.1.8
excerpt: RockchipSDKアプリケーションと同期ガイド
translation_key: 211-rockchip-sdk-application-and-synchronization
slug: 211-rockchip-sdk-application-and-synchronization
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: development
products: []
tags:
- ArmSoM
- Rockchip
- SDK
- ギット
- リポジトリ
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# RockchipSDKアプリケーションと同期ガイド

中国および英語のRockchipRK-YH-YF-801 V1.1.8ソース(2025-10-24)に基づいて、完全な技術アプリケーション、承認、同期、SDKバージョン、ツール、トラブルシューティングコンテンツを保持します。 元の章4には、連絡先/苦情情報のみが含まれており、カバー法的、聴衆およびリビジョンページとともに削除されます。 他のチャプター番号は変更されません。 143-row SDK の行列と推奨星は、現在のメンテナンス状況やArmSoM ボードサポートのコミットメントではなく、歴史上のソースレコードです。 口座の申請、ダウンロード、キー変更、リポジトリ削除、ハードウェアテストは行いません。

セキュリティ: .pub の公開鍵のみを、秘密鍵、.git-credentials または認可トークンだけを提出してください。 ソース “public-key backup” コマンドは、すべての ~/.ssh をアーカイブし、プライベートキーを含むことができます。そのバックアップへのアクセスを暗号化して制限します。 パスワードレスキー、StrictHostKeyChecking no と ソースの未知のホストを受け入れることは一般的なセキュリティ勧告ではありません: ホストの指紋を独立して確認し、組織の鍵保護規則に従う。 リポジトリ削除、--force-sync、上書き操作はローカル変更を失う可能性があります。 バックアップして、最初に正確なターゲットを確認します。

ソースの違い:英語は3つの承認ファイルとリストを2つだけ言います。 2つの中国語のカウントが使用されます。 Linux ツールは、英語ツールではなく中国語ツールを次のツールに追随します。 英語では、ベースパッケージが間違っている。そのタイトルは中国直接サーバー同期に続いている。 英語版のToyBrickリストからRK1808を追加。 英語でのパブリックキーサブセクションは、実際にRedmineアカウントのアクティベーションメールを表示します。元のスクリーンショットはこの明確に保持されます。 ほとんどのインターフェイスイメージは中国/標準です。 確認済みの画像のみが使用され、コンタクトフッターはクロップドと連絡先専用のスクリーンショットが省略されます。 リリースノートのスクリーンショットのコマンドは水平に切り離され、完全な実行可能コマンドとして処理されてはならない。

Source code は文字通り保持され、実行可能を保証するものではありません。英語の ssh-keygen メールには Markdown リンクの構文が含まれているものもあります。一部の -p オプションでは en dash –p 、 gitconfig には • 箇条書き、バックアップファイル名は id_ras_backup.gz です。 実際のコマンドの構文をチェックして、これらのソースの書式やスペルの問題はサイレントに修正されていない。

<!-- source:en p5 unit:38 -->

## 1. . 操作マニュアル {#1-operating-manual}

<!-- source:en p5 unit:39 -->

パブリックキー、SDKアプリケーションフォーム、データ受信ウィンドウなど、RockchipSDKアプリケーションプロセスを導入します。

<!-- source:en p5 unit:40 -->

### 1.1 SDKの取得のためのプロセスと手順 {#11-process-and-steps-for-obtaining-a-sdk}

<!-- source:en p5 unit:41 -->

Rockchip SDK を取得するには、以下を実行します。

<!-- source:en p5 unit:42 -->

#### 1.1.1 操作プロセス {#111-operating-process}

<!-- source:en p5 unit:43 -->

リリースされたソフトウェア素材を含む、RockchipSDKのアプリケーションプロセスは、以下に示します。

<!-- source:en p5 unit:43f -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p005-application-flow.webp)

<!-- source:en p5 unit:44 -->

#### 1.1.2 情報登録フォームに必要事項を記入 {#112-fill-out-the-information-registration-form}

<!-- source:en p5 unit:45 -->

初めてRockchipと連携して新しいユーザーである場合、両当事者間の関連ビジネス契約に署名した後、システムが「Rockchip顧客情報フォーム」通知メールを押し、会社の登録情報を次のように記入します。

<!-- source:en p6 unit:46 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p006-figure-01.webp)

<!-- source:en p6 unit:47 -->

「情報フォームの入力」リンクをクリックすると、登録情報は次のとおりです。

<!-- source:en p7 unit:48 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p007-figure-01.webp)

<!-- source:en p7 unit:49 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p007-figure-02.webp)

<!-- source:en p8 unit:50 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p008-figure-01.webp)

<!-- source:en p8 unit:51 -->

#### 1.1.3 データの受信ウィンドウを提供 {#113-provide-data-receiving-window}

<!-- source:en p8 unit:52 -->

「ドキュメント受信ウィンドウ」とは、当社が指定した人物を「Rockchip」と照合し、当社が提供するソフトウェア、ハードウェア、およびプラットフォーム関連のリリース情報を受信する責任を負います。 当社の方針によると、各法的組織は1つのアカウントのみを割り当てられ、組織内で集中管理および共有されるべきです。 資料の適切なバックアップを必ずご確認ください。 指定された連絡先に変更がある場合、Rockchipの担当者に適時通知を差し込みますので、記録を更新し、重要な将来の通知を見逃さないことを確認してください。 注意: ドキュメントのメールを、R&Dチーム(xxrd@xx.com)の共有メールアドレスとして設定して、個人による問題の転送や、プロジェクト進捗状況に影響を及ぼす可能性があるため、見逃された情報を避けることをお勧めします。

<!-- source:en p8 unit:53 -->

#### 1.1.4 SDKアプリケーションフォームの提供 {#114-provide-sdk-application-form}

<!-- source:en p8 unit:54 -->

複数のSDKバージョンを1つ以上適用できます。 Rockchipは、チップモデルと対応するSDKバージョンの幅広いラインナップを提供していますので、詳細は以下のリストを参照してください(セクション2.1 2.1公式SDKバージョンを参照するか、Redmineプラットフォームにアクセスしてください:サポートされているSDKバージョンリストおよび関連説明については、https://redmine.rock-chips.com/projects/fae/documents)。 プロジェクトの要件に基づいて、必要なSDKバージョン番号を提供して、指定されたRockchipビジネス連絡先にあなたの作業メールを使用してアプリケーションを送信してください。そのため、内部登録プロセスを完了することができます。 お申し込みの際は、下記情報をご持参ください。

<!-- source:en p9 unit:55 -->

| RockchipSDKの複製フォーム |  |
| --- | --- |
| NO. | アクティベーション用にSDKのバージョンを適用する |
| 1 |  |
| 2 |  |
| 3 |  |
| 4 |  |
| 5 |  |
| 6 |  |
| 7 |  |

<!-- source:en p9 unit:56 -->

#### 1.1.5 公開鍵を生成 {#115-generate-public-key}

<!-- source:en p9 unit:57 -->

Ubuntu OS のディレクトリで次のコマンドを実行します。

<!-- source:en p9 unit:58 -->

```text
xx@ubuntu:~$ cd ~
xx@ubuntu:~$ ssh-keygen -t rsa -C [user@rock-chips.com](mailto:user@rock-chips.com)
```

<!-- source:en p9 unit:59 -->

Note: パブリックキーを生成するには、パスワードを入力することなく、上記のコマンドを実行するだけです。 user@rock-chips.com は、個人的なメールではなく、会社の作業メールアドレスです。 コマンドを実行すると、対応するキーファイルが次のディレクトリに生成されます。

<!-- source:en p9 unit:60 -->

```text
xx@ubuntu:~$ ls -l .ssh/
total 12
-rw------- 1 rockchip rockchip 1675 Oct 31 2018 id_rsa
-rw-r--r-- 1 rockchip rockchip 403 Oct 31 2018 id_rsa.pub
```

<!-- source:en p9 unit:61 -->

生成された秘密鍵ファイル id_rsa とパスワードは適切に保存してください。 同社がRockchipSDK公開鍵の提出メール通知を受信した後、電子メールの指示に従ってid_rsa.pub公開鍵を提出してください。詳細は、セクション1.1.6を参照してください。 公開鍵を提供.

<!-- source:en p10 unit:62 -->

#### 1.1.6 公鍵を提供して下さい {#116-provide-public-key}

<!-- source:en p10 unit:63 -->

指定されたRockchipの業務連絡先が内部手順が完了したら、必要に応じて「RockchipSDK公開鍵提出」メールをお送りします。 既にシステムに公開鍵が保存されている場合は、再登録する必要はありません。また、メールが再び送信されません。 社内の公開鍵がシステムに記録されていない場合、このメールは、両方の当事者間の最初のコラボレーション中にのみトリガーされます。 電子メールの内容は次のとおりです。

<!-- source:en p10 unit:64 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p010-figure-01.webp)

<!-- source:en p10 unit:65 -->

「SDKキット提出」をクリックすると、次のページがポップアップ表示されます。

<!-- source:en p11 unit:66 -->

![SDK](/assets/localized/figures/en/b01373c8a99501c979da.webp)

<!-- source:en p11 unit:67 -->

会社の公開鍵ファイル(`*.pub )の内容を、所定のフィールドに直接コピーして貼り付けて送信してください。 詳細は公開鍵を生成する1.1.5章を参照して下さい。 公開鍵のRockchipが提供した投稿リンクは7日間有効です。 応募者がこの期間内に完了しない場合、システムが「RockchipSDKキット提出期限」メールを24時間延長機会とともに送信します。 拡張子が終わったら、投稿がまだ完了しない場合は、再適用して新しい投稿リンクをアクティブにする必要があります。

<!-- source:en p12 unit:68 -->

![SDK](/assets/localized/figures/en/372deb2e5daaea81227c.webp)

<!-- source:en p12 unit:69 -->

#### 1.1.7 バックアップ公開鍵 {#117-backup-public-key}

<!-- source:en p12 unit:70 -->

会社の公開鍵を適切にバックアップして、Rockchipサーバーでコードを同期させるのに損失や失敗を回避してください。

<!-- source:en p12 unit:71 -->

```text
xx@ubuntu:~$ tar zcvf id_ras_backup.tag.gz ~/.ssh
```

<!-- source:en p12 unit:72 -->

#### 1.1.8 公開鍵の変更 {#118-change-the-public-key}

<!-- source:en p12 unit:73 -->

生成された公開鍵ペアを安全に保持してください。 サーバの交換やシステムの変更は独立しており、頻繁に更新する必要はありません。 SDK同期には影響しません。 特別な事情により鍵ペアが紛失、または交換する必要がある場合は、Eメールで適切なRockchipビジネス担当者にお問い合わせください。 内部審査と承認プロセスが完了すると、システムが公開鍵の送信リンクをあなたに送信します。 関連するメールの内容は次のとおりです。

<!-- source:en p13 unit:74 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p013-figure-01.webp)

<!-- source:en p13 unit:75 -->

期限が欠落した場合は、このリンクは7日間有効です。リンクは期限切れとなり、新しいアプリケーションが必要になります。 通知を受領後、できるだけ早く公開鍵を提出してください。 送信完了後、以下のページへシステムがリダイレクトされます。

<!-- source:en p14 unit:76 -->

![SDK](/assets/localized/figures/en/5cb7fba3a36dbf336a27.webp)

<!-- source:en p14 unit:77 -->

公開鍵の更新プロセスがRockchipによってアーカイブされ、活性化されたら、システム生成された通知メールが「Rockchip - 公開鍵の更新成功」と題して、パブリックキーが正式に有効になっていることを示します。 電子メールの内容は次のとおりです。

<!-- source:en p15 unit:78 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p015-figure-01.webp)

<!-- source:en p15 unit:79 -->

### 1.2 SDKへのアクセスを取得する方法 {#12-how-to-get-access-to-the-sdk}

<!-- source:en p15 unit:80 -->

Rockchipの内部プロセスが次のステップに継続すると、システムによって送信されたメール通知「Rockchip-SDK」が送信されます。

<!-- source:en p16 unit:81 -->

![SDK](/assets/localized/figures/en/2e32e201be1483826052.webp)

<!-- source:en p16 unit:82 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p016-figure-02.webp)

<!-- source:en p17 unit:83 -->

SDKバージョンが進化し続けていくにつれて、機能が強化され、セキュリティレベルが飛躍的に向上し、SDK内でのコードが増えています。 現在、SDKの取得方法は2つあります。SDKベースパッケージとともにソースコードを完全にダウンロードするために、サーバーの同期と直接同期します。 SDKベースパッケージを最初にダウンロードし、ソースコードをフル取得するために同期同期同期を実行します。

<!-- source:en p17 unit:84 -->

#### 1.2.1 認証と認可モード(必須) {#121-authentication-and-authorization-mode-mandatory}

<!-- source:en p17 unit:85 -->

コードサーバのセキュリティを維持するために、ダウンロード権限の必須二次検証を増加させました。 git clone メソッドを使用してダウンロード承認スクリプトを取得するには、このメソッドは、Gerrit アカウント、指定されたドキュメントの連絡先のメールアドレス、および秘密鍵ファイルの名前を手動で入力する必要があります。 手順は、次の通りです。 スクリプトを取得する

<!-- source:en p17 unit:86 -->

```text
xx@ubuntu:~$ git clone https://gerrit.rock-chips.com:8443/repo-release/tools/script
```

<!-- source:en p17 unit:87 -->

. . スクリプトを実行

<!-- source:en p17 unit:88 -->

```text
xx@ubuntu:~$ ./Generate-Credential.x
```

<!-- source:en p17 unit:89 -->

スクリプトが配置されているディレクトリに切り替えて実行します。 ガーリットアカウント、ドキュメントの連絡先のメール、および秘密鍵のファイル名を入力します。 鍵とアカウントの確認の後、ダウンロードと同期権限を取得します。

<!-- source:en p17 unit:90 -->

```text
└── script
├── Generate-Credential.x
└── README.md
```

<!-- source:en p17 unit:91 -->

. . スクリプトを実行している例

<!-- source:en p17 unit:92 -->

```text
Please input your username (make sure to use the username exactly the same as the one in RK
email!!): Gerrit_Account
Please input your email (make sure to use the company email address!!): data_owner_email
Please input your SSH private key filename (e.g. id_rsa): id_rsa
```

<!-- source:en p17 unit:93 -->

以下の情報が表示された場合、スクリプトが正常に実行されます。

<!-- source:en p18 unit:94 -->

```text
Your Credential check has passed
New git credential will be added into your history!!
You are All Set!!
```

<!-- source:en p18 unit:95 -->

最終的な出力が次のプロンプトが表示された場合、スクリプトの実行が失敗したことを示します。 設定の問題で問題が発生したか確認するために、5.1のQ&Aセクションを参照するか、または、会社のローカルセキュリティデバイスがダウンロードプロトコル通信(SSH)をブロックしているかどうかを確認してください。

<!-- source:en p18 unit:96 -->

```text
Credential mismatch issue, please refer to the instruction documents attached to the
Rockchip-SDK Ready email to correctly configure the gerrit account and ssh key.
Do you want to retry (y/n)?
```

<!-- source:en p18 unit:97 -->

認証スクリプトを正常に実行すると、次の2つのファイルを生成します。

<!-- source:en p18 unit:98 -->

```text
└──~/.gitconfig # Contains Gerrit account information and configuration
└──~/.git-credentials # Contains the Gerrit account corresponding to the HTTPS download
authorization
```

<!-- source:en p18 unit:99 -->

注意: 受信後、送信した公開鍵に対応する秘密鍵(秘密鍵ファイルには600権限があり、秘密鍵ファイル名はid_rsa)でスクリプトを実行してください。 ローカルデバイスがバインドされると、通常はデータをダウンロードできます。 ダウンロード権限は、認可スクリプトを実行し、そのアカウントのホームディレクトリ下に保存されるローカルシステムアカウントにバインドされます。 ~/.gitconfig と ~/.git-credentials ファイルを別のデバイスまたはユーザーアカウントのホームディレクトリにコピーすると、HTTPS プロトコルから直接ダウンロードを実行することもできます。 そのため、ダウンロードを開始する前に、ローカルシステムアカウントのホームディレクトリに必須の認証ファイルが存在していることを確認してください。 この再承認スクリプトを実行すると、新しい認可が生成され、古いダウンロード権限は自動的に無効になります。

<!-- source:en p18 unit:100 -->

#### 1.2.2 サーバーから直接ダウンロードおよび同期 {#122-direct-download-and-synchronization-from-the-server}

<!-- source:en p18 unit:101 -->

「SDK アクティベーション通知メール」では、ダウンロードアドレスとダウンロードしたコードの同期方法を含む、対応する SDK リリースノートドキュメントが表示されるようになります。 以下は「Rockchip_Android13_SDK_Developer_Guide_CN.pdf」を使用します。

<!-- source:en p19 unit:102 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p019-figure-01.webp)

<!-- source:en p19 unit:103 -->

詳細は、セクション1.2.1 1.2.1の認可検証を参照してください。

<!-- source:en p19 unit:104 -->

#### 1.2.3は基礎パッケージをダウンロードするための方法を提供します {#123-provides-methods-for-downloading-the-base-package}

<!-- source:en p19 unit:105 -->

提供する基本パッケージには、各リポジトリの初期機能コード、開発ツール、ドキュメント、バージョンレコードが含まれます。 一部のSDKバージョンが100GBを超えると、ネットワーク速度制限によりダウンロード(同期)時間が予測できないことがあります。 時間を節約するために、まず基本的なSDKパッケージをコピーして同期を実行すれば、プロジェクト全体のダウンロードに必要な時間を減らすことができます。 本基本パッケージは初期バージョンのみとなります。 Rockchipは、以下に詳細として、お客様の利便性のための3つのダウンロード方法を提供しています。 重要な注意:この基本パッケージには、完全なSDKソースコードが含まれていません。 Rockchipのサーバーと同期(同期)を実行して、フルバージョンを取得し、システム安定性と信頼性を確保する必要があります。 a. FTPダウンロード 上記に示すように、提供されたFTPダウンロード方法は、FTPアドレス、接続方法、ポート番号、FTPアカウント、パスワードなどの特定の情報が含まれています。 FTPのダウンロード速度が不安定になる可能性があり、Android SDK自体が大きいため、次の2つの代替ダウンロード方法を検討することをお勧めします。 オンサイトのダウンロード

<!-- source:en p20 unit:106 -->

ご宿泊予約リンクは7日間有効です。 退会後、再申請が必要です。 Rockchipは、Fuzhou、Shenzhen、Shanghaiの3つのオフィスの3つのオフィスの場所でオンサイトSDKのコピーサービスを提供しています。 ご希望の場所は、ご予約の最寄り場所からお選びいただけます。 画面の「オンサイトダウンロード予約」をクリックすると、画面が表示されるようになります。

<!-- source:en p20 unit:107 -->

![SDK](/assets/localized/figures/en/f993d702b6785c81b4d5.webp)

<!-- source:en p20 unit:108 -->

上記手順に従って、連絡先の担当者名、電話番号、メールアドレス、Rockchipオフィス所在地(Fuzhou、深セン、または上海)、および意図した訪問時間に記入してください。 正常に送信されたら、次の確認メッセージが表示されます。

<!-- source:en p21 unit:109 -->

![SDK](/assets/localized/figures/en/5cb7fba3a36dbf336a27.webp)

<!-- source:en p21 unit:110 -->

正常にご予約後、連絡先担当者が「RockchipSDKオンサイトダウンロード予約情報」というRockchipシステムからメール通知を受け取ります。 電子メールの内容は次のとおりです。

<!-- source:en p22 unit:111 -->

![SDK](/assets/localized/figures/en/3bc3cdd8c0109fbcad5b.webp)

<!-- source:en p23 unit:113 -->

電子メール通知を受信した後、選択した場所に到着してください。予約に応じて、大容量の外部ハードドライブまたはUSB 3.0インターフェイスをサポートし、Rockchipのホストシステムとの互換性を確保します。 複数のSDKバージョンが必要な場合は、ストレージデバイスが少なくとも512GBの空き容量に不足しているため、遅延を避けるために推奨されます。 予定されている訪問に何か変更があった場合は、調整やプロジェクトタイムラインの影響を及ぼすことなく、できるだけ早く指定された連絡先に通知してください。 c. ディスクデリバリー 「メールハードウェア方式」の上の図に示すように、大容量外付けハードドライブやその他のストレージデバイス(Rockchipホストとの互換性のためのサポートUSB 3.0)をお送りください。 複数のSDKバージョンが必要な場合は、デバイス上の空き容量の512GBを少なくとも1つに予約することをお勧めします。 弊社がお客様のパッケージを受け取り、SFC Express のRockchipは、SF Express の手配を致します。

<!-- source:en p23 unit:114 -->

### 1.3 モードをサーバーによって同期させるダウンロード {#13-download-mode-synchronized-by-the-server}

<!-- source:en p23 unit:115 -->

オンサイトコピーやFTPダウンロードでRockchipから取得したSDKは、基本パッケージのみとなります。 完全なバージョンを取得するには、このパッケージに基づいてネットワーク上で同期更新を実行する必要があります。 詳細な同期手順と手順については、Rockchip_Android13_SDK_Developer_Guide_EN.pdfを参照してください。 下記の内容で紹介します。

<!-- source:en p23 unit:116 -->

#### 1.3.1 ファイル整合性をチェックする {#131-check-file-integrity}

<!-- source:en p23 unit:117 -->

FTP、オンサイトコピー、ディスクデリバリーで取得した圧縮SDKパッケージは、転送プロセス中にエラーが発生することがあります。 ファイルを開発環境にコピーした後、その完全性を検証する必要があります。 例えば、Rockchip_Android13.0_SDK_RELEASE.tar.gz のファイルを取ります。 このファイルに対するMD5チェックサムは、*.tar.gzパッケージと一緒に別々のファイルで提供されます。 その他SDKのバージョンも、対応するMD5値も同じ方法で供給します。

<!-- source:en p23 unit:118 -->

```text
xx@ubuntu:~$ md5sum Rockchip_Android13.0_SDK_RELEASE.tar.gz*
cb37437acfdd4d10cbae1809ee37c91d  Rockchip_Android13.0_SDK_RELEASE.tar.gz00
7a446207302810dfe08e386c9018faed  Rockchip_Android13.0_SDK_RELEASE.tar.gz01
68a68fe3127f0a9b8a97727b2fd27106  Rockchip_Android13.0_SDK_RELEASE.tar.gz02
4a6b06b48709eb0357e3aa5b18ba63d4  Rockchip_Android13.0_SDK_RELEASE.tar.gz03
b24083f7c4d36bba730e421d2c0a444b  Rockchip_Android13.0_SDK_RELEASE.tar.gz04
362641e26f93c600f12ea21bd178dac9  Rockchip_Android13.0_SDK_RELEASE.tar.gz05
97d0ab6b7d9d523496544605eaedf6f2  Rockchip_Android13.0_SDK_RELEASE.tar.gz06
d8958db52f86982490b66732e6daf0ea  Rockchip_Android13.0_SDK_RELEASE.tar.gz07
7f65e490ef4541997dd21c559262ca1e  Rockchip_Android13.0_SDK_RELEASE.tar.gz08
942f811b75b58aacb73628a6e3a304a5  Rockchip_Android13.0_SDK_RELEASE.tar.gz09
8f742ea39960725d7f6d8660e6974b48  Rockchip_Android13.0_SDK_RELEASE.tar.gz10
4d4342750dc746dbe5e2b9fc93254eb7  Rockchip_Android13.0_SDK_RELEASE.tar.gz11
0c15e71f234fb242b0b494cf25382672  Rockchip_Android13.0_SDK_RELEASE.tar.gz12
921b93b045f9d1d71f308d8d9df4e3ca  Rockchip_Android13.0_SDK_RELEASE.tar.gz13
22c9261fa4e3700287c525ec25075691  Rockchip_Android13.0_SDK_RELEASE.tar.gz14
```

<!-- source:en p24 unit:119 -->

md5sum コマンドを実行した後、出力 MD5 値と Rockchip が提供する値を比較します。 2つの値が正確に一致した場合、圧縮されたファイルが完成し、そのままにします。 ファイルが異なる場合は、ファイルを破損してコピーするか、再度ダウンロードする必要があります。

<!-- source:en p24 unit:120 -->

#### 1.3.2 SDKメソッドの更新 {#132-update-the-sdk-method}

<!-- source:en p24 unit:121 -->

社内テストや受入基準をクリアした上で、RockchipSDKが正式にリリースされます。 SDKの安定性と成熟度は、複数の反復や更新によって徐々に向上しているため、定期的にRockchipサーバーと同期して、コードを最新の状態に保つ必要があります。プラットフォームとシステムの堅牢性の新しい機能を体験することができます。 SDKバージョンの詳細はリリースノート(Rockchip_Android13_SDK_Developer_Guide_CN.pdfなど)をご覧ください。 SDK の同期方法やトラブルシューティングについては、 5.4 5.4 SDK 同期例外処理を参照してください。

<!-- source:en p24 unit:122 -->

### 1.4 ハードウェアデータの取得プロセスと方法 {#14-process-and-method-of-obtaining-hardware-data}

<!-- source:en p24 unit:123 -->

別途、RockchipのハードウェアのドキュメントとSDK KITが提供されます。 ハードウェア文書化アプリケーションプロセスは、以下に示します。

<!-- source:en p24 unit:123f -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p024-hardware-flow.webp)

<!-- source:en p24 unit:125 -->

Rockchipのハードウェア文書はチッププラットフォームによって分類され、一度に複数のプラットフォームにリソースを適用することが出来ます。 主に、プラットフォームのハードウェア参照設計、パワーソリューション、DDRテンプレート、ハードウェア設計ガイドライン、およびキー機能のリファレンスの設計などを含みます。 製品ハードウェアの設計の際は、次の点に注意を払う必要があります。 パワーマネジメントソリューションは、参照設計で提供されるソリューションを使用する必要があります。 b. DDRテンプレートは、変更なしで、リファレンス設計の対応するテンプレートから直接使用する必要があります。 c. キーコンポーネントは、Rockchip(DDR、eMMC、Flash、WiFi/BT、カメラなど)が提供するキーコンポーネントリストを使用する必要があります。 d。 Rockchipは今後も最適化し続けるため、ドキュメントを最新の状態に保つ必要があります。 上記ガイドラインをハードウェア設計でご確認いただけない場合は、事前に対応するRockchipビジネスの連絡先をご確認ください。 それ以外の場合、Rockchip技術チームは、プロジェクトスケジュールに悪影響を及ぼす可能性がある安定した効果的なテクニカルサポートを提供できないことがあります。

<!-- source:en p25 unit:126 -->

また、このドキュメントでは、https://redmine.rock-chips.com/projects/fae/documents(ハードウェアリファレンスデザイン版リスト)のアップデート状況も確認できます。 受け取ったドキュメントのバージョンがこのリストのバージョンよりも低い場合は、最新のバージョンを入手し、プロジェクト開発効率を向上させるために、Rockchipのドキュメント連絡先にお問い合わせください。

<!-- source:en p25 unit:127 -->

## 2. . SDKバージョン {#2-sdk-version}

<!-- source:en p25 unit:128 -->

主に、RockchipSDKの取得方法をご紹介します。 現在、公式は3つのチャンネルを提供している。 Rockchip 内部 Server: この方法は、SDK の公式アプリケーションプロセスに従って SDK を取得する必要があります。 b. オープンソース GitHub リポジトリ:SDKは公開してダウンロードでき、アプリケーションプロセスは必要ありません。 オープンソースコミュニティ:アプリケーションプロセスを必要としない、特定のプラットフォーム用のSDKのダウンロードも提供。

<!-- source:en p25 unit:129 -->

### 2.1 公式SDKバージョン {#21-official-sdk-version}

<!-- source:en p25 unit:130 -->

以下は、RockchipがサポートするAndroid OSとLinux OSバージョンで、各バージョンがサポートする製品の種類や技術サポートの現在のレベルに関する詳細な情報です。注記: a. すべてのSDKバージョンに関する詳細情報については、(SDK対応バージョンリストと説明)を参照してください。 https://redmine.rock-chips.com/documents/54 b. 推奨インデックスは、RockchipのメインSDKバージョンのメンテナンスの焦点を反映しています。 プロジェクトのSDKバージョンを選択する際には、このパラメータを参照してください。 産業用製品の長期メンテナンス中の2つのAndroid SDKバージョンが現在あります。 RK3399_ANDROID7.1-Industry-SDK_V1.0 RK3288_ANDROID7.1_TABLET-SDK_V1.00_20170629 d。 Android ExpressバージョンにはGMSパッケージが含まれており、Google認定のユーザー向けに意図されており、MADA認証情報があります。 こちらのバージョンが必要な場合は、エクスプレス版をお申し込みください。標準のAndroid版にはGMSパッケージは含まれていません。 チップのサフィックス文字に関する説明については、各チップデータシートを参照してください。 S--> は小型パッケージ版モデルを示します。M--> は、車両規則版に準じるモデルを示します。J--> は、業界規則版に適合するモデルを示します。K--> は、温度バージョンのより広い範囲(例えば-20°C _ 85°C か -40°C~85°C、等に合わせるモデルを指示します。 詳細は、対応するデータシートを参照してください。

<!-- source:en p26 unit:131 -->

-S-->SMIC 用ウエハをインテグレーションする。f. NAS、NVR、ディスプレイコントローラ、SoC配列、エッジコンピューティングボックス、PCIeインターコネクトなどの製品形態のSDKバージョン:RK3588_Rockchip_Linux_SDK-SmartHub RK3576_Rockchip_Linux_SDK-SmartHub RK3568_Rockchip_Linux_SDK-SmartHub

<!-- source:en p27 unit:132 -->

| チップ | SDKバージョン(ソース識別子) | おすすめ商品 |
| --- | --- | --- |
| RK3588(S/J/M) | <code>ROCKCHIP_ANDROID16.0_SSI_SDK(express version)</code> | <code>*****</code> |
| RK3588(S/J/M) | <code>RK3588_Rockchip_Android15.0(express version)</code> | <code>*</code> |
| RK3588(S/J/M) | <code>Rockchip_Android14.0(express version)</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588M_Rockchip_Android14.0_SDK-Car</code> | <code>**</code> |
| RK3588(S/J/M) | <code>RK3588_ANDROID13.0_SDK_RELEASE(express version)</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588_ANDROID12.0_SDK_RELEASE</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588M_Android12_SDK_Release-Car</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588_RKTTS_SDK</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588_IPC_SDK_202205</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588M_QNX_AAOS12_SDK</code> | <code>**</code> |
| RK3588(S/J/M) | <code>RK3588_LINUX6.1_SDK_RELEASE</code> | <code>*****</code> |
| RK3588(S/J/M) | <code>RK3588_LINUX_EDGE_SDK_202206</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588_Rockchip_Linux_SDK-SmartHub</code> | <code>*</code> |
| RK3588(S/J/M) | <code>RK3588_LINUX_NVR_SDK_Release_V1.0.0_20220304</code> | <code>*</code> |
| RK3576(S/J/M) | <code>ROCKCHIP_ANDROID16.0_SSI_SDK(express version)</code> | <code>*****</code> |
| RK3576(S/J/M) | <code>Rockchip_Android15.0(express version)</code> | <code>**</code> |
| RK3576(S/J/M) | <code>Rockchip_Android14.0(express version)</code> | <code>**</code> |
| RK3576(S/J/M) | <code>RK3576M_Android14.0_SDK-Car</code> | <code>**</code> |
| RK3576(S/J/M) | <code>RK3576M_Android14.0_SDK-Car</code> | <code>**</code> |
| RK3576(S/J/M) | <code>Rockchip_Android14.0_SDK_Release-Media_Streaming</code> | <code>**</code> |
| RK3576(S/J/M) | <code>RK3576_Android11_CloudDesk_SDK</code> | <code>*</code> |
| RK3576(S/J/M) | <code>RK3576_Android9.0_SDK_Release</code> | <code>*</code> |
| RK3576(S/J/M) | <code>RK3576_NVR_SDK</code> | <code>**</code> |
| RK3576(S/J/M) | <code>Rk3576_RKTTS_SDK</code> | <code>*</code> |
| RK3576(S/J/M) | <code>RK3576_LINUX6.1_SDK</code> | <code>*****</code> |
| RK3576(S/J/M) | <code>RK3576_Rockchip_Linux_SDK-SmartHub</code> | <code>**</code> |
| RK3568/6(J/M) | <code>ROCKCHIP_ANDROID16.0_SSI_SDK(express version)</code> | <code>*****</code> |
| RK3568/6(J/M) | <code>Rockchip_Android15.0(express version)</code> | <code>**</code> |
| RK3568/6(J/M) | <code>Rockchip_Android14.0(express version)</code> | <code>**</code> |
| RK3568/6(J/M) | <code>ROCKCHIP_ANDROID13.0_SDK_RELEASE(express version)</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK3568(6)_ANDROID12.0_SDK_RELEASE</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK3568(6)_ANDROID11.0_SDK_RELEASE_V1.0.0_20210106</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK3566_ANDROID11.0_EBOOK_SDK_RELEASE_V1.0.0_20210126</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK356X_ANDROID11_CLOUDDESK_SDK_202307</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK356X_AMP_SDK_RELEASE</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK356X_NVR_SDK_V1.4.0_20220611</code> | <code>*</code> |
| RK3568/6(J/M) | <code>RK3568_RK3566_Linux6.1_SDK_Release</code> | <code>*****</code> |
| RK3568/6(J/M) | <code>RK3568_Rockchip_Linux_SDK-SmartHub</code> | <code>**</code> |
| RK3568/6(J/M) | <code>RK356X_STANDALONE_SDK_RELEASE_V1.0.0_20210713</code> | <code>*</code> |
| RK3562(J) | <code>ROCKCHIP_ANDROID16.0_SSI_SDK(express version)</code> | <code>*****</code> |
| RK3562(J) | <code>RK3562_Android15.0(express version)</code> | <code>**</code> |
| RK3562(J) | <code>RK3562_Android14.0(express version)</code> | <code>**</code> |
| RK3562(J) | <code>RK3562_Rockchip_Android14.0_SDK_Release-Media_Streaming</code> | <code>**</code> |
| RK3562(J) | <code>ROCKCHIP_ANDROID13.0_SDK_RELEASE(express version)</code> | <code>*</code> |
| RK3562(J) | <code>RK3528_ANDROID9.0-Box_ALPHA_V0.0.1_20221202</code> | <code>*</code> |
| RK3562(J) | <code>RK3562_RKTTS_SDK</code> | <code>*</code> |
| RK3562(J) | <code>RK3562_LINUX5.10_SDK_V1.0.0_20230620</code> | <code>**</code> |
| RK3562(J) | <code>RK3562_Linux6.1_SDK_Release</code> | <code>*****</code> |
| RK3528(J/A) | <code>RK3528_Rockchip_Android14.0_SDK_Release-Media_Streaming</code> | <code>*****</code> |
| RK3528(J/A) | <code>ROCKCHIP_ANDROID13.0_SDK_RELEASE(express version)</code> | <code>*</code> |
| RK3528(J/A) | <code>RK3528_ANDROID9.0-Box_ALPHA_V0.0.1_20221202</code> | <code>*</code> |
| RK3528(J/A) | <code>Rockchip_RK3528_Linux_SDK_20230410</code> | <code>*****</code> |
| RK3506(J) | <code>RK3506_Linux6.1_SDK</code> | <code>*****</code> |
| RK3506(J) | <code>RK3506_RT-Thread_SDK_Release</code> | <code>**</code> |
| RK3399(K) | <code>ROCKCHIP_ANDROID16.0_SSI_SDK(express version)</code> | <code>*****</code> |
| RK3399(K) | <code>Rockchip_Android15.0(express version)</code> | <code>**</code> |
| RK3399(K) | <code>Rockchip_Android14.0(express version)</code> | <code>**</code> |
| RK3399(K) | <code>ROCKCHIP_ANDROID13.0_SDK_RELEASE(express version)</code> | <code>**</code> |
| RK3399(K) | <code>RK3399_ANDROID12.0_SDK_RELEASE</code> | <code>*</code> |
| RK3399(K) | <code>RK3399_ANDROID11.0_SDK_RELEASE_V1.0.0_20210106</code> | <code>*</code> |
| RK3399(K) | <code>Rockchip_Android10.0_SDK_Release_20191211</code> | <code>*</code> |
| RK3399(K) | <code>RK3399_Android9.0_SDK_V1.0_20190104</code> | <code>*</code> |
| RK3399(K) | <code>RK3399_Android8.1_SDK_V1.00_20180517</code> | <code>*</code> |
| RK3399(K) | <code>RK3399_ANDROID7.1-Industry-SDK_V1.0</code> | <code>***</code> |
| RK3399(K) | <code>RK3399_LINUX6.1_SDK_RELEASE</code> | <code>*****</code> |
| RK3399(K) | <code>RK3399_LINUX5.10_SDK_RELEASE</code> | <code>*</code> |
| RK3399PRO | <code>RK3399Pro_Android9.0_SDK_V1.00_20190806</code> | <code>*</code> |
| RK3328 | <code>RK3328_ANDROID12.0_SDK_RELEASE</code> | <code>*****</code> |
| RK3328 | <code>RK3328_ANDROID11.0_BOX_SDK_V1.0.1_20201030</code> | <code>*</code> |
| RK3328 | <code>RK3328_ANDROID10.0-BOX_V1.0_20191125</code> | <code>*</code> |
| RK3328 | <code>RK3328_ANDROID9.0-BOX-SDK_V1.0_20181206</code> | <code>*</code> |
| RK3328 | <code>RK3328_ANDROID8.1-BOX-SDK_V1.0_20180319</code> | <code>*</code> |
| RK3328 | <code>RK3328_ANDROID7.1_BOX-SDK_v1.00_20170223</code> | <code>*</code> |
| RK3328 | <code>RK3328_linux_v1.00_20170419</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>ROCKCHIP_ANDROID16.0_SSI_SDK(express version)</code> | <code>*****</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>Rockchip_Android15.0_SDK(express version)</code> | <code>**</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>Rockchip_Android14.0_SDK(express version)</code> | <code>**</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>ROCKCHIP_ANDROID13.0_SDK_RELEASE(express version)</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3326&amp;PX30_ANDROID12.0_SDK_RELEASE</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3326&amp;PX30_ANDROID11.0_SDK_RELEASE</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3326&amp;PX30_ANDROID10.0_SDK_20191211</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3326&amp;PX30_ANDROID9.0_SDK_20180925</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3326&amp;PX30_ANDROID8.1-TABLET-SDK_V1.0.0_20180505</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>PX30_Linux6.1_SDK_Release</code> | <code>*****</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>PX30_LINUX5.10_SDK_RELEASE</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>Rockchip_RK3326_Linux6.1</code> | <code>*****</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3326_LINUX5.10_SDK_RELEASE</code> | <code>*</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3358_Linux6.1_SDK_Release</code> | <code>*****</code> |
| RK3326(-S) / PX30(-S/K) / RK3358(M/J) | <code>RK3358_LINUX5.10_SDK_RELEASE</code> | <code>*</code> |
| RK3308(J/M) | <code>RK3308_Linux6.1_SDK_Release</code> | <code>*****</code> |
| RK3308(J/M) | <code>RK3308_LINUX5.10_SDK_RELEASE</code> | <code>**</code> |
| RK3308(J/M) | <code>RK3308_Linux_PartyBox_SDK</code> | <code>**</code> |
| RK3288(W/K) | <code>RK3288W_ANDROID12.0_SDK_RELEASE</code> | <code>*****</code> |
| RK3288(W/K) | <code>RK3288(W_Version)_ANDROID11.0_SDK_RELEASE</code> | <code>*</code> |
| RK3288(W/K) | <code>RK3288_ANDROID10.0_SDK_Release</code> | <code>*</code> |
| RK3288(W/K) | <code>RK3288(W-Version)_Android9.0_SDK_V1.0_20190410</code> | <code>*</code> |
| RK3288(W/K) | <code>RK3288W_ANDROID8.1_SDK_V1.0_20180508</code> | <code>*</code> |
| RK3288(W/K) | <code>RK3288_ANDROID7.1_TABLET-SDK_V1.00_20170629</code> | <code>*</code> |
| RK3288(W/K) | <code>RK3288_LINUX5.10_SDK</code> | <code>**</code> |
| RK3229 | <code>RK3229_ANDROID10.0_BOX_SDK_V1.0_20200109</code> | <code>***</code> |
| RK3229 | <code>RK3229_ANDROID9.0_BOX_SDK_V1.0_2019012</code> | <code>*</code> |
| RK3229 | <code>RK3229_ANDROID8.1-BOX-SDK_V1.0_20180423</code> | <code>*</code> |
| RK3229 | <code>RK3229_ANDROID7.1_BOX-SDK_V1.00_20170831</code> | <code>*</code> |
| RK3229 | <code>RK3229_ANDROID6.0-RBOX-SDK_V1.00_20160831</code> | <code>*</code> |
| RK3229 | <code>RK3229_wireless_dongle_v1.00_20161130</code> | <code>**</code> |
| RK182X | <code>RK182X_AI_COPROCESSOR_SDK</code> | <code>*****</code> |
| RK182X | <code>RK182X_RT-THREAD_SDK</code> | <code>*****</code> |
| PX3SE | <code>PX3SE_LINUX_SDK_V0.2</code> | <code>**</code> |
| PX3SE | <code>PX3SE_ANDROID7.1_SDK_V1.00_20170719/td&gt;</code> | <code>**</code> |
| RK3128(H) | <code>RK3128H_ANDROID8.1-BOX-SDK_V1.0_20180601</code> | <code>***</code> |
| RK3128(H) | <code>RK312X_ANDROID7.1-TABLET-SDK_V1.00_20170519</code> | <code>*</code> |
| RK3128(H) | <code>RK3128_ANDROID7.1-BOX-SDK_V1.00_20170823</code> | <code>*</code> |
| RK3128(H) | <code>RK312X_LINUX5.10_SDK_RELEASE_202304</code> | <code>*</code> |
| RK3126(C) | <code>Rockchip_Android10.0_SDK_Release_20191211</code> | <code>****</code> |
| RK3126(C) | <code>RK3126C_ANDROID9.0_SDK_V1.0_20190103</code> | <code>*</code> |
| RK3126(C) | <code>RK3126C_ANDROID8.1-SDK_V1.00_20180105</code> | <code>*</code> |
| RK3126(C) | <code>RK312X_ANDROID7.1-TABLET-SDK_V1.00_20170519</code> | <code>*</code> |
| RK3126(C) | <code>RK312X_LINUX5.10_SDK_RELEASE</code> | <code>**</code> |
| RK3066 | <code>RK3066_ANDROID4.4.2-SDK_V1.00_2014.02.12</code> | <code>*</code> |
| RK3036 | <code>RK3036_wireless_dongle_v1.00_20161130</code> | <code>*</code> |
| RK3036 | <code>RK3036_LINUX5.10_SDK_RELEASE</code> | <code>*</code> |
| RK2118(M) | <code>RK2118_RT-Thread_SDK</code> | <code>*****</code> |
| RK2116(M) | <code>RK2116_RT-Thread_SDK</code> | <code>*****</code> |
| RK2108 | <code>RK2108_RT-THEAD_SDK_V1.0.0_20200812</code> | <code>*</code> |
| RK2106 | <code>RK2106_FreeRTOS_BETA_V0.1_20181229</code> | <code>**</code> |
| RV1126B(P) | <code>RV1126B_Linux6.1_SDK</code> | <code>*****</code> |
| RV1126B(P) | <code>RV1126B_Linux_IPC_SDK-IPC, CVR</code> | <code>*****</code> |
| rv(k)1108 | <code>RV1108_LINUX_SDK_V2.1_20190329</code> | <code>*</code> |
| rv(k)1108 | <code>RV1108_CVR_V1.4_20180604</code> | <code>*</code> |
| rv(k)1108 | <code>RV110X_LINUX_IPC_SDK_V1.2_20170607</code> | <code>*</code> |
| RV1106/3(B) | <code>RV1106_RV1103_IPC_LINUX_SDK</code> | <code>*****</code> |
| RV1106/3(B) | <code>RV1106B_RV1103B_LINUX_IPC_SDK</code> | <code>*****</code> |
| RV1106/3(B) | <code>RV1106_RV1103_Linux_CVR_SDK-CVR</code> | <code>*</code> |
| RV1106/3(B) | <code>RV1106_RV1103_SMART_DOOR_LINUX_SDK</code> | <code>*</code> |
| RV1106/3(B) | <code>RV1103_SCANER_LINUX_SDK_V0.0.1_20220915</code> | <code>*</code> |
| RV1106/3(B) | <code>RV1106_RV1103_Linux_Battery_IPC_Doorbell-电池IPC和⻔铃</code> | <code>*</code> |
| ノルド・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ | <code>RKNANOD_MP3_SDK_V1.3_20161102</code> | <code>***</code> |
| ノルド・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ラ・ | <code>RKNANOD_WIRELESS_AUDIO_SDK_V1.6_201611149</code> | <code>*</code> |
| RK628 | <code>RK628(Third party)</code> | <code>**</code> |
| SOFIA3GR | <code>SOFIA3GR_Android6.0-SDK_20160428</code> | <code>*</code> |
| SOFIA3GR | <code>SoFIA_3G-R_ANDROID5.1-SDK行⻋记录仪</code> | <code>*</code> |
| XMM6321 | <code>XMM6321_Phone_Android4.4-SDK(stop updating)</code> | <code>*</code> |
| XMM6321 | <code>XMM6321_Watch_Android4.4-SDK_20151015(stop updating)</code> | <code>*</code> |

<!-- source:en p32 unit:142 -->

### 2.2 オープンソースファイル {#22-open-source-file}

<!-- source:en p32 unit:143 -->

Rockchipは、https://opensource.rock-chips.com/wiki_Main_Page.で利用可能ないくつかの詳細なドキュメントをオープンソース化しました。現在、サポートされているプラットフォームには、RK3568、RK3399、RK3288、RK3328、およびPX30が含まれます。

<!-- source:en p33 unit:144 -->

### 2.3 オープンソースコミュニティ {#23-open-source-community}

<!-- source:en p33 unit:145 -->

オープンソースコミュニティ「ToyBrick」を立ち上げ、AI開発に注力。 これにより、AIアプリケーションの導入の迅速化とAI業界製品の展開を加速し、業界アプリケーションエコシステムを飛躍的に高める、効率的で便利で安定した開発環境を開発者に提供することを目指しています。 RK3588、RK3399PRO、RK1808、RK3568、および多くを含むプラットホームは複数の中心の解決を、支えます。 対応するプラットフォーム開発ボード、SDKダウンロード、Android OS、Linux OS、ハードウェアのドキュメント、ソフトウェア開発文書、ツールサポートなど、以下のリソースを提供しています。 詳細は、ToyBrick公式コミュニティ:http://t.rock-chips.com/forum.php. Note:ToyBrick開発ボードに関する問題については、オープンソースコミュニティ(https://t.rock-chips.com/forum.php).)に直接提出してください。これらの問題はRockchipのRedmineバグシステムhttps://redmine.rock-chips.com.を特別に処理しません。対応するRockchipビジネスウィンドウに、コオリンジのサポートを依頼してください。

<!-- source:en p33 unit:146 -->

### 2.4 パッチリリース {#24-patch-release}

<!-- source:en p33 unit:147 -->

Rockchipは、プラットフォームのパッチリリースリンクを正式に開始しました。https://redmine.rock-chips.com/projects/rockchip_patch/issues. 対応するパッチを追加するかどうかは、パッチとプロジェクト固有の状況に基づいて決定されます。

<!-- source:en p33 unit:148 -->

## 3. . ドキュメントとツール {#3-documentation-and-tools}

<!-- source:en p33 unit:149 -->

Rockchipが提供するドキュメントや開発ツールは、対応するSDKと同期してリリースされます。 現在、Android OSとLinux OSの2つのメインSDKシステムがサポートされています。 これらの2つのSDKのドキュメントやツールの保存パスは若干異なりますので、各SDKのディレクトリ構造については、各SDKの詳細は参照してください。

<!-- source:en p33 unit:150 -->

### 3.1 Android SDKの {#31-android-sdk}

<!-- source:en p33 unit:151 -->

以下は、Android OS SDK のドキュメントとツールを保存するディレクトリです。ドキュメントを保存するパスは、SDK のルートディレクトリにある RKDocs フォルダです。 SDKのルートディレクトリにあるRKToolsフォルダにツールが保存されます。

<!-- source:en p34 unit:152 -->

### 3.2 Linux SDKのリリース {#32-linux-sdk}

<!-- source:en p34 unit:153 -->

以下の方法は、Linux OS SDK のドキュメントとツールを保存するためのパスです。SDK のルートディレクトリにある docs フォルダにドキュメントが保存されます。 SDKのルートディレクトリにあるツールフォルダに格納されます。 ※ Rockchipが提供するドキュメントやツールは、各コードの更新で対応するSDKバージョンに統合されます。 異なるSDKバージョンには、さまざまなツールや文書が含まれる場合がありますので、開発中に現行のSDKバージョンに厳密に対応するツールを使用することが重要です。 不一致のコードやツールを使用して、ファームウェアのフラッシュ障害やシステム起動の問題などの問題が発生することがあります。これは開発の進捗を大幅に妨げます。

<!-- source:en p34 unit:158 -->

## 5. Q&A {#5-qa}

<!-- source:en p34 unit:159 -->

本セクションでは、アプリケーションやRockchipSDKの使用中に遭遇する可能性のある一般的な問題についてまとめています。

<!-- source:en p35 unit:160 -->

### 5.1 SDK管理 {#51-sdk-management}

<!-- source:en p35 unit:161 -->

各SDKベースパッケージには、コード同期認証用の別々のアプリケーションが必要です。 不正アカウントは、Repo 経由でRockchipサーバーとコードを同期することはできません。 特定の同期方法のベースパッケージで提供されているSDKリリースのドキュメントを参照してください。

<!-- source:en p35 unit:161cn -->

中国ソースの追加:RockchipSDKを慎重に管理し、管理します。 Rockchipは重複コピーを自動的に供給しません。材料が紛失した場合は、対応するビジネスコンタクトで再び適用します。

<!-- source:en p35 unit:162 -->

### 5.2 SDK コード更新 {#52-sdk-code-update}

<!-- source:en p35 unit:163 -->

#### 5.2.1 SDK同期 {#521-sdk-synchronization}

<!-- source:en p35 unit:164 -->

各ベースパッケージは、コード同期権を別々に適用する必要があります。それ以外の場合は、リポジトリはRockchipサーバーに同期してコードを更新することはできません。 同期方法については、対応するSDKリリースノート(ベースパッケージをお客様へ提供)を参照してください。

<!-- source:en p35 unit:165 -->

#### 複数のプラットフォーム用の5.2.2 SDKアプリケーション {#522-sdk-applications-for-multiple-platforms}

<!-- source:en p35 unit:166 -->

異なるRockchipプラットフォーム用のSDKは、別途適用する必要があります。 例えば、RK3288プラットフォームSDKにアクセスし、その後RK3399 SDKが必要な場合は、新しいプラットフォームSDKの適用に関する対応する業務連絡先に連絡する必要があります。 承認されると、技術チームは関連する材料へのアクセスを提供します。

<!-- source:en p35 unit:167 -->

### 5.3 バージョンコントローラー {#53-version-controller}

<!-- source:en p35 unit:168 -->

グーグルの方法で、RockchipがSDKコード管理を解除しました。SDKリポジトリとgitバージョンレコードを削除しないようにしてください。 これにより、SDKの更新とRockchipテクニカルサポートの追加作業が行われます。 過去の理由により、SDKバージョンレコードを削除し、別のgitやsvnバージョンコントローラーの内部管理開発を作成することで、次の方法を参照することができます。

<!-- source:en p35 unit:169 -->

![SDK](/docs/rockchip-sdk-application-and-synchronization/assets/en-p035-version-control.webp)

<!-- source:en p35 unit:170 -->

日々の発達のために、コード環境を「ステージングサーバー」として2つの別々に維持しておくことをおすすめします。 ステージングサーバの役割は、公式のRockchipサーバーとコードを同期し、ローカル開発サーバーの違いを移行することです。 また、Rockchipで動作する際のコードバージョンの確認のための参照ベンチマークとして機能します。 開発サーバーは、プロジェクト要件や使用環境設定に応じてカスタマイズできます。 このアプローチは、Rockchipの技術的なチームがトラブルシューティングを支援するときにコードバージョンを正確に特定するのに役立ちます。

<!-- source:en p36 unit:171 -->

ネットワーク制限により、開発サーバーが直接コードを同期できない問題が解決し、ステージングサーバによる更新を移行することで、開発環境におけるコードの一貫性を確保します。

<!-- source:en p36 unit:172 -->

### 5.4 SDK同期例外処理 {#54-sdk-synchronization-exception-processing}

<!-- source:en p36 unit:173 -->

#### 5.4.1 SDK 同期確認 {#541-sdk-sync-confirmation}

<!-- source:en p36 unit:174 -->

コード同期を開始する前に、環境が正しく設定されていることを確認するために、次のチェック手順を完了してください。 SSHキーファイル確認は、次のファイルが~/.ssh/ディレクトリに存在することを確認します。id_rsa(プライベートキー)id_rsa.pub(公開鍵)known_hosts(最初のSSH接続時に自動生成)以下のコマンドを使用してこれらのファイルを確認できます。

<!-- source:en p36 unit:175 -->

```text
xx@ubuntu:~$ ls -l ~/.ssh/
-rw------- 1 xx xx  1675 Apr 9 08:40 id_rsa
-rw-r--r-- 1 xx xx 400 Apr 9 08:40 id_rsa.pub
-rw-r--r-- 1 xx xx  2220 Apr 9 08:40 known_hosts
```

<!-- source:en p36 unit:176 -->

. . 秘密鍵ファイル制限 .sshディレクトリに複数のキーファイルが存在しないはずです。 複数のキーが必要な場合は、SDKリリースの手順に従ってキーチェーンを使用して管理してください。 c. プライベートキーパーミッション設定は、id_rsaファイルが600の権限を持っていることを確認します。 未使用の場合、次のコマンドを実行してください。

<!-- source:en p36 unit:177 -->

```text
xx@ubuntu:~$ chmod 600  ~/.ssh/id_rsa
```

<!-- source:en p36 unit:178 -->

d. . ネットワーク接続の確認(pingおよび港の可用性):

<!-- source:en p36 unit:179 -->

```text
`Non-chinese mainland customers`
xx@ubuntu:~$ telnet gerrit.rock-chips.com 8443
Trying 54.151.98.191...
Connected to gerrit.rock-chips.com.
Escape character is '^]'.
xx@ubuntu:~$ telnet gerrit.rock-chips.com 8222
```

<!-- source:en p37 unit:180 -->

```text
Trying 54.151.98.191...
Connected to gerrit.rock-chips.com.
Escape character is '^]'.

`Chinese mainland customers`
xx@ubuntu:~$ telnet gerrit.rock-chips.com 8443
Trying 58.22.7.114...
Connected to gerrit.rock-chips.com.
Escape character is '^]'.
xx@ubuntu:~$ telnet gerrit.rock-chips.com 8222
Trying 58.22.7.114...
Connected to gerrit.rock-chips.com.
Escape character is '^]'.
```

<!-- source:en p37 unit:181 -->

応答がない場合、アクセスポートが制限されていることを示します。 貴社のIT部門に潜在的なネットワークブロックを調査するよう、弊社IT部門にご連絡ください。 パブリックキーとプライベートキーマッチング:次のコマンドを使用して、比較のための公開鍵を生成します。

<!-- source:en p37 unit:182 -->

```text
xx@ubuntu:~$ ssh-keygen -y -f id_rsa > id_rsa.pub.tobecompared
```

<!-- source:en p37 unit:183 -->

その後、id_rsa.pub.tobecompareの内容をid_rsa.pub(最後にメール部分を無視)比較します。 一致しない場合は、キーが互換性がないことを示します。そして、それらを再生する必要があります。f. SSH接続テスト SDKリリースのドキュメントを参照してSDKダウンロードアドレスを取得します。 リポジトリの init -- リポジトリの https://gerrit.rock-chips.com が含まれている場合は、以下の ssh コマンドを使用してテストします。

<!-- source:en p37 unit:184 -->

```text
xx@ubuntu:~$ ssh -vT Gerrit_account@gerrit.rock-chips.com –p 8222
```

<!-- source:en p37 unit:185 -->

次のテストコマンド:

<!-- source:en p37 unit:186 -->

```text
xx@ubuntu:~$ ssh -vT xxx@gerrit.rock-chips.com -p 8222
OpenssH_7.4p1, OpenSSL 1.0.2k-fips 26 Jan 2017
debug1: Reading configuration data /home/gerrit/ .ssh/config
debug1: /home/gerrit/.ssh/config line 11: Applying options for gerrit.rock-chips.com
debug1: Reading configuration data /etc/ssh/ssh_config
debug1 /etc/ssh/ssh_config line 58: Applying options for *
debug1: Connecting to gerrit.rock-chips.com [***] port 8222
debug1: Connection established.
...
debug1: SSH2_MSG_SERVICE_ACCEPT received
debug1: Authentications that can continue: publickey
```

<!-- source:en p38 unit:187 -->

```text
debug1: Next authentication method: publickey
debug1: Trying private key:/home/gerrit.ssh/id_rsa
debug1: Authentication **
succeeded** (publickey).
Authenticated to gerrit.rock-chips.com_([xxxx]:8222).debugi: channel e: new [client-session]
debug1: Entering interactive session.
debug1: pledge: network debugi: Sending environment.
debug1: Sending env LANG = en_us.UTF-8

   ****welcome to Gerrit code Review****

 Hi xxx, you have **successfully connected** over SSH.
 Unfortunately, interactive shells are disabled.
 To clone a hosted Git repository, use:

 git clone ssh: / /xxx@gerrit.rock-chips.com:29418/REPOSITORY_NANE.git

debug1: channel 0: free: client-session, nchannels 1
Connection to gerrit.rock-chips.com closed by remote host.
Transferred: sent 2484,received 1904 bytes, in 50.0 seconds
Bytes per second: sent 49.6,received 38.0
debugl: Exit status_-l
```

<!-- source:en p38 unit:188 -->

SSHコマンドを実行すると、プロンプト「接続を続行したいかどうか」が表示された場合は、「はい」を入力してEnterを押して下さい。 コマンドを実行した後、正常に接続されていると確認すると、ssh接続が成功することを意味します。 接続が失敗した場合は、PC(またはサーバー)環境設定やセキュリティデバイスによってブロックされるネットワーク通信の問題が発生する場合があります。 別のPC(またはサーバー)を使用して試したり、ホットスポットネットワークに切り替えて確認することができます。 ブリッジされたネットワークを使用して仮想マシンは、多くの場合、接続の問題が発生します。 g. SSH 設定ファイルチェック (~/.ssh/config ) は、設定ファイルが次のコンテンツに存在することを確認します。

<!-- source:en p38 unit:189 -->

```text
xx@ubuntu:~$ cat ~/.ssh/config
Host gerrit.rock-chips.com
 HostName gerrit.rock-chips.com
 User **Gerrit account**
 Port 8222
 IdentityFile ~/.ssh/**private key file name**
 PreferredAuthentications publickey
 StrictHostKeyChecking no
 UserKnownHostsFile ~/.ssh/known_hosts
 PubKeyAcceptedKeyTypes +ssh-rsa
```

<!-- source:en p38 unit:190 -->

ファイルが存在しない場合は、手動で作成して正しい権限を設定してください。

<!-- source:en p39 unit:191 -->

```text
xx@ubuntu:~$ ls -l  ~/.ssh/config
-rw-r--r-- 1 xx xx 220 Nov 28 18:43 config
```

<!-- source:en p39 unit:192 -->

. . 環境確認完了後、SDKリリースノートで概略したプロセスに従い、コード同期を開始します。

<!-- source:en p39 unit:193 -->

#### 5.4.2 SDK同期エラーとソリューション {#542-sdk-synchronization-error-and-solution}

<!-- source:en p39 unit:194 -->

SDK 同期プロセス中に遭遇する一般的なエラーは、対応するソリューションと共にあります。 python バージョンエラー例 エラーログ:

<!-- source:en p39 unit:195 -->

```text
Traceback (most recent call last):
File "/root/repo/main.py", line 628, in <module>
_Main(sys.argv[1:])
File "/root/repo/main.py", line 602, in _Main
result = run()
File "/root/repo/main.py", line 595, in <lambda>
run = lambda: repo._Run(name, gopts, argv) or 0
File "/root/repo/main.py", line 264, in _Run
result = cmd.Execute(copts, cargs)
File "/root/repo/subcmds/init.py", line 531, in Execute
self._SyncManifest(opt)
File "/root/repo/subcmds/init.py", line 324, in _SyncManifest
clone_filter=opt.clone_filter):
File "/root/repo/project.py", line 1144, in Sync_NetworkHalf
clone_filter=clone_filter, retry_fetches=retry_fetches):
File "/root/repo/project.py", line 2139, in _RemoteFetch
ret = gitcmd.Wait()
File "/root/repo/git_command.py", line 379, in Wait
rc = self._CaptureOutput()
File "/root/repo/git_command.py", line 407, in _CaptureOutput
s.dest.write(buf)
UnicodeEncodeError: 'ascii' codec can't encode characters in position 8-12: ordinal not in
range(128)
Or
Traceback (most recent call last):Start related error
```

<!-- source:en p39 unit:196 -->

ソリューション: python 3.0 推奨バージョン(3.10.x以降、Python 2.0 が使用される場合は、 python3.0 推奨バージョンを切り替えてください。

<!-- source:en p39 unit:197 -->

2.7.11以降)、repoやpython環境によるバージョンの問題を回避するために、次の手順に従ってください。

<!-- source:en p40 unit:198 -->

```text
xx@ubuntu:~$ ./Gerrit_Account (Gerrit Account naming script).x (Make sure authorization
script has been run and the authorization file has been generated according to the
"Authentication and Authorization Mode (Mandatory)" chapter of this document.)
xx@ubuntu:~$ git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo (tag
v2.18)
xx@ubuntu:~$ cd rksdk (Switch to the sdk directory)
xx@ubuntu:~/rksdk$ ../repo/repo sync -c (Call just downloaded repo tool to resynchronize)
```

<!-- source:en p40 unit:199 -->

. . キーが生成されると、パスワードは次のログ情報を含むように設定されます。例のエラーログ:

<!-- source:en p40 unit:200 -->

```text
Enter passphrase for key '/home/junyikeji/.ssh/id_rsa':
```

<!-- source:en p40 unit:201 -->

ソリューション:キーの統一された管理のためにキーホルダーツールを使用することをお勧めします。または、代わりに、プライベートキーパスワードを空のものにリセットします。

<!-- source:en p40 unit:202 -->

```text
xx@ubuntu:~$ ssh-keygen -f ~/.ssh/id_rsa –p
```

<!-- source:en p40 unit:203 -->

. . SDK のパーミッションの問題: 以下のログ情報が含まれています: エラーログの例:

<!-- source:en p40 unit:204 -->

```text
Get ssh://git@ww.rockchip.com,cn:2222/Android s/rk3588-manifests.git
fatal: Could not read from remote repos itory.

please make sure you have the correct access rights
and the repository exists.
```

<!-- source:en p40 unit:205 -->

ソリューション:対応するSDKのパーミッションが適用されるかどうかを確認してください。 d. git設定エラー: 以下のログ情報が含まれています: エラーログの例:

<!-- source:en p40 unit:206 -->

```text
Please tell me who you are.
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
to set your account's default identity.
```

<!-- source:en p40 unit:207 -->

ソリューション:グローバルGitユーザー情報の設定や.gitconfigファイルの作成

<!-- source:en p41 unit:208 -->

```text
xx@ubuntu:~$ vi ~/.gitconfig
[color]
•       ui = true
[user]
•       name = xxx(fill in your name)
•       email = yyy(fill in your email)
```

<!-- source:en p41 unit:209 -->

. . サブ倉庫同期が失敗または参照が破損している。 エラーログの例:

<!-- source:en p41 unit:210 -->

```text
From ssh://www.rockchip.com.cn/repo/android/RKTools
[new branch] android-5.1 -> rk/android-5.1
[new branch] remotes/rk/rk3288/mid/android-5.1 -> rk/remotes/rk/rk3288/mid/android-5.1
[new branch] rk3036/wireless_dongle/5.1/develop -> rk/rk3036/wireless_dongle/5.1/develop
error: 'refs/remotes/rk/rk312x' exists; cannot create 'refs/remotes/rk/rk312x/mid/android-
5.1'
! [new branch] rk312x/mid/android-5.1 -> rk/rk312x/mid/android-5.1 (unable to update local
ref)
error: unable to resolve reference refs/remotes/rk/rk322x/box/android-5.1: Not a directory
! [new branch] rk322x/box/android-5.1 -> rk/rk322x/box/android-5.1 (unable to update local
ref)
error: 'refs/remotes/rk/rk3288' exists; cannot create 'refs/remotes/rk/rk3288/mid/android-
5.1'
```

<!-- source:en p41 unit:211 -->

ソリューション: erroneous サブリポジトリディレクトリを削除し、再同期します。

<!-- source:en p41 unit:212 -->

```text
xx@ubuntu:~$ rm -rf RKTools
xx@ubuntu:~$ .repo/repo/repo sync
```

<!-- source:en p41 unit:213 -->

あるいは、ローカルリポジトリにチェックアウトエラーが発生した場合は、次の3つの場所にある対応するミラーと非ミラーリポジトリのパスを削除し、同期を続行する必要があります。 (このタイプの同期障害は、手動で同期を中断することによって引き起こされます。これにより、ローカル同期データを破損します)。

<!-- source:en p41 unit:214 -->

```text
xx@ubuntu:~$ rm -rf .repo/project-objects/(sub-repository)
xx@ubuntu:~$ rm -rf .repo/projects/(sub-repository)
xx@ubuntu:~$ rm -rf ./(sub-repository)
```

<!-- source:en p41 unit:215 -->

f. locale の設定例外: エラーログの例:

<!-- source:en p42 unit:216 -->

```text
projects: 50% (235/469) perl: warning: Setting locale failed.
perl: warning: Please check that your locale settings:
LANGUAGE = (unset),
LC_ALL = (unset),
LC_PAPER = "zh_CN.UTF-8",
LC_ADDRESS = "zh_CN.UTF-8",
LC_MONETARY = "zh_CN.UTF-8",
LC_NUMERIC = "zh_CN.UTF-8",
LC_TELEPHONE = "zh_CN.UTF-8",
LC_IDENTIFICATION = "zh_CN.UTF-8",
LC_MEASUREMENT = "zh_CN.UTF-8",
LC_TIME = "zh_CN.UTF-8",
LC_NAME = "zh_CN.UTF-8",
LANG = "en_US.UTF-8"
are supported and installed on your system.
perl: warning: Falling back to the standard locale ("C").
```

<!-- source:en p42 unit:217 -->

ソリューション: .bashrc の最後に次のコンテンツを追加し、設定をロードします。

<!-- source:en p42 unit:218 -->

```text
xx@ubuntu:~$ vi ~/.bashrc
export LC_ALL=C
```

<!-- source:en p42 unit:219 -->

保存して実行します。:

<!-- source:en p42 unit:220 -->

```text
xx@ubuntu:~$ source ~/.bashrc
```

<!-- source:en p42 unit:221 -->

. . GitError エラー (強制同期が有効になっている必要があります) エラーログの例:

<!-- source:en p42 unit:222 -->

```text
GitError: --force-sync not enabled; cannot overwrite a local work tree. If you're
comfortable with the possibility of losing the work tree's git metadata, use `repo sync --
force-sync frameworks/native` to proceed.
```

<!-- source:en p42 unit:223 -->

ソリューション:バージョンv2.18リポジトリを使用して、再度同期します。

<!-- source:en p42 unit:224 -->

```text
xx@ubuntu:~$ git clone https://gerrit.rock-chips.com:8443/repo-release/tools/repo (Download
the tag v2.18 repo tool under your local home directory)
xx@ubuntu:~$ cd rksdk (Switch to the sdk directory)
xx@ubuntu:~/rksdk$ ../repo/repo sync -c --force-sync(Call just downloaded repo tool to
resynchronize)
```

<!-- source:en p43 unit:225 -->

h."fetch" が実行できなかった: エラーログの例:

<!-- source:en p43 unit:226 -->

```text
Fetching projects: 99% (477/481) Fetching projectplatform/external/libusb-compat
Fetching project platform/external/libseccomp-helper
error: Cannot fetch android/rk/u-boot
```

<!-- source:en p43 unit:227 -->

ソリューション: repo ツール バージョン v2.18 の使用を確認し、アクセス権限が正しいことを確認します。

<!-- source:en p43 unit:228 -->

```text
xx@ubuntu:~$ git clone "https://gerrit.rock-chips.com:8443/repo-release/tools/repo"
xx@ubuntu:~$ cd rksdk (Switch to the sdk directory)
xx@ubuntu:~/rksdk$ ../repo/repo sync -c --force-sync(Call just downloaded repo tool to
resynchronize)
```

<!-- source:en p43 unit:229 -->

.... sudo の場合のエラー エラーログ:

<!-- source:en p43 unit:230 -->

```text
xx@ubuntu:~$ sudo .repo/repo/repo sync -c
xx: Permission dented (publickey).
fatal: could not read from remote repository.
Please make sure you have the correct access rights and the repository exists.
Caborted by user
```

<!-- source:en p43 unit:231 -->

ソリューション: 認可スクリプトを走ったユーザと同じでリポジトリの動作を実行し、sudo を使用しないようにしてください。

<!-- source:en p43 unit:232 -->

```text
xx@ubuntu:~$ .repo/repo/repo sync -c
```

<!-- source:en p43 unit:233 -->

j. https エラー: エラーログの例:

<!-- source:en p43 unit:234 -->

```text
gnutls_handshake() failed: An unexpected TLS packet was received
Or
gnutls_handshake() failed: Start related error
```

<!-- source:en p43 unit:235 -->

ソリューション: システム内の git、curl、および gnutls モジュールを更新するため。

<!-- source:en p44 unit:236 -->

```text
xx@ubuntu:~$ sudo apt-get update
xx@ubuntu:~$ sudo apt upgrade git -y
xx@ubuntu:~$ sudo apt upgrade curl -y
```

<!-- source:en p44 unit:237 -->

依存関係をアップグレードおよび再インストールした後に問題が永続している場合、次の方法のいずれかを使用してください。 Ubuntu 20以上のシステムバージョンを使用することをお勧めします(Android SDKとLinux SDKの両方のコンパイルに必須)。 あるいは、以下に示すように、'ssh' プロトコルをダウンロードして使用できます。

<!-- source:en p44 unit:238 -->

```text
xx@ubuntu:~$repo init --repo-url https://gerrit.rock-chips.com:8443/repo-release/tools/repo
-u https://gerrit.rock-chips.com:8443/Android_U/manifests -b master -m
Android14.xml

update:

xx@ubuntu:~$ repo init --repo-url ssh://username@gerrit.rock-chips.com:8222/repo-
release/tools/repo
-u ssh://username@gerrit.rock-chips.com:8222/Android_U/manifests -b master -m
Android14.xml
```

<!-- source:en p44 unit:239 -->

上記に未対応のトラブルが発生した場合は、Rockchip公式バグシステム(https://redmine.rock-chips.com/),)に提出し、Rockchipチームが問題を解決するお手伝いをさせていただきます。 ローカルネットワークの問題による接続障害については、ユーザーは自らの処理を担います。

{% endraw %}
