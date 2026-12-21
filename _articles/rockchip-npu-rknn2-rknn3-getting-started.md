---
title: 'ArmSoM NPU development: RKNN2 and RKNN3 for RK3588, RK3576 and RK3572'
description: 'Explore RKNN2/RKNN3 for ArmSoM Sige7, CM5 and Zero5 projects: YOLO deployment, Android JNI, zero-copy and local LLM integration on RK3572.'
evidence_label: Platform reference
excerpt: 'Explore RKNN2/RKNN3 for ArmSoM Sige7, CM5 and Zero5 projects: YOLO deployment, Android JNI, zero-copy and local LLM integration on RK3572.'
translation_key: rockchip-npu-rknn2-rknn3-getting-started
slug: rockchip-npu-rknn2-rknn3-getting-started
lang: en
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
social_image_alt: RKNN2 for RK3588 and RK3576; RKNN3 for RK3572
last_modified_at: '2026-11-26'
---



**Choose the software stack by the chip that will actually run inference: RK3588/RK3588S and RK3576 use RKNN-Toolkit2; RK3572 uses RKNN3-Toolkit.** When an RK3588 host is connected to an RK1820/RK1828 coprocessor, RKNN3 serves the external accelerator. The host's integrated NPU still uses RKNN2.

For compact edge-AI devices, ArmSoM is developing **Zero5** around RK3572, with a Raspberry Pi Zero-form-factor product direction. The RKNN3 workflow below also provides a starting point for Zero5 model and application planning.

This guide follows a practical sequence: select the stack, inspect the board, create an isolated environment, run a reference model, then integrate it into an application. The version baseline is RKNN-Toolkit2 2.5.0 and RKNN3-Toolkit 1.2.0. Host commands assume Ubuntu x86_64 and Python 3.10.

> Scope: platform guidance for developers using RK3588 products such as Sige7, AIM7 and LM7, or RK3576 products such as CM5 and Sige5. The RK3572 section is an official-SDK platform reference. Match the board image, kernel driver and Runtime separately. This article was checked against documentation and example source; it does not report an ArmSoM hardware inference test or present another author's measurements as ArmSoM results.

![Select RKNN2 or RKNN3 by the chip executing inference](/assets/npu-rknn2-rknn3/route-en.svg)

## 1. Select the stack before installing packages

| Component | RKNN2 route | RKNN3 route |
| --- | --- | --- |
| Main targets in this article | RK3588/RK3588S and RK3576; the official list also includes RK3566/3568, RK3562, selected RV families and RK2118 | RK3572; RK1820/RK1828 operate as coprocessors |
| PC conversion toolkit | RKNN-Toolkit2 | RKNN3-Toolkit |
| Runtime libraries | `librknnrt.so` | `librknn3_api.so`; the RK3572 native path also involves `librknn3_api_native.so` |
| Connected-board debugging | `rknn_server` | `rknn3-server` for RK3572; `rknn3_transfer_proxy` for RK182X communication |
| On-board Python | RKNN-Toolkit-Lite2 | RKNN3-Toolkit Lite |
| Files in the examples below | `.rknn` | `.rknn` plus its matching `.weight` |
| Large language models | Separate RKNN-LLM SDK | RKNN3 LLM workflows and `rkllm3-server`; model and platform support still need checking |

Examples for both toolkits may import `from rknn.api import RKNN`. **An identical import statement or file extension does not establish model-format or Runtime compatibility.** Changing toolkit families or target chips requires conversion from the source model; renaming a `.rknn` file is not a migration procedure. Consult the release-specific support lists: [RKNN2](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf) and [RKNN3](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191).

