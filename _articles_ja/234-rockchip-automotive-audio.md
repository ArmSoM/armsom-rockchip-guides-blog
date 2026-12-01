---
title: Rockchip自動車オーディオ開発者ガイド
description: Rockchip自動車オーディオ開発者ガイド — V1.0.0
excerpt: Rockchip自動車オーディオ開発者ガイド
translation_key: 234-rockchip-automotive-audio
slug: 234-rockchip-automotive-audio
lang: ja
date: '2026-10-26'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: android
products: []
tags:
- ArmSoM
- Rockchip
- アンドロイド
- オーディオ
- 自動車関連
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

# Rockchip自動車オーディオ開発者ガイド

中国語RK-KF-YF-784の8セクション技術版を完了して下さい。 カバーはV1.0.0と述べています。最後のリビジョンエントリはV0.2.0(Android 14の機能)と言う。 開示対象の開示 適当な源のプラットホーム: RK3588/RK3576、カーネル 5.10/6.10。 非サポートされたfeatureステートメントは、互換性を提示しない、歴史的なSDKを記述します。 中国語の元のみが存在し、英語の元図はありません。 技術的なイメージやテーブルはありません。すべてのコードと構成は編集可能です。 法的/連絡先、聴衆、リビジョン、コンテンツページを複製することは省略されます。 構成やハードウェアのテストは行いません。

編集監査: ページ分割コードに加わり、audioUseDynamicRouting Boolean をコードブロックに復元し、MMAP の MMAP 識別子に加わりました。 ソースの問題は保持: 3 つのボリューム グループが 4 つへの参照; attchedDevices、audio_policy_configuraion.xml、CarAudioManger、ture と booleanallowed のスペル。 XMLにはAUDIO_CHANNEL_OUT_STREOが含まれています。 </mixPort missing >, 未閉鎖の外札と元の*** / .... 省略。 これらは、黙って完了していません。 利用前に対象ブランチに対して検証します。例は、デプロイの設定を検証しません。 車両のアラート/緊急オーディオとボリューム/フォーカスルーティングは、安全に影響を与える可能性があります:生産ポリシーとして直接、独立したテスト環境で評価してください。

<!-- source:cn p2 unit:0 -->

## 基本コンセプト {#basic-concepts}

<!-- source:cn p2 unit:1-0 -->

AAOSは、Androidアプリケーションから音を管理し、それらのアプリケーションを制御し、サウンドタイプに応じてHAL出力デバイスに音声をルートします。

<!-- source:cn p2 unit:1-1 -->

### 論理的なオーディオストリーム {#logical-audio-streams}

<!-- source:cn p2 unit:1-2 -->

オーディオ属性はストリームを識別します。 アプリケーションの生成は、オンライン再生のためのAudioManagerやMediaPlayerなどの標準的なAndroid APIを介して1つ以上の論理的なオーディオデータストリームを生成できます。 アプリケーションのストリームは、AudioAttributes に関連付けられています。 AudioServiceは各々の論理ストリームを1つに送り、一つだけ、利用可能な物理出力ストリームを送信します。

<!-- source:cn p2 unit:1-3 -->

### 出力デバイス {#output-devices}

<!-- source:cn p2 unit:1-4 -->

オーディオHALレベルでは、AUDIO_DEVICE_OUT_BUSは、自動車用オーディオシステム用の一般的な出力デバイスタイプです。 詳細情報: https://source.android.com/docs/automotive/audio/audio-policy-configuration?hl=zh-cn

<!-- source:cn p2 unit:2 -->

## オーディオゾーンの設定 {#audio-zone-configuration}

<!-- source:cn p2 unit:3-0 -->

オーディオゾーンは、AAOSが管理する独立したオーディオエリアです。 各ゾーンには、独自の焦点管理と音量制御があり、車両の物理的な領域に対応しています。

<!-- source:cn p2 unit:3-1 -->

### ダイナミックなオーディオゾーン管理が可能 {#enable-dynamic-audio-zone-management}

<!-- source:cn p2 unit:3-2 -->

動的ルーティングを追加することで、デバイス下にある対応する製品ディレクトリのオーバーレイでスイッチを有効にします。

