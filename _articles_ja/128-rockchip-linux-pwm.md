---
title: RockchipLinux PWM開発者ガイド:構成、キャプチャ、フィルタ、IRおよび波生成
description: RockchipLinux PWM開発者ガイド:構成、キャプチャ、フィルタ、IRおよび波生成 — V3.6.0
excerpt: RockchipLinux PWM開発者ガイド:構成、キャプチャ、フィルタ、IRおよび波生成 — V3.6.0
translation_key: 128-rockchip-linux-pwm
slug: 128-rockchip-linux-pwm
lang: ja
date: '2026-10-23'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- PWM
- Linux
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

ソース RK-KF-YF-029 V3.6.0. パルス幅変調(PWM)は、マイクロプロセッサのデジタル出力を使用してアナログ回路を制御し、測定、通信、電力制御、変換で広く使用されています。 こちらのガイドでは、RockchipPWMの機能、使用方法、トラブルシューティングをカバーしています。 プラットフォーム参照のみ:ArmSoMボード SoC、SDK/BSP、カーネル、PWMチャネル、IOMUXおよび電圧ドメインを確認します。 ArmSoM ハードウェアの検証はありません。すべてのボードがリストされている機能をサポートしていないためです。 中国語は中国系ソースコードを使用しています。英語/ロシア語/ドイツ語では英語のソース図を使用します。 コマンドはソースコードの例で、ハードウェア上で実行されていない。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

| SoC | ソースカーネルの最小限 |
| --- | --- |
| RK3036 | Linux 4.4 |
| RK312X/PX3SE | Linux 4.4 |
| RK3288 | Linux 4.4 |
| RK322X/RK312XH | Linux 4.4 |
| RK3308 | Linux 4.4 |
| RK322XH/RK332X | Linux 4.4 |
| RK3326/PX30 | Linux 4.4 |
| RK3368/PX5 | Linux 4.4 |
| RK3399 | Linux 4.4 |
| RK1808 | Linux 4.4 |
| RV1109/RV1126 | Linux 4.19 |
| RK356X | Linux 4.19 |
| RK3588 | Linux 5.10 |
| RV1103/RV1106 | Linux 5.10 |
| RK3528 | Linux 4.19 |
| RK3562 | Linux 5.10 |
| RK3576 | Linux 6.1 |
| RV1103B | Linux 5.10 |
| RK3506 | Linux 6.1 |
| RV1126B | Linux 6.1 |

<!-- en PDF p.5 -->

## 1. . ドライバー {#1-driver}

<!-- en PDF p.5 -->

### 1.1 カーネルドライバ {#11-kernel-driver}

<!-- en PDF p.5 -->

#### 1.1.1 ドライバーファイル {#111-driver-files}

<!-- en PDF p.5 -->

Linux-5.10 以降:

<!-- en PDF p.5 -->

```text
drivers/pwm/pwm-rockchip.c
```

<!-- en PDF p.5 -->

Linux-6.1 以降:

<!-- en PDF p.5 -->

```text
drivers/pwm/pwm-rockchip.c
drivers/pwm/pwm-rockchip-test.c
```

<!-- en PDF p.5 -->

Linux-6.1 は、PWM v4 ドライバーをサポートし始めます。 PWM v1-v3 は Linux-5.10 でサポートされ、以下は v1 インターフェイスを共有します。 以下は、以下は、以下は、PWM v1 と呼ばれます。 Linux-6.1 は、テスト機能と問題の配置のための新しいテストドライバを追加します。 また、さまざまな PWM 関数のアプリケーション例として使用されます。 CONFIG_PWM_ROCKCHIP_TEST は、それを使用するためにオンにする必要があります。

<!-- en PDF p.5 -->

#### 1.1.2 DTSの構成 {#112-dts-configuration}

<!-- en PDF p.5 -->

DTSでは、PWM ノードは通常、PWM フレームワークが提供するさまざまなインターフェイスで PWM が構成され、使用している他のドライバによって参照されます。 一般的なバックライトドライバーを例にまとめました。 PWM v1:

<!-- en PDF p.5 -->

```text
backlight: backlight {
    compatible = "pwm-backlight";
    pwms = <&pwm5 0 25000 0>;
    ......
};
```

<!-- en PDF p.5 -->

PWM v4:

<!-- en PDF p.5 -->

```text
backlight: backlight {
    compatible = "pwm-backlight";
    pwms = <&pwm1_6ch_1 0 25000 0>;
    ......
};
```

<!-- en PDF p.5 -->

PWM v1 と PWM v4 ノードはそれぞれ異なる名前です。PWM v1 は pwmX を使用します: コントローラ id X / 4 チャンネル id X % 4. PWM v4 は pwmX_Ych_Z を使用します。X は、コントローラー ID、Y のチャンネル数、Z チャンネル id を使用します。 Linux-4.4 以降は Linux-3.10 で使用している 2 の代わりに 3 PWM パラメータをサポートしました。このカウントは #pwm-cells に対応しています。Documentation/devicetree/bindings/pwm/pwm.txt を参照してください。以下のパラメーターについて説明します。

<!-- en PDF p.5 -->

パラメーター1は、PWMのインデックス(リクエストへのチップインデックス)で、0で固定されます。各Rockchip PWMチャネルは1つのPWMデバイスに対応し、各デバイスは1つのチップのみです。

<!-- en PDF p.6 -->

パラメーター2は、PWM出力波形の期間を表し、単位はnsです。 例の25000 nsは40KHzの周波数に変換します。 パラメータ3は、デフォルトは0にオプションのパラメータ極性を表します。 偏光を反転したい場合は、PWM_POLARITY_INVERTEDに設定します。

<!-- en PDF p.7 -->

## 2. . 機能サポート {#2-feature-support}

<!-- en PDF p.7 -->

