<img src="assets/header.svg" width="100%" alt="Terminal window introducing Abdul Rehman, AI/ML Engineer at AidAll Inc., South Korea. Focus: computer vision, inference optimization and AI systems. Pipeline: architecture, compression, runtime, hardware.">

## About

I'm an AI/ML Engineer at **AidAll Inc.** in South Korea. I work on computer vision models and on getting them to run on real hardware: detection, segmentation and depth estimation, conversion through ONNX to TensorRT and Hailo-8, and integration into ROS 2 perception pipelines on NVIDIA Jetson.

I have worked with AI since my undergraduate studies, starting with machine learning for signal and image classification and continuing through master's research in deep learning for image analysis and efficient network design. My embedded engineering background (C/C++, Verilog, FPGA, DSP) adds the hardware side, so I work across the whole pipeline in the terminal above: a model is finished when it meets its accuracy, latency and memory budget on the target device.

> Most of my professional work is proprietary. The repositories here are personal projects, research code and study material.

## Expertise

**Computer vision** — object detection · semantic segmentation · depth estimation · image classification · CNN and vision-transformer architectures · self-supervised learning · PyTorch

**Optimization** — post-training INT8 quantization (static, dynamic, QDQ per-channel) · compact architecture design · ONNX export

**Deployment** — ONNX Runtime · TensorRT · Hailo Dataflow Compiler (`.hef`) · NVIDIA Jetson · Hailo-8 · ROS 2 perception integration

**Embedded & languages** — Python · C/C++ · MATLAB · FPGA and Verilog · digital signal processing

**Applied LLMs** — RAG · tool-calling agents · MCP servers · structured outputs · rule-based evaluation in CI · transformer internals (GPT from scratch)

## Featured work

### [Compact CNN with INT8 quantization](https://github.com/AbdulRehman0004/compact-cnn-int8-quantization)

A CIFAR-10 classifier designed to fit under 500 KB: a depthwise-separable CNN with 110,290 parameters, exported to ONNX and quantized with ONNX Runtime.

| | FP32 (ONNX) | INT8 static |
|---|---|---|
| Model size | 431 KB | **157 KB** |
| Test accuracy | 89.23% | 89.15% |
| Inference time (batch of 128, CPU) | 26.0 ms | **15.9 ms** |

<sub>Inference time measured with ONNX Runtime on an Apple M2 CPU.</sub>

`PyTorch` `ONNX Runtime` `QDQ per-channel`

### [Custom YOLOv8 to Hailo-8](https://github.com/AbdulRehman0004/Efficient-AI-Deployment)

Custom Ultralytics YOLOv8 models do not convert with the stock Hailo Model Zoo settings. This guide and its scripts cover the three compiler stages:

1. ONNX parsing with explicit detection-head end nodes
2. Calibration with fused NMS post-processing
3. Compilation to `.hef`

A step-by-step conversion guide with ready-to-use scripts.

<!--
On-device results. Fill in your own measurements, then delete this comment's
first and last lines so the table shows on the page. Use "–" where a metric
does not apply.

| | FP32 (ONNX) | INT8 on Hailo-8 (`.hef`) |
|---|---|---|
| mAP@0.5:0.95 |  |  |
| Throughput (FPS) |  |  |
| Model size |  |  |

<sub>Model, dataset and test setup: </sub>
-->

`ONNX` `Hailo DFC` `YOLOv8`

### [ResGLPyramid and research code](https://github.com/AbdulRehman0004/AI-Research)

A hybrid CNN-transformer network for PET image classification, combining depthwise-separable convolutions, MobileViT-style blocks and global-local attention.

Model definition for my 2024 *IEEE Access* paper on early diagnosis of Alzheimer's disease from 18F-FDG PET; results are reported in the [paper](https://doi.org/10.1109/ACCESS.2024.3418508). The repository also holds summaries of my other publications.

`PyTorch` `Image classification` `Hybrid CNN-ViT`

### [Build Your GPT](https://github.com/AbdulRehman0004/NLP/tree/main/Build_your_GPT)

An educational implementation of tokenization, self-attention, transformer blocks and a small GPT in PyTorch, written as notebooks while studying Sebastian Raschka's *Build a Large Language Model (From Scratch)*.

Notebooks that build each component step by step.

`PyTorch` `Transformers` `Notebooks`

## Publications

Published work in image classification, depth estimation, signal classification and efficient network design. Citation data is kept current on [Google Scholar](https://scholar.google.com/citations?hl=en&user=Ey1L1DAAAAAJ).

| Year | Paper | Venue |
|---|---|---|
| 2026 | [Variational Depth Estimation for Endoscopic Images: A Lightweight Unsupervised Learning Approach](https://doi.org/10.1109/ACCESS.2025.3650345) | IEEE Access |
| 2024 | [Early Diagnosis of Alzheimer's Disease Using 18F-FDG PET With Soften Latent Representation](https://doi.org/10.1109/ACCESS.2024.3418508) | IEEE Access |
| 2022 | [Computer-aided diagnosis of COVID-19 disease from chest X-ray images integrating deep feature extraction](https://doi.org/10.1111/exsy.12919) | Expert Systems |

<details>
<summary>Conference papers (4)</summary>
<br>

| Year | Paper | Venue |
|---|---|---|
| 2021 | [Transfer learning-based method for detection of COVID-19 using X-Ray Images](https://doi.org/10.1109/ICRAI54018.2021.9651463) | ICRAI |
| 2021 | [Cucumber Leaf Disease Classification using Local Tri-directional Patterns and Haralick Features](https://doi.org/10.1109/ICAI52203.2021.9445237) | ICAI |
| 2021 | [Automatic Classification of Modulation Schemes under Blind Scenario](https://doi.org/10.1109/ICAI52203.2021.9445234) | ICAI |
| 2020 | [Classification of Coronary Artery Diseases using Electrocardiogram Signals](https://doi.org/10.1109/ICETST49965.2020.9080694) | ICETST |

</details>

## Applied AI

| Project | What it is |
|---|---|
| [shopify-ai-content-engine](https://github.com/AbdulRehman0004/shopify-ai-content-engine) | An n8n content pipeline with strict JSON-schema outputs, a Python evaluation harness that runs in CI, and an MCP server |
| [AI-Applications](https://github.com/AbdulRehman0004/AI-Applications) | Prototypes of a LangGraph tool-calling assistant and a LlamaIndex + ChromaDB RAG app |
| [agency-os-n8n](https://github.com/AbdulRehman0004/agency-os-n8n) | A reference design of nine n8n workflows with validation, retry and human-approval conventions |

<p align="center">
  <a href="https://www.linkedin.com/in/abdul-rehman-204ba41ab/">LinkedIn</a> ·
  <a href="https://scholar.google.com/citations?hl=en&user=Ey1L1DAAAAAJ">Google Scholar</a> ·
  <a href="https://github.com/AbdulRehman0004?tab=repositories">All repositories</a>
</p>

<img src="assets/footer.svg" width="100%" alt="End of profile">