<!-- source:cn p2 unit:4 -->

```text
<bool name="audioUseDynamicRouting">true</bool>
```

<!-- source:cn p3 unit:5-0 -->

### オーディオエリアの設定 {#audio-area-configuration}

<!-- source:cn p3 unit:5-1 -->

デバイス下にある対応する製品ディレクトリに car_audio_configuration.xml と audio_policy_configuration.xml を編集することで、オーディオゾーンの設定を行います。

<!-- source:cn p3 unit:5-2 -->

### car_audio_configuration.xmlの設定 {#car_audio_configurationxml-configuration}

<!-- source:cn p3 unit:5-3 -->

デフォルト製品XMLは、4つの領域でユーザーに対応する4つのオーディオゾーンを設定します。 以下は、プライマリオーディオゾーンを占めるゾーンID 0で使用します。 3つのボリュームグループを定義します。 グループ内のデバイスは同じオーディオゲインを持っています。 ファーストグループは、bus0_media_outとbus6_notification_outを定義しています。 bus0_media_outは、音楽と発表のコンテキストを処理します。 ソースは、第二、3分の4と同様に続くと言います。 必要に応じてボリュームグループまたはゾーンを削除します。 注意:

<!-- source:cn p3 unit:6 -->

1. プライマリオーディオゾーンは、audioZoneIdゼロを常に備えています。

<!-- source:cn p3 unit:7 -->

2. audioZoneId と occupantZoneId の値は重複してはならない。 occupantZoneIdはUserIDおよびDisplayIDの地図を地図で運びます。 例えば、car_audio_configuration.xml の 3 つの occupantZoneId は 0、1 と 2 を 3 つのオーディオゾーンの構成を定義します。

<!-- source:cn p3 unit:8 -->

3. audioZoneId と occupantZoneId は、ワンツーワンマッピングが必要です。

<!-- source:cn p3 unit:9 -->

4. デバイスアドレスを割り当て、デバイスアドレスだけを割り当てる必要があります。

<!-- source:cn p3 unit:10 -->

```text
<carAudioConfiguration version="2">
    <zones>
        <zone name="primary zone" isPrimary="true" occupantZoneId="0">
            <volumeGroups>
                <group>
                    <device address="bus0_media_out">
                        <context context="music"/>
                        <context context="announcement"/>
                    </device>
                    <device address="bus6_notification_out">
                        <context context="notification"/>
                        <context context="system_sound"/>
                        <context context="emergency"/>
                        <context context="safety"/>
                        <context context="vehicle_status"/>
                        <context context="alarm"/>
                    </device>
                </group>
                <group>
                    <device address="bus1_navigation_out">
                        <context context="navigation"/>
                    </device>
                    <device address="bus2_voice_command_out">
                        <context context="voice_command"/>
                    </device>
                </group>
                <group>
                    <device address="bus4_call_out">
                        <context context="call"/>
                        <context context="call_ring"/>
                    </device>
                </group>
            </volumeGroups>
        </zone>
    </zones>
</carAudioConfiguration>
```

<!-- source:cn p4 unit:11-0 -->

###  audio_policy_configuration.xmlの設定 {#audio_policy_configurationxml-configuration}

<!-- source:cn p4 unit:11-1 -->

上位層サービスで利用するXMLの設定後、フレームワークのストリームとデバイスの設定:mixportとデバイスポート間のattchedDevices、mixport、デバイスポート、およびルートを追加します。 以下に示す例は、デバイスを定義し、ポートをストリームしたり、デバイスポートをストリーミングしたり、プライマリオーディオゾーンで必要なルートを移動したりします。

<!-- source:cn p4 unit:12 -->

