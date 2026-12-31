---
title: "A Vision Sprint on the Zenbook: YOLOv10 to YOLO26 and RF-DETR on Arc 140V"
date: 2026-12-31
draft: false
author: "Aohan He"
description: "Eight training and inference runs in one week on an Intel Arc 140V laptop GPU: road-sign detection, pothole and brain-tumor segmentation, chest X-ray classification, and native XPU inference for RF-DETR."
tags: ["machine-vision", "yolo", "pytorch", "intel-arc", "xpu"]
ShowToc: true
TocOpen: false
---

Between 24 and 31 December 2026 I ran a small vision sprint on my Asus Zenbook S 14 Air — Intel Core Ultra 7 258V, Arc 140V integrated GPU (16 GB shared), 32 GB RAM. No NVIDIA card, no cloud GPU. The question I wanted to answer was simple: how far does native PyTorch XPU actually get you for training modern detection and segmentation models on a thin laptop?

Short answer: further than I expected. Eight runs later, the main limits were data quality and one Triton JIT trap, not the hardware.

## Setup

- torch 2.16.0+xpu, Python 3.11.18, uv-managed virtual environments
- Ultralytics 8.4.262 from 27 December onward, held there for comparability
- `device=xpu:0` for training, `amp=True` unless noted
- YOLOv10 needed a small patch to its `select_device` to accept XPU; YOLO11 and YOLO26 worked natively

## Results

| Date | Run | Task / data | Config | Result (best.pt, val) | Inference |
|---|---|---|---|---|---|
| 25 Dec | yolov10m road-sign | detect, 701 train / 87 val, 4 classes | imgsz=640, batch=8, amp=False | mAP50 **0.901** / mAP50-95 **0.710** at epoch ~22–24 | — |
| 27 Dec | yolo11l road-sign | detect, same data | imgsz=640, batch=8, epochs=50, amp=True, 1.737 h | mAP50 **0.938** / mAP50-95 **0.789** | 62.3 ms/img |
| 27–28 Dec | yolo11l-seg pothole | segment, 2,583 train / 246 val, 1 class | imgsz=640, batch=8, epochs=50, amp=True, 7.093 h | Mask mAP50 **0.805** / mAP50-95 **0.502** | 61.3 ms/img |
| 29 Dec | yolo11l-cls chest X-ray | classify, 5,521 train / 688 val / 693 test, 3 classes | imgsz=224, batch=24, epochs=30, amp=True | top1 **0.956** at epoch 30 | 5.0 ms/img |
| 30 Dec | yolo26l road-sign probe | detect, same road-sign data | imgsz=640, batch=8, epochs=3, amp=True | epoch 3: mAP50 **0.875** / mAP50-95 **0.684** | 36.3 ms at 640×480 |
| 30 Dec | yolo26l road-sign full | detect, same road-sign data | imgsz=640, batch=8, epochs=50, amp=True, 1.946 h | mAP50 **0.976** / mAP50-95 **0.856** | 59.0 ms/img |
| 30 Dec | RFDETRSegMedium | segment, COCO pretrained | device='xpu', FP16, compile=False, 432×432 input | 5 detections with masks on the test image | **27 ms/img** |
| 30–31 Dec | yolo26l-seg brain tumor | segment, 4,793 images 512×512, 3 classes, val 479 / 501 instances | imgsz=512 (native), batch=8, epochs=50, amp=True, 7.449 h | Mask mAP50 **0.924** / mAP50-95 **0.667** | 32.7 ms/img |

A few readings from the table:

- **YOLO26 is a real step up on the same data.** On road signs it went from yolo11l's 0.938 / 0.789 to 0.976 / 0.856, and the weak Trafficlight class jumped from mAP50 0.829 (recall 0.599) to 0.955 (recall 0.944). The 3-epoch probe already showed this: 0.875 / 0.684 versus yolo11l's probe at 0.755 / 0.539.
- **Mask quality follows boundary definition.** Brain-tumor segmentation reached Mask mAP50-95 0.667; pothole segmentation only 0.502. Tumors in MRI have better-defined edges than potholes in road photos, and the metric knows it.
- **The remaining weak class is Glioma**: Mask 0.880 / 0.533 with recall 0.796, versus Meningioma at 0.951 / 0.798 and Pituitary at 0.943 / 0.669. High precision (0.924) with lagging recall means the model is conservative on diffuse boundaries — not a class-imbalance problem, since the val counts are similar.

## What the week actually proved

### 1. Native XPU training and inference are real on Arc 140V

YOLO11, YOLO26 and RF-DETR all ran without CUDA, OpenVINO export, or a porting project. RF-DETR-Seg-Medium at 27 ms/img in FP16 was the pleasant surprise: I had assumed Intel GPU support meant an OpenVINO detour. Native XPU *training* for RF-DETR is still untested — that needs a COCO-format dataset and a backward pass through deformable attention, which is a separate experiment.

### 2. `amp=True` is free speed on XPU

In the YOLO11 probe, AMP made epochs ~21% faster and cut GPU memory from 6.9G to 3.64G, with no accuracy cost (epoch-3 mAP50 0.755 vs 0.748 without). There is no reason to train in FP32 on this hardware.

### 3. Batch=8 segmentation hits a Triton JIT trap

Twice — pothole and brain tumor — training crashed in `backward()`:

```text
RuntimeError: Failed to find C compiler. Please specify via CC environment variable
```

The cause is torch 2.16's native Triton `bmm_outer_product` kernel trying to JIT-compile on a shape that only appears at batch=8 segmentation. Batch=4 never triggered it. The fix is one environment variable per PowerShell session:

```powershell
$env:TORCH_DISABLE_NATIVE_JIT="1"
```

This forces the eager path. Installing MSVC Build Tools would also work, but several gigabytes of compiler to satisfy one kernel is a bad trade.

### 4. Train at native resolution

The brain-tumor images are 512×512. Training at imgsz=512 instead of the default 640 saved roughly 36% of the compute for zero information loss — upscaling to 640 only interpolates. Check your image size before accepting the default.

### 5. Probe first, one variable at a time

Every full run was preceded by a 3-epoch probe. The probes predicted epoch time, GPU memory and the mAP trajectory well enough to commit overnight runs (7+ hours for the two segmentation jobs) with no surprises. The AMP decision and the batch=8 memory check both came from probes, not guesses.

### 6. Timing hygiene matters

My first RF-DETR measurement said 1,922 ms/img. The model was re-downloading the test image from a URL on every `predict()` call. With a local image and warmup runs, the same model measured 27 ms. Benchmark inference with local inputs, after warmup, or you are benchmarking your network.

## What's next

- OpenVINO FP16 export of the yolo26l road-sign model, to see what the Intel stack gives back over the raw 59.0 ms.
- An RF-DETR XPU training test on a COCO-format dataset.
- Chest X-ray: validate on the held-out test split and check per-class confusion before judging the 0.956 ceiling.
- Glioma: inspect the validation predictions to decide whether the lever is more data and augmentation, or just the confidence threshold.

The broader lesson for me: integrated GPUs have quietly crossed the line from "inference only" to "train small models overnight." For learning, prototyping, and datasets in the low thousands of images, a Lunar Lake laptop is now a complete vision workstation — as long as you probe first and keep one eye on the Triton trap.

This sprint ran alongside the Udemy course *YOLO26 & The Legacy: 6 in 1 YOLO Masterclass 2026* (16.5 hours), which I completed on 31 December 2026 — [certificate](https://ude.my/UC-92134469-2c78-4596-8bab-88fca7f02679/). The course supplied the exercises; the Zenbook supplied the evidence.
