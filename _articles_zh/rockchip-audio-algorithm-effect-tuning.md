---
title: ArmSoM 音频效果调试指南：增益标定、回采与 Rockit VQE
description: 从最大不失真输出到扫频录放、ADC ALC、AEC 回采与 VQE 调试数据，完整整理 Rockchip 音频效果调试流程，保留 6 幅技术图、命令和 AI 降噪 JSON。
excerpt: 从最大不失真输出到扫频录放、ADC ALC、AEC 回采与 VQE 调试数据，完整整理 Rockchip 音频效果调试流程，保留 6 幅技术图、命令和 AI 降噪 JSON。
translation_key: rockchip-audio-algorithm-effect-tuning
slug: rockchip-audio-algorithm-effect-tuning
lang: zh
author: ArmSoM Editorial · Rockchip source documentation
category: media
products: []
reference_products:
- P2pro
tags:
- ArmSoM
- Rockchip
- Audio
- VQE
- AEC
- Rockit
- RV1106
- RV1103
date: '2026-11-23'
last_modified_at: '2026-11-23'
image: /assets/audio-effect-tuning/figure-01.webp
---

音频调试应先修好声学结构与采集、播放链路，再调整算法。输入已经削顶、回采不匹配或扬声器失真时，反复修改降噪参数很难得到稳定结果。本指南从产品需求出发，依次完成最大不失真输出、扫频录放、ADC 增益标定、VQE 配置与调试数据分析。

技术内容依据用户提供的《Rockchip 音频算法效果调试指南》V1.0.0（2024-08-12），保留全部 6 幅技术图、命令、配置字段及参数示例。具体命令以原文 **RV1106/RV1103 + Rockit** 场景为基准；方法可供其他 ArmSoM 音频项目参考，但不能把这些控件名、路径和增益映射直接当作 P2 Pro 等板卡的默认配置。文中示波器与录音结果来自原文，未在 ArmSoM 硬件上重新实测。

## 1. 先明确产品规格与调试目标

先确认产品是 IPC、会议拾音系统还是其他语音设备，需要几个麦克风、几个扬声器，是否双向通话。原文以 IPC 通常不超过两个麦克风、会议系统使用更多麦克风举例；这些是场景说明，不是数量限制。采用四麦时，还需明确线性阵列或环形阵列。

| 检查项 | 原文信息与项目记录 |
| --- | --- |
| 拾音与播放 | 确认拾音范围，例如 3–10 m，以及目标播放响度。距离是需求示例，不是板卡能力承诺。 |
| 麦克风 | 确认模拟麦或数字麦。原文以驻极体模拟麦和远场拾音为例，实际选型还需比较器件与整机测试。 |
| 器件指标 | 原文建议麦克风 SNR 通常不低于 65 dB，模拟麦在超过 5 m 的远场场景灵敏度不低于 −32 dBV。核对器件手册的参考条件，不等同于阵列测试的整机 SNR。 |
| 扬声器 | 记录功率和负载，例如 2 W @ 8 Ω。 |
| 结构与回采 | 记录 MIC 孔径、MIC/SPK 位置、间距和分布，确认硬件回采或软件回采。原文说明软件回采应用较多。 |
| 采样率 | 原文常用 8 kHz 或 16 kHz。所述 AI 降噪、哭声检测场景要求 16 kHz 及以上。 |

模拟麦更适合远场是原文的选型经验，不能据此认定所有模拟麦都优于数字麦。灵敏度、器件噪声、前级增益和结构需要一起评估。

## 2. 理解 AEC：近端、远端与回采参考

[![图 1：回声消除工作流](/assets/audio-effect-tuning/figure-01.webp)](/assets/audio-effect-tuning/figure-01.webp)

*图 1：回声消除工作流*

以待测设备为参照，用户对本机 MIC 说话是**近端输入**，其语音通过网络送到远端播放。远端用户说话后，声音通过网络到本机扬声器播放；同一播放数据还需通过软件或硬件回采，放入另一个录音通道，作为 AEC 的参考信号。不要把近端语音当成应消除的回声。

| 场景 | 设备状态与检查方法 |
| --- | --- |
| 远端单讲 | 近端不说话，设备播放远端人声，MIC 收到回声和噪声。测试人员在独立空间向远端手机或对讲机自然说话，从远端听是否回传自己的声音。通路正常后优先检查此项。 |
| 近端单讲 | 远端不说话，本机扬声器无声，MIC 主要采集近端人声和环境声，检查语音保留与降噪。 |
| 双讲 | 近远端同时说话。原文指出自适应滤波器可能发散、回声消除力度下降，需要与两个单讲场景一并验证。 |