```text
<modules>
      <!-- Primary Audio HAL -->
      <module name="primary" halVersion="3.0">
          <attachedDevices>
              <!-- One bus per context -->
              <item>bus0_media_out</item>
              <item>bus1_navigation_out</item>
              <item>bus2_voice_command_out</item>
              <item>bus4_call_out</item>
              <item>bus6_notification_out</item>
          </attachedDevices>
          <defaultOutputDevice>bus0_media_out</defaultOutputDevice>
          <mixPorts>
              <mixPort name="mixport_bus0_media_out" role="source"
                       flags="AUDIO_OUTPUT_FLAG_PRIMARY">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
                           channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
              </mixPort>
              <mixPort name="mixport_bus1_navigation_out" role="source">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
                           channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
              </mixPort>
              <mixPort name="mixport_bus2_voice_command_out" role="source">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
                           channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
              </mixPort>
              <mixPort name="mixport_bus4_call_out" role="source">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
                           channelMasks="AUDIO_CHANNEL_OUT_STREO"/>
              </mixPort
              <mixPort name="mixport_bus6_notification_out" role="source">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
                           channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
              </mixPort>
          </mixPorts>
          <devicePorts>
              <devicePort tagName="bus0_media_out" role="sink"
type="AUDIO_DEVICE_OUT_BUS"
                          address="bus0_media_out">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
                  <gains>
                      <gain name="" mode="AUDIO_GAIN_MODE_JOINT"
                            minValueMB="-3200" maxValueMB="600"
                            defaultValueMB="0" stepValueMB="100"/>
                  </gains>
              </devicePort>
              <devicePort tagName="bus1_navigation_out" role="sink"
type="AUDIO_DEVICE_OUT_BUS"
                      address="bus1_navigation_out">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
                  <gains>
                      <gain name="" mode="AUDIO_GAIN_MODE_JOINT"
                            minValueMB="-3200" maxValueMB="600"
                            defaultValueMB="0" stepValueMB="100"/>
                  </gains>
              </devicePort>
              <devicePort tagName="bus2_voice_command_out" role="sink"
type="AUDIO_DEVICE_OUT_BUS"
                          address="bus2_voice_command_out">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
                  <gains>
                      <gain name="" mode="AUDIO_GAIN_MODE_JOINT"
                            minValueMB="-3200" maxValueMB="600"
                            defaultValueMB="0" stepValueMB="100"/>
                  </gains>
              </devicePort>
              <devicePort tagName="bus4_call_out" role="sink"
type="AUDIO_DEVICE_OUT_BUS"
                          address="bus4_call_out">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
                  <gains>
                      <gain name="" mode="AUDIO_GAIN_MODE_JOINT"
                            minValueMB="-3200" maxValueMB="600"
                            defaultValueMB="0" stepValueMB="100"/>
                  </gains>
              </devicePort>
              <devicePort tagName="bus6_notification_out" role="sink"
type="AUDIO_DEVICE_OUT_BUS"
                          address="bus6_notification_out">
                  <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
                           samplingRates="48000"
channelMasks="AUDIO_CHANNEL_OUT_STEREO"/>
                  <gains>
                      <gain name="" mode="AUDIO_GAIN_MODE_JOINT"
                            minValueMB="-3200" maxValueMB="600"
                            defaultValueMB="0" stepValueMB="100"/>
                  </gains>
              </devicePort>
          </devicePorts>
          <!-- route declaration, i.e. list all available sources for a
given sink -->
          <routes>
              <route type="mix" sink="bus0_media_out"
sources="mixport_bus0_media_out"/>
              <route type="mix" sink="bus1_navigation_out"
sources="mixport_bus1_navigation_out"/>
              <route type="mix" sink="bus2_voice_command_out"
                     sources="mixport_bus2_voice_command_out"/>
              <route type="mix" sink="bus4_call_out"
sources="mixport_bus4_call_out"/>
              <route type="mix" sink="bus6_notification_out"
                     sources="mixport_bus6_notification_out"/>
          </routes>
</module>
```

<!-- source:cn p6 unit:15-0 -->

### プライマリゾーン(Android 14)で乗客のオーディオを再生 {#play-passenger-audio-in-the-primary-zone-android-14}

<!-- source:cn p6 unit:15-1 -->

プライマリスクリーンゾーンのデバイスを介してコンテキスト音楽で、乗客ゾーンオーディオを再生します。 ソースは、この機能を有効にするには、CarAudioManager API allowMediaAudioOnPrimaryZone(長のrequestId、ボロラ)を介して旅客ゾーンのuseridを渡ることを説明しています。

