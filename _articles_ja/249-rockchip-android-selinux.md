---
title: Rockchip Android SELinux (Sepolicy) 開発者ガイド
description: RockchipアンドロイドSELinux(Sepolicy)開発者ガイド — sepolicy, init, Binder, HAL, AVC, Android 7.1–10
excerpt: Rockchip Android SELinux (Sepolicy) 開発者ガイド
translation_key: 249-rockchip-android-selinux
slug: 249-rockchip-android-selinux
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- Rockchip
- ArmSoM
- アンドロイド
- リリース
- 分離症
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip Android SELinux (Sepolicy) 開発者ガイド

2019年の技術文脈で、中国のRockchip文書RK-KF-YF-217 V1.0に基づくArmSoMのプラットホームの参照。 Android 7.1、8.0 +、および10.0 BSPの例を、SoC、カーネル、またはArmSoMボードのサポートマトリックスなしでカバーします。 実際のSDKに対して、セポリシーディレクトリ、インシグネト構、パーティション、および変数をビルドすることを確認します。 ハードウェア検証は行いません。

ルート、書き込み、許認可された開発装置だけのための許容および敏感なpermission例はです。 生産のための必須アクセス制御を復元および検証します。 決して許さないか、または禁止された助成金を盲目的にコピーしないでください。 業務の前のバックアップ コマンドは実行されません。

## 1. . SeAndroid導入 {#1-introduction-to-seandroid}

### 1.1 SeAndroidの目的 {#11-purpose-of-seandroid}

Android のセキュリティモデルは、アプリケーションサンドボックスに部分的に依存しています。各アプリケーションは、独自のサンドボックスで動作します。 Android 4.3以前は、各アプリに固有のuidとuidベースのリソースアクセスが割り当てられたインストールは、従来のLinuxの裁量管理(DAC)に従っています。 Android 4.3 以降、SELinux はサンドボックスの境界を定義します。 Android は、root 権限を持つものを含むすべてのプロセスに対して、必須アクセス制御 (MAC) を使用します。 官僚的な制約は特権プロセスを制約します。 ソースは、Android 4.4 がデフォルト AOSP ポリシーでエンフォアリングモードを有効にした状態です。 モードの強制では、ポリシー違反がブロックされ、不正なアクセスはdmesgとlogcatに記録されます。 これらのログを調べると、違反を特定し、ソフトウェアとポリシーを改善するのに役立ちます。 この履歴ステートメントは、ユニバーサルリリース/サポートアサーションではなく、ソースアカウントとして保持されます。

### 1.2 SeAndroidのセキュリティポリシー {#12-seandroid-security-policy}

セキュリティコンテキストはオブジェクトに添付されたラベルです。 SELinux ユーザ、ロール、タイプ、セキュリティレベルを含むコロンスペアリングです。`user:role:type:rank`. `ps -Z` でそれを点検して下さい:

```text
LABEL                           USER     PID   PPID  NAME
u:r:init:s0                     root      1     0     /init
u:r:kernel:s0                  root      2     0     kthreadd
...
u:r:kernel:s0                  root      258   2     irq/322-HPH_R O
u:r:logd:s0                     logd      259   1     /system/bin/logd
u:r:healthd:s0                 root      260   1     /sbin/healthd
u:r:lmkd:s0                     root      261   1     /system/bin/lmkd
u:r:servicemanager:s0          system    262   1     /system/bin/servicemanager
u:r:vold:s0                     root      263   1     /system/bin/vold
```

左の列はSContextの処理です。 ソースは、最初のプロセス`/system/bin/logwrapper`を呼び出し、表示された最初の行は`/init`ですが、`u:r:init:s0`を提供します。 `u`はSELinuxユーザー(SeAndroidは`u`を定義)を指す。`r`はロールを記述する。 ユーザーは、異なる権限を持つ複数のロールに所属することができます。 `init`はプロセスドメイン/タイプです。 ソースは100以上のAndroidタイプを記述します。 `S0`は、セキュリティレベルのソースのスペルです(サンプルは実際に`s0`を使用しています)。 MLS はプロセスとファイルを分類し、アクセスには対応するレベルが必要です。 認証の一貫性を保ち、これらのソースを保管します。