| ArmSoM product starting points | Integrated NPU route | Project checks |
| --- | --- | --- |
| [Sige7](https://www.armsom.org/sige7), [AIM7](https://www.armsom.org/aim7), [LM7](https://www.armsom.org/lm7) | RK3588 → RKNN2 | Board or carrier, power and cooling, OS image and driver |
| [CM5](https://www.armsom.org/cm5), [Sige5](https://www.armsom.org/sige5) | RK3576 → RKNN2 | Module/carrier revision, camera input, SDK and deployment interface |
| [ArmSoM Zero5 product plans](/articles/rockchip-rk3572-armsom-zero-preview/) | RK3572 → RKNN3 | Early development for compact edge AI; board configurations and OS support await formal product documentation |

Use the [Sige7 documentation](https://docs.armsom.org/armsom-sige7) and [CM5 documentation](https://docs.armsom.org/armsom-cm5) for product facts. If an RK3588 image contains `librknn3_api.so`, investigate whether it supports an external RK182X. Its presence does not change the integrated NPU's software family.

## 2. Separate conversion, connected evaluation and deployment

![Three stages: model conversion, connected evaluation and on-board deployment](/assets/npu-rknn2-rknn3/workflow-en.svg)

| Stage | Execution location | Required outcome |
| --- | --- | --- |
| Conversion | PC environment for the selected Toolkit | Target platform, input format, preprocessing, calibration data and exported model |
| Connected evaluation | PC and development board | Verify outputs on the real target, with communication components appropriate to this mode |
| Standalone deployment | On-board Runtime/C++ or Lite Python | The application owns model loading, inputs, outputs and resource lifetime |

`rknn_server` is the RKNN2 connected-debugging proxy, not the final application. A standalone C/C++ application calls the Runtime directly; the absence of a persistent PC debugging service is not sufficient evidence of deployment failure. RKNN3 likewise distinguishes connected and local execution.

Begin with one fixed input image. Add a camera, decoder, network requests and threading after the model path is understood. This separates model errors from capture, color order, resizing and memory-copy problems.

## 3. Inspect the Android board first

Run these read-only checks on the development host. For a Linux board, inspect the corresponding `/usr/lib` and `/usr/bin` locations over SSH; Android `/vendor` paths are not universal Linux paths.

```bash
adb devices
adb shell getprop ro.board.platform
adb shell uname -m
adb shell 'ls -l /vendor/lib64/librknn* /vendor/bin/rknn* /dev/rknpu* /dev/dri/renderD*'
adb shell 'cat /sys/kernel/debug/rknpu/version'
```

The final command may fail because debugfs is not mounted, permissions are insufficient or the BSP uses another path. The device node need not be `/dev/rknpu` or a particular `renderD` number. Use driver logs, firmware documentation and actual enumeration together; a missing guessed path does not prove the NPU is absent.

Record board/carrier revision, image source, kernel, NPU driver, Runtime and Toolkit versions. Prefer components supplied together in one SDK release. For mixed versions, consult compatibility guidance rather than assuming identical version numbers are a permanent requirement across all releases.

## 4. RK3588 / RK3576: the RKNN2 reference workflow

### 4.1 Prepare the repositories and Python environment

Place the official [Toolkit2](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf) and [Model Zoo](https://github.com/airockchip/rknn_model_zoo/tree/837db8e992815ff8647eadb709f07067f4bc3a71), or the equivalent complete SDK directories, at `~/Projects/rknn-toolkit2` and `~/Projects/rknn_model_zoo`. Existing SDK users can skip downloading them again after checking the version baseline. Python 3.10 and venv support must already be installed.

```bash
python3.10 -m venv ~/venvs/armsom-rknn2
source ~/venvs/armsom-rknn2/bin/activate
cd ~/Projects/rknn-toolkit2/rknn-toolkit2
python -m pip install -r packages/x86_64/requirements_cp310.txt
python -m pip install packages/x86_64/rknn_toolkit2-2.5.0-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl
python -m pip check
python -c "from rknn.api import RKNN; import importlib.metadata as m; print(m.version('rknn-toolkit2'))"
```

Install the release's requirements before the matching wheel. `cp310` is not a Python 3.8 package, and an x86_64 host wheel is not an aarch64 board package. The examples use venv; Conda can also provide separate environments.

### 4.2 Start rknn_server only when connected debugging needs it

Check an existing firmware service before starting another copy. If the service is missing and the development image allows NPU execution from a shell, copy the SDK's Android arm64 binary to a temporary directory. Keep it in the foreground in a separate terminal so that errors remain visible:

```bash
cd ~/Projects/rknn-toolkit2
adb push rknpu2/runtime/Android/rknn_server/arm64/rknn_server /data/local/tmp/rknn_server
adb shell 'chmod +x /data/local/tmp/rknn_server'
adb shell /data/local/tmp/rknn_server
```

Leave that terminal running and execute PC inference in another one. A temporary directory does not fix missing libraries, device permissions or SELinux policy. Diagnose the actual layer. Production images should integrate components and startup configuration through the BSP build, rather than treating writes to a read-only `/vendor` partition or disabled security policy as standard installation steps.

### 4.3 Verify the first target with YOLOv5

This example uses the official Model Zoo's `yolov5s_relu.onnx`. Before conversion, ensure `datasets/COCO/coco_subset_20.txt` and its referenced images are present. The small example calibration set is a starting point; production models need representative data. [Example and arguments](https://github.com/airockchip/rknn_model_zoo/blob/837db8e992815ff8647eadb709f07067f4bc3a71/examples/yolov5/README.md)

```bash
source ~/venvs/armsom-rknn2/bin/activate
cd ~/Projects/rknn_model_zoo/examples/yolov5/model
bash download_model.sh
cd ../python
python convert.py ../model/yolov5s_relu.onnx rk3588 i8 ../model/yolov5s_relu.rknn
python yolov5.py --model_path ../model/yolov5s_relu.rknn --target rk3588 --img_save
```

`i8` enables quantization. `--img_save` suits a headless host, while `--img_show` needs a display. For RK3576 on CM5/Sige5, change **both** the conversion and inference targets, and use a distinct output filename:

```bash
python convert.py ../model/yolov5s_relu.onnx rk3576 i8 ../model/yolov5s_relu_rk3576.rknn
python yolov5.py --model_path ../model/yolov5s_relu_rk3576.rknn --target rk3576 --img_save
```

Acceptance includes an error-free process exit, classes consistent with the input, an inspectable result image and the expected target/version in logs. No ArmSoM FPS or latency measurement is claimed here. Continue with [C/C++ deployment](/articles/rknn-v250-sdk-guide-c-deployment/) or [Lite2 on-board deployment](/articles/rknn-v250-sdk-guide-lite-deployment/).

### 4.4 Run a standalone C++ application on the board

After connected evaluation succeeds, run the same model through the Android arm64 demo to check direct Runtime integration. Install the Android NDK and CMake supported by the SDK, then set `ANDROID_NDK_PATH`. Run these commands on the development host; the board needs matching drivers, libraries and execution permissions:

```bash
cd ~/Projects/rknn_model_zoo
: "${ANDROID_NDK_PATH:?Set ANDROID_NDK_PATH to your Android NDK directory}"
./build-android.sh -t rk3588 -a arm64-v8a -d yolov5
adb push install/rk3588_android_arm64-v8a/rknn_yolov5_demo /data/local/tmp/
adb shell 'cd /data/local/tmp/rknn_yolov5_demo && LD_LIBRARY_PATH=./lib ./rknn_yolov5_demo model/yolov5s_relu.rknn model/bus.jpg'
adb pull /data/local/tmp/rknn_yolov5_demo/out.png .
```

Inspect the retrieved `out.png` against the previous test, including classes, box positions and preprocessing. For RK3576 on CM5/Sige5, change the build target, installation directory and model together. Changing the chip argument while keeping an RK3588 model is insufficient. Then move model initialization, inference and postprocessing into the application's worker thread.

## 5. RK3572: a separate RKNN3 environment and model

### 5.1 Create the other Python environment

Place [RKNN3 Toolkit](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191) and [RKNN3 Model Zoo](https://github.com/airockchip/rknn3-model-zoo/tree/7f8c7d848448fa14cf16ba359ca98405c8bb94b5) at `~/Projects/rknn3-toolkit` and `~/Projects/rknn3-model-zoo`. Skip the first `deactivate` line if no venv is currently active.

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

The checked Python 3.10 requirements specify `numpy<=1.26.4` for RKNN2 2.5.0 and `numpy>=2.0` for RKNN3 1.2.0. They cannot share one environment. After importing, verify the installed distribution and version so that another `rknn` module is not mistaken for the intended Toolkit.

These commands inspect the RK3572 Android connected-mode components; adapt paths to the BSP. The C++ demo below runs locally, rather than using the PC connection service as the application:

```bash
adb shell 'ls -l /vendor/lib64/librknn3_api.so /vendor/lib64/librknn3_api_native.so'
adb shell 'ps -A | grep -E "rknn_server|rknn3-server"'
```

The process list only shows whether a service is running; it does not establish version compatibility. Check the SDK manifest, startup logs and matching binaries. Do not assume every `rknn3-server` supports `-v` as a version-only command. If connected PC evaluation needs a missing service, temporarily run the official Android arm64 binary on a development image that permits it:

```bash
cd ~/Projects/rknn3-toolkit
adb push rknn3-runtime/rknn3-server/Android/arm64-v8a/rknn3-server /data/local/tmp/rknn3-server
adb shell 'chmod +x /data/local/tmp/rknn3-server'
adb shell /data/local/tmp/rknn3-server
```

Keep this terminal open to inspect startup errors. Do not launch a duplicate if the image already provides a service. Missing shared libraries and device permissions still require BSP-specific configuration. The standalone C++ application in this section calls the Runtime directly.

### 5.2 Explicitly choose the RK3572 YOLOv6 model

The official 1.2.0 quick-start uses **`yolov6n.onnx`** for RK3572. In the inspected download script, the enabled command fetches the RK182X-optimized `yolov6n_rknn3.onnx`; the standard model command is commented out. Running the default script is therefore not enough to obtain the RK3572 example. Use the standard-model URL provided in that script:

```bash
source ~/venvs/armsom-rknn3/bin/activate
cd ~/Projects/rknn3-model-zoo/examples/yolov6/model
wget -O yolov6n.onnx https://ftrg.zbox.filez.com/v2/delivery/data/95f00b0fc900458ba134f8b180b3f7a1/examples/yolov6/yolov6n.onnx
cd ../python
python convert.py ../model/yolov6n.onnx rk3572 i8
ls -lh ../model/yolov6n.rknn ../model/yolov6n.weight
```

Check that both `.rknn` and `.weight` were generated by the same conversion. An old help string in `convert.py` mentions only `rk1820`, but the 1.2.0 quick-start explicitly documents `rk3572`, and the script passes this argument into `target_platform`. [Official RKNN3 documents](https://github.com/airockchip/rknn3-toolkit/tree/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc) · [Inspected conversion script](https://github.com/airockchip/rknn3-model-zoo/blob/7f8c7d848448fa14cf16ba359ca98405c8bb94b5/examples/yolov6/python/convert.py)

### 5.3 Build and run the Android arm64 example

Install CMake and an Android NDK supported by the SDK, and set `ANDROID_NDK_PATH` to the actual NDK directory. The board needs matching Runtime libraries, a driver and execution permissions. The build script regenerates its own demo installation directory.

```bash
cd ~/Projects/rknn3-model-zoo
: "${ANDROID_NDK_PATH:?Set ANDROID_NDK_PATH to your Android NDK directory}"
./build-android.sh -t rk3572 -a arm64-v8a -b Release -d yolov6
adb push install/rk3572_android_arm64-v8a/rknn_yolov6_demo /data/local/tmp/
```

Run the program in the board shell, then return to the host to retrieve the image:

```bash
adb shell
cd /data/local/tmp/rknn_yolov6_demo
export LD_LIBRARY_PATH=./lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
./rknn_yolov6_demo model/yolov6n.rknn model/yolov6n.weight model/bus.jpg 1
exit
adb pull /data/local/tmp/rknn_yolov6_demo/out.png .
```

The final `1` is the example's core mask, matching conversion with `core_num=1`. Do not copy a different platform's multicore mask. Inspect `out.png`, classes, confidence and coordinates, and retain logs. Official example outputs or someone else's timings are not measurements of your board.

Linux deployment uses the corresponding `build-linux.sh`, aarch64 cross-toolchain and Linux Runtime. Android ELF binaries and libraries cannot simply be reused. See the [RKNN3 Runtime guide](/articles/rknn3-v120-runtime-c-lifecycle/) for API and resource-lifetime details.

### 5.4 Local LLM inference on RK3572: expose a prepared model through HTTP

A working YOLO example is a useful starting point for investigating a separate language-model workflow. `rkllm3-server` serves LLM/VLM workloads; loading a detection model does not turn it into a chat service. First prepare an RK3572 model with the matching RKNN3 conversion tools. Typical artifacts are `.rknn`, `.weight` and a tokenizer `.gguf`; a non-tied embedding configuration also requires `.embed.bin`. Keep all files from the same export configuration.

The following launch command follows the Qwen2.5-3B example in RKLLM3 Server V1.2.0. It assumes a suitable model package already exists. Substitute your actual filenames and validate model support, memory consumption and context length on the target first. Run this **on the board hosting the service**:

```bash
./rkllm3-server \
  -m qwen2.5-3b.rknn \
  --weight qwen2.5-3b.weight \
  --vocab qwen2.5-3b.tokenizer.gguf \
  --embed qwen2.5-3b.embed.bin \
  --host 127.0.0.1 --port 8080 \
  -c 768 --n-predict 512
```

`-c 768` and `--n-predict 512` are example settings, not recommendations for every model. The command-line option uses a hyphen: `--n-predict`. Command-line options and request JSON fields are separate interfaces. Keep the service running and use another terminal on the board:

```bash
curl --fail --max-time 10 http://127.0.0.1:8080/health
curl --fail --max-time 10 http://127.0.0.1:8080/v1/models
curl --fail --max-time 120 http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Hello"}],"stream":false,"max_tokens":128}'
```

Wait for model loading, then check health, the model list and a short answer. Test streaming, timeouts and concurrency afterwards. Binding to `127.0.0.1` limits access to the same device. For PC debugging over ADB, forward the port:

```bash
adb forward tcp:8080 tcp:8080
curl --fail --max-time 10 http://127.0.0.1:8080/health
```

The PC's loopback address now reaches the board through ADB; without forwarding, these are different hosts. See [RKLLM3 service deployment](/articles/rknn3-v120-rkllm-server/) and the [official server documentation](https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/doc/EN/06_RKLLM3_Server_User_Guide_V1.2.0.pdf) for additional models and behavior.

### 5.5 ArmSoM Zero5: bringing edge AI into compact devices

ArmSoM Zero5 is our planned RK3572-based Zero-form-factor product for developers integrating AI inference into small devices. Software preparation can begin before the final enclosure design: select a model, check RKNN3 operator support, then plan input capture, inference results and application interaction.

Promising development directions for Zero5 include:

- **Compact vision nodes:** build around detection, classification and event triggers. Validate a fixed image before evaluating camera capture and sustained inference.
- **Robot perception units:** provide recognized objects and state information to higher-level tasks. Design motion control and safety logic separately around their own real-time requirements.
- **Offline interactive terminals:** explore smart-home devices, desktop assistants and portable terminals with local recognition or language models, checking memory, response time and cooling against the actual model.

Zero5 is presented here as a product in planning. Final interfaces, memory options, OS images and availability will follow its formal announcement. Teams considering the board can prepare RKNN3 conversion and application interfaces with this guide, then complete integration using the board documentation.

[Explore ArmSoM Zero5's RK3572 / Zero-form-factor plans](/articles/rockchip-rk3572-armsom-zero-preview/) · [RK3572 hardware design series](/articles/rk3572-hardware-design-series/) · [Contact ArmSoM about your project and product updates](https://www.armsom.org/)

## 6. Integrate NPU inference into an Android application

Choose the caller before choosing the interface: an APK with a camera view, a shared system process, or a client for a local language model. That choice determines model ownership, device access, result delivery and recovery after failure.

![Three Android NPU integration paths: JNI, a system service and local HTTP](/assets/npu-rknn2-rknn3/android-en.svg)

| Integration | Typical use | Responsibilities |
| --- | --- | --- |
| APK + JNI/NDK | Camera detection and interactive vision | Java/Kotlin handles UI and input; C/C++ owns tensors, models and Runtime calls |
| Native vendor process + IPC | Inference shared by several applications | BSP configures access and startup; the service owns models, queues and recovery |
| Local HTTP + RKLLM3 | Chat or the language-model stage of a voice assistant | The client sends requests; the service manages LLM/VLM inference and sessions |

### 6.1 RKNN2: understand the official APK project

The official [YOLOv5 Android APK example](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/examples/rknn_yolov5_android_apk_demo) lists RK3588, RK3566/RK3568 and RK3562. Its camera → RGA preprocessing → NPU → display pipeline shows the Java/JNI boundary. RK3576 projects on CM5/Sige5 still need their own image and porting checks; the example's platform list does not automatically extend to those boards.

| Project component | Location or setting | What to verify |
| --- | --- | --- |
| Runtime and preprocessing libraries | `app/src/main/jniLibs/arm64-v8a/` | `librknnrt.so`, plus matching `librga.so` when using RGA |
| NPU header | `app/src/main/cpp/rknn_api.h` | Matches the linked Runtime |
| JNI library | `rknn4j` in `app/CMakeLists.txt` | Links Runtime, any required RGA library and Android `log` |
| ABI | `abiFilters "arm64-v8a"` | APK, native output and all dependencies use the same architecture |
| Java wrapper | `InferenceWrapper` | Initialization, inference and release share one model lifecycle |
| Camera and files | Manifest and runtime permissions | Follow the camera and storage rules for the target Android version |

This snapshot sets `minSdkVersion 25`; that is a project setting, not a universal RKNN requirement. Its README calls for an RGA driver newer than 1.2.4 and `librga.so` newer than 1.4. Check them against the specific BSP. Update old storage-permission and Gradle conventions as needed.

Load the model during initialization and run video inference on a worker thread. Copy or convert inference results into Java-owned data before handing them to the UI. Keep model loading, conversion and NPU waits off the UI thread. If camera throughput exceeds inference throughput, bound the queue so the displayed image does not become increasingly stale.

### 6.2 Establish a conventional C API baseline before optimizing copies

The RKNN2 lifecycle below describes call order, not a complete compilable program. Check every return code and release already-acquired resources on error paths.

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

Query every input and output; do not assume a single-output model. After consuming or copying the data obtained by `rknn_outputs_get`, call `rknn_outputs_release`. Never read through the released pointers, and do not hand Java a native buffer whose lifetime has already ended.

### 6.3 Zero-copy depends on bytes, stride and tensor format

For video pipelines, `rknn_create_mem`, `rknn_set_io_mem` and external-buffer import interfaces can reduce copying. **`n_elems` counts elements; it is not a general buffer size in bytes.** FP16, FP32, padded rows and native output layouts can make these quantities different.

Identify whether the queried attributes describe logical or native tensors, then check type, layout, row stride, required bytes and the match between RGA output and NPU input. Use `size`, `size_with_stride` and related fields as required by the selected API mode. Recalculate when changing types or layouts instead of passing `n_elems` to every allocation.

Zero-copy does not automatically solve cache coherency, quantized postprocessing or ownership. Establish correct results with the conventional API, then replace one step at a time using the same input and measurements. Continue with [RKNN2 zero-copy deployment](/articles/rknn-v250-sdk-guide-zero-copy/) and the [official Runtime header](https://github.com/airockchip/rknn-toolkit2/blob/2c723177a94fac65cbc036d722907ddbc91980cf/rknpu2/runtime/Android/librknn_api/include/rknn_api.h).

### 6.4 Native system processes: build dependencies and runtime access

If the BSP already defines a `librknnrt` module, the following fragment declares a vendor executable. Implement inference in `main.cpp`; this is a build integration fragment, not a complete Binder service.

```bp
cc_binary {
    name: "armsom_npu_demo",
    srcs: ["main.cpp"],
    shared_libs: ["librknnrt", "liblog"],
    vendor: true,
}
```

Add the required installation modules to the product configuration:

```makefile
PRODUCT_PACKAGES += librknnrt armsom_npu_demo
```

Use the names and vendor availability defined by the actual SDK's `Android.bp`. A persistent service also needs init configuration, a process identity, an SELinux domain, device access and recovery behavior. APK callers need an IPC interface. A successful build or execution from adb shell alone does not establish that an ordinary APK can access the same device. [Android library isolation](https://source.android.com/docs/core/architecture/vndk/linker-namespace) · [SELinux](https://source.android.com/docs/security/features/selinux)

`rknn_server` is a connected-debugging proxy and does not need to remain running when an application calls Runtime directly. Check node names and permissions against the BSP; do not universally make nodes writable or disable SELinux.

### 6.5 RK3572: JNI must use the RKNN3 libraries and lifecycle

The Android arm64 libraries are under `rknn3-runtime/rknn3-api/Android/arm64-v8a/`. Local RK3572 inference uses matching `librknn3_api.so`, `librknn3_api_native.so` and `rknn3_api.h`. The Java/Kotlin → JNI → C API architecture can stay, but model loading, API calls and tensor management must follow RKNN3.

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

Determine whether explicit cache synchronization is needed from allocation flags and Runtime documentation. Synchronization after CPU input writes differs from synchronization before CPU output reads. Finish inference and release application-managed tensor memory before destroying the context. See [RKNN3 Runtime lifecycles](/articles/rknn3-v120-runtime-c-lifecycle/) and the [official header](https://github.com/airockchip/rknn3-toolkit/blob/141883c8e11b05ef4cca4a69d8a7572c4d855191/rknn3-runtime/rknn3-api/include/rknn3_api.h).

### 6.6 Call a local LLM service from Android

A language-model client can use OkHttp or Retrofit to call `http://127.0.0.1:8080/v1/chat/completions` without wrapping NPU JNI inside the APK. The model service must run on the same Android device. Handle timeouts, cancellation, streaming and service restarts in the client.

Declare network access in the manifest:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Check the target Android version's cleartext HTTP policy as well. If loopback HTTP needs an exception, scope it narrowly instead of permitting cleartext for every domain. [Android network security configuration](https://developer.android.com/privacy-and-security/security-config)

This interface is for LLM/VLM workloads. An HTTP wrapper for YOLO needs its own image input, preprocessing and detection-result protocol; arbitrary model files are not chat requests.

## 7. RKNN2 and RKNN3 APIs: similar concepts, different contracts

| Stage | RKNN2 | RKNN3 |
| --- | --- | --- |
| Context and model | `rknn_init` | `rknn3_init` → `rknn3_load_model_from_path` → `rknn3_model_init` |
| Attribute queries | `rknn_query` | `rknn3_query` |
| Conventional inference | `rknn_inputs_set` → `rknn_run` → `rknn_outputs_get` | Configure input/output `rknn3_tensor` arrays, then call `rknn3_run` |
| Memory | `rknn_create_mem`, `rknn_set_io_mem`, `rknn_destroy_mem` | `rknn3_create_mem`, `rknn3_mem_sync`, `rknn3_destroy_mem` |
| Release | `rknn_outputs_release` for conventional outputs; finally `rknn_destroy` | Release tensors according to ownership; finally `rknn3_destroy` |

Another common confusion is **core count versus core mask**. RK3588's RKNN2 mask selects its three cores by bit. Decimal `3`, or `0x3`, selects cores 0 and 1; it does not mean all three cores.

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

The RKNN3 example above is for RK3572; do not copy RK182X multicore settings into it. RKNN2 also defines AUTO/ALL enumerations whose behavior depends on the platform, model and Runtime. More assigned cores do not imply a proportional increase in end-to-end speed.

## 8. Troubleshoot by layer

| Symptom | First checks |
| --- | --- |
| `No module named 'torch'` | Correct venv, complete release requirements and accidental use of `--no-deps` |
| Missing `libcublas.so` or similar | PyTorch package and dependencies; if CUDA is unnecessary, consider a compatible official CPU build |
| Import works but no device connects | ADB authorization, data cable/port, service, Runtime, device permissions and logs |
| `.rknn` cannot load | Toolkit family, target chip, export version and matching RKNN3 `.weight` |
| Incorrect detections | RGB/BGR, resize/padding, normalization, tensor layout, calibration and postprocessing |
| Still images work but video stalls | Measure capture, preprocessing, inference, postprocessing, copies and display separately |
| Cannot write `/vendor` | Partition policy and BSP integration; temporary-shell testing does not establish production APK permissions |
| APK reports `2 files found` | Check whether jniLibs and CMake IMPORTED targets both package the same `.so`; retain one packaging source for the Gradle configuration |
| Core number or core mask error | Separate conversion core count from runtime bitmask; match RK3572 single-core settings to the model |
| APK cannot load a library or logs `avc: denied` | Distinguish ABI/dependencies, linker namespace, device access and SELinux; inspect the actual process identity |

For example, only in the RKNN2 Python 3.10 environment, after confirming that CUDA is unnecessary and the project permits this version, an official CPU package can be selected as follows. This is not a universal reinstall instruction:

```bash
python -m pip install --force-reinstall torch==2.4.0 --index-url https://download.pytorch.org/whl/cpu
python -m pip check
```

See [PyTorch's official version instructions](https://pytorch.org/get-started/previous-versions/). Offline preparation requires all dependencies for the same architecture/Python version, models, calibration images and repository files. One copied wheel does not reproduce an environment.

[Android native-library packaging](https://developer.android.com/studio/projects/gradle-external-native-builds#jniLibs)

## 9. Turn the first model into a reproducible project

Keep board/carrier identity, OS image, Toolkit/Runtime/service/driver versions, repository commits, model and input checksums, preprocessing parameters, commands and outputs. Separate first-load time, warmed inference and end-to-end time; two FPS figures without these conditions are usually not directly comparable.

Choose the next project entry point: [CM5](https://www.armsom.org/cm5), [Sige5](https://www.armsom.org/sige5) or [Sige7](https://www.armsom.org/sige7). Continue reading [RKNN2 YOLOv5 and accuracy evaluation](/articles/rknn-v250-sdk-quickstart-yolov5/) and [RKNN3 platforms and software stack](/articles/rknn3-v120-platform-guide/).