| SoC | PWMバージョン | チャンネル | 連続的 | ワンショット | キャプチャ | フィルター | グローバルコントロール | 出力オフセット | カウンター | 頻度メートル | IR出力 | IR入力 | 波の発電機 | 双眼鏡カウンター |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RK3036 | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | N | N | N |
| RK312X/PX3SE | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | N | N | N |
| RK3288 | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | N | N | N |
| RK322X/RK312XH | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | N | N | N |
| RK3308 | v2 | 4 | Y | Y | Y | Y | N | N | N | N | N | Y | N | N |
| RK322XH/RK332X | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | Y | N | N |
| RK3326/PX30 | v2 | 4 | Y | Y | Y | Y | N | N | N | N | N | Y | N | N |
| RK3368/PX5 | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | N | N | N |
| RK3399 | v2 | 4 | Y | Y | Y | N | N | N | N | N | N | N | N | N |
| RK1808 | v2 | 4 | Y | Y | Y | Y | N | N | N | N | N | Y | N | N |
| RV1109/RV1126 | v2 | 4 | Y | Y | Y | Y | N | N | N | N | N | Y | N | N |
| RK356X | v2 | 4 | Y | Y | Y | Y | N | N | N | N | N | Y | N | N |
| RK3588 | v2 | 4 | Y | Y | Y | Y | N | N | N | N | N | Y | N | N |
| RV1103/RV1106 | v3 | 4 | Y | Y | Y | Y | N | Y | Y | N | Y | Y | N | N |
| RK3528 | v3 | 4 | Y | Y | Y | Y | N | Y | Y | N | Y | Y | N | N |
| RK3562 | v3 | 4 | Y | Y | Y | Y | N | Y | Y | N | Y | Y | N | N |
| RK3576 | v4(PWM0) | 2 | Y | Y | Y | Y | Y | Y | N | N | N | Y | N | N |
| RK3576 | v4(PWM1) | 6 | Y | Y | Y | Y | Y | Y | Y | Y | N | N | Y | Y |
| RK3576 | v4(PWM2) | 8 | Y | Y | Y | Y | Y | Y | N | N | Y | Y | N | Y |
| RV1103B | v4(PWM0) | 4 | Y | Y | Y | Y | Y | Y | Y | Y | N | Y | N | N |
| RV1103B | v4(PWM1) | 4 | Y | Y | Y | Y | Y | Y | N | N | N | N | N | N |
| RV1103B | v4(PWM2) | 4 | Y | Y | Y | Y | Y | Y | N | N | N | N | N | N |
| RK3506 | v4(PWM0) | 4 | Y | Y | Y | Y | Y | Y | N | N | N | Y | Y | N |
| RK3506 | v4(PWM1) | 8 | Y | Y | Y | Y | Y | Y | Y | Y | Y | N | N | Y |
| RV1126B | v4(PWM0) | 8 | Y | Y | Y | Y | Y | Y | N | N | N | N | N | Y |
| RV1126B | v4(PWM1) | 4 | Y | Y | Y | Y | Y | Y | Y | Y | N | Y | N | N |
| RV1126B | v4(PWM2) | 8 | Y | Y | Y | Y | Y | Y | N | N | N | N | Y | Y |
| RV1126B | v4(PWM3) | 8 | Y | Y | Y | Y | Y | Y | N | N | N | N | N | Y |

<!-- en PDF p.7 -->

<!-- en PDF p.8 -->

PWM v2 各コントローラーは4つのチャネルを持っています。 各コントローラーの任意のチャンネルで、連続、ワンショット、キャプチャモードがサポートされています。 コントローラー1チャンネルにつき1チャンネルでフィルタのみ有効 各コントローラーのチャンネル3でのみ、IR入力に対応。 PWM v3 新たに追加されたカウンターと出力オフセット機能は、各コントローラーの任意のチャンネルでサポートされています。 その他はPWM v2と同じです。 PWM v4 チャネル数は、異なるコントローラー間で異なる場合があり、最大8チャンネルの1つのコントローラでサポートされます。 連続、ワンショット、キャプチャ、グローバル制御、出力オフセット、フィルタモードは各コントローラーの任意のチャネルでサポートされています。 カウンター、周波数計、IR出力、IR入力機能は、コントローラーの1つのチャネルのみで、これらの機能を同時に有効化できる機能がサポートされています。 ワンコントローラーの複数のチャンネルで、同時にこの機能を有効化できるため、一部のコントローラが動作する。 バイファシックカウンターは、一部のコントローラーでサポートされており、シングルコントローラの複数のチャネルではこの機能をサポートできます。 DTSの設定では、arch/arm/boot/dts/rk3506g-iotest-pwm-test.dtsi を参照することができます。 A相チャネルに対応したPWMノードのみが有効化され、B相チャネルは対応するIOMUX設定が必要です。

<!-- en PDF p.8 -->

## 3. . 応用ノート {#3-application-notes}

<!-- en PDF p.8 -->

PWMカーネルとユーザスペースのアプリケーションメソッドは、Documentation/devicetree/bindings/pwm/pwm.txtで説明されています。このセクションでは、主にRockchipプラットフォームのPWM機能のさらなる拡張に焦点を当てています。

<!-- en PDF p.8 -->

### 3.1カーネルドライバ {#31-kernel-driver}

<!-- en PDF p.8 -->

カーネルドライバでPWMを使用する場合は、「DTS Configuration」の章でバックライトドライバーの設定方法を参照し、ドライバーノードの下にpwms属性を追加し、次に次のインターフェイスを通してPWMデバイスを get/put することができます。

<!-- en PDF p.8 -->

```text
struct pwm_device *pwm_get(struct device *dev, const char *con_id);
void pwm_put(struct pwm_device *pwm);

struct pwm_device *devm_pwm_get(struct device *dev, const char *con_id);
struct pwm_device *devm_fwnode_pwm_get(struct device *dev, struct fwnode_handle *fwnode, const char *con_id);
```

<!-- en PDF p.8 -->

実装と機能の説明については、include/linux/pwm.h と drivers/pwm/core.c を参照してください。 PWMフレームワーク(Linux-5.10から抽出された、レガシードライバに関連するすべてのインターフェイスは、Linux-6.1で削除されています):

<!-- en PDF p.8 -->