## 3. 标定最大不失真播放输出

### 3.1 使用 0 dBFS、1 kHz 正弦波测量

先确定扬声器额定功率和阻抗，关闭 AO VQE，播放原始测试音源，并用示波器测 PA 输出或扬声器两端电压。Class-D 输出含几百 kHz 载波，不能直接把高频开关波形的峰值当成音频幅度。原文在两路测量支路各用 **500 Ω + 10 nF** 的一阶 RC 低通，截止频率约 **32 kHz**，用于降低载波影响，接近 20 kHz 可听频段上限。

[![图 2：扬声器差分测量与 RC 滤波支路](/assets/audio-effect-tuning/figure-02.jpg)](/assets/audio-effect-tuning/figure-02.jpg)

*图 2：扬声器差分测量与 RC 滤波支路*

RC 元件位于测量支路，不是把 500 Ω 串入扬声器负载。对桥接输出，P/N 都可能是驱动端；接线前确认示波器接地和差分测量方式，不能把接地夹接到驱动端造成短路。先从低输出开始，逐步升到目标值。

```sh
rk_mpi_ao_test -i /data/sine1000_16khz_2ch.wav --sound_card_name=hw:0,0 \
  --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2
```

安装了 ALSA 工具时，原文也提供以下替代命令。任选一条播放路径，不要同时启动多个播放器：

```sh
aplay -Dhw:0,0 /data/sine1000_16khz_2ch.wav -r 16000 -c 2 -f S16_LE
```

原文 tinyplay 命令保留如下供版本核对：

```text
tinyplay /data/sine1000_16khz_2ch.wav -r 16000 -c 2 -b 2 -D 0
```