### 1.3 キー SeAndroid ファイル {#13-key-seandroid-files}

`*.te` のポリシー ソース ファイルは終り、ドメインおよびラベルを定義します。 `/device/manufacturer/device-name/sepolicy` では、新しいファイルが必要な場合がありますが、可能な既存のファイルを更新してください。 コンテキスト記述ファイルは以下のとおりです。

1. `file_contexts` はファイルとラベルを貼り、複数のユーザースペースコンポーネントで使用されます。 ラベルを追加するときに作成または更新します。 再構築ファイルシステムイメージを再構築するか、再ラベルが必要なファイルで`restorecon`を実行します。 アップグレード中に、システムとユーザデータに自動的に変更が適用されます。 別のパーティションでは、読み書きを実装した後に `restorecon_recursive` を `init.board.rc` に追加します。

2. `genfs_contexts` は、proc や vfat などの拡張属性なしでファイルシステムをラベル付けします。 カーネルポリシーの一部として読み込まれますが、変更は既存のカーネルの inode に影響しない可能性があります。 完全適用するために、リブートまたはアンマウント/リマウント。 ソースは、vfat などのファイルシステムにマウントされたラベルを割り当てる `context=mount` も記述しています。 ターゲットシステム内の実際のマウント構文を確認します。

3. `property_contexts` は、どのプロセスがそれらを置くかを制御するために Android システム プロパティをラベル付けます。 init は起動時にそれを読み込みます。

4. `service_contexts` は、Android Binder サービスと制御をラベル付けします。このプロセスは、Binder リファレンスを追加/登録または検索/クエリすることができます。サービスマネージャーは、ブートでそれを読み込みます。

5. `seapp_contexts`はアプリプロセスと`/data/data`をラベル付けます。 zygoteは、各アプリの起動時にそれを読み込みます。 インストールされた読み込みは、ブート中に行います。

6. `mac_permissions.xml`は、アプリケーション署名とオプションでパッケージ名を使用して、seinfoタグを割り当てます。 `seapp_contexts` は、seinfo をキーとして使用し、すべてのマッチングアプリに特定のラベルを割り当てます。 system_serverは起動時に読みます。

BoardConfig.mk:ポリシー/コンテキストファイルの変更後、`/device/rockchip/device-name/BoardConfig.mk`を更新します。

```text
BOARD_SEPOLICY_DIRS += \
        <root>/device/rockchip/device-name/sepolicy
```

Android 8.0+ では、以下の部分は必要ありません。 ソースコードの末尾の句読点は、`sepolicy.te。` が問題として保持されます。

```text
BOARD_SEPOLICY_UNION += \
        genfs_contexts \
        file_contexts \
        sepolicy.te。
```

## 2. . 分離問題の確認 {#2-confirming-sepolicy-related-problems}

1. 機能がユーザイメージで失敗しても、ユーザデバッグで機能しない場合は、権限の欠如が責任を負う場合があります。

2. SELinux のデニアルは、カーネルまたは Android ログで `avc:denied` として表示されます。 最初に、エンフォアシングの対の許されたモードを識別します。 もし、 再現性のある場合には、暫定モードでテストを一時的にしてSELinux制約が関与しているかどうかを判断します。 制御されたデバッグにこれを制限して下さい。

```text
adb shell setenforce 0
```

ソースは、`setenforce 0`一時的なSELinuxの無効化と`setenforce 1`を有効にします。 より正確には、許可/エンフォアメントを切り替えます。 SELinux自体を削除または無効にしません。

3. 関連するログをコマンドでキャプチャします。

```text
adb shell logcat | grep avc

adb shell dmesg | grep avc
```

## 3. . 分離規則の追加と有効化 {#3-adding-and-validating-sepolicy-rules}

### 3.1 ログからの許可を付与する {#31-deriving-permissions-from-logs}

例1