```text
/**
 * struct pwm_ops - PWM controller operations
 * @request: optional hook for requesting a PWM
 * @free: optional hook for freeing a PWM
 * @capture: capture and report PWM signal
 * @apply: atomically apply a new PWM config
 * @get_state: get the current PWM state. This function is only
 *         called once per PWM device when the PWM chip is
 *         registered.
 * @get_output_type_supported: get the supported output type of this PWM
 * @owner: helps prevent removal of modules exporting active PWMs
 * @config: configure duty cycles and period length for this PWM
 * @set_polarity: configure the polarity of this PWM
 * @enable: enable PWM output toggling
 * @disable: disable PWM output toggling
 */
struct pwm_ops {
    int (*request)(struct pwm_chip *chip, struct pwm_device *pwm);
    void (*free)(struct pwm_chip *chip, struct pwm_device *pwm);
    int (*capture)(struct pwm_chip *chip, struct pwm_device *pwm,
               struct pwm_capture *result, unsigned long timeout);
    int (*apply)(struct pwm_chip *chip, struct pwm_device *pwm,
             const struct pwm_state *state);
    void (*get_state)(struct pwm_chip *chip, struct pwm_device *pwm,
              struct pwm_state *state);
    int (*get_output_type_supported)(struct pwm_chip *chip,
            struct pwm_device *pwm);
    struct module *owner;

    /* Only used by legacy drivers */
    int (*config)(struct pwm_chip *chip, struct pwm_device *pwm,
              int duty_ns, int period_ns);
    int (*set_polarity)(struct pwm_chip *chip, struct pwm_device *pwm,
                enum pwm_polarity polarity);
    int (*enable)(struct pwm_chip *chip, struct pwm_device *pwm);
    void (*disable)(struct pwm_chip *chip, struct pwm_device *pwm);

    ANDROID_KABI_RESERVE(1);
};
```

<!-- en PDF p.9 -->

Linux-4.4 以降では、設定、有効化、無効化などのインタフェースが実装されていないが、代わりに適用を実行します。 目的は、int pwm_apply_state(struct pwm_device *pwm、const struct pwm_state *state) 関数を使用して、PWM デバイスの複数のパラメータを指示 pwm_state を介して原子的に変更することです。

<!-- en PDF p.9 -->

```text
/*
 * struct pwm_state - state of a PWM channel
 * @period: PWM period (in nanoseconds)
 * @duty_cycle: PWM duty cycle (in nanoseconds)
 * @polarity: PWM polarity
 * @enabled: PWM enabled status
 * @usage_power: If set, the PWM driver is only required to maintain the power
 *               output but has more freedom regarding signal form.
 *               If supported, the signal can be optimized, for example to
 *               improve EMI by phase shifting individual channels.
 */
struct pwm_state {
    u64 period;
    u64 duty_cycle;
    enum pwm_polarity polarity;
#ifdef CONFIG_PWM_ROCKCHIP_ONESHOT
    u64 oneshot_count;
    u32 oneshot_repeat;
    u64 duty_offset;
#endif /* CONFIG_PWM_ROCKCHIP_ONESHOT */
    bool enabled;
    bool usage_power;
};
```

<!-- en PDF p.10 -->

PWMフレームワークが提供するインターフェースで、コンテント、ワンショット、キャプチュアなどのPWMの基本的な機能を適用できます。RockchipプラットフォームPWM v4がサポートする周波数メーター、カウンター、ウェーブジェネレータなどの機能には、ヘッダファイルinclude/linux/pwm-rockchip.hを使用する必要があります。以下は、各機能とそのアプリケーションへの詳細な導入です。また、デモドライバーdrivers/pwm/pwm-rockchip-test.cを参照することもできます。

<!-- en PDF p.10 -->

#### 3.1.1 コンチネンタル {#311-continous}

<!-- en PDF p.10 -->

連続出力モードは、指定されたデューティサイクルでPWM波形の連続出力をサポートしています。

<!-- en PDF p.10 -->

```text
pwm_get_state(pdev, &state);
state.period = period;
state.duty_cycle = duty;
state.polarity = polarity;
state.enabled = enable;
pwm_apply_state(pdev, &state);
```

<!-- en PDF p.10 -->

#### 3.1.2 ワンショット {#312-oneshot}

<!-- en PDF p.10 -->

出力モードは、指定されたPWM波形の数を出力する機能をサポートしています。CONFIG_PWM_ROCKCHIP_ONESHOTの設定はカーネルでオンにする必要があります。

<!-- en PDF p.10 -->

```text
pwm_get_state(pdev, &state);
state.period = period;
state.duty_cycle = duty;
state.duty_offset = duty_offset;
state.polarity = polarity;
state.oneshot_count = rpt_first;
state.oneshot_repeat = rpt_second;
pwm_apply_state(pdev, &state);
```

<!-- en PDF p.10 -->

oneshot_countは、指定されたデューティサイクルで出力される波形の数を表しています。 出力が終わると、波形の上限はPWM v4に拡張されています。 出力波形の実際の数は、oneshot_repeat * oneshot_countです。 出力が完了すると、ワンショットモードが中断されます。 必要に応じて、drivers/pwm/pwm-rockchip-irq-callbacks.h割込み処理機能に対応するロジックを追加できます。

<!-- en PDF p.10 -->

```text
static void rockchip_pwm_oneshot_callback(struct pwm_device *pwm, struct pwm_state *state)
{
    /*
     * If you want to enable oneshot mode again, config and call
     * pwm_apply_state().
     *
     * struct pwm_state new_state;
     *
     * pwm_get_state(pwm, &new_state);
     * new_state.enabled = true;
     * ......
     * pwm_apply_state(pwm, &new_state);
     *
     */
}
```

<!-- en PDF p.11 -->

#### 3.1.3 キャプチャ {#313-capture}

<!-- en PDF p.11 -->

入力キャプチャモードは、入力波形の高低レベルとの間の計算をサポートしています。

<!-- en PDF p.11 -->

```text
pwm_capture(pdev, &cap_res, timeout_ms);
```