<!-- source:cn p6 unit:15-2 -->

### ダイナミックオーディオゾーン構成(Android 14) {#dynamic-audio-zone-configuration-android-14}

<!-- source:cn p6 unit:15-3 -->

1つのオーディオゾーン内で、コンテキストは2つの出力バスアドレスを持ち、再生中にそれらの間で切り替えることができます。 ダイナミックゾーンの自動車用オーディオ構成を変更します。 例では、ゾーン1の設定0とゾーン1の設定1をオーディオゾーンID1に設定します。

<!-- source:cn p6 unit:16 -->

```text
<carAudioConfiguration version="3">
  <zones>
      <zone name="Zone1" audioZoneId="1" occupantZoneId="1">
          <zoneConfigs>
              <zoneConfig name="Zone 1 Config 0" isDefault="true">
                  <volumeGroups>
                      <group>
                          <device address="bus_100">
                              <context context="music"/>
                                  ***
                          </device>
                      </group>
                  </volumeGroups>
              </zoneConfig>
              <zoneConfig name="Zone 1 Config 1">
                  <volumeGroups>
                      <group>
                          <device address="bus_101">
                              <context context="music"/>
                                  ***
                          </device>
                      </group>
                  </volumeGroups>
              </zoneConfig>
          </zoneConfigs>
      </zone>
</zones>
```

<!-- source:cn p6 unit:17 -->

注:

<!-- source:cn p6 unit:18 -->

1. zoneConfigアドレスは異なります。これらは非プライマリゾーンに追加することができます。

<!-- source:cn p6 unit:19-0 -->

2. audio_policy_configuraion.xml に追加されたデバイスアドレスを定義します。

<!-- source:cn p6 unit:19-1 -->

### オーディオゾーンミラーリング(Android 14) {#audio-zone-mirroring-android-14}

<!-- source:cn p7 unit:20 -->

音声ミラーリングにより、乗客が音声を共有できます。2台以上のデバイスが同じオーディオデータを受信できます。 以下は、bus_1000 アドレスでミラーデバイスを定義します。 外部アプリケーションは、enableMirrorForAudioZones を呼び出し、ミラー zoneID リストをシステムに渡します。 同等なオーディオデータをzoneIDsに関連したすべてのバスアドレスに出力します。

<!-- source:cn p7 unit:21 -->

```text
<carAudioConfiguration version="3">
   <mirroringDevices>
       <mirroringDevice address="bus_1000"/>
   </mirroringDevices>
  <zones>
    ....
  </zones>
</carAudioConfiguration>
```

<!-- source:cn p7 unit:22 -->

## オーディオフォーカス {#audio-focus}

<!-- source:cn p7 unit:23-0 -->

### 音声焦点の基本 {#audio-focus-basics}

<!-- source:cn p7 unit:23-1 -->

複数のアプリケーションがオーディオを再生し、混在する出力を混乱させないように、ユーザーが希望する音を聞くことができるオーディオフォーカス。 音を再生する前に、リクエストフォーカス。フォーカスが付与された後にのみ再生を開始します。

<!-- source:cn p7 unit:23-2 -->

### 音声フォーカスが必要なAPI {#api-for-acquiring-audio-focus}

<!-- source:cn p7 unit:23-3 -->

アンドロイドaudioManagerは、requestAudioFocusを機能し、フォーカスを取得しています。

<!-- source:cn p7 unit:23-4 -->

### AAOSの焦点要求処理 {#aaos-focus-request-handling}

<!-- source:cn p7 unit:23-5 -->

CarAudioService は、フォーカスリクエストがパラメーターと現在アクティブなコンテキストから成功するかを決定します。 ルールは、インタラクション行列を使用します。要求されたCarAudioContextと現在のフォーカスホルダーのCarAudioContextは、事前定義された排他的な、拒否または同時相互作用を持っています。 https://source.android.com/docs/devices/automotive/audio/audio-focus?hl=zh-cn を参照してください。 ソースは、car_audio_configuration.xmlのaudioUseHalDuckingSignals=tureを仕様します。 AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK、audioControl HAL onDevicesToDuckChangeは、ボリュームを減らすために呼び出されます。 偽の場合、HAL にイベントをダックし、上層が処理を行わない。

