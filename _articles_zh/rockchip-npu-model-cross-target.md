---
title: RK3588 模型能直接放到 RK3576 吗？Rockchip 跨芯片交付的验证方法
description: 同为 RKNN 工具支持的平台，仍要核对编译目标和运行时约束。
excerpt: 同为 RKNN 工具支持的平台，仍要核对编译目标和运行时约束。把 ONNX、校准样本和转换脚本作为源资产，为各目标保存明确的转换结果。这样 Sige7 上通过的检测模型，才能有条理地移植到 Sige5。
translation_key: rockchip-npu-model-cross-target
slug: rockchip-npu-model-cross-target
lang: zh
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

把 ONNX、校准样本和转换脚本作为源资产，为各目标保存明确的转换结果。这样 Sige7 上通过的检测模型，才能有条理地移植到 Sige5。

## 保留相同的比较起点

先冻结原模型校验值、输入张量含义和一组覆盖正常与边界场景的图像。在两条转换配置中明确设置目标平台，保存算子或精度相关的告警。不要仅通过修改文件名标注目标芯片。

## 比对哪一层开始变化

依次对照原框架输出、转换后的输出和板端输出。若输入数据已经因颜色顺序或缩放策略发生变化，先统一输入。判断分类可比较前几名和置信度。判断检测还要看框的位置及后处理阈值。

## 让部署能查出误配

在应用配置中保存目标板标识与模型摘要，在加载阶段记录实际选中的文件。回归报告按板型列出正确率、耗时分布和未通过样本，避免把单个示例“有框”当作跨平台完成。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## 相关问题

- [Rockchip RKNN 移交给现场时，怎样让模型、运行库和镜像对得上？](/zh/articles/rockchip-rknn-host-runtime-manifest/)
- [Rockchip NPU 分类结果总是偏向同一类？用一张色块图检查输入](/zh/articles/rockchip-rknn-rgb-bgr-probe/)