<!-- en PDF p.11 -->

timeout_ms の後の計算された結果 cap_res を戻して下さい:

<!-- en PDF p.11 -->

```text
/**
 * struct pwm_capture - PWM capture data
 * @period: period of the PWM signal (in nanoseconds)
 * @duty_cycle: duty cycle of the PWM signal (in nanoseconds)
 */
struct pwm_capture {
    unsigned int period;
    unsigned int duty_cycle;
};
```

<!-- en PDF p.11 -->

#### 3.1.4 フィルター {#314-filter}

<!-- en PDF p.11 -->

入力フィルタ構成は、フィルタウィンドウの幅より低い入力波形のノイズをフィルタアウトできるキャプチャ/IR入出力/バイファシックカウンターと組み合わせて使用する必要があります。

<!-- en PDF p.11 -->

```text
rockchip_pwm_set_filter(pdev, filter_window_ns);
```

<!-- en PDF p.11 -->

filter_window_nsはフィルタウィンドウの幅です。

<!-- en PDF p.11 -->

#### 3.1.5 グローバル制御 {#315-global-control}

<!-- en PDF p.11 -->

グローバルな制御モードは、マルチチャネル構成の同期更新をサポートしています。 大陸/一行モードで組み合わせることで、出力同期、補完的な出力、その他の機能を実現できます。

<!-- en PDF p.11 -->

```text
// join the global control group
rockchip_pwm_global_ctrl(pdev0, PWM_GLOBAL_CTRL_JOIN);
rockchip_pwm_global_ctrl(pdev1, PWM_GLOBAL_CTRL_JOIN);
rockchip_pwm_global_ctrl(pdev2, PWM_GLOBAL_CTRL_JOIN);
// assign one channel to obtain the permission of global control
rockchip_pwm_global_ctrl(pdev0, PWM_GLOBAL_CTRL_GRANT);
// use pwm_apply_state() to update configurations for each channel
......
// update the configs for all channels in group
rockchip_pwm_global_ctrl(pdev0, PWM_GLOBAL_CTRL_UPDATE);
// enable all channels in group
rockchip_pwm_global_ctrl(pdev0, PWM_GLOBAL_CTRL_ENABLE);
// reclaim the permission of global control
rockchip_pwm_global_ctrl(pdev0, PWM_GLOBAL_CTRL_RECLAIM);
// exit the global control group
rockchip_pwm_global_ctrl(pdev0, PWM_GLOBAL_CTRL_EXIT);
rockchip_pwm_global_ctrl(pdev1, PWM_GLOBAL_CTRL_EXIT);
rockchip_pwm_global_ctrl(pdev2, PWM_GLOBAL_CTRL_EXIT);
```

<!-- en PDF p.11 -->

グローバルな制御モードで各コマンドの説明:

<!-- en PDF p.11 -->

```text
/**
 * enum rockchip_pwm_global_ctrl_cmd - commands for pwm global ctrl
 * @PWM_GLOBAL_CTRL_JOIN: join the global control group
 * @PWM_GLOBAL_CTRL_EXIT: exit the global control group
 * @PWM_GLOBAL_CTRL_GRANT: obtian the permission of global control
 * @PWM_GLOBAL_CTRL_RECLAIM: reclaim the permission of global control
 * @PWM_GLOBAL_CTRL_UPDATE: update the configs for all channels in group
 * @PWM_GLOBAL_CTRL_ENABLE: enable all channels in group
 * @PWM_GLOBAL_CTRL_DISABLE: disable all channels in group
 */
enum rockchip_pwm_global_ctrl_cmd {
    PWM_GLOBAL_CTRL_JOIN,
    PWM_GLOBAL_CTRL_EXIT,
    PWM_GLOBAL_CTRL_GRANT,
    PWM_GLOBAL_CTRL_RECLAIM,
    PWM_GLOBAL_CTRL_UPDATE,
    PWM_GLOBAL_CTRL_ENABLE,
    PWM_GLOBAL_CTRL_DISABLE,
};
```

<!-- en PDF p.12 -->

#### 3.1.6 出力オフセット {#316-output-offset}

<!-- en PDF p.12 -->

出力オフセットモードは指定された時間にPWM出力波形オフセットをサポートしています。通常、グローバル制御と組み合わせて1ショットモードで使用されます。これは、pwm_stateを指示するデューティオフセットパラメータに対応しています。ワンショットモードの説明を参照できます。

<!-- en PDF p.12 -->

#### 3.1.7 カウンター {#317-counter}

<!-- en PDF p.12 -->

入力カウントモードは入力波形の数をカウントするサポートします。

<!-- en PDF p.12 -->

```text
rockchip_pwm_set_counter(pdev, PWM_COUNTER_INPUT_FROM_IO, true);
msleep(timeout_ms);
rockchip_pwm_set_counter(pdev, 0, false);
rockchip_pwm_get_counter_result(pdev, &counter_res, true);
```

<!-- en PDF p.12 -->

timeout_msの直後にカウンターを閉じて、カウント結果counter_resを取得します。

<!-- en PDF p.12 -->

#### 3.1.8 頻度メートル {#318-frequency-meter}

<!-- en PDF p.12 -->

周波数カウンターモードは入力波形の頻度を計算するのを助けます。

<!-- en PDF p.12 -->

```text
rockchip_pwm_set_freq_meter(pdev, timeout_ms, PWM_COUNTER_INPUT_FROM_IO, &freq_hz);
```

<!-- en PDF p.12 -->

timeout_ms の後に計算された結果 freq_hz を返します。

<!-- en PDF p.12 -->

#### 3.1.9 IRの出力 {#319-ir-output}

<!-- en PDF p.12 -->

赤外線出力モードは、NEC形式で赤外線波形を出力するサポートです。カーネルでは、CONFIG_RC_COREとCONFIG_LIRCの設定を有効にする必要があります。 以前のバージョンでは、RCデバイス用のフレームワークのサポートが有効になり、後者はRCデバイス用のユーザースペースインターフェイスを提供します。