```text
audit(1444651438.800:8): avc: denied { search } for pid=158 comm="setmacaddr"
name="/" dev="nandi" ino=1 scontext=u:r:engsetmacaddr:s0
tcontext=u:object_r:vfat:s0 tclass=dir permissive=0
```

許可を欠く: `search`; 対象: `engsetmacaddr`; 対象: `vfat`; ファイルクラス: `dir`. 結果のソース規則:

```text
allow engsetmacaddr vfat:dir { search };
```

例2

```text
auditd  (  627):  avc: denied { write } for pid=15848 comm=“system_server”
name=“enable” dev=“sysfs” ino=9381 scontext=u:r:zygote:s0
tcontext=u:object_r:sysfs:s0 tclass=file permissive=1
```

許可を欠く: `write`; 対象: `scontext=u:r:zygote:s0`; 対象: `tcontext=u:object_r:sysfs:s0`; ファイルクラス: `tclass=file`. 結果のソース規則:

```text
allow zygote sysfs:file write
```

例3

```text
audit(1441759284.810:5): avc: denied { read } for pid=1494 comm="sdcard"
name="0" dev="nandk" ino=245281 scontext=u:r:sdcardd:s0
tcontext=u:object_r:system_data_file:s0 tclass=dir permissive=0
```

許可を欠く: `read`; 対象: `sdcardd`; 対象: `system_data_file`; ファイルクラス: `dir`. 結果のソース規則:

```text
allow sdcardd system_data_file:dir read
```

例4:ioctl 固有の処理

```text
avc: denied { ioctl } for path="/dev/cmx_ddlsw" dev="tmpfs" ino=10422
ioctlcmd=4d02 scontext=u:r:system_server:s0
tcontext=u:object_r:cmx_ddlsw_device:s0 tclass=chr_file permissive=0
```

ioctl を許した後、ソースコードに基づいて、具体的な iocmd を指定します。 元のルールは(`chr_file`は`file`と異なる)続く。元の`allowxperm`のスペルは保持されます。 対象 SDK から検証して利用する前に、

```text
allow system_server cmx_ddlsw_device:file { ioctl };
allowxperm system_server cmx_ddlsw_device:file ioctl { 0x4d02 };
```

1. AVC ログは、一度に 1 つの権限の失敗だけを明らかにすることができます。読み込まれた後、次の失敗を書き込みます。 ソースは、よりデニアルを見て、繰り返しの試行を減らすために、制御された許容モードのデバッギングをお勧めします。

2. 括弧のグループ権限、マクロの使用。 ソースは、互換性のためにマクロを強く支持します。 事例:

```text
allow engsetmacaddr vfat:dir { search write add_name create};
```

### 3.2 監査2allowでルール生成を簡素化 {#32-simplifying-rule-generation-with-audit2allow}

1. logcat またはシリアル出力から AVC 拒否されたエントリを抽出します。この例では、すべての一致するエントリを抽出します。

```text
$ adb shell "cat /proc/kmsg | grep avc" > avc_log.txt
```

2. `source build/envsetup.sh`が環境をインポートした後に、review2allowでポリシーを生成します。 ソースもここでAudio2allowを綴ります。これはソースtypoとして記録されます。

```text
$ audit2allow -i avc_log.txt
```

3. 生成されたポリシーを適切なteファイルに追加します。通常は`/device/<company>/common/sepolicy`または`/device/<company>/$DEVICE/sepolicy`の下にあります。 実際のディレクトリを`get_build_var`で決定します。 生成されたルールを盲目に付与するのではなく、権限を見直します。

### 3.3 変更を適用 {#33-applying-changes}

ログに続いて、対応するポリシーファイルを`$SDK/device/rockchip/common`で編集します。 アンドロイド8.0 + (旧バージョンの`boot.img`)で`vendor.img`を再構築し、フラッシュを解除します。 Android 10.0 の場合、ソースは、fastboot 経由で `odm.img` を書き込みさせることを指定します。

## 4. . GMS関連試験 {#4-gms-related-tests}

```text
GtsSecurityHostTestCases
CtsSecurityHostTestCases
```

