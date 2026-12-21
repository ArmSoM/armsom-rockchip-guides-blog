---
title: ArmSoM NPU 开发入门：RK3588、RK3576 与 RK3572 的 RKNN2/RKNN3 路线
description: 面向 ArmSoM Sige7、CM5 和 Zero5 项目，详解 RKNN2/RKNN3 选型、YOLO 部署、Android JNI、零拷贝与 RK3572 本地 LLM 接入。
evidence_label: 平台参考
excerpt: 面向 ArmSoM Sige7、CM5 和 Zero5 项目，详解 RKNN2/RKNN3 选型、YOLO 部署、Android JNI、零拷贝与 RK3572 本地 LLM 接入。
translation_key: rockchip-npu-rknn2-rknn3-getting-started
slug: rockchip-npu-rknn2-rknn3-getting-started
lang: zh
date: '2026-11-17'
author: ArmSoM
category: ai
products: []
reference_products:
- Sige7
- AIM7
- LM7
- CM5
- Sige5
tags:
- RKNN2
- RKNN3
- RK3588
- RK3576
- RK3572
- NPU
- Android
- ArmSoM
- Zero5
content_type: platform-reference
image: /assets/npu-rknn2-rknn3/route-en.webp
social_image: /assets/npu-rknn2-rknn3/route-en.webp
social_image_alt: RK3588、RK3576 选择 RKNN2；RK3572 选择 RKNN3
last_modified_at: '2026-11-26'
---



**在 ArmSoM 板卡上部署 AI 模型，先看实际执行推理的芯片：RK3588/RK3588S、RK3576 使用 RKNN-Toolkit2；RK3572 使用 RKNN3-Toolkit。** RK3588 主机连接 RK1820/RK1828 协处理器时，外接加速器才走 RKNN3，主机内置 NPU 仍走 RKNN2。

面向紧凑型边缘 AI 设备，ArmSoM 正在推进基于 RK3572 的 **Zero5**，采用树莓派 Zero 版型的产品方向。本文的 RKNN3 路线也可作为 Zero5 项目的模型与应用预研入口。

本文按“选路线 → 检查板端 → 安装独立环境 → 运行参考模型 → 接入应用”的顺序，整理两套工具链的关键差异、可复制命令和排障方法。版本基线为 RKNN-Toolkit2 2.5.0 与 RKNN3-Toolkit 1.2.0，主机命令以 Ubuntu x86_64、Python 3.10 为例。

> 适用范围：面向 Sige7、AIM7、LM7 等 RK3588 平台，以及 CM5、Sige5 等 RK3576 平台的开发者；RK3572 部分是官方 SDK 平台参考。板卡镜像、内核驱动和 Runtime 必须另行匹配。本篇完成文档与示例代码核对，未进行 ArmSoM 硬件推理测试，也不把参考文章中的第三方测试结果当作 ArmSoM 实测。

![按实际执行推理的芯片选择 RKNN2 或 RKNN3](/assets/npu-rknn2-rknn3/route-en.svg)

## 1. 先选软件栈，再选安装包

| 项目 | RKNN2 路线 | RKNN3 路线 |
| --- | --- | --- |
| 本文重点平台 | RK3588/RK3588S、RK3576；官方另列 RK3566/3568、RK3562、部分 RV 系列、RK2118 | RK3572；RK1820/RK1828 为协处理器模式 |
| PC 转换工具 | RKNN-Toolkit2 | RKNN3-Toolkit |
| 运行库 | `librknnrt.so` | `librknn3_api.so`；RK3572 本地路径还涉及 `librknn3_api_native.so` |
| 联板调试 | `rknn_server` | RK3572 使用 `rknn3-server`；RK182X 通信使用 `rknn3_transfer_proxy` |
| 板端 Python | RKNN-Toolkit-Lite2 | RKNN3-Toolkit Lite |
| 本文示例模型文件 | `.rknn` | `.rknn` 与配套 `.weight` |
| 大语言模型方向 | 单独的 RKNN-LLM SDK | RKNN3 的 LLM 流程及 `rkllm3-server`，仍需核对模型和平台支持 |

两套 Toolkit 的 Python 示例都可能写 `from rknn.api import RKNN`。**相同导入语句、相同文件后缀，不代表相同模型格式或相同运行库。** 换到另一工具链或目标芯片，应从原始模型重新转换，不能靠重命名 `.rknn` 文件完成迁移。支持列表和版本对应关系以官方发布为准。[RKNN2 官方仓库](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf) · [RKNN3 官方仓库](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191)