<!-- en PDF p.12 -->

```text
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>
#include <string.h>
#include <stdlib.h>
#include <sys/ioctl.h>
#include <sys/mman.h>
int main(int argc, char **argv)
{
    int fp = 0;
    int len = 0;
    int buf[7] = {0};
    char name[32];
    if (argc != 2) {
        printf("Usage: ./rc_tx_test 0/1/2/...\n");
        return -1;
    }
    sprintf(name, "/dev/lirc%s", argv[1]);
    fp = open(name, O_RDWR);
    if (fp < 0)
    {
        printf("Error : Can not open lirc device\n");
        return -1;
    }
    buf[0] = 0x2328;
    buf[1] = 0x1194;
    buf[2] = 0x08ca;
    buf[3] = 0x0230;
    buf[4] = 0x0230;
    buf[5] = 0x069a;
    buf[6] = 0xf00f0ff0;
    len = write(fp, (char *)buf, sizeof(buf));
    if (len < 0)
    {
        printf("Error : Can not write to lirc device\n");
        return -1;
    }
    close(fp);
    printf("Exit ir tx test\n");
    return 0;
}
```

<!-- en PDF p.13 -->

RCデバイスおよびユーザースペースインターフェースに関する詳細な情報については、「Documentation/userspace-api/rc/」ディレクトリにあるドキュメントを参照してください。 「Documentation/userspace-api/media/rc/lirc/」のドキュメントの指示によると、 記述されたバッファはパルス/スペースシーケンスでなければなりません。 ただし、Rockchipプラットフォームは、7つのパラメータのみを必要とするシンプルな設定方法をサポートしています。 詳しくは、ドライバーファイル「drivers/pwm/pwm-rockchip.c」のコメントをご覧ください。

<!-- en PDF p.13 -->

```text
static int rockchip_pwm_ir_transmit_v4(struct pwm_chip *chip, unsigned int *txbuf, unsigned int count)
{
......
    /*
     * Each value in the txbuf[] is in microseconds(us).
     * txbuf[0]: the low duration of NEC leader code.
     * txbuf[1]: the high duration of NEC leader code.
     * txbuf[2]: the high duration of NEC repeat code.
     * txbuf[3]: the low duration of NEC logic '0' and '1'.
     * txbuf[4]: the high duration of NEC logic '0'.
     * txbuf[5]: the high duration of NEC logic '1'.
     * txbuf[6]:
     * For 8-bit address code:
     *   bit[31:24]             bit[23:16]    bit[15:8]              bit[7:0]
     *   command inverted code  command code  address inverted code  address code
     *
     * For 16-bit address code:
     *   bit[31:24]             bit[23:16]    bit[15:8]              bit[7:0]
     *   command inverted code  command code  address code bit[15:8] address code bit[7:0]
     */
    preload = txbuf[0] << IR_TRANS_OUT_LOW_PRELOAD_SHIFT |
          txbuf[1] << IR_TRANS_OUT_HIGH_PRELOAD_SHIFT;
    spreload = txbuf[2] << IR_TRANS_OUT_HIGH_SIMPLE_PRELOAD_SHIFT;
    low_period = txbuf[3] << IR_TRANS_OUT_DATA_LOW_PERIOD_SHIFT;
    high_period = txbuf[4] << IR_TRANS_OUT_HIGH_PERIOD_FOR_ZERO_SHIFT |
              txbuf[5] << IR_TRANS_OUT_HIGH_PERIOD_FOR_ONE_SHIFT;
    tx_value = txbuf[6] << IR_TRANS_OUT_VALUE_SHIFT;
......
}
```

<!-- en PDF p.14 -->

#### 3.1.10 IR入力 {#3110-ir-input}

<!-- en PDF p.14 -->

詳細は「Rockchip_Developer_Guide_PWM_IR_CN」をご覧ください。対応するカーネルドライバはdriver/input/remotectl/rockchip_pwm_remotectl.cです。

<!-- en PDF p.14 -->

#### 3.1.11 波の発電機 {#3111-wave-generator}

<!-- en PDF p.14 -->

Waveform ジェネレータモードは、波形テーブルの設定に応じて指定された波形を出力する機能をサポートしています。

<!-- en PDF p.14 -->

```text
// setup the duty table
for (i = 0; i < PWM_TABLE_MAX; i++)
    table[i] = i * PWM_WAVE_STEP;
duty_table.table = table;
duty_table.offset = (channel_id % 3) * PWM_TABLE_MAX;
duty_table.len = PWM_TABLE_MAX;

// setup the repeat time for each parameter in table
wave_config.rpt = PWM_WAVE_RPT;

// setup the clk rate
wave_config.clk_rate = 400000;

// If duty_en is true, the wave will get duty config from table each PWM_WAVE_RPT period, and the same to period_en
wave_config.duty_table = &duty_table;
wave_config.period_table = NULL;
wave_config.enable = enable;
wave_config.duty_en = true;
wave_config.period_en = false;

// setup the width_mode and update_mode
wave_config.width_mode = PWM_WIDTH_MODE;
wave_config.update_mode = PWM_WAVE_INCREASING_THEN_DECREASING;

// setup the start and end index in duty/period table
wave_config.duty_max = (channel_id % 3 + 1) * PWM_TABLE_MAX - 1;
wave_config.duty_min = (channel_id % 3) * PWM_TABLE_MAX;
wave_config.period_max = 0;
wave_config.period_min = 0;
wave_config.offset = 0;

// setup the middle index to change table config in interrupt if needed.
wave_config.middle = PWM_TABLE_MAX / 2;
rockchip_pwm_set_wave(pdev, &wave_config);

// enable the continous mode
pwm_get_state(pdev, &state);
state.period = period;
state.duty_cycle = duty;
state.polarity = polarity;
state.enabled = enable;
pwm_apply_state(pdev, &state);
```

<!-- en PDF p.15 -->

波モードに関連する構成と説明は以下の通りです。

<!-- en PDF p.15 -->

