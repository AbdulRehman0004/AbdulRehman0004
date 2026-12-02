<img src="assets/header.svg" width="100%" alt="Terminal window introducing Abdul Rehman, AI/ML Engineer at AidAll Inc., South Korea. Focus: computer vision, inference optimization and AI systems. Pipeline: architecture, compression, runtime, hardware.">

## About

I'm an AI/ML Engineer at **AidAll Inc.** in South Korea. I work on computer vision models and on getting them to run on real hardware: detection, segmentation and depth estimation, conversion through ONNX to TensorRT and Hailo-8, and integration into ROS 2 perception pipelines on NVIDIA Jetson.

I have worked with AI since my undergraduate studies, starting with machine learning for signal and image classification and continuing through master's research in deep learning for image analysis and efficient network design. My embedded engineering background (C/C++, Verilog, FPGA, DSP) adds the hardware side, so I work across the whole pipeline in the terminal above: a model is finished when it meets its accuracy, latency and memory budget on the target device.

> Most of my professional work is proprietary. The repositories here are personal projects, research code and study material.

## Expertise

<sub>Expand an area for details and links to examples.</sub>

<details>
<summary>👁️ <b>Computer vision</b> — detection, segmentation, depth estimation</summary>
<br>

Object detection · semantic segmentation · depth estimation · image classification · CNN and vision-transformer architectures · self-supervised learning · PyTorch

**See it in:** [ResGLPyramid](https://github.com/AbdulRehman0004/AI-Research) · [2026 depth-estimation paper](https://doi.org/10.1109/ACCESS.2025.3650345)

</details>

<details>
<summary>🗜️ <b>Optimization</b> — INT8 quantization, compact networks</summary>
<br>

Post-training INT8 quantization (static, dynamic, QDQ per-channel) · compact architecture design · ONNX export

**See it in:** [Compact CNN with INT8 quantization](https://github.com/AbdulRehman0004/compact-cnn-int8-quantization)

</details>

<details>
<summary>🚀 <b>Deployment</b> — TensorRT, Hailo-8, Jetson, ROS 2</summary>
<br>

ONNX Runtime · TensorRT · Hailo Dataflow Compiler (`.hef`) · NVIDIA Jetson · Hailo-8 · ROS 2 perception integration

**See it in:** [Custom YOLOv8 to Hailo-8](https://github.com/AbdulRehman0004/Efficient-AI-Deployment)

</details>

<details>
<summary>🔌 <b>Embedded &amp; languages</b> — C/C++, FPGA, DSP</summary>
<br>

Python · C/C++ · MATLAB · FPGA and Verilog · digital signal processing

</details>

<details>
<summary>🤖 <b>Applied LLMs</b> — RAG, agents, MCP servers</summary>
<br>

RAG · tool-calling agents · MCP servers · structured outputs · rule-based evaluation in CI · transformer internals (GPT from scratch)

**See it in:** [shopify-ai-content-engine](https://github.com/AbdulRehman0004/shopify-ai-content-engine) · [AI-Applications](https://github.com/AbdulRehman0004/AI-Applications) · [Build Your GPT](https://github.com/AbdulRehman0004/NLP/tree/main/Build_your_GPT)

</details>

## Featured work

### 🗜️ [Compact CNN with INT8 quantization](https://github.com/AbdulRehman0004/compact-cnn-int8-quantization)

**A CIFAR-10 classifier that shrinks to 157 KB with INT8 quantization and loses only 0.08 points of accuracy.**

| 📦 Model size | 🎯 Test accuracy | ⚡ CPU inference |
|:---:|:---:|:---:|
| **157 KB**<br><sub>from 431 KB</sub> | **89.15%**<br><sub>from 89.23%</sub> | **1.6× faster**<br><sub>26.0 → 15.9 ms per batch</sub> |

<details>
<summary><b>How it works</b></summary>
<br>

A depthwise-separable CNN with 110,290 parameters, designed to fit under 500 KB. It is exported to ONNX and quantized to INT8 with ONNX Runtime (static, QDQ per-channel). Inference time is per batch of 128, measured with ONNX Runtime on an Apple M2 CPU.

</details>

`PyTorch` `ONNX Runtime` `QDQ per-channel`

### 🚀 [Custom YOLOv8 to Hailo-8](https://github.com/AbdulRehman0004/Efficient-AI-Deployment)

**Converts a custom-trained YOLOv8 into a Hailo-8 `.hef` when the stock Hailo Model Zoo settings don't apply.**

`ONNX` ➜ **parse** ➜ **calibrate** ➜ **compile** ➜ `.hef`

<details>
<summary><b>Why the stock settings fail, and the fix</b></summary>
<br>

Ultralytics YOLOv8 runs box decoding and NMS after the detection head. The Hailo Model Zoo knows which nodes to expose for its standard models, but once the architecture or layer names change, those defaults stop matching. The guide and its scripts handle each compiler stage explicitly:

1. ONNX parsing with explicit detection-head end nodes
2. Calibration with fused NMS post-processing
3. Compilation to `.hef`

</details>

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

### 🧠 [ResGLPyramid and research code](https://github.com/AbdulRehman0004/AI-Research)

**A hybrid CNN-transformer that classifies 18F-FDG PET brain scans as Alzheimer's disease, mild cognitive impairment or normal: the model from my 2024 IEEE Access paper.**

<details>
<summary><b>Architecture</b></summary>
<br>

<img src="https://raw.githubusercontent.com/AbdulRehman0004/AI-Research/main/Deep-Learning/ResGLPyramid/Model%20Overview.png" width="100%" alt="ResGLPyramid architecture: a convolution stem, three stages of tri-convolution transformer modules, and a global-local attention module">

Depthwise-separable convolutions, MobileViT-style blocks and global-local attention. The repository holds the model definition (results are in the [paper](https://doi.org/10.1109/ACCESS.2024.3418508)) and summaries of my other publications.

</details>

`PyTorch` `Image classification` `Hybrid CNN-ViT`

### 🤖 [Build Your GPT](https://github.com/AbdulRehman0004/NLP/tree/main/Build_your_GPT)

**A small GPT implemented step by step in PyTorch notebooks**, written while working through Sebastian Raschka's *Build a Large Language Model (From Scratch)*.

tokenization ➜ self-attention ➜ transformer blocks ➜ GPT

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