<!-- source:cn p7 unit:24 -->

## 容積の調節 {#volume-adjustment}

<!-- source:cn p7 unit:25-0 -->

### 容積の調節 {#volume-adjustment-1}

<!-- source:cn p7 unit:25-1 -->

外部アプリケーションは、関連するCarAudioManger APIを使用して、ボリュームを取得および設定する必要があります。 デバイス下にある製品オーバーレイでは、config_useFixedVolume=true を設定して、外部ハードウェアアンプを介してボリュームを調整します。 car_audio_configuration.xmlの同じvolumeGroupの装置は一緒に容積を変えます。 オーバーレイでconfig_handleVolumeKeysInWindowManager=trueを設定し、AndroidフレームワークではなくCarServiceに直接キー処理を送信します。 audioUseCarVolumeGroupMuting=true(推奨)を設定し、各ボリュームグループを独立してミュートできるようにします。 偽(デフォルト)では、個々のグループミュートが無効化され、ミュートはマスターミュートになります。 キーとUIのボリューム処理は、AndroidシステムオーディオフレームワークではなくcarAudioServiceに戻って呼び出します。キーは、プライマリ画面ゾーンの音量だけを制御することができます。

<!-- source:cn p7 unit:26 -->

## PCMプラグイン {#pcm-plugins}

<!-- source:cn p8 unit:27-0 -->

PCMプラグインは、PCMデバイス機能拡張、サンプルレート変換の処理、チャネルとその他の操作間のコピーをします。 vendor/etc/asound.conf で設定します。 フォーマットについては、ALSA プロジェクト - C ライブラリ参照: PCM (デジタルオーディオ) プラグイン (alsa-project.org) を参照してください。

<!-- source:cn p8 unit:27-1 -->

### dshareプラグイン {#dshare-plugin}

<!-- source:cn p8 unit:27-2 -->

このプラグインは、各チャネルに排他的なアクセスで複数のクライアント間で複数のチャネルを共有します。 共有プラグインとは異なり、明示的なサーバープロセスを必要としません。クライアントは、dmix や dsnoop と同様に、共有バッファを同時にアクセスします。 サポートされているパラメータは、次のようになります。

<!-- source:cn p8 unit:28 -->

```text
pcm.name {
    type dshare     # Direct sharing
    ipc_perm INT        # IPC permissions (octal, default 0600)
    slave STR
    # or
    slave {         # Slave definition
        pcm STR     # slave PCM name
        # or
        pcm { }     # slave PCM definition
        format STR  # format definition
        rate INT    # rate definition
        channels INT
        period_time INT # in usec
        # or
        period_size INT # in frames
        buffer_time INT # in usec
        # or
        buffer_size INT # in frames
        periods INT # when buffer_size or buffer_time is not specified
    }
    bindings {      # note: this is client independent!!!
        N INT       # maps slave channel to client channel N
    }
}
```

<!-- source:cn p8 unit:29-0 -->

### dsnoopプラグイン {#dsnoop-plugin}

<!-- source:cn p8 unit:29-1 -->

このプラグインは、複数のクライアント間でマルチチャネルキャプチャストリームを分割し、各チャネルへの排他的なアクセスを実現します。 サポートされているパラメータは、次のようになります。

<!-- source:cn p8 unit:30 -->

```text
pcm.name {
    type dsnoop     # Direct snoop
    slave STR
    # or
    slave {         # Slave definition
        pcm STR     # slave PCM name
        # or
        pcm { }     # slave PCM definition
        format STR  # format definition
        rate INT    # rate definition
        channels INT
        period_time INT # in usec
        # or
        period_size INT # in frames
        buffer_time INT # in usec
        # or
        buffer_size INT # in frames
        periods INT # when buffer_size or buffer_time is not specified
    }
    bindings {      # note: this is client independent!!!
        N INT       # maps slave channel to client channel N
    }
}
```

<!-- source:cn p9 unit:32 -->

## オーディオ・ハル {#audio-hal}

<!-- source:cn p9 unit:33-0 -->