```text
/**
 * enum rockchip_pwm_wave_table_width_mode - element width of pwm wave table
 * @PWM_WAVE_TABLE_8BITS_WIDTH: each element in table is 8bits
 * @PWM_WAVE_TABLE_16BITS_WIDTH: each element in table is 16bits
 */
enum rockchip_pwm_wave_table_width_mode {
    PWM_WAVE_TABLE_8BITS_WIDTH,
    PWM_WAVE_TABLE_16BITS_WIDTH,
};

/**
 * enum rockchip_pwm_wave_update_mode - update mode of wave generator
 * @PWM_WAVE_INCREASING:
 *     The wave table address will wrap back to minimum address when increase to
 *     maximum and then increase again.
 * @PWM_WAVE_INCREASING_THEN_DECREASING:
 *     The wave table address will change to decreasing when increasing to the maximum
 *     address. it will return to increasing when decrease to the minimum value.
 */
enum rockchip_pwm_wave_update_mode {
    PWM_WAVE_INCREASING,
    PWM_WAVE_INCREASING_THEN_DECREASING,
};

/**
 * struct rockchip_pwm_wave_config - wave generator config object
 * @duty_table: the wave table config of duty
 * @period_table: the wave table config of period
 * @enable: enable or disable wave generator
 * @duty_en: to update duty by duty table or not
 * @period_en: to update period by period table or not
 * @clk_rate: the dclk rate in wave generator mode
 * @rpt: the number of repeated effective periods
 * @width_mode: the width mode of wave table
 * @update_mode: the update mode of wave generator
 * @duty_max: the maximum address of duty table
 * @duty_min: the minimum address of duty table
 * @period_max: the maximum address of period table
 * @period_min: the minimum address of period table
 * @offset: the initial offset address of duty and period
 * @middle: the middle address of duty and period
 * @max_hold: the time to stop at maximum address
 * @min_hold: the time to stop at minimum address
 * @middle_hold: the time to stop at middle address
 */
struct rockchip_pwm_wave_config {
    struct rockchip_pwm_wave_table *duty_table;
    struct rockchip_pwm_wave_table *period_table;
    bool enable;
    bool duty_en;
    bool period_en;
    unsigned long clk_rate;
    u16 rpt;
    u32 width_mode;
    u32 update_mode;
    u32 duty_max;
    u32 duty_min;
    u32 period_max;
    u32 period_min;
    u32 offset;
    u32 middle;
    u32 max_hold;
    u32 min_hold;
    u32 middle_hold;
};
```

<!-- en PDF p.16 -->

PWM v4は、義務/期間の設定を保存するための波発生器モードの768 * 8bitスペースを持っています。 duty_en / period_enをオンにした後、新しいデータはduty_min +オフセット/ period_min +オフセットインデックスから取得されます。 duty_table / period_tableすべてのrptサイクル。 設定値(単位:ns)はduty_max/period_max.までです。その後、update_modeに従って次のサイクルを再入力します。もしそれがワンショットモードなら、それはoneshot_repeatサイクルの後に停止しますが、連続したモードは手動で停止するまで出力を続けます。ウェーブは、width_modeスイッチング(768 * 8bitおよび384 * 16bit)をサポートしています。 同じ作業クロックdclkでは、16bitモードはより大きなデューティ/ペリヨード設定をサポートします。インタールプトは、構成されたミドルインデックスと最大インデックスで生成されます。ユーザーは、必要に応じてdrivers/pwm/pwm-rockchip-irq-callbacks.h割込み処理機能に対応するロジックを追加できます。

<!-- en PDF p.16 -->

```text
static void rockchip_pwm_wave_middle_callback(struct pwm_device *pwm)
{
    /*
     * If you want to update the configuration of wave table, set
     * struct rockchip_pwm_wave_table and call rockchip_pwm_set_wave().
     *
     * struct rockchip_pwm_wave_config wave_config;
     * struct rockchip_pwm_wave_table duty_table;
     *
     * //fill the duty table
     * ......
     * wave_config.duty_table = &duty_table;
     * wave_config.enable = true;
     * rockchip_pwm_set_wave(pwm, &wave_config);
     *
     */
}

static void rockchip_pwm_wave_max_callback(struct pwm_device *pwm)
{
    /*
     * If you want to update the configuration of wave table, set
     * struct rockchip_pwm_wave_table and call rockchip_pwm_set_wave().
     *
     * struct rockchip_pwm_wave_config wave_config;
     * struct rockchip_pwm_wave_table duty_table;
     *
     * //fill the duty table
     * ......
     * wave_config.duty_table = &duty_table;
     * wave_config.enable = true;
     * rockchip_pwm_set_wave(pwm, &wave_config);
     *
     */
}
```

<!-- en PDF p.17 -->

#### 3.1.12 双発カウンター {#3112-biphasic-counter}

<!-- en PDF p.17 -->

二方向カウンターモードは、モード0-mode4をカウントする5つのモードをサポートしています(詳細はTRMのPWM章の説明を参照してください)。 上記カウンターと周波数メーターとして、モード0を使用することができます。

<!-- en PDF p.17 -->

```text
biphasic_config.enable = true;
biphasic_config.is_continuous = false;
biphasic_config.mode = biphasic_mode;
biphasic_config.delay_ms = timeout_ms;
rockchip_pwm_set_biphasic(pdev, &biphasic_config, &biphasic_res);
```

<!-- en PDF p.17 -->

biphasic_configのパラメータは、次のように記述します。

<!-- en PDF p.17 -->

```text
/**
 * struct rockchip_pwm_biphasic_config - biphasic counter config object
 * @enable: enable: enable or disable biphasic counter
 * @is_continuous: biphascic counter will not stop at the end of timer in continuous mode
 * @mode: the mode of biphasic counter
 * @delay_ms: time to wait, in milliseconds, before getting biphasic counter result
 */
struct rockchip_pwm_biphasic_config {
    bool enable;
    bool is_continuous;
    u8 mode;
    u32 delay_ms;
};
```

<!-- en PDF p.17 -->