| ArmSoM 选型入口 | 内置 NPU 路线 | 项目落地时继续确认 |
| --- | --- | --- |
| [Sige7](https://www.armsom.org/sige7)、[AIM7](https://www.armsom.org/aim7)、[LM7](https://www.armsom.org/lm7) | RK3588 → RKNN2 | 整机或载板、供电散热、系统镜像及驱动 |
| [CM5](https://www.armsom.org/cm5)、[Sige5](https://www.armsom.org/sige5) | RK3576 → RKNN2 | 模块/载板版本、摄像头输入、SDK 和部署接口 |
| [ArmSoM Zero5 产品规划](/zh/articles/rockchip-rk3572-armsom-zero-preview/) | RK3572 → RKNN3 | 紧凑型边缘 AI 项目预研；板卡配置与系统支持以后续正式资料为准 |

产品参数见 [Sige7 文档](https://docs.armsom.org/armsom-sige7)和 [CM5 文档](https://docs.armsom.org/armsom-cm5)。看到 RK3588 固件中存在 `librknn3_api.so` 时，先查它是否服务于外接 RK182X；不能据此把 RK3588 内置 NPU 判为 RKNN3。

## 2. 分清转换、联板验证和独立部署

![模型转换、联板验证、板端部署的三个阶段](/assets/npu-rknn2-rknn3/workflow-en.svg)

| 阶段 | 在哪里执行 | 需要得到什么 |
| --- | --- | --- |
| 模型转换 | PC 的对应 Toolkit 环境 | 目标平台、输入格式、预处理、量化数据和导出模型 |
| 联板验证 | PC + 开发板 | 在真实目标上验证输出；按该模式准备通信服务 |
| 独立部署 | 板端 Runtime/C++ 或 Lite Python | 应用自行加载模型、管理输入输出和资源 |

`rknn_server` 是 RKNN2 的联板调试代理，不等于最终业务应用。独立 C/C++ 程序直接使用 Runtime，不应因为没有常驻 PC 调试服务就认定部署失败。RKNN3 同样要先分清联板和本地执行模式。

先固定一张输入图片，确认模型结果，再接入摄像头、视频解码、网络请求和多线程。这样可以把模型问题与取流、颜色格式、缩放、内存复制等问题分开定位。

## 3. 安装前，先检查 Android 板端

以下为开发主机上的只读检查。Linux 板端可通过 SSH 检查对应的 `/usr/lib`、`/usr/bin` 路径；Android 的 `/vendor` 路径不能直接照搬到所有 Linux 镜像。

```bash
adb devices
adb shell getprop ro.board.platform
adb shell uname -m
adb shell 'ls -l /vendor/lib64/librknn* /vendor/bin/rknn* /dev/rknpu* /dev/dri/renderD*'
adb shell 'cat /sys/kernel/debug/rknpu/version'
```

`debugfs` 未挂载、权限不足或 BSP 路径不同都可能使最后一条命令失败。设备节点也不一定固定为 `/dev/rknpu` 或某个 `renderD` 编号。应结合驱动日志、固件说明和实际节点判断，不把“找不到某个路径”直接等同于“没有 NPU”。

记录板卡与载板版本、镜像来源、内核、NPU 驱动、Runtime 和 Toolkit 版本。优先使用同一 SDK 发布配套的组件；需要跨版本组合时查兼容说明，而不是把“版本号完全相等”当作所有版本的永久规则。

## 4. RK3588 / RK3576：RKNN2 参考流程

### 4.1 获取源码并建立独立环境

将官方 [Toolkit2](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf) 与 [Model Zoo](https://github.com/airockchip/rknn_model_zoo/tree/837db8e992815ff8647eadb709f07067f4bc3a71) 仓库或配套 SDK 放到 `~/Projects/rknn-toolkit2`、`~/Projects/rknn_model_zoo`，保留完整目录。已有 SDK 不必重复下载；先确认版本与本节基线一致。Python 3.10 和 venv 支持需已安装。

```bash
python3.10 -m venv ~/venvs/armsom-rknn2
source ~/venvs/armsom-rknn2/bin/activate
cd ~/Projects/rknn-toolkit2/rknn-toolkit2
python -m pip install -r packages/x86_64/requirements_cp310.txt
python -m pip install packages/x86_64/rknn_toolkit2-2.5.0-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
python -m pip check
python -c "from rknn.api import RKNN; import importlib.metadata as m; print(m.version('rknn-toolkit2'))"
```

先安装该版本的依赖清单，再安装匹配 CPU 架构和 Python ABI 的 wheel。`cp310` 不是 Python 3.8 包；本文的 x86_64 wheel 也不是板端 aarch64 包。这里使用 venv，Conda 也可用于隔离环境。

### 4.2 仅在联板调试需要时启动 rknn_server

如果固件已有配套服务，先检查其运行状态，避免重复启动。若服务缺失，且开发固件允许 shell 运行 NPU 程序，可将 SDK 内的 Android arm64 服务放到临时目录，并在单独终端前台运行以保留错误输出：

```bash
cd ~/Projects/rknn-toolkit2
adb push rknpu2/runtime/Android/rknn_server/arm64/rknn_server /data/local/tmp/rknn_server
adb shell 'chmod +x /data/local/tmp/rknn_server'
adb shell /data/local/tmp/rknn_server
```

保持该终端运行，在另一个终端执行 PC 推理。临时目录不会自动解决缺失的动态库、设备权限或 SELinux 策略；遇到错误应先修正对应层。正式固件应由 BSP 构建流程集成组件和启动配置，不把修改只读 `/vendor` 分区或关闭安全策略作为通用安装步骤。

### 4.3 使用 YOLOv5 做第一次目标验证

下面沿用官方 Model Zoo 的 `yolov5s_relu.onnx`。转换前确认 `datasets/COCO/coco_subset_20.txt` 及其引用图片齐全；示例量化集用于起步，正式模型需要代表实际场景的数据。[示例与参数](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov5/README.md)

```bash
source ~/venvs/armsom-rknn2/bin/activate
cd ~/Projects/rknn_model_zoo/examples/yolov5/model
bash download_model.sh
cd ../python
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588 --img_save
```

`i8` 表示启用量化。`--img_save` 适合无桌面环境，避免 `--img_show` 依赖显示服务。切换 CM5/Sige5 的 RK3576 时，**转换目标和推理目标都要改**，建议另存模型以免混淆：

```bash
python convert.py ../model/yolov5s_relu.onnx rk3576 i8 ../model/yolov5s_relu_rk3576.rknn
python yolov5.py --model_path ../model/yolov5s_relu_rk3576.rknn --target rk3576 --img_save
```

成功判断应包含进程无错误退出、检测类别与输入图片一致、输出图可检查，以及日志中的目标/版本符合预期。本文没有给出 ArmSoM 实测帧率或延迟。后续可接入 [C/C++ 部署指南](/zh/articles/rknn-v250-sdk-guide-c-deployment/)与 [Lite2 板端部署](/zh/articles/rknn-v250-sdk-guide-lite-deployment/)。

### 4.4 脱离 PC，运行板端 C++ 程序

联板推理通过后，把同一模型放进 Android arm64 demo，确认应用能直接调用 Runtime。先安装该 SDK 支持的 Android NDK 和 CMake，并设置 `ANDROID_NDK_PATH`。以下命令在开发主机执行，板端需要匹配的驱动、运行库和执行权限：

```bash
cd ~/Projects/rknn_model_zoo
: "${ANDROID_NDK_PATH:?Set ANDROID_NDK_PATH to your Android NDK directory}"
./build-android.sh -t rk3588 -a arm64-v8a -d yolov5
adb push install/rk3588_android_arm64-v8a/rknn_yolov5_demo /data/local/tmp/
adb shell 'cd /data/local/tmp/rknn_yolov5_demo && LD_LIBRARY_PATH=./lib ./rknn_yolov5_demo model/yolov5s_relu.rknn model/bus.jpg'
adb pull /data/local/tmp/rknn_yolov5_demo/out.png .
```

检查取回的 `out.png`，与上一节的类别、框位置和预处理配置对照。CM5/Sige5 应将构建目标、安装目录和模型同步换成 RK3576，不能只改命令中的芯片名而沿用 RK3588 模型。完成这一步后，再把 demo 的模型初始化、推理和后处理接入业务线程。

## 5. RK3572：RKNN3 的独立环境和参考模型

### 5.1 使用另一个 Python 环境

将官方 [RKNN3 Toolkit](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191) 和 [RKNN3 Model Zoo](https://github.com/airockchip/rknn3-model-zoo/tree/7f8c7d848448fa14cf16ba359ca98405c8bb94b5) 放到 `~/Projects/rknn3-toolkit`、`~/Projects/rknn3-model-zoo`。如果当前没有激活 venv，可略过第一行 `deactivate`。

```bash
deactivate
python3.10 -m venv ~/venvs/armsom-rknn3
source ~/venvs/armsom-rknn3/bin/activate
cd ~/Projects/rknn3-toolkit/rknn3-toolkit
python -m pip install -r packages/requirements_cp310-1.2.0.txt
python -m pip install packages/x86_64/rknn3_toolkit-1.2.0-cp310-cp310-manylinux2014_x86_64.whl
python -m pip check
python -c "from rknn.api import RKNN; import importlib.metadata as m; print(m.version('rknn3-toolkit'))"
```

本次核对的 RKNN2 2.5.0 Python 3.10 依赖包含 `numpy<=1.26.4`，RKNN3 1.2.0 则要求 `numpy>=2.0`；两者不能放进同一个环境。导入成功后还要核对包名和版本，避免实际上加载了另一套 `rknn` 模块。

Android RK3572 的联板组件可按下面检查；路径应以自己的 BSP 为准。本节后续运行的是本地 C++ demo，不以 PC 联板服务代替应用：

```bash
adb shell 'ls -l /vendor/lib64/librknn3_api.so /vendor/lib64/librknn3_api_native.so'
adb shell 'ps -A | grep -E "rknn_server|rknn3-server"'
```

这里的进程列表只确认服务是否运行，不代表版本匹配。先看 SDK 清单、启动日志和配套二进制；不要把 `rknn3-server -v` 当作所有版本都支持的查版本命令。若确实需要 PC 联板调试且固件没有服务，可以在允许调试的镜像中临时运行官方 Android arm64 二进制：

```bash
cd ~/Projects/rknn3-toolkit
adb push rknn3-runtime/rknn3-server/Android/arm64-v8a/rknn3-server /data/local/tmp/rknn3-server
adb shell 'chmod +x /data/local/tmp/rknn3-server'
adb shell /data/local/tmp/rknn3-server
```

保持这个终端以观察启动日志。若已有服务，不要重复启动；缺失的动态库和设备访问权限仍需按 BSP 配套解决。本节的独立 C++ 程序直接使用 Runtime。

### 5.2 明确选择 RK3572 对应的 YOLOv6 模型

官方 1.2.0 快速入门在 RK3572 路线使用 **`yolov6n.onnx`**。本次核对的下载脚本默认启用的是面向 RK182X 优化的 `yolov6n_rknn3.onnx`，标准模型下载行被注释；因此不能只执行脚本就假定拿到了 RK3572 所需模型。下面直接使用脚本内给出的标准模型地址：

```bash
source ~/venvs/armsom-rknn3/bin/activate
cd ~/Projects/rknn3-model-zoo/examples/yolov6/model
wget -O yolov6n.onnx https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolov6/yolov6n.onnx
cd ../python
python convert.py ../model/yolov6n.onnx rk3572 i8
ls -lh ../model/yolov6n.rknn ../model/yolov6n.weight
```

确认 `.rknn` 和 `.weight` 同时产生，且来自同一次转换。`convert.py` 的旧帮助文字只列 `rk1820`，但 1.2.0 快速入门明确给出 `rk3572` 用法；脚本将该参数传入 `target_platform`。[官方 RKNN3 文档](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc) · [所核对转换脚本](https://github.com/airockchip/rknn3-model-zoo/blob/7f8c7d848448fa14cf16ba359ca98405c8bb94b5/examples/yolov6/python/convert.py)

### 5.3 编译并运行 Android arm64 参考程序

先安装 CMake 和该 SDK 支持的 Android NDK，把 `ANDROID_NDK_PATH` 指向实际 NDK 目录；板端须有匹配 Runtime、驱动和执行权限。构建脚本会重新生成自己的 demo 安装目录。

```bash
cd ~/Projects/rknn3-model-zoo
: "${ANDROID_NDK_PATH:?Set ANDROID_NDK_PATH to your Android NDK directory}"
./build-android.sh -t rk3572 -a arm64-v8a -b Release -d yolov6
adb push install/rk3572_android_arm64-v8a/rknn_yolov6_demo /data/local/tmp/
```

随后进入板端运行，再回到主机取出结果图：

```bash
adb shell
cd /data/local/tmp/rknn_yolov6_demo
export LD_LIBRARY_PATH=./lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
./rknn_yolov6_demo model/yolov6n.rknn model/yolov6n.weight model/bus.jpg 1
exit
adb pull /data/local/tmp/rknn_yolov6_demo/out.png .
```

末尾的 `1` 是这个示例使用的核心掩码，应与转换时 `core_num=1` 的配置匹配；不能照抄其他平台的多核掩码。检查 `out.png`、类别、置信度和坐标，同时保留完整日志。不要把官方示例输出或别人的测试时间当作本机性能。

Linux 部署使用配套 `build-linux.sh`、aarch64 交叉工具链及 Linux Runtime，不能复用 Android ELF 和 Android 库。更完整的 API 与资源释放流程见 [RKNN3 Runtime 指南](/zh/articles/rknn3-v120-runtime-c-lifecycle/)。

### 5.4 RK3572 的本地 LLM：从模型包到 HTTP 接口

YOLO 跑通后，可以按另一条模型流程评估本地语言模型。`rkllm3-server` 服务于 LLM/VLM，不能把目标检测模型交给它就变成聊天服务。先用 RKNN3 配套转换工具为 RK3572 准备模型；常见文件包括 `.rknn`、`.weight` 和 tokenizer `.gguf`，非共享词嵌入方案还需要 `.embed.bin`。这些文件必须来自同一套导出配置。

下面参照官方 RKLLM3 Server V1.2.0 的 Qwen2.5-3B 示例，展示已有合格模型包之后的启动方法。文件名替换成自己的产物，模型支持、内存占用和上下文长度应先在目标平台验证。在**运行服务的板端**执行：

```bash
./rkllm3-server \
  -m qwen2.5-3b.rknn \
  --weight qwen2.5-3b.weight \
  --vocab qwen2.5-3b.tokenizer.gguf \
  --embed qwen2.5-3b.embed.bin \
  --host 127.0.0.1 --port 8080 \
  -c 768 --n-predict 512
```

`-c 768` 和 `--n-predict 512` 是示例设置，不是所有模型的推荐值。启动参数使用连字符 `--n-predict`；它与请求 JSON 的字段名是两回事。保留服务终端，在板端另开终端检查：

```bash
curl --fail --max-time 10 http://127.0.0.1:8080/health
curl --fail --max-time 10 http://127.0.0.1:8080/v1/models
curl --fail --max-time 120 http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Hello"}],"stream":false,"max_tokens":128}'
```

等待模型加载完成，再检查健康状态、模型列表和一次短回答；随后验证流式输出、超时和并发。服务绑定 `127.0.0.1`，只供本机访问。若从 PC 通过 ADB 调试，可转发端口：

```bash
adb forward tcp:8080 tcp:8080
curl --fail --max-time 10 http://127.0.0.1:8080/health
```

PC 上的 `127.0.0.1` 此时经 ADB 转到板端；没有转发时，两者不是同一台机器。更多模型与服务行为见 [RKLLM3 服务部署](/zh/articles/rknn3-v120-rkllm-server/)和[官方服务文档](https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/06_RKLLM3_Server_User_Guide_V1.2.0.pdf)。

### 5.5 ArmSoM Zero5：让边缘 AI 进入更紧凑的设备

ArmSoM Zero5 是我们围绕 RK3572 推进的 Zero 版型产品，面向希望将 AI 推理集成进小型设备的开发者。对这类项目而言，软件准备可以先于整机定型：先选模型、确认 RKNN3 算子支持，再规划输入采集、推理结果和业务交互。

Zero5 值得关注的应用方向包括：

- **小型视觉节点**：围绕目标检测、物体分类和事件触发设计应用，先用固定图片验证模型，再评估摄像头取流与持续推理。
- **机器人感知单元**：让视觉识别为上层任务提供目标与状态信息；运动控制与安全逻辑按各自的实时性要求独立设计。
- **离线交互终端**：结合本地识别或语言模型探索智能家居、桌面助手和便携终端，按实际模型核对内存、响应时间与散热预算。

Zero5 目前按产品规划介绍，最终接口、内存选项、系统镜像和上市信息以后续正式发布为准。准备采用这款小板的团队，可以先沿本文完成 RKNN3 模型转换和应用接口设计，再结合板卡资料推进集成。

[了解 ArmSoM Zero5 的 RK3572／Zero 版型规划](/zh/articles/rockchip-rk3572-armsom-zero-preview/) · [查看 RK3572 硬件设计系列](/zh/articles/rk3572-hardware-design-series/) · [联系 ArmSoM 了解项目与产品进展](https://www.armsom.org/)

## 6. 把 NPU 推理真正接入 Android 应用

选接口之前先确定调用者：是带相机界面的 APK、多个应用共享的系统进程，还是调用本地语言模型的客户端？这决定模型由谁持有、谁能访问设备、结果如何传回，以及出错后由谁恢复。

![Android 应用通过 JNI、系统服务或本机 HTTP 调用 NPU 的三种路径](/assets/npu-rknn2-rknn3/android-en.svg)

| 方式 | 典型用途 | 主要责任 |
| --- | --- | --- |
| APK + JNI/NDK | 相机检测、交互式视觉应用 | Java/Kotlin 管 UI 与输入；C/C++ 管模型、张量和 Runtime |
| vendor 原生进程 + IPC | 多应用共享推理服务 | BSP 管权限与启动；服务管模型、请求队列和恢复 |
| 本机 HTTP + RKLLM3 | 聊天、语音助手的语言模型环节 | 客户端管请求；服务管 LLM/VLM 推理与会话 |

### 6.1 RKNN2：从官方 APK 示例理解工程结构

官方 [YOLOv5 Android APK 示例](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/examples/rknn_yolov5_android_apk_demo)覆盖 RK3588、RK3566/RK3568 和 RK3562。它把摄像头、RGA 预处理、NPU 推理和结果显示连在一起，适合了解 Java/JNI 边界。CM5/Sige5 的 RK3576 项目仍需单独核对镜像和移植，不能把该示例的支持列表自动扩大。

| 工程部分 | 路径或配置 | 应检查什么 |
| --- | --- | --- |
| Runtime 与预处理库 | `app/src/main/jniLibs/arm64-v8a/` | `librknnrt.so`；使用 RGA 时还需要匹配的 `librga.so` |
| NPU 头文件 | `app/src/main/cpp/rknn_api.h` | 与实际链接的运行库配套 |
| JNI 库 | `app/CMakeLists.txt` 中的 `rknn4j` | 链接 Runtime、所需 RGA 库及 Android `log` |
| ABI | `abiFilters "arm64-v8a"` | APK、NDK 输出与所有依赖都为相同架构 |
| Java 包装层 | `InferenceWrapper` | 初始化、推理与释放对应同一模型生命周期 |
| 相机与文件 | Android manifest、运行时权限 | 按 Android 版本选择相机权限及文件访问方式 |

这个快照的示例设置了 `minSdkVersion 25`，属于示例工程配置，不是所有 RKNN 应用的固定要求。其 README 要求 RGA 驱动高于 1.2.4、`librga.so` 高于 1.4；应连同具体 BSP 检查。不要原封不动地搬入旧式存储权限或 Gradle 配置。

模型只在初始化时加载，持续视频推理放在工作线程。把推理结果复制或转换成 Java 可用的数据后再交回 UI，避免在主线程进行模型加载、图像转换和 NPU 等待。摄像头帧率高于推理吞吐时，应限制排队长度，避免显示越来越旧的画面。

### 6.2 先跑通常规 C API，再优化零拷贝

RKNN2 的基本生命周期如下。这是调用顺序，不是可直接编译的完整程序；每一步都要检查返回码，并为失败分支释放已经获得的资源。

```text
rknn_init
  -> rknn_query (input/output count, shape, type, layout)
  -> preprocess input
  -> rknn_inputs_set
  -> rknn_run
  -> rknn_outputs_get
  -> postprocess / copy results
  -> rknn_outputs_release
  -> rknn_destroy (after the last inference)
```

需要逐个查询所有输入输出，不能假设模型永远只有一个输出。`rknn_outputs_get` 获得的输出在完成后处理或复制后调用 `rknn_outputs_release`；释放后不要再通过旧指针读取。JNI 层也不能把生命周期已经结束的原生内存交给 Java 使用。

### 6.3 零拷贝的关键是字节数、步长和数据格式

高帧率视频中，可使用 `rknn_create_mem`、`rknn_set_io_mem` 或外部缓冲区导入接口减少复制。**`n_elems` 是元素数量，不是通用的缓冲区字节数。** FP16、FP32、带 stride 的输入、原生输出布局，都可能使两者不同。

实现时依次确认：查询的是逻辑还是原生张量属性、输入类型与布局、实际行步长、所需字节数，以及 RGA 输出与 NPU 输入是否一致。按相应 API 模式使用 `size`、`size_with_stride` 等字段；若改变类型或布局，需要重新核算，不能一律把 `n_elems` 传给内存分配接口。

零拷贝也不自动解决缓存一致性、量化后处理和资源所有权。先用常规 API 得到正确结果，再保持同一输入逐项替换并测量。可继续阅读 [RKNN2 零拷贝部署](/zh/articles/rknn-v250-sdk-guide-zero-copy/)与[官方 Runtime 头文件](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/runtime/Android/librknn_api/include/rknn_api.h)。

### 6.4 系统侧原生进程：构建依赖与运行权限分开处理

如果 BSP 已定义 `librknnrt` 模块，可按以下片段声明 vendor 程序。`main.cpp` 需要自行实现推理逻辑；这是集成片段，不是一个现成的 Binder 服务。

```bp
cc_binary {
    name: "armsom_npu_demo",
    srcs: ["main.cpp"],
    shared_libs: ["librknnrt", "liblog"],
    vendor: true,
}
```

产品配置中加入需要安装的模块：

```makefile
PRODUCT_PACKAGES += librknnrt armsom_npu_demo
```

模块名称和 vendor 可用性以实际 SDK 的 `Android.bp` 为准。要开机常驻，还需配置 init 启动、进程身份、SELinux 域、设备访问与故障恢复；要给 APK 调用，还需设计 IPC。构建成功、adb shell 能运行，都不能单独证明普通 APK 能访问相同设备。[Android 库隔离](https://source.android.com/docs/core/architecture/vndk/linker-namespace) · [SELinux](https://source.android.com/docs/security/features/selinux)

`rknn_server` 是联板调试代理，应用直接调用 Runtime 时不要求它常驻。设备节点名称和权限按 BSP 核对，不统一改成全局可写，也不把关闭 SELinux 作为部署步骤。

### 6.5 RK3572：JNI 使用 RKNN3 的库和生命周期

RKNN3 的 Android arm64 库位于 `rknn3-runtime/rknn3-api/Android/arm64-v8a/`。RK3572 本地推理需配套 `librknn3_api.so` 和 `librknn3_api_native.so`，并使用同版本 `rknn3_api.h`。可以沿用“Java/Kotlin → JNI → C API”的应用架构，但 API、模型加载和张量管理需要按 RKNN3 实现。

```text
rknn3_init
  -> rknn3_load_model_from_path (.rknn + .weight)
  -> rknn3_model_init
  -> rknn3_query
  -> allocate/configure input and output tensors
  -> rknn3_mem_sync (TO_DEVICE, when required)
  -> rknn3_run
  -> rknn3_mem_sync (FROM_DEVICE, when required)
  -> postprocess / copy results
  -> rknn3_destroy_mem (application-owned tensor memory)
  -> rknn3_destroy
```

按照内存分配标志和 Runtime 文档决定是否需要显式缓存同步；CPU 写输入与 CPU 读输出的同步方向不同。销毁上下文之前，先结束推理并释放由应用管理的张量内存。详细接口见 [RKNN3 Runtime 生命周期](/zh/articles/rknn3-v120-runtime-c-lifecycle/)和[官方头文件](https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/rknn3-runtime/rknn3-api/include/rknn3_api.h)。

### 6.6 Android 调用本机 LLM 服务

语言模型客户端可以通过 OkHttp、Retrofit 等向 `http://127.0.0.1:8080/v1/chat/completions` 发送请求，无需在 APK 内直接封装 NPU JNI。前提是模型服务实际运行在同一台 Android 设备；应用端仍需处理超时、取消、流式响应和服务重启。

在 manifest 中声明网络权限：

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

还需按目标 Android 版本检查明文 HTTP 策略；如果确需放行回环 HTTP，限定配置范围，避免为所有域名开放明文通信。[Android 网络安全配置](https://developer.android.com/privacy-and-security/security-config)

这一接口用于 LLM/VLM。若要通过 HTTP 调用 YOLO，应另行实现图像输入、预处理和检测结果协议，不能向聊天接口发送任意模型文件。

## 7. RKNN2 与 RKNN3：接口相似，但不能直接替换

| 阶段 | RKNN2 | RKNN3 |
| --- | --- | --- |
| 初始化与模型 | `rknn_init` | `rknn3_init` → `rknn3_load_model_from_path` → `rknn3_model_init` |
| 查询属性 | `rknn_query` | `rknn3_query` |
| 常规推理 | `rknn_inputs_set` → `rknn_run` → `rknn_outputs_get` | 准备 `rknn3_tensor` 输入输出数组后调用 `rknn3_run` |
| 内存管理 | `rknn_create_mem`、`rknn_set_io_mem`、`rknn_destroy_mem` | `rknn3_create_mem`、`rknn3_mem_sync`、`rknn3_destroy_mem` |
| 输出与释放 | 常规输出用 `rknn_outputs_release`，最后 `rknn_destroy` | 按所有权释放张量，最后 `rknn3_destroy` |

还有一个容易混淆的参数：**核心数量不等于核心掩码。** RK3588 的 RKNN2 掩码按位选择三个核心；十进制 `3` 即 `0x3`，选择的是核心 0 和 1，不是“三核全开”。

```text
RKNN2 / RK3588
core 0       = 0x1
core 1       = 0x2
core 2       = 0x4
core 0+1     = 0x3
core 0+1+2   = 0x7

RKNN3 / RK3572 example
conversion: core_num = 1
runtime:    run_core_mask = 0x1
```

以上 RKNN3 示例限定 RK3572，不能把 RK182X 的多核配置照搬过来。RKNN2 还提供 AUTO/ALL 等枚举，应按平台、模型及当前 Runtime 支持使用。分配更多核心也不等于端到端速度按比例提升。

## 8. 按故障层定位，比反复重装更有效

| 现象 | 优先检查 |
| --- | --- |
| `No module named 'torch'` | 是否激活正确 venv、是否完整安装该版本依赖、是否误用 `--no-deps` |
| `libcublas.so` 等依赖缺失 | 主机 PyTorch 包及依赖是否完整；若不需 CUDA，选择版本相容的官方 CPU 构建 |
| 导入成功但连接不到设备 | ADB 授权、数据线/端口、服务、Runtime、设备权限和日志 |
| `.rknn` 加载失败 | Toolkit 家族、目标芯片、模型导出版本、RKNN3 配套 `.weight` |
| 有结果但检测不正确 | RGB/BGR、缩放和 padding、归一化、输入张量布局、量化数据及后处理 |
| 单图正常而视频卡顿 | 分开测取流、预处理、推理、后处理、复制与显示，别只看 NPU 用时 |
| `/vendor` 写入失败 | 系统分区与 BSP 集成方式；临时目录调试并不代表量产 APK 具有相同权限 |
| APK 打包报 `2 files found` | 检查同一个 `.so` 是否同时被 jniLibs 和 CMake IMPORTED 目标打包，按 Gradle 配置保留一个来源 |
| core number / core mask 错误 | 分清转换时核心数量和运行时位掩码；确认 RK3572 单核设置与产物匹配 |
| APK 无法加载库或设备报 `avc: denied` | 区分 ABI/依赖、linker namespace、设备权限和 SELinux；按自己的进程身份排查 |

例如仅在 RKNN2 的 Python 3.10 环境、确认项目不依赖 CUDA 且版本允许时，可按 PyTorch 官方历史版本说明选 CPU 包；不是要求所有用户重新安装：

```bash
python -m pip install --force-reinstall torch==2.4.0 --index-url https://download.pytorch.org/whl/cpu
python -m pip check
```

[PyTorch 官方版本安装说明](https://pytorch.org/get-started/previous-versions/)。离线环境需提前准备相同主机架构/Python 版本的全部依赖、模型、量化图片和仓库文件，仅复制一个 wheel 不足以重建环境。

[Android 原生库打包说明](https://developer.android.com/studio/projects/gradle-external-native-builds#jniLibs)

## 9. 让第一个模型成为可复现的工程起点

保存板卡/载板、系统镜像、SDK 四件套版本、仓库提交号、模型和输入文件校验值、预处理参数、完整命令与结果。分别记录首次加载、预热后的推理和端到端耗时；没有这些条件，两个“FPS”通常不可直接比较。

下一步按项目选入口：[CM5 产品](https://www.armsom.org/cm5)、[Sige5 产品](https://www.armsom.org/sige5)、[Sige7 产品](https://www.armsom.org/sige7)；继续学习 [RKNN2 YOLOv5 与精度评估](/zh/articles/rknn-v250-sdk-quickstart-yolov5/)、[RKNN3 平台与软件栈](/zh/articles/rknn3-v120-platform-guide/)。