Android は、アプリケーションサウンドを管理し、アプリケーションを制御し、HAL にルーティングするタイプに応じて機能します。 HALは、対応する出力デバイスを選択し、適切なスピーカーにルーティングします。

<!-- source:cn p9 unit:33-1 -->

### 出力デバイス {#output-devices-1}

<!-- source:cn p9 unit:33-2 -->

オーディオHALレベルでは、AUDIO_DEVICE_OUT_BUSは、汎用自動車出力装置に、各々の物理的なデバイスポートを代表しています。 ソースは、AUDIO_DEVICE_OUT_BUS が唯一のサポートされている自動車出力タイプであることを期待しています。 型はstart_output_streamを通過します。open_output_streamがストリームを開くと、バスアドレスがブート時に固定されます。

<!-- source:cn p9 unit:34 -->

```text
if (out->devices[i] == AUDIO_DEVICE_OUT_SPEAKER ||
  out->devices[i] == AUDIO_DEVICE_OUT_WIRED_HEADSET ||
  out->devices[i] == AUDIO_DEVICE_OUT_WIRED_HEADPHONE ||
  out->devices[i] == AUDIO_DEVICE_OUT_BUS) {
  audio_devices_t route_device = out->devices[i];
  route_pcm_card_open(adev->dev_out[SND_OUT_SOUND_CARD_SPEAKER].card,
getRouteFromDevice(route_device));
  if (out->address == NULL) {
      card = adev->dev_out[SND_OUT_SOUND_CARD_SPEAKER].card;
      device = adev->dev_out[SND_OUT_SOUND_CARD_SPEAKER].device;
  } else {
      if (strcmp(out->address, "bus0_media_out") == 0) {
          card = 103;
          device = 0;
      } else if (strcmp(out->address, "bus1_navigation_out") == 0) {
           card = 103;
           device = 1;
      } else if (strcmp(out->address, "bus2_voice_command_out") == 0) {
           card = 103;
           device = 2;
      } else if (strcmp(out->address, "bus4_call_out") == 0) {
           card = 103;
           device = 3;
      } else if (strcmp(out->address, "bus6_notification_out") == 0) {
           card = 103;
           device = 4;
      } else if (strcmp(out->address, "bus100_audio_zone_1") == 0) {
          card = 103;
          device = 5;
      } else if (strcmp(out->address, "bus200_audio_zone_2") == 0) {
          card = 103;
          device = 6;
      } else if (strcmp(out->address, "bus300_audio_zone_3") == 0) {
          card = 103;
          device = 7;
      } else {
          card = 103;
          device = 0;
      }
  }
}
```

<!-- source:cn p10 unit:36-0 -->

### 入力デバイス {#input-devices}

<!-- source:cn p10 unit:36-1 -->

録音中、音声HALは録音されたオーディオストリームを処理する方法を示すAudioSourceパラメータでopenInputStreamを受け取ります。

<!-- source:cn p10 unit:36-2 -->

### 重要なメモ {#important-notes}

<!-- source:cn p10 unit:37 -->

1. asound.confのカードおよび装置IDはHAL構成に一致しなければなりません。 例えば、bus0_media_out は cardID 103 とデバイス 0 を使用します。asound.conf は、対応する pcmC103D0p PCM ノードを定義する必要があります。

<!-- source:cn p10 unit:38 -->

2. ソースは、dshare/dsnoopプラグインのサウンドカード番号を100で起動する必要があります。

<!-- source:cn p10 unit:39 -->

## オーディオコントロールHAL {#audiocontrol-hal}

<!-- source:cn p10 unit:40-0 -->

AudioControl HALは、AAOSで導入された自動車用オーディオハードウェア制御HALです。 自動車用オーディオサービスは、それと通信します。 機器やラジオなどの外部ハードウェア、HAL によるサービスへの音声状態を報告する。AAOS オーディオの状態は、HAL を介して外部のオーディオハードウェアと対話することができます。

<!-- source:cn p10 unit:40-1 -->

### ボリュームコントロール(Android 12サポート) {#volume-control-android-12-support}

<!-- source:cn p10 unit:40-2 -->