非連続モードでは、timeout_ms の後にカウント結果 biphasic_res が返されます。 連続モードでは、カウントは手動シャットダウンまで続行し、カウント結果は int rockchip_pwm_get_biphasic_result (struct pwm_device *pwm、符号なし長い *biphasic_res) を通してリアルタイムで得ることができます。 双方向通信カウンターモード 説明:

<!-- en PDF p.17 -->

```text
/**
 * enum rockchip_pwm_biphasic_mode - mode of biphasic counter
 * @PWM_BIPHASIC_COUNTER_MODE0: single phase increase mode with A-phase
 * @PWM_BIPHASIC_COUNTER_MODE1: single phase increase/decrease mode with A-phase
 * @PWM_BIPHASIC_COUNTER_MODE2: dual phase with A/B-phase mode
 * @PWM_BIPHASIC_COUNTER_MODE3: dual phase with A/B-phase 2 times frequency mode
 * @PWM_BIPHASIC_COUNTER_MODE4: dual phase with A/B-phase 4 times frequency mode
 */
enum rockchip_pwm_biphasic_mode {
    PWM_BIPHASIC_COUNTER_MODE0,
    PWM_BIPHASIC_COUNTER_MODE1,
    PWM_BIPHASIC_COUNTER_MODE2,
    PWM_BIPHASIC_COUNTER_MODE3,
    PWM_BIPHASIC_COUNTER_MODE4,
    PWM_BIPHASIC_COUNTER_MODE0_FREQ,
};
```

<!-- en PDF p.17 -->

PWM_BIPHASIC_COUNTER_MODE0はカウンター機能と等しいであり、PWM_BIPHASIC_COUNTER_MODE0_FREQは周波数メーター機能と同等です。

<!-- en PDF p.17 -->

### 3.2 ユーザー空間 {#32-user-space}

<!-- en PDF p.17 -->

PWMフレームワークは、/sys/class/pwm/ ディレクトリーにあるユーザーレイヤーインターフェイスを提供します。詳細は、drivers/pwm/sysfs.cを参照してください。PWMドライバが正常にロードされた後、pwmchipXディレクトリは、pwmchip0、pwmchip1など、その下で生成されます。このXには、PWMのコントローラやチャンネルIDでは何も行いませんが、PWMデバイスのプローブシーケンスにのみ関連しています。

<!-- en PDF p.18 -->

```text
root@linaro-alip:/# cat /sys/class/pwm/pwmchip0/
device/    export     npwm       power/     subsystem/ uevent     unexport
```

<!-- en PDF p.18 -->

エクスポートノードにYを書くと、 pwmY 現在のディレクトリのディレクトリ。 Rockchipプラットフォーム上の各PWMデバイスは1つのチップしかないので、Y値が0になる。 逆に、Yをexportノードに書き込むと、削除されます。 pwmY ディレクトリ。 次のような操作可能なノードがあります。 pwmY ディレクトリ: enable: Write 1 は PWM を有効化し、 0 を書き込みます。 PWM を無効にします。 極性: 2 つのパラメーター オプションがあります。 通常または反転、PWM 極性設定に対応 PWM_POLARITY_NORMAL/PWM_POLARITY_INVERSED; duty_cycle : 通常のモードでは、一サイクル(単位:ns)で高レベルの持続時間を表します。 逆モードでは、それは1サイクル(単位:ns);期間の低レベルの長さを表します。 PWM波形の期間を表します。 oneshot_count: CONFIG_PWM_ROCKCHIP_ONESHOT ワンショットモードでPWMの波形の数を示す、オンにする必要があります。 oneshot_repeat: CONFIG_PWM_ROCKCHIP_ONESHOT 電源オンにし、PWM v4 でのみサポートされます。 ワンショットモードが繰り返される回数を示します。 出力波形の最終数は oneshot_repeat * oneshot_count; duty_offset: CONFIG_PWM_ROCKCHIP_ONESHOT PWM出力波形(単位:ns)のオフセット時間を示す、オンにする必要があります。キャプチャ:キャプチャモードを有効にして、入力波形の高低レベル(単位:ns)の期間を得ることができます。

<!-- en PDF p.18 -->

#### 3.2.1 コンチネンタル {#321-continous}

<!-- en PDF p.18 -->

```text
cd /sys/class/pwm/pwmchip0/
echo 0 > export
cd pwm0
echo 10000 > period
echo 5000 > duty_cycle
echo normal > polarity
echo 1 > enable
```

<!-- en PDF p.18 -->

#### 3.2.2 ワンショット {#322-oneshot}

<!-- en PDF p.18 -->

```text
cd /sys/class/pwm/pwmchip0/
echo 0 > export
cd pwm0
echo 10000 > period
echo 5000 > duty_cycle
echo 1000 > duty_offset
echo normal > polarity
echo 100 > oneshot_count
echo 10 > oneshot_repeat
echo 1 > enable
```

<!-- en PDF p.18 -->

#### 3.2.3 キャプチャ {#323-capture}

<!-- en PDF p.18 -->

```text
cd /sys/class/pwm/pwmchip0/
echo 0 > export
cd pwm0
cat capture
```

<!-- en PDF p.19 -->

## 4. . よくある質問 {#4-faq}

<!-- en PDF p.19 -->

### 4.1 Uボットとカーネル間のPWMの接続 {#41-connection-of-pwm-between-u-boot-and-kernel}

<!-- en PDF p.19 -->

U-Boot は PWM 電圧規制の機能を持っている場合、PWM はまだカーネルステージで動作しています。PWM クロックのゲートカウントは、PWM の現在のハードウェアの状態に応じて、現在の PWM 状態と一致する必要があります。そうしないと、クロックドライバは、未使用の PWM クロックがオフにすると、PWM が動作に失敗したことを確認することができます。 上記のパッチは、PWMドライバ:drivers/pwm/pwm-rockchip.c、次の投稿ポイントに更新されたことを確認するために変更されました。

<!-- en PDF p.19 -->

1. カーネル4.4: コミット e6f2796ef5b660a70102c02d6c15f65ff8701d76