## 5. .. 新規起動サービスの許可 {#5-permissions-for-new-boot-services}

### 5.1 フレームワークサービスの追加: redmine:179485 {#51-adding-a-framework-service-redmine179485}

Java Binderサービスはフレームワークインターフェイスを呼び出したり、特別なインターフェイスをアプリに提供する必要がありうる:

```text
    @Override
    public void onStart() {
        publishBinderService("ccc_service", new BinderService());

        publishLocalService(CCCServiceInternal.class, new LocalService());

        Watchdog.getInstance().addMonitor(this);
        Watchdog.getInstance().addThread(mHandler);
    }
```

`get_build_var BOARD_PLAT_PRIVATE_SEPOLICY_DIR`を実行します。 返されたディレクトリでは、`service.te` を編集し、例えば `device/rockchip/common/sepolicy/private/service.te` を編集し、インサート:

```text
type ccc_service, system_api_service, system_server_service, service_manager_type;
```

それから、このコンテキスト・アソシエーションを同じディレクトリに`device/rockchip/common/sepolicy/private/service_contexts`に追加して、サービスをラベル付けします。 ソースは、service_contextディレクトリにも言及しています。 上記`ccc`と`ccc_service`のネーミングの違いを確認します。

```text
ccc u:object_r:ccc_service:s0
```

### 5.2 自動スタートバイナリサービス:Android 7.1 {#52-autostart-binary-service-android-71}

`rockchip.sample.nougat.sh` などの起動時に自動的に実行するバイナリまたはスクリプトを追加します。

```text
#! /system/bin/sh
echo "starting service..."
```

最初のスクリプト行はシェルを識別しなければなりません。ソースは、上記のように、`!`の後にスペースを要求します。 このセクションで変更されたファイルは、`get_build_var BOARD_SEPOLICY_DIRS` が返したディレクトリにあります。

init.rc、読み込まれたrcファイル、または新しく宣言されたrcファイル内のサービスが宣言されます。

```text
service rockchip-sample-nougat-sh /system/bin/rockchip.sample.nougat.sh
    class main
    user root
    group root wifi
    oneshot
```

シンタックスは`service service_name service_path`です。 スクリプトは、file_contextラベルで、サービス名を直接実行可能かつ従わなければなりません。 スクリプトではなく、サービス主体をsh/shellする`/system/bin/sh xxx.sh`を使用しないでください。 `class`は起動フェーズを指し、必要に応じて調整します。 `oneshot`は、一度起動して終了します。 ソースは、非自動起動サービスが`disable`と`start servic_name`を使用すると述べています。両方のスペルは、書面で記録され、initの構文に対してチェックする必要があります。

スクリプトサービスが適切でない例:

```text
service rockchip-sample-nougat-sh /system/bin/sh /system/bin/rockchip.sample.nougat.sh
    class main
    user root
    group root wifi
    oneshot
```

行政下の新しい`rockchip_sample_nougat.te`のドメインを宣言:

```text
type rockchip_sample_nougat, domain;
type rockchip_sample_nougat_exec, exec_type, file_type;

init_daemon_domain(rockchip_sample_nougat)
```

実行可能ラベルをラベル化し、それをte宣言に結びつける spolicy `file_contexts`に追加します。

```text
/system/bin/rockchip\.sample\.nougat\.sh u:object_r:rockchip_sample_nougat_exec:s0
```

フォーマット: 宣言されたteタイプに一致する`service_path u:object_r:te_type_name_exec:s0`。 エスケープキャラクター`\`を観察。 これにより、例が完成します。

### 5.3 Autostartバイナリサービス:Android 8.0 + {#53-autostart-binary-service-android-80}

ここには、`get_build_var BOARD_SEPOLICY_DIRS` が返したディレクトリにすべてのファイルが保存されます。 xxxservice は Android 7.1 に似ていますが、プログラム/スクリプトはvendor/bin/ でなければいけません。 1. init.rc または別の rc ファイル:

```text
service xxxservice /vendor/bin/xxxservice
    class main
    oneshot
