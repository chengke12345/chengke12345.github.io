---
title: Technical Blogs
---

# LLM
<details class="home-dropdown">
<summary>生成式人工智能基础</summary>

1. [[LLM/LeeHY-Generative-AI/1-生成式人工智能基本原理/生成式人工智能(Generative AI)基本原理]]
附1.1-[[LLM/LeeHY-Generative-AI/1.1-附-PyTorch Tutorial/PyTorch Tutorial]]
2. [[LLM/LeeHY-Generative-AI/2-Context Engineering 上下文工程/Context Engineering]]
附2.1-[[LLM/LeeHY-Generative-AI/2.1-附-AI Agent/AI Agent]]
3. [[LLM/LeeHY-Generative-AI/3-解剖大型语言模型/解剖大型语言模型(self-attention · FFN · Neuron)]]
附3.1-[[LLM/LeeHY-Generative-AI/3.1-附-AI脑科学-语言模型内部工作原理/AI脑科学-语言模型内部工作原理]]
附3.2-[[LLM/LeeHY-Generative-AI/3.2-附-Transformer和竞争者们/Transformer的时代要结束了吗？Transformer的竞争者(RNN与self-attention)]]
4. [[LLM/LeeHY-Generative-AI/4-生成式人工智能的能力检定/生成式人工智能的能力检定]]
5. [[LLM/LeeHY-Generative-AI/5-机器学习和深度学习基本概念/机器学习和深度学习基本概念]]
</details>

<details class="home-dropdown">
<summary>大模型推理</summary>

1. [[LLM/大模型推理/LLM 推理流程简述/LLM 推理流程]]
2. [[LLM/大模型推理/MHA Multi-Head-Attention/MHA Multi-Head-Attention 多头注意力机制]]
3. [[LLM/大模型推理/Preemption 抢占]]
4. [[LLM/大模型推理/KV Cache 显存指标说明]]
</details>

---

# vLLM
<details class="home-dropdown">
<summary>vLLM 入门简介</summary>

1. [[vLLM/vLLM 入门简介/1-推理框架概述]]
2. [[vLLM/vLLM 入门简介/2-Paged Attention & Continuous Batching 简介]]
3. [[vLLM/vLLM 入门简介/3-vLLM 简明部署方法]]
</details>

<details class="home-dropdown">
<summary>vLLM 框架中的算子</summary>

1. [[vLLM/vLLM_optrs/Turing架构sm_75约束分析]]
2. [[vLLM/vLLM_optrs/vLLM backend算子选择]]
3. [[vLLM/vLLM_optrs/xFormers]]
</details>

<details class="home-dropdown"> 
<summary>vLLM 机制详解</summary>

1. [[vLLM/vLLM_Topics/GPU并行策略分析(PP_vs_TP)]]
2. [[vLLM/vLLM_Topics/PP & Continuous Batching/PP & Continuous Batching]]
3. [[vLLM/vLLM_Topics/TP & All-Reduce/TP & All-Reduce]]
4. [[vLLM/vLLM_Topics/vLLM引擎-V0与V1]]
5. [[vLLM/vLLM_Topics/vLLM 上下文限制(max-model-len), 并发限制(max-num-seqs), 单轮批处理限制(max-num-batched-tokens)]]
6. [[vLLM/vLLM_Topics/Locust 压力测试]]
7. [[vLLM/vLLM_Topics/业务网关/业务网关与业务分流]]
</details>

<details class="home-dropdown">
<summary>生产化与可观测(Prometheus + DCGM + Grafana + Gradio)</summary>

1. [[vLLM/monitoring/Prometheus]]
2. [[vLLM/monitoring/DCGM & DCGM-Exporter]]
3. [[vLLM/monitoring/Grafana]]
4. [[vLLM/monitoring/Grafana-Dashboard 配置步骤]]
5. [[vLLM/monitoring/Prometheus+DCGM+Grafana]]
6. [[vLLM/monitoring/Gradio]]
</details>

---

# NVIDIA 产品架构体系 & AIDC 智算中心
<details class="home-dropdown">
<summary>NVIDIA 产品线与产品体系</summary>

1. [[NVIDIA产品架构体系与AIDC智算中心/NVIDIA GPU/NvLink & NvSwitch]]
2. [[NVIDIA产品架构体系与AIDC智算中心/NVIDIA GPU/NVIDIA GPU 产品形态 NVL, PCIe, SXM]]
3. [[NVIDIA产品架构体系与AIDC智算中心/NVIDIA GPU/NVIDIA GPU 产品架构体系]]
4. [[NVIDIA产品架构体系与AIDC智算中心/NVIDIA GPU/算力指标体系]]
</details>

<details class="home-dropdown">
<summary>组网技术</summary>

1. [[NVIDIA产品架构体系与AIDC智算中心/组网技术/组网技术]]
</details>

---

# CUDA
<details class="home-dropdown">
<summary>CUDA编程范式</summary>

