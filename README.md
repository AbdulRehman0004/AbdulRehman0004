<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Abdul Rehman. AI Engineer: efficient deep learning, computer vision and AI systems. Architecture, compression, runtime, hardware.">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/abdul-rehman-204ba41ab/"><img src="https://img.shields.io/badge/LinkedIn-0b5cad?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://scholar.google.com/citations?hl=en&user=Ey1L1DAAAAAJ"><img src="https://img.shields.io/badge/Google_Scholar-0b5cad?style=flat-square&logo=googlescholar&logoColor=white" alt="Google Scholar"></a>
  <a href="https://www.researchgate.net/profile/Abdul-Rehman-79/research"><img src="https://img.shields.io/badge/ResearchGate-0b5cad?style=flat-square&logo=researchgate&logoColor=white" alt="ResearchGate"></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/highlights-dark.svg">
  <img src="assets/highlights-light.svg" width="100%" alt="5 peer-reviewed publications. 2 first-author papers. 2.7 times smaller model after INT8 quantization. Edge deployment on Jetson and Hailo-8.">
</picture>

<br>

I'm an AI Engineer at **AidAll Inc.** in South Korea. I work on computer vision models and on getting them to run on real hardware: detection, segmentation and depth estimation, conversion through ONNX to TensorRT and Hailo-8, and integration into ROS 2 perception pipelines on NVIDIA Jetson.

I came to AI from embedded design (C/C++, Verilog, FPGA, DSP) and from master's research in medical image analysis, which led to five peer-reviewed publications. That path is why I care about the whole chain in the banner above: a model is only finished when it meets its accuracy, latency and memory budget on the target device.

> Most of my professional work is proprietary. The repositories here are personal projects, research code and study material.

## What I work with

<table>
<tr>
<td width="50%" valign="top">

**Deep Learning & Computer Vision**

Object detection · semantic segmentation · depth estimation · CNN and vision transformer architectures · self-supervised learning · medical image classification

</td>
<td width="50%" valign="top">

**Model Optimization & Deployment**

ONNX export · TensorRT · Hailo-8 Dataflow Compiler · post-training INT8 quantization · compact architecture design

</td>
</tr>
<tr>
<td width="50%" valign="top">

**AI Systems & Embedded Engineering**

NVIDIA Jetson · ROS 2 perception integration · C/C++ · FPGA and Verilog · digital signal processing

</td>
<td width="50%" valign="top">

**Applied LLMs & Intelligent Systems**

Transformer and GPT fundamentals · RAG · tool-calling agents · MCP servers · structured outputs · rule-based evaluation

</td>
</tr>
</table>

`Python` `PyTorch` `C/C++` `ONNX Runtime` `TensorRT` `Hailo DFC` `ROS 2` `MATLAB` `Verilog`

## Featured work

<table>
<tr>
<td width="50%" valign="top">

### [Compact CNN with INT8 quantization](https://github.com/AbdulRehman0004/assignment_work)

A CIFAR-10 classifier designed to fit under 500 KB: a depthwise-separable CNN with 110,290 parameters, exported to ONNX and quantized with ONNX Runtime.

| | FP32 | INT8 static |
|---|---|---|
| ONNX size | 431 KB | **157 KB** |
| Accuracy (reported) | 89.23% | 89.15% |

`PyTorch` `ONNX Runtime` `QDQ per-channel`

</td>
<td width="50%" valign="top">

### [Custom YOLOv8 to Hailo-8](https://github.com/AbdulRehman0004/Efficient-AI-Deployment)

Custom Ultralytics YOLOv8 models do not convert with the stock Hailo Model Zoo settings. This guide and its scripts cover the three compiler stages:

1. ONNX parsing with explicit detection-head end nodes
2. Calibration with fused NMS post-processing
3. Compilation to `.hef`

A conversion guide; benchmarks are not included yet.