当前 [TinyALSA 源码](https://github.com/tinyalsa/tinyalsa/blob/master/utils/tinyplay.c)将 `-b` 定义为位深，不能把 `-b 2` 当作通用的 16-bit 设置；WAV 格式从文件头读取。核对板端帮助，确认声卡后可按该实现使用：

```sh
tinyplay /data/sine1000_16khz_2ch.wav -D 0 -d 0
```

### 3.2 从差分电压计算功率

[![图 3：RC 滤波后的最大不失真正弦波](/assets/audio-effect-tuning/figure-03.webp)](/assets/audio-effect-tuning/figure-03.webp)

*图 3：RC 滤波后的最大不失真正弦波*

黄色、绿色分别为扬声器 P/N 端测量波形，粉色为示波器相减后的差分电压。原文用约 **9.8 V 峰峰值**、**8 Ω** 负载验证 **1.5 W** 的设计要求。对正弦波：

```text
Vrms = Vpp / (2 × sqrt(2))
P = Vrms² / R = Vpp² / (8 × R)
P = 9.8² / (8 × 8) ≈ 1.50 W
```

峰峰值不能直接代入 `V²/R`。这个计算只解释图中的正弦波与负载条件，不是所有节目音频的平均功率，也不代表已完成温升或长期可靠性验证。

## 4. 扫频录放与 Codec 增益标定

### 4.1 配置 RV1106/RV1103 数字回采

以下示例使能 SoC 内部数字回采。先确认固件存在对应控件，再使用其中一种工具；其他平台不要直接套用 `Mode2`。详细通路见 `Rockchip_Developer_Guide_Linux_RV1106_ACodec_CN.pdf`。

```sh
rk_mpi_amix_test --control "I2STDM Digital Loopback Mode" --value "Mode2"
```

```sh
tinymix set "I2STDM Digital Loopback Mode" "Mode2"
```

`tinymix` 的命令形式也需与板端版本对应。之后关闭算法处理，通过扫频调整 ADC/DAC 硬件增益，目标是取得尽可能大的不失真录音幅度，而不是把数字波形一律推到满刻度。

### 4.2 保存算法处理前的原始录音

原文说明 Rockit 示例默认 `/tmp/cap_out.pcm` 有 **1 MB** 限制。需要更长录音时，在启动采集的同一进程环境中设置导出路径，再启动不启用 VQE 的采集。确认 `/tmp` 有足够空间，并在取得目标片段后停止测试。

```sh
export rt_debug_cap_file=/tmp/dbg_capin.pcm
rk_mpi_ai_test --sound_card_name=hw:0,0 --device_rate 16000 --device_ch 2 \
  --out_rate 16000 --out_ch 2 --output /tmp
```

另一个终端播放 0 dBFS 扫频文件，AO VQE 同样保持关闭：

```sh
rk_mpi_ao_test -i /data/sweep_16k_20_8000_16b_2ch.wav --sound_card_name=hw:0,0 \
  --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2
```

[![图 4：自录自播扫频的时域与频域](/assets/audio-effect-tuning/figure-04.png)](/assets/audio-effect-tuning/figure-04.png)

*图 4：自录自播扫频的时域与频域*

原例录音为 **2ch**：左声道是 MIC 采集，右声道是数字回采；在这个数字回采设置中，回采 PCM 与实际发送的播放 PCM 内容一致。此顺序属于原例，其他镜像要重新核对通道映射。

[![图 5：扫频录音中的截幅异常](/assets/audio-effect-tuning/figure-05.webp)](/assets/audio-effect-tuning/figure-05.webp)

*图 5：扫频录音中的截幅异常*

[![图 6：放大后的截幅波形](/assets/audio-effect-tuning/figure-06.webp)](/assets/audio-effect-tuning/figure-06.webp)

*图 6：放大后的截幅波形*

削顶会丢失波形信息，后级算法无法恢复原始输入。出现这种情况时，先确认播放没有失真，再按原文减小 Codec 前端模拟增益并复测。

### 4.3 ADC ALC 增益：读取、调整、复测

```sh
rk_mpi_amix_test --control "ADC ALC Left Volume"
```

原文输出示例：

```text
cmd parse result:
sound control id     : 0
control name         : ADC ALC Left Volume
control value        : (null)
list controls        : 0
list contents        : 0
Get current control value: 22
List the control values:
22 (range 0->31)
```

在原文 RV1106 ACodec 映射中，数值 **22 → +24 dB**，每步 **1.5 dB**；降低到 **14 → +12 dB**，相对降低 **12 dB** 后示例扫频不再削顶。这里的 14 是一次标定结果，不是所有硬件的推荐常量。

```sh
rk_mpi_amix_test --control "ADC ALC Left Volume" --value "14"
```

```text
cmd parse result:
sound control id     : 0
control name         : ADC ALC Left Volume
control value        : 14
list controls        : 0
list contents        : 0
```

## 5. 核对 VQE 库、JSON 和 AI 降噪模型

先获得不失真的输入，再集成算法。原文 SDK 的默认文件位置如下；文件存在不等于版本、ABI 和配置就一定匹配。

```text
/oem/usr/lib/librkaudio_vqe.so
/oem/usr/lib/librkaudio_common.so
/oem/usr/share/vqefiles/config_aivqe.json
```

需要 AI 降噪时，实际模型文件必须与 `config_aivqe.json` 的 `ainr.model_path` 一致。以下完整保留原文 `ainr` 对象的字段和值，用外层大括号组成可解析 JSON 示例；不是要求用这一对象覆盖整份配置。

```json
{
  "ainr": {
    "status": "enable",
    "mode": 1,
    "datrs_optm": 2,
    "pregain": "float:8.00",
    "mini_gain": "float:0.006",
    "alpha1": "float:0.6",
    "alpha2": "float:0.8",
    "preserve1": "float:1.05",
    "preserve2": "float:5.0",
    "preserve3": "float:0.6",
    "preserve4": "float:0.95",
    "sfs_enable": 1,
    "Sup_Freq1": 6000,
    "Sup_Freq2": -3588,
    "Sup_Energy1": "float:100000.0",
    "Sup_Energy2": "float:100000.0",
    "eq_enable": 1,
    "speech_eq": 1,
    "eq_frqs_hz": "0 800 1500 4000 4100 4200 8000 -1 -1 -1 -1",
    "eq_gains": "1.0 1.0 1.0 1.0 0.36 0.1786 0.1786 0 0 0 0",
    "model_path": "/oem/usr/share/vqefiles/rkaudio_model_ainr.rknn"
  }
}
```

`Sup_Freq2: -3588`、`float:` 字符串以及 EQ 数组均按原文保留，不凭字段名推测范围或擅自改值。实际模型应位于：

```text
/oem/usr/share/vqefiles/rkaudio_model_ainr.rknn
```

## 6. 导出算法前后数据与运行参数

在启动应用前设置环境变量。按实际 Rockit／算法库版本选择相应项；旧版路径变量与新版自动命名方式不必同时启用。以下命令把原文行尾的 `//` 说明移入正文，避免被 shell 当成额外参数。

### 6.1 旧版 Rockit 的导出路径

```sh
export rt_debug_cap_file=/tmp/dbg_capin.pcm
export rt_debug_skv_out_file=/tmp/dbg_skvout.pcm
export rt_debug_skv_ao_out_file=/tmp/dbg_ao_skvout.pcm
export rt_debug_playback_file=/tmp/dbg_playback_out.pcm
```

| 变量 | 导出内容 |
| --- | --- |
| `rt_debug_cap_file` | 算法处理前录音。 |
| `rt_debug_skv_out_file` | AI VQE 处理后录音。 |
| `rt_debug_skv_ao_out_file` | AO VQE 处理后数据。 |
| `rt_debug_playback_file` | 所有 AO 算法后的数据，在原文数字回采设置中应与回采一致。 |

### 6.2 参数打印与新版数据导出

```sh
export rt_dump_skv_param=true
export RKAUDIO_SKV_DUMP_CONF=true
export rt_dump_skv_inout=true
export rt_dump_skv_ao_inout=true
```

原文将 `rt_dump_skv_param` 列为 Rockit 通用的 AI VQE 运行参数打印项；`RKAUDIO_SKV_DUMP_CONF` 用于新版算法库。新版 Rockit 的 `rt_dump_skv_inout` 和 `rt_dump_skv_ao_inout` 分别导出 AI 与 AO 算法前后数据，默认在 `/tmp`，示例文件如下：

```text
/tmp/dbg-skv-in-2ch-16000.pcm
/tmp/dbg-skv-out-1ch-16000.pcm
/tmp/dbg-skv-ao-in-2ch-16000.pcm
/tmp/dbg-skv-ao-out-1ch-16000.pcm
```

## 7. 开启 AI VQE，并检查 AO 播放路径

此处 **AI 是 Audio Input，AO 是 Audio Output**；不要把所有“AI VQE”都理解为神经网络降噪。原例输入两通道、输出一通道，所以使用 `--out_ch 1`：

```sh
rk_mpi_ai_test --sound_card_name=hw:0,0 --device_rate 16000 --device_ch 2 \
  --out_rate 16000 --out_ch 1 --output /tmp --vqe_enable 1 \
  --vqe_cfg /oem/usr/share/vqefiles/config_aivqe.json
```

同时在播放端使用已准备好的远端人声音频。以下两个命令二选一：第一条不启用 AO VQE，第二条启用对应播放配置。

```sh
rk_mpi_ao_test -i /userdata/remote_voice.wav --sound_card_name=hw:0,0 \
  --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2
```

```sh
rk_mpi_ao_test -i /userdata/remote_voice.wav --sound_card_name=hw:0,0 \
  --device_ch=2 --device_rate=16000 --input_rate=16000 --input_ch=2 \
  --vqe_cfg /oem/usr/share/vqefiles/config_aovqe.json --vqe_enable=1
```

把参数打印和 AI/AO 处理前后的 PCM 一并保存，在电脑上用 Audacity 按正确采样率、通道数、采样格式导入。PCM 没有 WAV 文件头，导入参数错误会造成速度、音调或通道判断错误。给异常片段标注时间点，再对比回采、原始 MIC 与算法输出，定位远端残留回声、近端语音损伤和双讲压制。

## 8. 在 ArmSoM 项目中形成可复测的调试记录

P2 Pro 等语音开发项目可以沿用“结构与硬件 → 原始录放 → 回采 → 算法”的顺序。先按产品文档核对音频接口与 BSP，再决定使用哪个采集框架；本文 RV1106/RV1103 的 `ADC ALC` 和 Rockit 默认路径不能替代实际板级配置。测试素材、模型和算法库没有嵌入这份 PDF，需从匹配的 SDK 获取。

建议每轮只改一组参数，记录硬件和镜像版本、扬声器与麦克风、录放增益、JSON、模型版本、环境变量、原始文件和异常时间点。复测必须覆盖近端单讲、远端单讲、双讲；不能只用一次“没有听到回声”作为整机验收。完整的声学验收项目可继续阅读下方麦克风阵列测试指南。

- [麦克风阵列测试与验收指南](/zh/articles/rockchip-microphone-array-test/)
- [Rockchip RV ACodec 开发指南](/zh/articles/024-rockchip-rv-acodec/)
- [VQE 模块、接口与参数](/zh/articles/178-rockchip-audio-vqe/)
- [Rockit 运行时与多媒体接口](/zh/articles/194-rockchip-rockit-runtime/)
- [P2 Pro 语音与网络音频应用](/zh/articles/p2pro-voice-audio-applications/)
- [P2 Pro — ArmSoM](https://www.armsom.org/product-page/p2pro)
- [P2 Pro — Docs](https://docs.armsom.org/armsom-p2pro)
