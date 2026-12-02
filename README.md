# Abdul Rehman

**AI Engineer — Efficient Deep Learning, Computer Vision & AI Systems**

AI Engineer at AidAll Inc., South Korea · [LinkedIn](https://www.linkedin.com/in/abdul-rehman-204ba41ab/) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=Ey1L1DAAAAAJ)

I work on computer vision models and on getting them to run on real hardware. At AidAll that means detection, segmentation and depth estimation models, conversion through ONNX to TensorRT and Hailo-8, and integration into ROS 2 perception pipelines on NVIDIA Jetson. Before that I was an embedded design engineer (C/C++, Verilog, FPGA, DSP), and my master's research in medical image analysis led to peer-reviewed publications.

My interest is the boundary between a network's architecture and the hardware and software it runs on: how design, compression and runtime choices affect accuracy, latency and memory.

Most of my professional work is proprietary. The repositories here are personal projects, research code and study material.

## Core technical expertise

| Area | Experience |
|---|---|
| Deep Learning & Computer Vision | Object detection, semantic segmentation, depth estimation, CNN and vision transformer architectures, self-supervised learning, medical image classification |
| Model Optimization & Deployment | ONNX export, TensorRT, Hailo-8 (Dataflow Compiler), post-training INT8 quantization, compact architecture design |
| AI Systems & Embedded Engineering | NVIDIA Jetson, ROS 2 perception integration, C/C++, FPGA and Verilog, digital signal processing |
| Applied LLMs & Intelligent Systems | Transformer and GPT fundamentals, RAG, tool-calling agents, MCP servers, structured outputs, rule-based evaluation |

Languages: Python, C/C++, MATLAB, Verilog.

## Featured work

### [Compact CNN with INT8 quantization](https://github.com/AbdulRehman0004/assignment_work)
**Problem.** Fit a CIFAR-10 classifier under 500 KB and compare runtimes and precisions.
**Approach.** A depthwise-separable CNN with 110,290 parameters, trained in PyTorch, exported to ONNX, then quantized with ONNX Runtime (static QDQ per-channel, and dynamic).
**Result.** ONNX model size 431 KB in FP32 and 157 KB in static INT8. Reported accuracy 89.23% (FP32) and 89.15% (INT8 static). Latency and method details are in the repository.

### [Custom YOLOv8 to Hailo-8](https://github.com/AbdulRehman0004/Efficient-AI-Deployment)
**Problem.** Custom Ultralytics YOLOv8 models do not convert with the stock Hailo Model Zoo settings.
**Approach.** Scripts and a written guide for the three Dataflow Compiler stages: ONNX parsing with explicit detection-head end nodes, calibration with fused NMS, and `.hef` compilation.
**Status.** A conversion guide. Accuracy and throughput benchmarks are not included yet.

### [ResGLPyramid and research code](https://github.com/AbdulRehman0004/AI-Research)
**Problem.** Early Alzheimer's disease diagnosis from 18F-FDG PET images.
**Approach.** A hybrid CNN-transformer network combining depthwise-separable convolutions, MobileViT-style blocks and global-local attention.
**Evidence.** Model definition for the first-author IEEE Access paper below; results are reported in the paper. The repository also holds summaries and partial code for my other publications.

### [Build Your GPT](https://github.com/AbdulRehman0004/NLP/tree/main/Build_your_GPT)
An educational implementation of tokenization, self-attention, transformer blocks and a small GPT in PyTorch, written as notebooks while studying Sebastian Raschka's *Build a Large Language Model (From Scratch)*.

## Research and publications

Peer-reviewed work in medical imaging, signal classification and efficient network design. Current citation data is on [Google Scholar](https://scholar.google.com/citations?hl=en&user=Ey1L1DAAAAAJ).

- A. Rehman, M.-K. Yi, A. Majeed, S. O. Hwang. "Early Diagnosis of Alzheimer's Disease Using 18F-FDG PET With Soften Latent Representation." *IEEE Access*, 2024. [doi:10.1109/ACCESS.2024.3418508](https://doi.org/10.1109/ACCESS.2024.3418508)
- S. Aziz, M. U. Khan, A. Rehman, Z. Tariq, K. Iqtidar. "Computer-aided diagnosis of COVID-19 disease from chest X-ray images integrating deep feature extraction." *Expert Systems*, 2022. [doi:10.1111/exsy.12919](https://doi.org/10.1111/exsy.12919)
- A. Rehman, Z. Tariq, S. Memon, A. Zaib, M. U. Khan, S. Aziz. "Cucumber Leaf Disease Classification using Local Tri-directional Patterns and Haralick Features." *ICAI 2021*. [doi:10.1109/ICAI52203.2021.9445237](https://doi.org/10.1109/ICAI52203.2021.9445237)
- Z. Tariq, A. Rehman, T. Aslam, M. U. Khan, S. Aziz, S. Z. H. Naqvi. "Automatic Classification of Modulation Schemes under Blind Scenario." *ICAI 2021*. [doi:10.1109/ICAI52203.2021.9445234](https://doi.org/10.1109/ICAI52203.2021.9445234)
- M. U. Khan, S. Aziz, S. Z. H. Naqvi, A. Rehman. "Classification of Coronary Artery Diseases using Electrocardiogram Signals." *ICETST 2020*. [doi:10.1109/ICETST49965.2020.9080694](https://doi.org/10.1109/ICETST49965.2020.9080694)

## Currently exploring

These are study and experiment topics, not completed work.

- **Now:** structured neural network pruning.
- **Next:** ROS 2 and AI pipeline integration, deployment optimization with ONNX, TensorRT and Hailo-8, LLM and VLM inference, GPU computing with CUDA.

I will publish experiments here when they are reproducible.

## Applied AI and intelligent systems

- [shopify-ai-content-engine](https://github.com/AbdulRehman0004/shopify-ai-content-engine): an n8n content pipeline using strict JSON-schema outputs, with a Python evaluation harness that runs in CI and an MCP server.
- [AI-Applications](https://github.com/AbdulRehman0004/AI-Applications): prototypes of a LangGraph tool-calling assistant and a LlamaIndex + ChromaDB RAG app.
- [agency-os-n8n](https://github.com/AbdulRehman0004/agency-os-n8n): a reference design of nine n8n workflows with validation, retry and human-approval conventions.

## Technical writing

- [Converting a custom YOLOv8 model for Hailo-8](https://github.com/AbdulRehman0004/Efficient-AI-Deployment/blob/main/cookbooks/hailo-yolov8-custom-conversion/tutorial.md)
- [Build Your GPT notebooks](https://github.com/AbdulRehman0004/NLP/tree/main/Build_your_GPT)

## Links

[LinkedIn](https://www.linkedin.com/in/abdul-rehman-204ba41ab/) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=Ey1L1DAAAAAJ) · [ResearchGate](https://www.researchgate.net/profile/Abdul-Rehman-79/research) · [Repositories](https://github.com/AbdulRehman0004?tab=repositories)