`ONNX` `Hailo DFC` `YOLOv8`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [ResGLPyramid and research code](https://github.com/AbdulRehman0004/AI-Research)

Early Alzheimer's disease diagnosis from 18F-FDG PET. A hybrid CNN-transformer network combining depthwise-separable convolutions, MobileViT-style blocks and global-local attention.

Model definition for my first-author *IEEE Access* paper; results are reported in the paper. The repository also holds summaries of my other publications.

`PyTorch` `Medical imaging` `Hybrid CNN-ViT`

</td>
<td width="50%" valign="top">

### [Build Your GPT](https://github.com/AbdulRehman0004/NLP/tree/main/Build_your_GPT)

An educational implementation of tokenization, self-attention, transformer blocks and a small GPT in PyTorch, written as notebooks while studying Sebastian Raschka's *Build a Large Language Model (From Scratch)*.

Study material rather than a trained model.

`PyTorch` `Transformers` `Notebooks`

</td>
</tr>
</table>

## Research and publications

Peer-reviewed work in medical imaging, signal classification and efficient network design. Citation data is kept current on [Google Scholar](https://scholar.google.com/citations?hl=en&user=Ey1L1DAAAAAJ).

| Year | Paper | Venue |
|---|---|---|
| 2024 | [Early Diagnosis of Alzheimer's Disease Using 18F-FDG PET With Soften Latent Representation](https://doi.org/10.1109/ACCESS.2024.3418508) (first author) | IEEE Access |
| 2022 | [Computer-aided diagnosis of COVID-19 disease from chest X-ray images integrating deep feature extraction](https://doi.org/10.1111/exsy.12919) | Expert Systems |

<details>
<summary>Conference papers (3)</summary>
<br>

| Year | Paper | Venue |
|---|---|---|
| 2021 | [Cucumber Leaf Disease Classification using Local Tri-directional Patterns and Haralick Features](https://doi.org/10.1109/ICAI52203.2021.9445237) (first author) | ICAI |
| 2021 | [Automatic Classification of Modulation Schemes under Blind Scenario](https://doi.org/10.1109/ICAI52203.2021.9445234) | ICAI |
| 2020 | [Classification of Coronary Artery Diseases using Electrocardiogram Signals](https://doi.org/10.1109/ICETST49965.2020.9080694) | ICETST |

</details>

## Currently exploring

Study and experiment topics, not completed work. I publish experiments here once they are reproducible.

| Now | Next |
|---|---|
| **Structured neural network pruning** | ROS 2 and AI pipeline integration → deployment optimization (ONNX, TensorRT, Hailo-8) → LLM and VLM inference → GPU computing with CUDA |

## Applied AI and intelligent systems

| Project | What it is |
|---|---|
| [shopify-ai-content-engine](https://github.com/AbdulRehman0004/shopify-ai-content-engine) | An n8n content pipeline with strict JSON-schema outputs, a Python evaluation harness that runs in CI, and an MCP server |
| [AI-Applications](https://github.com/AbdulRehman0004/AI-Applications) | Prototypes of a LangGraph tool-calling assistant and a LlamaIndex + ChromaDB RAG app |
| [agency-os-n8n](https://github.com/AbdulRehman0004/agency-os-n8n) | A reference design of nine n8n workflows with validation, retry and human-approval conventions |

## Technical writing

- [Converting a custom YOLOv8 model for Hailo-8](https://github.com/AbdulRehman0004/Efficient-AI-Deployment/blob/main/cookbooks/hailo-yolov8-custom-conversion/tutorial.md)
- [Build Your GPT notebooks](https://github.com/AbdulRehman0004/NLP/tree/main/Build_your_GPT)

<p align="center">
  <a href="https://www.linkedin.com/in/abdul-rehman-204ba41ab/">LinkedIn</a> ·
  <a href="https://scholar.google.com/citations?hl=en&user=Ey1L1DAAAAAJ">Google Scholar</a> ·
  <a href="https://github.com/AbdulRehman0004?tab=repositories">All repositories</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <img src="assets/footer-light.svg" width="100%" alt="Architecture, compression, runtime, hardware">
</picture>