1. [[CUDA/CUDA编程范式/GPU&CUDA系统生态环境]]
2. [[CUDA/CUDA编程范式/CPU体系架构概述]]
3. [[CUDA/CUDA编程范式/并行程序设计概述]]
4. [[CUDA/CUDA编程范式/GPU体系架构概述]]
5. [[CUDA/CUDA编程范式/CUDA-GPU 编程模型]]
6. [[CUDA/CUDA编程范式/CUDA 编程(一)]]
7. [[CUDA/CUDA编程范式/CUDA 编程(二)]]
8. [[CUDA/CUDA编程范式/CUDA 编程(三) 矩阵相乘GEMM]]
9. [[CUDA/CUDA编程范式/CUDA 程序基本优化(一) 并行规约 Parallel Reduction]]
10. [[CUDA/CUDA编程范式/CUDA 程序基本优化(二) Warp分割]]
11. [[CUDA/CUDA编程范式/CUDA 程序深入优化(三) 访存合并]]
12. [[CUDA/CUDA编程范式/CUDA 程序深入优化(四) Bank冲突 Bank Conflict]]
13. [[CUDA/CUDA编程范式/CUDA 程序深入优化(五) SM资源分割]]
14. [[CUDA/CUDA编程范式/CUDA 程序深入优化(六) 数据预读 Data Prefetching]]
15. [[CUDA/CUDA编程范式/专题一 GPU 线程层次结构]]
16. [[CUDA/CUDA编程范式/专题二 GPU 存储层次结构]]
17. [[CUDA/CUDA编程范式/专题三 线程层次与索引]]
</details>

<details class="home-dropdown">
<summary>算子Operator基础原理</summary>

1. [[CUDA/算子基础Operator/算子架构与原理/算子架构与原理]]
2. [[CUDA/算子基础Operator/算子 kernel 的 AOT 和 JIT 编译模式]]
3. [[CUDA/算子基础Operator/模型、框架与GPU架构适配性/模型、框架与GPU架构适配性]]
4. [[CUDA/算子基础Operator/vLLM attention backend]]
</details>

---

# Kubernetes
<details class="home-dropdown">
<summary>Kubernetes 核心技术</summary>

1. [[Kubernetes/K8S-WangYang/1-kubernetes 相关概念]]
2. [[Kubernetes/K8S-WangYang/2-kubernetes 组件]]
3. [[Kubernetes/K8S-WangYang/3-Pod 概念]]
4. [[Kubernetes/K8S-WangYang/4-RockyLinux环境配置]]
5. [[Kubernetes/K8S-WangYang/5-kubernetes网络]]
6. [[Kubernetes/K8S-WangYang/6-Calico]]
7. [[Kubernetes/K8S-WangYang/7-VXLAN · IPIP · BGP]]
8. [[Kubernetes/K8S-WangYang/8-安装 Kubernetes(配置步骤)]]
</details>

<details class="home-dropdown">
<summary>VMWare 虚拟机 </summary>

1. [[Kubernetes/VMWare虚拟机/VMWare虚拟网络与虚拟网卡]]
</details>

<details class="home-dropdown">
<summary> k8s相关的Docker技术</summary>

1. [[Kubernetes/Docker相关技术/Docker网络管理]]
</details>

<details class="home-dropdown">
<summary>k8s相关的网络基础</summary>

1. [[Kubernetes/数据链路层与IP层解析/数据链路层与IP层解析]]
</details>

---

# Hardware Analysis
<details class="home-dropdown">
<summary>ASUS Z270-A 主板分析</summary>

1. [[Hardware Analysis/ASUS Z270-A 主板分析/PCIe接口约束分析与架构设计]]
2. [[Hardware Analysis/ASUS Z270-A 主板分析/主板状态报告分析]]
</details>

---

# Linux
<details class="home-dropdown">
<summary>Linux 技术点</summary>

1. [[Linux Concepts/THP Transparent Huge Page]]
</details>

---

# Tools
<details class="home-dropdown">
<summary>HuggingFace</summary>

1. [[Tools/Hugging Face/HuggingFace]]
2. [[Tools/Hugging Face/HuggingFace 模型运行设备]]
</details>


<details class="home-dropdown">
<summary>Docker</summary>

- [[Tools/Docker/Docker 简介]]
- [[Tools/Docker/Dockerfile]]
- [[Tools/Docker/Docker使用步骤]]
- [[Tools/Docker/Docker的CS架构]]
- [[Tools/Docker/Docker image 镜像管理方式]]
- [[Tools/Docker/Docker 原理解析]]
- [[Tools/Docker/Docker Compose]]
- [[Tools/Docker/Nvidia-Container-Toolkit]]
- [[Tools/Docker/Nvidia-Container-Toolkit 安装步骤]]
</details>

<details class="home-dropdown">
<summary>Git/GitHub</summary>

1. [[Tools/Git-GitHub/Git & GitHub]]
2. [[Tools/Git-GitHub/GitHub Flow]]
3. [[Tools/Git-GitHub/Git SSH]]
4. [[Tools/Git-GitHub/Github Pages & Quartz]]
5. [[Tools/Git-GitHub/Github Actions]]
</details>

<details class="home-dropdown">
<summary>Nginx</summary>

1. [[Tools/Nginx/Nginx 快速基础]]
2. [[Tools/Nginx/nginx.conf 配置解析]]
3. [[Tools/Nginx/Nginx 流式网关(流式，限流，路由)]]
4. [[Tools/Nginx/Nginx 网关延迟排查]]
</details> 

<details class="home-dropdown">
<summary>YAML解析</summary>

- [[Tools/YAML]]
</details>

<details class="home-dropdown">
<summary>Google Colab</summary>

- [[Tools/Google Colab]]
</details>

<details class="home-dropdown">
<summary>线性代数简明手册</summary>

- [[Tools/线性代数简明手册/线性代数查阅]]
</details>