```

2. xxxservice.te: エクセク型をvendor_file_typeと関連付ける。

```text
type xxxservice, domain;
type xxxservice_exec, exec_type, vendor_file_type, file_type;
init_daemon_domain(xxxservice)
```

3. file_contexts:Android 7.1で、追加します。

```text
/vendor/bin/xxxservice u:object_r:xxxservice_exec:s0
```

### 5.4 Android 7.1–9.0 (内部参照) の新しいバイナリサービス例を完了して下さい {#54-complete-new-binary-service-example-for-android-7190-internal-reference}

```text
https://10.10.10.29/#/q/topic:%22npu+monitor+service%22
```

外部のネットワークアドレスではなく、外部にアクセスできない状態です。

### 5.5 Android 8.0 +でHALサービスを追加する {#55-adding-a-hal-service-on-android-80}

Android 8.0 は hwservice を導入し、Google のドキュメントをコンセプトに相談します。 NFC、指紋、またはアイリス認知モジュールなどのハードウェアを一般的にサポートします。 NXP NFC HALサービスを追加します。

インスタンスノードを追加します。`get_build_var DEVICE_MANIFEST_FILE`を実行し、返されたファイルを編集します(たとえば`device/rockchip/common/manifest.xml`)、サービスノードを追加します。

```text
 <hal format="hidl">
        <name>vendor.nxp.nxpnfc</name>
        <transport>hwbinder</transport>
        <version>1.0</version>
        <interface>
            <name>INxpNfc</name>
            <instance>default</instance>
        </interface>
    </hal>
```

ユニファイドスタートアップのhwserviceを使用する。 rc例:

```text
service vendor.nxp.nxpnfc-1-0 /vendor/bin/hw/vendor.nxp.nxpnfc@1.0-service

    class hal
    user system
    group system
```

rc で `class hal` を宣言すると、HAL サービスとして分類されます。 ソースは、 init の開始半相で hwservice を通してこれらの開始を言います。

宣言hwservice: `get_build_var BOARD_SEPOLICY_DIRS`を実行し、hwservice.teを返されたディレクトリーで編集します。

```text
type vnd_nxpnfc_hwservice, hwservice_manager_type;
```

サービス実行可能なラベルを埋め込む: `get_build_var BOARD_SEPOLICY_DIRS` でディレクトリを再度見つけ、file_contexts を編集します。

```text
/vendor/bin/hw/vendor\.nxp\.nxpnfc@1\.0-service u:object_r:nxpnfc_hal_exec:s0
```

明示的なインスタンスを結合: hwservice_contexts を `get_build_var BOARD_SEPOLICY_DIRS` で編集します。 新規マニフェストインスタンスに対する名前をチェックします。マッチしなければなりません。

```text
vendor.nxp.nxpnfc::INxpNfc u:object_r:vnd_nxpnfc_hwservice:s0
```

サービス宣言: `get_build_var BOARD_SEPOLICY_DIRS` で返されたディレクトリに nxpnfc.te を作成します。 最終のadd_hwserviceは、nfcプロセスが新しいサービスを開始するときにのみ必要です。

```text
type nxpnfc_hal, domain;
type nxpnfc_hal_exec, exec_type, vendor_file_type, file_type;
init_daemon_domain(nxpnfc_hal)
add_hwservice(nfc, vnd_nxpnfc_hwservice)
```

## 6. .. アンドロイド8.0 +トラブルシューティング {#6-android-80-troubleshooting}

### 6.1 SELinuxはAndroid 8.0 +で無効にする方法は? {#61-how-can-selinux-be-disabled-on-android-80}

ソースは、Android 8.0 + SELinux を無効にできません。, 唯一の許可された実行. 出典ログの最後に、`permissive=0`は、デニアルが強制されることを意味します。 `permissive=1`は情報処理であり、その拒否は動作をブロックしません。 `adb shell getenforce`を実行: 許認可は、許認可を示し、強制は、強制的なことを示します。 これにより、BSP のコンテキストがソースで記述され、ターゲットビルドのセキュリティ検証を置き換えません。

### 6.12 SELinuxが許可するにどのように変更されるのですか? {#612-how-is-selinux-changed-to-permissive}

`androidboot.selinux=permissive`をcmdlineに追加します。 最初にubootブランチを識別します。

```text
cd u-boot; git branch -a
```

開発: parameter.txt に追加します。次の開発: カーネルの dts で選択したノードの bootargs に追加します。たとえば、px30-android.dtsi です。

### 6.13 ユーザーのファームウェアで許可されている方法は? {#613-how-is-permissive-enabled-in-user-firmware}

6.12 セクションの後で、システム/中心の下の次の源の変更を加えて下さい。 デフォルトの生産セキュリティポリシーではなく、デバッグリファレンスです。

```text
kenjc@ubuntu:~/1_RK3326_P_29/system/core/init$ git diff
diff --git a/init/Android.mk b/init/Android.mk
index c4a6a50..58161ca 100644
--- a/init/Android.mk
+++ b/init/Android.mk
@@ -14,7 +14,7 @@ init_options += \
 else
 init_options += \
     -DALLOW_LOCAL_PROP_OVERRIDE=0 \