アンドロイド12の自動車用オーディオサービスは、AudioControl HALを介して外部の自動車用オーディオハードウェアの音量を制御します。 ソースは、Android 14はまだこれをサポートしていません。 鴨やバランスなどの他の機能はまだサポートされていません。

<!-- source:cn p10 unit:41 -->

## アウディオ {#aaudio}

<!-- source:cn p10 unit:42-0 -->

### 基本コンセプト {#basic-concepts-1}

<!-- source:cn p10 unit:42-1 -->

AAudioは、Android 8.0以降で導入されたオーディオAPIです。 MMAP 対応の HAL とドライバーで使用した際、低レイテンシのデータパスは再生と録音遅延を低減します。 AAudio は、共有モードと排他的なモードを持っています。 専用モードでは、クライアントアプリケーションコードは、ALSAドライバーと共有されるメモリマップバッファに直接書き込むことができます。 共有モードでは、AudioServer で実行するミキサーは MMAP バッファを使用します。 専用モードはミキサーを迂回し、レイテンシを大幅に削減します。

<!-- source:cn p10 unit:42-2 -->

### 設定の追加 {#adding-configuration}

<!-- source:cn p10 unit:42-3 -->

AAudio MMAP はデフォルト SDK では有効ではありません。

<!-- source:cn p10 unit:43 -->

1. 製品ディレクトリにbuild.propでAAudioを有効にします。

<!-- source:cn p10 unit:44 -->

```text
PRODUCT_PROPERTY_OVERRIDES += aaudio.mmap_policy=2
PRODUCT_PROPERTY_OVERRIDES += aaudio.mmap_exclusive_policy=2
```

<!-- source:cn p10 unit:45 -->

必要に応じて1、2、3を選択して下さい。2つは推奨されます。 1 = AAUDIO_POLICY_NEVER: 従来のパスのみ、MMAPなし。 2 = AAUDIO_POLICY_AUTO:MMAPを試して、失敗したり利用できなくなったりすると、レガシーパスに戻ります。 3 = AAUDIO_POLICY_ALWAYS:MMAPのみ、レガシーフォールバックなし。

<!-- source:cn p10 unit:46 -->

2. AAudio の出力カードおよび装置を構成して下さい。 AAudio 出力パスのカードを選択します。 不要で、SDK のデフォルトは 1 のデバイス 0 にカードします。

<!-- source:cn p10 unit:47 -->

```text
PRODUCT_PROPERTY_OVERRIDES += aaudio.mmap_card=card:0dev:0
```

<!-- source:cn p11 unit:48 -->

3. MMAP ストリームポートを audio_policy_configuration.xml に追加します。 mixports を mmap_no_irq_out と mmap_no_irq_in に追加して、デバイスポートにルートを作成できます。 XML の channelMasks、DTS の TDM チャンネル数、HAL がカーネルの設定を承諾しなければならないチャンネル数。 SDK のデフォルトは 8 つのチャネルです。

<!-- source:cn p11 unit:49 -->

```text
<mixPort name="mmap_no_irq_out" role="source"
flags="AUDIO_OUTPUT_FLAG_DIRECT|AUDIO_OUTPUT_FLAG_MMAP_NOIRQ">
 <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"
          samplingRates="48000"
channelMasks="AUDIO_CHANNEL_OUT_STEREO,AUDIO_CHANNEL_INDEX_MASK_8"/>
</mixPort>
<mixPort name="mmap_no_irq_in" role="sink"
flags="AUDIO_INPUT_FLAG_MMAP_NOIRQ">
 <profile name="" format="AUDIO_FORMAT_PCM_16_BIT"

samplingRates="8000,11025,12000,16000,22050,24000,32000,44100,48000"

channelMasks="AUDIO_CHANNEL_IN_MONO,AUDIO_CHANNEL_IN_STEREO,AUDIO_CHANNEL_IN_FRONT_BACK"/>
</mixPort>
<routes>
 <route type="mix" sink="bus0_media_out"
sources="mixport_bus0_media_out,mmap_no_irq_out"/>
 <route type="mix" sink="mmap_no_irq_in"
    sources="Built-In Mic,Built-In Back Mic,Echo-Reference Mic"/>
</routes>
```

{% endraw %}