<!-- en PDF p.19 -->

2. カーネル-3.10:コミット5a3d9257d5e379391eb02457ccd70f28a8fb188b UボットとカーネルPWMで使用されるクロックソースの周波数は異なり、また、PWMデューティサイクルが変更される可能性がある、および不十分なPWM電圧規制によって引き起こされる同様のクラッシュが起こる。 カーネルのクロックソースまたはクロックソースに一貫性があります。 U-Boot PWMのPWMのソースコードクロックとソースクロック周波数がカーネルと一致していることを確認してください。 U-Bootとカーネルが構成する極性およびサイクルの整合性は、PWMデューティサイクルの変更やPWM電圧制御不足などのデッドマシンの問題をLmakeできるミドルステート切り替えにもつながります。そのため、U-ブートをカーネルの極性とサイクルで一貫して保ちます。

<!-- en PDF p.19 -->

### 4.2 PWMのピン ポンプ状態はPWMの調整装置として {#42-pwm-pin-pull-state-as-pwm-regulator}

<!-- en PDF p.19 -->

デバイスが再起動すると、GRFのレジスタはリセット(秒グローバルリセット)しないかもしれませんが、PWM コントローラーのリセットは、PWM ピンを入力状態にさせるものです。これにより、PWM ピンプル状態をリセットすることで再起動後の PWM 調整装置のデフォルト電圧が変更されます。したがって、PWM ピンは、デフォルト状態(プルアップまたはプルダウン)と同じ構成されなければなりません。これは、PWM ピンのプル状態を無視するときに、この設定は、この設定は、PWM が無効にのみ有効であるように設定することはできません。 例えば、RK3399の掘削機板PWM2は電圧調整機能として使用され、PWM2ピンは回路図で見つけられます:GPIO1_C3/PWM2_d、「d」はデフォルトのプルダウンを意味します。 "u"がデフォルトプルアップのために意味する場合。

<!-- en PDF p.19 -->

![オリジナルPDFファイル — p.19](/docs/rockchip-linux-pwm/assets/en-p019-figure-01.webp)

脚状回路ピンとネットラベル(空白は数字のネットラベルを意味しません):

| ピン/機能 | ボールボール | ネットショップ |
| --- | --- | --- |
| GPIO1_C0/SPI3_TXD/I2C0_SCL_u | N30 | I2C_SCL_PMIC |
| GPIO1_C1/SPI3_CLK_d | M27 | CPU_B_SLEEP |
| GPIO1_C2/SPI3_CSn0_u | N31 | Motor_PWR |
| GPIO1_C3/PWM2_d | M28 | LOG_DVS_PWM |
| GPIO1_C4/I2C8_SDA_u | M29 | TOUCH_INT_L |
| GPIO1_C5/I2C8_SCL_u | M30 | PMIC_INT_L |
| GPIO1_C6/TCPD_VBUS_SOURCE0_d | L25 | GSENSOR_INT_L |
| GPIO1_C7/TCPD_VBUS_SOURCE1_d | M31 | DC_DET_H |
| GPIO1_D0/TCPD_VBUS_SOURCE2_d | L26 | GYR_INT_L |
| DFT_JTAG_TMS_u | AA24 |  |
| DFT_JTAG_TRSTn_d | AB24 |  |
| PMUIO2_VDDPST | N23 | VCC_1V5 |
| PMUIO2_VDD | P23 | VCC_3V0 |

※オリジナルPDFファイル — p.19*

<!-- en PDF p.19 -->

dtsi で PWM プルダウン ピンカルを定義します。

<!-- en PDF p.20 -->

```text
pwm2_pin_pull_down: pwm2-pin-pull-down {
    rockchip,pins =
        <1 19 RK_FUNC_1 &pcfg_pull_down>;
};
```

<!-- en PDF p.20 -->

dts でピンクリップの設定を上書き:

<!-- en PDF p.20 -->

```text
&pwm2 {
    status = "okay";
    pinctrl-names = "active";
    pinctrl-0 = <&pwm2_pin_pull_down>;
};
```

<!-- en PDF p.20 -->

### 4.3 OscilloscopeはPWMの波形を検出できません {#43-oscilloscope-cannot-detect-pwm-waveform}

<!-- en PDF p.20 -->

oscilloscopeが波形を取得できない場合は、次の方法を確認してください。 まず、PWM カウンターレジスタのレジスタの値を変更するかを確認します。 変更がある場合、それは PWM が動作していることを示します。 ( IO コマンドを使用して PWM レジスタを読み込みますと、RK3328 とチップの pclk の gating をオフにする必要があります。 これらは、製品ドキュメントの表でそれらを見つけることができるので、これらのチップは PWM が動作しない場合、この PWM は、このチェックボックスに分割された値が異なります。

<!-- en PDF p.20 -->

1. クロックエラー

<!-- en PDF p.20 -->

2. PWM自体の登録構成問題、PWMが有効になっていない、またはデューティカウントの値は、期間などよりも大きい。

<!-- en PDF p.20 -->

3. RK3368はGRFのレジスタGRF_SOC_CON15のビット12を1に追加で設定する必要があります。 PWMカウンターレジスタの読み出し値が変更されている場合は、PWMが動作していることを意味しますが、信号はまだ測定できません。 ピンタルの問題は、次のことが必要です。

<!-- en PDF p.20 -->

1. エラーを無視します。

<!-- en PDF p.20 -->

2. io-domain の設定が間違っています。

<!-- en PDF p.20 -->

3. ハードウェアによる干渉

編集ノート: Y は、機能テーブルでサポートされていない N を意味します。 ソースは PWM_POLARITY_INVERTED と PWM_POLARITY_INVERSED の両方を使用しており、IR ドライバーパスを driver/input/remotectl/rockchip_pwm_remotectl.c として書きます。 これらのソース識別子が保持されます。 使用前に実際の BSP ヘッダとディレクトリを確認してください。 チップ/カーネルのサポートは、ボード ピンの露出を確立したり、適応を完了しません。

{% endraw %}