-    -DALLOW_PERMISSIVE_SELINUX=0 \
+    -DALLOW_PERMISSIVE_SELINUX=1 \
     -DREBOOT_BOOTLOADER_ON_PANIC=0 \
     -DWORLD_WRITABLE_KMSG=0 \
     -DDUMP_ON_UMOUNT_FAILURE=0
```

### 6.2 なぜ、アプリは許可を追加すると、許可なく許可ノードにアクセスできませんか? {#62-why-can-an-app-still-not-access-a-node-in-permissive-after-adding-permissions}

ソースは、ログ内の`c512,c768`による機密権限を識別します。 untrusted_app.te への試みられた付加は次のとおりです:

```text
allow untrusted_app audio_device:chr_file { open write read };
```

以下は、次の非公式の文字が現れます。

```text
[ 141.935275] type=1400 audit(1546939304.786:43): avc: denied { write } for
pid=1836 comm="Thread-4" name="pcmC0D1c" dev="tmpfs" ino=11947
scontext=u:r:untrusted_app:s0:c512,c768 tcontext=
u:object_r:audio_device:s0 tclass=chr_file permissive=1
```

ノードが機密audio_deviceであるかを最初に決定します。 可能であれば、アクセスされたディレクトリ/ファイルを変更し、その型スコープの狭幅を変更します。

1. `/dev/pcmc00xx` などのソースやログから正確なノードを識別します。
2. file.te などの関連 te ファイル内の新しいタイプを宣言します。

```text
type test_audio_device, dev_type;
```

3. file_context の新しいタイプに厳密なノードを結合しました:

```text
/dev/pcmc00xx u:object_r:test_audio_device:s0
```

4. 必要な権限の追加または変更:

```text
allow untrusted_app test_audio_device:chr_file { open write read };
```

ソースは、GMS 認定なしで、そのようなオブジェクトは mlstrustedobject を割り当てることができるが、深刻なセキュリティ上の問題を引き起こすため、明示的にこれを捨てることも言う。 以下は、非安全なソース例として保存されます。推奨事項ではありません。

```text
typeattribute audio_device mlstrustedobject;
```

### 6.3 なぜ新しいサービスはAndroid 8.0 +で起動しませんか? {#63-why-does-a-new-service-not-start-on-android-80}

第5章を使ったトラブルシューティング Android 8.0+ の新しいサービスがベンダーの下にあります。

### 6.4 許可を付与した後の失敗をビルド:xxx を な {#64-build-failure-after-granting-permissions-neverallow-xxx}

source は、この属性を広範囲の権限に渡して、要求される正確なノードを指定することで、それらを宣言し、絞り込むことを推奨します。 そのクロスリファレンスは「セクション2」と述べています。 実際のルールと、制約を削除するのではなく、問題を見つけるために診断を許さない。

### 6.5 システム経由でのシステムコマンド() は、Android 8.0 以降にベンダーのバイナリサービスで失敗します。 {#65-system-commands-via-system-fail-in-vendor-binary-services-after-android-80}

ベンダーサービス PATH は `/vendor/bin:/vendor/xbin` にオーバーライドされているため、システムパーティションのコマンドが見つかりません。

```text
cc_binary {
    name: "sh_vendor",
    defaults: ["sh-defaults"],
    stem: "sh",
    vendor: true,
    cflags: [
        // Additional flags for vendor variant
        "-UMKSH_DEFAULT_PROFILEDIR",
        "-UMKSHRC_PATH",
        "-UMKSH_DEFAULT_EXECSHELL",
        "-DMKSH_DEFAULT_PROFILEDIR=\"/vendor/etc\"",
        "-DMKSHRC_PATH=\"/vendor/etc/mkshrc\"",
        "-DMKSH_DEFAULT_EXECSHELL=\"/vendor/bin/sh\"",
        "-DMKSH_DEFPATH_OVERRIDE=\"/vendor/bin:/vendor/xbin\"",
    ],
}
```

呼び出し内のシステムパスを追加します。例えば:

```text
system("export PATH=$PATH:/system/bin; input tap 0 0");
```

子プロセスをフォークするシステム: エクスポートを呼び出すと、別々に入力しないでください。 1つの呼び出しで一緒に実行します。

### 6.6 どのディレクトリが編集され、どのように変化が影響するのか? {#66-which-directories-should-be-edited-and-how-do-changes-take-effect}

各セクションのget_build_varコマンドでファイルを検索します。 ソースは、Android 8.0 + はシステム/セポシーを編集する必要はありません。 不足しているターゲットファイルを作成します。 ビルドアウトプットマッピングは、次の通りです。実際のBSPを検証します:

```text
BOARD_SEPOLICY_DIRS/BOARD_PLAT_PUBLIC_SEPOLICY_DIR -> vendor/etc/selinux
BOARD_PLAT_PRIVATE_SEPOLICY_DIR -> system/etc/selinux
```

### 6.7 なぜ、なぜ拒否がioctlを許可した後続行しますか? {#67-why-do-denials-continue-after-allowing-ioctl}

ioctlはドライバーに直接操作し、数千のコマンドをカバーします。そのため、許可はコンクリートcmdを識別しなければなりません。 3.1 セクションで 4 の例を参照してください。

## 編集とソースのメモ {#editorial-and-source-notes}

- 英語PDFのマッチングはなく、英語、ロシア語、ドイツ語は中国語のフルボディを翻訳しています。 このページの技術的なコンテンツを含む10ページにわたる6つの章は、すべて保持されます。 技術的な数字が存在しません。 ノンテクニカルカバーテーブル、コンテンツリスト、分類は省略されます。
- グレーボックス内の解説は、コードとして分類されていない編集可能な偽物として復元されます。 ログ、ルール、Java、init、XML、パッチ、ビルド例は残ります。 同一位置のフィリチュア、分割コード、変位説明、ビジュアルコマンドラップを複製します。
- ソースの問題は明示的まま: /system/bin/logwrapper versus /init; S0/s0; ccc/ccc_service; 欠如はセミコロン; chr_file/file と allowxperm; audio2allow; sepolicy.te。; 無効; servic_name; コンテキスト=マウント; 歴史的パスとイメージ ロール. 対象 SDK に対してそれぞれ検証します。 出典番号 6.12/6.13 が保持されます。
- ソースは、c512,c768 を機密権限として扱い、許可の狭い化を提案し、ビルドを許さない。 これらは、普遍的な診断を検証されていない、ソースの説明です。 安全でないmlstrustedobject例とその厳しいリスク警告は残っています。
- GTS/CTS は、ArmSoM の結果ではなく、ソースコードのテスト名です。 社内リンクがアクセスできませんでした。 すべての言語は、復元されたコードを共有します。 説明的なプロスは実行可能コードではありません。

[Rockchip](https://www.rock-chips.com/)・[ArmSoM](https://docs.armsom.org/)・[AOSP SELinux](https://source.android.com/docs/security/features/selinux/customize)

{% endraw %}
